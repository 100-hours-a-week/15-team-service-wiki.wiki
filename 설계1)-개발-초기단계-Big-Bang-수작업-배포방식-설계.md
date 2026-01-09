# 0. Big Bang 배포

: 개발 초기단계 (v1 개발) 에서 채택한 가장 단순한 수작업 배포 방식

“단일 인스턴스 기반 수동 빅뱅 배포 방식”

<img width="302" height="252" alt="image" src="https://github.com/user-attachments/assets/9e479641-628f-46f1-9535-235c6aea53a2" />


- 빅뱅 배포 : **소프트웨어 개발시, 애플리케이션 전체 서버를 한 번에 다운 시킨 후, 새로운 버전의 애플리케이션 서버들을 한꺼번에 다시 교체 배포하는 전략** <br/> (기존 시스템을 완전히 새로운 버전으로 한번에 교체)
- 단일 인스턴스 : 1대의 인스턴스에 프론트엔드, 백엔드 서버, AI 서버 배포
- 수동 배포 : 개발자가 직접 쉘 스크립트를 실행하여 git pull + build 후 수동 배포 수행

<br/>

# 1. 도입 배경 및 필요성

## 1. 서비스 사용자 수 가정

- **핵심 타겟:** 국내 신입 및 주니어 개발자(3년 차 미만)와 취업 준비생(컴퓨터공학 전공생 포함)
- **시장 규모:** 정부 통계에 따르면 국내 소프트웨어 전문 인력은 매년 약 8 ~ 10만 명씩 추가 양성되고 있으며, 전체 개발자 규모(Git에 가입한 한국 개발자)는 약 266만 명으로 추산됨. 이 중 취업/이직 시장에 활발히 참여하는 주니어 계층은 약 **10 ~ 15만 명** 수준
- **추정 점유율:** 이 중 v3 기준 15~20%가 'AI 기반 커리어 관리'의 얼리어답터로 유입된다고 가정

⇒ 우리 서비스는 v3 기준 **최종 가입자 수 2 ~ 3만명을 목표**로 한다.

## 각 버전 별 사용자 규모(MAU) 목표 설정

- v1 : 이력서 자동 생성 기능
    - MAU = 2000
    - 일회성이 강한 기능임
    - 목표 가입자 수의 10%인 2 ~ 3천명을 v1 목표 가입자수로 설정
    - 초기 서비스이므로 MAU는 넉넉하게 2000명으로 설정
- v2 : 면접 기능, AI chat 기능 도입
    - MAU = 5000
    - 지속적으로 사용될 수 있는 기능이며, 지속 접속자 수가 많아질 것으로 추정
    - 목표 가입자수의 약 20%인 5천명을 v2 목표 MAU로 설정
- v3 : 사용자 간 채팅 기능 도입
    - MAU = 10000 ~ 15000
    - v3 기준 가입자 수는 최대 3만명이 목표였음.
    - MAU는 그 중 30%로, 성수기에 50% 까지 증가할 것으로 예상

## 기능별 사용자 부하 시나리오

- 이력서 생성 기능 (v1)
    - 이력서 생성에 소요되는 시간은 평균적으로 60s 로 김.
    - 목표 MAU 2000명 중 DAU를 10 ~ 20%로 가정 시
    - 하루 접속자 중 이력서를 “생성”하는 사람을 15 ~ 25%로, “조회”하는 사람을 75 ~ 85%로 가정
    - 그 중 약 5%의 사람이 특정 1분동안 “동시에” 이력서를 생성 요청할 수 있음
    
    ⇒ 0.15 * 0.2 * 0.05 = 약 0.0015 (0.15%)
    
    ⇒ 2000명 중 0.15% 가 동시 생성 요청 가능 : RPM = 3 / QPS = 0.05
    
    [ v1, v2, v3 QPS 증가 시나리오 ]
    
    | 동시요청(동시처리중) | QPS
    -- | -- | --
    v1 | 3건 | 0.05
    v2 | 9건 | 0.15
    v3 | 18건 | 0.3

<br/>

- 이력서 AI agent 수정 기능 (v2)
    - 요청 한번 당 수정 + 답변에 소요되는 시간은 10 ~ 30s (평균 20s)
    - 대화형 기능이므로 일회성 요청이 아닌 지속적 요청이 가능함.
    - 사용자가 해당 기능을 계속 사용하는 상황에서, 한 명 당 평균 QPS 0.05로 계산됨
    - 평균 동시 사용자 수
        - v2 : 25명
            - 목표 MAU 5000명 중 DAU 10 ~ 20%로 가정 시 750명
            - 보수적으로 가정했을 때, 그 중 이력서를 “수정”하는 사람은 30%로 가정, 주요 시간대를 5시간으로 가정하고 사용자가 30분간 해당 기능을 사용한다고 가정했을 때, 25명의 사용자가 동시 사용가능
            - 사용자 전체 QPS = 0.05 * 25 = 1.25
        - v3 : 50명
            - 목표 MAU 10000 ~ 15000명 기준

    | 동시요청/1분 (평균/피크) | QPS(평균/피크)
    -- | -- | --
    v2 | 25건/50건 | 1.25/2.5
    v3 | 50건/100건 | 2.5/5.0

<br/>

- 면접 AI 연습 기능 (v2)
    - 이용자 1명의 QPS (평균/피크) : 0.05/0.1
    - 요청 한번당 5초 ~ 10초 (평균 7.5초)
    - 평균 동시사용자수
        - v2 : 25명
        - v3 : 50명

    | 동시요청/1분 (평균/피크) | QPS(평균/피크)
    -- | -- | --
    v2 | 9.375/18.75 | 1.25/2.5
    v3 | 18.75/37.5 | 2.5/5.0

<br/>

- 채팅 기능 (v3)
    - 목표 MAU 10000 ~ 15000명 기준
    - 15000명 기준 DAU 20%로 가정 시 하루 3000명 접속
    - 채팅은 누구나 언제든지 쉽게 사용할 수 있는 기능
    - 이중 50%가 피크상황에 채팅기능에만 몰린다고 가정하면 1500명 동시접속 가능
    - 나머지 1500명은 하루 주요사용시간대에 나누어 접속한다.
    - 보수적으로 가정 시, 주요사용시간대가 총 5시간이라고 하면 한시간에 300명이 동시접속
    
    채팅 기능 동시접속자 수용인원 설정 (평균/피크) | 400/1600 명
    -- | --
    한 채팅방당 동시접속자 수 (평균/피크) | 50/200 명 (채팅방 8개)
    사용자 1명의 MPS (평균/피크) | 0.05/0.5
    Ingress MPS | 20/800 (400 * 0.05/1600 * 0.5)
    Egress MPS 추정치 (평균/피크) | 1000/160000 (20 * 50 / 800 * 200)


현재 우리 서비스는 개발 초기 단게이며 MVP(v1) 배포를 목표로 한다. 
<br/>
때문에 아래와 같은 이유로 초기단계에서는 우선 단일인스턴스 빅뱅 배포 방식을 설계하기로 결정했다.

<br/>

1. **리소스 절약 / 빠른 배포**
    - 초기 단계 (MVP 개발 단계) 에서는 빠른 배포 후에 유저 피드백을 가능한 빨리 수용해서 서비스 구조, 인프라를 확장시키는 것이 중요하다.
    - 인프라 자동화를 위해서는 CI/CD 구축, 도커 이미지 최적화 등 고려해야 할 사항이 많으며 복잡한 인프라를 구현하기 위해서는 보안, 안정성, 인프라간 연결 등 부가적으로 고려해야 할 사항이 많지만 팀 인원 및 리소스는 한정되어 있다.
    - 코스트가 큰 인프라 자동화, 복잡한 인프라 구현에 리소스를 투자하는 대신, 복잡한 툴 없이 단순하게 배포 후 빠른 사용자 피드백 확보에 집중해야 한다.
2. **오버엔지니어링 방지**
    - 초기 MVP 서비스는 기능이 아직 구체화되기 이전 단계이며, 복잡한 아키텍처 (MSA 등) 가 반드시 요구되지는 않는다.
    - 단일 인스턴스에서 프론트엔드, 백엔드, DB, AI 서버를 통합 관리하는 단순 구조로도 충분히 초기 운영자체는 가능 하다.
    - MVP 단계에서는 MAU를 2000명이 목표로 하며, 주요 기능인 이력서 생성 기능은 평균 RPM이 3밖에 되지 않는, 저빈도 고코스트 요청이다. <br/>
    나아가 이 추정값은 MVP 서비스가 잘되었을 경우를 가정하며, 실제로 이렇게 많은 MAU가 몰릴 지도 미지수이다. <br/>
    유저의 수와 RPM이 많지도 않고 이마저도 불확실한 상황에서, ELB, 다중 BE/AI 인스턴스등의 설계는 오버 엔지니어링이며 필요 이상의 과금이 발생한다.
    - 복잡한 배포 방식을 위한 시간 투자가 아닌, 실질적으로 동작하는 기능 구현에 집중해야 한다.
3. **비즈니스 및 운영**
    - 위에서 언급했듯 빠른 사용자 반응 확보를 통한 지속가능한 기능 고도화가 최우선 목표이다.
    - 예상 사용자 수(DAU 약 200명)와 트래픽 규모를 고려했을 때, 비활성 시간대의 다운타임(약 3 ~ 5분) 발생은 비즈니스 리스크로 충분히 감수 가능한 수준이다.
    - 이후 사용자 수와 트래픽이 증가하거나, 서비스 중요도가 높아질 경우 CI/CD, 무중단 배포 및 인스턴스 증가 등으로 점진적으로 고도화하는 방법이 리소스 및 과금 절약이 가능하다.

<br/>

### 현행 배포방식의 한계

1. **배포 시간 및 효율성**
    - **지속적 배포, 유지보수의 어려움** : 배포는 단순하게 진행할 수 있으나, 자동화되어 있지 않으므로 매번 수동 배포해야한다. 변경사항 발생으로 인해 재배포가 필요할 때 일일이 배포코드 수동 수정, 서버 수동 다운, 서버 수동 재가동해야 해서 지속성이 좋지 않고 유지보수도 쉽지 않다.
    - **운영 복잡성 증가** : 단일 스크립트로 통합 배포하지 않고, 자동화가 되어있지 않기 때문에, 매번 자잘한 배포시마다 프론트/백엔드/AI를 각기 수동으로 관리해야 하며, **애플리케이션 장애** 하나라도 발생하면 전체 플로우가 깨질 수 있다.
    - **다운타임** : 전체 서버를 한번에 다운 시킨 후 한번에 교체/재가동 하는 배포방식이라 실질적으로는 서버가 중단되어 약 5분의 다운타임이 발생하고, 이동안 서비스가 불가하다.
    
    ⇒ 하지만 배포 빈도가 낮고 사용자가 적은 MVP 개발 단계에서는 지속적으로 유지보수할 만큼 빅뱅배포방식을 길게 유지하지 않으며, 다운타임 및 운영 복잡성 또한 치명적이지 않을 수 있다.
    
2. 단일 인스턴스 배포
    - SPOF : 단일 인스턴스는 개발/운영/관리의 관점에서는 쉬운 배포방식이나, 애플리케이션 중 한 곳에 문제가 생기면 서비스 전체가 다운되는 SPOF 문제를 야기할 수 있다.
    
    ⇒ 초기 서비스는 복잡한 기능이 많지 않으며, 재배포의 빈도가 빠르지 않아, 애플리케이션이 죽는 일은 v3 보다는 적다. 그렇다고 SPOF 문제가 발생하지 않는다는것은 아니지만, MVP배포에서는 치명적이지 않으므로 그보다 더 중요한 빠른 배포 / 리소스 절약에 초점을 두고 해당 리스크는 감수할 만 하다.
    
3. **품질 및 안정성 문제**
    - **인적 오류** : 수작업 배포 방식은 명령어 오타, 설정 누락, 순서 오류 등 인적 실수 발생 가능성 높고, 이로 인한 오류 발생 시 배포 과정 디버깅에 시간이 오히려 더 소모될 수 있다
    - **테스트 자동화 부족 :** CI를 설정하지 않았기 때문에 배포마다 테스트를 수동으로 반복 수행하고 있어 전체 작업 시간에 부담이 된다
    - **긴급 대응력 부족** : 장애 발생 시, 수동 롤백이 필요하고 긴급 패치가 어려워 장애가 장시간 이어질 수 있다
4. **환경 불일치 문제**
    - **로컬/운영 환경 차이 :** Docker 이미지 등으로 배포환경을 미리 설정하지 않으므로 빌드 환경과 배포 환경의 버전차이로 인한 예상치 못한 예외가 발생할 수 있다.
    - 빌드 환경 문제 해결을 위해 배포 환경에서 소스코드 최신화 (git pull) 후 배포 환경에서 빌드를 하는 방식도 사용 가능 하나, 오히려 서버가 무거워지고 git 등의 추가 툴을 깔아야 하는 비효율이 발생한다.
    - **설정 파일 관리**: 환경변수 등 주요 설정 파일을 터미널 명령어 혹은 쉘 스크립트 수작업으로 복사/수정하면서 누락, 오타 발생 가능하며, SSH키, DB 접근 정보 등이 수동으로 관리되고 있어 권한 통제나 키 유출 사고 가능성 또한 존재한다.

<br/>

# 2. 인프라 아키텍처 다이어그램

<img width="974" height="486" alt="Screenshot 2026-01-07 at 3 08 10 PM" src="https://github.com/user-attachments/assets/4206a74c-61c5-4a2d-ba71-1ef4194e4cde" />


1. Route53을 사용하여 DNS를 관리
2. EC2 t4g.large 단일 인스턴스 (FE, BE, AI, NginX)
3. 서버내부 NginX를 통해 각 애플리케이션 포트로 라우팅
4. RDS for MySQL
5. LLM 추론은 우선 외부 모델 API 호출 / 추후에 Runpod 구성


<br/>

# 3. 인프라 기술 요소 명세

## 3.1. 클라우드 컴퓨팅 플랫폼 : AWS 사용


  | AWS | Azure | GCP
-- | -- | -- | --
특장점 | 컴퓨팅 성능, 안정성, 서비스 다양성 | 하이브리드 클라우드, 네트워킹, MS 소프트웨어 연동 | AI, 머신러닝, 빅데이터 분석, 가격 경쟁력
컴퓨팅 | EC2(Elastic Compute Cloud)다양한 인스턴스 유형 제공 | Virtual Machines(VMs)Windows 환경과의 뛰어난 통합성, 다양한 구성 제공 | Compute Engine(GCE)빠른 VM 부팅 속도, 유연한 커스텀 머신 타입 제공
스토리지 | S3(Simple Storage Service)11 nines의 내구성 제공 | Blob Storage다양한 접근 계층(Hot, Cool, Archive) 제공 , 엔터프라이즈 환경 통합 용이 | Cloud Storage단순성, 자동 리전 복제, 비용 효율성 강조
데이터베이스 | RDS(Relational Database Service)다양한 DB엔진 지원(MySQL, PostgreSQL, Oracle 등) | SQL DatabaseMS SQL Server 기반, Azure 환경 통합 | Cloud SQLMySQL, PostgreSQL, SQL Server 지원
가격 | 비교적 높은 가격 | 중간 가격 | 저렴한 가격 유연한 계약 조건
보안 및 규정 준수 | 강력한 보안 및 자동 복구 시스템 | 보안 및 트래픽 관리 강점 | 구글의 글로벌 인프라 보안 및 AI 기반 보호
점유율 | 33% | 21% | 11%



- AWS가 과금 가격은 비교적 높음
- 리전과 가용 영역 수는 플랫폼별로 Azure > AWS > GCP 순으로 많다.

### 그럼에도 불구하고 AWS를 채택한 이유

1. AWS 사용 경험을 가진 개발자가 다수
    - 실제로 우리 팀 클라우드 인원들도 AWS 를 통한 서비스 배포 경험이 3회 이상.
    - 프로젝트 투입이 즉각적으로 가능하여 시간을 절약하고 빠른 MVP 배포가 가능하다.
2. 초기 MVP 배포에선 치명적이지 않은 가격차이
    - t4g.large 기준 4주 내내 켜놓았을 시 과금은 약 67,000₩
    - S3 + RDS를 4주 내내 켜놓아도 과금은 약 30,000₩ 으로,
    - 모두 합쳐도 10만원을 넘지 않는다.
    - 전체 개발 기간 중 100만원 예산 내에서 10만원은 충분히 투자할 수 있는 과금량.
3. 높은 시장 점유율이 주는 안정성과 생태계
    - 개발 중 발생하는 문제에 대해 인터넷상에 가장 많은 해결책이 존재하고 이는 개발 속도와 직결됨
    - 대부분의 DevOps 툴, 보안 솔루션 서비스들이 AWS를 지원함
        - 추후 사용할 Docker, k8s도 지원
4. 범용적인 인프라
    - Azure는 윈도우에 강점을 가져 MS 환경에 좋지만 Windows 환경이 아니면 매력이 떨어질 수 있고, GCP는 AI/빅데이터에 특화되었지만 일반적인 웹앱 서비스에는 호환성이 부족할 수 있다.
    - 하지만 AWS는 범용적이고 유연한 인프라를 지원한다. 리눅스/윈도우, 웹/앱, 엔터프라이즈/스타트업 등 어떤 환경과 규모에서도 평균 이상의 성능과 기능을 보장한다.
    - MySQL, PostgreSQL, Oracle 등 상용 및 오픈소스 DB 엔진을 가장 폭넓고 안정적으로 지원하고 특정 벤더에 종속되지 않아 다양한 기술 스택을 유연하게 가져갈 수 있다.

---

## 3.2. EC2 인스턴스 : t4g.large 인스턴스 1대

t4g.large 인스턴스 1대로 모든 애플리케이션(AI 추론 제외)을 실행하도록 인프라를 구성했다.

- EC2 인스턴스 1대를 사용했기 때문에 인스턴스를 여러 개 사용한 방법보다 비용 효율성이 뛰어나다.
- 서비스 간 통신이 로컬에서 발생하기 때문에 매우 빠르다.
- 그리고 운영 대상이 하나이기 때문에 OS 패치, 방화벽 설정, 모니터링 등의 관리 비용도 감소한다.

### 스펙 산정 기준

1. t 계열 인스턴스는 burstable 인스턴스이기 때문에 순간 트래픽 증가시 성능이 일시적으로 증가하여 부하를 견딜 수있고, 초기 단계의 적은 부하에 충분한 성능을 가지고있다. (저렴한 기본 성능 + 필요 시 버스트)
    - 지속적으로 높은 CPU 사용률이 요구되는 서비스가 아닌, 평상시에 안정적인 CPU 사용량을 가지면서 특정 피크시점에 부하가 몰릴 수도 있는 서비스에 적합하기 때문이다.
2. ARM 기반 CPU 인스턴스인 t4g는 t3 대비 저렴하고 성능이 뛰어나다.
    - 우리 서비스에서 실행되는 Java, Python 애플리케이션 런타임은 ARM64 빌드를 공식적으로 지원하고 JNI나 네이티브 확장을 사용하지 않기 때문에, ARM을 사용하면서 생기는 문제가 발생하지 않는다.
    - AWS Graviton2 (ARM Neoverse) 기반 t4g는 t3 대비 최대 40% 더 높은 성능과 약 20% 더 낮은 온디맨드 요금을 제공하며, 비용 최적화가 우선인 MVP 개발에도 적합하다.
    - 수치비교

    인스턴스 | 온디맨드 과금 | Unlimited 모드 추가 과금
    -- | -- | --
    t2.large | 0.0928$/hr | 0.05$/hr
    t3.large | 0.0836$/hr | 0.05$/hr
    t3a.large | 0.0752$/hr | 0.05$/hr
    t4g.large | 0.0672$/hr | 0.04$/hr

    <img width="401" height="300" alt="Screenshot 2026-01-07 at 4 07 51 PM" src="https://github.com/user-attachments/assets/df21a7e3-fd99-4d63-8985-9b386b633247" />

    - 예상 과금
        - 예산 : 전체 개발기간 중 100만원 이내
        - MVP 개발 기간 중 마지막 1주 + 서비스 운영기간 1주 + v2 개발기간 첫 2주동안 사용 예정
        - 총 4주 = 45.16$ = 67,000₩ (100만원 예산 내에서 충분히 합리적)
    
3. 수용 가능 사용자 추산 / 예상 메모리 사용량
    
    : spring boot 서버 + nginx + fastapi를 모두 하나의 인스턴스에서 실행하기 때문에 RAM 용량이 4GB인 medium 인스턴스로는 부하 시 OOM이나 GC로 인한 성능저하가 발생할 수 있다
    
    ⇒ 따라서 8GB인 large 인스턴스를 선택했다.

      | 예상 메모리 사용량 | 고부하 시
    -- | -- | --
    Spring Boot | 1GB | 2GB
    NginX | 50MB | 150MB
    FastAPI | 200MB | 500MB
    OS | 1GB | 1.5GB
    총 계 | 2.25GB | 4.15GB

    - **Spring Boot 애플리케이션**
        - JVM 기반으로 동작하며, 힙 메모리(Xmx) 외에도 Metaspace, 스레드 스택, 네이티브 메모리 등을 포함한 RSS(실제 프로세스 메모리 사용량) 기준으로는 메모리 사용량이 힙 크기보다 크게 나타난다. 일반적으로 Xmx를 1GB로 가정했을 시 프로세스 전체 사용 메모리는 구현방식에 따라 1.2 ~ 1.8GB 까지 가능하다.
        - MAU 2000 → DAU 400으로 보수적으로 가정시, 피크 시 동시 접속 100 ~ 200명으로 가정이 가능하다. 이 때 스레드 스택 (200개 x 1 ~ 2MB = 1 ~ 200MB) 만큼 더 늘어날 수 있으며, DTO, 컨트롤러 로직, DB 쿼리 결과, 세션, 캐시, GC 여유 공간 확보 등으로 인해 2GB 이상까지 사용될 수 있다.
        - vCPU가 2개면 이 200개의 스레드가 2개의 CPU에 분산되어 병렬 실행되어 처리량이 2배까지 증가 가능하다. (한 vCPU에 스레드가 너무 많아지면 오히려 스위칭 오버헤드가 늘어날 수 있으므로)
        - 가벼운 Spring Boot 애플리케이션 기준 (회원가입/게시글CRUD 기능만 존재) 0.331GB 메모리를 이미 점유하고 있는 모습
        
            <img width="531" height="87" alt="Screenshot 2026-01-08 at 3 32 44 PM" src="https://github.com/user-attachments/assets/9fbdb45c-cc6b-4415-97a1-fdb226c7e6a8" />

        
            - 우리 서비스는 채팅기능, 지속적 AI 호출등의 호출이 잦은 다른 기능들까지 추가되어있음을 감안하면, 기본적으로 실행되는 Spring Boot의 메모리 사용량도 훨씬 많을 것이며, 유저가 늘어났을 때의 메모리 증가폭 또한 클 것이다.

        - wrk를 통해서 100명 VU로 60초동안 부하를 준 결과, 0.534까지 약 200MB 더 늘어난 모습
                
            <img width="717" height="102" alt="Screenshot 2026-01-08 at 3 42 13 PM" src="https://github.com/user-attachments/assets/feeacb21-f3b6-488a-a5c8-0a6a1de4c42b" />

            <img width="543" height="100" alt="Screenshot 2026-01-08 at 3 45 49 PM" src="https://github.com/user-attachments/assets/52bab425-0fe7-4d0f-b274-384eba2bae3d" />
        
            - DB 접근도 없는 post 조회 API임에도 불구하고 100명의 사용자로 인해 200MB의 메모리를 더 사용하게 되었다. 고부하 상황 + DB 접근 상황에서는 훨씬 많은 메모리가 추가로 점유될 것으로 보임

    - **NginX**

        - NginX 는 이벤트 기반 아키텍처를 사용하여 요청당 스레드를 생성하지 않으며, 기본 설정 기준 메모리 사용량은 20 ~ 50MB 수준이다. 다만 proxy buffering 및 동시 연결 수 증가 시 worker 프로세스의 버퍼 사용량이 증가하여 고부하 상황에서는 최대 100 ~ 150MB까지 증가할 수 있다.
    
    - **FastAPI**
    
        - FastAPI는 Python ASGI 기반으로 동작하며, 단일 프로세스 기준 약 100MB 내외의 메모리를 사용한다. Gunicorn 기반 다중 워커 구성 시 워커 수에 비례하여 메모리 사용량이 증가하며, 일반적으로 200 ~ 500MB 범위에서 동작한다.
    
    - **OS**
    
        - Ubuntu 환경에서 기본 데몬과 커널 버퍼, 파일 시스템 캐시를 포함한 OS 메모리 사용량은 일반적으로 700MB ~ 1GB 수준이며, 네트워크 및 디스크 I/O 증가 시 약 1.5GB까지 증가할 수 있다.
         
        <img width="569" height="61" alt="Screenshot 2026-01-08 at 3 10 52 PM" src="https://github.com/user-attachments/assets/1e9d35f2-a2dd-47a7-87aa-a48a02e225ee" />

        ⇒ 인스턴스 시작 직후의 메모리. OS가 캐시/커널/예약분/사용중인 메모리를 제외하고 7.1GB만 남은 상태

        : 약 1GB 점유중

---
    
## 3.3. RDS

MySQL을 단일 인스턴스 서버내부에 설치하지 않고 MVP 단계부터 RDS로 분리하여 사용한 이유

: 단일 인스턴스 서버에 MySQL만 깔아도 바로 DB로서 기능이 가능하므로 지금 당장의 개발 속도는 아주 빠르게 진행할 수 있지만,

- 인스턴스 스펙 증가 비용
    - DB는 연결/쿼리마다 per-connection 버퍼가 누적되면서 사용 메모리도 비례해서 함께 증가한다.
    - MySQL 공식문서에 따르면 MySQL 운영 권장치는 메모리의 50 ~ 75%이다. (https://dev.mysql.com/doc/refman/8.4/en/memory-use.html?utm_source=chatgpt.com)
    - 3.2.에서 계산한 우리 서비스 애플리케이션 사용 메모리는 4.15GB로 이미 50%를 넘어선다.
    - 따라서 MySQL의 메모리사용량을 더 작게 제한해야 하는데, 이 경우 DB가 조금만 커지거나 쿼리가 무거워져도 디스크 I/O가 증가하며 전체 서버 성능 악화로 이어진다.
    
    ⇒ 따라서 16GB RAM을 가진 xlarge 인스턴스로 업그레이드 해야하는데, 비용이 월 60 달러 증가하게 된다. 이 비용이면 db.t4g.medium 단일 AZ RDS를 사용하여 관리와 백업에 필요한 운영 부담을 감소시키고, 인프라 비용까지 절감하는 것이 훨씬 효율적이다.
    
- v2이후 DB 분리 시 마이그레이션 비용 : 서버 인프라 변경 시 서버내부 MySQL → RDS로 마이그레이션하는 비용과 시간이 더 크게 발생하며, 운영 환경 자체를 바꾸는 작업이라 리스크도 크다.
- 장애 시 복구 리스크 : DB 또한 단일 인스턴스 내부에 위치시켰을 때, 한 애플리케이션에만 문제가 생기더라도 서버가 다운될 수도 있다. 이 때 DB도 같이 정지되고, 이 동안 데이터의 영속성을 유지할 수 없을 수도 있기 때문에 불안정하다. DB는 애플리케이션과 격리시켜 영속성을 유지할 수 있도록 해야 한다.
- 디스크 분리 불가능 : 애플리케이션에 사용되는 디스크를 DB가 공유하게 되므로 애플리케이션에 사용되는 디스크 용량이 부족해지는 상황이 발생할 수 있으며, 이는 애플리케이션과 DB 모두에게 부담을 준다. 디스크 용량 증가 및 추가 과금까지 고려해야 한다.
- 또한 성능 격리가 불가능하기 때문에 DB 병목이 서버 전체의 병목으로 이어진다.

---

## 3.4 NginX

: BE, AI 서버로의 라우팅 기능과 함께 **FE 정적리소스까지 서빙하는 웹서버**의 기능을 하는 리버스 프록시가 필요하다.
Nginx의 주요 특징
1. Nginx는 설정 파일을 통해 리버스 프록시, 로드밸런싱, 정적 서빙, 프록시, 캐싱, 리라이트, SSL 등 다양한 기능들을 세밀하게 설정할 수 있다.
2. 때문에 ELB, 별도의 웹서버등을 사용하지 않아도 되어 비용 절감이 가능하다.
3. 요청이 많고 I/O 대기가 긴 서비스 이므로, 이벤트 기반 처리를 통한 다수의 동시 연결을 다루는데 유리하다.
4. 설정 파일을 직접 수정하고 적용해야 하기 때문에 동적 환경에는 부적합하지만 구조가 단순한 현재 MVP에는 적합.
5. 지연시간이 매우 안정적이고, p95, p99 등 어떤 백분위수에서도 지연시간이 발생하지 않는다.

<img width="1024" height="512" alt="image" src="https://github.com/user-attachments/assets/74f8a202-343f-46eb-b176-ec94e01a304a" />

[https://blog.nginx.org/blog/nginx-and-haproxy-testing-user-experience-in-the-cloud](https://blog.nginx.org/blog/nginx-and-haproxy-testing-user-experience-in-the-cloud) 

- 다른 웹서버들과 비교
    - Caddy
        
        : 2015년 처음 출시된 웹서버로 이벤트 기반 처리인 점은 비슷하나, 설정이 단순하여 개인 프로젝트에서 많이 사용된다. 그러나 구체적인 조건부 캐시 설정이나, 복잡한 L7 제어에는 기능적 한계가 있다. 
        
    - Traefik
        
        : 컨테이너/서비스 자동인식 기능과, 동적 라우팅이 특장점이지만 현재 구조에서는 과설계이고 정적 파일 서빙 기능이 없기 때문에 별도의 파일 서빙 솔루션이 필요하므로 부적합하다.
        
    - Apache Event MPM
        
        : keep-alive만 이벤트로 처리하고 실제 내용 전송은 여전히 스레드 기반이라서 nginx보다 성능이 떨어진다. 프록시나 로드밸런싱 기능은 본질적으로 I/O 지연이 많은 워크로드라서 스레드 기반 서버는 구조적으로 불리하다.
        
    - HAProxy
        
        고성능 로드밸런싱 서버로 다양한 로드밸런싱 알고리즘을 제공한다. 그러나 정적 파일 서빙 기능이 없으며, 위의 HAProxy 지연시간이 백분위가 올라가면 nginx와 비교했을때 많이 증가한다.
        
    - H2O
        
        : HTTP/2, HTTP/3 중심으로 성능 최적화가 이루어져 아주 빠른 성능을 가지고 있다. 그러나 로드 밸런싱의 세부 정책 등 부하 분산 기능이 빈약하다. 가장 큰 단점은 2019년 이후 정식 릴리즈가 없어 추후 보안이나 관리에 문제가 발생할 수 있다.

- 결론
    
    나열 된 웹 서버에 대하여 아래 조건 5가지를 검토한 결과
    
    - 이벤트 기반 처리로 수 만개 동시 연결 가능
    - 정기적인 유지 보수가 되는 애플리케이션
    - 정적 파일 배포 기능 보유
    - 안정적인 리버스 프록시 성능, 지연시간
    - 프로덕션에서 검증된 안정성
    
    가장 조건에 부합하는 웹서버는 nginx로 판단하였고, nginx를 사용하기로 결정하였다.
---

## 3.5. FastAPI

- 비동기 AI모델 응답 : FastAPI는 비동기를 지원해 LLM 응답과 같이 I/O 대기 시간이 큰 워크로드에서 높은 동시성을 달성할 수 있으며, python 기반 프레임워크이기 때문에 python이 주류인 여러 AI 라이브러리와 통합이 수월하다.
- 애플리케이션 분리 및 개발 분담 : BE 서버에서 AI모델을 바로 호출할 수 있지만, AI모델을 호출하는 서버를 따로 분리함으로서 기능별 분리, 디버깅, 개발이 가능하고 오류발생 시 제어가 수월하다. 또한, AI 담당 인원이 BE와 별개로 개발을 진행해 분업이 용이하고 빠른 MVP 배포가 가능하다.

---

## 3.6. LLM API

- MVP 모델은 빠른 배포가 중요하다. AI 모델 최적화가 완료될 때 까지 기다리지 않고 우선 기능이 가능한 외부 LLM API를 호출하는 방식을 통해 “이력서 생성 기능”을 구현하여 서비스를 제공한다.
- 초기 배포 상황에서 AI 모델을 서빙할 인프라를 구성하는데 드는 시간 및 인프라 리소스를 절약한다.
- 동시에 AI 개발자는 AI 모델 커스터마이징 및 우리 서비스 도메인에 맞춰 성능 최적화를 진행한다. AI 모델 준비가 끝난 후 서비스전용 커스텀 AI 모델을 서빙하고, 필요한 AI 모델 서버 인프라를 구성한다.

---

## 3.7. Route53

- HTTPS로의 확장을 위해서는 인증서를 발급해야 하고, 이를 위해서는 도메인이 반드시 필요하다.
- 대부분의 인프라가 AWS 위에서 동작하기 때문에 AWS에서 제공하는 Route53을 사용하면 AWS내 여러 서비스와 인프라를 쉽게 하나의 도메인으로 관리할 수 있으며 DNS 기반 고급 라우팅 정책을 적용할 수 있다.


<br/>

# 4. 배포 방식 다이어그램

<img width="946" height="270" alt="Screenshot 2026-01-07 at 10 04 29 PM" src="https://github.com/user-attachments/assets/305b235d-79d5-41dd-9207-0d7460c658d7" />

- BE / FE / AI 모두 공통적으로 서버 환경, 의존성 버전 체크 → 없을 시 모두 다운로드 / 환경 구축
- BE : 로컬에서 소스코드 최신화 (git pull) + 빌드 및 `.jar` 파일 서버로 업로드 후 앱 실행
- FE : 로컬에서 소스코드 최신화 (git pull) + 빌드 및 `dist/*` 디렉토리 서버로 동기화 후 앱 실행
- AI : 즉시 서버 접속 후 소스코드 최신화 (git pull) + 가상환경 활성화 + 의존성 다운 후 앱 실행

<br/>

# 5. 배포

## 5.1. 배포 기본 정보

배포 대상 | BE API, FE WAS, Chat Server, AI Server
-- | --
배포 방식 | 수작업 배포 (SSH 접속 후 직접 실행)
배포 환경 | Linux (Ubuntu 22.04)
서버 수 | 단일 서버
대상 클라우드 환경 | AWS EC2 인스턴스
배포 시점 | - MVP 기간 배포 <br/> - 첫 배포 및 주요 기능 수정 배포 시 <br/> - 버그 픽스 시 <br/> - 배포자동화 구축 이전 시점까지 유지
예상 다운타임 | [BE] 약 1분 30초 ~ 2분 <br/> [FE] 약 30초 ~ 1분 <br/> [AI] 약 40초 ~ 1분 30초


## 5.2. 배포 담당 역할
*수동 배포는 기본적으로 클라우드 팀원이 담당하는 것을 원칙으로 한다.

역할 | 담당자 | 주요 책임
-- | -- | --
배포 담당자 | BE : day <br/> FE : joy <br/> AI : jun | 배포 수행, 서버 헬스 체크
검증 담당자 | BE : day <br/> FE : joy <br/> AI : jun | 배포 후 서버 기능 확인 및 검증
유지 담당자 | BE : day <br/> FE : joy <br/> AI : jun | 주기적 서버 상태 점검, 헬스 체크, 장애 발견시 공지 및 조치

## 5.3. 사용 도구

_ | _
-- | --
클라우드 | AWS
원격 접속 | SSH
소스 관리 | Git
배포 실행 | Shell script

[백엔드]

_ | _
-- | --
빌드 도구 | Gradle
실행 환경 | Java 17 (Ubuntu 22.04와 호환성)
프로세스 관리 | nohup
빌드 환경 | Ubuntu 22.04 강력권장 / macOS 가능

[프론트엔드]

_ | _
-- | --
빌드 도구 | npm
실행 환경 | node 21
프로세스 관리 | nohup
빌드 환경 | Ubuntu 22.04 강력권장 / macOS 가능

[AI]

_ | _
-- | --
실행 환경 | python, fastapi
프로세스 관리 | nohup
빌드 환경 | Ubuntu 22.04 강력권장 / macOS 가능


## 5.4. 배포 절차

### 백엔드 : Spring Boot 로컬 빌드 후 배포
다운타임 최소화를 위해 배포절차를 최적화 함
- 서버 기존 프로세스 중단 전에 배포환경 확인, 세팅, 빌드 수행, 빌드파일 업로드등을 모두 끝낸 후
- 서버 기존 프로세스 중단 및 직후에 새로운 애플리케이션 실행

1. 사전 준비 단계
    단계 | 작업 내용 | 명령어 예시 / 방법
    -- | -- | --
    1 | 배포 공지 | Notion / Discord 공지
    2 | AWS 키페어 확인 | ```chmod 400 ~/.ssh/my-key.pem```
    3 | 서버 접속 | ```ssh -i ~/.ssh/my-key.pem ubuntu@<EC2_IP>```
    4 | 서버 실행 환경 일치 확인 | ```lsb_release -a``` / ```uname -a``` / ```java -version``` / <br/> ```which java``` / ```echo $JAVA_HOME``` / ```free -h``` / ```df -h```
    5 | 불일치 시 다운 | ```sudo apt install -y openjdk-17-jdk``` <br/> ```java —version``` / <br/> ```sudo apt install -y nginx```
    6 | Nginx 자동 시작 | ```sudo systemctl enable --now nginx```
    7 | 현재 실행 중 프로세스 확인 | ```ps -ef```
      | 서버 exit | ```exit```

    Nginx.conf 백엔드 정적 배포 설정 예시
    ```
    server {
        listen 80;
        server_name example.com;
		
        root /var/www/my-app;
        index index.html;
		
        location /api/ {
            proxy_pass http://127.0.0.1:8080/;

            proxy_http_version 1.1;

            proxy_set_header Host              $host;
            proxy_set_header X-Real-IP         $remote_addr;
            proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;

            proxy_connect_timeout 10s;
            proxy_read_timeout    60s;
            proxy_send_timeout    60s;
        }
    }
    ```

2. 애플리케이션 배포 단계

    단계 | 작업 내용 | 명령어 예시 / 방법
    -- | -- | --
    8 | 로컬 빌드 환경 일치 확인 | ```java -version``` / ```./gradlew -v``` /  ```./gradlew --version``` <br/>불일치 시 중단 후 공지
    9 | 소스 코드 업데이트 | ```git checkout main``` → ```git pull origin main```
    10 | 빌드 수행 | ```./gradlew clean build```
    11 | 빌드 파일 인스턴스에 복사 | ```rsync -avz``` <br/> ```build/libs/<APP_NAME>.jar``` <br/> ```ubuntu@<EC2_IP>:/tmp/<APP_NAME>.jar```
    12 | 서버 접속 | ```ssh -i ~/.ssh/my-key.pem ubuntu@<EC2_IP>```
    13 | 기존 프로세스 중단 | ```pgrep -af "current.jar" && sudo pkill -f "current.jar"```
    13 | 애플리케이션 실행 | ```nohup java -jar /opt/<APP_NAME>/current.jar```

3. 배포 후 검증 단계

    단계 | 작업 내용 | 명령어 / 방법
    -- | -- | --
    14 | 로그 확인 | ```tail -n 200``` <br/> ```/opt/<APP_NAME>/shared/logs/app.log```
    15 | 서버 exit | ```exit```
    16 | 헬스 체크 API 호출 | ```curl -i -X GET https://<DOMAIN>/api/ping```
    17 | 배포 완료 공지 | Notion / Discord 공지

### 프론트엔드 : NginX를 이용한 정적 배포
- 이미 백엔드 서버 라우팅을 위해 사용 중인 nginx를 정적 배포에 그대로 이용 하기 때문에 ELB등의 추가적인 리소스 비용 발생이 없음.
1. 사전 준비 단계

    단계 | 할 일 | 명령어 / 포인트
    -- | -- | --
    1 | 배포 공지 | Notion / Discord에 **배포 시간·영향 범위** 공지
    2 | SSH 키 확인 | ```chmod 400 ~/.ssh/my-key.pem```
    3 | 서버 접속 | ```ssh -i ~/.ssh/my-key.pem ubuntu@<EC2_IP>```
    4 | OS 업데이트 | ```sudo apt update && sudo apt -y upgrade```
    5 | Node.js 설치 | (권장: nvm)`curl -fsSL <br/> https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh
    6 | Node 버전 고정 | ```nvm install 18nvm alias default 18```
    7 | npm 확인 | ```node -v``` / ```npm -v```
    8 | Nginx 설치 | ```sudo apt install -y nginx```
    9 | Nginx 자동 시작 | ```sudo systemctl enable --now nginx```
    10 | 배포 디렉터리 준비 | ```sudo mkdir -p /var/www/my-app/releasessudo``` <br/> ```chown -R ubuntu:ubuntu /var/www/my-app```
    11 | 기본 서빙 확인 | ```curl -I http://localhost``` → 200

    Nginx.conf 프론트엔드 정적 배포 설정 예시
    ```
    server {
        listen 80;
        server_name example.com;
		
        root /var/www/my-app;
        index index.html;
		
        location / {
        try_files$uri$uri/ /index.html;
        }
    }
    ```

2. 배포 단계

    단계 | 할 일 | 명령어 / 포인트
    -- | -- | --
    12 | 로컬 환경 확인 | ```node -v``` / ```npm -v```
    13 | 의존성 설치 | ```npm ci```
    14 | 코드 최신화 | ```git fetch --all``` → ```git checkout <branch>``` <br/> → ```git pull --ff-only```
    15 | 빌드 | ```npm run build``` → ```dist/``` 생성 확인
    16 | 릴리즈 디렉터리 생성 | (서버)```ssh ... "mkdir -p /var/www/my-``` <br/> ```app/releases/<TS>"```
    17 | 빌드 파일 업로드 | ```rsync -avz dist/ ``` <br/> ```ubuntu@<EC2_IP>:/var/www/my-``` <br/> ```app/releases/<TS>/```
    18 | 배포 반영 | (서버)```ln -sfn /var/www/my-``` <br/> ```app/releases/<TS> /var/www/my-``` <br/> ```app/currentsudo systemctl reload nginx```

3. 배포 후 검증 단계

    단계 | 할 일 | 명령어 / 포인트
    -- | -- | --
    19 | 로그 확인 | ```tail -n 100 ``` <br/> ```/var/log/nginx/error.log```
    20 | 헬스 체크 | ```curl -I https://<DOMAIN>/```
    21 | SPA 라우팅 확인 | ```curl -I https://<DOMAIN>/any-route``` <br/> → **200 기대**
    22 | 브라우저 확인 | 첫 로딩 / 새로고침 / 콘솔 에러
    23 | 배포 완료 공지 | Notion / Discord에 **완료·이슈 여부** 공유

### AI서버(FastAPI) : uvicorn + python을 통한 배포
__FastAPI는 서버 내부에서 소스코드를 git pull 하는 방식으로 결정 (MVP)__

- 파이썬 소스 + requirements(의존성)로 실행 → 파이썬은 “빌드 결과물”이 딱 정해져있지 않고 꼭 1개로 고정되는 개념도 아니고
- 결국 서버에서 venv 만들고 pip install 해야 하는 것은 똑같으므로, “로컬 산출물을 올리는” 이점이 제한적
- 로컬에서 Docker 이미지를  빌드하는 것 또한 MVP 단계에서 고려할 점이 훨씬 많아지고 실수 지점이 늘어남
- 이후에 CI/CD 및 배포 자동화 도입 후 Docker 이미지로 빌드 후 배포하는 방식으로 변경 예정

1. 최초 배포 및 환경 설정

    단계 | 작업 내용 | 명령어 / 방법
    -- | -- | --
    1 | 서버 접속 | ```ssh ubuntu@<SERVER>```
    2 | 패키지 설치 | ```sudo apt update && sudo apt ``` <br/> ```install -y python3 python3-venv ``` <br/> ```python3-pip nginx```
    3 | 배포 디렉터리 생성 | ```sudo mkdir -p ``` <br/> ```/opt/myapi/{repo,logs}```
    4 | 권한 설정 | ```sudo chown -R $USER:$USER ``` <br/> ```/opt/myapi```
    5 | 코드 가져오기(최초 clone) | ```git clone <REPO_URL> ``` <br/> ```/opt/myapi/repo```
    6 | 가상환경 생성 | ```python3 -m venv /opt/myapi/venv```
    7 | 의존성 설치(최초) | ```source ``` <br/> ```/opt/myapi/venv/bin/activate && ``` <br/> ```pip install -U pip wheel && ``` <br/> ```pip install -r ``` <br/> ```/opt/myapi/repo/requirements.txt```
    8 | 환경변수 파일 생성 | ```nano /opt/myapi/.env``` (예: <br/> ```DATABASE_URL=..., <br/>SECRET_KEY=...```)
    9 | 자동 실행, 복구를 위한 systemd 서비스 등록 | ```sudo nano ``` <br/> ```/etc/systemd/system/myapi.service``` (아래 예시)
    10 | 서비스 활성화/시작 | ```sudo systemctl daemon-reload && ``` <br/> ```sudo systemctl enable --now myapi```
    11 | Nginx 리버스 프록시 설정 | ```sudo nano /etc/nginx/sites-``` <br/> ```available/myapi``` → ```sudo ln -s ``` <br/> ```/etc/nginx/sites-available/myapi ``` <br/> ```/etc/nginx/sites-enabled/myapi```
    12 | Nginx 설정 테스트/리로드 | ```sudo nginx -t && sudo systemctl <br/> reload nginx```

systemd 예시 (```/etc/systemd/system/myapi.service```)
```
[Unit]
Description=My FastAPI Service
After=network.target

[Service]
User=www-data
Group=www-data
WorkingDirectory=/opt/myapi/repo
EnvironmentFile=/opt/myapi/.env
ExecStart=/opt/myapi/venv/bin/gunicorn -k uvicorn.workers.UvicornWorker -w2 -b127.0.0.1:8000 app.main:app
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target

```

Nginx 예시 (`/etc/nginx/sites-available/myapi`)
```
server {
listen80;
server_name api.example.com;

location / {
proxy_pass http://127.0.0.1:8000;
proxy_set_header Host$host;
proxy_set_header X-Real-IP$remote_addr;
proxy_set_header X-Forwarded-For$proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto$scheme;
  }
}

```

2. 애플리케이션 배포 단계

    단계 | 작업 내용 | 명령어 / 방법
    -- | -- | --
    1 | 서버 접속 | ```ssh -i <key.pem> ubuntu@<SERVER>```
    2 | 코드 업데이트 | ```cd /opt/myapi/repo``` <br/> ```git fetch --all --prune``` <br/> ```git checkout <branch/tag>``` <br/> ```git pull --ff-only```
    3 | 가상환경 활성화 | ```source /opt/myapi/venv/bin/activate```
    4 | 의존성 업데이트 | ```pip install -r requirements.txt```
    5 | 서비스 재시작 | ```sudo systemctl restart myapi```


3. 배포 후 검증 단계

    단계 | 작업 내용 | 명령어 / 방법
    -- | -- | --
    6 | 서비스 상태 확인 | ```systemctl status myapi --no-pager```
    7 | 애플리케이션 로그 확인 | ```journalctl -u myapi -n 200 --no-pager```
    8 | 헬스 체크 | ```curl -f http://127.0.0.1:8000/health```
    9 | 외부 API 확인 | ```curl -f https://api.example.com/health```

<br/>

## 5.5 수행 명령어

### [ BE ]

```shell
#!/usr/bin/env bash
set -euo pipefail

EC2_IP="<EC2_IP>"
APP_NAME="<APP_NAME>"
DOMAIN="<DOMAIN>"
KEY_PATH="$HOME/.ssh/my-key.pem"
SSH_USER="ubuntu"

LOCAL_JAR="build/libs/${APP_NAME}.jar"
REMOTE_TMP_JAR="/tmp/${APP_NAME}.jar"
REMOTE_APP_DIR="/opt/${APP_NAME}"
REMOTE_CURRENT_JAR="${REMOTE_APP_DIR}/current.jar"
REMOTE_LOG="${REMOTE_APP_DIR}/shared/logs/app.log"

SSH_CMD=(ssh -i "$KEY_PATH" "${SSH_USER}@${EC2_IP}")
RSYNC_CMD=(rsync -avz -e "ssh -i $KEY_PATH")

echo "== AWS 키페어 권한 설정 =="
chmod 400 "$KEY_PATH"

echo "== 서버 환경 확인 + Java 설치(필요 시) + 프로세스 확인 =="
"${SSH_CMD[@]}" bash -s <<'EOF'
set -euo pipefail

echo "Server env check"
lsb_release -a || true
uname -a
which java || true
echo "JAVA_HOME=$JAVA_HOME"
free -h
df -h

echo "Install Java 17 (if needed) + check version"
if ! command -v java >/dev/null 2>&1; then
  sudo apt update
  sudo apt install -y openjdk-17-jdk
fi
java -version

echo "Current processes"
ps -ef | head -n 20
ps -ef | grep java || true
EOF

echo "== 로컬 빌드 환경 확인 =="
java -version
./gradlew -v
./gradlew --version

echo "== 소스 코드 업데이트 =="
git checkout main
git pull origin main

echo "== 빌드 수행 =="
./gradlew clean build

if [[ ! -f "$LOCAL_JAR" ]]; then
  echo "ERROR: 빌드 산출물(JAR)을 찾을 수 없습니다: $LOCAL_JAR"
  exit 1
fi

echo "== 빌드 파일 인스턴스에 복사 (rsync) =="
"${RSYNC_CMD[@]}" "$LOCAL_JAR" "${SSH_USER}@${EC2_IP}:${REMOTE_TMP_JAR}"

echo "== 서버 접속 -> 기존 프로세스 중단 -> 실행 -> 로그 확인 =="
"${SSH_CMD[@]}" bash -s <<EOF
set -euo pipefail

APP_NAME="$APP_NAME"
REMOTE_APP_DIR="$REMOTE_APP_DIR"
REMOTE_TMP_JAR="$REMOTE_TMP_JAR"
REMOTE_CURRENT_JAR="$REMOTE_CURRENT_JAR"
REMOTE_LOG="$REMOTE_LOG"

sudo mkdir -p "\$REMOTE_APP_DIR/shared/logs" "\$REMOTE_APP_DIR/releases"
sudo chown -R "$SSH_USER:$SSH_USER" "\$REMOTE_APP_DIR"

echo "[13] Stop existing process (current.jar)"
if pgrep -af "current.jar" >/dev/null 2>&1; then
  sudo pkill -f "current.jar" || true
  sleep 2
fi

echo "Move jar to releases + update current.jar"
TS=\$(date +%Y%m%d_%H%M%S)
NEW_JAR="\$REMOTE_APP_DIR/releases/\${APP_NAME}_\${TS}.jar"
mv "\$REMOTE_TMP_JAR" "\$NEW_JAR"
ln -sfn "\$NEW_JAR" "\$REMOTE_CURRENT_JAR"

echo "Start app (nohup)"
nohup java -jar "\$REMOTE_CURRENT_JAR" > "\$REMOTE_LOG" 2>&1 &

echo "Tail logs"
sleep 2
tail -n 200 "\$REMOTE_LOG" || true
EOF

echo "== 헬스 체크 API 호출 =="
curl -i -X GET "https://${DOMAIN}/api/ping"

echo "✅ Done."
```

### [ FE ]

```shell
#!/usr/bin/env bash
set -euo pipefail

EC2_IP="<EC2_IP>"
SSH_KEY="$HOME/.ssh/my-key.pem"
SSH_USER="ubuntu"

APP_ROOT="/var/www/my-app"
RELEASES_DIR="$APP_ROOT/releases"
CURRENT_LINK="$APP_ROOT/current"

BRANCH="<branch>"
DOMAIN="<DOMAIN>" 

BUILD_DIR="dist"     

TS="$(date +%Y%m%d%H%M%S)"
REMOTE_RELEASE="$RELEASES_DIR/$TS"

# 1) SSH 키 권한
chmod 400 "$SSH_KEY"

# 2) 원격 서버: OS 업데이트 + Node(nvm) + nginx + 디렉토리 준비
ssh -i "$SSH_KEY" "$SSH_USER@$EC2_IP" bash -s <<EOF
set -euo pipefail

# OS update/upgrade
sudo apt update && sudo apt -y upgrade

# nvm 설치 (없으면)
if [ ! -d "\$HOME/.nvm" ]; then
  curl -fsSL https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
fi

# nvm 로드
export NVM_DIR="\$HOME/.nvm"
[ -s "\$NVM_DIR/nvm.sh" ] && . "\$NVM_DIR/nvm.sh"

# Node 18 설치/고정
nvm install 18
nvm alias default 18

# nginx 설치/자동시작
sudo apt install -y nginx
sudo systemctl enable --now nginx

# 배포 디렉토리
sudo mkdir -p "$RELEASES_DIR"
sudo chown -R $SSH_USER:$SSH_USER "$APP_ROOT"

EOF

# 3) 로컬: Node/npm 확인 + 의존성 + 코드 최신화 + 빌드
node -v
npm -v

git fetch --all
git checkout "$BRANCH"
git pull --ff-only

npm ci
npm run build

test -d "$BUILD_DIR"  # dist/ 존재 확인

# 4) 원격 서버: 릴리즈 디렉터리 생성
ssh -i "$SSH_KEY" "$SSH_USER@$EC2_IP" "mkdir -p '$REMOTE_RELEASE'"

# 5) rsync로 빌드 산출물 업로드
rsync -avz "./$BUILD_DIR/" \
  -e "ssh -i $SSH_KEY" \
  "$SSH_USER@$EC2_IP:$REMOTE_RELEASE/"

# 6) 배포 반영: current 링크 교체 + nginx reload
ssh -i "$SSH_KEY" "$SSH_USER@$EC2_IP" bash -s <<EOF
set -euo pipefail
ln -sfn "$REMOTE_RELEASE" "$CURRENT_LINK"
sudo systemctl reload nginx
EOF

echo "✅ Deploy done. release=$TS"
```

### [ AI ] - 최초 배포
```shell
#!/usr/bin/env bash
set -euo pipefail

# 설정값 (필요한 것만 수정)
SERVER="ubuntu@<SERVER>"
REPO_URL="<REPO_URL>"

APP_ROOT="/opt/myapi"
REPO_DIR="$APP_ROOT/repo"
VENV_DIR="$APP_ROOT/venv"
LOG_DIR="$APP_ROOT/logs"

# 서버에서 최초 세팅 수행
ssh "$SERVER" bash -s <<EOF
set -euo pipefail

# 1) 패키지 설치
sudo apt update
sudo apt install -y python3 python3-venv python3-pip nginx git

# 2) 디렉터리 생성 + 권한
sudo mkdir -p "$APP_ROOT"/{repo,logs}
sudo chown -R "\$USER:\$USER" "$APP_ROOT"

# 3) 코드 clone (이미 있으면 스킵)
if [ ! -d "$REPO_DIR/.git" ]; then
  git clone "$REPO_URL" "$REPO_DIR"
fi

# 4) 가상환경 생성 (이미 있으면 스킵)
if [ ! -f "$VENV_DIR/bin/activate" ]; then
  python3 -m venv "$VENV_DIR"
fi

# 5) 의존성 설치(최초)
source "$VENV_DIR/bin/activate"
pip install -U pip wheel
pip install -r "$REPO_DIR/requirements.txt"

# 6) systemd / nginx는 '이미 설정되어 있음' 전제
# - myapi.service 등록/enable은 수동(또는 별도 스크립트)로 해둔 상태라고 가정
# - nginx site 설정/enable도 동일

echo "✅ bootstrap done"
EOF
```

### [ AI ] - 재배포
```shell
#!/usr/bin/env bash
set -euo pipefail

# 설정값 (필요한 것만 수정)
SERVER="ubuntu@<SERVER>"
REF="<branch/tag>"   # 예: main, v1.2.3

APP_ROOT="/opt/myapi"
REPO_DIR="$APP_ROOT/repo"
VENV_DIR="$APP_ROOT/venv"

# 서버에서 업데이트 + 재시작
ssh "$SERVER" bash -s <<EOF
set -euo pipefail

cd "$REPO_DIR"
git fetch --all --prune
git checkout "$REF"
git pull --ff-only

source "$VENV_DIR/bin/activate"
pip install -r requirements.txt

sudo systemctl restart myapi

echo "✅ deploy done (ref=$REF)"
EOF
```

<br/>

# 6. 다운타임 관리

## 다운타임 발생 구간 시점 및 정의

- 기존 운영 서버의 프로세스 종료 시점부터, 신규 버전의 애플리케이션이 완전히 구동되어 정상적인 트래픽 처리가 가능한 시점까지의 시간
- 무중단 배포 인프라가 없으므로 다운타임이 생기면 사용자는 서비스에 접속할 수 없으며 502 Bad Gateway 오류를 경험하게 됨

## 예상 다운타임 (v1 기준)

### [ BE ]

구분 | 소요 시간 | 근거
-- | -- | --
의존성 업데이트 (거의 초기) | 약 30초 ~ 2분 | 서버에 의존성이 업데이트가 안되어 있는 경우 다시 설치하는데 걸리는 시간
```.jar``` 빌드 | 약 20초 ~ 40초 | ```./gradlew clean build``` 를 통해 로컬에서 자바 빌드 파일을 생성하는데 걸리는 시간
스프링부트 애플리케이션 재시작 | 약 1분 | ```nohup java -jar ...``` 실행 직후 JVM 기동 및 애플리케이션이 포트를 잡기 까지의 시간
이외 프로세스 | 약 10초 ~ 20초 | 시간이 오래걸리는 위 주요 프로세스들을 제외한 모든 세부 프로세스들을 실행하는데 걸리는 시간 합

- 의존성이 설치가 안된 초기 배포 전체 시간 = 약 2분 ~ 3분
- 의존성 설치 이후 재배포 전체 시간 = 약 1분 30초 ~ 2분
- 다운타임
    
    : 그 중 스프링부트 애플리케이션이 멈추는 구간은 프로세스 킬 직후 바로 스프링부트 애플리케이션 재시작하기 까지의 시간 뿐 = 약 1분

### [ FE ]

구분 | 소요 시간 | 근거
-- | -- | --
의존성 업데이트 (거의 초기) | 약 1분 ~ 2분 | 서버에 의존성이 설치가 안되어 있는 경우 다시 설치Node.js (nvm) 설치 + Node 18 다운로드 + ```npm ci```
빌드 | 약 10초 ~ 20초 | 로컬(또는 CI 서버)에서 ```npm run build``` 수행
빌드 파일 업로드 | 약 10초 ~ 20초 | 서버 내부의 배포 폴더(```releases/<TS>```)에 업로드
이외 프로세스 | 약 10초 ~ 20초 | 시간이 오래걸리는 위 주요 프로세스들을 제외한 모든 세부 프로세스들을 실행하는데 걸리는 시간 합

- 의존성이 설치가 안된 초기 배포 전체 시간 = 약 2분 ~ 3분
- 의존성 설치 이후 재배포 전체 시간 = 약 30초 ~ 1분
- 다운타임
    
    : 프론트엔드는 새버전 빌드 파일을 서버 내 릴리즈 디렉토리에 업데이트한 후 NginX를 리로드하는 방식으로 진행한다. 이 과정은 약 1 ~ 2초로 다운타임은 거의 발생하지 않는다.

### [ AI ]

구분 | 소요 시간 | 근거
-- | -- | --
의존성 업데이트 (거의 초기) | 약 1분 ~ 2분 | ```pip install -r requirementes.txt``` 로 의존성을 설치 및 wheel 빌드에 걸리는 시간
가상환경 생성 | 약 5초 | ```python3 -m venv```
가상환경 활성화 | 약 10초 | ```source venv/bin/activaate```
애플리케이션 재기동 | 약 30초 ~ 1분 | Python 앱 기동, 포트 바인딩 완료, systemd 재기동까지 걸리는 시간
이외 프로세스 | 약 10초 ~ 20초 | 시간이 오래걸리는 위 주요 프로세스들을 제외한 모든 세부 프로세스들을 실행하는데 걸리는 시간 합

- 의존성이 설치가 안된 초기 배포 전체 시간 = 약 1분 40초 ~ 3분 30초
- 의존성 설치 이후 재배포 전체 시간 = 약 40초 ~ 1분 30초 (의존성 변경분 반영 설치 시간 고려)
- 다운타임
    
    : 실질적으로 AI 애플리케이션이 구동을 멈추는 구간은 코드, 가상환경, 의존성 업데이트 후 애플리케이션을 재가동할 때 뿐 = 약 30초 ~ 1분

### 정리

  | 재배포 전체 프로세스 | 재배포 다운타임
-- | -- | --
BE 재배포 | 약 1분 30초 ~ 2분 | 약 1분
FE 재배포 | 약 30초 ~ 1분 | 약 1~2초
AI 재배포 | 약 40초 ~ 1분 30초 | 약 30초 ~ 1분

⇒ 각각의 애플리케이션을 따로 재배포 할 경우 다운타임은 BE / FE / AI이 각각 120초 / 60초 / 90초 <br/>
⇒ 이 수치는 높은 수치는 아니며, 사용자가 적은 야간시간에 배포 시 충분히 감수 가능한 시간이다.

- 하지만 배포 변경사항에, 각각의 애플리케이션 간에 의존성이 존재할 경우
- 모든 애플리케이션을 종료하고 유기적인 순서에 맞춰 재배포 해야 한다.
- 이 경우, 각 애플리케이션 재배포 전체 프로세스를 합한 만큼의 시간이 걸릴 수 있다 = 약 3분 10초 ~ 4분 30초

## 서비스 운영 영향
1. 사용자 경험 저하

    - 배포 시점에 서비스에 접근하는 순간 502 Bad Gateway 에러가 노출되어 서비스 장애로 인식 가능하며, 사용자 경험을 해침

2. 트랜잭션 중단 및 데이터 불일치

    - 이력서 생성 같은 중요 로직을 수행하던 중 배포가 시작되면, 요청은 서버에 도달했으나 코드가 변경되어 DB저장이 실패하거나 데이터 일부만 저장될 수 있음

3. 롤백 비용 증가 

    - 단일인스턴스 빅뱅배포를 사용하는 상황에서 다운타임은 아주 치명적이다.
    - 배포 후에 치명적 버그가 발견되면 다시 롤백으로 재배포 후, 디버깅하고 재배포해야 하므로 다운타임이 3배 가 되는 문제가 있음

4. API 불일치

    - 프론트엔드는 배포되었는데 백엔드는 아직 배포가 되지 않았다면 요청 규격이 맞지 않아 기능 장애가 발생할 수도 있음
    - 이 경우 전체 애플리케이션을 다운 후 재배포 후 서비스 릴리즈를 해야하거나, 개발자가 수동으로 순서를 엄밀히 조정해야 함. 전자의 경우 시간이 오래걸리고, 후자의 경우 오류발생가능성이 훨씬 높아짐

## 피해를 최소화하기 위한 전략

1. 배포를 시작하기 전 사전공지
    - 배포 시간을 명시하고 서비스 일시 중단됨을 사전에 공지함
2. 배포 시간 제한
    - 트래픽이 가장 적은 야간 시간대에 배포하여 영향 범위를 최소화 해야함
3. 애플리케이션 별 배포
    - 단일 인스턴스 기반 Big Bang 배포 구조상 완전한 무중단은 불가능함.
    - 재배포 내용이 애플리케이션간 의존성이 없는 경우에는 개별적으로 배포가 가능하므로, 다운타임 최소화를 위해 재배포가 필요한 애플리케이션만 중단 후 배포한다.
4. v2 이상에서 **무중단 배포 인프라 도입을 전제로 개선 예정**

<br/>

# 7.  v1 빅뱅 배포방식 - 긴급 롤백 방법

## 1. 사전 준비(배포 시 필수 절차로 백업 단계 추가 필요)

- 백업 파일
    - 구버전 실행 파일 : resume-server-v1.1.0.jar
    - 백업 경로: /home/ubuntu/backup 에 버전별로 보관

## 2. 롤백 수행 절차

- 목표 복구 시간 : 3분 이내
- Step 1. 응답 없는 서버 강제 종료
    - 서버가 요청을 처리하느라 바빠서 정상 종료 명령어가 먹히지 않을 확률이 높음

    ```
    # 1. 서버 접속
    ssh ubuntu@<EC2_IP>

    # 2. CPU 점유율 확인 (범인 색출)
    top -b -n 1 | grep java
    # -> %CPU가 99.9% 찍고 있는 것 확인

    # 3. 프로세스 강제 종료 (Hard Kill)
    # 좀비처럼 버티고 있으므로 즉결 처형
    kill -9 <PID>
    ```

- Step 2. 실행 파일 교체
    - 신규 버전 이름을 변경 후, 기존 버전의 애플리케이션 파일을 다시 복구

    ```
    cd /home/ubuntu/app

    # 1. 문제의 신규 버전 이름 변경 (삭제 금지 - 추후 원인 분석용)
    mv resume-server-v1.2.0.jar resume-server-v1.2.0.jar.cpu_spike

    # 2. 백업해둔 구버전을 복구
    cp /home/ubuntu/backup/resume-server-v1.1.0.jar ./resume-server-v1.1.0.jar
    ```

- Step 3. 구버전 재기동
    - 안정적인 구버전을 실행

    ```
    # 1. 구버전 실행
    echo "Rollback to v1.1.0 (Disable PDF Feature)..."
    nohup java -jar -Dspring.profiles.active=prod resume-server-v1.1.0.jar > app.log 2>&1 &

    # 2. 로그 확인 (정상 기동 여부)
    tail -f app.log
    ```

    - 만약 신규버전 배포 과정에서 **DB 구조(Schema)를 이미 변경해버렸다면**, 단순히 JAR 파일만 구버전으로 돌린다고 해결되지 않음. (구버전 코드가 변경된 DB 스키마를 못 읽어서 에러 발생)
    - **DB 스냅샷 활용:** 배포 직전 AWS RDS의 '스냅샷(Snapshot)'을 찍어두고, 코드 롤백으로 해결이 안 되면 **DB 자체를 배포 전** 시점으로 복원합니다. (이 경우 다운타임이 30분 이상으로 길어질 수 있음)

## 3. 롤백 후속 조치
1. 사용자 공지: "신규 기능의 불안정으로 인해 이전 버전으로 임시 복구되었습니다. 불편을 드려 죄송합니다."
2. DB 확인: 장애 발생 시간 동안 데이터가 유실되었는지 DB 확인.
3. 신규버전 디버깅 및 근본 원인 해결 (v1.3.0 계획)
4. 다음 배포 주기에 신규버전과 함께 재배포

<br/>

# 8. (추후) 트러블슈팅 및 개선 로그

<br/>

# 9. (추후) 현행 방식 평가 및 자동화 비교

: 향후 해당 배포방식 사용 후 느낀 개선 필요성을 명확히 짚어내기

: 이 방식으로 인해 발생한 문제점을 정량적/구체적으로 분석 (예: "현재 **일일 **배포량 *1*건 **수준으로 **수작업으로도 **처리 **가능하나*,* 배포 **시 **약 *5*분간 **서비스 **중단 **발생" 등)

: 수작업 배포와 자동화 배포를 비교한 **표**

→ FE 의 경우 소스코드를 다 올림. 하지만 빅뱅배포라 git 깔아야 하는건 비효율.


<br/>

# 10. (추후) 결론