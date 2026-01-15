# 시스템 아키텍처
### 아키텍처 다이어그램

> 추가 예정

### 기술 스택 요약표
**Frontend**
- Language : JavaScript
- Framework : React
- Build Tool : Vite
- Styling : Tailwind css

**Backend**
- Language : Java 21
- Framework : Spring Boot
- Build Tool : Gradle
- ORM/DB Access : Spring Data JPA, QueryDSL

- MessageQueue : Redis pub/sub, RabbitMQ
- Cache : Redis

**Database**
- RDBMS : MySQL
- NoSQL : 

**Observability**
- Metrics : Prometheus + Grafana

**Security**
- Auth : OAuth, JWT + Refresh Token
- Secret: 

# 기술 의사결정

### Java 21

| **비교군** | **이전 버전과 비교해서 어떤 점이 달라졌는가?** |
| --- | --- |
| 25 | - 유연한 생성자 본문 (`super()` 호출 이전 로직 추가 가능) <br/> - 모듈 임포트 선언 (`import module java.base;`) <br/> - Scope Values <br/> - Switch문에서 기본 자료형 사용 가능 |
| 21 | - Virtual Thread 추가 <br/> - Generation ZGC 개선 <br/> - Switch 패턴 매칭 |
| 17 | - Record <br/> - Sealed Class |


### Spring Boot 3.5

| **비교군** | 자바 버전 (최적 / 지원) | 이전 버전과 비교해서 어떤 점이 달라졌는가? |
| --- | --- | --- |
| 4.0.x | 25 / 17+ | - Spring Framework 7 기반 <br /> - Jakarta EE 11 + Servlet 6.1 베이스라인 사용 <br /> - Spring Boot 코드베이스 모듈화 <br /> - 기존 deprecated 클래스, 메서드, 프로퍼티 정리 <br /> - API 버저닝 지원 |
| 3.5.x | 17+ |  |

**선정 이유**
- 본 프로젝트는 장기간 가져가는 프로젝트가 아니므로 신규 메이저 버전을 도입하여 호환성 이슈, 레퍼런스 부족 리스크를 최소화하고자 함
- Java 21과 Spring Boot 3.5는 충분히 최신 기능을 제공하면서도 생태계 호환성과 운영 안정성이 검증되어 기능 구현과 품질 개선에 집중할 수 있으리라 예상하여 채택

### WebSocket, SSE
**선정 이유**
- 포지션별 단체 채팅에서 요구하는 효율적인 저지연, 양방향 데이터 통신을 위해 WebSocket 채택
- 알림은 양방향 연결이 아닌 단방향 연결로 충분하므로 SSE 선택

**예상되는 트레이드오프**
- WebSocket(raw 기준), SSE는 커스텀 헤더를 지원하지 않으므로 인증/인가 방식 강구 필요

| **후보군** | **특성** | **장점** | **단점** |
| --- | --- | --- | --- |
| WebSocket | - 양방향 (서버 ↔ 클라이언트) <br/> - HTTP handshake 후 양방향 풀듀플렉스 TCP 연결 유지 | - 셋 중 제일 효율적 <br/> - 소켓 커넥션을 유지하여 양방향 통신을 가능하게 함 |  |
| SSE | - 단방향 (서버 → 클라이언트) | - 실시간성이 높음 <br/> - Polling에 비해 서버 부하 부담 적음 | - 비효율적 |
| Long Polling | - 요청 → 대기 → 응답, 대기를 길게 가져가는 방식 | - Polling보다 서버 부담 감소 | - 이벤트 시간 간격이 좁다면 polling과 차이 X <br/> - 다수의 클라이언트에게 이벤트가 동시 발생하면 서버 부담 급증 |
| Polling | - 일정 주기로 클라이언트가 요청 후 서버가 응답 |  | - 클라이언트가 request를 서버로 계속 보내서 클라이언트가 많아지면 서버 부담 급증 <br/> - HTTP 오버헤드 발생 (HTTP request connection을 맺고 끊는 것 자체가 부담) <br/> - 실시간 정도의 빠른 응답을 기대하기 어려움 |

### STOMP
**선정 이유**
- 메시지 라우팅 및 모델을 표준화하여 구조를 일관되게 가져가기 위함
- Spring Messaging 기반의 STOMP 지원이 내장되어 있어 구현 및 유지보수 용이

**예상되는 트레이드오프**
- 미사용 프로토콜로 인한 러닝커브 존재
- STOMP 프레임/헤더로 인한 메시지 오버헤드 증가 가능

| **후보군** | **특성** | **장점** | **단점** |
| --- | --- | --- | --- |
| STOMP | - 텍스트 기반 메시징 프로토콜 <br /> - command, header, body로 규격화된 형식 보유 | - 핸들러, 형식, 프로토콜을 지정할 필요 없게 됨 <br /> - 스프링부트에서 어노테이션을 통해 지원 | - 프레임과 헤더가 있어 오버헤드 증가 |
| Custom JSON | - 개발자가 직접 정의한 JSON 포맷 사용(type, payload, requestId 등) <br /> - 스키마, 버전, 에러코드, ACK 등을 직접 설계 | - 서비스 요구사항에 맞춘 최소 스펙만을 구현 가능 <br /> - 불필요한 기능을 제거해 오버헤드 최소화 가능 | - 개발자가 일일이 포맷을 구현해야 함 <br /> - 클라이언트와 서버 간의 호환성(버전) 관리가 어려운 편 <br /> - 테스트 및 디버깅비용 증가 |

### Redis Pub/Sub, RabbitMQ

**선정 이유**
- 채팅방 메시지를 다중 서버 내에서 fan-out 하기 위한 용도로는 Redis Pub/Sub
- AI API 서버로 보낼 작업 queueing을 위해서는 RabbitMQ

**예상되는 트레이드오프**
- 진행 중

| **후보군** | **특성** | **장점** | **단점** |
| --- | --- | --- | --- |
| Kafka | - 분산 이벤트 스트리밍 플랫폼 <br /> - Topic을 파티션으로 분할해 append-only로 기록 <br /> - 파티션 내 순서 보장 <br /> - Consumer는 오프셋 기반으로 데이터를 읽고 Retention 정책에 따라 데이터 일정 기간 보관 및 재처리 가능 <br /> - 이벤트 브로커 | - 이벤트 재처리/재구축 <br /> - 분산 시스템을 기준으로 설계되었기에 분산, 복제 구성 쉬움 <br /> - 여러 Consumer-group이 동일 토픽을 독립적으로 소비 가능 | - fan-out 용도로 사용하고자 한다면 Consumer group 및 구독 구조를 추가 설계해야 함 |
| RabbitMQ | - AMQP 기반 메시지 브로커 <br /> - Producer message를 exchange에서 publish, binding/라우팅 규칙으로 queue로 전달 <br /> - Consumer가 이벤트를 가져간 뒤 ACK를 보내면 큐에서 제거 | - ACK 기반 메시지 처리 완료 <br /> - DLX/DLQ | - 미바인딩, 라우팅 설정 오류 시 메시지 유실 가능 |
| Redis Pub/Sub | - 실시간 채널 브로드 캐스트 <br /> - Publish 시점에 구독 중인 상대에게 즉시 전달 <br /> - 휘발성 | - 브로드캐스트가 매우 간단, 빠름 <br /> - 구성 및 개발 난이도가 쉬움 | - 메시지 내구성/재처리/백프레셔 등의 운영 기능 부재 |
| Redis Streams | - Redis 내구성 스트림 <br /> - 로그 누적 <br /> - 나중에 읽기나 재처리 가능 |  |  |
| AWS SQS | - AWS managed queue service <br /> - 두 종류의 큐가 있음 (Standard Queue, FIFO Queue) <br /> - Standard Queue : at-least-once 전달 <br /> - FIFO Queue : 순서 보장, 중복 제거 <br /> - Visibility Timeout : 메시지가 보내지는 순간 숨김 처리 | - 운영 부담 낮음 <br /> - 높은 내구성 및 가용성 | - 비용 <br /> - AWS 종속 <br /> - 여러 소비자에게 동시 브로드캐스트 원하는 경우 추가 구현 필요 <br /> - Standard는 순서 완전 보장 불가능 <br /> - FIFO는 처리량과 제약 존재 

### Redis

**선정 이유**
- 캐싱

**예상되는 트레이드오프**
- 진행 중

