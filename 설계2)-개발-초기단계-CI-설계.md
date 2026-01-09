# **1. CI 도입의 필요성**

 CI는 여러 개발자가 동시에 작업하는 환경에서 신속하고 신뢰성 있게 통합하는 데 필수적이다.

 개발 및 배포과정에서 “빌드 실패로 인한 재빌드”, “의존성 충돌 문제”, “오류 발생한 기능 부분 탐색” 등 개발/배포 이외에 환경 설정, 디버깅 및 커뮤니케이션 관련 이슈에 시간을 과투자 하는것은 비효율적이며, 빠른 배포를 통해 서비스에 적용해야 하는 상황과 팀 리소스가 부족한 상황에서는 더더욱 치명적이다.

 MVP가 배포된 현시점에서 CI 도입을 준비하는 이유는, v2 서비스 개발을 시작하며 늘어날 코드 통합빈도와 배포 횟수를 대비하여 여러 개발자의 협업 실수, 커뮤니케이션 실수를 미연에 방지하고, 버그가 늦게 발견되는 문제를 해결하기 위함이다. 또한 동시에 기존 빅뱅 배포 방식에서 배포자동화로의 변경을 안전하게 도입하기 위해 미리 CI를 구축한다.

 지금까지 팀은, 빠른 초기서비스 배포 및 사용자 피드백 확보를 위해 개발 후 테스트 없이 수동 빌드 및 수동 배포를 진행해왔다. 이런 상황에서 우리 팀은, 테스트 자동화를 통해 코드 품질을 유지하고, 개발/배포 이외에 허비되는 시간을 절약하기 위해 코드를 신속하고 신뢰성 있게 통합하기 위해 CI 를 도입하기로 결정했다. 

### CI 도입 기대 시나리오

영역 | 도입 전 | 도입 후
-- | -- | --
코드 품질 | 개발자별 상이한 코드 스타일 | 일관된 포매팅 및 스타일 강제
버그 탐지 | 런타임에서 타입 오류 발견 | 커밋 시점에 타입 오류 차단
코드 리뷰 | 스타일 지적에 시간 소모 | 로직 검토에 집중 가능
배포 안정성 | 테스트 누락 가능성 존재 | 모든 변경사항 자동 테스트


- 코드 품질의 일관성 유지: 모든 커밋에 대해 동일한 품질 검사 적용
- 조기 버그 탐지: PR 단계에서 잠재적 문제를 사전에 발견
- 개발 생산성 향상: 자동화된 검사로 수동 리뷰 부담 감소
- 팀 협업 효율화: 일관된 코드 스타일과 품질 기준 적용
- **빌드 표준화**: 개발자마다 다른 로컬 환경이 아닌, 표준화된 가상 환경에서 빌드 산출물(JAR)을 생성하여 "내 컴퓨터에선 되는데?" 문제를 방지

<br/>

# 2. CI 도구 선택 : GitHub Actions

## 2.1. 타 CI 도구와의 비교

항목 | GitHub Actions | Jenkins | GitLab CI
-- | -- | -- | --
초기 설정 | 매우 간편 (YAML 파일 추가만) | 복잡 (서버 설치/관리 필요) | 중간 (GitLab 이전 필요)
비용 | Public 무료, Private 2000분/월 | 무료 (서버 비용 별도) | 400분/월 무료
GitHub 통합 | 네이티브 (완벽한 통합) | 플러그인 필요 | 미러링 필요
마켓플레이스 | 20,000+ Actions 제공 | 플러그인 생태계 | 템플릿 제한적
러닝 커브 | 낮음 (YAML 기반) | 높음 (Groovy DSL) | 중간 (YAML 기반)
유지보수 | GitHub 관리 (무관리) | 자체 관리 필요 | GitLab 관리


### GitHub Actions

GitHub Actions의 GitHub-hosted runner sms“CI 인프라 운영을 GitHub에 맡기고, 워크플로만 정의하는 방식입니다.” 각 잡(job)은 `runs-on`으로 OS 이미지를 고르고(예: Ubuntu/Windows/macOS), 매 실행마다 새 러너 인스턴스에서 돌기 때문에 환경 재현성과 격리 측면이 단순해집니다. 또한, github를 사용하면 PR 체크, 브랜치 보호 규칙, 코드리뷰 흐름과 자연스럽게 연결되므로 “개발 프로세스의 기본 동선” 위에 CI를 얹기 좋습니다. 단점은 러너 환경/네트워크를 세밀하게 통제하기 어렵고(내부망 전용 리소스 접근, 고정 IP 요구 등), 지원되는 러너 스펙/이미지 범위 안에서 최적화해야 한다는 제약이 있습니다.

### Jenkins

Jenkins는 “가장 자유도가 높은 자동화 서버”에 가깝다. 파이프라인을 `Jenkinsfile`로 코드화할 수 있고(Declarative/Scripted 두 스타일), 플러그인과 스크립트를 통해 거의 어떤 형태의 빌드·배포·운영 자동화도 구현할 수 있다. 

다만 그만큼 Jenkins 자체를 하나의 제품처럼 운영해야 한다. 업그레이드 시 플러그인 호환성 이슈, 마스터/에이전트(노드) 구성과 확장, 권한·감사·백업/복구·HA 같은 운영 과제가 누적되기 쉬워 “통제권은 최대지만, 운영 부담도 최대”가 되는 경향이 있다. 

서비스의 버전이 고도화될 수록 오히려 복잡한 CI 구성에 시간을 더 들이게 될 수 있다. 시간 및 리소스를 극소화 하기 위한 현 시점에서는 해당 CI 도구를 사용하지 않기로 결정했다.

### Gitlab CI

GitLab CI는 GitLab을 쓰는 조직에서 강점이 명확하다. 파이프라인을 `.gitlab-ci.yml`로 정의하고, 실제 실행은 GitLab Runner가 담당하는 구조가 명확합니다. 즉 “CI/CD 정의(Repo 옆의 YAML) + 실행기(Runner)”가 일체형으로 설계되어 있어 표준 기능 범위 안에서는 구축과 운영이 비교적 수월하다.

 반면 GitLab 중심의 워크플로에 깊게 결합되기 때문에, 이미 GitHub에 개발 흐름이 고정된 팀이 도입하면 중복 투자(권한/리뷰/이슈/패키지/아티팩트 흐름)를 정리해야 하는 비용이 생길 수 있고, 러너 운영(특히 셀프호스트 러너, 캐시/아티팩트 저장소 전략)은 결국 팀이 책임져야 하므로 도입하지 않기로 한다.


## 2.2. GitHub Actions 선택이유

 본 서비스는 MVP 배포단계부터 BE, FE, AI 담당 개발 팀원들은 모두 가장 범용성이 높은 GitHub를 통해 협업해왔다. GitHub Actions는 GitHub에 네이티브로 통합된 CI/CD 플랫폼으로서, 별도의 서버 구축이나 외부 서비스 연동 없이 즉시 사용 가능하다. 또한 GitHub Actions는 설정의 간편함, 네이티브 통합, 풍부한 마켓플레이스 생태계를 제공하며, 별도의 인프라 관리 부담이 없다.

현재 github actions는 public 레포지토리에 대해 github actions 무제한 무료 사용 정책을 시행하고 있어 비용적 측면에서 유리하고 CI서버를 관리할 필요가 없다.  github 중심의 워크플로우와 자연스럽게 연동 가능하기 때문에 프로젝트의 CI 도구로 가장 적합하다.

- **저장소 통합성**: 개발팀의 소스 코드 역시 GitHub에서 관리되며 별도의 인프라 구축 없이 바로 연동 가능
- **러닝 커브 및 비용**: 스타트업/초기 프로젝트 단계에서 Jenkins 같은 별도 서버 운영 부담 없이 YAML 설정만으로 빠르게 도입할 수 있으며, 퍼블릭 저장소의 경우 무료로 사용 가능
- **AI 모델 워크플로우 호환성**: 추후 AI 모델 유효성 검증이나 데이터 파이프라인과의 연계 시 다양한 커뮤니티 액션(Actions)을 활용하기 용이

<br/>

# 3. CI 파이프라인 다이어그램

: 개발자가 코드를 커밋하면 CI 도구가 빌드, 테스트, 산출물 저장까지의 흐름을 순서도로 표현한 그림

## [ AI ]

<img width="1920" height="480" alt="image" src="https://github.com/user-attachments/assets/925d2f52-62c5-4591-b01a-944e7a03812b" />

## [ BE ]


## [ FE ]


<br/>

# **4. CI 과정별 도구 설계:**

### 공통 정적파일 분석기(SAST) : CodeQL

: SAST는 소스 코드 패턴을 분석해서 SQLi, XSS, 경로조작 등 취약한 코드 패턴을 찾는다.

: 코드 자체의 취약점을 검사하는 프로세스는 **Spring Boot(자바/코틀린)**, **FastAPI(파이썬)**, **FE(JS/TS)** 모두에게 필요하고 가치가 큰 과정이다.

1. CodeQL 선택 이유
    - 단일 도구로 3개 모두 커버하기 위해 GitHub CodeQL을 선택했다 (Java, JS/TS, Python 모두 지원)
    - CodeQL 결과가 GitHub의 code scanning alerts로 올라가 PR/리포지토리 보안 탭에서 관리되므로, GitHub 안에서 보안 이슈를 수집/추적 하기 쉽다.
2. SAST 분석기 비교
    - **Semgrep**
        
        “빠르고 가벼운 정적 분석”을 강조하며 IDE/프리커밋/CI 등 다양한 방식으로 운용 가능하지만, 다만 Semgrep은 제품/에디션(Community vs Code/Pro)에 따라 프레임워크·규칙 커버리지 차이가 존재
        
    - SonarQube
        
        SonarQube는 보통 별도 서버/플랫폼 운영(또는 SaaS)을 동반하는 경우가 많아, “초기 단계에서 운영 부담 최소화” 목표와는 트레이드오프가 생길 수 있습니다(구성 자체가 더 무거워질 가능성)
        

### 공통 정적파일 분석기(시크릿 유출 탐지) : Trivy secret scanner

: 코드/리포지토리에 API 키, 토큰, 비밀번호 같은 민감정보가 포함됐는지 탐지한다.

: 퍼블릭 리포지토리인 우리 프로젝트의 특성상, 코드에 유출되어서는 안되는 민감정보가 포함되었는지 아닌지를 확인하는 과정은 BE/FE/AI와 상관없이 리포지토리 내 커밋시마다 검사가 필요하다.

1. Trivy secret scanner
    - Java / JS / Python 여부와 무관하게 코드, 설정 파일, env, yml, json 등 파일 기반 탐지가 가능하다
    - 모든 스택이 섞여있는 모노리포 단일 인스턴스 배포 구조에서 추가 설정 없이 동일하게 적용가능하다
    - Docker, 서버, 별도 계정 연동 등이 전혀 필요하지 않기 때문에 GitHub Actions에 즉시 적용 가능하다
2. 시크릿 유출 탐지기 비교
    - Gitleaks
        
        시크릿 탐지를 위해 룰 커스타이미징이 필요하다. 현 시점에서는 운영 단순화에 초점을 맞춘다.
        
    - GitHub Secret Scanning
        
        CI 단계에서 동작하지 않고 GitHub 서버에서 실행되므로 PR 차단이 제한적이다. “이미 유출된 토큰 탐지”에는 강할 수 있지만, 이미 커밋되고 유출된 이후에만 탐지하므로 보안 목적으로 사용하지 않는다
        

### 정적파일 분석기(SCA)

: SCA는 라이브러리 취약점을 분석하는 도구이다. 라이브러리는 언어마다 다르므로, 공통된 분석기가 아닌 각 언어마다 강점이 있는 특화된 분석기를 사용하기로 한다.


## [ AI ]

### 1. 패키지 매니저 선택 : uv

1. uv 선택 이유
    
    : uv는 Rust로 작성된 차세대 Python 패키지 매니저로, 기존 도구 대비 10-100배 빠른 의존성 해결 및 설치 속도를 제공한다. CI 환경에서 빌드 시간 단축에 크게 기여한다.
    
2. 패키지 매니저 비교 분석


    항목 | uv | pip | Poetry | Pipenv
    -- | -- | -- | -- | --
    설치 속도 | 매우 빠름 (10-100x) | 보통 | 느림 | 느림
    의존성 해결 | 매우 빠름 | 느림 | 느림 | 매우 느림
    Lock 파일 | 지원 (uv.lock) | 미지원 | 지원 | 지원
    pip 호환성 | 완벽 호환 | 기준 | 부분 호환 | 부분 호환
    pyproject.toml | 지원 | 제한적 | 지원 | 미지원
    가상환경 관리 | 내장 | 별도 (venv) | 내장 | 내장

    결론: uv는 CI 환경에서 빌드 시간을 극적으로 단축시키며, pip과의 완벽한 호환성으로 마이그레이션 비용이 낮습니다. pyproject.toml 표준을 지원하고 lock 파일 기반의 재현 가능한 빌드를 보장합니다.


### 2. 코드 품질 도구 선택 - 린터: Ruff

1. Ruff 선택 이유
    
    : Ruff는 Rust로 작성된 초고속 Python 린터로, 기존 린터(Flake8, Pylint 등) 대비 10-100배 빠른 실행 속도를 제공합니다. 500개 이상의 규칙을 지원하며 Flake8, isort, pyupgrade 등 여러 도구를 단일 도구로 대체할 수 있습니다.
    
2. 린터 비교 분석


    항목 | Ruff | Flake8 | Pylint
    -- | -- | -- | --
    실행 속도 | 매우 빠름 (10-100x) | 보통 | 느림 
    규칙 수 | 500+ (다중 도구 통합) | 100+ (플러그인 의존) | 300+
    자동 수정 | 지원 (--fix) | 미지원 | 미지원
    설정 | pyproject.toml 통합 | 별도 설정 파일 | 별도 설정 파일
    대체 도구 | Flake8, isort, pyupgrade 등 | 단일 기능 | 단일 기능

    결론: Ruff는 속도, 기능, 편의성 모든 면에서 기존 린터를 압도합니다. 특히 CI 환경에서 빠른 피드백 루프를 제공하여 개발자 경험을 크게 향상시킵니다.

### 3. 코드 품질 도구 선택 - 포매터 : Black

1. Black 선택 이유
    
    : Black은 "The Uncompromising Code Formatter"로, 설정 없이 일관된 코드 스타일을 강제합니다. 논쟁의 여지를 없애고 팀 전체가 동일한 스타일을 따르도록 합니다.
    
2. 포매터 비교 분석


    항목 | Black | autopep8 | YAPF
    -- | -- | -- | --
    철학 | Opinionated (설정 최소화) | PEP 8 준수만 | 고도로 설정 가능
    설정 복잡도 | 매우 낮음 | 낮음 | 높음 (수백 옵션)
    일관성 | 매우 높음 (결정적) | 중간 | 설정에 따라 다름
    커뮤니티 채택 | 매우 높음 (de facto) | 중간 | 낮음
    IDE 통합 | 모든 주요 IDE 지원 | 대부분 지원 | 제한적

    결론 : Black은 Python 생태계의 사실상 표준 포매터로, 설정 논쟁을 제거하고 코드 리뷰에서 스타일 관련 코멘트를 완전히 없앨 뿐만 아니나 스타일로 인해 diff가 커지는 문제를 해결할 수 있다.

### 4. 코드 품질 도구 선택 - 타입 체커 : Mypy

1. Mypy 선택 이유
    
    : Mypy는 Python의 공식 타입 체커로, PEP 484 타입 힌트를 기반으로 정적 타입 검사를 수행합니다. 런타임 전에 타입 관련 버그를 발견하여 코드 안정성을 크게 향상시킵니다.
    
2. 타입 체커 비교 분석


    항목 | Mypy | Pyright | Pyre
    -- | -- | -- | --
    개발사 | Dropbox/Python 공식 | Microsoft | Meta
    속도 | 보통 (캐시 사용 시 빠름) | 빠름 | 빠름
    표준 준수 | PEP 484 참조 구현 | 높음 | 높음
    생태계 지원 | 가장 광범위한 stub 지원 | 좋음 | 제한적
    커뮤니티 | 가장 큼 (오랜 역사) | 성장 중 | 작음
    설정 복잡도 | 중간 | 낮음 | 높음


    결론: Mypy는 Python 타입 시스템의 참조 구현으로, 가장 넓은 라이브러리 지원과 안정성을 제공합니다. 대부분의 Python 프로젝트에서 표준적인 선택입니다.


### 5. 테스트 프레임워크 선택 : Pytest

1. Pytest 선택 이유
    
    : Pytest는 Python의 사실상 표준 테스트 프레임워크로, 간결한 문법, 강력한 fixture 시스템, 풍부한 플러그인 생태계를 제공합니다. unittest의 보일러플레이트 없이 효율적인 테스트 작성이 가능합니다.
    
2. 테스트 프레임워크 비교 분석


    항목 | Pytest | unittest | nose2
    -- | -- | -- | --
    문법 | 간결 (assert 문 사용) | 복잡 (클래스 기반) | 보통
    Fixture | 강력 (의존성 주입) | setUp/tearDown만 | 제한적
    플러그인 | 800+ 플러그인 | 없음 | 제한적
    파라미터화 | 내장 (@pytest.mark) | 복잡한 구현 필요 | 제한적
    실패 출력 | 상세하고 직관적 | 기본적 | 보통
    병렬 실행 | pytest-xdist 지원 | 직접 구현 필요 | 지원

    결론 : Pytest는 현대 Python 프로젝트의 사실상 표준 테스트 프레임워크입니다. 간결한 문법, 강력한 fixture 시스템, 풍부한 플러그인 생태계가 테스트 작성과 유지보수를 크게 효율화한다.


## [ BE ]

BE 파이프라인은 AI 파이프라인과 달리, 코드 품질 검증 툴을 Step에서 우선 제외하였다. 

파이썬 코드 품질 툴 (ruff, black, mypy 등등)은 별도의 설정파일이 필요하지 않고 대부분 `pyproject.toml` 등의 의존성 파일 하나로도 기본적으로 동작이 가능하다. 반면 Spring Boot 코드 품질에 주로 사용되는 Checkstyle, PMD, SpotBugs 등은 팀내 코드 컨벤션, 룰셋, 안티패턴을 검증하는 툴이다.

- 기본적으로 팀 내에서 컨벤션을 정한 후 별도의 설정 파일을 수동 설정해야 하며,
- 설정파일 커스텀 난이도도 높은 편으로 오히려 리소스를 더 소요한다.
- 따라서 현시점에서는 별도 설정 없이도 실행 가능한 포매팅검증 툴만 우선적으로 사용하는것으로 결정한다.

또한 Spring Boot 특성상 Spring 컨텍스트 통합 + JUnit 5를 올인원으로 제공해, 설정 부담이 훨씬 적다. 별도로 테스트 프레임워크를 선정할 필요 없이 내장된 테스트 기능을 사용하면 된다.


<br/>

# 5. 파이프라인 구성 명세

## 5.0. 브랜치 전략 : 간소화된 GitFlow 방식

GitFlow 방식은 채택하되, `release/` 브랜치까지는 과하니 간소화한 방식으로 선정

- `main` : *안정/배포 기준*
- `dev` : *개발 중 기능 통합*
- `*feature/**` : *개발*

흐름

1. 기능 개발 시점에 `feature/*` → `dev`로 계속 병합
2. 릴리즈 시점에 `dev` → `main` 병합
3. 프로덕션은 `main` 로 배포

## 5.1. 실행 트리거(Triggers)

- `on: pull_request`
    - 대상 브랜치 : `main`
    - `main` 브랜치로 PR이 생성/업데이트될 때 실행
    - 목적
        - dev에 쌓여있던 다수의 커밋이후 한번더 PR시 통합 검증
        - 머지 전에 품질 게이트(포맷/린트/타입/테스트)를 통과했는지 확인
        - **이미 main 브랜치가 오염된 뒤** CI가 도는 것을 방지
        - merge 결정권자가 CI결과 확인 후 코드를 프로덕션 브랜치에 통합 승인할 수 있도록
- `on: push`
    - 대상 브랜치 : `dev`
    - `dev` 브랜치로 직접 push 또는 merge가 발생할 때 실행
    - 목적
        - 개발 통합 브랜치가 항상 “green” 상태를 유지하도록 검증
        - 개발자 개개인이 개발하면서 직접 push 할 때마다, 스스로 CI 결과를 확인할 수 있도록
        - 개인이 추가개발한 기능이 “통합 결과물”에 병합된 결과를 즉시 검증
- `on: workflow_dispatch`
    - GitHub UI에서 수동 실행용 트리거를 가능케하는 기능
    - 특정 시점에 재검증(예: 캐시 영향 확인, 환경 문제 재현)을 위해 수동으로 실행
    - 하지만 본 CI 설계의 목적은 “자동화”이므로 이번 설계에서는 우선 제외.

## 5.2. 동시성 제어(Concurrency)

- `concurrency.group: ci-${{ github.ref }}`
    - 같은 ref(브랜치 또는 PR ref)에서 실행되는 CI들을 **동일 그룹으로 묶습니다.**
    - 예: `dev` 브랜치에 연속으로 push되면 모두 같은 그룹
- `cancel-in-progress: true`
    - 동일 그룹에서 새 실행이 시작되면 **이전 실행을 자동 취소합니다.**
    - 목적:
        - 오래된 커밋에 대한 CI 수행을 중단(가장 최신 커밋만 검증)
        - 러너 시간/비용 및 대기 시간을 절감
        - PR에서 “최신 커밋 기준 결과”만 남겨 혼선을 방지

## 5.3. Job 실행 환경

- `runs-on: ubuntu-latest`
    - GitHub hosted runner의 Ubuntu 최신 환경에서 실행됩니다.
- `timeout-minutes: 20`
    - 전체 job이 20분을 초과하면 강제 종료합니다.
    - 목적: 무한 대기/교착 상태 방지 및 CI 자원 관리

## 5.4. 아티팩트 (테스트결과) 보존 기간 정책

### GitHub default 저장 기간 / 제한 용량

- GitHub Actions에서 업로드된 아티팩트는 기본적으로 **90일 동안 저장**됩니다.
    
    → 이후 자동으로 삭제됩니다.
    
- 이 기간은 `retention-days:`로 커스터마이즈할 수 있지만,
    - **Public 리포지토리**: 최대 **90일 (our project)**
    - Private 리포지토리 : 최대 400일
- GitHub Actions 아티팩트 저장은 저장 *용량*에도 제한이 있으며,
- Free 계정(Free Tier) 기준으로 **약 500 MB** 정도의 아티팩트 저장 공간이 무료로 제공된다.

### 보존 기간 설정

- 초기 팀 기준 보수적으로 dev + main 브랜치에 유효한 PR + push 를 총 10회 한다고 가정
- 1회 실행 당 FE / BE 기준 test 산출물 (test-result.xml + coverage.xml) 은 약 10~20MB 까지 가능
- 평균적으로 15MB/run 의 용량을 필요로 한다고 하면, 하루에 150MB를 사용하게 된다.
- 500MB 를 전부 채우지 않고, 추후에 빌드 결과물이나 다른 파일을 올릴 공간을 40% 정도로 할당하면
- 약 300MB 정도를 테스트 결과 아티팩트에게 할당 가능
    
    ⇒ 아티팩트 보존기간 : 2일로 설정

<br/>

## [ AI CI Pipeline ]

이 CI 파이프라인은 FastAPI(파이썬) 프로젝트에 대해 다음을 자동 수행합니다.

- PR/푸시 시 동일한 품질 기준으로 **정적 분석(ruff/black/mypy)** 및 **테스트(pytest)** 실행
- 의존성 설치 시간을 줄이기 위해 **uv 캐시**를 사용
- 테스트 결과를 **JUnit/coverage 산출물로 저장**하여 실패 분석 및 품질 지표 확인을 용이하게 함
- 동일 브랜치/동일 PR에서 중복 실행이 발생하면 **이전 실행을 취소**하여 리소스 낭비를 방지
- 매트릭스(Matrix) : `python-version: ["3.11"]`
    - Python 3.11 환경에서만 실행합니다.
    - 향후 필요 시 3.10/3.12 등으로 확장 가능

### Step 1) Checkout

- `actions/checkout@v4`
- 목적: 러너에 현재 리포지토리 코드를 내려받아 이후 모든 분석/테스트의 입력으로 사용

### Step 1.1) Trivy Secret Scan

- `aquasecurity/trivy-action@0.28.0`
- 목적
    - 소스 코드, 설정 파일, env, yaml, json 등에서 **API Key, Token, Password 등 시크릿 하드코딩 여부를 정적 분석으로 탐지**
    - 시크릿 유출은 가능한 빨리 잡기 위해 빌드/테스트 전에 바로 차단하고 Checkout 직후에 실행해서 유출정보가 있을 시에는 CI 전체 과정을 돌리지 않는다.

### Step 1.2) CodeQL Init (SAST 준비)

- `github/codeql-action/init@v3`
- 목적
    - Checkout 이후, 작업 시작 전에 CodeQL은 init 후에 코드를 분석할 준비를 하고, 마지막에 analyze를 결과를 올리기 위해

### Step 2) Setup Python

- `actions/setup-python@v5`
- 목적: 매트릭스에 지정된 Python 버전을 설치/활성화하여 재현 가능한 실행 환경 확보

### Step 3) Install uv

- `pip install -U uv`
- 목적:
    - uv(고속 패키지 설치 및 가상환경/실행 도구)를 설치하여 의존성 설치 및 커맨드 실행을 표준화

### Step 4) Cache uv + venv

- `actions/cache@v4`
- 캐시 대상(일반적으로):
    - `~/.cache/uv`: uv 다운로드/빌드/리졸브 캐시
    - `.venv`: 프로젝트 가상환경(구성에 따라 생성됨)
- 목적:
    - 반복 실행 시 의존성 설치 시간을 대폭 단축
    - PR 반복 업데이트 상황에서 CI 체감 속도 개선
- 캐시 키:
    - OS + Python 버전 + (`uv.lock`/`pyproject.toml`/`requirements.txt`) 해시 기반
    - 의존성 정의가 바뀌면 캐시가 자동 무효화되어 불일치 위험을 줄임

### Step 5) Sync dependencies (uv)

프로젝트의 의존성을 설치하고, 이후 품질 도구를 실행 가능한 상태로 만듭니다.

**케이스 A: `pyproject.toml` 존재**

- `uv sync --group dev`
- 목적:
    - pyproject 기반 의존성을 설치
    - `dev` 그룹에 정의된 개발 도구(ruff/black/mypy/pytest 등)를 함께 설치
- `uv.lock`가 있으면 보통 lock을 우선 사용하여 재현성이 높아짐

**케이스 B: `requirements.txt` 존재**

- `uv venv`
- `uv pip install -r requirements.txt`
- 이후 ruff/black/mypy/pytest(및 필요 시 pytest-cov 등) 추가 설치
- 목적:
    - requirements 기반 프로젝트도 동일한 CI 품질 게이트를 통과하도록 보완 설치

**케이스 C: 둘 다 없음**

- 실패 처리(즉시 종료)
- 목적: 의존성 정의 없는 상태로는 CI 의미가 없으므로 명확히 실패시키는 것이 안전

### Step 6) Lint (ruff)

- `uv run ruff check .` : 디렉토리 내 모든 파이썬 파일에 대해 체크
- 목적:
    - 코드 스타일/품질 규칙 위반 탐지(미사용 import, 잠재 버그 패턴, 스타일 규칙 등)
    - “코드가 돌아가더라도 품질상 문제”를 PR 단계에서 차단

### Step 7) Formatting check (black)

- `uv run black --check .`
- 목적:
    - 포맷이 Black 기준에 맞는지 검증
    - 개발자가 포맷팅을 하지 않고 푸시하더라도 CI에서 자동으로 실패시켜 일관성을 유지
- `-check`는 “수정하지 않고” 차이만 검출(강제 적용이 아니라 검증)

### Step 8) Typecheck (mypy)

- `uv run mypy .`
- 목적:
    - 정적 타입 검사를 통해 런타임 전에 타입 관련 결함을 발견
    - FastAPI/Pydantic 모델/핸들러 등에서 타입 안정성을 높임
- 일반적으로 이 단계는 프로젝트가 커질수록 결함 예방 효과가 큼

### Step 9) Tests (pytest) + 산출물 생성

- `pytest` 실행 시 다음 산출물을 생성합니다.
    - `test-results/junit.xml`: 테스트 결과를 JUnit XML 형태로 저장
    - `coverage/coverage.xml`: 커버리지 요약(도구 연계용)
    - `coverage/htmlcov/`: 사람이 보기 좋은 HTML 커버리지 리포트
- 목적:
    - 실패 시 원인 파악을 빠르게 하고
    - 커버리지 도구 연계(선택)를 가능하게 하며
    - CI 로그에만 의존하지 않도록 결과물을 구조화

### Step 9.1) CodeQL Analyze (SAST 실행/업로드)

- `github/codeql-action/analyze@v3`
- 목적
    - `init` 단계에서 준비한 코드 정보를 바탕으로 **실제 SAST 분석을 수행**
    - 데이터 흐름 기반으로 보안 취약점을 탐지

### Step 10) Upload test artifacts

- `actions/upload-artifact@v4`
- `if: always()`
- 목적:
    - 테스트 성공/실패와 무관하게 산출물을 업로드
    - 특히 실패한 경우에도 JUnit/coverage를 확보하여 디버깅/리뷰에 활용 가능
    - GitHub Actions 특정 워크플로 run에 귀속된 전용 스토리지에서 확인 가능
- `retention-days`
    - 아티팩트 보존 기간을 설정하여 저장 비용/정책에 맞게 관리

### CI 파이프라인 통과/실패 기준

- pytest의 경우 한 케이스라도 실패하면 **테스트는 실패 (모든 케이스 통과가 테스트 성공 기준)**
- ruff/black/mypy/pytest 중 **어느 하나라도 실패하면 CI는 실패**
- 동일 ref에 대해 새 커밋이 push되면 이전 실행은 취소되고 **최신 커밋 실행만 유효**
- 테스트 결과/커버리지는 실패하더라도 업로드되어 사후 분석 가능

## [ BE Pipeline ]

이 CI 파이프라인은 Spring Boot(자바) 프로젝트에 대해 다음을 자동 수행합니다.

- 의존성 설치 시간을 줄이기 위해 gradle 관련 의존성 파일을 캐싱
- PR/푸시 시 배포시 사용되는 똑같은 `.jar` 산출물을 빌드 테스트
- PR/푸시 시 동일한 품질 기준으로 포매팅 검사 및 기능 **테스트** 실행
- 테스트 결과를 **JUnit/coverage 산출물로 저장**하여 실패 분석 및 품질 지표 확인을 용이하게 함
- 동일 브랜치/동일 PR에서 중복 실행이 발생하면 **이전 실행을 취소**하여 리소스 낭비를 방지
- 매트릭스(Matrix) : `java-version: ["17"]`
    - 우선 배포환경과 같은 java 17 버전 환경에서만 실행합니다.
    - 향후 필요 시 21/24 등으로 확장 가능

### Step 1) Checkout

- `actions/checkout@v4`
- 목적:
    - 러너 VM에 현재 리포지토리 코드를 내려받아 이후 모든 단계(빌드/테스트)의 입력으로 사용

### Step 1.1) Trivy Secret Scan

- `aquasecurity/trivy-action@0.28.0`
- 목적
    - 소스 코드, 설정 파일, env, yaml, json 등에서 **API Key, Token, Password 등 시크릿 하드코딩 여부를 정적 분석으로 탐지**
    - 시크릿 유출은 가능한 빨리 잡기 위해 빌드/테스트 전에 바로 차단하고 Checkout 직후에 실행해서 유출정보가 있을 시에는 CI 전체 과정을 돌리지 않는다.

### Step 1.2) CodeQL Init (SAST 준비)

- `github/codeql-action/init@v3`
- 목적
    - Checkout 이후, 작업 시작 전에 CodeQL은 init 후에 코드를 분석할 준비를 하고, 마지막에 analyze를 결과를 올리기 위해

### Step 2) Setup Java (JDK)

- `actions/setup-java@v4` (distribution: Temurin 등)
- 목적:
    - 매트릭스에 지정된 Java 버전을 설치/활성화하여 재현 가능한 실행 환경 확보
    - 로컬 개발환경과 달라서 생기는 “내 컴퓨터에서는 됨” 문제를 CI에서 조기 차단

### Step 3) Gradle Wrapper 권한/환경 확인

- `chmod +x gradlew` (필요 시)
- 목적:
    - Gradle Wrapper(`./gradlew`)를 CI 환경에서 실행 가능하게 보장
    - CI는 매번 새 VM이므로 실행 권한이 깨져 있으면 바로 실패하므로 사전 보장

### Step 4) Cache (Gradle)

- `actions/cache@v4`
- 캐시 대상(일반적으로):
    - `~/.gradle/caches` : 의존성 다운로드/빌드 캐시
    - `~/.gradle/wrapper` : Gradle wrapper 배포 파일 캐시
- 목적:
    - 반복 실행 시 의존성 다운로드 시간을 크게 단축
    - PR 반복 업데이트에서 CI 체감 속도 개선
- 캐시 키:
    - OS + Java 버전 + (빌드 정의 파일) 해시 기반
    - 예: `build.gradle`, `build.gradle.kts`, `settings.gradle`, `gradle-wrapper.properties`, `gradle.properties` 등
    - 빌드 정의가 바뀌면 캐시가 자동 무효화되어 불일치 위험을 줄임

### Step 5) Build (Gradle)

- 예시 명령:
    - `./gradlew --no-daemon clean build`
- 목적:
    - **빌드 성공 여부 자체가 품질 게이트**
        - 컴파일 성공(소스/설정 오류 조기 발견)
        - 리소스/설정 파일 누락 검출
        - 패키징 가능 여부 검증
    - Spring Boot 기준에서 “빌드”는 보통 다음 산출물 생성을 포함:
        - `build/libs/*.jar` (bootJar 또는 jar)
- 결과(빌드 산출물):
    - `build/libs/<app>.jar` (또는 `-plain.jar`, `-boot.jar` 등 프로젝트 설정에 따름)

### Step 6) Formatting check (Spotless)

FastAPI의 ruff/black/mypy에 대응되는 영역

- `./gradlew spotlessCheck` : 를 통해 “검증”만 진행
- 목적
    - 포맷이 Spotless 내장 규칙인 googleJavaFormat에 맞는지 검증
    - 포맷이 기준과 다르면 CI 실패로 일관성 유지
    - 수정하지 않고 차이만 검출하기 위해 `spotlessApply` 가 아닌 `spotlessCheck`

### Step 7) Tests (JUnit) + 산출물 생성

- `./gradlew --no-daemon test` 실행 시 다음 테스트 결과 산출물 생성
    - `build/test-results/test/*.xml` : JUnit XML
    - `build/reports/tests/test/` : 사람이 보는 HTML 테스트 리포트(Gradle 기본 리포트)
- 목적:
    - 실패 시 원인 파악을 빠르게 함(JUnit XML/HTML)
    - CI 로그에만 의존하지 않고 결과를 구조화

### Step 7.1) CodeQL Analyze (SAST 실행/업로드)

- `github/codeql-action/analyze@v3`
- 목적
    - `init` 단계에서 준비한 코드 정보를 바탕으로 **실제 SAST 분석을 수행**
    - 데이터 흐름 기반으로 보안 취약점을 탐지

### Step 9) Upload test artifacts

- `actions/upload-artifact@v4`
- `if: always()`
- 업로드 대상(예시):
    - `build/test-results/test/` (JUnit XML)
    - `build/reports/tests/test/` (테스트 HTML 리포트)
    - `build/reports/jacoco/test/` (커버리지 XML/HTML)
    - `build/libs/*.jar` (빌드 산출물 JAR)
- 목적:
    - 테스트 성공/실패와 무관하게 산출물을 업로드
    - 실패한 경우에도 테스트/커버리지/리포트를 확보해 디버깅/리뷰에 활용 가능
    - GitHub Actions의 해당 workflow run의 Artifacts 섹션에서 다운로드 가능
- `retention-days`
    - 아티팩트 보존 기간 설정(저장 비용/정책에 맞게 관리)

## [ FE CI Pipeline ]

### Step 1) Checkout

- `actions/checkout@v4`
- 목적:
    - 러너에 리포지토리 코드를 내려받아 이후 모든 작업의 입력으로 사용

### Step 1.1) Trivy Secret Scan

- `aquasecurity/trivy-action@0.28.0`
- 목적
    - 소스 코드, 설정 파일, env, yaml, json 등에서 **API Key, Token, Password 등 시크릿 하드코딩 여부를 정적 분석으로 탐지**
    - 시크릿 유출은 가능한 빨리 잡기 위해 빌드/테스트 전에 바로 차단하고 Checkout 직후에 실행해서 유출정보가 있을 시에는 CI 전체 과정을 돌리지 않는다.

### Step 1.2) CodeQL Init (SAST 준비)

- `github/codeql-action/init@v3`
- 목적
    - Checkout 이후, 작업 시작 전에 CodeQL은 init 후에 코드를 분석할 준비를 하고, 마지막에 analyze를 결과를 올리기 위해

### Step 2) Setup Node

- `actions/setup-node@v4`
- 목적:
    - 재현 가능한 Node 실행 환경 확보
    - “로컬에서는 되는데 CI에서는 안 됨” 문제를 Node 버전 차이에서 미리 차단

### Step 3) Cache (npm)

- 캐시 대상 :
    - npm 다운로드 캐시: `~/.npm`
- 목적:
    - `npm ci` 재설치 시간을 줄여 CI 속도 개선
- 캐시 키:
    - OS + Node 버전 + `package-lock.json` 해시 기반
    - 락파일이 바뀌면 캐시 자동 무효화 → 불일치 위험 감소

### Step 4) Install dependencies

- `npm ci`
- 목적:
    - **CI에서 가장 중요한 재현성 확보 단계 (프로젝트 의존성 설치)**
    - `npm ci`는 `package-lock.json`을 기준으로 정확히 설치하므로, 팀원/CI/서버 간 결과가 일관적임

### Step 5) Build + 산출물 생성

- 예: `npm run build`
- 목적:
    - **배포 가능한 정적 산출물을 생성 가능한지 검증**
    - 빌드 실패(의존성/환경변수/번들링 오류)를 PR 단계에서 차단
- 빌드 산출물 디렉터리 : `dist/` (Vite)

### Step 6) Formatting check

- 예: `npm run format:check` (prettier --check)
- 목적:
    - 포맷이 Prettier 기준에 맞는지 검증
    - 포맷 미적용 상태로 push되면 CI에서 실패시켜 코드 스타일 일관성 유지
    - 수정하지 않고 차이만 검출하는 모드

### Step 7) Tests + 산출물 생성

- 예: `npm test` 또는 `npm run test -- --ci`
- 목적:
    - UI/로직이 의도대로 동작하는지 검증
    - 실패 시 원인 파악을 빠르게 하기 위해 결과물을 구조화
- 테스트 산출물:
    - JUnit XML(테스트 결과)
    - coverage(커버리지 리포트)

### Step 7.1) CodeQL Analyze (SAST 실행/업로드)

- `github/codeql-action/analyze@v3`
- 목적
    - `init` 단계에서 준비한 코드 정보를 바탕으로 **실제 SAST 분석을 수행**
    - 데이터 흐름 기반으로 보안 취약점을 탐지

### Step 8) Upload build/test artifacts

- `actions/upload-artifact@v4`
- `if: always()`
- 업로드 대상:
    - 테스트 산출물: `test-results/`, `coverage/`
- 목적:
    - CI 성공/실패와 무관하게 산출물을 보존
    - 특히 실패 시에도 테스트/커버리지/빌드로그 형태의 단서를 확보해 디버깅에 활용
    - GitHub Actions의 해당 workflow run의 Artifacts 섹션에서 다운로드 가능
- `retention-days`
    - 보존 기간을 설정하여 저장 비용/정책에 맞게 관리

## [ CI 파이프라인 결과 후속 조치 ]

- 기본적으로 GitHub에 CI 파이프라인의 결과를 프로젝트 참여자에게 자동 메일 발신하는 기능이 있다.
- 각 스택 별로 인원이 BE/FE : 2명, AI : 1명으로, 개발인원을 소규모로 시작하는 팀 특성 상, CI 파이프라인 결과로 자동알림기능까지 구현하는 것은 지금 단계에서는 오버엔지니어링이다.
- 오히려 개발인원이 적은 팀 특성상 개별 보고하는 방식이 리소스도 절약되고 오히려 커뮤니케이션도 효율적이라고 판단
- 현 MVP 개발 단계에서는 자동 노티 기능은 추가하지 않고 GitHub 자동 메일 방식 + 개별 보고하는 방식을 사용, 이후 개발인원 증가 및 PR 빈도 증가시에 자동 노티 기능 추가


<br/>

# 6. workflow `.yml` 코드

## [ AI ]

```bash
name: AI CI

on:
  pull_request:
  push:
    branches: [ main ]

permissions:
  contents: read
  security-events: write

jobs:
  ai-ci:
    runs-on: ubuntu-latest

    steps:
      # Step 1) Checkout
      - name: Checkout
        uses: actions/checkout@v4

      # Step 1.1) Trivy Secret Scan (Fail-fast)
      - name: Trivy Secret Scan
        uses: aquasecurity/trivy-action@0.28.0
        with:
          scan-type: "fs"
          scan-ref: "."
          scanners: "secret"
          format: "table"
          exit-code: "1"
          ignore-unfixed: "true"
  
      # Step 1.2) CodeQL Init (SAST 준비)
      - name: Initialize CodeQL
        uses: github/codeql-action/init@v3
        with:
          languages: python
          
      # Step 2) Setup Python
      - name: Setup Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      # Step 3) Install uv
      - name: Install uv
        run: pip install -U uv

      # Step 4) Cache uv + venv
      - name: Cache uv + venv
        uses: actions/cache@v4
        with:
          path: |
            ~/.cache/uv
            .venv
          key: ${{ runner.os }}-py${{ steps.setup-python.outputs.python-version }}-uv-${{ hashFiles('**/uv.lock', '**/pyproject.toml', '**/requirements.txt') }}

      # Step 5) Sync dependencies (uv)
      - name: Sync dependencies
        shell: bash
        run: |
          set -euo pipefail
          if [ -f "pyproject.toml" ]; then
            uv sync --group dev
          elif [ -f "requirements.txt" ]; then
            uv venv
            uv pip install -r requirements.txt
          else
            echo "No pyproject.toml or requirements.txt found. Failing."
            exit 1
          fi

      # Step 6) Lint (ruff)
      - name: Lint (ruff)
        run: uv run ruff check .

      # Step 7) Formatting check (black)
      - name: Formatting check (black)
        run: uv run black --check .

      # Step 8) Typecheck (mypy)
      - name: Typecheck (mypy)
        run: uv run mypy .

      # Step 9) Tests (pytest) + 산출물 생성
      - name: Tests (pytest)
        run: |
          mkdir -p test-results coverage
          uv run pytest \
            --junitxml=test-results/junit.xml \
            --cov=. --cov-report=xml:coverage/coverage.xml --cov-report=html:coverage/htmlcov

      # Step 9.5) CodeQL Analyze (SAST 실행/업로드)
      - name: Perform CodeQL Analysis
        uses: github/codeql-action/analyze@v3
        with:
          category: "/language:python"

      # Step 10) Upload test artifacts
      - name: Upload test artifacts
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: ai-test-artifacts
          path: |
            test-results/
            coverage/
          retention-days: 2
```

## [ BE ]

```bash
name: BE CI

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
      - ".github/workflows/**"
      - "**/*.yml"
      - "**/*.yaml"
  push:
    branches: [ "main" ]

permissions:
  contents: read
  security-events: write

jobs:
  be-ci:
    runs-on: ubuntu-latest

    strategy:
      fail-fast: false
      matrix:
        java-version: [ "17" ] 

    steps:
      # Step 1) Checkout
      - name: Checkout
        uses: actions/checkout@v4

      # Step 1.1) Trivy Secret Scan (Fail-fast)
      - name: Trivy Secret Scan
        uses: aquasecurity/trivy-action@0.28.0
        with:
          scan-type: "fs"
          scan-ref: "."
          scanners: "secret"
          format: "table"
          exit-code: "1"

      # Step 1.2) CodeQL Init (SAST 준비)
      - name: Initialize CodeQL
        uses: github/codeql-action/init@v3
        with:
          languages: java

      # Step 2) Setup Java (JDK)
      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          distribution: "temurin"
          java-version: ${{ matrix.java-version }}
          cache: "gradle"

      # Step 3) Gradle Wrapper 권한/환경 확인
      - name: Make gradlew executable
        run: chmod +x ./gradlew

      # Step 4) Cache (Gradle)
      - name: Cache Gradle
        uses: actions/cache@v4
        with:
          path: |
            ~/.gradle/caches
            ~/.gradle/wrapper
          key: ${{ runner.os }}-java${{ matrix.java-version }}-gradle-${{ hashFiles('**/*.gradle*', '**/settings.gradle*', '**/gradle-wrapper.properties', '**/gradle.properties') }}

      # Step 5) Build (Gradle)
      - name: Build
        run: ./gradlew --no-daemon clean build

      # Step 6) Formatting check (Spotless)
      - name: Spotless Check
        run: ./gradlew --no-daemon spotlessCheck

      # Step 7) Tests (JUnit) + 산출물 생성
      - name: Tests
        run: ./gradlew --no-daemon test

      # Step 7.5) CodeQL Analyze (SAST 실행/업로드)
      - name: Perform CodeQL Analysis
        uses: github/codeql-action/analyze@v3
        with:
          category: "/language:java"

      # Step 8) Upload test artifacts
      - name: Upload test artifacts
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: be-artifacts-java${{ matrix.java-version }}
          path: |
            build/test-results/test/
            build/reports/tests/test/
            build/reports/jacoco/test/
            build/libs/*.jar
          retention-days: 2

```

## [ FE ] 

```bash
name: FE CI

on:
  pull_request:
    paths:
      - "**/*"
      - ".github/workflows/**"
  push:
    branches: [ "main" ]

permissions:
  contents: read
  security-events: write

jobs:
  fe-ci:
    runs-on: ubuntu-latest

    strategy:
      fail-fast: false
      matrix:
        node-version: [ "20" ]

    steps:
      # Step 1) Checkout
      - name: Checkout
        uses: actions/checkout@v4

      # Step 1.1) Trivy Secret Scan
      - name: Trivy Secret Scan
        uses: aquasecurity/trivy-action@0.28.0
        with:
          scan-type: "fs"
          scan-ref: "."
          scanners: "secret"
          format: "table"
          exit-code: "1"

      # Step 1.2) CodeQL Init (SAST 준비)
      - name: Initialize CodeQL
        uses: github/codeql-action/init@v3
        with:
          languages: javascript-typescript

      # Step 2) Setup Node
      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}

      # Step 3) Cache (npm)
      - name: Cache npm
        uses: actions/cache@v4
        with:
          path: ~/.npm
          key: ${{ runner.os }}-node${{ matrix.node-version }}-npm-${{ hashFiles('**/package-lock.json') }}
          restore-keys: |
            ${{ runner.os }}-node${{ matrix.node-version }}-npm-

      # Step 4) Install dependencies
      - name: Install dependencies
        run: npm ci

      # Step 5) Build + 산출물 생성
      - name: Build
        run: npm run build

      # Step 6) Formatting check
      - name: Formatting check
        run: npm run format:check

      # Step 7) Tests + 산출물 생성
      - name: Tests
        run: npm run test -- --ci

      # Step 7.1) CodeQL Analyze (SAST 실행/업로드)
      - name: Perform CodeQL Analysis
        uses: github/codeql-action/analyze@v3
        with:
          category: "/language:javascript-typescript"

      # Step 8) Upload build/test artifacts
      - name: Upload build/test artifacts
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: fe-artifacts-node${{ matrix.node-version }}
          path: |
            test-results/
            coverage/
            dist/
          retention-days: 2

```

# **7. (추후)** CI 도입 이후 변화 회고

: 예) 빌드 시간 단축, 버그 발견 개선 사례 등)를 나타내는 지표나 사례.