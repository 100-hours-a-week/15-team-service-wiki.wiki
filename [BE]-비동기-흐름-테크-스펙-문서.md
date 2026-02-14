# 비동기 이벤트 아키텍처 설계 (Asynchronous Event Architecture)

## 개요

### 설계 목적

- 비동기 이벤트 흐름 정의
- 메시지 브로커/큐 사용 방식 구체화
- 비동기 작업(Worker) 로직
- 장애 복구 및 모니터링

### 핵심 요구사항

- 이력서
    - AI 기반 생성/수정 (처리 시간 20초 ~ 5분)
    - 생성/수정 완료 후 알림
- 채팅
    - 실시간 메시징
    - 멘션 시 알림
- 비기능
    - 확장성
    - 장애 복구
    - 데이터 일관성

## 다이어그램

### Architecture Diagram

```mermaid
graph TD
    subgraph Clients
        User[User Browser/App]
    end

    subgraph API_Layer [API & WebSocket Layer]
        WS[WebSocket Server]
        API[API Server]
    end

    subgraph Messaging_Infra [Messaging Infrastructure]
        RMQ{RabbitMQ Exchange}
        Redis((Redis Pub/Sub))
        Outbox[(Outbox Table)]
    end

    subgraph Workers [Event Consumers]
        AI_Worker[AI Job Worker]
        Chat_Writer[Chat DB Writer]
        Mention_Worker[Mention Worker]
        Noti_Worker[Notification Worker]
    end

    subgraph Storage
        MySQL[(MySQL - App/Noti)]
        Mongo[(MongoDB - Chat)]
        DLQ[Dead Letter Queue]
    end

    %% 이력서 흐름
    User -->|이력서 생성/수정| API
    API -->|TX Commit| Outbox
    Outbox -->|Polling| RMQ
    RMQ --> AI_Worker
    AI_Worker -->|Job Completed/Failed| RMQ

    %% 채팅 흐름
    User <-->|WebSocket| WS
    WS -->|1. Publish Confirm| RMQ
    RMQ -->|2. Broadcast| Redis
    Redis -->|3. PSUBSCRIBE| WS
    RMQ --> Chat_Writer
    RMQ --> Mention_Worker
    Mention_Worker -->|Noti Requested| RMQ
    RMQ --> Noti_Worker
    Noti_Worker -->|SSE| User

    %% 공통
    Workers -->|Failure| DLQ
    Chat_Writer --> Mongo
    Noti_Worker --> MySQL
```

### Sequence Diagram

### 채팅

```mermaid
sequenceDiagram
    participant U1 as User A (Sender)
    participant WS as WebSocket Server
    participant RMQ as RabbitMQ
    participant Redis as Redis (Pub/Sub)
    participant DBW as Chat DB Writer (Mongo)
    participant MW as Mention Worker
    participant NW as Notification Worker
    participant U2 as User B (Receiver)

    U1->>WS: 채팅 메시지 전송 (JSON)
    WS->>RMQ: 채팅 메시지 전송 이벤트 발행 (Publish Confirm)
    RMQ-->>WS: Ack (발행 성공 확인)
    
    par 실시간 브로드캐스트
        RMQ->>Redis: 메시지 전달
        Redis->>WS: Room 구독 중인 서버에 전파
        WS->>U2: WebSocket을 통해 실시간 전달
    and 저장 및 분석 (At-least-once)
        RMQ->>DBW: 메시지 전달 (Batch)
        DBW->>DBW: 멱등성 확인 (messageId)
        DBW->>RMQ: Ack
        
        RMQ->>MW: 메시지 전달
        MW->>MW: 멘션 파싱 (@익명...)
        MW->>NW: 알림 생성 이벤트 발행
        MW->>RMQ: Ack
    end

    RMQ->>NW: 알림 요청 수신
    NW->>NW: MySQL 저장 및 SSE 발송
```

### 이력서 생성/수정

```mermaid
sequenceDiagram
    participant U as User
    participant API as API Server
    participant OB as Outbox Publisher
    participant RMQ as RabbitMQ
    participant AIW as AI Job Worker
    participant NW as Notification Worker

    U->>API: 이력서 생성/수정 요청
    Note over API, OB: Transaction Start
    API->>API: 비즈니스 로직 처리
    API->>API: Outbox 레코드 기록 (AIJobRequested)
    Note over API, OB: Transaction Commit
    API-->>U: 요청 접수 응답

    loop 1초 주기 Polling
        OB->>API: SELECT ... FOR UPDATE SKIP LOCKED
        OB->>RMQ: AI 작업 요청 수신 이벤트 발행 (Confirm 방식)
        OB->>API: 상태 변경 (PUBLISHED)
    end

    RMQ->>AIW: 작업 수신 (Prefetch 5)
    AIW->>AIW: AI 서버 작업 처리 후 콜백
    
    alt 작업 성공
        AIW->>RMQ: AI 작업 성공 이벤트 발행
        AIW->>RMQ: Ack
    else 작업 실패 (N회 재시도 후)
        AIW->>RMQ: AI 작업 실패 이벤트 발행
        AIW->>RMQ: Ack (DLQ 이동 가능)
    end

    RMQ->>NW: 작업 결과 수신
    NW->>U: SSE를 통해 최종 상태 알림
```

## 설계 및 기술 자료 (Architecture and Technical Documentation)

## Asynchronous Eventing

### 이력서 이벤트

| Event | Trigger | Consumer | Idempotency | Retry |
| --- | --- | --- | --- | --- |
| AI 작업 요청 수신 | 이력서 생성/수정 요청 TX 커밋(Outbox 기록) | AI Job Worker | jobId | N회 → DLQ |
| AI 작업 성공 | AI 작업 성공 처리 후 발행 | Notification Worker | jobId | N회 → DLQ |
| AI 작업 실패 | AI 작업 실패/타임아웃 판정 후 발행 | Notification Worker | jobId | N회 → DLQ |

### 채팅 이벤트

| Trigger | Producer | Consumer |
| --- | --- | --- |
| WebSocket 메시지 수신 후 RabbitMQ publish-confirm 성공 | WebSocket Server | Chat DB Writer, Mention Worker |
| 멘션 감지 후 알림 요청 | Mention Worker | Notification Worker |
| Redis Pub/Sub 메시지 수신 | Redis | 각 WebSocket Server |

## 이벤트 스키마

```json
{
  "eventId": "이벤트 고유 ID",
  "eventType": "이벤트 타입",
  "occurredAt": "2026-02-13T10:30:15.123Z",
  "producer": "api-server-instance-01",
  "idempotencyKey": "job-xxxxxxxx",
  "payload": {
    // 이벤트별 데이터
  }
}
```

필드 설명:

- `eventId`: 이벤트 고유 ID
- `eventType`: 이벤트 타입 (예: AIJobRequested, ChatMessageSent)
- `occurredAt`: 발생 시각
- `producer`: 발행자를 식별하기 위함
- `idempotencyKey`: 멱등성 키
- `payload`: 이벤트별 데이터

## 메시징 인프라 (Messaging Infrastructure)

### Redis Pub/Sub

- 목적: 실시간 브로드캐스트
- 구독 방식: `PSUBSCRIBE room:*` 형태의 전체 구독
    - 추후 세션이 존재하는 방만 구독하는 동적 구독으로 확장

### RabbitMQ

- 목적
    - 장기 작업(AI)용 작업 큐 및 이벤트 버스(채팅/알림/작업 결과)
    - Consumer 처리 능력에 맞춘 백프레셔, 수동 ACK 기반 유실 방지
- 구성
    - Exchange
        - AI 작업
        - 채팅 이벤트
        - 알림 이벤트
    - Queue
        - AI 작업 큐
        - 채팅 데이터베이스 처리 큐
        - 채팅 멘션 처리 큐
        - 알림 큐
- Publish confirm
    - WebSocket Server 및 Outbox Publisher는 publish-confirm으로 발행 성공 여부 판단
- DLQ/Retry
    - DLX(Dead Letter Exchange)
    - TTL 기반 Retry Queue
    - 헤더 기반 재시도 횟수 판단

### 채팅 라우팅 기준

- 동일한 채팅방 내 채팅 순서 보장 필요
- **샤딩 라우팅** 적용
    - `shard = hash(chatRoomId) % N`
    - 장점: chatRoomId가 항상 동일 shard로 가므로 방 단위 순서 유지 가능
    - 단점: 같은 shard를 여러 방이 공유하므로 Head-of-Line Blocking 가능성 존재

## 워커 설계 (Worker Architecture)

### Outbox Publisher

- 실행 주기: 1초
- 배치 크기: 100개
- 동시성 제어: `SELECT ... FOR UPDATE SKIP LOCKED`
- 정리
    - PUBLISHED/DEAD 상태 레코드 TTL 정책 및 배치 삭제 필요

### AI Job Worker

- Consumer 동시성: 15
- Prefetch: 2
- 타임아웃: 5분
- 재시도: 3회(권장) → DLQ
- 멱등성
    - 동일한 작업이 여러 번 발생하지 않도록 비관적 락 적용

### Chat DB Writer

- 배치: 500개 또는 200ms 중 먼저 달성하는 조건
- 저장소: MongoDB
- 멱등성
    - `messageId` UNIQUE 제약 및 중복 시 무시
- 실패/재시도
    - MongoDB 저장 실패 시 NACK → Retry Queue로 이동
    - 재시도 횟수 초과 시 DLQ

### Mention Worker

- 입력: `ChatMessageSent`
- 역할: 멘션 여부 확인 후 대상 userId 목록 추출 → Notification 저장/발행
- 멱등성
    - `(messageId, userId)` UNIQUE로 중복 방지
- 처리 흐름
    1. 멘션 파싱
    2. MySQL notification 레코드 insert(멱등)
    3. `NotificationRequested` 이벤트 발행
- 실패/재시도
    - MySQL insert 실패: NACK → Retry
    - 발행 실패: publish-confirm 실패 시 재시도(또는 NACK 처리)

### Notification Worker

- 입력: `NotificationRequested`, `AIJobCompleted`, `AIJobFailed`
- 역할
    - MySQL notification 저장(필요 시) + SSE 전송
- 멱등성
    - `jobId` 또는 `(messageId, userId)` 기준 UNIQUE
- SSE 보장 수준
    - Best-effort
    - SSE 전송 실패 시에도 알림 레코드는 MySQL에 남아 “읽지 않은 알림 조회 API”로 복구 가능
- 실패/재시도
    - DB 저장 실패는 재시도 대상
    - SSE 전송 실패는 재시도 여부 선택(보통은 재시도 X 또는 짧은 횟수로 제한)

## Failure Handling & Resilience

### 메시지 유실 방지의 기본 전제

- Producer
    - publish-confirm으로 브로커가 수신을 성공했음을 확인
    - 실패 시 클라이언트에 에러 반환 혹은 outbox 재시도
- Consumer
    - 처리 성공 후 ACK
    - 실패 시 NACK → Retry Queue / DLQ

### Chat DB Writer

저장 실패 후 재시도 시 유실/중복 가능성이 있다.

- 유실 방지
    - 처리 성공 전에는 ACK하지 않음 → 메시지는 큐에 남아 재전달 가능
- 중복 발생 가능
    - 배치 insert가 부분 성공한 뒤 재시도하게 되면 이미 저장된 메시지 레코드가 다시 저장되려 할 수 있음
        
        ⇒ DB 단에서 `messageId` UNIQUE 제약을 걸고 duplicate ignore/upsert를 적용
        
- Poison message 대응
    - 동일 메시지가 반복 실패할 경우 DLQ로 격리
    - DLQ는 운영자가 원인 분석 후 수동 재처리

### 장기 장애(AI Server) 대응

- AI 호출 타임아웃/서킷 브레이커 적용
- 재시도 횟수 제한 및 DLQ 격리

## 이벤트 명세 (Event Specifications)

### 이력서

1. **AI 작업 요청(AIJobRequested)**
    - 발행 시점: 이력서 생성/수정 요청 커밋 후 Outbox 발행
    - Payload:
    
    ```json
    {
      "jobId": "job-xxxxxxxx",
      "jobType": "RESUME_CREATE",
      "userId": 123,
      "resumeId": 123,
      "data": {
        "resume": { },
        "message": "마음에 안 들어. 다시 해줘."
      }
    }
    ```
    
    - Consumer: AI Job Worker
    - 재시도 정책
        - Timeout/Network/5xx: Retry Queue 기반 N회 재시도 후 DLQ
        - 4xx: DLQ
2. **AI 작업 성공(AIJobCompleted)**
    - 발행 시점: AI Job Worker가 성공 처리 후 발행
    - Payload:
    
    ```json
    {
      "jobId": "job-xxxxxxxx",
      "userId": 123,
      "resumeId": 123,
      "versionNo": 5,
      "result": { }
    }
    ```
    
    - Consumer: Notification Worker
3. **AI 작업 실패(AIJobFailed)**
    - 발행 시점: AI Job Worker가 실패/타임아웃 판정 후 발행
    - Payload:
    
    ```json
    {
      "jobId": "job-550e8400",
      "userId": 123,
      "resumeId": 123,
      "failureReason": "AI_TIMEOUT",
      "errorMessage": "AI 서버에서 타임아웃 발생",
      "attemptCount": 3
    }
    ```
    
    - Consumer: Notification Worker

### 채팅

1. **채팅 메시지 전송(ChatMessageSent)**
    - 발행 시점: WebSocket 메시지 수신 후 RabbitMQ publish-confirm 성공 시점
    - Payload:
    
    ```json
    {
      "messageId": "msg-xxxxxxxx",
      "chatRoomId": 1,
      "userId": 1,
      "text": "@익명nn 안녕하세요",
      "mentions": [1],
      "createdAt": "2026-02-13T10:30:15.123Z"
    }
    ```
    
    - Consumer:
        - Chat DB Writer: MongoDB 배치 저장
        - Mention Worker: 멘션 분석 → Notification 저장/발행
    - 라우팅:
        - routingKey: `chat.shard.{i}` (샤딩) 또는 `chat.room.{chatRoomId}`(단일 소비 시)
    - 보장:
        - 저장/멘션: At-least-once
        - 실시간 브로드캐스트(Redis): Best-effort
2. **알림 요청(NotificationRequested)**
    - 발행 시점: Mention Worker가 MySQL 저장 성공 후 발행
    - Payload:
    
    ```json
    {
      "notificationType": "CHAT",
      "messageId": "msg-xxxxxxxx",
      "chatRoomId": 1,
      "targetUserId": 1,
      "senderId": 1,
      "createdAt": "2026-02-13T10:30:15.123Z"
    }
    ```
    
    - Consumer: Notification Worker

## 이외 고려사항 (Other Considerations)

- 분산 추적
    - 클라우드 팀과 논의 필요
- DLQ 처리 프로세스
    - DLQ 메시지 누적 시 알림(Alert)
    - DLQ 리포트(유형/원인/재처리 여부)
    - 재처리: 원인 수정 → DLQ requeue/replay
- Outbox 정리
    - 처리 완료 레코드 배치 삭제/아카이빙
    - DEAD 레코드 운영 프로세스(재발행/폐기 기준)
- MongoDB 확장
    - 백업/복구 정책
    - 샤딩/인덱스 전략(채팅방, 시간 기준)

## 용어 정리

- Outbox: DB 트랜잭션에 이벤트를 기록한 뒤 별도 퍼블리셔로 발행하여 유실을 방지하는 패턴
- Circuit Breaker: 연속 실패 시 추가 요청을 차단하여 장애 전파를 방지
- DLQ: Dead Letter Queue. 재시도 실패한 메시지를 격리하는 저장소
- Exactly-Once: 메시지가 정확히 1번만 처리되는 것을 보장
- At-least-once: 최소 1번 전달/처리 보장(중복 가능)
- Best-effort: 노력하지만 보장은 하지 않음
- SKIP LOCKED: 다른 트랜잭션이 잠근 Row는 건너뛰고 다음 Row를 선택
- RabbitMQ
    - Exchange: 메시지를 라우팅하는 엔티티(direct/topic/fanout 등)
    - Queue: Consumer가 실제로 consume하는 버퍼
    - Binding: Exchange ↔ Queue 연결 규칙
    - Manual ACK: 처리 성공 시에만 ACK하여 유실을 방지
    - Prefetch: Consumer가 한 번에 가져올 수 있는 메시지 수(백프레셔)
    - Publisher Confirm: Producer가 브로커 수신 성공 여부를 확인하는 메커니즘
    - DLX: Dead Letter Exchange. 메시지를 DLQ로 라우팅하는 교환기

# 고민 과정
### Message queue로 RabbitMQ만 사용하는가?

Kafka도 같이 사용하면 더욱 목적에 맞게 기술을 사용할 수 있다.
**각 기술의 특징**
- RabbitMQ : AI 서버 작업 큐
    - 작업을 worker에게 공평하게 분배
    - `Prefetch` 설정을 통해 consumer 처리 능력에 맞춰 제어하여 전달 가능
    - Consumer가 특정 메시지 소비 시 즉시 삭제하기에 다중 consumer로 전달 불가능
- Kafka : 채팅 메시지 브로커
    - 다중 consumer 패턴
    - `Retention`을 통한 메시지 보관/재처리/리플레이 지원
    - `Partition` 기반 순서 보장
하지만 Kafka의 러닝 커브와 채팅 이벤트 트래픽이 크지 않음, 운영 난이도를 고려하여 우선 RabbitMQ로 통일하여 구현해보고자 결정하였다.<br />
→ Kafka를 도입한 경우의 [비동기 아키텍처 흐름 테크스펙 문서](https://www.notion.so/6-2e67d817ab0a805095d1fb3236b6d4b7?pvs=73) 

### 채팅 메시지 전송 순서
1. Redis pub/sub → MQ
    - redis pub/sub는 즉시 완료되므로 지연 시간이 낮을 것으로 예상
    - MQ에서 장애가 발생해도 채팅 전송 자체는 가능
    - **MQ produce 실패 시 화면에는 보이지만 DB에는 저장 X**
2. MQ → Redis pub/sub

    - 데이터 원자성, 일관성, 신뢰성 보장
    - MQ에 매달리게 됨
        - MQ가 느려지면 채팅 자체가 느려지며 MQ 장애 시 채팅 전송 자체가 불가능
            - ⇒ MQ 장애 발생 시 circuit braker 통해서 즉시 fallback 가능하도록 구현
3. WebSocket → MQ, Redis pub/sub 동시 송출
    - 2번으로 구현했을 때 지연을 예상해서 고려해본 아키텍처
    - 지연은 줄어들었을지 몰라도, MQ → DB 저장, Redis pub/sub 브로드캐스팅 두 시스템을 원자적으로 묶을 방법 없음 (2PC 같은 분산 트랜잭션 필요 → 너무 복잡)

### 아웃박스 퍼블리셔 동시성 제어

- 여러 아웃박스 퍼블리셔가 존재할 때, 동일한 컬럼을 읽을 수 있음
1. `SELECT ... FOR UPDATE SKIP LOCKED` 사용 (선택)
    - skip lock이 걸린 행을 자동으로 건너뛰기 때문에 데드락이 발생하지 않고 구현이 단순함
2. 파티션 분리
    - Modulo hashing을 사용하여 특정 아웃박스 퍼블리셔가 처리하는 컬럼을 분리
    - 락 없이 동시성 제어 가능
    - 추후 퍼블리셔 인스턴스 개수가 늘어나면 모듈로 값 변경이 필요
    - 특정 파티션에만 이벤트가 몰릴 수 있음 (핫스팟)
    - 퍼블리셔 인스턴스 장애 시 처리가 지연될 수 있음