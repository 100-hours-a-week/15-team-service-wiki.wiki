# 3단계 취합 초안

# 1. CD 도입의 필요성

<aside>

**실제 운영 환경으로의 자동 배포**를 통해 릴리즈 사이클을 가속화하는 방안

CD를 도입하면 코드 변경이 신속하게 사용자에게 전달되어 **제품 출시 주기**가 크게 단축

지속적 배포가 서비스에 유의미한 가치를 제공하는지

</aside>

## CD 도입 목적

- 배포 프로세스 자동화: 수동 배포로 인한 휴먼 에러 제거
- 배포 일관성 확보: 모든 배포가 동일한 절차와 환경으로 수행
- 배포 속도 향상: main 브랜치 머지 후 즉시 자동 배포
- 환경변수 관리 체계화: Secrets/Variables를 통한 안전한 설정 관리

## CD 도입 기대 효과

| **영역** | **도입 전** | **도입 후** |
| --- | --- | --- |
| **배포 속도** | 수동 SSH 접속 및 명령어 실행 | main 머지 시 자동 배포 |
| **휴먼 에러** | 명령어 실수, 환경변수 누락 가능 | 스크립트화된 일관된 절차 |
| **환경변수 관리** | 서버에 직접 설정, 버전 관리 어려움 | GitHub Secrets로 중앙 관리 |
| **배포 이력** | 기록 없음 또는 수동 기록 | GitHub Actions 로그로 자동 기록 |

# 2. 배포 방식 선택: SSH 기반 빅뱅 배포

## 2.1 SSH Pull 배포 선택 이유

SSH Pull 배포는 CI/CD 러너에서 원격 서버에 SSH로 접속하여 git pull 및 서비스 재시작을 수행하는 방식입니다. 별도의 컨테이너 오케스트레이션 인프라 없이 단일 서버 환경에서 간단하고 안정적인 배포가 가능합니다.

## 2.2 배포 방식 비교 분석

| **항목** | **SSH Pull 배포** | **Docker + Registry** | **Kubernetes** |
| --- | --- | --- | --- |
| **초기 설정** | 매우 간단 (SSH 키만 필요) | 중간 (Registry, Docker 설정) | 복잡 (클러스터 구축 필요) |
| **인프라 비용** | 낮음 (단일 서버) | 중간 (Registry 호스팅 필요) | 높음 (최소 3노드 권장) |
| **적합한 규모** | 소규모 ~ 중규모 | 중규모 ~ 대규모 | 대규모 |
| **롤백 용이성** | git checkout으로 간단 | 이미지 태그로 롤백 | 선언적 롤백 지원 |
| **무중단 배포** | 별도 구현 필요 | 지원 (컨테이너 교체) | 네이티브 지원 |
| **학습 곡선** | 낮음 | 중간 | 높음 |

**결론:** 단일 서버로 운영되는 FastAPI 애플리케이션의 경우, SSH Pull 배포는 설정의 간편함과 낮은 운영 비용으로 최적의 선택입니다. 향후 트래픽 증가 시 Docker 기반 또는 Kubernetes로의 마이그레이션 경로도 열려 있습니다.

<aside>

- **CD 적용 범위 및 방식 결정:**
    
    자동 배포가 적용될 환경 범위와 방식(예: 스테이징 환경은 자동 배포하고, 운영 배포는 승인 후 실행하는 Continuous Delivery 방식 또는 전 과정을 자동화하는 Continuous Deployment 방식)을 결정
    
- 선택한 배포 전략(Continuous Delivery vs. Continuous Deployment)과 그 기대 효과를 설명
- 배포 전략(예: Blue-Green 배포, Canary Release, Rolling Update 등)을 선택한 이유를 실무 상황과 연계하여 설명
</aside>

# 배포 전략

## 1. 현재 배포 방식의 본질적 성격

기존 배포 방식의 핵심 특성은 다음과 같습니다.

- 단일 인스턴스
- `systemctl restart` 기반 재기동
- 프로세스 레벨 교체 (in-place)
- 배포 단위 = 전체 애플리케이션

> 재기동 시점에 프로세스가 내려가며, 커넥션은 즉시 끊기거나 실패합니다.
> 

---

## 2. 무중단 배포 적용 가능성 평가

→ **가능은 하나, 현재 구조에서는 비용 대비 효과가 낮음**

무중단 배포를 적용하려면 최소한 다음 중 하나가 필요합니다.

### 옵션 A — 프로세스 단위 무중단 배포 (같은 서버)

하나의 서버에서 프로세스를 2개 뛰우고 nginx로 트래픽을 전환하여 무중단 배포를 구현하는 방식

- 하나의 서버에서 애플리케이션 프로세스를 두 개 띄우고 서로 다른 포트를 사용한 뒤, 앞단의 Nginx `upstream` 설정을 통해 트래픽을 전환하는 구조이다. 배포 시에는 신규 프로세스를 먼저 기동한 후 헬스체크가 통과되면 트래픽을 신규 프로세스로 넘기고, 기존 프로세스는 graceful shutdown과 drain을 통해 기존 요청만 처리한 뒤 종료한다.

**문제점**

- 서버 1대에서 리소스 2배 필요
- Nginx reload/헬스체크 로직 추가
- MVP 단계에서 불필요한 복잡도 급증

---

### 옵션 B — 서버 단위 무중단 배포 (서버 단위)

최소 두 대 이상의 서버를 두고 로드밸런서나 DNS 전환을 통해 트래픽을 신규 서버로 이동시키는 구조이다. 

이 방식은 서버 단위로 완전히 분리된 환경에서 배포가 이루어지므로 프로세스 충돌이나 리소스 경합 문제는 줄일 수 있지만, 그만큼 인프라 비용이 증가하고 운영 난이도가 높아진다. 또한 서버 간 상태 동기화가 필요해질 수 있으며, 현재 SSH 기반으로 단일 타겟에 배포하는 구조와는 아키텍처적으로 잘 맞지 않는다는 한계가 있다. 결과적으로 옵션 B는 중·대규모 환경에서는 표준적인 접근 방식이 될 수 있으나, 현 시점의 구조와 단계에서는 비용과 복잡도 측면에서 부담이 큰 선택지라고 볼 수 있다.

---

## 3. 현재 서비스의 특성과 빅뱅 배포의 적합성

### 3.1 트래픽 특성 관점

이 서비스는 **사용자 수가 많지 않은 초기 단계의 서비스**로, 아직 트래픽 규모가 작고 이용 패턴도 단순한 편이다. 또한 서비스 운영 측면에서 **애플리케이션 재시작 시 발생하는 짧은 다운타임을 허용할 수 있는 상황**이므로, 고도화된 무중단 배포 구조를 즉시 도입해야 할 필요성은 낮은 상태이다.

---

### 3.2 실패 대응 관점

빅뱅 배포의 가장 큰 장점은 **배포 결과가 명확하다는 점**으로, 배포가 성공하면 서비스가 정상적으로 동작하고 실패하면 곧바로 서비스가 중단되는 **Up 또는 Down의 이분법적 상태**로 판단할 수 있다는 것이다. 이로 인해 문제 발생 시 원인 추적이 단순해지며, **롤백 또한 `git revert` 후 재배포하는 방식으로 간단하게 처리**할 수 있다. 또한 배포 과정이 항상 동일한 절차로 실행되기 때문에 **배포 스크립트의 예측 가능성이 높고**, 배포 이후 발생하는 오류 역시 신·구 버전이 섞이지 않아 **디버깅이 훨씬 용이하다**는 장점이 있다.

---

### 결론

이 서비스는 초기 단계이고 사용자 수가 적기 때문에 사용자 수가 적은 시간대에 배포하는 방식으로 다운타임으로 인한 사용자 불편을 해소할 수 있다.  또한, 무중단 배포를 적용 시 얻는 것보다 인프라 비용 상승, 운영 난이도 상승으로 인해 잃는 것이 더 많을 것으로 예상되어 현재 단계에서는 빅뱅 배포 방식을 유지하기로 결정했다.

# 3. 환경변수 관리 전략

## 3.1 GitHub Secrets/Variables 활용

환경변수는 민감도에 따라 GitHub Secrets와 Variables로 분리 관리합니다. 배포 시 서버의 `.env` 파일로 주입되어 애플리케이션에서 사용됩니다.

## 3.2 환경변수 분류

| **분류** | **저장소** | **예시** | **특징** |
| --- | --- | --- | --- |
| **민감 정보** | GitHub Secrets | `DATABASE_URL`, `SECRET_KEY`, `DEPLOY_SSH_KEY` | 암호화 저장, 로그에 마스킹 |
| **설정 값** | GitHub Variables | `APP_ENV`, `APP_ROOT`, `SERVICE_NAME` | 평문 저장, 로그에 노출 가능 |
| **인프라 정보** | GitHub Secrets | `DEPLOY_HOST`, `DEPLOY_USER` | 서버 접속 정보 보호 |

**결론:** Secrets와 Variables의 분리는 보안과 편의성의 균형을 제공합니다. 민감 정보는 암호화되어 보호되고, 일반 설정은 쉽게 확인/변경할 수 있습니다.

# **4. CD 파이프라인 흐름도**

지속적 배포 파이프라인의 전체 흐름 다이어그램

- [FE]
- [BE]

- [AI]

<img width="4640" height="1920" alt="image" src="https://github.com/user-attachments/assets/4cd26921-3f48-40e7-a5f1-90bc07504744" />

# 5. CD 파이프라인 구성 명세

---

- [FE]
    
    ## 1. 워크플로우 개요

    이 CD 파이프라인은 **React + Vite 프론트엔드 프로젝트**에 대해 다음을 자동 수행한다.
    
    - `main` 브랜치에 push된 변경 사항에 대해 **배포 파이프라인 자동 실행**
    - CI 단계에서 생성된 **정적 산출물(`dist/`)을 재사용**하여 배포
    - `appleboy/ssh-action`을 이용한 **원격 서버(EC2/VM) 배포**
    - `releases + current 심볼릭 링크` 기반의 **원자적(atomic) 배포**
    - 필요 시 **nginx 설정 검증 및 reload**
    - 배포 완료 후 **헬스체크 URL을 폴링**하여 정상 반영 여부 검증
    - 동일 배포 그룹에서 중복 실행 시 **이전 배포 자동 취소**
    
    본 파이프라인은 프론트엔드 특성상 “빌드와 배포를 분리”하여,
    
    배포 단계에서는 **검증된 CI 산출물만 사용**하도록 설계되었다.
    
    ---
    
    ## 2. 실행 트리거 (Triggers)
    
    ### `on: push` (branches: `main`)
    
    - `main` 브랜치에 push가 발생한 경우에만 실행된다.
    - 목적:
        - main = 배포 가능한 상태라는 규칙 강제
        - PR 단계에서는 CI만 수행하고, CD는 실행하지 않음
        - 운영 환경에 대한 의도치 않은 배포 방지
    
    > 본 CD 워크플로우는 수동 실행(workflow_dispatch)을 허용하지 않는다.
    > 
    > 
    > 이는 “main에 반영된 변경만 배포한다”는 배포 정책을 명확히 하기 위함이다.
    > 
    
    ---
    
    ## 3. 동시성 제어 (Concurrency)
    
    ### `concurrency.group: cd-frontend-main`
    
    - main 브랜치 배포를 **단일 그룹**으로 묶는다.
    - 어떤 시점에도 **하나의 배포만 실행**되도록 보장한다.
    
    ### `cancel-in-progress: false`
    
    - 새로운 배포 요청이 들어와도 **진행 중인 배포를 취소하지 않는다.**
    - 이후 배포는 **현재 배포가 완료된 후 순차적으로 실행**된다.
    
    ### 이 설정을 선택한 이유
    
    - 배포 중간 취소로 인해 서버가 **불완전한 상태**로 남는 상황 방지
    - “하나의 배포는 반드시 끝까지 수행된다”는 운영 원칙 반영
    - 서버 측 상태 전이가 명확해짐 (각 배포의 시작–종료가 완결됨)
    - 디버깅 시점에 **어느 배포가 실제로 적용되었는지 추적이 용이**
    
    ---
    
    ## 4. 권한 설정 (Permissions)
    
    ### `permissions.contents: read`
    
    - 리포지토리 콘텐츠에 대해 **읽기 전용 권한만 부여**한다.
    - 목적:
        - CD 단계에서 코드 수정/태그/릴리즈가 필요하지 않음
        - 토큰 탈취 시 피해 범위 최소화
        - 최소 권한 원칙 준수
    
    ---
    
    ## 5. Job 구성 (Job: `deploy`)
    
    ### 실행 환경
    
    - `runs-on: ubuntu-latest`
        - SSH, tar, curl 등 기본 유틸리티가 포함된 환경
    - `timeout-minutes: 20`
        - 네트워크 장애, SSH 정지 상황에서 무한 대기 방지
        - CI/CD 자원 사용량 관리
    
    ---
    
    ## 6. 파이프라인 단계 상세 설명
    
    ### Step 1) Checkout (metadata only)
    
    - `actions/checkout@v4`
    - 목적:
        - 워크플로우 정의 파일 및 메타데이터 확보
        - 실제 배포 산출물은 CI artifact를 사용하므로 전체 체크아웃 불필요
    
    ---
    
    ### Step 2) CI 산출물 다운로드 (dist 재사용)
    
    - `actions/download-artifact@v4`
    - 목적:
        - CI에서 빌드 완료 및 검증된 `dist/` 디렉터리를 그대로 사용
        - CD 단계에서 **재빌드 금지**
        - “CI 통과 결과 = 배포 결과” 일관성 확보
    
    ---
    
    ### Step 3) 배포 패키징 (dist → dist.tgz)
    
    - `tar`를 이용해 `dist/`를 단일 아카이브로 압축
    - 목적:
        - 파일 수가 많은 정적 자산 전송 안정성 확보
        - SCP/SSH 전송 중 부분 실패 가능성 감소
        - 서버 측 압축 해제로 디렉터리 권한/구조 통제
    
    ---
    
    ### Step 4) 정적 산출물 서버 업로드
    
    - `appleboy/scp-action` 사용
    - 목적:
        - 로컬 러너 → 원격 서버 `/tmp/dist.tgz`로 산출물 전달
        - SSH 키 기반 인증 사용
        - 배포 서버에 GitHub Runner 접근 권한을 최소화
    
    ---
    
    ### Step 5) 원격 서버 배포 (SSH)
    
    - `appleboy/ssh-action`을 통해 서버에서 배포 스크립트 실행
    - `script_stop: true` 설정으로 **어느 단계든 실패 시 즉시 중단**
    
    ### 5-1. 디렉터리 준비
    
    - `$WEB_ROOT/releases/<timestamp>` 디렉터리 생성
    - 목적:
        - 릴리즈 단위 분리
        - 이전 버전 보존 및 롤백 가능성 확보
    
    ### 5-2. 산출물 배치
    
    - `/tmp/dist.tgz`를 새 릴리즈 디렉터리에 압축 해제
    - `index.html` 존재 여부 최소 검증
    - 목적:
        - 잘못된/빈 배포 방지
    
    ### 5-3. 원자적 전환 (Atomic Switch)
    
    - `current` 심볼릭 링크를 새 릴리즈로 교체 (`ln -sfn`)
    - 목적:
        - 배포 중간에 사용자가 깨진 정적 파일을 받는 상황 방지
        - 링크 교체는 원자적이므로 다운타임 최소화
    
    ### 5-4. nginx reload (선택)
    
    - `NGINX_RELOAD=true`인 경우:
        - `nginx -t`로 설정 검증
        - `systemctl reload nginx`
    - 목적:
        - 설정 변경 반영
        - 정적 파일만 교체된 경우 reload 없이도 동작 가능
    
    ---
    
    ### Step 6) 헬스체크 (Health Check)
    
    - `curl -fsS $HEALTH_URL`을 주기적으로 호출
    - 타임아웃(`HEALTH_TIMEOUT`) 초과 시 배포 실패
    - 목적:
        - 배포 완료 후 실제 사용자 접근 경로 정상 여부 검증
        - nginx 설정 오류, 잘못된 root, 권한 문제 조기 탐지
    
    ---
    
    ## 7. 환경변수 및 설정 항목
    
    | 변수 | 저장 위치 | 용도 |
    | --- | --- | --- |
    | `DEPLOY_HOST` | Secrets | 배포 대상 서버 주소 |
    | `DEPLOY_USER` | Secrets | SSH 접속 사용자 |
    | `DEPLOY_SSH_KEY` | Secrets | 배포 전용 SSH 키 |
    | `WEB_ROOT` | Variables | 정적 파일 루트 경로 |
    | `NGINX_RELOAD` | Variables | nginx reload 여부 |
    | `HEALTH_URL` | Variables | 헬스체크 대상 URL |
    | `HEALTH_TIMEOUT` | Variables | 헬스체크 최대 대기 시간 |
    | `HEALTH_INTERVAL` | Variables | 헬스체크 재시도 간격 |
- [BE]
    
    이 CD 파이프라인은 Spring Boot 프로젝트에 대해 **단일 인스턴스 교체(Big Bang) 배포**를 자동 수행합니다.
    
    - **Artifact 관리:** CI 단계에서 생성된 JAR 파일을 서버로 전송하여 최신 버전으로 덮어쓰기
    - **서비스 중단 및 재시작:** 기존 실행 중인 애플리케이션을 종료하고 즉시 새 버전을 실행
    - **리소스 효율성:** 동시에 두 개의 인스턴스를 띄우지 않아 메모리/CPU 사용량 최소화
    - **검증:** 배포 후 헬스 체크를 수행하여 구동 성공 여부 확인 (실패 시 알림)
    - **알림 연동:** 배포 결과를 Discord/Slack으로 전송
    
    ## 파이프라인 단계(Steps) 상세 설명
    
    ### Step 1) Artifact 다운로드
    
    - `dawidd6/action-download-artifact@v2`
    - **목적:**
        - CI 단계에서 이미 빌드되고 테스트가 완료된 검증된 **JAR 파일(Artifact)**을 확보
        - 서버에서 소스 코드를 다시 빌드하지 않음으로써 **서버 리소스 절약** 및 **환경 차이로 인한 빌드 오류 방지**
        - GitHub Actions 워크플로우 간(CI -> CD) 데이터 전달
    
    ---
    
    ### Step 2) SCP Transfer
    
    - `appleboy/scp-action@0.1.7`
    - **목적:**
        - CI 단계에서 이미 빌드되고 테스트가 완료된 검증된 **JAR 파일(Artifact)**을 확보
        - 서버에서 소스 코드를 다시 빌드하지 않음으로써 **서버 리소스 절약** 및 **환경 차이로 인한 빌드 오류 방지**
        - GitHub Actions 워크플로우 간(CI -> CD) 데이터 전달
        - `appleboy/scp-action@master` 사용하지 않은 이유:
            - 항상 최신 버전을 사용하도록 설정하지 않고 특정버전으로 오류 방지
    
    ---
    
    ### Step 3) Deploy on server
    
    SSH로 서버에 접속하여 배포 스크립트를 실행합니다.
    
    ### 3-1. 환경변수 준비
    
    로컬 환경변수를 설정하여 SSH 스크립트에서 사용할 수 있도록 합니다.
    
    ```yaml
    env:
      DEPLOY_HOST: ${{ secrets.DEPLOY_HOST }}
      DEPLOY_USER: ${{ secrets.DEPLOY_USER }}
      SECRET_KEY: ${{ secrets.SECRET_KEY }}
      PORT : ${{ secrets.PORT  }}
      APP_ROOT: ${{ var.APP_ROOT }}
      TEMP_DIR: ${{ var.TEMP_DIR }}
      SERVICE_NAME: ${{ var.SERVICE_NAME }}
      JAR_NAME: ${{ var.JAR_NAME }}
      HEALTH_TIMEOUT: ${{ var.HEALTH_TIMEOUT }}
      HEALTH_INTERVAL: ${{ var.HEALTH_INTERVAL }}
    ```
    
    | **변수** | **저장소 용도** | **설명** |
    | --- | --- | --- |
    | `DEPLOY_HOST` | Secrets | 배포 대상 서버 주소 |
    | `DEPLOY_USER` | Secrets | SSH 접속 사용자 |
    | `SECRET_KEY` | Secrets | 애플리케이션 시크릿 키 |
    | `PORT`  | Secrets | SSH 접속 포트 (기본값: 22) |
    | `APP_ROOT` | Variables | 애플리케이션 루트 경로 |
    | `TEMP_DIR` | Variables | 파일 전송용 임시 경로 |
    | `SERVICE_NAME` | Variables | systemd에 서비스명 |
    | `JAR_NAME` | Variables | 서버에서 실행될 JAR 파일명 (예: `app.jar`) |
    | `HEALTH_TIMEOUT` | Variables | 헬스체크 타임아웃 기준 |
    | `HEALTH_INTERVAL` | Variables | 헬스체크 간격 |
    
    ### 3-2. 기본값 설정
    
    ```bash
    APP_ROOT="${APP_ROOT:-/home/ubuntu/app}"
    SERVICE_NAME="${SERVICE_NAME:-my-api}"
    JAR_NAME="${JAR_NAME:-application.jar}"
    TEMP_DIR="${TEMP_DIR:-/home/ubuntu/temp_deploy}"
    HEALTH_TIMEOUT="${HEALTH_TIMEOUT:-60}"
    ```
    
    - 목적:
        - GitHub 변수 설정이 누락되어도 스크립트가 기본 경로를 사용해 **치명적 오류 방지** (Defensive Coding)
    
    ### 3-3. SSH 접속 및 실행
    
    ```bash
    ssh -i ~/.ssh/id_deploy -o StrictHostKeyChecking=yes \
      "${DEPLOY_USER}@${DEPLOY_HOST}" bash -s <<'EOF'
    
    ```
    
    - `i ~/.ssh/id_deploy`: 배포 전용 키 사용
    - `o StrictHostKeyChecking=yes`: known_hosts에 없는 호스트 연결 거부 (보안)
    - `bash -s <<'EOF'`: 로컬에서 정의한 스크립트를 원격에서 실행
    - 작은따옴표 `'EOF'`: 변수 확장을 원격 서버에서 수행
    
    ### 3-4. 서버 측 배포 스크립트 상세
    
    ### [1/6] 사전 준비 (.env 및 디렉토리)
    
    ```bash
    mkdir -p "$APP_ROOT" "$TEMP_DIR" "$BACKUP_DIR"
    cat > "$ENV_FILE" <<ENV ...
    ```
    
    - 목적:
        - 배포에 필요한 폴더 구조를 강제로 생성하여 멱등성을 보장하고, 앱 구동에 필요한 환경변수 파일을 최신화
    
    ### [2/6] 서비스 중단
    
    ```bash
    sudo systemctl stop "$SERVICE_NAME" || true
    ```
    
    - 목적:
        - 파일을 교체하기 위해 기존 프로세스를 완전히 종료 (Big Bang 방식의 특징)
    - **주의:**
        - 첫 배포 시 서비스가 없어도 에러가 나지 않도록 `|| true` 처리
    
    ### [3/6] 백업
    
    ```bash
    TIMESTAMP=$(date +%Y%m%d_%H%M%S)
    if [ -f "$APP_ROOT/$JAR_NAME" ]; then
        mv $APP_ROOT/$JAR_NAME $BACKUP_DIR/server_$TIMESTAMP.jar
        echo "[2/5] 백업 완료: server_$TIMESTAMP.jar"
    else
        echo "[2/5] 기존 파일 없음 (백업 생략)"
    fi
    ```
    
    - 목적:
        - 현재 잘 돌아가는 버전을 보관하여, 배포 실패 시 **즉시 원복(Rollback)** 가능한 상태 확보
    
    ### [4/6] 파일 교체
    
    ```bash
    # find 명령어로 jar 파일 유무를 확실하게 체크
    if [ -n "$(find $TEMP_DIR -maxdepth 1 -name '*.jar' -print -quit)" ]; then
        mv $TEMP_DIR/*.jar $APP_ROOT/$JAR_NAME
        chmod +x $APP_ROOT/$JAR_NAME
        echo "[3/5] 파일 교체 완료"
    else
        echo "[3/5] 오류: 배포할 JAR 파일을 찾을 수 없습니다."
        # 롤백 시도 (기존 백업이 있다면)
        if [ -f "$BACKUP_DIR/server_$TIMESTAMP.jar" ]; then
            mv $BACKUP_DIR/server_$TIMESTAMP.jar $APP_ROOT/$JAR_NAME
            sudo systemctl start $SERVICE_NAME
        fi
        exit 1
    fi
    ```
    
    - 목적:
        - 임시 폴더에 전송해둔 최신 버전의 JAR 파일을 실제 실행 경로로 이동
    
    ### [5/6] 서비스 재시작
    
    ```bash
    sudo systemctl start "$SERVICE_NAME"
    ```
    
    - 목적:
        - 변경된 코드와 환경변수를 적용하기 위해 서비스 재시작
        - systemd가 프로세스 라이프사이클 관리
        - 실패 시 자동 재시작 정책 적용 (Unit 파일 설정에 따라)
    
    ### [6/6] 헬스체크 및 롤백
    
    ```bash
    echo "[6/6] Health Check 진행 중..."
    elapsed=0
    # 성공(200 OK)할 때까지 루프, 타임아웃 시 실패 처리
    until [ "$(curl -s -o /dev/null -w "%{http_code}" "$HEALTH_URL")" = "200" ]; do
      if [ "$elapsed" -ge "$HEALTH_TIMEOUT" ]; then
        echo "Health check failed after ${HEALTH_TIMEOUT}s"
        echo "롤백 프로세스 가동..."
        
        sudo systemctl stop "$SERVICE_NAME"
        # 실패한 파일 격리
        mv "$APP_ROOT/$JAR_NAME" "$APP_ROOT/$JAR_NAME.failed_$TIMESTAMP"
        
        # 백업 복구
        if [ -f "$BACKUP_DIR/server_$TIMESTAMP.jar" ]; then
            mv "$BACKUP_DIR/server_$TIMESTAMP.jar" "$APP_ROOT/$JAR_NAME"
            sudo systemctl start "$SERVICE_NAME"
            echo "이전 버전 복구 완료"
        else
            echo "복구할 백업 파일 없음"
        fi
        exit 1
      fi
      
      echo "대기 중... (${elapsed}s / ${HEALTH_TIMEOUT}s)"
      sleep "$HEALTH_INTERVAL"
      elapsed=$((elapsed + HEALTH_INTERVAL))
    done
    ```
    
    - **목적:**
        - 서비스가 실제로 요청을 받을 준비가 되었는지 `/actuator/health`로 확인
        - `HEALTH_TIMEOUT` 내에 응답이 없으면 **자동으로 롤백(Stop -> 백업파일 복구 -> Start)** 수행하여 장애 시간을 최소화
    
- [AI]
    
    ## 1. 워크플로우 개요
    
    이 CD 파이프라인은 FastAPI 프로젝트에 대해 다음을 자동 수행합니다.
    
    - main 브랜치 push 시 **SSH를 통한 원격 서버 배포** 자동 실행
    - **환경변수를 .env 파일로 주입**하여 애플리케이션 설정 관리
    - **git pull**로 최신 코드를 서버에 반영
    - **pip install**로 의존성 동기화
    - **systemctl restart**로 서비스 재시작
    - 동일 배포 그룹에서 중복 실행 시 **이전 배포를 취소**하여 충돌 방지
    
    ---
    
    ## 2. 실행 트리거(Triggers)
    
    ### `on: push` (branches: `main`)
    
    - `main` 브랜치로 push 또는 PR 머지가 발생할 때 실행됩니다.
    - 목적: CI를 통과한 코드가 main에 머지되면 즉시 프로덕션/스테이징 서버에 배포
    
    ### `on: workflow_dispatch`
    
    - GitHub UI에서 수동 실행을 가능하게 합니다.
    - 목적: 환경변수 변경, 서버 재시작, 긴급 재배포 등 수동 트리거가 필요한 상황에 대응
    
    ---
    
    ## 3. 동시성 제어(Concurrency)
    
    ### `concurrency.group: cd-myapi-main`
    
    - 해당 배포 파이프라인의 모든 실행을 **동일 그룹으로 묶습니다.**
    - CI와 달리 고정된 그룹명을 사용하여 main 브랜치 배포가 항상 단일 실행되도록 보장
    
    ### `cancel-in-progress: false`
    
    - 새 배포는 **진행 중인 이전 배포가 종료되어야 시작됩니다.**
    - 목적:
        - 여러 배포 액션이 동시에 실행되는 배포 충돌 방지
    
    ---
    
    ## 4. 권한 설정(Permissions)
    
    ### `permissions.contents: read`
    
    - 워크플로우가 리포지토리 콘텐츠를 **읽기만** 할 수 있도록 제한합니다.
    - 목적:
        - 최소 권한 원칙 적용
        - Secrets 유출 시에도 리포지토리 수정 불가
        - 보안 감사 요구사항 충족
    
    ---
    
    ## 5. Job 구성(Job: `deploy`)
    
    ### 실행 환경
    
    - `runs-on: ubuntu-latest`
        - GitHub hosted runner의 Ubuntu 최신 환경에서 실행됩니다.
        - SSH 클라이언트가 기본 설치되어 있어 별도 설정 불필요
    - `timeout-minutes: 20`
        - 전체 job이 20분을 초과하면 강제 종료합니다.
        - 목적: 네트워크 문제로 인한 SSH 행업 방지, CI 자원 관리
    
    ---
    
    ## 6. 파이프라인 단계(Steps) 상세 설명
    
    ### Step 1) Checkout (metadata only)
    
    - `actions/checkout@v4`
    - 목적:
        - 워크플로우 실행에 필요한 리포지토리 메타데이터 확보
        - 실제 코드 배포는 서버에서 git pull로 수행하므로 전체 체크아웃 불필요
        - 워크플로우 파일 자체의 버전 관리
    
    ---
    
    ### Step 2) SSH actions
    
    SSH 연결을 위한 ssh actions을 사용합니다.
    
    ### SSH 키 및 접속 정보 설정
    
    ```bash
    name: Deploy via SSH
            uses: appleboy/ssh-action@v1.0.3
            with:
              host: ${{ secrets.DEPLOY_HOST }}
              username: ${{ secrets.DEPLOY_USER }}
              key: ${{ secrets.DEPLOY_SSH_KEY }}
              port: 22
              script_stop: true
              command_timeout: 15m
              envs: APP_ENV,SECRET_KEY,APP_ROOT,SERVICE_NAME
    
    ```
    
    - 목적:
        - GitHub Secrets에 저장된 SSH 개인 키를 이용한 접속
        - github actions을 사용하여 보일러 플레이트 코드 제거
    
    ---
    
    ### Step 3) Deploy on server
    
    SSH로 서버에 접속하여 배포 스크립트를 실행합니다.
    
    ### 3-1. 환경변수 준비
    
    로컬 환경변수를 설정하여 SSH 스크립트에서 사용할 수 있도록 합니다.
    
    ```yaml
    env:
      DEPLOY_HOST: ${{ secrets.DEPLOY_HOST }}
      DEPLOY_USER: ${{ secrets.DEPLOY_USER }}
      APP_ROOT: ${{ vars.APP_ROOT }}
      SERVICE_NAME: ${{ vars.SERVICE_NAME }}
      APP_ENV: ${{ vars.APP_ENV }}
      SECRET_KEY: ${{ secrets.SECRET_KEY }}
      HEALTH_TIMEOUT: ${{ vars.HEALTH_TIMEOUT }}
      HEALTH_INTERVAL: ${{ vars.HEALTH_INTERVAL }}
    
    ```
    
    | **변수** | **저장소** | **용도** |
    | --- | --- | --- |
    | `DEPLOY_HOST` | Secrets | 배포 대상 서버 주소 |
    | `DEPLOY_USER` | Secrets | SSH 접속 사용자 |
    | `APP_ROOT` | Variables | 애플리케이션 루트 경로 |
    | `SERVICE_NAME` | Variables | systemd 서비스명 |
    | `APP_ENV` | Variables | 실행 환경 (production/staging) |
    | `DATABASE_URL` | Secrets | 데이터베이스 연결 문자열 |
    | `SECRET_KEY` | Secrets | 애플리케이션 시크릿 키 |
    | `HEALTH_TIMEOUT` | Variables | 헬스체크 타임아웃 기준 |
    | `HEALTH_INTERVAL` | Variables | 헬스체크 간격 |
    
    ### 3-2. 기본값 설정
    
    ```bash
    APP_ROOT="${APP_ROOT:-/opt/myapi}"
    SERVICE_NAME="${SERVICE_NAME:-myapi}"
    REPO_DIR="$APP_ROOT/repo"
    VENV_DIR="$APP_ROOT/venv"
    ENV_FILE="$APP_ROOT/.env"
    HEALTH_URL="${HEALTH_URL:-http://127.0.0.1:8000/health}"
    HEALTH_TIMEOUT="${HEALTH_TIMEOUT:-30}"   # seconds
    HEALTH_INTERVAL=2
    ```
    
    - 목적:
        - Variables 미설정 시 안전한 기본값 제공
        - 경로 변수를 중앙에서 정의하여 스크립트 가독성 향상
    
    ### 3-3. SSH 접속 및 배포
    
    ```bash
    ssh -i ~/.ssh/id_deploy -o StrictHostKeyChecking=yes \
      "${DEPLOY_USER}@${DEPLOY_HOST}" bash -s <<'EOF'
    
    ```
    
    - `i ~/.ssh/id_deploy`: 배포 전용 키 사용
    - `o StrictHostKeyChecking=yes`: known_hosts에 없는 호스트 연결 거부 (보안)
    - `bash -s <<'EOF'`: 로컬에서 정의한 스크립트를 원격에서 실행
    - 작은따옴표 `'EOF'`: 변수 확장을 원격 서버에서 수행
    
    ---
    
    ### Step 3-4) 서버 측 배포 스크립트 상세
    
    ### [1/6] .env 파일 생성
    
    ```bash
    cat > "$ENV_FILE" <<ENV
    APP_ENV=${APP_ENV}
    DATABASE_URL=${DATABASE_URL}
    SECRET_KEY=${SECRET_KEY}
    ENV
    chmod 600 "$ENV_FILE"
    
    ```
    
    - 목적:
        - GitHub에서 전달받은 환경변수를 서버의 .env 파일로 저장
        - 애플리케이션이 시작 시 해당 파일에서 설정을 로드
        - 권한 600으로 다른 사용자의 읽기 방지
    
    ---
    
    ### [2/6] 저장소 디렉토리 이동
    
    ```bash
    cd "$REPO_DIR"
    
    ```
    
    - 목적:
        - 이후 git 명령어가 올바른 저장소에서 실행되도록 보장
        - 경로 오류로 인한 잘못된 배포 방지
    
    ---
    
    ### [3/6] 코드 업데이트
    
    ```bash
    git fetch origin
    git checkout main
    git pull --ff-only origin main
    
    ```
    
    - `git fetch origin`: 원격 저장소의 최신 정보 가져오기
    - `git checkout main`: main 브랜치로 전환 (다른 브랜치였을 경우 대비)
    - `git pull --ff-only`: **Fast-forward만 허용**
        - 목적: 로컬 변경사항이 있으면 실패하여 충돌 방지
        - 서버에서 직접 코드 수정을 금지하는 정책 강제
    
    ---
    
    ### [4/6] 의존성 설치
    
    ```bash
    source "$VENV_DIR/bin/activate"
    pip install -r requirements.txt
    
    ```
    
    - 목적:
        - 가상환경 활성화 후 의존성 설치
        - 새로운 패키지가 추가되었을 경우 자동 반영
        - 이미 설치된 패키지는 스킵되어 빠르게 완료
    
    ---
    
    ### [5/6] 서비스 재시작
    
    ```bash
    sudo systemctl restart "$SERVICE_NAME"
    
    ```
    
    - 목적:
        - 변경된 코드와 환경변수를 적용하기 위해 서비스 재시작
        - systemd가 프로세스 라이프사이클 관리
        - 실패 시 자동 재시작 정책 적용 (Unit 파일 설정에 따라)
    
    ### [6/6] 헬스체크
    
    ```jsx
    echo "[6/6] health check"
      elapsed=0
      until curl -fsS "$HEALTH_URL" > /dev/null; do
        if [ "$elapsed" -ge "$HEALTH_TIMEOUT" ]; then
          echo "Health check failed after ${HEALTH_TIMEOUT}s"
          sudo systemctl status "$SERVICE_NAME" --no-pager || true
          exit 1
        fi
        sleep "$HEALTH_INTERVAL"
        elapsed=$((elapsed + HEALTH_INTERVAL))
      done
    ```
    
    - 목적:
        - 타임 아웃을 적용한 헬스체크로 일정 시간 내로 배포 성공 여부를 확인한다.
    
    ---
    
    ## 7. 보안 고려사항
    
    | **항목** | **적용 방법** | **목적** |
    | --- | --- | --- |
    | **SSH 키 관리** | GitHub Secrets에 저장 | 키 노출 방지 |
    | **환경변수 암호화** | Secrets 사용 (민감정보) | 로그 마스킹, 암호화 저장 |
    | **최소 권한** | `permissions: contents: read` | 토큰 탈취 시 피해 최소화 |
    | **파일 권한** | .env 파일 600 | 다른 사용자 접근 차단 |
    | **Fast-forward only** | `git pull --ff-only` | 서버 직접 수정 방지 |
    
    ---
    
    ## 8. 파이프라인 통과/실패 기준
    
    - SSH 연결 실패 시 **배포 실패**
    - git pull 충돌(non-fast-forward) 발생 시 **배포 실패**
    - pip install 실패 시 **배포 실패**
    - systemctl restart 실패 시 **배포 실패**
    - 동일 그룹에 새 배포가 시작되면 **이전 배포는 취소**
    - 모든 단계가 성공해야 **배포 완료**로 표시
    

<aside>

1. **CD 파이프라인 설계:**
    
    CD 도입에 따른 배포 프로세스 변화, 
    
    CI 단계의 산출물(예: 빌드 아티팩트)을 운영 서버나 스테이징 환경에 배포하기 위한 **CD 파이프라인의 흐름**을 설계합니다.
    
    예를 들어, 배포 전 단계에서 기존 버전과 신규 버전을 준비하고, 배포 단계에서 FTP나 SSH를 통한 스크립트 실행으로 배포를 진행하며, 검증 단계에서 헬스 체크나 테스트 트래픽 검증을 수행한 후 트래픽을 전환하는 절차를 정의합니다.
    
    또한, 배포 실패 시 자동 또는 수동 롤백 전략과 모니터링 방안을 함께 설계합니다.
    
2. **파이프라인 구성 명세:**
    
    설계한 CD 파이프라인의 구현 세부사항과 설정을 명세합니다. 예를 들어, 특정 브랜치나 태그에 따라 CD가 자동으로 트리거되는 조건, 배포 스크립트(FTP/SCP 또는 원격 실행 스크립트)와 환경 구성 파일의 주요 내용을 문서화합니다.
    
    또한, 배포 검증 및 모니터링, 보안(예: 배포 시 시크릿 관리) 등 필요한 고려사항을 포함
    
    - **설정 및 스크립트 명세:** CD 파이프라인 구현에 사용된 배포 스크립트나 설정 파일(예: FTP 배포 스크립트, 원격 SSH 실행 명령어 등)의 주요 부분과 역할, 검증/모니터링 단계의 설정, 롤백 조건 및 방법을 명시한 문서.
</aside>

# 6. workflow 코드

- [FE]
    
    ```yaml
    name: CD (Frontend deploy via SSH)
    
    on:
      push:
        branches: ["main"]
    
    concurrency:
      group: cd-frontend-main
      cancel-in-progress: false
    
    permissions:
      contents: read
    
    jobs:
      deploy:
        runs-on: ubuntu-latest
        timeout-minutes: 20
    
        steps:
          - name: Checkout (metadata only)
            uses: actions/checkout@v4
    
          # CI에서 업로드된 dist 아티팩트를 다운로드 (재사용)
          - name: Download dist artifact
            uses: actions/download-artifact@v4
            with:
              name: web-dist
              path: dist
    
          # dist를 단일 파일로 묶어 전송(파일 수가 많을 때 안정적)
          - name: Pack dist
            shell: bash
            run: |
              set -euo pipefail
              test -f dist/index.html
              tar -C dist -czf dist.tgz .
    
          # 서버로 dist.tgz 업로드 (scp-action 사용)
          - name: Upload dist.tgz to server
            uses: appleboy/scp-action@v0.1.7
            with:
              host: ${{ secrets.DEPLOY_HOST }}
              username: ${{ secrets.DEPLOY_USER }}
              key: ${{ secrets.DEPLOY_SSH_KEY }}
              port: 22
              source: "dist.tgz"
              target: "/tmp"
    
          - name: Deploy via SSH (atomic switch + health check)
            uses: appleboy/ssh-action@v1.0.3
            with:
              host: ${{ secrets.DEPLOY_HOST }}
              username: ${{ secrets.DEPLOY_USER }}
              key: ${{ secrets.DEPLOY_SSH_KEY }}
              port: 22
              script_stop: true
              command_timeout: 15m
    
              # 원격 스크립트에서 사용할 환경변수 전달 목록
              envs: WEB_ROOT,NGINX_RELOAD,HEALTH_URL,HEALTH_TIMEOUT,HEALTH_INTERVAL
    
              # SSH Action 내부 env (로컬에서 지정 → 원격으로 전달)
              env:
                # 배포 루트 (Nginx root가 /var/www/myweb/current를 바라보도록 권장)
                WEB_ROOT: ${{ vars.WEB_ROOT }}
                # nginx reload 여부 (true/false)
                NGINX_RELOAD: ${{ vars.NGINX_RELOAD }}
    
                # 헬스체크 URL (예: https://example.com/healthz 또는 /)
                HEALTH_URL: ${{ vars.HEALTH_URL }}
                # 초 단위
                HEALTH_TIMEOUT: ${{ vars.HEALTH_TIMEOUT }}
                HEALTH_INTERVAL: ${{ vars.HEALTH_INTERVAL }}
    
              script: |
                set -euo pipefail
    
                # ----- defaults -----
                WEB_ROOT="${WEB_ROOT:-/var/www/myweb}"
                NGINX_RELOAD="${NGINX_RELOAD:-false}"
    
                HEALTH_URL="${HEALTH_URL:-http://127.0.0.1/}"
                HEALTH_TIMEOUT="${HEALTH_TIMEOUT:-60}"
                HEALTH_INTERVAL="${HEALTH_INTERVAL:-3}"
    
                RELEASES_DIR="$WEB_ROOT/releases"
                CURRENT_LINK="$WEB_ROOT/current"
                TS="$(date +%Y%m%d-%H%M%S)"
                NEW_DIR="$RELEASES_DIR/$TS"
    
                echo "[1/7] prepare dirs"
                sudo mkdir -p "$RELEASES_DIR"
                sudo mkdir -p "$NEW_DIR"
    
                echo "[2/7] extract dist into new release"
                # /tmp/dist.tgz는 scp-action으로 업로드됨
                sudo tar -C "$NEW_DIR" -xzf /tmp/dist.tgz
                sudo rm -f /tmp/dist.tgz
    
                # 최소 검증 (빌드 산출물 유효성)
                echo "[3/7] validate dist"
                sudo test -f "$NEW_DIR/index.html"
    
                echo "[4/7] atomic switch current -> new release"
                sudo ln -sfn "$NEW_DIR" "$CURRENT_LINK"
    
                echo "[5/7] (optional) nginx reload"
                if [[ "$NGINX_RELOAD" == "true" ]]; then
                  sudo nginx -t
                  sudo systemctl reload nginx
                fi
    
                echo "[6/7] health check"
                elapsed=0
                until curl -fsS "$HEALTH_URL" > /dev/null; do
                  if [ "$elapsed" -ge "$HEALTH_TIMEOUT" ]; then
                    echo "Health check failed after ${HEALTH_TIMEOUT}s"
                    # 참고: 정적 서빙이면 nginx 상태 확인이 유용
                    sudo systemctl status nginx --no-pager || true
                    exit 1
                  fi
                  sleep "$HEALTH_INTERVAL"
                  elapsed=$((elapsed + HEALTH_INTERVAL))
                done
    
                echo "[7/7] deploy done (release=$TS, branch=main)"
    
    ```
    
- [BE]
    
    ```yaml
    name: Backend CD Pipeline (Big Bang)
    
    # 1. 트리거: 'Backend CI Pipeline' 워크플로우가 'main' 브랜치에서 '완료'되었을 때 실행
    on:
      workflow_run:
        workflows: ["Backend CI Pipeline"] # ci.yml의 'name' 값과 정확히 일치
        types:
          - completed
        branches:
          - main
    
    concurrency:
      group: cd-myapi-main
      cancel-in-progress: true
    
    permissions:
      contents: read
    
    jobs:
      deploy:
        runs-on: ubuntu-latest
        timeout-minutes: 20
    
        steps:
          # 1) CI 워크플로우에서 생성된 Artifact(JAR) 다운로드
          # (서로 다른 워크플로우 간 파일 공유를 위해 서드파티 액션 사용 권장)
          - name: Download Artifact from CI
            uses: dawidd6/action-download-artifact@v2
            with:
              workflow: backend-ci.yml # ci.yml 파일명 또는 name
              run_id: ${{ github.event.workflow_run.id }}
              name: backend-build-artifact # CI에서 업로드한 아티팩트 이름
              path: deploy/
    
          # 2) EC2로 JAR 파일 전송 (SCP)
          - name: Transfer JAR to Server
            uses: appleboy/scp-action@0.1.7 # 특정 버전 사용
            with:
              host: ${{ secrets.DEPLOY_HOST }}
              username: ${{ secrets.DEPLOY_USER }}
              key: ${{ secrets.SECRET_KEY }}
              port: ${{ secrets.PORT }}
              source: "deploy/*.jar"
              target: "/home/ubuntu/temp_deploy/"
              strip_components: 1
    
          # 3) 서버 접속 및 빅뱅 배포 스크립트 실행 (SSH)
          - name: Execute Big Bang Deployment
            uses: appleboy/ssh-action@master
            with:
              host: ${{ secrets.DEPLOY_HOST }}
              username: ${{ secrets.DEPLOY_USER }}
              key: ${{ secrets.SECRET_KEY }}
              port: ${{ secrets.PORT }}
              script_stop: true
              env:
                APP_ROOT: ${{ secrets.APP_ROOT }}
                TEMP_DIR: ${{ secrets.TEMP_DIR }}
                SERVICE_NAME: ${{ secrets.SERVICE_NAME }} # systemd 서비스 이름
                JAR_NAME: ${{ secrets.JAR_NAME }}
              script: |
                echo "[Deploy] Big Bang 배포 시작..."
    
                # 사전 준비: 디렉토리 생성
                mkdir -p $APP_ROOT
                mkdir -p $TEMP_DIR
                mkdir -p $BACKUP_DIR
    
                # 1. 서비스 중단 (Stop) - 실패해도 계속 진행하도록 || true 추가
                echo "[2/6] 서비스 종료 중..."
                sudo systemctl stop $SERVICE_NAME || true
    
                # 2. 기존 파일 백업
                TIMESTAMP=$(date +%Y%m%d_%H%M%S)
                if [ -f "$APP_ROOT/$JAR_NAME" ]; then
                    mv $APP_ROOT/$JAR_NAME $BACKUP_DIR/server_$TIMESTAMP.jar
                    echo "[3/6] 백업 완료: server_$TIMESTAMP.jar"
                else
                    echo "[3/6] 기존 파일 없음 (백업 생략)"
                fi
    
                # 3. 새 파일 교체
                # find 명령어로 jar 파일 유무를 확실하게 체크
                if [ -n "$(find $TEMP_DIR -maxdepth 1 -name '*.jar' -print -quit)" ]; then
                    mv $TEMP_DIR/*.jar $APP_ROOT/$JAR_NAME
                    chmod +x $APP_ROOT/$JAR_NAME
                    echo "[4/6] 파일 교체 완료"
                else
                    echo "[4/6] 오류: 배포할 JAR 파일을 찾을 수 없습니다."
                    # 롤백 시도 (기존 백업이 있다면)
                    if [ -f "$BACKUP_DIR/server_$TIMESTAMP.jar" ]; then
                       mv $BACKUP_DIR/server_$TIMESTAMP.jar $APP_ROOT/$JAR_NAME
                       sudo systemctl start $SERVICE_NAME
                    fi
                    exit 1
                fi
    
                # 5. 서비스 재시작 (Start)
                echo "[5/6] 서비스 시작..."
                sudo systemctl start $SERVICE_NAME
    
                # 6. Health Check (Spring Boot Actuator 경로 확인 필요)
                echo "[6/6] Health Check 진행 중..."
                elapsed=0
                # 성공(200 OK)할 때까지 루프, 타임아웃 시 실패 처리
                until [ "$(curl -s -o /dev/null -w "%{http_code}" "$HEALTH_URL")" = "200" ]; do
                  if [ "$elapsed" -ge "$HEALTH_TIMEOUT" ]; then
                    echo "Health check failed after ${HEALTH_TIMEOUT}s"
                    echo "롤백 프로세스 가동..."
                    
                    sudo systemctl stop "$SERVICE_NAME"
                    # 실패한 파일 격리
                    mv "$APP_ROOT/$JAR_NAME" "$APP_ROOT/$JAR_NAME.failed_$TIMESTAMP"
                    
                    # 백업 복구
                    if [ -f "$BACKUP_DIR/server_$TIMESTAMP.jar" ]; then
                        mv "$BACKUP_DIR/server_$TIMESTAMP.jar" "$APP_ROOT/$JAR_NAME"
                        sudo systemctl start "$SERVICE_NAME"
                        echo "이전 버전 복구 완료"
                    else
                        echo "복구할 백업 파일 없음"
                    fi
                    exit 1
                  fi
                  
                  echo "대기 중... (${elapsed}s / ${HEALTH_TIMEOUT}s)"
                  sleep "$HEALTH_INTERVAL"
                  elapsed=$((elapsed + HEALTH_INTERVAL))
                done
                
                echo "[6/6] 배포 성공! (Health Check: 200 OK)"
                rm -rf "$TEMP_DIR"/*.jar
    ```
    
- [AI]
    
    ```yaml
    name: CD (FastAPI deploy via SSH)
    
    on:
      workflow_dispatch:
      push:
        branches: ["main"]
    
    concurrency:
      group: cd-myapi-main
      cancel-in-progress: true
    
    permissions:
      contents: read
    
    jobs:
      deploy:
        runs-on: ubuntu-latest
        timeout-minutes: 20
    
        steps:
          - name: Checkout (metadata only)
            uses: actions/checkout@v4
    
          - name: Deploy via SSH
            uses: appleboy/ssh-action@v1.0.3
            with:
              host: ${{ secrets.DEPLOY_HOST }}
              username: ${{ secrets.DEPLOY_USER }}
              key: ${{ secrets.DEPLOY_SSH_KEY }}
              port: 22
              script_stop: true
              command_timeout: 15m
              envs: APP_ENV,SECRET_KEY,APP_ROOT,SERVICE_NAME
              env:
    	          APP_ROOT: ${{ vars.APP_ROOT }}
    	          SERVICE_NAME: ${{ vars.SERVICE_NAME }}
    	          APP_ENV: ${{ vars.APP_ENV }}
    	          SECRET_KEY: ${{ secrets.SECRET_KEY }}
              script: |
                set -euo pipefail
    
                APP_ROOT="${APP_ROOT:-/opt/myapi}"
                SERVICE_NAME="${SERVICE_NAME:-myapi}"
    
                REPO_DIR="$APP_ROOT/repo"
                VENV_DIR="$APP_ROOT/venv"
                ENV_FILE="$APP_ROOT/.env"
    
                echo "[1/5] write env file"
                cat > "$ENV_FILE" <<ENV
                APP_ENV=${APP_ENV}
                SECRET_KEY=${SECRET_KEY}
                ENV
                chmod 600 "$ENV_FILE"
    
                echo "[2/5] cd repo"
                cd "$REPO_DIR"
    
                echo "[3/5] checkout main & pull"
                git fetch origin
                git checkout main
                git pull --ff-only origin main
    
                echo "[4/5] install deps"
                source "$VENV_DIR/bin/activate"
                pip install -r requirements.txt
    
                echo "[5/5] restart service"
                sudo systemctl restart "$SERVICE_NAME"
                
                echo "[6/6] health check"
    					  elapsed=0
    					  until curl -fsS "$HEALTH_URL" > /dev/null; do
    					    if [ "$elapsed" -ge "$HEALTH_TIMEOUT" ]; then
    					      echo "Health check failed after ${HEALTH_TIMEOUT}s"
    					      sudo systemctl status "$SERVICE_NAME" --no-pager || true
    					      exit 1
    					    fi
    					    sleep "$HEALTH_INTERVAL"
    					    elapsed=$((elapsed + HEALTH_INTERVAL))
    					  done
    
                echo "deploy done (branch=main)"
    
    ```
    

# 7. 배포 실패 시 대응 방안

## 7.1 서비스 중단 후 배포

빅뱅 배포의 핵심은 **"기존 프로세스 종료 후 새로운 버전 실행"**입니다. 이 과정에서 필연적으로 서비스 다운타임이 발생합니다.

- **배포 흐름 (Process):**
    1. 기존 버전(Blue) 프로세스를 즉시 종료 (`kill`).
    2. 새로운 버전(Green) JAR 파일을 다운로드 및 실행.
    3. 애플리케이션 부팅이 완료될 때까지 서비스 접속 불가.
- **사용자 경험 (User Impact):**
    - 배포가 진행되는 동안(수 초~수 분) 사용자는 `502 Bad Gateway` 에러나 `접속 불가` 상태를 경험합니다.
    - **결과:** 무중단이 아니며, 배포 시간 동안 서비스 전체가 마비됩니다.

## 7.2 실패 감지 및 복구 매커니즘

배포 스크립트 실행 중 실패 시, 즉시 이전 상태로 돌아가는 '스위칭'이 불가능하며 **재배포(Re-deploy)** 과정을 거쳐야 합니다.

- **감지 방법:**
    - 새 버전 실행 후 `Health Check` 실패 시 스크립트 에러 발생.
- **대응 액션 (Rollback):**
    - **Old Artifact Download:** 실행에 실패한 새 버전을 종료하고, 백업해둔(혹은 리포지토리의) **이전 버전 JAR 파일**을 다시 다운로드합니다.
    - **Re-run:** 이전 버전으로 다시 실행 명령을 내립니다.
    - **리스크:** 복구하는 동안에도 서비스 다운타임은 계속 유지됩니다. (복구 시간 = 다운로드 시간 + 부팅 시간)

## 7.3 장애 노출 및 사후 대응

배포 직후 발생하는 버그는 사용자에게 즉시 노출되며, 이를 해결하기 위한 과정도 서비스 중단을 동반할 수 있습니다.

- **시나리오:** 배포 완료 후 10분 뒤 치명적인 버그 발견.
- **즉시 롤백 불가:**
    - 블루/그린처럼 Nginx 포트만 바꾸는 방식이 불가능합니다.
    - 현재 떠 있는 프로세스를 죽이고, **이전 버전으로 다시 배포(Re-deploy)** 해야 합니다.
- **대응 전략:**
    - **긴급 점검 공지:** 복구 시간 동안 사용자의 혼란을 막기 위해 Nginx 레벨에서 '점검 중' 페이지(Maintenance Page)를 띄웁니다.
    - **Fast Revert Pipeline:** CI/CD 도구에서 '이전 성공 빌드'를 다시 트리거하여 덮어씌웁니다.

## 7.4 모니터링

서비스가 죽어있는 시간을 최소화하기 위한 모니터링에 집중합니다.

- **배포 알림:**
    - "배포 시작(서비스 중단 시작)"과 "배포 완료(서비스 정상화)" 시점에 각각 알림을 발송하여 **총 다운타임 시간**을 기록합니다.
- **실패 로그 확보:**
    - 부팅 실패 시 `nohup.out` 로그를 캡처하여 알림으로 전송합니다. 이는 서버가 내려가 있는 급박한 상황에서 개발자가 콘솔에 접속하지 않고도 원인을 파악하게 하여 **MTTR(평균 복구 시간)**을 줄이는 데 목적이 있습니다.

 

<aside>
☝🏻

**자동 롤백** 또는 신속한 수동 대응 등등

배포 자동화 과정에서 발생할 수 있는 **위험 요소(배포 실패, 장애 전파)**에 대비한 설계와 안정성을 얼마나 고려했는지

</aside>

# 8. (추후) CD 도입 이후 변화 회고

배포 전후 응답시간 또는 오류율 변화 그래프 등등![alt](url)