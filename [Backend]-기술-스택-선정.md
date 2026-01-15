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

**Database**
- RDBMS : 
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



### Redis

**선정 이유**
- 캐싱

**예상되는 트레이드오프**
- 진행 중

