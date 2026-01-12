# ERD

### [ERD 링크](https://www.erdcloud.com/d/fFy2s9YfTvpeert8p)
<img width="1000" height="519" alt="Copy of team15 ERD (1)" src="https://github.com/user-attachments/assets/6ee49a5e-437e-4bd9-a6f7-4fdec5629f87" />


# User

- **테이블 정의서:**
    - User 테이블은 서비스 사용자 기본 정보(이름, 전화번호, 프로필 이미지)와 계정 상태(활성/차단/탈퇴)를 관리한다.
    - 사용자는 가입 시 희망 포지션을 선택하며, 해당 포지션은 `position_id` 를 통해 `Positions` 테이블을 참조한다.
    - User 테이블은 인증(Auth), 채팅, 이력서, 알림 등 서비스 전반의 기준 엔티티로 사용된다.

| **필드명** | **데이터 타입** | **제약 조건** | **설명** | **PK/FK** | 설계 근거 및 특이사항 |
| --- | --- | --- | --- | --- | --- |
| id | BIGINT | AUTO_INCREMENT | 사용자 레코드 고유 식별자 | PK |  |
| position_id | BIGINT | NOT NULL | 사용자가 선택한 희망 포지션 참조 | FK (Position) | 희망 포지션은 필수 선택 |
| name | VARCHAR(10) | NOT NULL | 사용자 이름 |  | 서비스 정책: 한글/영문 2~10자,  공백만 입력 불가 |
| phone | VARCHAR(20) | NULL | 전화 번호 |  | 국제번호 저장을 고려해 VARCHAR(20) |
| profile_image_url | VARCHAR(1024) | NULL | 프로필 이미지 URL |  | 외부 스토리지(S3) 연동, 이미지 바이너리는 외부 저장소에 두고 URL만 저장하는 것이 비용/성능/확장성에 유리 |
| status | VARCHAR(255) | NOT NULL | 사용자 상태(활성화, 차단, 비활성화(탈퇴)) |  | ENUM(active, blocked, inactive) |
| created_at | TIMESTAMP | NOT NULL | 계정 생성 일자 |  | 생성 일자 |
| updated_at | TIMESTAMP | NULL | 계정 정보 갱신 일자 |  | 갱신 일자 |
| deleted_at | TIMESTAMP | NULL | 계정 비활성화 일자 |  | 계정을 탈퇴한 경우 deleted_at 업데이트(soft delete) |

### Index

| **인덱스 종류** | **인덱스 거는 컬럼들** | **설계 근거** |
| --- | --- | --- |
|  |  |  |

# Auth

- **테이블 정의서:**
    - Auth 테이블은 사용자 `User`의 OAuth 인증 정보를 저장한다.
    - OAuth 로그인/토큰 기반 Provider API 호출을 위해 Provider 계정 식별자와 인증 토큰 정보를 관리하며, 사용자와는 1:1 관계로 연결된다.

| **필드명** | **데이터 타입** | **제약 조건** | **기능적 역할** | **PK/FK** | 설계 근거 및 특이사항 |
| --- | --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | Auth 고유 식별자 | PK | AUTO_INCREMENT |
| user_id | BIGINT | NOT NULL, UNIQUE | 사용자 식별자 | FK (User) | User 1명당 Auth 1개(1:1)를 강제하기 위해 UNIQUE를 부여, 로그인 콜백 처리 시 user 단위로 Auth를 즉시 찾을 수 있어 조인 비용이 낮음 |
| provider | VARCHAR(255) | NOT NULL | Oauth 제공자 |  | ENUM(github) |
| provider_user_id | VARCHAR(255) | NOT NULL | Provider에서 제공하는 유저의 고유한 ID (Github에서 제공하는 고유한 숫자 ID) |  | username 변경 가능성 대비, 불변 식별자로 사용(중복 가입 방지 기준) |
| provider_username | VARCHAR(255) | NULL | Provider에서 제공하는 유저의 변경 가능한 ID (Github의 username을 위해 생성) |  | UI 표기/레포 조회 시 사용되는 값, 유저의 변경으로 값이 달라질 수 있음 |
| access_token | TEXT 혹은 VARBINARY 혹은 BLOB | NOT NULL | Github API 호출용 토큰 |  | 평문 저장 금지 |
| token_scopes | JSON | NULL | 토큰 권한 범위 |  | 운영/디버깅 목적 |
| token_expires_at | TIMESTAMP | NULL | 토큰 만료일자 |  | 만료 시 재인증/재발급 로직 기준 |
| created_at | TIMESTAMP | NOT NULL | 생성 일자 |  | 생성 일자 |
| updated_at | TIMESTAMP | NULL | 갱신 일자 |  | 갱신 일자 |

### Index

| **인덱스 종류** | **인덱스 거는 컬럼들** | **설계 근거** |
| --- | --- | --- |
| UNIQUE INDEX | `(provider, provider_user_id)` | 동일한 Provider 중복 가입 방지  |

# Refresh_Token

- **테이블 정의서:**
    - Refresh_tokens 테이블은 사용자 로그인 세션 유지를 위한 Refresh Token 관리를 담당한다.
    - Refresh token으로 새 Access token을 요청한 경우, 해당 Refresh Token은 만료시키고 새 Refresh Token을 발급하여 Refresh Token 탈취를 방지한다.
    - Refresh Token은 원문을 저장하지 않고 해시(token_hash)로 저장하며, 만료(로그아웃) 시점을 기록해 토큰 재발급 및 강제 로그아웃 처리를 지원한다.
    - Users와는 1:N 테이블(유저 1명이 여러 기기/브라우저에서 로그인 가능)이다.

| **필드명** | **데이터 타입** | **제약 조건** | **기능적 역할** | **PK/FK** | 설계 근거 및 특이사항 |
| --- | --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | Refresh Token 고유 식별자 | PK | AUTO_INCREMENT 사용 |
| user_id | BIGINT | NOT NULL | 사용자 식별 | FK(User) | 한 사용자가 여러 토큰을 가질 수 있어 UNIQUE 미적용(1:N) |
| token_hash | VARCHAR(255) | NOT NULL, UNIQUE | Refresh Token 원문 해시값 |  | 원문이 아닌 해시로 저장 |
| expires_at | TIMESTAMP | NOT NULL | 만료 일자 |  | refresh token 유효기간 종료 시각. 만료된 토큰은 재발급에 사용할 수 없으며 재로그인이 필요 |
| revoked_at | TIMESTAMP | NULL | 무효화 일자 |  | 로그아웃 등으로 서버가 토큰을 강제로 무효화한 시각. 만료 전이라도 revoked_at이 존재하면 재발급을 거절 |
| created_at | TIMESTAMP | NOT NULL | 발급 일자 |  | 발급 일자 |

### Index

| **인덱스 종류** | **인덱스 거는 컬럼들** | **설계 근거** |
| --- | --- | --- |
| UNIQUE INDEX | `(token_hash)` | 유저 토큰 검증 시 조회 |
| NON-UNIQUE INDEX | `(expires_at)` | 만료 토큰 정리 배치 처리 |
| NON-UNIQUE INDEX | `(revoked_at)` | 무효화 토큰 정리 배치 처리 |
| NON-UNIQUE INDEX | `(user_id, revoked_at)` | 사용자 전체 로그아웃/차단 처리 성능 최적화 |

# Policy_Agreement

- 테이블 정의서:
    - PolicyAgreements 테이블은 사용자의 약관/정책 동의 이력을 저장한다.
    - 사용자가 어떤 정책(종류/버전)에 언제 동의했는지 기록하여 법적/운영적 근거를 남기며, 정책 버전이 업데이트되어도 과거 동의 이력을 보존할 수 있도록 설계한다.

| **필드명** | **데이터 타입** | **제약 조건** | **기능적 역할** | **PK/FK** | 설계 근거 및 특이사항 |
| --- | --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | 동의 이력 식별자 | PK | AUTO_INCREMENT |
| user_id | BIGINT | NOT NULL | 사용자 식별자 | FK (User) | 사용자별 동의 이력 관리 |
| document | VARCHAR(1024) | NOT NULL | 약관 본문 링크 |  | 약관 파일은 S3에 저장하므로 해당 링크 |
| policy_type | VARCHAR(30) | NOT NULL | 약관 종류 (개인정보 보호, 기타) |  |  |
| policy_version | VARCHAR(60) | NOT NULL | 약관 버전 |  | 버전별 동의 이력 보존 |
| agreed_at | TIMESTAMP | NULL | 동의 일자 |  | 동의 시점 |
| created_at | TIMESTAMP | NOT NULL | 생성 일자 |  | 생성 시점 |

### Index

| **인덱스 종류** | **인덱스 거는 컬럼들** | **설계 근거** |
| --- | --- | --- |
| UNIQUE INDEX | `(user_id, policy_type, policy_version)` | 동일 버전/타입 약관의 중복 동의 방지 |

# Resume

- **테이블 정의서:**
    - Resumes 테이블은 사용자별 이력서 정보를 관리한다.
    - 실제 이력서 내용은 `ResumeVersions`에서 관리하며, Resumes는 사용자에게 보이는 이력서 목록, 정렬, 식별 기준으로 활용된다.

| **필드명** | **데이터 타입** | **제약 조건** | **기능적 역할** | **PK/FK** | 설계 근거 및 특이사항 |
| --- | --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | 이력서 식별자 | PK | AUTO_INCREMENT |
| user_id | BIGINT | NOT NULL | 이력서 소유자 | FK (User) |  |
| position_id | BIGINT | NOT NULL | 이력서 생성 시 작성했던 희망 포지션 | FK (Positions) |  |
| company_id | BIGINT | NULL | 이력서 생성 시 작성했던 지원 기업 | FK (Companies) |  |
| name | VARCHAR(30) | NOT NULL | 이력서명 |  | 이력서 카드 제목이므로 짧게 제한 |
| created_at | TIMESTAMP | NOT NULL | 생성 일자 |  | 생성 일자 |
| updated_at | TIMESTAMP | NOT NULL | 갱신 일자 |  | 최초 생성 시 `created_at`과 동일 값으로 설정 |
| current_version_no | INT | NULL | 최신 resume version no |  |  |

### Index

| **인덱스 종류** | **인덱스 거는 컬럼들** | **설계 근거** |
| --- | --- | --- |
| NON-UNIQUE INDEX | `(user_id, updated_at)` | 최근 업데이트순 조회 |
| NON-UNIQUE INDEX | `(user_id, resume_name)` | 이력서명 순 조회 |

# Resume_Version

- **테이블 정의서:**
    - ResumeVersions 테이블은 특정 이력서의 본문(content)과 AI 생성, 수정 작업의 진행 상태를 저장한다. 이력서 생성은 시간이 소요될 수 있으므로, 상태를 관리하여 생성 중 화면(로딩), 완료 알림, 실패 처리 등을 지원한다. 저장하지 않거나 수정 전의 이력서 본문을 다시 가져올 수 있으므로, 단일 레코드 갱신 대신 버전 테이블로 분리해 생성 결과를 이력으로 남긴다.

| **필드명** | **데이터 타입** | **제약 조건** | **기능적 역할** | **PK/FK** | 설계 근거 및 특이사항 |
| --- | --- | --- | --- | --- | --- |
| id | BIGINT | AUTO_INCREMENT | 버전 식별자 | PK |  |
| resume_id | BIGINT | NOT NULL | 상위 이력서 | FK (Resumes) | 이력서별 버전 묶음을 보장하기 위해 필요 |
| version_no | INT | NOT NULL | 버전 번호 |  | 이력서 내 버전 순서 식별을 위해 필요 |
| status | VARCHAR(255) | NULL | 이력서 상태(처리 대기 중, AI 생성 혹은 수정 중, 성공, 실패, 저장 전) |  | ENUM(queued, processing, succeeded, failed, draft) |
| content | JSON | NULL | 이력서 본문 |  | AI 수정/렌더링/필드 확장을 위해 JSON 선택이 유리 |
| ai_task_id | VARCHAR(36) | NULL | AI 작업 식별자 |  |  |
| error_log | TEXT | NULL | AI 작업 실패 원인 |  | AI 작업 에러 발생 시 에러 로그 작성, status = failed 일 때만 해당 필드 작성 |
| started_at | TIMESTAMP | NULL | AI 처리 시작 일자 |  | 운영 (처리 시간 측정) |
| finished_at | TIMESTAMP | NULL | AI 처리 종료 일자 |  | 운영 (처리 시간 측정) |
| committed_at | TIMESTAMP | NULL | 저장 일자(최종 저장) |  | 최종 저장 여부 판단 |
| created_at | TIMESTAMP | NOT NULL | 생성 일자 |  | 생성 일자 |
| updated_at | TIMESTAMP | NULL | 갱신 일자 |  | 갱신 일자 |

### Index

| **인덱스 종류** | **인덱스 거는 컬럼들** | **설계 근거** |
| --- | --- | --- |
| UNIQUE INDEX | `(resume_id, version_no)`  | 한 이력서의 중복 버전 번호 방지 |

# Resume_Version_Message

- **테이블 정의서:**
    - Resume_Version에서 유저가 수정을 위해 AI와 나눈 대화 내역을 저장한다.

| **필드명** | **데이터 타입** | **제약 조건** | **기능적 역할** | **PK/FK** | 설계 근거 및 특이사항 |
| --- | --- | --- | --- | --- | --- |
| id | BIGINT | AUTO_INCREMENT | 버전 식별자 | PK |  |
| resume_version_id | BIGINT | NOT NULL | 상위 이력서 | FK (Resume_Version) | 이력서 버전별 채팅을 저장하기 위함 |
| turn_no | INT | NOT NULL | 순번 |  | 질문 답변 답변 순서가 깨지지 않기 위해 필요 |
| question | TEXT | NOT NULL | 질문 |  |  |
| answer | TEXT | NULL | 답변 |  |  |
| ai_task_id | TEXT | NULL | AI 작업 식별자 |  |  |
| created_at | TIMESTAMP | NOT NULL | 생성 일자 |  |  |
| updated_at | TIMESTAMP | NULL | 갱신 일자 |  |  |

### Index

| **인덱스 종류** | **인덱스 거는 컬럼들** | **설계 근거** |
| --- | --- | --- |
| UNIQUE INDEX | `(id, resume_version_id, turn_no)`  | 특정 버전의 이력서의 중복된 채팅 턴 번호 방지 |

# Interview

- **테이블 정의서:**
    - Interview 테이블은 사용자가 진행한 모의 면접 세션의 메타 정보(대상 포지션, 기업, 인터뷰 타입, 세션명)와 세션 운영, 분석을 위한 시간 정보(started_at, ended_at, duration) 및 세션 종료 후 종합 피드백을 저장한다.
    - AI 서버 세션과의 연동을 위해 `ai_session_id`를 저장하여 면접 진행 상태 추적 및 리포트 생성과 연결한다.

| **필드명** | **데이터 타입** | **제약 조건** | **기능적 역할** | **PK/FK** | 설계 근거 및 특이사항 |
| --- | --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | 면접 세션 식별자 | PK | AUTO_INCREMENT |
| user_id | BIGINT | NOT NULL | 면접 소유자 | FK (User) |  |
| position_id | BIGINT | NOT NULL | 모의 면접 진행 시 작성했던 희망 포지션 | FK (Position) |  |
| company_id | BIGINT | NULL | 모의 면접 시작 시 작성했던 지원 기업 | FK (Company) |  |
| name | VARCHAR(30) | NOT NULL | 면접 기록명 |  | 서비스 정책: 중복된 면접 기록명 저장 불가능 |
| interview_type | VARCHAR(255) | NOT NULL | 인터뷰 타입(기술, 인성) |  | 기획: 기술 면접/인성 면접 중 택1, ENUM(technical, behavioral) |
| total_feedback | TEXT | NULL | 면접 종료 후 평가 |  |  |
| ai_session_id | VARCHAR(36) | NULL | AI 서버 세션 아이디 |  | AI 서버와의 세션 매핑/운영 추적을 위해 저장 |
| started_at | TIMESTAMP | NULL | 면접 시작 시간 |  | 리포트 및 분석용 |
| ended_at | TIMESTAMP | NULL | 면접 종료 시간 |  | 상동 |
| created_at | TIMESTAMP | NOT NULL | 생성 일자 |  | 생성 일자 |
| updated_at | TIMESTAMP | NULL | 갱신 일자 |  | 갱신 일자 |
    
### Index

| **인덱스 종류** | **인덱스 거는 컬럼들** | **설계 근거** |
| --- | --- | --- |
| UNIQUE INDEX | `(user_id, name)` | 모의면접명 변경 시 중복 방지 및 확인 |
| NON-UNIQUE INDEX | `(user_id, created_at, interview_type, position_id)` | 필터링 및 최신순 |

# Interview_Message

- 테이블 정의서:
    - InterviewChatting 테이블은 특정 모의 면접 세션(Interview)에서 발생한 질문–답변 단위의 채팅 로그를 저장한다.
    - 각 레코드는 하나의 질문에 대응하며 사용자 답변 입력 방식(TEXT/AUDIO), 답변 내용, 응답 시각을 함께 기록해 면접 진행 화면 렌더링 및 면접 종료 후 분석, 리포트 생성의 원본 데이터로 사용한다.
    - `turn_no`를 별도 컬럼으로 두어, 단순 생성 시간(created_at) 정렬에 의존하지 않고 세션 내 질문–답변 순서를 안정적으로 보장한다.

| **필드명** | **데이터 타입** | **제약 조건** | **기능적 역할** | **PK/FK** | 설계 근거 및 특이사항 |
| --- | --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | 면접 채팅 내 턴 식별자 | PK | AUTO_INCREMENT |
| interview_id | BIGINT | NOT NULL | 소속 면접 세션 | FK (Interview) |  |
| turn_no | INT | NOT NULL | 순번 |  | 질문 답변 순서가 깨지지 않기 위해 필요 |
| question | TEXT | NULL | 질문 |  |  |
| answer_input_type | VARCHAR(255) | NULL | 답변 입력 방식(텍스트, 오디오) |  | ENUM(TEXT, AUDIO) |
| answer | TEXT | NULL | 답변 |  | 질문 저장 시점에는 답변이 없으므로 NULL 허용 |
| asked_at | TIMESTAMP | NOT NULL | 질문 시각  |  |  |
| ai_responded_at | TIMESTAMP | NULL | AI 응답(수신) 시각 |  |  |
| answered_at | TIMESTAMP | NULL | 답변 일자 |  | 사용자 반응 시간(지연/품질) 분석 |
| created_at | TIMESTAMP | NOT NULL | 생성 일자 |  | 생성 일자 |

### Index

| **인덱스 종류** | **인덱스 거는 컬럼들** | **설계 근거** |
| --- | --- | --- |
| UNIQUE INDEX | `(interview_id, turn_no)` | 세션 내 질문 순번 중복 방지 |
| NON-UNIQUE INDEX | `(interview_id, created_at)` | 면접 내역을 생성 순서대로 조회 |

# Company

- 테이블 정의서:
    - Companies 테이블은 서비스에서 지원 기업 정보를 관리하기 위한 기준 테이블이다.
    - 희망 기업 선택 → 기업별 인재상/우대사항을 반영한 이력서/면접 시나리오 생성을 위해, 기업의 인재상(ideal_talent) 과 우대사항(prefered) 을 저장한다.
    - Resumes / Interview 테이블에서 `company_id`로 참조하여 기업 맞춤 생성 기능에 활용한다.

| **필드명** | **데이터 타입** | **제약 조건** | **기능적 역할** | **PK/FK** | 설계 근거 및 특이사항 |
| --- | --- | --- | --- | --- | --- |
| id | BIGINT | AUTO_INCREMENT | 기업 식별자 | PK |  |
| name | VARCHAR(200) | NOT NULL, UNIQUE | 기업명 |  | 회사명 입력을 통해 자동완성/선택하는 UI가 있으므로 NOT NULL, UNIQUE 필요 |
| preferred | TEXT | NULL | 우대사항 |  |  |
| ideal_talent | TEXT | NULL | 인재상 |  |  |
| is_verified | BOOLEAN | NOT NULL | 검증된 회사인지 여부 |  | 유저가 직접 입력한 회사일 경우, is_verified = false로 저장 |
| created_at | TIMESTAMP | NOT NULL | 생성 일자 |  | 생성 일자 |
| updated_at | TIMESTAMP | NOT NULL | 갱신 일자 |  | 갱신 일자, 변경 추적 및 캐시 무효화 |

### Index

| **인덱스 종류** | **인덱스 거는 컬럼들** | **설계 근거** |
| --- | --- | --- |
| UNIQUE INDEX | `(name)` | 동일한 이름의 company 생성 방지, 유저가 새로 추가할 경우 해당 company가 존재하는지 조회 |

# Position_Chat_Chatroom

- 테이블 정의서:
    - Chatroom 테이블은 포지션별 공개 채팅방(총 8개 고정)의 메타데이터를 관리한다.
    - 사용자는 `User.position_id`를 기반으로 해당 포지션 채팅방에 접근하며 채팅방의 기본 정보(채팅방명, 생성 시각)는 Chatroom에서 관리한다.
    - 채팅 메시지 본문은 ChatroomChatting에서 관리하고, Chatroom은 방의 기준 데이터 역할을 한다.

| **필드명** | **데이터 타입** | **제약 조건** | **기능적 역할** | **PK/FK** | 설계 근거 및 특이사항 |
| --- | --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | 채팅방 식별자 | PK | AUTO_INCREMENT |
| position_id | BIGINT | NOT NULL, UNIQUE | 포지션별 공개방 매핑 | FK (Position) | 기획: 포지션별 방 8개 고정 |

# Position_Chat_Username

- 테이블 정의서:
    - 채팅방 내에서 사용자의 익명 표시를 위한 닉네임(익명 번호)을 저장하는 테이블이다.

| **필드명** | **데이터 타입** | **제약 조건** | **기능적 역할** | **PK/FK** | 설계 근거 및 특이사항 |
| --- | --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | 별칭 레코드 식별자 | PK | AUTO_INCREMENT |
| chatroom_id | BIGINT | NOT NULL | 방 식별자 | FK (Position_Chat_Chatroom) | 방 단위로 익명 번호가 부여되므로 FK 필요 |
| user_id | BIGINT | NOT NULL | 유저 아이디 | FK (User) | 유저 단위 별칭 조회 및 답장을 위해 필요 |
| no | INT | NOT NULL | `익명 ${no}번`으로 채팅방 내 닉네임 사용  |  | 익명 번호 |
| created_at | TIMESTAMP | NOT NULL | 생성 일자 |  |  |

### Index

| **인덱스 종류** | **인덱스 거는 컬럼들** | **설계 근거** |
| --- | --- | --- |
| COVERING, UNIQUE INDEX | `(chatroom_id, user_id, no)` | 유저가 방 내에서 유일한 익명 번호를 얻도록 강제 |

# Position_Chat_Message

- 테이블 정의서:
    - 다자 채팅방 내 메시지(텍스트, 답장)를 저장하는 테이블이다.

| **필드명** | **데이터 타입** | **제약 조건** | **기능적 역할** | **PK/FK** | 설계 근거 및 특이사항 |
| --- | --- | --- | --- | --- | --- |
| id | BIGINT | AUTO_INCREMENT | 채팅 메시지 식별자 | PK |  |
| chatroom_id | BIGINT | NOT NULL | 방 식별자 | FK (Position_Chat_Chatroom) |  |
| sender_id | BIGINT | NOT NULL | 발신자 | FK (User) | 작성자 식별/프로필 표시/차단 처리 등에 필요, 유저 탈퇴는 soft delete로 처리하여 메시지는 보존 |
| mention_user_id | BIGINT | NULL | 멘션 하는 메시지인 경우, 멘션하고자 하는 유저 포함 | FK (User) | 기획: 특정 유저 멘션 |
| status | VARCHAR(255) | NOT NULL | 메시지 전송 상태(전송 중, 전송 완료, 실패) |  | ENUM(pending, sent, failed) |
| role | VARCHAR(255) | NOT NULL | 메시지 종류(채팅) |  | ENUM(chat), 추후 확장 가능성: 공지 |
| message_type | VARCHAR(255) | NULL | 메시지 타입(텍스트, 이미지, 텍스트+이미지) |  | ENUM(text, image, mixed), 추후 확장 가능성: 영상 등 |
| message | TEXT | NULL | 보낸 내용 |  |  |
| created_at | TIMESTAMP | NOT NULL | 생성 일자 |  | 수정/삭제가 불가능하므로 updated_at, deleted_at은 구현하지 않음 |

### Index

| **인덱스 종류** | **인덱스 거는 컬럼들** | **설계 근거** |
| --- | --- | --- |
| NON-UNIQUE INDEX | `(chatroom_id, created_at)` | 특정 채팅방 내에서 전송 순서대로 텍스트 메시지를 빠르게 조회 |

# Position_Chat_Attachment

- 테이블 정의서:
    - 다자 채팅방 내 메시지(텍스트를 제외한 첨부 파일)를 저장하는 테이블이다.

| **필드명** | **데이터 타입** | **제약 조건** | **기능적 역할** | **PK/FK** | 설계 근거 및 특이사항 |
| --- | --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | 채팅 첨부파일 식별자 | PK | AUTO_INCREMENT |
| message_id | BIGINT | NOT NULL | 메시지 식별자 | FK (Position_Chat_Message) | 한 메시지에 여러 개 파일 첨부 가능 |
| file_type | VARCHAR(50) | NOT NULL | 첨부 타입 |  | ENUM(image) 추후 video, file 확장 가능 |
| file_url | TEXT | NOT NULL | S3 파일 URL |  | 파일은 S3에 저장하고 DB에는 URL만 저장 |
| order_no | INT | NOT NULL | 첨부 순서 |  | 여러 장 전송 시 표시 순서 보장(0,1,2…) |
| created_at | TIMESTAMP | NOT NULL | 생성 일자 |  | 첨부파일 생성 시각 |

### Index

| **인덱스 종류** | **인덱스 거는 컬럼들** | **설계 근거** |
| --- | --- | --- |
| NON-UNIQUE INDEX | `(message_id, order_no)` | 한 메시지에 속한 첨부를 순서대로 빠르게 조회 |

# Position

- 테이블 정의서:
    - 희망 포지션 기준 데이터(고정)를 관리한다. 포지션별 공개 채팅방, 이력서와 면접 생성에서 포지션의 기준값으로 사용된다.

| **필드명** | **데이터 타입** | **제약 조건** | **기능적 역할** | **PK/FK** | 설계 근거 및 특이사항 |
| --- | --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | 포지션 식별자 | PK | AUTO_INCREMENT |
| name | VARCHAR(80) | NOT NULL, UNIQUE | 포지션명 |  |  |

# Notification

- 테이블 정의서:
    - 사용자에게 발생한 이벤트(이력서 생성/수정 결과, 채팅 답장)를 알림으로 저장하고, 읽음 여부/정렬 기준을 제공한다.

| **필드명** | **데이터 타입** | **제약 조건** | **기능적 역할** | **PK/FK** | 설계 근거 및 특이사항 |
| --- | --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | 알림 식별자 | PK | AUTO_INCREMENT, 공통 알림 row 식별 |
| user_id | BIGINT | NOT NULL | 수신자 | FK (User) |  |
| type | VARCHAR(50) | NOT NULL | 알림 종류(이력서, 채팅) |  | ENUM(resume, chat_reply) |
| payload | JSON | NOT NULL | 알림 내용 |  |  |
| read_at | TIMESTAMP | NULL | 읽음 처리 시각 |  | NULL이면 미확인 |
| created_at | TIMESTAMP | NOT NULL | 생성 일자 |  | 알림함 최신순 정렬 기준 |

### Index

| **인덱스 종류** | **인덱스 거는 컬럼들** | **설계 근거** |
| --- | --- | --- |
| NON-UNIQUE INDEX | `(user_id, created_at)` | 알림 목록 조회 시 시간 순으로 빠르게 조회 |