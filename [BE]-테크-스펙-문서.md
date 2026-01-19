# 테크 스펙 문서

- 도메인별 분리

<details>
<summary><h2>회원 (인증/인가)</h2></summary>

## 배경 (Background)

- **프로젝트 목표 (Objective)**: GitHub 개발자들이 간편하게 가입하고, 일관된 프로필 정보를 기반으로 이력서/면접/채팅 서비스를 통합적으로 이용할 수 있도록 하여 사용자 활성화율을 높인다.
- **문제 정의 (Problem)**:
  - 일반적인 이메일 기반, 아이디와 비밀번호를 사용한 회원가입은 개발자들에게 번거로운 절차이다.
  - 회원가입 시 입력한 프로필 정보(희망 포지션 등)가 이력서 생성, 모의 면접, 포지션별 채팅방 등 여러 기능에서 일관되게 활용되어야 하는데, 정보 불일치 시 사용자 경험이 저하된다.
- **가설 (Hypothesis)**: GitHub OAuth 기반 간편 로그인과 통합 프로필 관리 시스템을 제공하면 개발자들의 서비스 진입 장벽이 낮아지고, 일관된 사용자 정보 기반으로 맞춤형 서비스를 제공할 수 있어 사용자 만족도와 재방문율이 증가할 것이다.

## 설계 및 기술 자료 (Architecture and Technical Documentation)

### 데이터베이스 스키마 (ERD)

- **주요 테이블**:
  - `User` : 서비스 사용자 기본 정보 및 계정 상태
  - `Auth` : OAuth 인증 정보
  - `Refresh_Token` : 사용자 로그인 세션 유지를 위한 Refresh Token
  - `Policy_Agreement` : 사용자 약관 동의 이력

### API 명세 (API Specifications)

#### 로그인 URL 요청 API

- **API 명세:** `GET /auth/github/loginUrl`
- **권한:** 권한 불필요
- **구현 상세:**
  - **처리 로직:**
    1. 랜덤한 `state` 값 생성 (UUID 또는 SecureRandom 사용)
    2. `state` 값을 Redis에 저장 (TTL: 10분)
    3. `client_id`, `redirect_uri`, `scope`, `state`를 포함한 Github OAuth URL 생성
    4. 생성된 URL을 응답으로 반환
- **보안 고려사항:**
  - `state` 값은 CSRF 공격 방지를 위한 필수 파라미터
  - TTL 설정으로 오래된 state 값 자동 삭제

#### 로그인 콜백 API

- **API 명세:** `POST /auth/github`
- **권한:** 권한 불필요
- **요청 (Request Body):**
  - `code` : Github에서 발급한 인가 코드
  - `state` : 로그인 URL 요청 시 생성한 state 값
- **구현 상세:**
  - **처리 로직:**
    1. Redis에 저장된 `state` 값 검증  
       - 값이 존재하지 않는 경우 로그인 시간 만료이므로 401 반환
    2. 검증 성공 시 Redis에서 `state` 삭제
    3. Github OAuth Token으로 `code`를 전달해 Github Access Token 발급
    4. Github User API를 통해 사용자 정보 조회 (`provider_user_id`, `provider_username`)
    5. OAuth 테이블에서 `provider_user_id`를 기준으로 사용자 조회
    6. 기존 회원인 경우 (200 반환)
    7. 새로운 회원인 경우 (201 반환)
       1. `User`, `OAuth` 테이블에 기본 정보 저장  
          - OAuth 테이블의 Github Access Token은 SHA-256 해싱으로 암호화
    8. JWT Access Token 생성  
       - Payload : `user_id`, `expires_at`  
       - 만료 : 1시간  
       - HttpOnly, Secure, SameSite=Strict Cookie로 설정 (모든 API에서 사용)
    9. CSRF Token 생성  
       - 랜덤 토큰 생성 (UUID)  
       - Cookie로 전송 (httpOnly=false, Secure, SameSite=Strict)  
       - 응답 본문에도 포함하여 클라이언트가 메모리에 저장할 수 있도록 함
    10. Refresh Token 생성 후 해시값을 `Refresh_Token` 테이블에 저장, Redis에 캐싱  
        - 만료/TTL : 7일
    11. Refresh Token을 `/auth`에서만 사용 가능한 HttpOnly, Secure, SameSite=Strict Cookie로 설정

#### 회원가입 API

- **API 명세:** `POST /user/onboarding`
- **권한:** 온보딩 미완료 사용자 (`IsPreAuthenticatedUser`)
- **구현 상세:**
  - **요청 (Request Body):**
    - `profileImageUrl` : 프로필 이미지 URL
    - `name` : 이름
    - `positionId` : 희망 포지션 ID
    - `phone` : 전화번호
    - `privacyAgreed` : 개인정보 처리방침 동의
    - `phonePolicyAgreed` : 전화번호 수집 이용 동의
  - **처리 로직:**
    1. Cookie에서 Access Token 추출 및 검증
    2. `User` 테이블에서 해당 사용자 조회  
       - 해당 유저의 status가 active인지 확인
    3. 입력 값 유효성 검증  
       - 이름 길이 및 허용하지 않는 문자 포함 여부 검증  
       - 희망 포지션 ID가 `Position` 테이블에 존재하는지 검증  
       - 전화번호 길이 검증 및 있는 경우 전화번호 수집 이용 동의 여부 검증  
       - 개인정보 처리방침 동의 여부 검증
    4. 입력 값을 기반으로 `User` 테이블 업데이트, `Policy_Agreement` 테이블에 약관 동의 이력 저장
    5. 성공 응답 반환
  - **트랜잭션 관리:** `User` 업데이트 + `Policy_Agreement` 추가를 하나의 트랜잭션으로 처리

#### 로그아웃 API

- **API 명세:** `DELETE /auth/token`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세:**
  - **처리 로직:**
    1. Cookie에서 Access Token 추출 및 검증
    2. Cookie에서 Refresh Token 추출
    3. Refresh Token 해시 계산
    4. `Refresh_Token` 테이블에서 해당 Refresh Token 조회 후 `revoked_at`을 현재 시각으로 업데이트
    5. Redis에서 Refresh Token 삭제
    6. Cookie에서 Refresh Token, Access Token, CSRF Token 모두 Max-Age=0으로 설정하여 제거
    7. 성공 응답 반환 (204)

#### 토큰 재발급 API

- **API 명세:** `POST /auth/token`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세:**
  - **처리 로직:**
    1. Cookie에서 Access Token 추출 및 검증
    2. Cookie에서 Refresh Token 추출
    3. Refresh Token 해시 계산
    4. Redis에서 Refresh Token 조회 → 캐시 미스인 경우 데이터베이스 조회  
       - 데이터베이스에도 없는 경우 401 반환
    5. 토큰 유효성 검증  
       1. expires_at이 현재 시각보다 미래인지 확인  
       2. revoked_at이 null인지 확인
    6. RTR 정책 적용  
       1. 데이터베이스 및 Redis에서 Refresh Token 삭제  
       2. 새 Refresh Token 생성, 저장  
       3. 새 Refresh Token을 Cookie로 설정
    7. 새 Access Token 생성  
       - HttpOnly, Secure, SameSite=Strict Cookie로 설정
    8. 새 CSRF Token 생성  
       - Cookie로 전송 (httpOnly=false)  
       - 응답 본문에도 포함
  - **트랜잭션 관리:** 기존 토큰 무효화 + 새 토큰 생성을 하나의 트랜잭션으로 처리

#### 회원 정보 조회 API

- **API 명세:** `GET /user`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세:**
  - **처리 로직:**
    1. Cookie에서 Access Token 추출 및 검증
    2. JWT에서 `user_id` 추출
    3. `User` 테이블에서 해당 사용자 조회  
       - status가 active인지 검증
    4. 사용자 정보 반환

#### 회원 정보 수정 API

- **API 명세:** `PATCH /user`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세:**
  - **요청 (Request Body):**
    - `profileImageUrl`
    - `name`
    - `positionId`
    - `phone`
    - `phonePolicyAgreed`
  - **처리 로직:**
    1. Cookie에서 Access Token 추출 및 검증
    2. JWT에서 `user_id` 추출
    3. 입력 값 유효성 검증  
       - 이름 길이 및 허용하지 않는 문자 포함 여부 검증  
       - 희망 포지션 ID가 `Position` 테이블에 존재하는지 검증  
       - 전화번호 길이 검증 및 있는 경우 전화번호 수집 이용 동의 여부 검증
    4. `User` 테이블 업데이트
    5. 약관 동의 변경사항이 있으면 `policy_consent` 테이블에 새 이력 추가
    6. 수정된 사용자 정보 반환

#### 회원탈퇴 API

- **API 명세:** `DELETE /user`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세:**
  - **처리 로직:**
    1. Cookie에서 Access Token 추출 및 검증
    2. JWT에서 `user_id` 추출
    3. `User` 테이블에서 사용자 조회  
       - `status`가 이미 `inactive`면 409 반환
    4. Soft Delete 수행  
       - `status`를 `inactive`로 변경  
       - `deleted_at`을 현재 시각으로 설정
    5. 해당 사용자의 모든 Refresh Token 무효화  
       - `Refresh_Token` 테이블의 `revoked_at`을 현재 시각으로 업데이트  
       - Redis에서 해당 사용자의 모든 Refresh Token 삭제
    6. 성공 응답 반환
  - **트랜잭션 관리:** `User` 업데이트 + refresh token 무효화를 하나의 트랜잭션으로 처리

### 사용 기술 (Technology Stack)

- **Backend:** Java, Spring Boot
- **Security:** Spring Security
- **Database:** MySQL
- **Cache:** Redis
- **External API Integration:** RestClient
- **Encryption:** AES-256 (GitHub Access Token 암호화), SHA-256 (Refresh Token 해싱)
- **Authentication:** JWT (HS256), OAuth 2.0 (GitHub)

## 이외 고려사항들 (Other Considerations)

- Refresh token 사용 시 CSRF 공격 방어
  - `SameSite=Strict` 속성
  - CSRF Token (Double Submit Cookie 패턴) 사용
    1. 로그인 성공 시 랜덤한 CSRF Token 생성
    2. CSRF Token을 일반 Cookie와 응답 본문에 동시 전달
    3. 클라이언트는 CSRF Token을 메모리에 저장
    4. 토큰 재발급 요청 시 `X-CSRF-Token` 헤더에 CSRF Token 포함
    5. 서버는 Cookie의 CSRF Token과 헤더의 CSRF Token 일치 여부 검증
- 웹 소켓에서의 인증 및 인가
  - Cookie 기반 인증
    - WebSocket handshake 시 Access Token Cookie 자동 전송
    - Access Token Cookie를 검증하여 인증 수행
  - STOMP CONNECT 프레임 검증
    1. CONNECT 프레임 수신 시 Access Token 헤더 검증
    2. 유효한 토큰이면 WebSocket 세션에 `user_id` 저장
    3. 이후 모든 STOMP 메시지에서 세션의 `user_id`로 인가 처리
  - Origin 헤더 검증
- SSE에서의 인증 및 인가
  - Cookie 기반 인증
    - SSE 연결 요청 시 Access Token Cookie 자동 전송
    - 서버에서 Access Token Cookie 검증 후 SSE 스트림 개방
  - Origin 헤더 검증
- `Refresh_Token` 테이블 내 만료된 토큰 배치 처리
  - 사용자의 수가 적은 새벽 시간대에 실행
  - `expires_at`이 현재 시각보다 과거인 Refresh Token 제거

## 함께 논의하고 싶은 내용 (Open Questions)

- 멀티 디바이스 환경에서의 Refresh Token 관리
  - 디바이스별로 Refresh Token을 구분하여 관리할 필요가 있는가?
  - 특정 디바이스만 로그아웃하는 기능이 필요한가?

</details>

---

<details>
<summary><h2>포지션별 채팅</h2></summary>

## 배경 (Background)

- **프로젝트 목표 (Objective)**: 포지션별 익명 채팅방을 통해 동일 직무 개발자들 간 활발한 정보 교류를 촉진하고, 커뮤니티 참여도를 높여 플랫폼 체류 시간을 증가시킨다.
- **문제 정의 (Problem)**:
  - 취업 준비 중인 개발자들은 같은 포지션을 준비하는 동료들과 정보(면접 후기, 기술 트렌드, 이력서 팁 등)를 공유하고 싶지만, 적절한 소통 채널이 부족하다.
  - 실명 기반 커뮤니티는 민감한 취업 정보나 솔직한 피드백을 나누기 어렵고, 회사나 개인 신상 노출에 대한 부담이 있다.
- **가설 (Hypothesis)**: 포지션별로 구분된 8개의 고정 채팅방과 익명 번호 시스템, 멘션 알림 기능을 제공하면 개발자들이 부담 없이 정보를 공유하고 활발하게 소통할 수 있어 커뮤니티가 활성화되고 플랫폼 충성도가 높아질 것이다.

## 목표가 아닌 것 (Non-goals)

- **채팅 메시지 수정 및 삭제 기능**: 포지션별 채팅방이라는 기획 의도에 맞추어, 안정적인 메시지 전송에 집중하기 위해 메시지 수정 및 삭제 기능은 제외한다.

## 설계 및 기술 자료 (Architecture and Technical Documentation)

### 데이터베이스 스키마 (ERD)

- **주요 테이블**:
  - `Position_Chat_Chatroom` : 채팅방 정보 (채팅방 ID, 포지션 ID)
  - `Position_Chat_Usernumber` : 유저의 채팅방 내 익명 번호 (채팅방 ID, 유저 ID, 부여받은 익명 번호)
  - `Position_Chat_Message` : 채팅방 내 채팅 (채팅방 ID, 유저 ID, 멘션한 유저의 ID, 전송 상태, 채팅 내용)
  - `Position_Chat_Attachment` : 채팅 첨부파일 (채팅 ID, 파일 타입, 파일 링크, 파일 정렬 번호)

### API 명세 (API Specifications)

#### 채팅방 목록 조회 API

```mermaid
sequenceDiagram
    participant Client
    participant ChatController
    participant ChatService
    participant ChatroomRepo
    participant PositionRepo
    participant RedisCache
    participant MessageRepo

    Client->>ChatController: GET /chats
    ChatController->>ChatService: getChatroomList(size)
    ChatService->>ChatroomRepo: findAll()
    ChatroomRepo-->>ChatService: List<Chatroom>

    loop For each chatroom
        ChatService->>PositionRepo: findById(positionId)
        PositionRepo-->>ChatService: Position

        ChatService->>RedisCache: getLastMessage(chatroomId)
        alt Cache Hit
            RedisCache-->>ChatService: LastMessage
        else Cache Miss
            ChatService->>MessageRepo: findLastMessage(chatroomId)
            MessageRepo-->>ChatService: LastMessage
            ChatService->>RedisCache: setLastMessage(chatroomId, message)
        end
    end

    ChatService-->>ChatController: ChatroomListResponse
    ChatController-->>Client: 200 OK + ChatroomList
```

- **API 명세:** `GET /chats`
- **권한:** 인증 불필요
- **구현 상세:**
  - `Position_Chat_Chatroom` 테이블 조회
  - 채팅방명 조회를 위해 로컬 캐싱된 `Position` 테이블 조회
  - 제일 최근에 전송된 메시지와 전송 시각을 위해 `Position_Chat_Message`에서의 마지막 채팅 데이터 캐싱 필요
- **캐싱 적용:** 채팅방 마지막 메시지를 Redis에 유지하여 목록 응답을 경량화

#### 채팅방 내 채팅 내역 조회 API

```mermaid
sequenceDiagram
    participant Client
    participant ChatController
    participant AuthFilter
    participant ChatService
    participant MessageRepo
    participant AttachmentRepo
    participant UsernumberRepo

    Client->>ChatController: GET /chats/{chatroomId}?after=X&size=20
    ChatController->>AuthFilter: authenticate()
    AuthFilter-->>ChatController: userId

    ChatController->>ChatService: getMessageHistory(chatroomId, after, size, userId)
    ChatService->>MessageRepo: findByChatroomIdWithCursor(chatroomId, after, size)
    MessageRepo-->>ChatService: List<Message>

    ChatService->>AttachmentRepo: findByMessageIds(messageIds)
    AttachmentRepo-->>ChatService: List<Attachment>

    ChatService->>UsernumberRepo: findByChatroomIdAndUserIds(chatroomId, senderIds)
    UsernumberRepo-->>ChatService: List<Usernumber>

    ChatService->>ChatService: calculateCursors(before, next)
    ChatService-->>ChatController: MessageHistoryResponse
    ChatController-->>Client: 200 OK + Messages
```

- **API 명세:** `GET /chats/{chatroomId}`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **요청 (Query Parameters):**
  - `after` : 커서 값 (현재 페이지 기준 다음 데이터를 가져오기 위한 기준 커서)
  - `size` : 가져올 데이터 개수
- **구현 상세:**
  1. `chatroomId`를 기준으로 `Position_Chat_Message`, `Position_Chat_Attachment`, `Position_Chat_Usernumber` 테이블 조회 (커서 기반 페이지네이션)
  2. 응답 커서(before/next) 계산
  3. 유저 이름(익명 번호), 메시지 내용, 첨부파일, 전송 시각 등을 포함하여 반환

#### 채팅 세션 연결(웹소켓) API

```mermaid
sequenceDiagram
    participant Client
    participant WebSocketHandler
    participant StompHandler
    participant AuthService
    participant ChatService
    participant UsernumberRepo
    participant SessionManager

    Client->>WebSocketHandler: WS Connection (wss://.../chat-ws)
    WebSocketHandler->>AuthService: authenticateByCookie()
    AuthService-->>WebSocketHandler: userId
    WebSocketHandler-->>Client: WS Connected

    Client->>StompHandler: STOMP CONNECT
    StompHandler-->>Client: CONNECTED

    Client->>StompHandler: SUBSCRIBE /topic/chats/{chatroomId}
    StompHandler->>ChatService: assignAnonymousNumber(chatroomId, userId)

    ChatService->>UsernumberRepo: findByChatroomIdAndUserId(chatroomId, userId)
    alt Already has number
        UsernumberRepo-->>ChatService: ExistingNumber
    else New user
        ChatService->>UsernumberRepo: save(new Usernumber)
        UsernumberRepo-->>ChatService: AssignedNumber
    end

    ChatService-->>StompHandler: anonymousNumber
    StompHandler->>SessionManager: registerSession(userId, session)
    StompHandler-->>Client: SUBSCRIBED

    Note over Client: User leaves chatroom
    Client->>StompHandler: UNSUBSCRIBE
    StompHandler->>SessionManager: removeSession(sessionId)
    StompHandler-->>Client: UNSUBSCRIBED

    Client->>StompHandler: DISCONNECT
    StompHandler->>SessionManager: removeSession(sessionId)
    StompHandler-->>Client: Disconnected
```

- **API 명세:** `GET wss://.../chat-ws`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세:**
  - **처리 로직:**
    1. 웹 소켓 연결 (Cookie 기반 인증)
    2. STOMP 연결
    3. 연결 성공 시 해당 채팅방 subscribe
    4. 해당 채팅방에서의 익명 번호 부여 (`Position_Chat_Usernumber` 업데이트)
    5. 채팅방 화면을 나갈 경우 웹소켓/STOMP 연결 종료 및 구독 취소
  - **WebSocket + STOMP 프레임 예시**

```text
CONNECT
accept-version:버전
host:호스트 링크

^@
```

```text
SUBSCRIBE
id: 구독을 식별할 고유 ID
destination:/topic/chats/{chatroomId}

^@
```

```text
UNSUBSCRIBE
id: 구독을 식별할 고유 ID

^@
```

```text
DISCONNECT
receipt: 77

^@
```

- **멱등성:** 중복 구독 시 예외 없이 처리

#### 채팅 전송 API

```mermaid
sequenceDiagram
    participant Client
    participant StompController
    participant ChatService
    participant RedisDedup
    participant MessageRepo
    participant AttachmentRepo
    participant UploadRepo
    participant NotificationService
    participant StompTemplate

    Client->>StompController: SEND /app/chats/{chatroomId}/messages
    StompController->>ChatService: sendMessage(chatroomId, userId, request)

    ChatService->>RedisDedup: checkAndSet(clientMessageId)
    alt Already processing
        RedisDedup-->>ChatService: Duplicate
        ChatService->>MessageRepo: findByClientMessageId(clientMessageId)
        MessageRepo-->>ChatService: ExistingMessage
        ChatService-->>Client: ACK (existing message)
    else New message
        RedisDedup-->>ChatService: OK

        ChatService->>ChatService: validateMessage()
        Note over ChatService: - Check anonymous number<br/>- Validate mention<br/>- Check profanity

        alt fileIds present
            ChatService->>UploadRepo: findByIds(fileIds)
            UploadRepo-->>ChatService: Uploads
            ChatService->>ChatService: validateUploads()
        end

        ChatService->>MessageRepo: save(message)
        MessageRepo-->>ChatService: SavedMessage

        opt has attachments
            ChatService->>AttachmentRepo: saveAll(attachments)
        end

        ChatService->>StompTemplate: convertAndSend(/topic/chats/{chatroomId}, message)
        StompTemplate-->>Client: Published Message

        opt has mention
            ChatService->>NotificationService: sendMentionNotification(mentionedUserId, message)
        end

        ChatService->>RedisDedup: remove(clientMessageId)
        ChatService-->>Client: ACK
    end
```

- **API 명세:** `/app/chats/{chatroomId}/messages`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **요청 (STOMP Body 예시):**

```text
SEND
destination:/app/chats/{chatroomId}/messages
content-type:application/json

{
  "messageId": "ID",
  "message": "작성한 메시지가 있다면",
  "fileIds": [101, 102],
  "mentionTo": 1
}
^@
```

- **처리 로직:**
  1. 웹소켓/STOMP 연결 및 채팅방 구독 상태 확인
  2. Redis 기반 중복 전송 선차단  
     - 실패 시 “이미 처리 중/처리됨”으로 판단, 기존 메시지 조회 후 ACK 재응답
  3. 메시지 처리 가능 상태 검증  
     1. 익명 번호 부여 이력 확인 (`Position_Chat_Usernumber`)  
     2. 유저 상태 및 인가 검증  
     3. 멘션 대상 및 업로드 파일 무결성 검증  
     4. 첨부파일 크기/확장자/개수 제한  
     5. 금칙어 필터링
  4. 메시지 저장 (`Position_Chat_Message`)
  5. 메시지 상태를 ‘전송 성공’으로 변경
  6. 업로드 파일 저장 (`Position_Chat_Message_Attachement`)
  7. STOMP publish
  8. 멘션 포함 시 멘션 유저에게 알림 발송
- **멱등성:** `clientMessageId` + Redis 선차단, DB Unique 인덱스 `(sender_id, client_message_id)`로 최종 중복 방지
- **동시성:** 채팅 정렬 기준 `(created_at DESC, id DESC)`

### 사용 기술 (Technology Stack)

- **Backend:** Java, Spring Boot
- **Database:** MySQL, 메시지 아카이빙용 MongoDB
- **Cache:** Redis

## 이외 고려사항들 (Other Considerations)

- `wss://` 통신 적용
  - server ↔ client 간 연결은 HTTP handshake로 시작
  - handshake 이후 HTTP → WebSocket으로 protocol switching
  - `ws://`(일반), `wss://`(SSL 적용)
- Rate limit
  - 메시지를 너무 빠르게 연속 전송하는 경우 제한 필요

## 함께 논의하고 싶은 내용 (Open Questions)

- STOMP heartbeat 필요성 및 주기
  - ping/pong을 주기적으로 전송하여 연결 상태 검증
  - 연결 끊김 감지 시 자동 재연결, 재연결 시 마지막 메시지부터 동기화

</details>

---

<details>
<summary><h2>알림</h2></summary>

## 배경 (Background)

- **프로젝트 목표 (Objective):** 사용자에게 서비스의 기능(이력서 생성과 멘션된 채팅 메시지) 이벤트를 놓치지 않게 해 편의성을 제공하고 기능 사용률을 높인다.
  - **핵심 결과 (Key Result) 1:** 알림 발생 이벤트(이력서 생성 완료/실패, 멘션된 채팅 메시지) 확인률 증가
  - **핵심 결과 (Key Result) 2:** 알림을 통해 즉각적이고 반영구적인 이벤트 확인 가능
  - **핵심 결과 (Key Result) 3:** 알림 클릭 후 해당 알림 내용 페이지로 즉각적으로 이동해 기능 사용률 증가
- **문제 정의 (Problem):**
  - 이력서 기능은 비동기 처리이므로 사용자가 페이지를 벗어나면 결과 인지가 어렵다.
  - 채팅 기능에서 멘션된 메시지를 전체 스크롤로 찾게 하면 누락 가능성이 높고 UX를 저해한다.
  - 접속 중이면 즉시 토스트, 미접속이면 다음 접속 시 알림함/배지로 확인 가능해야 한다.
- **가설 (Hypothesis):** 이벤트 발생 시 DB에 알림을 저장하고(인앱 알림), 접속 중인 사용자에게는 SSE로 실시간 알림을 제공하면 UX가 향상되어 서비스 재방문과 전환이 증가할 것이다.

## 설계 및 기술 자료 (Architecture and Technical Documentation)

### 데이터베이스 스키마 (ERD)

- **주요 테이블**:
  - `Notification` : 사용자에게 발생한 이벤트(이력서 생성/수정 결과, 채팅 답장 등)를 알림으로 저장하는 테이블  
    (알림 ID, 수신자 user_id, 알림 type, payload(JSON), 읽음 시각 read_at, 생성일 created_at)

### API 명세 (API Specifications)

#### 알림 목록 조회 API

```mermaid
sequenceDiagram
    participant Client
    participant NotificationController
    participant AuthFilter
    participant NotificationService
    participant NotificationRepo

    Client->>NotificationController: GET /notifications?after=X&size=20
    NotificationController->>AuthFilter: authenticate()
    AuthFilter-->>NotificationController: userId

    NotificationController->>NotificationService: getNotificationList(userId, after, size)
    NotificationService->>NotificationRepo: findByUserIdWithCursor(userId, after, size)
    NotificationRepo-->>NotificationService: List<Notification>

    NotificationService->>NotificationService: calculateCursors()
    NotificationService-->>NotificationController: NotificationListResponse
    NotificationController-->>Client: 200 OK + Notifications
```

- **API 명세:** `GET /notifications`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **요청 (Query Parameters):**
  - `after` : 커서 값
  - `size` : 가져올 데이터 개수
- **구현 상세:**
  - 처리 로직:
    1. 인증 토큰 기반으로 `user_id` 식별
    2. `notification` 테이블에서 `user_id` 조건으로 조회
    3. 최신순 정렬 기준: `created_at DESC`
    4. 읽음/미읽음은 `read_at` 존재 여부로 판단
  - 성능 고려: `(user_id, created_at)` 인덱스로 최신순 조회 성능 확보
  - 응답 포함 정보: `id`, `type`, `payload`, `read_at`, `created_at`

#### 알림 미읽음 개수 조회 API

```mermaid
sequenceDiagram
    participant Client
    participant NotificationController
    participant AuthFilter
    participant NotificationService
    participant NotificationRepo

    Client->>NotificationController: GET /notifications/unreadCount
    NotificationController->>AuthFilter: authenticate()
    AuthFilter-->>NotificationController: userId

    NotificationController->>NotificationService: getUnreadCount(userId)
    NotificationService->>NotificationRepo: countByUserIdAndReadAtIsNull(userId)
    NotificationRepo-->>NotificationService: count
    NotificationService-->>NotificationController: UnreadCountResponse
    NotificationController-->>Client: 200 OK + {count: N}
```

- **API 명세:** `GET /notifications/unreadCount`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세:**
  - 처리 로직:
    1. 인증 토큰 기반으로 `user_id` 식별
    2. `notification` 테이블에서 `user_id` + `read_at IS NULL` 조건으로 count
    3. count 반환(배지 표시 결정)
  - 응답 예시:
    - `count = 0`이면 배지 미표시
    - `count > 0`이면 배지 표시

#### 알림 단건 읽음 처리 API

```mermaid
sequenceDiagram
    participant Client
    participant NotificationController
    participant AuthFilter
    participant NotificationService
    participant NotificationRepo

    Client->>NotificationController: PATCH /notifications/{notificationId}
    NotificationController->>AuthFilter: authenticate()
    AuthFilter-->>NotificationController: userId

    NotificationController->>NotificationService: markAsRead(notificationId, userId)
    NotificationService->>NotificationRepo: findById(notificationId)
    NotificationRepo-->>NotificationService: Notification

    NotificationService->>NotificationService: verifyOwnership(userId)

    alt readAt is NULL
        NotificationService->>NotificationRepo: updateReadAt(notificationId, now())
        NotificationRepo-->>NotificationService: Updated
    else already read
        Note over NotificationService: Idempotent - no update
    end

    NotificationService-->>NotificationController: Success
    NotificationController-->>Client: 200 OK
```

- **API 명세:** `PATCH /notifications/{notificationId}`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세:**
  - 처리 로직:
    1. 인증 토큰 기반으로 `user_id` 식별
    2. 해당 알림이 요청 사용자 소유인지 검증
    3. `read_at`이 NULL이면 `now()`로 업데이트
    4. 이미 `read_at` 존재 시 멱등 처리(성공 반환)

#### 알림 삭제 API

```mermaid
sequenceDiagram
    participant Client
    participant NotificationController
    participant AuthFilter
    participant NotificationService
    participant NotificationRepo

    Client->>NotificationController: DELETE /notifications/{notificationId}
    NotificationController->>AuthFilter: authenticate()
    AuthFilter-->>NotificationController: userId

    NotificationController->>NotificationService: deleteNotification(notificationId, userId)
    NotificationService->>NotificationRepo: findById(notificationId)
    NotificationRepo-->>NotificationService: Notification

    NotificationService->>NotificationService: verifyOwnership(userId)
    NotificationService->>NotificationRepo: deleteById(notificationId)
    NotificationRepo-->>NotificationService: Deleted

    NotificationService-->>NotificationController: Success
    NotificationController-->>Client: 204 No Content
```

- **API 명세:** `DELETE /notifications/{notificationId}`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세:** 소유권 검증 후 Hard Delete

#### SSE 실시간 알림 스트림 API

```mermaid
sequenceDiagram
    participant Client
    participant NotificationController
    participant AuthService
    participant SseEmitterManager

    Client->>NotificationController: GET /notifications/stream (EventSource)
    NotificationController->>AuthService: authenticateByCookie()
    AuthService-->>NotificationController: userId

    NotificationController->>NotificationController: createSseEmitter(timeout=30min)
    NotificationController->>SseEmitterManager: register(userId, emitter)
    NotificationController-->>Client: SSE Stream Started

    loop Every 30 seconds
        NotificationController->>Client: ping (heartbeat)
    end

    Note over SseEmitterManager: When notification created
    SseEmitterManager->>SseEmitterManager: sendToUser(userId, notification)
    SseEmitterManager->>Client: data: {notification}

    alt Timeout/Error/Complete
        NotificationController->>SseEmitterManager: remove(userId, emitter)
        NotificationController-->>Client: Connection Closed
    end
```

- **API 명세:** `GET /notifications/stream`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세:**
  - 응답: `text/event-stream`
  - 처리 로직:
    1. 연결 시 `user_id` 기준 emitter 등록
    2. 타임아웃/에러/완료 시 emitter 제거
    3. 주기적 ping(heartbeat)으로 idle timeout 방지
  - 인증 방식:
    - 브라우저 `EventSource`는 Authorization 헤더를 직접 넣기 어려우므로, Access Token을 HttpOnly Cookie로 저장하여 자동 전송 기반 인증

### 사용 기술 (Technology Stack)

- **Backend:** Java, Spring Boot, SSE
- **Database:** MySQL

## 이외 고려사항들 (Other Considerations)

- SSE 이벤트 전달은 유실될 수 있으므로 알림을 DB에 저장한 뒤 push
- 연결이 끊어져도 알림 확인은 REST(목록/미읽음 count)로 가능해야 함

## 함께 논의하고 싶은 내용 (Open Questions)

- 알림 삭제 정책
- 채팅 답장 알림 생성 조건: 사용자가 현재 채팅방/이력서 생성 페이지를 보고 있는 경우 알림 생성을 생략할지 결정 필요

</details>

---

<details>
<summary><h2>이력서</h2></summary>

## 배경 (Background)

- **프로젝트 목표 (Objective)**: GitHub 리포지토리 분석 기반 AI 이력서 자동 생성 기능을 제공하여 이력서 작성 시간을 대폭 단축하고, 기업 맞춤형 이력서로 취업 성공률을 향상시킨다.
- **문제 정의 (Problem)**:
  - 개발자들은 GitHub에 다양한 프로젝트와 커밋 로그를 쌓아두지만, 이를 이력서로 정리하는 데 많은 시간과 노력이 소요된다. (평균 15~30분 이상)
  - 지원하는 기업마다 요구하는 인재상과 우대사항이 다르지만, 매번 기업에 맞춰 이력서를 커스터마이징하는 것은 매우 번거롭다.
  - 본인의 기술 스택과 프로젝트 경험을 어떻게 어필해야 효과적인지 모르는 경우가 많고, 자기소개서 작성에 어려움을 겪는다.
- **가설 (Hypothesis)**: GitHub 커밋 로그를 자동 분석하고 지원 기업의 인재상/우대사항을 매핑하여 AI가 맞춤형 이력서를 생성해주며, 챗봇을 통한 자연어 수정 기능을 제공하면 이력서 작성 시간이 대폭 줄어들고 기업 적합도가 높은 이력서로 취업 성공률이 향상될 것이다.

## 목표가 아닌 것 (Non-goals)

- 이력서 본문을 유저가 직접 편집하는 기능

## 설계 및 기술 자료 (Architecture and Technical Documentation)

### 데이터베이스 스키마 (ERD)

- **주요 테이블**:
  - `Resume` : 이력서 메타데이터 (이력서명, 마지막 버전)
  - `Resume_Version` : 이력서 버전별 본문과 AI 작업 상태를 버전 단위로 관리
  - `Resume_Version_Message` : 특정 이력서 버전에서 사용자가 AI와 주고받은 수정 대화 내역

### API 명세 (API Specifications)

#### 이력서 목록 API

```mermaid
sequenceDiagram
    participant Client
    participant ResumeController
    participant AuthFilter
    participant ResumeService
    participant ResumeRepo

    Client->>ResumeController: GET /resumes?after=X&size=10
    ResumeController->>AuthFilter: authenticate()
    AuthFilter-->>ResumeController: userId

    ResumeController->>ResumeService: getResumeList(userId, after, size)
    ResumeService->>ResumeRepo: findByUserIdWithCursor(userId, after, size)
    ResumeRepo-->>ResumeService: List<Resume>

    ResumeService->>ResumeService: calculateCursors()
    ResumeService-->>ResumeController: ResumeListResponse
    ResumeController-->>Client: 200 OK + Resumes
```

- **API 명세:** `GET /resumes`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **요청 (Query Parameters):**
  - `after` : 커서 값
  - `size` : 가져올 데이터 개수
- **구현 상세:**
  - 사용자 ID 기준 `Resume` 조회
  - 커서 기반 페이지네이션
  - 포함 정보: 이력서 ID, 이력서명, 희망 포지션, 지원 기업, 마지막 수정 일자(`Resume_version.created_at`)

#### 이력서명 수정 API

- **API 명세:** `PATCH /resumes/{resumeId}/name`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세:**
  - 요청 유효성 검증:
    1. 이력서 존재 여부, 소유자 검증
    2. 이력서명 길이
    3. 허용하지 않는 띄어쓰기/특수문자 포함 여부
  - `Resume` 테이블 업데이트

#### 이력서 조회 API

```mermaid
sequenceDiagram
    participant Client
    participant ResumeController
    participant AuthFilter
    participant ResumeService
    participant ResumeRepo
    participant VersionRepo

    Client->>ResumeController: GET /resumes/{resumeId}
    ResumeController->>AuthFilter: authenticate()
    AuthFilter-->>ResumeController: userId

    ResumeController->>ResumeService: getResume(resumeId, userId)
    ResumeService->>ResumeRepo: findById(resumeId)
    ResumeRepo-->>ResumeService: Resume

    ResumeService->>ResumeService: verifyOwnership(userId)
    ResumeService->>VersionRepo: findByResumeIdAndVersionNo(resumeId, currentVersionNo)
    VersionRepo-->>ResumeService: ResumeVersion (status != queued/processing/cancelled)

    ResumeService-->>ResumeController: ResumeResponse
    ResumeController-->>Client: 200 OK + Resume
```

- **API 명세:** `GET /resumes/{resumeId}`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세:**
  - 이력서 존재/소유자 검증
  - `Resume` 조회
  - 반환 기준: `status`가 `queued`, `processing`, `cancelled`가 아닌 버전 중 `Resume.current_version_no`가 가장 큰 본문 반환

#### 이력서 특정 버전 조회 API

- **API 명세:** `GET /resumes/{resumeId}/versions/{versionNo}`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세:** 소유자 검증 후 `Resume_version` 조회 및 본문 반환

#### 이력서 생성 API

```mermaid
sequenceDiagram
    participant Client
    participant ResumeController
    participant AuthFilter
    participant ResumeService
    participant ResumeRepo
    participant VersionRepo
    participant RabbitMQ
    participant AIServer
    participant NotificationService

    Client->>ResumeController: POST /resumes {repos, position, company}
    ResumeController->>AuthFilter: authenticate()
    AuthFilter-->>ResumeController: userId

    ResumeController->>ResumeService: createResume(userId, request)
    ResumeService->>ResumeService: validateRequest()

    ResumeService->>ResumeRepo: save(Resume)
    ResumeRepo-->>ResumeService: savedResume

    ResumeService->>VersionRepo: save(Version{status=queued, versionNo=1})
    VersionRepo-->>ResumeService: savedVersion

    ResumeService->>RabbitMQ: publish(ResumeCreationTask)
    RabbitMQ-->>ResumeService: Published

    ResumeService-->>ResumeController: ResumeCreatedResponse
    ResumeController-->>Client: 201 Created

    Note over RabbitMQ,AIServer: Async Processing
    RabbitMQ->>AIServer: ResumeCreationTask
    AIServer->>AIServer: generateResume()

    alt Success
        AIServer->>ResumeController: POST /internal/ai/resumes/callback (success)
        ResumeController->>ResumeService: handleAICallback(taskId, result)
        ResumeService->>VersionRepo: update(status=succeeded, content)
        ResumeService->>NotificationService: sendNotification(userId, RESUME_CREATED)
    else Failure
        AIServer->>ResumeController: POST /internal/ai/resumes/callback (failed)
        ResumeService->>VersionRepo: update(status=failed, errorLog)
        ResumeService->>NotificationService: sendNotification(userId, RESUME_FAILED)
    end
```

- **API 명세:** `POST /resumes`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세:**
  - 요청 유효성 검증: repo 개수, 포지션/기업 존재 여부
  - `Resume` 및 `Resume_version` 생성
    - `status = queued`, `ai_task_id`, `version_no = 1`
    - `Resume.active_version_no` 설정
  - AI 서버 요청 실패 시 DLQ 기반 재시도(3회)
  - 완료 시 `Resume_Version` 업데이트 + 알림 발송
  - 유저가 저장 선택 시:
    - `Resume_version.committed_at` 업데이트
    - `Resume.current_version_no` 업데이트
- **트랜잭션 관리:** `Resume` 생성 + `Resume_Version` 생성을 단일 트랜잭션으로 처리

#### 이력서 수정 요청 API

```mermaid
sequenceDiagram
    participant Client
    participant ResumeController
    participant AuthFilter
    participant ResumeService
    participant ResumeRepo
    participant VersionRepo
    participant RabbitMQ

    Client->>ResumeController: PATCH /resumes/{resumeId}/versions {message, clientRequestId}
    ResumeController->>AuthFilter: authenticate()
    AuthFilter-->>ResumeController: userId

    ResumeController->>ResumeService: modifyResume(resumeId, userId, request)
    ResumeService->>ResumeRepo: findById(resumeId)
    ResumeRepo-->>ResumeService: Resume

    ResumeService->>ResumeService: verifyOwnership(userId)
    ResumeService->>ResumeService: checkNoActiveVersion()

    ResumeService->>ResumeRepo: updateActiveVersionNo(CAS)
    alt CAS Success
        ResumeService->>VersionRepo: save(newVersion{status=queued})
        VersionRepo-->>ResumeService: savedVersion

        ResumeService->>RabbitMQ: publish(ResumeModificationTask)
        RabbitMQ-->>ResumeService: Published

        ResumeService-->>ResumeController: ModificationStartedResponse
        ResumeController-->>Client: 200 OK
    else CAS Failure (already active version)
        ResumeService-->>ResumeController: Conflict
        ResumeController-->>Client: 409 Conflict
    end
```

- **API 명세:** `PATCH /resumes/{resumeId}/versions`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세:**
  - 요청 유효성 검증: 이력서 존재/소유자, 메시지 길이, 금지 내용 포함 여부
  - 동시 실행 제한:
    - `Resume_id` 기준으로 `Resume_Version.status`가 `queued`, `processing`인 작업은 동시에 1개만 허용
  - 새 버전 생성: `status=queued`, `ai_task_id`
  - `Resume.active_version_no` CAS 업데이트
  - 완료 후 `Resume_Version` 업데이트 + 알림 발송
  - 저장 선택 시에만 `Resume.current_version_no` 변경

#### 이력서 수정 요청 취소 API

- **API 명세:** `PATCH /resumes/{resumeId}/versions/{versionNo}`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세:**
  - 존재/소유자 검증 후 status=`cancelled` 업데이트
  - AI 콜백 도착 시 결과 반영 무시
  - 동시성 고려: 동일 취소 요청이 여러 번 호출되어도 AI 서버 요청은 단 1회만 가도록 구현

#### 이력서 저장 API

```mermaid
sequenceDiagram
    participant Client
    participant ResumeController
    participant AuthFilter
    participant ResumeService
    participant ResumeRepo
    participant VersionRepo

    Client->>ResumeController: POST /resumes/{resumeId}/versions/{versionNo}
    ResumeController->>AuthFilter: authenticate()
    AuthFilter-->>ResumeController: userId

    ResumeController->>ResumeService: saveVersion(resumeId, versionNo, userId)
    ResumeService->>ResumeRepo: findById(resumeId)
    ResumeRepo-->>ResumeService: Resume

    ResumeService->>ResumeService: verifyOwnership(userId)

    ResumeService->>VersionRepo: findByResumeIdAndVersionNo(resumeId, versionNo)
    VersionRepo-->>ResumeService: Version

    ResumeService->>ResumeRepo: update(currentVersionNo=versionNo)
    ResumeService->>VersionRepo: update(committedAt=now())

    ResumeService-->>ResumeController: Success
    ResumeController-->>Client: 200 OK
```

- **API 명세:** `POST /resumes/{resumeId}/versions/{versionNo}`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세:**
  - 존재/소유자 검증
  - `Resume.current_version_no` 업데이트
  - `Resume_version.committed_at` 업데이트

#### 이력서 삭제 API

- **API 명세:** `DELETE /resumes/{resumeId}`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세:**
  - 존재/소유자 검증
  - 진행 중인 작업은 cancelled 처리 후 삭제
  - `Resume` Hard delete

#### 리포지토리 목록 조회 API

- **API 명세:** `GET /repos`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **요청 (Query Parameters):**
  - `after` : 커서 값
  - `size` : 가져올 데이터 개수
  - `type` : 조회할 리포지토리 타입
  - `order` : 정렬 방식
- **구현 상세:**
  - Auth 테이블에 저장된 토큰으로 외부 API 호출
  - 응답: url, 이름, 사용 언어 등 포함
  - 커서 기반 페이지네이션
  - 짧은 TTL 캐싱으로 Github API rate limit 대응

#### AI 작업 완료 콜백 API

- **API 명세:** `POST /internal/ai/resumes/callback`
- **권한:** 내부 호출 전용 (allowlist IP)
- **구현 상세:**
  - 처리 로직:
    1. `ai_task_id` 또는 `(resume_id, version_no)`로 대상 버전 조회
    2. 결과 반영
      - 성공: `status=succeeded`, `content`, `finished_at`
      - 실패: `status=failed`, `error_log`, `finished_at`
    3. `Resume.active_version_no` 해제
    4. 사용자 알림 발송
  - 멱등성: 이미 `succeeded`, `failed`, `cancelled`면 재처리하지 않음

### 사용 기술 (Technology Stack)

- **Backend:** Java, Spring Boot
- **Database:** MySQL
- **Cache:** Redis
- **External API Integration:** RestClient

## 이외 고려사항들 (Other Considerations)

- GitHub access token 저장 방식(보안)
- Repo 목록 조회 캐싱 전략(GitHub API rate limit 대응)

</details>

---

<details>
<summary><h2>면접</h2></summary>

## 배경 (Background)

- **프로젝트 목표 (Objective):** 사용자가 생성한 이력서를 바탕으로 ai 모의 면접을 진행할 수 있게 한다.
  - **핵심 결과 (Key Result) 1:** 면접 연습 기회 제공으로 서비스 이용률 증가
  - **핵심 결과 (Key Result) 2:** 선행 기능(이력서 생성/수정) 이용률 증가
- **문제 정의 (Problem):**
  - 생성한 이력서를 바탕으로 모의 면접 제공
  - 답변 입력은 텍스트/음성 모두 지원
  - 질문(ai) → 답변(사용자) 형태로 진행
  - 종료 직후 결과 확인 + 이후에도 진행 내용/결과 조회 가능
- **가설 (Hypothesis):** 결과 목록/개별 조회로 피드백을 수시로 확인할 수 있으면 UX가 향상되어 재방문이 증가할 것이다.

## 설계 및 기술 자료 (Architecture and Technical Documentation)

### 데이터베이스 스키마 (ERD)

- **주요 테이블**:
  - `Interview` : 세션 메타데이터와 결과 요약 (interview_id, user_id, position_id, company_id, name, interview_type, total_feedback, ai_session_id, started_at/ended_at)
  - `Interview_Message` : 면접 세션에서 발생한 질문-답변 로그

### API 명세 (API Specifications)

#### 면접 결과 목록 조회 API

- **API 명세:** `GET /interviews`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **요청 (Query Parameters):**
  - `type` : 면접 종류
  - `position` : 희망 포지션
  - `company` : 지원 기업
  - `sort` : latest(기본) | oldest
  - `after` : 커서 값
  - `size` : 가져올 데이터 개수
- **구현 상세:**
  - 처리 로직:
    1. 인증으로 `user_id` 식별
    2. 파라미터 검증
    3. `Interview`에서 `user_id`가 일치하는 데이터만 조회
    4. 정렬 + 커서 페이지네이션 적용  
       - 최신순: createdAt DESC  
       - 오래된 순: createdAt ASC
    5. DTO 변환 후 반환

#### 면접 결과 개별 조회 API

- **API 명세:** `GET /interviews/{interviewId}`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세:**
  1. 인증으로 `user_id` 식별
  2. `interviewId`로 조회
  3. 소유자 검증
  4. 기본 정보 + Q/A + 피드백 조회
  5. DTO 반환

#### 면접 제목 수정 API

- **API 명세:** `PATCH /interviews/{interviewId}/name`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세:**
  1. 인증으로 `user_id` 식별
  2. `interviewId` 조회
  3. 유효성 검증  
     - 소유자 일치  
     - name 길이/금지 문자  
     - `(user_id, name)` 중복 여부
  4. 제목 수정 + `updated_at` 갱신

#### 면접 삭제 API

- **API 명세:** `DELETE /interviews/{interviewId}`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세:** 소유자 검증 후 삭제

#### 면접 시작 - 세션 연결(웹소켓) API

- **API 명세:** `GET wss://.../interviews-ws`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세:**
  - 처리 로직:
    1. 웹 소켓 연결 (Cookie 인증)
    2. STOMP 연결
    3. 면접방 subscribe
    4. 면접 방 입장 시 상태 동기화
       - 이미 구독 중인 세션 존재: 기존 구독에 DISCONNECT 전송 후 종료
       - 재진입/재연결: 현재 questionIndex, 현재 질문/이전 답변 일부 전송
    5. 화면 이탈 시 연결 종료 및 구독 취소

#### 면접 시작 - 질문 생성 API

```mermaid
sequenceDiagram
    participant Client
    participant StompController
    participant InterviewService
    participant InterviewRepo
    participant MessageRepo
    participant ResumeService
    participant AIServer
    participant StompTemplate

    Client->>StompController: SEND /app/interviews/{sessionId}/start
    StompController->>InterviewService: startInterview(sessionId, userId, request)

    InterviewService->>InterviewService: checkDuplicateByClientMessageId()
    alt Duplicate
        InterviewService-->>Client: Existing session
    else New
        InterviewService->>ResumeService: getResume(resumeId)
        ResumeService-->>InterviewService: Resume

        InterviewService->>AIServer: POST /ai/interview/questions
        AIServer-->>InterviewService: List<Question>

        InterviewService->>InterviewRepo: save(Interview{currentIndex=1})
        InterviewRepo-->>InterviewService: savedInterview

        InterviewService->>MessageRepo: saveAll(questions)
        MessageRepo-->>InterviewService: Saved

        InterviewService->>StompTemplate: send(INTERVIEW_STARTED)
        StompTemplate-->>Client: INTERVIEW_STARTED event

        InterviewService->>StompTemplate: send(AI_QUESTION, turn=1)
        StompTemplate-->>Client: First Question
    end
```

- 서버에서 AI에 REST 호출 이후 결과를 WS로 클라이언트에 push
- **STOMP SEND:** `SEND /app/interviews/{sessionId}/start`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **요청 예시:**

```text
SEND
destination:/app/interviews/{sessionId}/start
content-type:application/json

{
  "clientMessageId": "uuid-1234",
  "resumeId": 101,
  "interviewType": "technical",
  "position": "backend"
}
^@
```

- **응답(이벤트) 예시:**

```json
{
  "type": "INTERVIEW_STARTED",
  "sessionId": "s-001",
  "interviewType": "technical",
  "position": "backend",
  "totalQuestions": 10
}
```

```json
{
  "type": "AI_QUESTION",
  "sessionId": "s-001",
  "turn": 1,
  "questionId": "q-001",
  "text": "Spring Boot에서 JPA를 사용할 때 N+1 문제를 어떻게 해결하셨나요?"
}
```

- **처리 로직:**
  1. 요청 검증: resumeId 접근권한, interviewType/position, clientMessageId 멱등성
  2. AI 서버 호출(REST)
  3. 질문 리스트 저장(`Interview`, `Interview_Message`) + `currentIndex=1`
  4. WS로 `INTERVIEW_STARTED` + 첫 질문 publish
- **멱등성:** `clientMessageId` 기반 중복 start 방지(이미 세션 존재 시 기존 세션/첫 질문 재전송)
- **동시성:** 동일 `sessionId` 동시 start는 1개만 성공

#### 사용자 답변 전송 API

```mermaid
sequenceDiagram
    participant Client
    participant StompController
    participant InterviewService
    participant InterviewRepo
    participant MessageRepo
    participant UploadRepo
    participant StompTemplate

    Client->>StompController: SEND /app/interviews/{sessionId}/answers
    StompController->>InterviewService: submitAnswer(sessionId, userId, request)

    InterviewService->>InterviewRepo: findById(sessionId)
    InterviewRepo-->>InterviewService: Interview

    InterviewService->>InterviewService: validateTurnNo(currentIndex == turnNo)
    InterviewService->>InterviewService: checkDuplicateClientMessageId()

    opt Audio Answer
        InterviewService->>UploadRepo: findById(uploadId)
        UploadRepo-->>InterviewService: Upload
        InterviewService->>InterviewService: validateUpload()
    end

    InterviewService->>MessageRepo: save(Answer)
    MessageRepo-->>InterviewService: SavedAnswer

    InterviewService->>InterviewRepo: update(currentIndex++)

    InterviewService->>StompTemplate: send(USER_ANSWER_SAVED)
    StompTemplate-->>Client: Answer Saved

    alt Has Next Question
        InterviewService->>StompTemplate: send(AI_QUESTION, turn++)
        StompTemplate-->>Client: Next Question
    else All Questions Answered
        InterviewService->>StompTemplate: send(INTERVIEW_COMPLETE)
        StompTemplate-->>Client: Complete
    end
```

- **STOMP SEND:** `SEND /app/interviews/{sessionId}/answers/text`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **요청 예시(TEXT):**

```text
SEND
destination:/app/interviews/{sessionId}/answers/text
content-type:application/json

{
  "clientMessageId": "uuid-2222",
  "turnNo": 1,
  "questionId": 501,
  "answerInputType": "TEXT",
  "answer": "저는 fetch join과 batch size 조정으로 해결했습니다."
}
^@
```

- **요청 예시(AUDIO):**

```text
SEND
destination:/app/interviews/{sessionId}/answers/text
content-type:application/json

{
  "clientMessageId": "uuid-3333",
  "turnNo": 1,
  "questionId": 501,
  "answerInputType": "AUDIO",
  "uploadId": 9001
}
^@
```

- **응답(이벤트) 예시:**

```json
{
  "type": "USER_ANSWER_SAVED",
  "sessionId": "s-001",
  "turn": 1,
  "questionId": "q-001"
}
```

```json
{
  "type": "AI_QUESTION",
  "sessionId": "s-001",
  "turn": 2,
  "questionId": "q-002",
  "text": "RESTful API 설계 시 고려했던 점은 무엇인가요?"
}
```

- **멱등성:** `clientMessageId`로 중복 저장 방지, 동일 `turn_no`에 answer 존재 시 최초 답변 유지(수정 불가)
- **동시성:** `turn_no`로 순서 강제
- **Rate limit:** 너무 빠른 연속 답변 전송 제한(5초)

#### 면접 종료 결과 생성 API

```mermaid
sequenceDiagram
    participant Client
    participant StompController
    participant InterviewService
    participant InterviewRepo
    participant MessageRepo
    participant AIServer
    participant StompTemplate

    Client->>StompController: SEND /app/interviews/{sessionId}/finish
    StompController->>InterviewService: finishInterview(sessionId, userId)

    InterviewService->>InterviewRepo: findById(sessionId)
    InterviewRepo-->>InterviewService: Interview

    InterviewService->>MessageRepo: findByInterviewId(sessionId)
    MessageRepo-->>InterviewService: QnAList

    InterviewService->>AIServer: POST /ai/interview/feedback {qnaList}
    AIServer-->>InterviewService: FeedbackResult

    InterviewService->>InterviewRepo: update(totalFeedback, endedAt)
    InterviewService->>MessageRepo: updateAll(feedback, modelAnswer)

    InterviewService->>StompTemplate: send(INTERVIEW_RESULT)
    StompTemplate-->>Client: Result with Feedback
```

- **STOMP SEND:** `SEND /app/interviews/{sessionId}/finish`
- **요청 예시:**

```text
SEND
destination:/app/interviews/{chatroomId}/finish
content-type:application/json

{
  "clientMessageId": "uuid-9999",
  "sessionId": "s-001"
}
^@
```

- **응답 예시:**

```json
{
  "type": "INTERVIEW_RESULT",
  "sessionId": "s-001",
  "feedback": "전반적으로 기술적 이해도가 높습니다...",
  "results": [
    {
      "questionId": "q-001",
      "modelAnswer": "N+1 문제는 fetch join, @EntityGraph...",
      "feedback": "fetch join을 언급한 점은 좋습니다..."
    }
  ]
}
```

### 사용 기술 (Technology Stack)

- **Backend:** Java, Spring Boot, WebSocket
- **Database:** MySQL
- **Cache:** Redis

</details>

---

<details>
<summary><h2>기업</h2></summary>

## 설계 및 기술 자료 (Architecture and Technical Documentation)

### 데이터베이스 스키마 (ERD)

- **주요 테이블**:
  - `Company` : 지원 기업 정보 (기업명, 우대사항, 인재상)

### API 명세 (API Specifications)

#### 지원 기업 검색 API

```mermaid
sequenceDiagram
    participant Client
    participant CompanyController
    participant CompanyService
    participant RedisCache
    participant CompanyRepo

    Client->>CompanyController: GET /companies?keyword=네이버&after=X&size=7
    CompanyController->>CompanyService: searchCompanies(keyword, after, size)

    CompanyService->>CompanyService: validateRequest()
    CompanyService->>RedisCache: get(cacheKey)

    alt Cache Hit
        RedisCache-->>CompanyService: CachedResult
    else Cache Miss
        CompanyService->>CompanyRepo: findByNameContaining(keyword, cursor, size)
        CompanyRepo-->>CompanyService: List<Company>

        CompanyService->>CompanyService: calculateCursors()
        CompanyService->>RedisCache: set(cacheKey, result, TTL=10min)
    end

    CompanyService-->>CompanyController: CompanyListResponse
    CompanyController-->>Client: 200 OK + Companies
```

- **API 명세:** `GET /companies`
- **권한:** 인증 불필요
- **요청 (Query Parameters):**
  - `keyword` : 검색 키워드
  - `after` : 커서 값
  - `size` : 가져올 데이터 개수 (기본 7)
- **구현 상세:**
  1. 입력값 유효성 검증  
     - `keyword` 길이: 1~20자  
     - 금지 문자(이모티콘 등) 포함 여부  
     - `after` 커서 위변조/손상 검증  
     - `size` 허용 범위/형식 검증
  2. `companies.name` 부분 매칭 검색
  3. `name ASC, id ASC`로 조회
  4. 응답 커서(before/next) 계산
  5. 동일 키워드 반복 검색 캐싱(TTL 10분)
  6. 응답: `id, name, isVerified, createdAt` + 커서

#### 지원 기업 추가 API

- **API 명세:** `POST /companies`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세:**
  - 요청: `company`(기업명)
  - 처리 로직:
    1. 인증/인가
    2. 유효성 검증(길이 1~200, 금지 문자)
    3. `companies.name` UNIQUE로 존재 여부 확인
    4. `is_verified = false`로 저장
    5. `id, name, isVerified` 반환
  - 동시성: DB Unique 제약으로 중복 생성 방지, 존재 시 기존 레코드 반환

### 사용 기술 (Technology Stack)

- **Backend:** Java, Spring Boot
- **Database:** MySQL

</details>

---

<details>
<summary><h2>포지션</h2></summary>

## 설계 및 기술 자료 (Architecture and Technical Documentation)

### 데이터베이스 스키마 (ERD)

- **주요 테이블**:
  - `Position` : 서비스에서 사용하는 희망 포지션 기준 데이터

### API 명세 (API Specifications)

#### 포지션 목록 조회 API

- **API 명세:** `GET /positions`
- **권한:** 권한 불필요
- **구현 상세:**
  - 처리 로직:
    1. `positions` 테이블에서 전체 포지션 목록 조회
    2. 포지션 정보 응답 반환
- **캐싱 적용:** 변경 빈도가 낮으므로 로컬 캐싱 적용

### 사용 기술 (Technology Stack)

- **Backend:** Java, Spring Boot
- **Database:** MySQL

</details>

---

<details>
<summary><h2>S3</h2></summary>

## 설계 및 기술 자료 (Architecture and Technical Documentation)

### 업로드 URL 발급 API

- **API 명세:** `POST /uploads`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세:**
  - **요청 (Request Body):**

```json
{
  "purpose": "CHAT_ATTACHMENT",
  "fileName": "image1.png",
  "contentType": "image/png",
  "fileSize": 123456
}
```

  - **처리 로직:**
    1. 인증/인가 검증
    2. `purpose` 검증 및 목적별 업로드 정책 (`CHAT_ATTACHMENT`, `PROFILE_IMAGE`, `INTERVIEW_AUDIO`)
    3. 파일 정책 검증  
       - 허용 Content-Type / 확장자 검증  
       - 파일 크기 제한 확인
    4. `Uploads` 테이블에 업로드 메타데이터 저장
    5. S3 Presigned URL 생성
    6. `uploadId`, `presignedUrl`, `s3Key`, `expiresAt` 반환

### 업로드 완료 확정 API

- **API 명세:** `PATCH /uploads/{uploadId}`
- **권한:** 로그인한 사용자 (`IsAuthenticatedUser`)
- **구현 상세:**
  - **요청 (Request Body):**

```json
{
  "etag": "string",
  "fileSize": 123456
}
```

  - **처리 로직:**
    1. 인증/인가 검증
    2. 업로드 레코드 무결성 검증  
       - uploadId 존재 여부  
       - `owner_user_id` == 요청 `user_id`  
       - `status` == `PENDING`  
       - `expires_at` 만료 여부
    3. S3 HEAD 요청으로 객체 존재 확인  
       - ETag 기반 검증: 클라이언트가 S3 업로드 후 받은 ETag를 서버로 전달
    4. 검증 성공 시 상태 변경  
       - `status`를 `UPLOADED`로 업데이트  
       - `uploaded_at` 기록
    5. 업로드 완료 응답 반환(필요 시 `attachment_id` 포함)

</details>
