# 1. 프로젝트 개요 및 기술적 요구사항

## 프로젝트 개요

개발자 취준생을 위한 이력서 및 모의면접, 채팅 플랫폼

## 기능 요구사항

* 깃허브 커밋 로그 분석을 통한 AI 이력서 생성
* AI와의 채팅을 통한 이력서 수정
* 이력서를 통한 AI와의 모의면접
* 모의면접 후 피드백 제공, 복기 가능
* 포지션별 채팅방을 통해 유저간 자유로운 채팅 가능

## 기술적 제약사항

* Github API Rate limit
* LLM latency

# 2. 시스템 아키텍처

## 아키텍처 다이어그램

```mermaid
graph TB
    User([User])

    subgraph "AWS Cloud"
        Route53[Route53<br/>DNS]

        subgraph "Frontend"
            CloudFront[CloudFront CDN]
            S3[S3<br/>Static Hosting]
        end

        ALB[AWS ALB<br/>Load Balancer]

        subgraph "Auto Scaling Group - FastAPI"
            FastAPI1[FastAPI EC2<br/>Python Backend]
            FastAPI2[FastAPI EC2<br/>Python Backend]
        end

        subgraph "Auto Scaling Group - Spring Boot"
            Spring1[Spring Boot EC2<br/>API Server]
            Spring2[Spring Boot EC2<br/>API Server]
        end

        subgraph "Auto Scaling Group - Chat Server"
            Chat1[Chat Server EC2<br/>WebSocket+STOMP]
            Chat2[Chat Server EC2<br/>WebSocket+STOMP]
        end

        Redis[(Redis<br/>Cache + Pub/Sub)]
        MySQL[(MySQL<br/>RDS)]
        MongoDB[(MongoDB<br/>Atlas/EC2)]

        ServiceDiscovery[Service Discovery<br/>AWS Service Discovery]

        subgraph "Runpod Serverless"
            LLMWorker[LLM Worker<br/>GPU Instance]
            STTWorker[STT Worker<br/>GPU Instance]
        end

        RunpodQueue1[Runpod Queue<br/>LLM]
        RunpodQueue2[Runpod Queue<br/>STT]

        LLMApi[LLM API<br/>External]
        VectorDB[(VectorDB<br/>Pinecone/Qdrant)]
    end

    User --> Route53
    Route53 --> CloudFront
    CloudFront --> S3
    CloudFront --> ALB

    ALB --> FastAPI1
    ALB --> FastAPI2
    ALB --> Spring1
    ALB --> Spring2
    ALB --> Chat1
    ALB --> Chat2

    FastAPI1 --> Redis
    FastAPI2 --> Redis
    Spring1 --> Redis
    Spring2 --> Redis
    Chat1 --> Redis
    Chat2 --> Redis

    Spring1 --> MySQL
    Spring2 --> MySQL

    Chat1 --> MongoDB
    Chat2 --> MongoDB

    Spring1 -.-> ServiceDiscovery
    Spring2 -.-> ServiceDiscovery
    Chat1 -.-> ServiceDiscovery
    Chat2 -.-> ServiceDiscovery

    FastAPI1 --> RunpodQueue1
    FastAPI2 --> RunpodQueue1
    Spring1 --> RunpodQueue2
    Spring2 --> RunpodQueue2

    RunpodQueue1 --> LLMWorker
    RunpodQueue2 --> STTWorker

    LLMWorker --> LLMApi
    LLMWorker --> VectorDB

    style CloudFront fill:#ff9999
    style S3 fill:#ff9999
    style FastAPI1 fill:#ffcc99
    style FastAPI2 fill:#ffcc99
    style Spring1 fill:#ffcc99
    style Spring2 fill:#ffcc99
    style Chat1 fill:#ffcc99
    style Chat2 fill:#ffcc99
    style Redis fill:#99ccff
    style MySQL fill:#99ccff
    style MongoDB fill:#99ccff
    style LLMWorker fill:#cc99ff
    style STTWorker fill:#cc99ff

```

## 기술 스택 요약표

### Backend

* Language : Java 21
* Framework : Spring Boot 3.5.x
* Build Tool : Gradle
* ORM : Spring Data JPA, QueryDSL
* Real-time/Notification : WebSocket+STOMP, SSE
* Message Queue : Redis pub/sub, RabbitMQ
* Cache : Redis
* External API Integration : RestClient
* Reliability : Resilience4j
* Rate Limit : Bucket4j+Redis
* Testing : JUnit5+AssertJ+Mockito / REST Assured
* Documentation : Spring REST Docs+Swagger(UI)

### Database

* RDBMS : MySQL
* NoSQL : MongoDB

# 3. 핵심 기술 의사결정

## Language

### Java

**버전 전략**

* 21

| **비교군** | 이전 버전과 비교해서 어떤 점이 달라졌는가?                                                                                                                                                                                                | 기본 GC       |
| ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------- |
| 25      | - 유연한 생성자 본문 (`super()` 호출 이전 로직 추가 가능)<br />- 모듈 임포트 선언 (`import module java.base;`)<br />- Scope Values<br />- Compact Object Headers<br />- AOT CLI Ergonomics / AOT Method Profiling<br />- Generational Shenandoah | G1 GC       |
| 21      | - Virtual Thread 추가<br />- Generation ZGC 개선 (Generational ZGC)<br />- Switch 패턴 매칭<br />- Record Patterns<br />- Sequenced Collections                                                                                 | G1 GC       |
| 17      | - Record<br />- Sealed Class<br />- Strong Encapsulation of JDK Internals<br />- Deprecate Security Manager for Removal                                                                                                 | G1 GC       |
| 11      | - Standard HTTP Client API<br />- Flight Recorder (JFR) 정식 포함<br />- Single-File Source 실행 (`java Hello.java`)<br />- `var` in lambda parameters<br />- ZGC / Epsilon GC (실험적 옵션 포함)                                    | G1 GC       |
| 8       | - Lambda / Method Reference<br />- Stream API<br />- `java.time` (새 날짜/시간 API)<br />- Default Methods (interface)<br />- Optional / CompletableFuture 강화<br />- PermGen 제거 → Metaspace                                  | Parallel GC |

**코틀린과의 차이점**

* Null Safety

  * Java : 변수가 늘 null일 수 있으며 컴파일러가 null 체크를 하지 않아 런타임에 NPE 발생 가능
  * Kotlin : nullable를 통해 null 가능성 명시 → 컴파일 시점에 null 체크
* 가독성
* Data class

  * Java : getter, setter가 필요하면 Lombok을 통해 @Getter, @Setter와 같은 어노테이션 작성 필요
  * Kotlin : Data class를 통해 작성 시 getter, setter 미작성 가능
    컴파일 시 getter, setter가 단순하다면 필드 직접 접근처럼 인라이닝 → 메서드 호출 오버헤드를 줄임
    var도 사용 가능하기에 불변 보장 여부는 개발자가 선택
* Coroutine

  * Java : 기존 Thread<br />  - JVM에서 처리<br />    - OS 레벨의 스레드 스케줄링 사용<br />    - JVM이 처리하므로 개발자가 제어할 수 없음
  * Java : Virtual Thread<br />  - JVM이 플랫폼 스레드에 가상 스레드를 마운트/언마운트 하며 스케줄링
  * Kotlin : Coroutine<br />  - 코루틴 코드를 State machine 형태로 변환 + Dispatcher가 처리<br />  - 애플리케이션 레벨의 스케줄링 = OS/JVM은 단순 함수 호출로 생각, 라이브러리/개발자가 제어 가능

## Framework

### Spring Boot

**버전 전략**

* 3.5.x
* Spring Boot 4.0.x는 최신 버전이므로 레퍼런스 부족에 대한 리스크를 최소화하고 서드파티 라이브러리와의 호환성 이슈를 피하고자 3.5.x 선택

## Build

### Gradle

> 프로젝트 빌드를 수행하는 도구

| **후보군** | **특성**                            | **장점**                                                                                                                                | **단점**                                                  |
| ------- | --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- |
| Gradle  | - Groovy/Kotlin 기반 DSL로 동적 구성 가능  | - 풍부한 레퍼런스<br />- 설정 주입 방식으로 정의하기 때문에 재사용 용이<br />- Groovy 언어를 사용하기에 구조적, 코딩으로 작성한 간결한 정의 가능<br />- 증분 빌드와 캐시를 통해 대규모 프로젝트에서 빌드 시간 단축 | - DSL이 자유로운 만큼 빌드 스크립트가 복잡해지면 유지보수 난이도 상승               |
| Maven   | - 빌드 절차 간소화<br />- pom.xml 파일로 관리 | - 표준화된 lifecycle<br />- 설정이 선언적, 예측 가능                                                                                                | - 특정 플러그인의 설정이 달라 커스텀 빌드 로직이 많아지면 불필요하게 설정이 길어지고 가독성 저하 |

**선정 이유**

* Spring Boot 진영에서 Gradle 사용 비중이 높고 레퍼런스가 풍부
* 증분 빌드, 캐시를 통한 빌드 성능 최적화가 가능하여 개발 생산성을 높일 수 있음

## ORM

### JPA(Hibernate)+Spring Data JPA, QueryDSL

**ORM 도입 이유**

* 도메인을 중심으로 데이터를 다룸
* 객체지향적 데이터 접근을 통해 SQL 작성 최소화
* DB 종속도 감소

**Spring Data JPA 도입 이유**

* Repository 인터페이스 기반으로 CRUD, 페이징 등의 반복되는 코드 최소화
* JPA와 자연스럽게 결합

**Hibernate 도입 이유**

* JPA 구현체 중 레퍼런스가 제일 풍부
* Spring Boot 기본 조합으로 개발, 운영 난이도가 낮음

**QueryDSL 도입 이유**

* 동적 검색 조건을 타입 세이프하게 구성 가능
* 컴파일 타임 체크로 런타임 오류 감소
* DTO Projection을 사용하여 최적화 가능

## Real-time / Notification

### WebSocket / SSE

| **후보군**      | **특성**                                                         | **장점**                                                                                    | **단점**                                                                                                                                         |
| ------------ | -------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| WebSocket    | - 양방향 (서버 ↔ 클라이언트)<br />- HTTP handshake 후 양방향 풀듀플렉스 TCP 연결 유지 | - 셋 중 제일 효율적(HTTP 방식보다 서버 부하가 적음)<br />- 소켓 커넥션을 유지하여 양방향 통신을 가능하게 함                      | - 클라이언트와 서버 지속적인 연결 유지 위해 리소스 사용량 증가<br />- 사용자 연결 많을 때 서버 부담 큼                                                                                |
| SSE          | - 단방향 (서버 → 클라이언트)                                             | - 실시간성이 높음<br />- Polling에 비해 서버 부하 부담 적음<br />- 자동 재연결 기능 내장<br />- WebSocket 보다 구현이 간단함 | - 클라이언트 → 서버 데이터 전송 불가능                                                                                                                        |
| Long Polling | - 요청 → 대기 → 응답, 대기를 길게 가져가는 방식                                 | - Polling보다 서버 부담 감소                                                                      | - 이벤트 시간 간격이 좁다면 polling과 차이 X<br />- 다수의 클라이언트에게 이벤트가 동시 발생하면 서버 부담 급증                                                                        |
| Polling      | - 일정 주기로 클라이언트가 요청 후 서버가 응답                                    |                                                                                           | - 클라이언트가 request를 서버로 계속 보내서 클라이언트가 많아지면 서버 부담 급증<br />- HTTP 오버헤드 발생 (HTTP request connection을 맺고 끊는 것 자체가 부담)<br />- 실시간 정도의 빠른 응답을 기대하기 어려움 |

**선정 이유**

* 포지션별(다자간 단체) 채팅을 위해 효율적이고 저지연, 양방향 데이터 통신을 위해 WebSocket 선택
* 알림은 양방향 연결이 아닌 단방향 연결로 충분하므로 SSE 선택

**예상되는 트레이드오프**

* WebSocket(raw 기준)과 SSE(EventSource 이용시)는 커스텀 헤더를 지원하지 않으므로 인증/인가 방식 강구 필요
* WebSocket<br />  - 쿠키 기반 인증<br />  - 토큰을 쿼리 파라미터로 붙이기
* SSE<br />  - 쿠키 기반 인증<br />  - 토큰을 쿼리 파라미터로 붙이기<br />  - fetch로 스트림을 열어 SSE를 직접 파싱

### STOMP

> 클라이언트 - 브로커가 메시지를 어떤 프레임, 형식, 상호작용으로 주고받을 지를 정의

| **후보군**     | **특성**                                                                                  | **장점**                                                                                     | **단점**                                                                            |
| ----------- | --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------- |
| STOMP       | - 텍스트 기반 메시징 프로토콜<br />- command, header, body로 규격화된 형식 보유                              | - 핸들러, 형식, 프로토콜(메시지 타입 구분, 수신 대상 파악, 데이터 파싱 및 처리)을 지정할 필요 없게 됨<br />- 스프링부트에서 어노테이션을 통해 지원 | - 프레임과 헤더가 있어 오버헤드 증가                                                             |
| Custom JSON | - 개발자가 직접 정의한 JSON 포맷 사용(type, payload, requestId 등)<br />- 스키마, 버전, 에러코드, ACK 등을 직접 설계 | - 서비스 요구사항에 맞춘 최소 스펙만을 구현 가능<br />- 불필요한 기능을 제거해 오버헤드 최소화 가능                               | - 개발자가 일일이 포맷을 구현해야 함<br />- 클라이언트와 서버 간의 호환성(버전) 관리가 어려운 편<br />- 테스트 및 디버깅비용 증가 |

**선정 이유**

* 메시지 라우팅 및 모델을 표준화하여 구조를 일관되게 가져가기 위함
* Spring Messaging 기반의 STOMP 지원이 내장되어 있어 구현 및 유지보수 용이

**예상되는 트레이드오프**

* 사용해보지 않은 프로토콜이라 러닝커브 존재
* STOMP 프레임/헤더로 인한 메시지 오버헤드 증가 가능

**RAW WebSocket과의 차이 (왜 STOMP를 사용해야 하는가?)**

| 차이점                             | WebSocket                      | WebSocket+STOMP                                              |
| ------------------------------- | ------------------------------ | ------------------------------------------------------------ |
| 메시지 구조 표준화                      | - 개발자가 직접 구현 필요                | - Command + Destination 구조가 표준                               |
| 채팅 서비스의 개념을 프로토콜 단위로 어떻게 표현하는가? | - 개발자가 직접 구현 필요                | - 채팅방 = destination(토픽)<br />- 구독/참여 = SUBSCRIBE             |
| 서버가 여러 대일 때의 라우팅, 확장, 운영        | - 메시지 브로커 필요                   | - 메시지 브로커가 필요하지만, destination 기반 pub/sub가 표준이기에 브로커 연동이 더 쉬움 |
| 운영 기능(재전송, ACK, 에러 프레임)         | - 프로토콜 차원의 ACK, 재전송, 에러 프레임 없음 | - ACK 모드 지원<br />- ERROR 프레임, RECIEPT 프레임 존재                 |

## Cache

### Redis

| **후보군**      | **특성**                                     | 사용처                                                      | **단점**                                                  |
| ------------ | ------------------------------------------ | -------------------------------------------------------- | ------------------------------------------------------- |
| HTTP 캐싱 헤더   | - Cache-Control 혹은 ETag를 통해 네트워크 트래픽 절감    | - 동일한 GET 응답을 자주 받아가는 경우                                 | - 서버가 일을 하지 않는 것은 아님, 단순히 네트워크 트래픽을 감소시키기 위한 목적         |
| 애플리케이션 로컬 캐시 | - 에플리케이션 인스턴스 메모리에 저장                      | - 데이터가 거의 안 바뀌는 데이터                                      | - 캐시 정합성 낮음(스케일 아웃 시 인스턴스별로 캐시가 달라짐)<br />- 재시작 시 캐시 소멸 |
| 리모트 캐시       | - 여러 서버 인스턴스가 공유하는 캐시 저장소<br />- TTL 기반 만료 | - 서버가 여러 대일 때 캐시를 공유하기 위해<br />- 카운터, 락과 같은 원자 연산이 필요할 때 | - 캐시 일관성 문제<br />- 운영 복잡도                               |

| **후보군**   | **특성**                                                                     | **장점**                                | **단점**                                                          |
| --------- | -------------------------------------------------------------------------- | ------------------------------------- | --------------------------------------------------------------- |
| Redis     | - 다양한 자료구조, 원자적 연산 지원<br />- 루아 스크립트를 사용하여 명령어 입력 가능<br />- 복제, 클러스터 구성 가능 | - 범용성 높음<br />- 다중 인스턴스 환경에서 공유 캐시 가능 | - 메모리 기반 → 비용, 용량 문제<br />- 핫키, 트래픽 집중 시 병목 발생 가능<br />- 운영 복잡도 |
| Memcached | - 초경량 분산 캐시<br />- 멀티스레드 기반 처리                                             | - 빠르고 가벼움<br />- 운영 난이도 낮음            | - Redis에 비해 기능이 제한적                                             |
| Caffeine  | - 로컬 캐시 라이브러리                                                              | - 네트워크가 없어 가장 빠른 캐시<br />- 구현이 단순     | - 재시작 시 캐시 소멸                                                   |

**선정 이유**

* 캐싱만이 아니라 다양한 상황(레이트리밋 등)에서 범용성이 좋으므로 리모트 캐시로 Redis 사용
* 로컬 캐시는 서버가 확장되는 경우 캐시가 인스턴스별로 분리, 정합성과 운영 복잡도가 증가. 본 서비스에서 로컬 캐시를 적용할 수 있는 데이터 `Position`은 규모가 크지 않아 DB만으로도 충분히 빠르게 처리 가능하다고 판단

**예상되는 트레이드오프**

* Redis 도입으로 인한 운영 복잡도 증가
* 캐시 일관성 문제 (TTL 기반임을 고려하여 무효화 전략 필수)

## Async / Messaging

### RabbitMQ, Redis Pub/Sub

| **후보군**       | **특성**                                                                                                                                                                                                      | **장점**                                                         | **단점**                                                                                                             |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Redis Pub/Sub | - 실시간 채널 브로드 캐스트<br />- Publish 시점에 구독 중인 상대에게 즉시 전달<br />- 휘발성                                                                                                                                             | - 처리 빠름<br />- 처리량 높음<br />- 구성 및 개발 난이도가 쉬움                   | - 메시지 보장 및 순서 보장 없음<br />- 재처리/백프레셔 등의 운영 기능 부재                                                                    |
| RabbitMQ      | - AMQP 기반 메시지 브로커<br />- Consumer가 ACK를 보내면 큐에서 제거                                                                                                                                                          | - 작업 적재, 지연 처리에 적합<br />- 재처리, DLQ 패턴 명확<br />- ACK 기반 메시지 신뢰성 | - 중복 처리 가능성 존재 → 멱등성(idempotency) 설계 필요                                                                            |
| Kafka         | - 분산 이벤트 스트리밍 플랫폼<br />- Topic을 파티션으로 분할해 append-only로 기록<br />- 파티션 내 순서 보장<br />- Consumer는 오프셋 기반으로 데이터를 읽고 Retention 정책에 따라 데이터 일정 기간 보관 및 재처리 가능                                                       | - 이벤트 재처리/재구축<br />- 분산 시스템을 기준으로 설계되었기에 분산, 복제 구성 쉬움          | - fan-out 용도로 사용하고자 한다면 Consumer group 및 구독 구조를 추가 설계해야 함                                                          |
| Redis Streams | - Redis 내구성 스트림<br />- 로그 누적                                                                                                                                                                                | - Pub/Sub 대비 유실 방지 및 재처리 가능                                    | - Redis 기반이므로 대용량, 장기보관 힘듦                                                                                         |
| AWS SQS       | - AWS managed queue service<br />- 두 종류의 큐가 있음 (Standard Queue, FIFO Queue)<br />- Standard Queue : at-least-once 전달<br />- FIFO Queue : 순서 보장, 중복 제거<br />- Visibility Timeout : 메시지가 보내지는 순간 숨김 처리 기반 재처리 | - 운영 부담 낮음<br />- 높은 내구성 및 가용성                                 | - 비용<br />- AWS 종속<br />- 여러 소비자에게 동시 브로드캐스트 원하는 경우 추가 구현 필요<br />- Standard는 순서 완전 보장 불가능<br />- FIFO는 처리량과 제약 존재 |

**선정 이유**

* 채팅방 메시지를 다중 서버 내에서 fan-out 하기 위한 용도로는 Redis Pub/Sub를 채택. 실시간 전달이 중요하며 영속 저장은 DB가 담당하기 때문.
* AI API 서버로 보낼 작업 queueing을 위해서는 처리 완료 보장 및 실패 재시도를 보장하는 RabbitMQ를 채택.

**왜 Kafka가 아닌 Redis pub/sub인가?**
Redis pub/sub를 선택한 핵심 이유는 브로드캐스팅 동작 방식 때문입니다. Redis pub/sub는 특정 채널을 구독하는 모든 subscriber가 발행된 메시지를 수신하지만, Kafka(혹은 Redis Streams)는 동일한 consumer group 내에서 하나의 consumer만 메시지를 수신하는 로드밸런싱 방식으로 동작합니다. 따라서 여러 채팅 서버 인스턴스에 메시지를 동시에 전달하고자 하는 fan-out의 요구사항에 부합하기 위해서는 Redis pub/sub 사용이 Kafka에 비해 낫다고 평가하였습니다.

Redis pub/sub의 특징 중 하나는 메시지 영속성이 없다는 점입니다. 구독자가 연결되어 있지 않을 때 발행된 메시지는 유실되며, 재전송이나 ACK 방식도 제공하지 않습니다. 그러나 현재 설계에서는 메시지가 Redis pub/sub로 발행되기 전, 데이터베이스에 데이터를 먼저 저장하고, 클라이언트가 재연결 시 데이터베이스에서 최신 메시지를 fetch하는 로직을 구현할 예정이므로 Redis pub/sub의 at-most-once 특성으로 인한 메시지 유실이 문제가 되지 않으리라 판단하였습니다.

만약 추후 트래픽이 증가하여 데이터베이스에 쓰기 작업을 하는 것이 병목이 되는 시점이 된다면 Kafka 도입을 고려해보고자 합니다. Kafka를 도입하여 데이터베이스에 저장하기 전, 메시지를 먼저 Kafka에 append 하고 클라이언트에 빠르게 응답한 뒤, 데이터베이스에 저장하는 구조를 고려하고 있습니다. 이러한 설계에서는 데이터베이스 장애 시에도 메시지 수신을 지속할 수 있고 메시지 스트림에 대한 소비가 추가적으로 생겨나는 경우에도 문제가 없을 것으로 예상됩니다. Kafka 도입 시에도 실시간 fan-out은 여전히 Redis Pub/Sub을 유지하거나, Kafka에서 메시지를 수신한 뒤 각 채팅 서버로 전달하는 별도의 fan-out 서비스를 구성할 예정입니다. 즉, Kafka는 영속성과 DB 쓰기 버퍼 역할을 담당하고, fan-out은 별도 레이어가 담당하는 구조입니다.

아래와 같은 방법을 통해 추후 Kafka 도입 시 전환 비용을 최소화할 수 있도록 설계하고자 합니다.
- Kafka 전환 시 발행 구현체만 교체할 수 있도록 메시지 발행 로직 추상화
- Kafka 도입 시 독립 서비스로 추출, 배치 저장 consumer로 전환할 수 있도록 데이터베이스 저장 로직 모듈화

결론적으로, 현재 규모에서는 Redis Pub/Sub 기반 구조가 구현 복잡도, 운영 부담, 그리고 요구사항 충족 측면에서 적절하며, 확장이 필요한 시점에 Kafka를 도입할 수 있도록 설계하였습니다.

**예상되는 트레이드오프**

* Redis Pub/Sub를 사용하면 사용자가 오프라인일 때 실시간 메시지를 놓칠 수 있음<br />  ⇒ 마지막으로 전달받은 메시지 id를 기준으로 DB를 조회해 복구

## External API Integration

### RestClient

> 외부 API 연동

| **후보군**      | **특성**                                                                                    | **장점**                                                     | **단점**                     |
| ------------ | ----------------------------------------------------------------------------------------- | ---------------------------------------------------------- | -------------------------- |
| RestClient   | - Spring Framework 6.1 도입<br />- 블로킹(동기) HTTP Client<br />- Fluent API(체이닝 방식)            | - RestTemplate 대비 확장 포인트, 구성 경험 개선                         | - 블로킹 방식 → 스레드 점유          |
| RestTemplate | - HttpClient를 추상화하여 제공<br />- Header, Content-type 등을 설정하여 외부 API 호출<br />- 멀티스레드, 블로킹 방식 | - 간단하게 Rest 방식으로 API 호출이 가능                                | - 동기 요청 → 스레드 점유           |
| WebClient    | - Spring5부터 도입된 웹 클라이언트 라이브러리<br />- 싱글스레드, 논블로킹 방식                                       | - 비동기 방식을 사용하여 처리량, 확장성 뛰어남<br />- 데이터 스트림을 효과적으로 처리할 수 있음 | - 리액티브(Mono/Flux) 학습 비용 필요 |
| OpenFeign    | - 선언적 웹서비스 클라이언트                                                                          | - 보일러플레이트 최소화, 코드가 간결<br />- 인터페이스, 어노테이션 기반으로 코드 작성이 쉬움   | - 블로킹/동기 호출 → 지연 시 스레드 점유  |

**선정 이유**

* 호출 대상과 엔드포인트가 많지 않아 서비스별 클라이언트 모듈을 만들 필요가 없으며, 짧은 호출이므로 동기여도 문제 없어 RestClient 선택

**예상되는 트레이드오프**

* 외부 API가 느려지는 순간 스레드를 점유하는 시간이 길어져 타임아웃/에러가 발생할 수 있음<br />  ⇒ 타임아웃, 재시도 설정 적절히<br />  ⇒ 서킷 브레이커

## Database

### MySQL

| 비교 기준      | MySQL (InnoDB)                                                                | PostgreSQL                                                                                    |
| ---------- | ----------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| 트랜잭션 및 정합성 | ACID, FK 지원                                                                   | ACID, FK 지원                                                                                   |
| 동시성        | Row 단위 lock + MVCC<br />Serializable (Next-Key lock)                          | Row 단위 lock + MVCC<br />Serializable (SSI, 충돌 감지)                                             |
| JSON 처리    | Binary JSON<br />- 바이너리 인코딩을 통해 파싱된 구조로 저장<br />- 빠름<br />- 필드 오프셋으로 직접 접근 가능 | JSONB+GIN<br />- 바이너리 형태로 저장<br />- 분해된 구조로 저장 → 공백, 키 순서 정규화<br />- GIN 인덱스 = JSON의 키, 값 인덱싱 |
| 커뮤니티 및 생태계 | 스프링 표준                                                                        |                                                                                               |

**선정 이유**

* 서비스의 핵심 도메인은 정합성이 중요한 관계형 데이터이므로 RDB를 사용하되, Spring Boot + JPA 기반으로 생산성이 높은 MySQL을 선택

### MongoDB

> 채팅 메시지<br />  - 채팅은 실시간으로 해야하므로 자주 조회할 가능성이 높은 근시일 내의 데이터는 Redis에 캐시<br />  - 메시지를 전송 시간 순으로 정렬해서 볼 수 있어야 함<br />    - 빠르게 조회할 수 있어야 하기에 시간 순 정렬 인덱싱 필요<br />  - 데이터가 빠르게 늘어날 수 있기에 확장성이 좋아야 함

| **후보군**   | **특성**                                                                                    | **장점**                                                           | **단점**                                          |
| --------- | ----------------------------------------------------------------------------------------- | ---------------------------------------------------------------- | ----------------------------------------------- |
| MongoDB   | - Document Database<br />- 이진 JSON(BSON) 형식을 사용하여 데이터 저장<br />- 단일 문서에 저장한 뒤, BSON 직렬화 가능 | - 중첩 JSON 저장 및 조회에 최적<br />- 다양한 인덱싱 지원                          | - 조인 중심 모델링에서는 불리                               |
| Cassandra | - 분산형 데이터베이스<br />- 키-값 스토어로 저장                                                           | - 수평 확장이 쉬움<br />- 쓰기 성능 강함<br />- 고가용성 (일부 노드가 죽어도 지속적인 서비스 가능) | - 모델링 난이도가 높음<br />- 쿼리 유연성이 낮음<br />- 학습 곡선 높음 |
| ScyllaDB  | - C++로 구현된 Cassandra DB                                                                   | - Cassandra에 비해 빠르고 효율 좋음<br />- 지연시간 안정적<br />- 컴팩션, 메모리 관리 자동화 | - 모델링 난이도가 높음<br />- 쿼리 유연성이 낮음<br />- 학습 곡선 높음 |

**NoSQL 선정 이유**

* 채팅 내역 저장 시에 사용하여 메시지 중심 Document로 자연스럽게 구조를 표현하고자 함
* 연속된 데이터를 한 번에 읽기에 읽기 성능이 RDB에 비해 유리

**MongoDB 선정 이유**

* 채팅 내역 저장 시에 사용하여 메시지 중심 Document로 자연스럽게 구조를 표현하고자 함
* Cassandra, ScyllaDB의 경우 학습 곡선과 설계 난이도를 고려했을 때, 본 프로젝트에서 부적합하다 판단

**예상되는 트레이드오프**

* MongoDB Text Index는 한글 형태소 분석이 부족하므로 메시지 검색에 한계가 있음<br />  ⇒ Elastic Search 등 별도 도입
* 하나의 세션에 메시지가 많이 쌓일 경우 Document 크기가 많이 커짐<br />  - 한 Document당 크기 제한 : 16MB<br />    초과 시 쓰기 실패, 성능 저하 발생 가능<br />  ⇒ Document Pagination 혹은 Referencing Pattern 사용<br />  Pagination == 수평 파티셔닝, Referencing == 정규화

## Reliability / Fault Tolerance

### Resilience4j

> * GitHub API Rate Limit : 인증된 요청 시간당 5,000회, 비인증 시 60회 제한
> * AI API 장애 전파 방지 : AI 서버가 느려지거나 다운될 때 API 서버까지 영향받지 않도록 보호
> * 일시적 네트워크 오류 대응 : 외부 서비스 호출 시 일시적 실패에 대한 자동 재시도 필요

| **후보군**                     | **특성**                                                                                 | **장점**                                                  | **단점**                                          |
| --------------------------- | -------------------------------------------------------------------------------------- | ------------------------------------------------------- | ----------------------------------------------- |
| Resilience4j                | - 외부 API로 인해 서버가 영향 받지 않도록 하는 회복성 라이브러리<br />- 서킷브레이커, 재시도, 타임아웃 강제, Bulkhead(격리) 등 지원 | - 경량 라이브러리<br />- Spring Boot와의 통합 용이<br />- 실시간 메트릭 제공 | - 학습 곡선 존재<br />- 설정이 복잡할 수 있음                  |
| Spring Retry                | - 재시도에 특화된 Spring 라이브러리<br />- Backoff 설정 가능                                           | - 적용이 단순<br />- Spring AOP 기반                           | - Circuit Braker, Bulkhead, RateLimit 같은 패턴 없음  |
| Spring Cloud CircuitBreaker | - Circuit Breaker를 추상화한 레이어                                                            | - 구현체 교체 가능                                             | - 기능은 Circuit Breaker 중심<br />- 실사용 기능은 구현체에 의존 |

**선정 이유**

* Resilience4j를 통해 간편하게 Circuit Breaker, Retry, Rate Limiter, Timeout, Bulkhead 등을 한 번에 관리하기 위함<br />  - Circuit Breaker : AI 서버 다운 시 일정 시간 호출 차단 → API 서버 리소스 보호<br />  - Retry : GitHub API 일시적 오류 시 자동 재시도 (최대 3회, 지수 백오프)<br />  - Rate Limiter : GitHub API Rate Limit 준수<br />  - Timeout : AI API 호출 시 30초 타임아웃 설정 → 무한 대기 방지<br />  - Bulkhead : GitHub API용 스레드 풀 분리 → AI API 장애가 GitHub API에 영향 안 주도록

**예상되는 트레이드오프**

* 초기 설정 복잡도

## Rate Limit

### Bucket4j + Redis

> 사용자별, IP별 요청 제한을 통한 무리한 API 요청 시도 차단

| **후보군**                               | **특성**                                                                             | **장점**                                                | **단점**                |
| ------------------------------------- | ---------------------------------------------------------------------------------- | ----------------------------------------------------- | --------------------- |
| Bucket4j + Redis                      | - Token Bucket 알고리즘 기반 RateLimit 라이브러리<br />- 멀티스레드<br />- 저장소 연동을 통한 분산 환경에서의 확장성 | - 다양한 알고리즘 지원<br />- 다양한 분산 저장소 지원<br />- 동적 설정 변경 가능 | - Redis 등의 외부 저장소 의존성 |
| Spring Cloud Gateway RedisRateLimiter | - Gateway에서 RateLimit 처리<br />- Redis 기반 분산 처리                                     | - API Gateway 레벨에서의 일괄 처리<br />- 백엔드 서비스 부하 감소        | - Gateway에 대한 의존성     |

**선정 이유**

* 분산 환경을 고려했을 때, Redis를 통한 여러 서버 인스턴스 간의 Rate Limit 상태 공유가 필수
* 운영 중 제한 정책 수정이 가능해 재배포가 불필요

**예상되는 트레이드오프**

* Redis 의존성<br />  - Redis 장애 시 Rate Limiting 불가

## Testing

### **JUnit5 + AssertJ + Mockito / REST Assured**

> * 코드 품질 보장
> * 회귀 버그 방지
> * Spring REST docs를 활용한 문서 생성을 위해 API 테스트 필수

**선정 이유**

* Spring Boot에서 기본 지원하는 JUnit5
* AssertJ를 사용하여 Fluent API를 통한 가독성 높은 assertion 기대
* Mockito를 통해 외부 의존성을 Mock으로 대체
* HTTP 요청 및 응답을 코드 레벨에서 검증하기 위해 REST Assured 사용

**예상되는 트레이드오프**

* REST Assured는 실제 서버를 띄워 사용하는 경우 HTTP 요청을 수행하기 때문에 MockMvc보다 느림<br />  ⇒ 테스트 병렬 실행, 컨텍스트 캐싱으로 테스트 수행 시간 단축

## Migration

### Flyway

> DB 스키마 변경(DDL)을 버전 관리하는 마이그레이션 도구

| **후보군**   | **특징**                                                                                            |
| --------- | ------------------------------------------------------------------------------------------------- |
| Flyway    | - 기본적으로 SQL 파일을 사용하여 마이그레이션 작성<br />- 학습 곡선이 낮음                                                   |
| Liquibase | - 스키마 변경을 선언적으로 관리<br />- XML파일을 주로, YAML, JSON, SQL 등의 포맷 지원<br />- 데이터베이스 스냅샷을 통해 현재 상태를 기록, 비교 |

**선정 이유**

* 버전을 통한 스키마 관리
* 배포 및 운영 후 DB 스키마 변경, 이력 관리에 용이
* 일관적인 운영과 개발 환경 유지
* Liquibase는 학습 곡선이 큰 것에 비해 제공하는 고급 기술이 불필요하다고 판단(오버엔지니어링)

## Documentation

### Spring REST Docs + Swagger(UI)

> API 문서화 및 테스트용 라이브러리

| **후보군**          | **특성**                                        | **장점**                                             | **단점**                                     |
| ---------------- | --------------------------------------------- | -------------------------------------------------- | ------------------------------------------ |
| Spring REST Docs | - 통합 테스트를 통과하면 생성된 스니펫으로 문서 빌드                | - 소스 코드에 문서 관련 어노테이션 최소화<br />- 테스트를 강제해서 문서가 정확해짐 | - 미적으로 예쁘지 않음<br />- API를 테스트할 수 있는 기능 미지원 |
| Swagger          | - OpenAPI 표준 스펙 기반<br />- 어노테이션, 스펙 파일로 문서 생성 | - UI 및 탐색성이 좋음<br />- 표준(OpenAPI)                  | - 어노테이션 혹은 설명 갱신 누락 시 실제와 문서가 불일치          |

**선정 이유**

* Spring REST Docs를 사용하여 테스트 코드를 기반으로 한 정확하고 최신의 API 문서를 늘 보장하되, 직접 테스트(try it out)을 해볼 수 없다는 단점을 Swagger UI와 함께 사용하여 보완하고자 함

# 4. Reference

[https://blogs.oracle.com/java/the-arrival-of-java-25?utm_source=chatgpt.com](https://blogs.oracle.com/java/the-arrival-of-java-25)

[https://www.baeldung.com/java-17-new-features?utm_source=chatgpt.com](https://www.baeldung.com/java-17-new-features)

[https://tech.kakaopay.com/post/local-caching-in-distributed-systems/](https://tech.kakaopay.com/post/local-caching-in-distributed-systems/)

[https://docs.spring.io/spring-framework/reference/integration/rest-clients.html](https://docs.spring.io/spring-framework/reference/integration/rest-clients.html)

[https://www.ibm.com/kr-ko/think/topics/message-queues](https://www.ibm.com/kr-ko/think/topics/message-queues)

[https://ywoosang.tistory.com/18](https://ywoosang.tistory.com/18)

[https://tech.kakaopay.com/post/openapi-documentation/](https://tech.kakaopay.com/post/openapi-documentation/)