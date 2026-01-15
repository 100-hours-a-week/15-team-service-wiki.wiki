
# 1. 컨테이너 구조 다이어그램

<img width="1000" height="1100" alt="Untitled-6" src="https://github.com/user-attachments/assets/f4e613cc-acb5-489c-ba5d-8ce7a31db8ba" />


## 아키텍처 변경사항

v3 서비스로 확장되면서 “채팅 기능”과 함께 “이력서 수정 기능”, “AI 면접 기능” 이 추가되었다. 기존 Spring Boot 서버에서 처리해야 하는 트래픽 수도 확실히 늘어났으며 채팅기능의 트래픽을 담당하기 위해 별도의 서버를 어떻게 할 지 등에 대한 대책이 필요하다.

기존에 설정했던 v3 기준으로 사용자 규모 및 예상 트래픽을 고려하여 설계한다. (가입자 수 3만명 목표 기준)

- MAU = 10000~15000명

| 기능 | 동시요청/1분 (평균/피크) | QPS (평균/피크) |
| --- | --- | --- |
| 이력서 생성 기능 | 18건/- | 0.3/- |
| 이력서 AI Agent 수정 기능 | 50건/100건 | 2.5/5.0 |
| 면접 AI 연습 기능 | 18.75건/37.5건 | 2.5/5.0 |
- 채팅 기능

| 채팅 기능 동시접속자 수용인원 설정 (평균/피크) | 400/1600 명 |
| --- | --- |
| 한 채팅방당 동시접속자 수 (평균/피크) | 50/200 명 (채팅방 8개) |
| 사용자 1명의 MPS (평균/피크) | 0.05/0.5 |
| Ingress MPS | 20/800 (400*0.05/1600*0.5) |
| Egress MPS 추정치 (평균/피크) | 1000/160000 (20*50/800*200) |

### 1. FE 는 Cloudfront + S3로 정적 배포하여 안정적인 배포와 비용 절감

: 기존에 서버 내부 디렉토리 업로드 및 NginX 사용 서빙 방식에서 CloudFront + S3 정적 배포로 변경

- 성능
    - 동일한 단일 서버에서만 제공하면, 사용자가 멀리 있을수록 RTT가 증가함
    - CloudFront는 사용자와 가까운 Edge Location 에서 캐시로 정적파일을 제공하기 때문에 지연시간을 줄일 수 있음
    - 서버 자체의 성능과 잔여 RAM 공간이 정적파일 서빙 성능과 직결되는 문제를 해결 가능
- 가용성/확장성
    - 동일한 단일 서버 NginX 방식은 트래픽 증가 시 별도 확장 설계가 따로 필요하지만 CloudFront + S3는 트래픽 급증에 더 안정적
    - NginX 단일 인스턴스 서빙은 서버 장애가 바로 FE 장애로 이어짐 (SPOF)
    - 정적 리소스 제공이 “서버 컴퓨팅 용량”에 덜 제약을 받으며 CloudFront가 엣지에서 트래픽을 완충할 수 있음
- 배포 편의성
    - 기존에는 서버 접속, 디렉토리 설정, 권한 설정, 덮어쓰기, NginX 재설정/재시작 등의 운영작업이 필요하나,
    - S3+CloudFront는 빌드 산출물을 S3에 업로드하고 CloudFront 캐시 무효화만 취해도 됨
- 과금 비교
    - S3 저장비용 : 1GB 기준 30원/월
    - S3 요청비용 : GET 10만 건당 50원/월
    - CloudFront 전송비용 : 평균 125원/GB = 100만 건당 최대 100원 수준
    - 많아봤자 한달에 만원이 안나오며, 이는 위 장점을 고려헀을 때 충분히 사용할만 함

### 2. AI 모델 서버는 Runpod Serverless로 결정

- 본 서비스의 특성 상 AI 모델은 사용빈도가 낮고, 한번 사용이 무거운 편 (약 60s)
- 빈도가 낮기때문에 호출이 자주 일어나지 않고, AI 모델의 유휴 기간이 길다.
- 과금 이슈
    - 주어진 예산 : 30만원
    - 하지만 일반 Server를 사용한다면, Live server 특성상 개발 및 배포기간인 약 9주동안 계속 서버를 켜두어야 하고, 가장 저렴한 RTX A5000 스펙을 사용하더라도 약 40만원이 과금됨.
    - 하지만 serverless는 “사용시간” 기준으로 과금되기 때문에, 호출빈도가 낮은 우리서비스 특성에 적합함
- 성능 이슈
    - 요청 빈도는 낮지만, 특정 시점에 AI 모델로 트래픽이 몰릴 수 있음
    - 한번 사용 시 LLM 추론 시간이 길게 걸리고, 서버가 busy 상태가 될 수 있음
    - 일반 Runpod Server 사용 시, 동시요청이 많아지면 GPU나 VRAM이 포화상태가 되는 등 서버가 불안정해짐
    - Runpod Serverless를 통해 worker 자동 수평 확장을 통해 안정적인 서버 확보 가능

### 3. 채팅 서버의 분리

: 채팅 서버와 일반 백엔드 API 서버를 분리한다.

- 연결 특성이 다름
    - 일반 BE는 보통 짧은 HTTP 요청-응답이 반복되는 반면, 채팅은 WebSocket처럼 연결을 오래 유지하는 형태가 많고, 동시 접속자가 늘면 연결수가 늘어남
    - 같은 서버에서 처리하면 채팅 연결이 늘어날수록 스레드/커넥션풀과 같은 자원이 잠식됨.
    - 기존 일반 API의 핵심기능 까지 느려지거나 불안정해지며 서버 다운 가능성도 있음
- 부하, 지연상황이 다르고 각각 다르게 대처해야 함
- 채팅 장애가 “서비스 전체 장애”로 번지는 것을 막음
- 데이터 저장 전략도 달라지며, DataBase 분리도 필요.
    - RDB는 기존 일반 BE 서버에만 연결, NoSQL을 새로운 채팅 서버에만 연결

### 4. NginX → ELB로의 변경

- 오토스케일링으로의 확장성 : 수동/스크립트 기반의 오토스케일링이 아닌, AWS 완전 관리형 ELB와 함께 ASG를 설정해 자동으로 손쉽게 오토스케일링 사용 가능
- 무중단배포의 간편화 : 로드밸런서가 배포 흐름을 보장하기 때문에 블루/그린, 롤링, 카나리 배포등의 방식을 수동으로 직접 구현하지 않아도 설정만으로 가능하다.
- 오토스케일링 환경 서비스간 통신 : 오토스케일링 환경에서는 인스턴스가 수시로 켜지고 꺼지면서 IP가 고정이 아닌, 동적으로 바뀌게 되는데 이 상황에서 Internal ELB를 사용하면 서비스간 통신이 원활해진다.
- Target Group 단위로 헬스체크를 자동으로 진행하며, 오토스케일링과 연동되어 비정상 인스턴스의 트래픽 차단과 교체가 자동으로 이루어진다.
- 인증서를 Let’s Encrypt등으로 직접 발급해서 NginX 서버에 설치, 만료 관리, 갱신 관리를 할 필요 없이 ACM을 통해 인증서를 발급받고 ELB에 붙이면 자동 갱신이 가능하다.
- NginX가 리버스 프록시 / 라우팅 / 로드밸런싱 기능으로서 버틸 수 있는 트래픽의 한계가 곧 NginX의 EC2 서버의 한계와 직결된다. 반면 ELB는 AWS 자체의 내부 인프라 기반이기 때문에 대규모 요청도 자동으로 대응한다.

### 5. Redis의 도입

- 일반 BE 서버에 캐싱 목적으로 Redis를 도입한다.
    - 서비스 전체 아키텍처에서 DB 접근에서 주로 병목이 발생하기 쉽다.
    - User 데이터 처럼 쓰기 접근이 적고, 읽기 접근이 많은 데이터의 경우 캐싱을 사용했을 때 효율이 극대화 된다.
    - 다른 API에서 다른 테이블 호출시에 같이 참조되는 경우가 많은 데이터의 경우, 혹은 계산/집계/조인 등 “비싼 쿼리” 결과를 재사용할 수 있는 경우에도 활용할 수 있다.
- 채팅 서버의 다중 인스턴스간 커넥션 유지를 위한 Redis Pub/Sub 기능
    - 채팅 서버를 다중 인스턴스로 설계하게 되면, 서버 간의 연결이 필요함.
    - 같은 채팅방 내부의 인원끼리 채널을 유지하고 발신자의 내용을 즉시 구독자들에게 실시간 전달을 위해 사용
- 다른 대안과의 비교
    - ElastiCache
        - AWS에서 제공하는 관리형 인메모리 캐시로, 사용은 간편하지만, 현시점에서 multi-AZ도 도입하지 않았으며, redis는 터질 위험이 낮고 채팅 전파용, 캐싱용이기 때문에 자동백업의 중요성도 낮다.
        - 반면 과금 기준이 복잡하고 양도 많아서 현시점에선 도입을 하지 않기로 결정, 컨테이너로 직접 관리한다.

### 6. 멀티인스턴스 사용

1. BE API (Spring Boot)
    1. 인스턴스 최소 2개, 오토스케일링 최대 5개 / t4g.medium
    2. 스펙은 v1 기준, 스프링부트 평균 메모리 사용량이 최대 1GB로 예상했었음
    3. v3에 기능추가로인해 스프링부트 자체 메모리 점유만 1GB로 산정
    4. Metaspace, 스레드 스택, 네이티브 메모리 등을 포함한 RSS가 v1 기준 DAU 400명 중 100명 동시 사용(지속 요청 및 연결 유지 = inflight 가정)시 200MB까지 늘어났었음.
    5. v3 기준 DAU 는 최대 3000명, 동시사용자(inflight 가정) 약 750명까지 증가 가능
    6. 오토스케일링이 적용될 예정이므로 한 서버 당 최대 200명까지 수용할 것으로 설정, 400MB까지 늘어날 수 있음
    7. 한 서버에 최대 1.4GB 까지가 가능한 수치, 여기에 OS가 차지 가능한 수치 최대 500MB ~ 1GB, 컨테이너 사용 시 오버헤드, 로그, JVM, GC, 스레드 스택등의 추가 RSS를 고려하면 서버 스펙은 2GB로 부족하므로 4GB가 필요. 동시사용자 750명을 수용하려면 4개의 서버가 더 필요함.
        - 기존에 선정한 t4g계열은 유지, 스펙만 t4g.medium으로 다운그레이드
    8. DAU 3000명 기준 동시 사용자가 1200명까지 모일 수도 있다는 보수적인 전제 하에 최대 6개까지 오토스케일링 상한을 설정
    9. 과금
        - 평시 : 0.0416$/h * 2개 * 6주 = 84$ = 12만원
        - 최대 오토스케일링시 : 12만원 * 5/2 = 30만원
2. FastAPI
    1. 인스턴스 최소 1개, 오토스케일링 최대 3개 / t4g.small
    2. Spring Boot 서버와 달리 FastAPI 서버는 Runpod AI 모델을 호출해야해서 요청당 응답까지의 처리시간이 길다.
    (기존에 가정했던 v3기준 동시처리량은 : 1분간 160건 유지 → Runpod서버상황에 따라 처리시간이 늘어난다면 320건까지 증가 가능)
    3. 하지만, FastAPI의 장점인 `async` 로 호출 시, 이벤트루프 기반으로 1개의 스레드 내부에서도 비동기로 외부 응답을 기다릴 수 있어 “Runpod 응답 대기 지속 시간” 자체로 인한 추가 메모리는 선형적으로 증가하지 않는다. (스레드 1개 + 코루틴 320건 + TCP버퍼 다 합쳐도 150MB를 넘지 않음) 
    4. 나아가, 호출의 수 자체도 일반 BE에서 실제로 AI까지 호출하는 경우는 더 적어서, Spring Boot 서버에서 동시처리하는 건수보다 약 1/2 적다. 
    5. FastAPI 프로세스 자체 메모리는 가벼움. 로직이 Spring Boot에 비하면 거의 없고 모델 Endpoint 호출 작업이 대부분. 대략 200~400MB 정도임
    6. 여기에 OS가 차지 가능한 수치 최대 500MB ~ 1GB 까지 고려해도, FastAPI 서버는 2GB 램의 서버스펙 내에서 해결이 가능하다. 
        - FastAPI는 CPU 연산량이 훨씬적고, 대부분 IO bound job이므로 CPU 스펙은 크게 중요하지 않다.
        - RAM 2GB를 지원하는 t계열 인스턴스 중, 가격이 가장 저렴하고 아키텍처도 Spring Boot와 동일한 t4g.small 을 채택
    7. 하지만 요청당 동기연결 유지에 사용되는 메모리를 제외하더라도, GitHub API 호출 및 커밋로그 필터링 로직이 FastAPI 메모리 위에서 실행되며, 요청마다 커밋로그 데이터나 면접 기록 채팅내역 데이터가 메모리에 임시 저장됨으로 인해 수많은 요청이 몰렸을 때, 이와 같은 임시 메모리들로 인해 OOM 이 발생할 가능성을 완전히 배제할 수는 없으므로, 오토스케일링은 설정이 필요하다. 초기 서버스펙이 2GB로 제한적이고, 잔여 RAM 공간이 약 600MB로 이므로 오토스케일링 인스턴스는 2개만 더 추가해서 최대 3개로 설정하도록 한다.
    8. 과금
        - 평시 : 0.0208$/h * 1개 * 6주 = 21$ = 3만원
        - 최대 오토스케일링 시 : 3 * 3 = 9만원
    
3. Chatting (Spring Boot STOMP)
    1. 인스턴스 최소 2개, 오토스케일링 최대 6개 / t4g.medium
    2. 일반 서버는 고려사항이 QPS/CPU 사용량이 우선이지만
    3. 채팅 서버는 기능 특성상 요청의 개수나 동시 요청을 compute하기 위한 자원 (서버의 CPU 연산량 및 메모리 사용량) 보다 **동시 WebSocket 연결 수**가 곧 리소스(파일디스크립터, 세션, 버퍼, 스레드/이벤트)가 된다. “인스턴스당 **몇 명 동시접속**을 안정적으로 유지할 수 있나”
        - 일반 API는 요청이 끝나면 메모리 점유가 즉시 사라지지만
        - 채팅은 연결이 살아있는 긴 기간 동안 연결당 메모리 사용량이 지속 유지된다.
    4. 또한 메세지 처리량이 중요하다, 보통 채팅의 병목은 “받는 수신”보다 **방 인원에게 뿌리는 전송(팬아웃)**에서 터진다. Ingress MPS 보다 “**Egress MPS**”를 고려
    5. 또한 지연시간에 민감하다. 채팅기능은 “실시간성”이 중요하기 떄문에, 메시지 하나가 전송에 1~2초가 걸린다면 사용자 경험을 훨씬 더 망친다. 평균보다 p95/p99 tail latency가 중요
    6. 채팅 서버의 경우, 서버 내에 소켓 연결 객체, 인증 정보, 구독한 채팅방 목록, 세션 관련 버퍼 등이 저장되어야 하는 stateful한 서버이므로 기존에 연결되었던 유저는 계속 같은 서버에 연결해야 한다. (Sticky 필요, 혹은 state를 외부 공용 redis등에 저장해야함)
    7. 서버스펙
        - 채팅은 CPU보다 네트워크/버퍼/GC 여유가 중요해서 RAM이 중요하다
        - 평균 상황에서 동접은 400개의 연결, Egress 1,000 MPS가 발생한다.
        - 연결당 500KB 가 발생한다고 가정하면 (세션/핸드셰이크 정보, STOMP 구독 정보, 소켓 관련 버퍼) 200개의 연결은 약 100MB 발생, 피크상황에서는 4배까지 증폭
        - Egress 500 MPS는 “초당 500개의 메시지를 전송 시도, 메시지 하나를 1KB로 가정, 평균 버퍼 체류를 0.5초로 가정하면 250KB → 오버헤드 5배 고려시에도 1.25MB로 아주 작지만,
        피크상황에서는 160배까지 증폭될 수 있으며, backlog 대기가 길어지면 훨씬 더 늘어날 수 있다.
        - 평균 상황에서는 인스턴스 1개로도 버티는게 가능할 수 있지만, 피크상황에서 메세지 버퍼에 메세지가 쌓이고 지연이 길어지는 상황까지 고려해 보수적으로 설계할 시, 인스턴스는 6개까지 늘리는 것이 안전하다고 판단
    8. 과금
        - 평시 : 0.0416$/h * 2개 * 6주 = 84$ = 12만원
        - 최대 오토스케일링시 : 12만원 * 3 = 36만원

### 7. MongoDB/RDS/Redis스펙

1. MongoDB (컨테이너)
    1. 메모리에 최적화된 r 계열 인스턴스, 8GB 램 인스턴스로 사용 결정
    2. 과금 이슈로 우선은 AWS DocumentDB가 아닌 EC2에 컨테이너를 띄우기로 결정 (multi AZ, multi 노드, 자동 유지보수, 백업등이 아직은 필요가 없음)
    3. 평균 기준 (Egress 1000 MPS)는 8GB램으로도 안정적이나, 피크 상황 (Egress 160k MPS)이 자주오고, backlog 시간이 길어져서 버퍼에 쌓이는 양이 많아진다면 DB 병목이 심해질 수 있는 위험요소는 존재함
    4. 우선은 위험성에 대해 인지만 해두고, 비용 문제 상 8GB 램으로 진행
2. RDS
    1. db.t4g.medium : 2 vCPU, 4GB RAM, 0.065$/h → 6주 약 10만원 
    2. 채팅과는 다르게 유저 정보, 이력서 정보 등등은 유실되면 치명적임
    3. DB 접근이 아주 자주 일어나는 서비스는 아니고, 저장되는 데이터는 중요도가 높은 데이터임.
    (사용자, 면접 내역, 이력서 목록, 인증 정보)
    4. 높은 DB 스펙이 반드시 요구되지 않으며, 온디맨드 과금량도 많지 않기때문에 요금을 지불하고 충분히 자동백업등을 지원받을 수 있는 자동관리형 서비스를 사용하기로 결정
    
    ⇒ 위 두 DB 인스턴스는 도중에 스케일 업 가능성도 고려 예정. 우선 DB는 항상 켜놔야 하는 특성상 과금에 민감하기 때문에, 사용자가 몰리기 전 초기단계에서는 낮은스펙으로 인프라 구성 후, 이후 서비스 성장 및 부하피크상황 자주 발생 시 각각 인스턴스 스케일 업 예정.
    
3. Redis (컨테이너)
    1. Pub/Sub용 
        - Pub/Sub용 Redis는 Ingress MPS에 비례한다. 이 트래픽을 “구독자 수” 즉, “채팅서버 수”만큼 메시지를 복제해서 보낸다. 피크 기준 800MPS * 6 = 4800MPS
        - Pub/Sub 기능만 쓰는 Redis는 큰 RAM은 필요하지 않다
        - 네트워크 대역폭이 사실 제일 중요하지만, 4800MPS 기준 채팅 메시지가 평균 1KB 라면, 4.8MB/s 가 필요하며, 이 수치는 엄청 고스펙은 아니다.
        - Redis는 기본적으로 단일 스레드로 명령을 처리하므로, publish/sub 처리량이 너무 커지면 CPU가 병목이 될 수 있으므로, burstable한 t4g 사용
        - 2 vCPU / 4GB RAM 를 사용하면 매우 안정적일 것
        - 0.0416$/h * 1개 * 6주 = 42$ = 6만원
    2. 캐싱용 
        - 모든 데이터를 캐싱하지 않고 핫 데이터 일부만 담는 용도이며, 우리 서비스의 DB 규모 자체도 원래 작은 편이며 DB 접근빈도도 높지 않음
        - 1 vCPU / 2GB RAM 사용 : t4g.small : 6주 3만원

### 8. 멀티 AZ 가용성 필요 여부

- multi-AZ를 사용하게 되면 관리포인트도 늘어나고 과금도 2배가 된다, 오토스케일링 옵션도 변경해야 한다. (기존 단일AZ 2개 → 6개 확장이면, 과금 최소화를 위해 AZ2개에 각각 1개 → 3개 확장 하는 등등..)
- RDS도 레플리카 설정이 필요하고 복제DB 운용에 추가적인 리소스가 필요하고, DB 과금 또한 2배가 된다.
- 현재단계에서는 멀티 AZ 까지는 오버 엔지니어링이라고 판단, 단일 AZ에만 배포하는 것으로 결정

### 9. 프라이빗 서브넷의 외부 API 호출

FastAPI의 경우에는 외부 Runpod Serverless 엔드포인트도 호출해야 하며, GitHub API도 호출해야 하나, 프라이빗 서브넷에 위치하고 있다.

호출대상인 GitHubAPI, Runpod이 AWS 서비스가 아니기 때문에 VPC Endpoint는 사용할 수 없고 아래 2방법 중에 한가지를 선택해야 한다.

- NAT GW : 비싸지만 운영/구현이 아주 간편
- Bastion : 싸지만 운영/구현이 아주 복잡, 단일장애포인트가 될 수 있으며, 병목을 유발할 수 있음

<img width="619" height="521" alt="Screenshot 2026-01-15 at 2 25 58 PM" src="https://github.com/user-attachments/assets/fffd211f-01f4-4720-a752-6ab16b39bb8d" />

개발 당시 클라우드 인프라 구현 진척상황에 따라 개발 리소스(시간 및 돈)가 많이 남는다면 1안, 부족하다면 2안을 택하기로 한다.



# 2. Docker 도입 전략

기존의 CommitMe 서비스는 배포 대상 서버도 Web BE, Chat BE, AI BE로 다양했으나 각 환경을 모두 수동으로 환경을 세팅, 의존성을 일일이 수동설치하여 수동배포했으며, 이는 초기단계에서는 빠른배포로 이득을 볼 수 있었지만 서비스가 확장됨에 따라 기능이 많아지고 배포도 잦아지는 상황에서 더이상 적절하지 않았다.

특히 여러 종류의 애플리케이션이 분리되어 돌아가는 서비스의 특성 상 환경설정및 의존성관리에 더욱 많은 인적자원과 리소스가 필요하게 되었고, 수동배포방식은 신규 서버 증설이나 서버 확장등이 쉽지 않아 구조적으로 확장성에 한계가 있었다. 우리는 아래와같은 이유로 도커를 도입하기로 결정했다.

## 1. 도커 도입의 이유

1. 여러 애플리케이션이 결합되어 있는 MSA 구조
    - 본 서비스는 Web Backend 서버, 채팅용 Backend 서버, AI Backend 서버, AI모델 서빙용 GPU inference 서버 4가지 서버가 분리되어 돌아가는 구조다.
    - 각 서버는 모두 실행환경이 다르고 환경변수와 의존성에 대해서 관리포인트도 많다. 복잡한 서버 환경 구조의 관리편의성과 각 애플리케이션 서버의 환경 일관성을 유지하기 위해 도커를 도입한다
    - 서버가 분리된 상태에서 코드를 직접 배포하면, 각 서버마다 `npm install`, `pip install`, `gradle build`를 매번 실행해야 하고 이는 배포 시간을 늦추고 서버 자원을 낭비한다
    - 빌드 서버(GitHub Actions)에서 딱 한 번 빌드한 도커 이미지를 각 서버(BE, AI)가 가져가서 실행만 하는 구조를 만든다. 이는 배포 시간을 수 분에서 수 초로 단축하게 도와준다
2. 하이브리드 클라우드 환경
    - 본 서비스에서 AI를 담당하는 부분은, 로컬 개발환경은 똑같으나 배포환경은 AWS EC2 인스턴스환경으로도 배포하고 Runpod Serverless 환경으로도 배포한다.
3. 서버리스 환경으로의 배포
    - v3 서비스로 변경하면서 Runpod은 Serverless에 AI모델을 띄우게 된다.
    - 대부분의 Serverless 환경이 그렇듯 Runpod Serverless 또한 컨테이너를 기반으로 워커를 띄워 실행된다. 따라서 Docker의 도입은 불가피 하다
4. 배포의 효율성
    - 배포 과정의 완전 자동화 및 빠른 배포가 가능하며, 특정 시점의 환경으로 즉시 롤백이 가능하다.
    - 인적 개입 최소화로 배포 안정성 향상할 수 있고 Docker 이미지 태그를 통해 소스 코드 + 실행 환경을 하나의 버전으로 관리할 수도 있다.
    - 표준화된 컨테이너 기반 CI/CD 운영 체계 확립 가능
5. v3 서비스의 확장성 (무중단배포 + 오토스케일링 편의성)
    - v3 의 경우 MAU 최대 15000이며, 채팅서버의 경우 동접수가 1600까지 늘어날 수 있다. 트래픽에 민감한 서비스 특성상 서버의 확장을 고려해야 한다.
    - Docker 컨테이너는 CI/CD 파이프라인과 결합할 떄 그 효과가 극대화된다. 이미지만 pull 하면 즉시 코드 업데이트가 가능하도록 도커를 사용하여 배포 및 실행까지의 시간을 단축하고 무중단배포 + 오토스케일링 구현을 도커를 통해 보다 효율적으로 할 수 있다.
    - 도커 이미지는 한 번 빌드되면 절대 변하지 않는 '불변(Immutable)' 상태이다. CodeDeploy가 새로운 EC2 인스턴스를 추가할 때, 서버 설정 스크립트를 일일이 실행할 필요 없이 이미 검증된 도커 이미지만 Pull 받으면 된다.

## 2. 컨테이너 관리 전략

### 레지스트리

- AWS ECR
    
    AWS 서비스이기 때문에 ECR에 컨테이너를 저장하면 Private Subnet에서 bastion이나 NAT Gateway없이 ECR 접근이 가능하여 관리가 용이하다.
    

> Docker Hub 등 외부 Registry는 private subnet에서 접근이 어려운 문제가 있으며, Self-hosted Registry는 직접 서버를 운영해야 해서 추가적인 관리가 필요한 문제가 있어서 AWS 내 에서 접근, 관리가 용이한 ECR을 선택했다.
> 

### 태그 관리 정책

태그를 기반으로 컨테이너 관리 및 배포하므로 CI에서 태그 할당 필요. 

- latest 태그: 편하게 현재 최신 버전을 확인하기 위해 사용함.
- sha256 태그: commit hash 기준의 정확한 배포와 롤백을 위해 사용함.

## 3. 컨테이너 도입 범위

### Docker 도입 범위 및 기본 전제

- 대상 서비스:  Web Backend(Spring Boot) + Chat Backend(Spring Boot) + AI Backend(Fastapi) + GPU inference server (Runpod)
- Docker 도입 범위
    - **애플리케이션 계층 전체 컨테이너화**
    - **DB 계층은 제외**
        
        DB 데이터의 영속성과 백업/복구 측면에서 AWS RDS 관리형 서비스를 그대로 유지.
        

# 3. 오토스케일링 도입 여부

오토스케일링은 EC2의 기능인 ASG를 이용한다. ASG는 EC2와 자동으로 연동되어 스케일 변동 시, ELB 수동 연결이 필요 없으며, 자동 복구 기능도 지원한다.

## 서비스 별 적용/미적용 이유

- 현재 서버는 크게 Web Backend(Spring Boot), Chat Backend(Spring Boot), AI Backend(Fastapi), GPU inference server (Runpod Serverless) 로 구성된다.
- 오토스케일링 기준 : CPU / 요청량 / 네트워크IO 중 선택 (AWS ASG에서 즉시 설정 가능)

| 서버 종류 | 오토스케일링 도입 여부 | 오토스케일링 기준 |
| --- | --- | --- |
| Web Backend(Spring Boot) | O | 1. CPU 기준 / 2. 요청량 기준 |
| Chat Backend(Spring Boot) | O | 요쳥량 기준 |
| AI Backend(Fastapi) | O | 요청량 기준 |
| GPU inference server (Runpod Serverless) | 자동 | 대기시간 기준 |
- Web Backend는 Chat을 제외한 모든 트래픽을 먼저 받으며 대부분의 비즈니스 로직, 연산로직이 여기서 실행된다. 동시요청수에 선형으로 소요메모리가 늘어나므로 오토스케일링이 필요하다.
- Chat Backend는 v3 기준에서 **CCU(동시연결유저 수)와 fanout 기반 MPS가 급격히 증가하는 구조**로, 단일 인스턴스 또는 정적 용량으로는 피크 트래픽 시 안정적인 메시지 전달을 보장할 수 없다. 따라서 **연결 수 및 메시지 처리량 기준의 오토스케일링이 필수적이다.**
- AI Backend는 Web Backend 동시처리량의 약 1/2 정도를 추가로 담당하여 Backend만큼 트래픽에 치명적이진 않지만, 각 요청마다 외부 API 호출 및 대량의 데이터정보를 다뤄야 하므로 여전히 오토스케일링은 확장성으로서 고려해야 한다. 동시요청량과 가장 유사한 “요청량” 기준으로 오토스케일링한다.
- GPU inference Serverless (Runpod) 는 AI Backend에 마찬가지로 요청당 처리 시간이 길어 동시 실행 수가 빠르게 증가하며, VRAM 제약으로 인해 최대 동시 실행 수가 크게 제한되므로 이와 가장 유사한 옵션인 “대기시간” 기준으로 오토스케일링 한다.

## EC2 오토스케일링 CD 배포 방식

EC2 오토스케일링을 고려한 배포 방식 중 

- 1안 : ASG Instance Refresh + UserData 기반 배포 방식(이하 1안)
- 2안 : AMI 베이킹 + ASG Instance Refresh 방식(이하 2안)
- 3안 : CodeDeploy 기반 배포 방식을 (이하 3안)을 검토하였다.

요구 조건은 다음과 같다.

- 블루/그린 배포를 지원해야 함.
- 배포 속도가 느리지 않고 안정적인 배포가 가능해야 함.
- 추가적인 관리 비용이 발생하지 않아야 함

그러나 1안과 2안의 경우에는 블루/그린 배포 방식을 직접적으로 지원하지 않아 롤링 배포만 바로 적용 가능하며, 블루 그린 배포를 적용하려면 EC2 생성, 삭제, ELB 설정과 트래픽 전환 과정을 수동으로 구현해야한다.

또한, 2안의 경우에는 AMI가 배포마다 생성되어 누적되면 저장 비용이 증가하기 때문에 관리가 필요하고, 약간의 수정사항만 있어도 매 배포 시마다 이미지 전체를 다시 베이킹 해야하기 때문에 시간이 오래 걸리며, 이미지를 베이킹하는 인스턴스의 비용도 지불해야한다.

- 결론
    
    그러나 CodeDeploy는 EC2 블루/그린 배포 방식과 롤링 배포 방식 모두를 자체적으로 지원하며, 롤백 기능도 지원한다. 그리고 무료이기 때문에 추가적인 비용도 발생하지 않고 관리 포인트가 증가하지도 않기 때문에 배포 방식으로 가장 적합하다고 판단하여 Codedeploy 기반 배포 방식을 선택하게 되었다.
    

## 서비스 간 통신 방법 선정

- EC2 Auto Scaling 적용으로 인스턴스 IP가 동적으로 변경된다. 따라서 서비스 간 통신 시 대상 인스턴스를 안정적으로 식별할 수 있는 메커니즘이 필요하게 되었다.
- 또한, 보안을 위해서 내부 서비스용 API는 외부 인터넷에 노출되지 않아야 한다

내부 서비스 간 트래픽 처리를 위한 서비스 디스커버리 및 로드밸런싱 방안으로 다음 세 가지 대안을 검토하였다.

### 대안 비교

| 구분 | Internal ALB | AWS Cloud Map | 자체 구축 (Consul 등) |
| --- | --- | --- | --- |
| 구축 복잡도 | 낮음 | 중간 | 높음 |
| 운영 부담 | AWS 관리형 | AWS 관리형 | 직접 운영 필요 |
| 헬스체크 | 내장 지원 | 내장 지원 | 별도 구성 필요 |
| 로드밸런싱 | 내장 지원 | 미지원 (별도 구현) | 별도 구성 필요 |
| 비용 | 시간당 과금 + LCU | API 호출 기반 과금 | 인프라 비용 + 인건비 |
| ASG 연동 | Target Group 자동 등록 | 추가 설정 필요 | 추가 개발 필요 |

AWS Cloud Map 및 Consul과 같은 서비스 디스커버리 솔루션은 **Auto Scaling Group(ASG) 환경과의 자동 연동이 기본적으로 제공되지 않는다**.

이에 따라 다음과 같은 추가 구현이 필요하다.

- 인스턴스 생성 시 서비스 등록 로직 구현
- 인스턴스 종료 시 서비스 해제 로직 구현
- 헬스 상태에 따른 트래픽 제어 로직 별도 구현

현재 시스템 성숙도 및 개발 일정 상, 이러한 **서비스 탐색·등록 로직을 애플리케이션 또는 별도 컴포넌트로 직접 구현하는 것은 과도한 복잡도와 운영 리스크를 유발**할 수 있다.

### Internal ALB 선정 이유

- ASG와 자연스럽게 연동되며, 인스턴스의 **자동 등록·해제**가 Target Group 수준에서 처리됨
- **헬스체크 및 로드밸런싱 기능이 기본 제공**되어 별도 구현이 불필요함
- AWS 관리형 서비스로서 **운영 부담과 장애 대응 리스크가 낮음**
- 내부 트래픽 처리 용도로 충분한 성능과 안정성을 제공함

현재 아키텍처 단계에서는 **구현 복잡도와 운영 부담을 최소화하고, 안정적인 내부 서비스 통신을 빠르게 확보하는 것이 우선 목표**이다. 이에 따라 추가적인 서비스 디스커버리 구현이 필요 없는 **Internal ALB를 내부 트래픽 라우팅 및 서비스 디스커버리 수단으로 선정**하였다.

# 4. 무중단배포 전략

## 4.1. 무중단 배포가 필요한 이유

### 1. v3 기준 실시간 다자간 채팅 기능 추가

- v3에서 다자간 채팅이 핵심 기능으로 추가됨
- CCU 400명(피크 1600명)이 WebSocket으로 상시 연결
- 배포 시 연결이 끊기면 사용자 경험이 크게 저하되며, 동시에 모든 연결이 끊기고 다시 한꺼번에 재연결되면 시스템 구동이 잠시 마비, 혹은 서버에 큰 무리가 갈 수 있음
- 특히 채팅방당 평균 50명(총 8개, 400명), 피크 200명(총 8개, 1600명)이 동시 접속하는 상황에서 갑작스러운 연결 종료는 치명적이라고 판단

### 2. MAU 대비 높은 활성도

- v3 기준 MAU가 10000 ~ 15000명인데 이력서 작성 시즌에는 MAU가 50%까지 증가 가능
- 취업준비생들의 활동시간대, 업무시간 이후(오후 6시 ~ 오후 10시)에 트래픽 집중이 예상되는데 이시간대부터 그 이후 시간에는 배포하면 영향이 큼

### 3. AI 기능의 장시간 처리

- 이력서 생성 : 평균 60초(피크시 300초?)
- AI Agent로 이력서 수정 : 평균 20초
- 면접 연습 : 평균 7.5초
- 배포 중 처리중인 요청이 끊기면 사용자가 처음부터 요청을 다시 시작해야 함

### 4. 취업 시장의 특성

- 사용자들이 마감 임박한 채용 공고에 맞춰 이력서를 급하게 준비하는 경우가 있음
- 서비스 중단이 취업 기회 손실로 이어질 수 있어 신뢰도에 치명적

## 4.2. 각 서버별 무중단 배포 필요이유

### 1. 채팅 서버

- 채팅서버는 일반적인 HTTP 통신이 아닌 상태를 유지하는 특성을 가지기 때문에 서버 하나가 재배포되면 연결되어 있던 서버에 채널이 있던 유저는 채팅 채널에 연결이 종료되어, 재연결이 필요하다.
- 무중단 배포 필요성이 있음
- 모든 채팅 서버를 중지하는 것이 아닌 일부 유지하고 순차적으로 유지하는 것이 핵심 가치 → 드레이닝 무중단배포로 해결 가능
1. 상시 연결 상태의 대규모 사용자가 있음
    - CCU 400명(피크 1,600명)이 WebSocket으로 **24시간 연결 유지**
    - 일반 HTTP 요청과 달리 **연결 자체가 상태(stateful)**
    - 배포 시 모든 연결이 강제 종료되면 1,600개의 세션이 동시에 끊김
    - 핫룸 (피크 200명) 기준 : 200명 동시 재연결 시도 → 재연결 폭주, 서버 폭주
2. 메시지 전송 실패 리스크
    - Egress MPS 피크: 160,000 (초당 16만 메시지 전송)
    - 배포 순간에 전송 중이던 모든 메시지가 한꺼번에 유실 가능

### 2. BE 서버

1. 우리 서비스는 BE 에서 대부분의 비즈니스 로직을 수행하고, Chat을 제외한 모든 요청을 BE가 먼저 받게 된다.
    - 서비스의 메인로직이 필요한 BE 서버에 다운타임이 발생하면 서비스 전반적인 사용자 경험에 치명적이다.
2. Spring Boot 서버는 사용자의 요청을 받아 FastAPI(AI 서버)로 전달하고 결과를 수신해야 함
    - FastAPI가 Runpod으로부터 AI 추론결과를 잘 받았더라도 BE가 그 순간에 중단되어있는 상태면, 이 결과물은 제대로 전달되지 못하고 유실됨.
    - AI 모델 추론은 연산 비용이 매우 높은 작업임. 백엔드 서버의 다운타임으로 인해 AI가 생성한 결과물을 유실하게 되면, 서버 자원(Runpod 비용 등)은 소모되었지만 사용자에게 결과는 전달되지 않는 '비용 손실'이 직접적으로 발생함 
    → 동기적으로 응답을 기다리고 있는 경우라면, 무중단배포+드레이닝으로 해결이 가능하다.

### 3. AI 서버(FastAPI)

- 우리 서비스에서 FastAPI 서버는 LLM을 직접 구동하지 않더라도, 사용자의 GitHub 데이터를 가공하고 외부 GitHub와, 백엔드 서버, Runpod을 연결하는 '오케스트레이터' 역할을 수행한다.
1. 백엔드(Spring Boot)와의 연결 고리 차단
    - Spring Boot 서버는 FastAPI의 응답을 비동기적으로 대기하고 있음.
    - 비동기 처리를 통해 "이력서 생성 중" 화면을 보여주던 프론트엔드는 갑자기 "서버 응답 에러"를 띄우게 되고, 사용자는 이력서 생성이 중단된 것으로 인지하며, 처음부터 다시 분석을 시도해야 함
    - 이 과정에서 깃허브 API 호출 횟수와 AI 모델을 돌리는 자원은 소모해놓고 결과를 돌려받지 못하고 다시 기다려야될 수 있다.
2. 전체 서비스 가용성 (AI 서비스 중단의 영향)
    - 우리 서비스의 구조상 Spring Boot(BE)와 Runpod(AI) 사이에는 반드시 FastAPI가 있어야 한다.
    - 중계 서버인 FastAPI가 배포를 위해 단 10초만 다운되더라도, 그 시간 동안 이력서 생성을 요청한 모든 사용자는 Spring Boot로부터 502 Bad Gateway나 타임아웃 에러를 받게 된다. 전체 파이프라인의 중심에 있는 서버일수록 무중단 배포를 통해 서비스 연결성을 유지해야 한다.

## 4.3 각 서버별 적합한 무중단 배포 전략

### 1. 채팅 서버

- Blue/Green으로 결정
    - 드레이닝 옵션 설정을 통해서 점진적으로 채팅 트래픽을 전환할 수 있다.
    - 드레이닝 타임오버시, 모든 채팅 연결이 종료되고 한꺼번에 트래픽이 옮겨지는 상황은 발생할 수 있으나, 블루/그린의 경우 기존의 서버 스케일 그대로 다시 띄워지는 것이므로 서버는 트래픽을 견딜 수 있다.
- 롤링배포
    - 새 서버로 변경되는 동안, 새로운 유저가 이전 서버로 접속하게 될 수 있다.
    - 완전히 새 서버로 변경되기 전까지는 사용자가 여러번 재연결하게 되는 현상 발생 가능.
    - 점진적으로 채팅 트래픽을 새로운 서버로 옮길 수 있다는 장점은 존재하나, 이것은 Blue/Green에 드레이닝 옵션을 추가하는 것 만으로도 해결 가능하다.
- 배포 시나리오
    1.  Green 배포: 신규 서버(Green)가 뜨고 모델 로딩 및 헬스 체크를 한다
    2. 트래픽 전환: ALB가 신규 요청을 Green으로 보냅니다. 이때 Blue와의 연결은 끊지 않고 유지한다(Deregistration Delay 시작).
    3. 공존 단계: * 기존 사용자(Blue)와 신규 사용자(Green)가 Redis를 통해 실시간으로 채팅 데이터를 주고받는다
        - 사용자 화면에서는 배포가 일어났는지 전혀 알 수 없음
    4. 자연스러운 소멸: Blue에 연결된 사용자들이 채팅을 마치고 하나둘 접속을 끊는다
    5. Blue 삭제: 모든 Blue 채팅서버 접속자가 연결을 끊거나, 설정한 딜레이 시간이 지나면 CodeDeploy가 남은 Blue 인스턴스를 종료한다

### 2. BE 서버

- 배포 시나리오
    1. Green 배포 완료: 신규 버전의 Spring Boot 서버가 가동되고 헬스 체크를 통과한다.
    2. 트래픽 전환: ALB가 신규 요청(Green)으로 라우팅을 시작한다.
    3. Blue 잔류 작업 처리:
        - 아직 응답을 받지 못하고 실행되고 있는 / 동기적으로 다른 응답을 기다리고 있는 요청은 `Deregistration Delay` 덕분에 끊기지 않고 Blue 서버에서 끝까지 수행된다.
        - 분석 결과는 공통 DB에 저장되므로, 사용자가 결과 화면을 새로고침하여 Green 서버로 접속하더라도 결과물은 안전하게 노출된다.
    4. 안전한 종료: Blue 서버 내의 모든 작업 스레드가 비워지면, Spring Boot가 스스로 종료되고 인스턴스가 정리된다.

### 3. AI 서버

- 배포 시나리오
    1. Green 배포 & 환경 검증: 신규 FastAPI 서버가 배포됩니다. `/health/ready`를 통해 GitHub API 연동 및 환경 변수가 정상인지 체크합니다.
    2. 트래픽 전환: 모든 검증이 끝나면 ALB가 신규 요청을 Green으로 보냅니다.
    3. Blue 서버의 '중계 완수' 기간:
        - 새로운 분석 요청은 모두 Green으로 갑니다.
        - 하지만 **Blue 서버는 기존에 Runpod으로 보내놓은 분석 요청의 응답을 기다리는 일을 멈추지 않습니다.** * `Deregistration Delay` 덕분에 Blue 서버는 Runpod으로부터 결과값을 받아 Spring Boot로 전달하는 '마지막 임무'를 완수할 수 있습니다.
    4. 안전한 종료: 더 이상 기다리는 응답이 없고 딜레이 시간이 지나면, Blue 서버의 리소스가 해제되며 인스턴스가 안전하게 종료됩니다.

# 5. 서비스 별 CICD와 Dockerfile

## [ FE ]

CD만 변경됨. 정적 배포이므로 도커파일 없음.

전제: CI 단계에서 `web-dist` 아티팩트가 이미 생성되어 있으며, 정적 프론트엔드 배포입니다.

### 1. S3 + CloudFront 배포용 GitHub Actions 워크플로우

```yaml
name: CD (Frontend deploy via S3 + CloudFront)

on:
  push:
    branches: ["main"]

concurrency:
  group: cd-frontend-main
  cancel-in-progress: false

permissions:
  contents: read
  id-token: write   # OIDC로 AWS 인증 시 필요

jobs:
  deploy:
    runs-on: ubuntu-latest
    timeout-minutes: 20

    steps:
      # 1) 저장소 체크아웃 (메타데이터만 필요)
      - name: Checkout (metadata only)
        uses: actions/checkout@v4

      # 2) CI에서 생성된 dist 아티팩트 다운로드
      - name: Download dist artifact
        uses: actions/download-artifact@v4
        with:
          name: web-dist
          path: dist

      # 3) dist 최소 검증
      - name: Validate dist
        shell: bash
        run: |
          set -euo pipefail
          test -f dist/index.html

      # 4) AWS 인증 (OIDC 권장)
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region: ${{ vars.AWS_REGION }}

      # 5) S3 업로드 (동기화)
      - name: Sync dist to S3
        shell: bash
        run: |
          set -euo pipefail
          aws s3 sync dist s3://${{ vars.S3_BUCKET_NAME }} \
            --delete \
            --cache-control "public,max-age=31536000,immutable" \
            --exclude "index.html"

          # index.html은 캐시 최소화 (SPA 갱신 대응)
          aws s3 cp dist/index.html s3://${{ vars.S3_BUCKET_NAME }}/index.html \
            --cache-control "no-cache,no-store,must-revalidate"

      # 6) CloudFront 캐시 무효화
      - name: Invalidate CloudFront cache
        shell: bash
        run: |
          set -euo pipefail
          aws cloudfront create-invalidation \
            --distribution-id ${{ vars.CLOUDFRONT_DISTRIBUTION_ID }} \
            --paths "/*"

      # 7) 배포 완료 로그
      - name: Deploy done
        run: echo "Deploy completed (S3 + CloudFront, branch=main)"

```

---

### 2. 단계별 상세 설명

Step1. Checkout (metadata only)

```yaml
uses: actions/checkout@v4

```

- GitHub Actions 러너에 리포지토리를 체크아웃합니다.
- 이 CD 단계에서는 실제 소스보다 **워크플로우 메타데이터(github.sha)**가 주 목적입니다.

---

Step2. dist 아티팩트 다운로드

```yaml
uses: actions/download-artifact@v4

```

- CI 파이프라인에서 이미 빌드된 정적 산출물(`web-dist`)을 재사용합니다.
- **CD에서 다시 빌드하지 않음**으로써 파이프라인 일관성과 속도를 보장합니다.

---

Step3. dist 검증

```bash
test -f dist/index.html

```

- 최소한의 유효성 검사입니다.
- 잘못된 아티팩트가 S3에 업로드되는 것을 조기에 차단합니다.

---

Step4. AWS 인증 (OIDC)

```yaml
uses: aws-actions/configure-aws-credentials@v4

```

- GitHub OIDC → AWS IAM Role Assume 방식.
- 장점:
    - Access Key / Secret Key를 GitHub Secrets에 저장할 필요 없음
    - 회전·보안 관리가 단순
- `AWS_ROLE_ARN`은 S3, CloudFront 권한을 가진 IAM Role이어야 합니다.

---

Step5. S3 업로드 (sync)

```bash
aws s3 sync dist s3://버킷명 --delete

```

- `dist` 디렉터리를 S3 버킷과 **동기화**합니다.
- `-delete`
    - 로컬에 없는 파일은 S3에서도 제거 → 이전 빌드 잔재 방지
- 캐시 전략:
    - 정적 자산(JS/CSS 등): `max-age=31536000, immutable`
    - `index.html`: `no-cache` (SPA에서 필수)

---

Step6. CloudFront 캐시 무효화

```bash
aws cloudfront create-invalidation --paths "/*"

```

- CloudFront는 기본적으로 캐시를 강하게 유지합니다.
- 새 배포 직후 즉시 반영을 위해 전체 무효화 수행
- 규모가 커지면:
    - `index.html`만 무효화
    - 혹은 파일명 해시 전략으로 무효화 최소화 가능

---

Step7. 배포 완료

```bash
echo "Deploy completed"

```

- 워크플로우 로그 가독성을 위한 명시적 종료 메시지입니다.

---

### 3. SSH 배포 대비 구조적 차이 요약

| 항목 | SSH + Nginx | S3 + CloudFront |
| --- | --- | --- |
| 서버 관리 | EC2/VM 필요 | 서버리스 |
| 배포 방식 | rsync/scp + symlink | S3 sync |
| 롤백 | symlink 전환 | 이전 빌드 재업로드 |
| 캐시 | Nginx 설정 | CloudFront 정책 |
| 확장성 | 서버 스케일 필요 | 자동 글로벌 확장 |

---

### 4. 권장 GitHub Variables / Secrets

### Secrets

- `AWS_ROLE_ARN`

### Variables

- `AWS_REGION`
- `S3_BUCKET_NAME`
- `CLOUDFRONT_DISTRIBUTION_ID`

## [ FastAPI ]

### 1. CI/CD 워크플로우

```yaml
name: AI Server CI (Verification Only)

on:
  pull_request:
    branches: ["dev"]
  push:
    branches: ["main", "dev"]

# 동시 실행 제어함(같은 브랜치에 여러 커밋이 오면 이전 작업 취소)
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  ci-docker:
    runs-on: ubuntu-latest
    timeout-minutes: 20
    
		# AWS OIDC 인증을 위한 권한 설정
    permissions:
      id-token: write
      contents: read
      
    steps:
      # 1. 소스 코드 체크아웃
      - name: Checkout
        uses: actions/checkout@v4

      # 2. AWS 자격 증명 설정 (GitHub Secrets에 등록 필요)
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-region: ${{ secrets.AWS_REGION }}
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}

      # 3. AWS ECR 로그인
      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      # 4. Docker Buildx 설정
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      # 5. [검증용] 테스트 이미지 빌드 & 캐시 로드
      # ECR에 저장된 캐시를 활용해 빌드 속도를 높임
      - name: Build Test Image
        uses: docker/build-push-action@v5
        with:
          context: .
          file: Dockerfile
          target: test  # Dockerfile의 test 단계까지만 빌드
          tags: ai-server:test
          load: true    # 로컬 Docker 데몬으로 로드 (docker run을 위해)
          # ECR을 캐시 저장소로 활용 (inline 캐시)
          cache-from: type=registry,ref=${{ steps.login-ecr.outputs.registry }}/${{ secrets.ECR_REPOSITORY }}:build-cache
          cache-to: type=registry,ref=${{ steps.login-ecr.outputs.registry }}/${{ secrets.ECR_REPOSITORY }}:build-cache,mode=max

      # 6. 결과 디렉토리 생성
      - name: Create results directories
        run: mkdir -p test-results coverage

      # 7-1. Lint (ruff)
      - name: Lint (ruff)
        run: docker run --rm ai-server:test ruff check .

      # 7-2. Formatting check (black)
      - name: Formatting check (black)
        run: docker run --rm ai-server:test black --check .

      # 7-3. Typecheck (mypy)
      - name: Typecheck (mypy)
        run: docker run --rm ai-server:test mypy .

      # 7-4. Tests (pytest)
      # .env 파일이 없으므로 테스트 코드에서 환경변수 Mocking이 되어 있어야 합니다.
      - name: Tests (pytest)
        run: |
          docker run --rm \
            -v ${{ github.workspace }}/test-results:/app/test-results \
            -v ${{ github.workspace }}/coverage:/app/coverage \
            ai-server:test \
            pytest -q \
            --junitxml=test-results/junit.xml \
            --cov=. \
            --cov-report=xml:coverage/coverage.xml

      # 8. 테스트 결과 리포트 업로드
      - name: Upload Test Results
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: ci-test-reports
          path: |
            test-results/
            coverage/
```

```yaml
name: AI Server CD (Blue/Green ASG)

on:
  push:
    branches: ["main"]
  workflow_dispatch:

# 동시 실행 제어 (배포 중복 방지)
concurrency:
  group: cd-${{ github.ref }}
  cancel-in-progress: true
  
jobs:
  deploy:
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      contents: read
      
    steps:
      - name: Checkout
        uses: actions/checkout@v4
        
			# 1. AWS 자격 증명 설정 (ECR Push & S3 Upload용)
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ap-northeast-2

      # 2. AWS ECR 로그인
      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2
        
      # 3. 빌드 도구 설치 (로그인 된 상태에서 도구 준비)
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3
            
			# 4. 운영용 이미지 빌드 및 ECR Push
      - name: Build and Push Prod Image
        uses: docker/build-push-action@v5
        with:
          context: .
          file: Dockerfile
          target: prod
          push: true
          tags: |
            ${{ steps.login-ecr.outputs.registry }}/${{ secrets.ECR_REPOSITORY }}:latest
            ${{ steps.login-ecr.outputs.registry }}/${{ secrets.ECR_REPOSITORY }}:${{ github.sha }}
          cache-from: type=registry,ref=${{ steps.login-ecr.outputs.registry }}/${{ secrets.ECR_REPOSITORY }}:build-cache
          cache-to: type=registry,ref=${{ steps.login-ecr.outputs.registry }}/${{ secrets.ECR_REPOSITORY }}:build-cache,mode=max

      # 5. 배포 패키지 생성 (이미지는 제외하고, 스크립트와 정보만 담음)
      - name: Zip Deployment Package
        run: |
          mkdir -p deploy
          cp appspec.yml deploy/
          cp -r scripts deploy/
          
          # EC2가 어떤 이미지를 받아야 할지 정보를 담은 .env 파일 생성
          echo "ECR_REGISTRY=${{ steps.login-ecr.outputs.registry }}" >> deploy/.env
          echo "ECR_REPOSITORY=${{ secrets.ECR_REPOSITORY }}" >> deploy/.env
          echo "IMAGE_TAG=${{ github.sha }}" >> deploy/.env
          
          cd deploy && zip -r ../deploy-package.zip .

      # 6. S3 업로드 (설정 파일이라 용량이 매우 작음)
      - name: Upload to S3
        run: |
          aws s3 cp deploy-package.zip s3://${{ secrets.S3_BUCKET_NAME }}/ai-server/deploy-${{ github.sha }}.zip

      # 7. CodeDeploy 실행
      - name: Create CodeDeploy Deployment
        run: |
          aws deploy create-deployment \
            --application-name ${{ vars.CODEDEPLOY_APP_NAME }} \
            --deployment-group-name ${{ vars.CODEDEPLOY_DG_NAME }} \
            --region ap-northeast-2 \
            --deployment-config-name CodeDeployDefault.AllAtOnce \
            --s3-location bucket=${{ secrets.S3_BUCKET_NAME }},bundleType=zip,key=ai-server/deploy-${{ github.sha }}.zip
```

### 2. CI 파이프라인 단계별 상세 설명

Step1. Checkout

```yaml
-uses:actions/checkout@v4
```

- GitHub Runner 환경에 우리 프로젝트의 소스 코드를 내려받는 기본 단계.
- 이 작업이 완료되어야 이후의 Docker 빌드와 테스트 파일 접근이 가능해짐

---

Step2. AWS 자격 증명 설정 (GitHub Secrets에 등록 필요) 

```yaml
- name: Configure AWS credentials
  uses: aws-actions/configure-aws-credentials@v4
  with:
    aws-region: ${{ secrets.AWS_REGION }}
    aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
    aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
```

- AWS에 로그인하는 단계
- 이걸 실행하면 가상 컴퓨터(Runner)에 AWS CLI 설정이 완료됨.

---

Step3. AWS ECR 로그인  

```yaml
- name: Login to Amazon ECR
  id: login-ecr
  uses: aws-actions/amazon-ecr-login@v2
```

- 컨테이너 보관소 로그인하는 단계
- 내부적으로 AWS 명령어를 사용해 유효기간이 있는 Docker 로그인 비밀번호 받아옴

---

Step4. Docker Buildx 사용

```yaml
-uses:docker/setup-buildx-action@v3
```

- Docker의 확장 빌드 도구인 Buildx 활성화.
- **캐시 최적화:** 빌드 속도를 비약적으로 높여주는 `cache-from`, `cache-to` 기능을 제대로 사용하기 위해 필수
- 클라우드 네이티브 환경에서 멀티 플랫폼 빌드와 고급 빌드 기능을 활용하기 위한 표준 설정

---

Step5. 테스트용 이미지 빌드

```yaml
# 5. 테스트 이미지 빌드 & 캐시 로드
# ECR에 저장된 캐시를 활용해 빌드 속도를 높임
- name: Build Test Image
  uses: docker/build-push-action@v5
  with:
    context: .
    file: Dockerfile
    target: test  # Dockerfile의 test 단계까지만 빌드
    tags: ai-server:test
    load: true    # 로컬 Docker 데몬으로 로드 (docker run을 위해)
    # ECR을 캐시 저장소로 활용 (inline 캐시)
    cache-from: type=registry,ref=${{ steps.login-ecr.outputs.registry }}/${{ secrets.ECR_REPOSITORY }}:build-cache
    cache-to: type=registry,ref=${{ steps.login-ecr.outputs.registry }}/${{ secrets.ECR_REPOSITORY }}:build-cache,mode=max

```

- 테스트를 실행하기 위한 임시 이미지를 만들고 그 과정에서 시간을 단축하기 위해 캐시는 주고받는 과정
- **`target: test`:** 검증이 목적이기 때문에 Dockerfile 전체를 끝까지 빌드하지 않고 AS test라고 이름을 붙인 단계까지만 빌드하고 멈춤
- **`load: true`:** 빌드된 이미지를 ECR로 보내는 게 아니라, **지금 이 작업을 수행 중인 컴퓨터(GitHub Actions Runner)의 도커 목록으로 불러옴**
- **`cache-from`:** 빌드 시작 전에 ECR에서 **'지난번에 빌드했던 캐시 조각들'**을 다운로드 받습니다. (예: `pip install` 했던 기록 등)
- **`cache-to`:** 이번에 새로 빌드하면서 변경된 내역이 있다면, 그걸 다시 ECR에 업로드해서 **'다음번 빌드를 위해 저장'**합니다.
- **`mode=max`:** 최종 결과물뿐만 아니라 중간 과정의 모든 레이어(Layer)까지 싹 다 저장해서, 캐시 적중률을 최대로 높임
    - AI 라이브러리 설치 등 오래 걸리는 작업이 이미 되어 있다면 **그냥 건너뛰기 때문에** 빌드 시간이 획기적으로(예: 10분 -> 1분) 줄어든다.

---

Step6. 결과 디렉토리 생성

```yaml
mkdir -p test-results coverage
```

- Docker 컨테이너 안에서 테스트를 돌리면, 결과 리포트 파일도 컨테이너 안에 생기게 되는데
- 컨테이너가 꺼지면 파일도 사라지기 때문에 컨테이너 안의 파일을 밖(Runner)으로 꺼내오기 위해 미리 연결할 폴더를 만들어둔다

---

Step7. 정적 품질 검사 

각 도구가 **완전히 분리된 스텝**으로 유지됨.

- Ruff
    
    ```yaml
    docker run --rm -v "$PWD:/app" -w /app ci-image:latest ruff check .
    ```
    
- Black
    
    ```yaml
    docker run --rm -v "$PWD:/app" -w /app ci-image:latest black --check .
    ```
    
- Mypy
    
    ```yaml
    docker run --rm -v "$PWD:/app" -w /app ci-image:latest mypy .
    ```
    
    - `mypy`를 통한 타입 체크는 깃허브 API에서 넘어오는 복잡한 데이터 구조를 다룰 때 런타임 에러를 획기적으로 줄여준다

---

Step8. 테스트 실행 + 결과 산출 

```yaml
  - name: Tests (pytest)
    run: |
      docker run --rm \
        -v ${{ github.workspace }}/test-results:/app/test-results \
        -v ${{ github.workspace }}/coverage:/app/coverage \
        ci-image:latest \
        pytest -q \
        --junitxml=test-results/junit.xml \
        --cov=. \
        --cov-report=xml:coverage/coverage.xml
```

- 볼륨 마운트를 통해 실제 테스트 결과 파일을 컨테이너 밖으로 꺼내어 GitHub 아티팩트에 업로드할 수 있다

---

Step9. 테스트 결과 업로드 : GitHub UI에서 리포트 확인 

```yaml
name: ci-test-reports
path: |
  test-results/
  coverage/
```

- 테스트가 실패하더라도 `always()` 옵션을 통해 테스트 결과 보고서를 저장함. 팀원들은 GitHub Actions 탭에서 어떤 테스트 케이스가 실패했는지 파일을 내려받아 확인할 수 있다.

### 3. CD 파이프라인 및 상세 설명

Step1. Checkout

```yaml
-uses:actions/checkout@v4
```

- GitHub Runner 환경에 우리 프로젝트의 소스 코드를 내려받는 기본 단계.
- 이 작업이 완료되어야 이후의 Docker 빌드와 테스트 파일 접근이 가능해짐

---

Step2. AWS 자격 증명 설정 (GitHub Secrets에 등록 필요) 

```yaml
- name: Configure AWS credentials
  uses: aws-actions/configure-aws-credentials@v4
  with:
    aws-region: ${{ secrets.AWS_REGION }}
    aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
    aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
```

- AWS에 로그인하는 단계
- 이걸 실행하면 가상 컴퓨터(Runner)에 AWS CLI 설정이 완료됨.

---

Step3. AWS ECR 로그인  

```yaml
- name: Login to Amazon ECR
  id: login-ecr
  uses: aws-actions/amazon-ecr-login@v2
```

- 컨테이너 보관소 로그인하는 단계
- 내부적으로 AWS 명령어를 사용해 유효기간이 있는 Docker 로그인 비밀번호 받아옴

---

Step4. Docker Buildx 사용

```yaml
-uses:docker/setup-buildx-action@v3
```

- Docker의 확장 빌드 도구인 Buildx 활성화.
- **캐시 최적화:** 빌드 속도를 비약적으로 높여주는 `cache-from`, `cache-to` 기능을 제대로 사용하기 위해 필수
- 클라우드 네이티브 환경에서 멀티 플랫폼 빌드와 고급 빌드 기능을 활용하기 위한 표준 설정

---

Step5. 이미지 빌드 및 업로드

```yaml
uses: docker/build-push-action@v5
with:
  context: .
  file: Dockerfile
  target: prod
  push: true
  tags: |
    ${{ steps.login-ecr.outputs.registry }}/${{ secrets.ECR_REPOSITORY }}:latest
    ${{ steps.login-ecr.outputs.registry }}/${{ secrets.ECR_REPOSITORY }}:${{ github.sha }}
  cache-from: type=registry,ref=${{ steps.login-ecr.outputs.registry }}/${{ secrets.ECR_REPOSITORY }}:build-cache
  cache-to: type=registry,ref=${{ steps.login-ecr.outputs.registry }}/${{ secrets.ECR_REPOSITORY }}:build-cache,mode=max

```

- 실제 서버에서 돌아갈 이미지를 만든다.
- 이전에 빌드했던 레이어를 ECR에서 가져와서 재사용하고 다 만들어진 이미지를 ECR에 저장함

---

Step6. 이미지를 압축 저장

```yaml
docker save ai-app:${{ github.sha }} | gzip > ai-app.tar.gz
```

- Docker 이미지를 S3에 업로드 가능한 **'파일'** 형태로 변환하고 용량을 줄이는 단계

---

Step7. 배포 패키지 생성

```yaml
- name: Zip Deployment Package
  run: |
    mkdir -p deploy
    mv ai-app.tar.gz deploy/ # .gz 확장자 확인
    cp appspec.yml deploy/
    cp -r scripts deploy/ 
    cd deploy && zip -r ../deploy-package.zip .
```

- 배포에 필요한 구성 요소들을 .zip에 압축
    - **`ai-app.tar`:** 실제 실행될 서버 이미지
    - **`appspec.yml`:** AWS CodeDeploy가 배포를 수행할 때 어떤 순서로 스크립트를 실행할지 참고하는 지침서
    - **`scripts/`:** SSM 환경 변수 추출, Docker 실행, 헬스 체크 등을 담당하는 실제 실행 파일들
- 소스 코드를 따로 올리지 않고 **이미지(`tae.gz` 직접 포함**함으로써, 서버에서는 별도의 빌드 과정 없이 바로 이미지를 `load`해서 쓸 수 있고 이는 배포 시점의 일관성을 100% 보장함

---

Step8. S3 업로드  

```yaml
aws s3 cp deploy-package.zip s3://${{ secrets.S3_BUCKET_NAME }}/ai-server/deploy-${{ github.sha }}.zip
```

- 빌드된 아티팩트를 중앙 저장소인 S3에 보관하여, 오토스케일링 그룹이 언제든 동일한 버전의 이미지를 내려받을 수 있게함
- 파일명에 `${{ github.sha }}`를 포함시켜, 각 배포 버전이 서로 덮어씌워지지 않고 독립적으로 존재할 수 있도록 함

---

Step9. 배포 실행 단계  

```yaml
- name: Create CodeDeploy Deployment
  run: |
    aws deploy create-deployment \
      --application-name ${{ vars.CODEDEPLOY_APP_NAME }} \
      --deployment-group-name ${{ vars.CODEDEPLOY_DG_NAME }} \
      --region ap-northeast-2 \
      --deployment-config-name CodeDeployDefault.AllAtOnce \
      --s3-location bucket=${{ secrets.S3_BUCKET_NAME }},bundleType=zip,key=ai-server/deploy-${{ github.sha }}.zip
```

- 모든 준비가 끝났으니, AWS에 배포 시작을 알림
- **주요 옵션 설명:**
    - **`-deployment-config-name CodeDeployDefault.AllAtOnce`:** 현재 인스턴스들을 한 번에 교체합니다. Blue/Green처럼 새 서버를 띄우지 않으므로 **추가 비용이 발생하지 않아 $300 예산 관리에 유리**합니다.
    - **`-s3-location`:** 조금 전 5번 단계에서 업로드한 바로 그 파일의 위치를 알려줍니다.
- 이 명령이 떨어지면 EC2에 설치된 `CodeDeploy Agent`가 S3에서 파일을 다운로드하고, 압축을 푼 뒤, 우리가 지정한 `deploy.sh`를 실행하여 컨테이너를 교체함

### 4. Dockerfile

```docker
# 1. Base Stage: 런타임 및 시스템 의존성 설치
FROM python:3.12 AS base

# [중요] 깃 로그 분석을 위해 실제 git 바이너리가 필요합니다.
RUN apt-get update && apt-get install -y --no-install-recommends \
    git \
    curl \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# Python 의존성 설치 (캐시 활용)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 2. Test Stage: CI 과정에서의 코드 검증
FROM base AS test
RUN pip install --no-cache-dir pytest ruff black mypy
COPY . .
# CI 워크플로우에서 여기서 린트와 유닛 테스트를 수행

# 3. Prod Stage: 실제 운영 환경 (AWS EC2 / Auto Scaling)
FROM base AS prod

# 소스 코드 복사
COPY . .

# [환경 변수] 
# 깃허브 API 호출을 위한 Token이나 환경 설정
ENV PYTHONUNBUFFERED=1
ENV APP_ENV=production

# 헬스체크
# 분석 서버가 API 요청을 받을 준비가 되었는지 확인
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD curl -f http://localhost:8000/health || exit 1

# --timeout-graceful-shutdown: 대량의 코드를 분석 중일 때 배포가 시작되어도 
# 작업을 끝까지 완료할 수 있도록 시간을 벌어준다
ENTRYPOINT ["uvicorn", "main:app"]
CMD ["--host", "0.0.0.0", "--port", "8000", "--timeout-graceful-shutdown", "120"]
```

## [ Runpod Serverless ]

https://docs.runpod.io/serverless/workers/github-integration?utm_source=chatgpt.com

Runpod 공식문서에 따르면, GitHub Actions를 사용하지 않아도 GitHub 리포지토리를 연결해서 자동으로 배포하는 방식을 소개하고 있으나,

**이 방식은 “특정 브랜치에 `push` ” 를 기준으로는 자동으로 트리거 되지 않으며, 반드시 GitHub의 release 를 사용해야만 트리거가 되는 옵션이다.**

- 이는 기존에 설정한 브랜치/배포 전략에서 벗어나며 Runpod serverless를 배포할 때만 개발자가 수동으로 Github release를 생성해야만 한다.
- 자동화와 거리도 멀어지고 기존 개발 컨벤션과 통일성도 없어진다.

⇒ GitHub Actions 기반으로 수동으로CI/CD를 구축해 배포 자동화를 구현하도록 한다.

### 0. 전제

- Runpod Serverless Endpoint는 이미 만들어져 있고, 그 Endpoint가 참조하는 **Template ID** 를 알고 있어야 함
    - Endpoint : Runpod이 이 URL로 요청을 받아서 내부의 worker 컨테이너에게 job으로 전달
    - Template : 이 Endpoint가 어떤 컨테이너를, 어떤 설정으로 실행할지에 대한 설계도
- Docker 이미지는 **Docker Hub**에 푸시
- Runpod REST API 호출용 **RUNPOD_API_KEY** 를 GitHub Secrets에 저장
    - 이 API key를 통해서 Template 수정 (이미지 교체) 해야 함
- Runpod 컨테이너가 **amd64** 기준이므로 워크플로우에서 `linux/amd64`로 빌드

- Runpod serverless 환경으로의 CI/CD에서 재배포 로직
    - 이미지 태그가 바뀔것임.
    - Endpoint를 직접 건드리지 않고
    - Template의 imageName만 교체하면 됨
    - 그럼 연결된 Endpoint가 자동으로 새 워커로 전환함 (디폴트 rolling update)
        - Runpod기준 배포 트리거는 Template의 `imageName` 의 변경임
        - 자동으로 “롤링 배포”를 적용해서 무중단 배포를 진행함.
        
- CI 워크플로우는 FastAPI와 동일하므로 생략한다.

### 1. GitHub Actions CD 워크플로우

```yaml
name: Deploy Runpod Serverless Worker (Docker + Rolling Release)

on:
  push:
    branches: [ "main" ]
    paths: # 예시. 개발 시 실제 디렉토리에 맞춰서 바꿔야 함
      - "runpod-worker/**"
      - ".github/workflows/runpod-serverless-cicd.yml"
  workflow_dispatch:

env:
  AWS_REGION: ap-northeast-2
  ECR_REPOSITORY: my-ai-worker
  # 도커이미지 태그 전략 : git sha (특정 커밋 ID와 매칭)
  IMAGE_TAG: ${{ github.sha }}

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    permissions:
      contents: read

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      # AWS 자격 증명 설정: ECR 로그인/푸시 권한 확보
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ env.AWS_REGION }}

      # ECR 로그인: docker push 가능 상태로 만들기
      - name: Login to Amazon ECR
        id: ecr-login
        uses: aws-actions/amazon-ecr-login@v2

      # ECR 레지스트리 URI 기반으로 이미지 주소 구성
      - name: Set IMAGE_URI
        run: |
          echo "IMAGE_URI=${{ steps.ecr-login.outputs.registry }}/${{ env.ECR_REPOSITORY }}" >> $GITHUB_ENV

      # amd64 단일 빌드/푸시 (QEMU/Buildx 불필요)
      - name: Build & Push (linux/amd64)
        run: |
          set -euo pipefail

          docker build \
            -t "${IMAGE_URI}:${IMAGE_TAG}" \
            -t "${IMAGE_URI}:latest" \
            -f ./runpod-worker/Dockerfile \
            ./runpod-worker

          docker push "${IMAGE_URI}:${IMAGE_TAG}"
          docker push "${IMAGE_URI}:latest"

  rollout-runpod-template:
    runs-on: ubuntu-latest
    needs: build-and-push

    steps:
      - name: Update Runpod Template imageName (triggers rolling release)
        env:
          RUNPOD_API_KEY: ${{ secrets.RUNPOD_API_KEY }}
          RUNPOD_TEMPLATE_ID: ${{ secrets.RUNPOD_TEMPLATE_ID }}
          NEW_IMAGE: ${{ env.IMAGE_NAME }}:${{ env.IMAGE_TAG }}
        run: |
          set -euo pipefail
          
          # 템플릿 업데이트(PATCH): imageName만 교체
          # 근데 PATCH는 불안정해서 기존 template 파일 불러온 후에 중요한 필드는 재기입해줘야 될수도 있다고 함
          curl -sS -X PATCH \
            -H "Authorization: Bearer ${RUNPOD_API_KEY}" \
            -H "Content-Type: application/json" \
            -d "{\"imageName\":\"${NEW_IMAGE}\"}" \
            "https://rest.runpod.io/v1/templates/${RUNPOD_TEMPLATE_ID}"

          echo "Updated template ${RUNPOD_TEMPLATE_ID} imageName -> ${NEW_IMAGE}"

```

### 2. 단계별 상세 설명

Step1. Checkout

- `uses: actions/checkout@v4`
- GitHub Actions 러너에 리포지토리를 체크아웃합니다.
- 이 워크플로우에서는 **Docker 빌드 컨텍스트(runpod-worker/**)와 Dockerfile을 읽기 위해 필요**합니다.

---

Step2. AWS Credentials 설정

- `uses: aws-actions/configure-aws-credentials@v4`
- 주요 입력값:
    - `aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}`
    - `aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}`
    - `aws-region: ${{ env.AWS_REGION }}`
- AWS API 호출 권한을 세팅하여 **ECR 로그인/푸시 및 (후속 단계에서) STS 호출**이 가능하도록 합니다.

---

Step3. Amazon ECR 로그인

- `uses: aws-actions/amazon-ecr-login@v2`
- 결과:
    - ECR 레지스트리 로그인 토큰을 설정해 `docker push`가 가능해집니다.
    - `steps.ecr-login.outputs.registry`로 **ECR 레지스트리 URI**를 얻습니다.

---

Step4. IMAGE_URI 구성

- `echo "IMAGE_URI=... " >> $GITHUB_ENV`
- ECR 레지스트리 URI와 리포지토리명을 결합해:
    - `IMAGE_URI = <account>.dkr.ecr.<region>.amazonaws.com/<repo>`
- 이후 빌드/푸시 단계에서 태그를 붙일 “기준 이미지 주소”로 사용합니다.

---

Step5. Build & Push (linux/amd64)

- 주요 명령어:
    - `docker build -t ${IMAGE_URI}:${github.sha} -t ${IMAGE_URI}:latest ...`
    - `docker push ...`
- 기능:
    - **amd64 단일 아키텍처 이미지**를 빌드하고 ECR로 업로드합니다.
    - 태그 전략:
        - `${github.sha}`: 커밋 단위 추적/롤백 가능(불변 태그)
        - `latest`: 최신 릴리즈 편의 태그(가변 태그)
- QEMU/Buildx가 없는 이유:
    - 러너가 `linux/amd64`이고, 빌드 대상도 `linux/amd64`라 **에뮬레이션/멀티플랫폼 빌드가 불필요**합니다.

---

Step6. Runpod Template imageName 업데이트 (롤링 릴리즈 트리거)

- 주요 명령어:
    - `aws sts get-caller-identity ...` 로 Account ID 조회
    - `curl -X PATCH ... /v1/templates/{id}` 로 `imageName` 교체
- 기능:
    - 새로 푸시된 ECR 이미지(`...:${github.sha}`)로 템플릿의 `imageName`을 갱신합니다.
    - 템플릿이 참조하는 이미지가 바뀌면서 **Runpod Serverless Worker 교체 배포(rolling release)**가 트리거됩니다.

### 3. Secrets로 넣어야 할 값

- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
- `RUNPOD_API_KEY` : Runpod API Key (REST API는 `Authorization: Bearer <token>` 방식)
- `RUNPOD_TEMPLATE_ID` : Runpod Template ID (Endpoint가 참조하는 템플릿)

### 4. Runpod Serverless Worker용 Dockerfile

Runpod Serverless 워커는 보통 **runpod python SDK 설치 + handler 스크립트 실행** 형태

`runpod-worker/Dockerfile` 

```docker
FROM python:3.10-slim

WORKDIR /app

# (권장) 파이썬/런타임 기본 설정
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

# 필수 라이브러리 설치
RUN pip install --no-cache-dir runpod

# 프로젝트 의존성(있다면)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 워커 코드 복사
COPY rp_handler.py .

# Runpod 워커 시작
CMD ["python", "-u", "rp_handler.py"]
```

## [ BE Server / Chat Server ]

### 0. 사전 전제(필수 구성)

1. **ECR Repository** 생성 (예: `myapi-backend`)
2. **S3 Bucket** 생성 (CodeDeploy Revision bundle 업로드용)
3. **CodeDeploy Application / Deployment Group** 생성
    
     https://docs.aws.amazon.com/ko_kr/codedeploy/latest/userguide/deployment-groups-create-blue-green.html?utm_source=chatgpt.com
    
    - **Compute platform: EC2/On-Premises**
    - 대상: **Auto Scaling Group**
    - **로드밸런서(ALB) + Target Group 2개**를 연결하고
    - Deployment style: **Blue/Green**
    - Blue/Green 설정(트래픽 전환, 대기시간, 자동 롤백 등) 구성
4. EC2(ASG 인스턴스)에 아래 설치/권한
    - CodeDeploy Agent 설치하거나 AMI 만들기
    - Docker 설치 및 실행 권한
    
    인스턴스 IAM Role에 최소 권한:
    
    - `ecr:GetAuthorizationToken`, `ecr:BatchGetImage`, `ecr:GetDownloadUrlForLayer`, `ecr:BatchCheckLayerAvailability`

### 1. 새 CI 워크플로우: Docker 빌드 + 테스트 + ECR 푸시 + CodeDeploy 번들 생성

경로 예시: `.github/workflows/backend-ci-docker.yml`

```yaml
name: Backend CI (Docker)

on:
  pull_request:
    paths:
      - "**/*.java"
      - "**/*.kt"
      - "**/*.gradle"
      - "**/*.gradle.kts"
      - "gradle/**"
      - "gradlew"
      - "gradlew.bat"
      - "Dockerfile"
      - "appspec.yml"
      - "scripts/**"
      - ".github/workflows/**"
  push:
    branches: ["main"]

permissions:
  contents: read
  security-events: write
  id-token: write

jobs:
  be-ci:
    runs-on: ubuntu-latest

    strategy:
      fail-fast: false
      matrix:
        java-version: ["17"]

    env:
      AWS_REGION: ${{ secrets.AWS_REGION }}
      ECR_REPOSITORY: ${{ secrets.ECR_REPOSITORY }}
      S3_BUCKET: ${{ secrets.CODEDEPLOY_S3_BUCKET }}
      S3_PREFIX: codedeploy/backend

    steps:
      - name: Checkout
        uses: actions/checkout@v4
        
      - name: Trivy Secret Scan
        uses: aquasecurity/trivy-action@0.28.0
        with:
          scan-type: "fs"
          scan-ref: "."
          scanners: "secret"
          format: "table"
          exit-code: "1"

      - name: Initialize CodeQL
        uses: github/codeql-action/init@v3
        with:
          languages: java

      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          distribution: "temurin"
          java-version: ${{ matrix.java-version }}
          cache: gradle

      - name: Make gradlew executable
        run: chmod +x ./gradlew

      - name: Build
        run: ./gradlew --no-daemon clean build

      - name: Spotless Check
        run: ./gradlew --no-daemon spotlessCheck

      - name: Tests
        run: ./gradlew --no-daemon test

      - name: Perform CodeQL Analysis
        uses: github/codeql-action/analyze@v3
        with:
          category: "/language:java"

      # 이하 단계는 main 브랜치 push 에서만 실행      
      - name: Configure AWS Credentials
        if: ${{ github.event_name == 'push' && github.ref_name == 'main' }}
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_TO_ASSUME }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Login to Amazon ECR
        if: ${{ github.event_name == 'push' && github.ref_name == 'main' }}
        id: ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Set up QEMU
        if: ${{ github.event_name == 'push' && github.ref_name == 'main' }}
        uses: docker/setup-qemu-action@v3

      - name: Set up Docker Buildx
        if: ${{ github.event_name == 'push' && github.ref_name == 'main' }}
        uses: docker/setup-buildx-action@v3

      - name: Docker metadata
        if: ${{ github.event_name == 'push' && github.ref_name == 'main' }}
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: |
            ${{ steps.ecr.outputs.registry }}/${{ env.ECR_REPOSITORY }}
          tags: |
            type=sha,format=long
            type=raw,value=latest,enable={{is_default_branch}}

      - name: Build and push Docker image (multi-arch)
        if: ${{ github.event_name == 'push' && github.ref_name == 'main' }}
        uses: docker/build-push-action@v6
        with:
          context: .
          file: ./Dockerfile
          push: true

          platforms: linux/amd64,linux/arm64

          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}

          build-args: |
            JAR_FILE=build/libs/*.jar

          cache-from: type=gha
          cache-to: type=gha,mode=max
          
      - name: Write image URI for CodeDeploy
        if: ${{ github.event_name == 'push' && github.ref_name == 'main' }}
        run: |
          set -euo pipefail
          IMAGE_URI=$(echo "${{ steps.meta.outputs.tags }}" | tr ' ' '\n' | grep sha- | head -n 1)
          mkdir -p deploy
          echo "${IMAGE_URI}" > deploy/image-uri.txt

      - name: Create CodeDeploy bundle
        if: ${{ github.event_name == 'push' && github.ref_name == 'main' }}
        run: |
          set -euo pipefail
          test -f appspec.yml
          test -f deploy/image-uri.txt

          mkdir -p dist
          zip -r dist/codedeploy-bundle.zip \
            appspec.yml \
            deploy/ \
            scripts/ \
            -x "*.git*"
            
      - name: Upload bundle to S3
        if: ${{ github.event_name == 'push' && github.ref_name == 'main' }}
        run: |
          set -euo pipefail
          KEY="${S3_PREFIX}/${GITHUB_SHA}/codedeploy-bundle.zip"
          aws s3 cp dist/codedeploy-bundle.zip "s3://${S3_BUCKET}/${KEY}"

      - name: Upload test artifacts
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: be-artifacts-java${{ matrix.java-version }}
          path: |
            build/test-results/test/
            build/reports/tests/test/
            build/reports/jacoco/test/
          retention-days: 7
```

### CI 주요 변경사항

1. ECR Push시 Tag 설정

```yaml
- name: Docker metadata
        if: ${{ github.event_name == 'push' && github.ref_name == 'main' }}
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: |
            ${{ steps.ecr.outputs.registry }}/${{ env.ECR_REPOSITORY }}
          tags: |
            type=sha,format=long
            type=raw,value=latest,enable={{is_default_branch}}
```

의미

- 배포 대상은 **항상 커밋 SHA 기준**
- 롤백 시에도 SHA 단위로 정확히 복구 가능

---

1. Docker 이미지 빌드

```yaml
  - name: Build and push Docker image (multi-arch)
    if: ${{ github.event_name == 'push' && github.ref_name == 'main' }}
    uses: docker/build-push-action@v6
    with:
      context: .
      file: ./Dockerfile
      push: true

      platforms: linux/amd64,linux/arm64

      tags: ${{ steps.meta.outputs.tags }}
      labels: ${{ steps.meta.outputs.labels }}

      build-args: |
        JAR_FILE=build/libs/*.jar

      cache-from: type=gha
      cache-to: type=gha,mode=max
```

- `linux/amd64`, `linux/arm64` 동시 빌드로 arm64 기반 인스턴스도 같이 지원
- 공통 코드 테스트, 검사 등을 제외한 도커 빌드 과정부터는 main에 push된 경우에만 실행됨.

[기존과의 근본적 차이]

| 항목 | 기존 | 신규 |
| --- | --- | --- |
| 배포 단위 | JAR | Docker Image |
| 빌드 위치 | CI | CI |
| 런타임 환경 | EC2 OS 의존 | 컨테이너로 고정 |

[Dockerfile 특징]

- runtime-only
- JRE + JAR만 포함
- 멀티스테이지 빌드 제거
    
    **CI에서 검증된 JAR를 그대로 런타임 이미지에 재사용하여 빌드 타임 감소**
    

---

1. CodeDeploy 번들 생성

**변경 전**

- JAR 파일 자체가 배포 대상

**변경 후**

- CodeDeploy Revision Bundle(zip) 생성
    - `appspec.yml`
    - `scripts/*`
    - `deploy/image-uri.txt`
    - `deploy/.env`

**의미**

- 배포 단위 표준화
- 인스턴스 교체에도 동일한 배포 동작 보장

---

### 2. 새 CD 워크플로우: CodeDeploy로 Blue/Green 배포 트리거

경로 예시: `.github/workflows/backend-cd-codedeploy.yml`

- CI가 완료되면 `workflow_run`으로 실행
- CI가 만든 `cd-metadata` artifact를 내려받아, S3에 업로드된 번들을 기준으로 CodeDeploy 배포를 생성

```yaml
name: Backend CD (CodeDeploy BlueGreen)

on:
  workflow_run:
    workflows: ["Backend CI (Docker)"]
    types: [completed]
    branches: [main]

concurrency:
  group: cd-backend-main
  cancel-in-progress: true

permissions:
  contents: read
  id-token: write

jobs:
  deploy:
    runs-on: ubuntu-latest
    timeout-minutes: 30

    env:
      AWS_REGION: ${{ secrets.AWS_REGION }}
      S3_BUCKET: ${{ secrets.CODEDEPLOY_S3_BUCKET }}
      S3_PREFIX: codedeploy/backend
      CODEDEPLOY_APP: ${{ secrets.CODEDEPLOY_APP }}
      CODEDEPLOY_DG: ${{ secrets.CODEDEPLOY_DEPLOYMENT_GROUP }}

    steps:
      - name: Fail if CI failed
        if: ${{ github.event.workflow_run.conclusion != 'success' }}
        run: |
          echo "CI did not succeed: ${{ github.event.workflow_run.conclusion }}"
          exit 1

      - name: Compute revision from CI head_sha
        id: rev
        run: |
          set -euo pipefail
          SHA="${{ github.event.workflow_run.head_sha }}"
          KEY="${S3_PREFIX}/${SHA}/codedeploy-bundle.zip"
          echo "SHA=${SHA}" >> $GITHUB_OUTPUT
          echo "S3_KEY=${KEY}" >> $GITHUB_OUTPUT

      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_TO_ASSUME }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Create CodeDeploy deployment
        id: deploy
        run: |
          set -euo pipefail
          DEPLOYMENT_ID=$(aws deploy create-deployment \
            --application-name "${CODEDEPLOY_APP}" \
            --deployment-group-name "${CODEDEPLOY_DG}" \
            --revision "revisionType=S3Location,s3Location={bucket=${S3_BUCKET},key=${{ steps.rev.outputs.S3_KEY }},bundleType=zip}" \
            --description "Blue/Green deploy for commit ${{ steps.rev.outputs.SHA }}" \
            --query "deploymentId" --output text)

          echo "DEPLOYMENT_ID=${DEPLOYMENT_ID}" >> $GITHUB_OUTPUT
          echo "Created deployment: ${DEPLOYMENT_ID}"

      - name: Wait for deployment to finish
        run: |
          set -euo pipefail
          aws deploy wait deployment-successful --deployment-id "${{ steps.deploy.outputs.DEPLOYMENT_ID }}"
          echo "Deployment succeeded: ${{ steps.deploy.outputs.DEPLOYMENT_ID }}"

```

### CD 주요 변경사항

1. 배포 방식 변경

**변경 전**

- Artifact(JAR) 전달

**변경 후**

- CI run의 `head_sha`를 기준으로
    - ECR 이미지 태그 계산
    - S3 Revision 경로 계산

효과

- 컨테이너 기반 배포로 환경 의존성 제거 및 파이프라인 구조 단순화

---

1. CodeDeploy Blue/Green 도입

**변경 전**

- Big Bang 배포
- 서비스 중단 발생 가능

**변경 후**

- CodeDeploy Blue/Green
- ALB Target Group 전환
- 실패 시 자동 롤백

효과

- Codedeploy 기반의 무중단 배포을 적용하여 배포 실패 리스크 감소 시킴

---

1. SSH 기반 제어 제거하고 CodeDeploy 제어로 변경

**변경 전**

- SCP + SSH 스크립트

**변경 후**

- CodeDeploy Lifecycle Hooks
    - BeforeInstall
    - ApplicationStop
    - ApplicationStart
    - ValidateService

---

### 3. CodeDeploy용 파일(레포에 추가 필요)

CodeDeploy(EC2)는 **Revision Bundle(zip)** 안에 `appspec.yml`과 hooks script가 있어야 한다.

아래 구조로 레포에 추가했다.

```
appspec.yml
deploy/
  image-uri.txt        # CI가 생성(번들에 포함됨)
  docker-compose.yml   # (선택) compose로 운영 시
scripts/
  before_install.sh
  application_stop.sh
  application_start.sh
  validate_service.sh

```

### 3.1 `appspec.yml` (EC2 / Linux)

```yaml
version: 0.0
os: linux

files:
  - source: /
    destination: /opt/myapi-deploy
    overwrite: true

hooks:
  BeforeInstall:
    - location: scripts/before_install.sh
      timeout: 300
      runas: root

  ApplicationStop:
    - location: scripts/application_stop.sh
      timeout: 300
      runas: root

  ApplicationStart:
    - location: scripts/application_start.sh
      timeout: 600
      runas: root

  ValidateService:
    - location: scripts/validate_service.sh
      timeout: 300
      runas: root

```

---

### 4. 배포 스크립트(EC2에서 Docker 컨테이너 실행)

### 공통 컨셉

- CI가 `deploy/image-uri.txt`에 `123456789012.dkr.ecr.ap-northeast-2.amazonaws.com/myapi-backend:<sha>` 형태로 **이미지 URI**를 넣어 번들에 포함합니다.
- EC2는 해당 URI를 읽고 ECR에서 pull한 뒤 컨테이너를 교체합니다.
- **환경변수는** GitHub Secrets를 런타임 EC2에 직접 주입하는 방식은 CodeDeploy/ASG BlueGreen 구조에서 일관되게 관리하기 어렵기 때문에, **SSM Parameter Store**에서 받아 `.env` 생성하도록 구현했습니다.

### 4.1 `scripts/before_install.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

APP_DIR="/opt/myapi-deploy"
RUNTIME_DIR="/opt/myapi-runtime"
ENV_FILE="${RUNTIME_DIR}/myapi.env"

mkdir -p "${APP_DIR}"
mkdir -p "${RUNTIME_DIR}"

# Docker 설치 확인(이미 AMI에 설치되어 있으면 생략 가능)
if ! command -v docker >/dev/null 2>&1; then
  echo "Docker is not installed. Please install Docker in AMI/UserData."
  exit 1
fi

# (권장) 환경변수 주입: SSM Parameter Store에서 가져와 env 파일 생성
# 예: /myapi/prod/DB_URL, /myapi/prod/JWT_SECRET ...
# 아래는 예시이며, 실제 파라미터 구성에 맞게 수정 필요
AWS_REGION="${AWS_REGION:-ap-northeast-2}"
SSM_PATH_PREFIX="${SSM_PATH_PREFIX:-/myapi/prod/}"

if command -v aws >/dev/null 2>&1; then
  echo "Fetching env from SSM path: ${SSM_PATH_PREFIX}"
  aws ssm get-parameters-by-path \
    --region "${AWS_REGION}" \
    --path "${SSM_PATH_PREFIX}" \
    --with-decryption \
    --query "Parameters[*].[Name,Value]" \
    --output text \
    | awk -v prefix="${SSM_PATH_PREFIX}" '{gsub(prefix,"",$1); printf("%s=%s\n",$1,$2)}' \
    > "${ENV_FILE}" || true
fi

chmod 600 "${ENV_FILE}" || true

echo "before_install completed"

```

### 4.2 `scripts/application_stop.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

CONTAINER_NAME="${CONTAINER_NAME:-myapi-backend}"

if docker ps -a --format '{{.Names}}' | grep -q "^${CONTAINER_NAME}$"; then
  echo "Stopping container: ${CONTAINER_NAME}"
  docker stop "${CONTAINER_NAME}" || true
  docker rm "${CONTAINER_NAME}" || true
else
  echo "No existing container to stop"
fi

```

### 4.3 `scripts/application_start.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

APP_DIR="/opt/myapi-deploy"
RUNTIME_DIR="/opt/myapi-runtime"
ENV_FILE="${RUNTIME_DIR}/myapi.env"

IMAGE_URI="$(cat "${APP_DIR}/deploy/image-uri.txt")"
CONTAINER_NAME="${CONTAINER_NAME:-myapi-backend}"
PORT="${PORT:-8080}"

echo "Starting container from image: ${IMAGE_URI}"

# ECR 로그인
REGISTRY="$(echo "${IMAGE_URI}" | cut -d'/' -f1)"
AWS_REGION="${AWS_REGION:-ap-northeast-2}"

aws ecr get-login-password --region "${AWS_REGION}" \
  | docker login --username AWS --password-stdin "${REGISTRY}"

docker pull "${IMAGE_URI}"

# 컨테이너 실행
docker run -d \
  --name "${CONTAINER_NAME}" \
  --restart always \
  --env-file "${ENV_FILE}" \
  -p "${PORT}:8080" \
  "${IMAGE_URI}"

echo "application_start completed"

```

### 4.4 `scripts/validate_service.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

HEALTH_URL="${HEALTH_URL:-http://127.0.0.1:8080/actuator/health}"
HEALTH_TIMEOUT="${HEALTH_TIMEOUT:-60}"
HEALTH_INTERVAL="${HEALTH_INTERVAL:-5}"

elapsed=0
until [ "$(curl -s -o /dev/null -w "%{http_code}" "${HEALTH_URL}")" = "200" ]; do
  if [ "${elapsed}" -ge "${HEALTH_TIMEOUT}" ]; then
    echo "Health check failed after ${HEALTH_TIMEOUT}s"
    exit 1
  fi
  echo "Waiting... (${elapsed}s / ${HEALTH_TIMEOUT}s)"
  sleep "${HEALTH_INTERVAL}"
  elapsed=$((elapsed + HEALTH_INTERVAL))
done

echo "ValidateService OK (200)"

```

---

### 5. Dockerfile

```docker
FROM eclipse-temurin:17-jre

WORKDIR /app

ARG JAR_FILE
COPY ${JAR_FILE} /app/app.jar

EXPOSE 8080
ENTRYPOINT ["java","-jar","/app/app.jar"]

```

CI의 docker build action에서 아래처럼 JAR 경로를 넘기므로 동작합니다:

```bash
build-args: |
           JAR_FILE=build/libs/*.jar
```

---

### 6. GitHub Secrets 체크리스트

워크플로우에서 참조하는 Secrets(최소):

- `AWS_ROLE_TO_ASSUME` (OIDC AssumeRole ARN)
- `AWS_REGION`
- `ECR_REPOSITORY`
- `CODEDEPLOY_S3_BUCKET`
- `CODEDEPLOY_APP`
- `CODEDEPLOY_DEPLOYMENT_GROUP`