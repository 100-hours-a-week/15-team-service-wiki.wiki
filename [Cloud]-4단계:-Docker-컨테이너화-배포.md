# 1. 컨테이너 구조 다이어그램 (미완)

## 아키텍처 변경사항

v3 서비스로 확장되면서 “채팅 기능”과 함께 “이력서 수정 기능”, “AI 면접 기능” 이 추가되었다. 기존 Spring Boot 서버에서 처리해야 하는 트래픽 수도 확실히 늘어났으며 채팅기능의 트래픽을 담당하기 위해 별도의 서버를 어떻게 할 지 등에 대한 대책이 필요하다.

기존에 설정했던 v3 기준으로 사용자 규모 및 예상 트래픽을 고려하여 설계한다. (가입자 수 3만명 목표 기준)

- MAU = 10000~15000명

기능 | 동시요청/1분 (평균/피크) | QPS (평균/피크)
-- | -- | --
이력서 생성 기능 | 18건/- | 0.3/-
이력서 AI Agent 수정 기능 | 50건/100건 | 2.5/5.0
면접 AI 연습 기능 | 18.75건/37.5건 | 2.5/5.0

- 채팅 기능

채팅 기능 동시접속자 수용인원 설정 (평균/피크) | 400/1600 명
-- | --
한 채팅방당 동시접속자 수 (평균/피크) | 50/200 명 (채팅방 8개)
사용자 1명의 MPS (평균/피크) | 0.05/0.5
Ingress MPS | 20/800 (400*0.05/1600*0.5)
Egress MPS 추정치 (평균/피크) | 1000/160000 (20*50/800*200)

<img width="606" height="484" alt="Screenshot 2026-01-13 at 11 47 02 AM" src="https://github.com/user-attachments/assets/d66e50fa-94f6-47c5-b5a4-96abb0ce3f67" />

임시 입니다. 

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

### 4. 멀티인스턴스 사용

- 각 애플리케이션 별 사용 개수와 근거

### 5. Redis의 도입

- 일반 BE 서버에 캐싱 목적으로 Redis를 도입한다.
    - 서비스 전체 아키텍처에서 DB 접근에서 주로 병목이 발생하기 쉽다.
    - User 데이터 처럼 쓰기 접근이 적고, 읽기 접근이 많은 데이터의 경우 캐싱을 사용했을 때 효율이 극대화 된다.
    - 다른 API에서 다른 테이블 호출시에 같이 참조되는 경우가 많은 데이터의 경우, 혹은 계산/집계/조인 등 “비싼 쿼리” 결과를 재사용할 수 있는 경우에도 활용할 수 있다.
- 채팅 서버의 다중 인스턴스간 커넥션 유지를 위한 Redis Pub/Sub 기능
    - 채팅 서버를 다중 인스턴스로 설계하게 되면, 서버 간의 연결이 필요함.
    - 같은 채팅방 내부의 인원끼리 채널을 유지하고 발신자의 내용을 즉시 구독자들에게 실시간 전달을 위해 사용

### 6. 멀티 AZ 가용성 필요 여부

멀티 AZ 가용성 사용 여부와 근거
(서비스간 통신에서 달라지는 부분도 고려해야 함. 난이도 등등)

<br/>

# 2. Docker 도입 전략

## 기존 운영 환경의 주요 문제점

### 환경 일관성 부족

- 개발, 테스트, 운영 환경 간 OS, 라이브러리, 런타임 버전 차이로 인해
    
    “로컬에서는 정상 동작하나 운영에서 오류 발생”하는 문제가 빈번하게 발생
    
- 환경 설정 문서화 및 수동 세팅에 의존하여 재현성과 신뢰성이 낮음

### 운영 서버 종속성

- 애플리케이션이 특정 OS 및 서버 설정에 종속됨
- 신규 서버 증설 시 동일 환경 구성에 많은 시간과 인적 리소스 소모

### 서버리스 배포의 한계

- 일부 서버리스 환경은 Docker 기반 배포만 지원
- 동일한 실행환경을 가진 컨테이너를 워커로 띄워 job을 처리하는 플랫폼이기 때문
- 특히, 본 서비스에서 사용하는 Runpod Serverless는 Docker 배포가 필수

### 확장성의 구조적 한계

- 트래픽 증가 시 서버 단위 확장이 필요
- 배포 및 실행까지 시간이 소요되어 Auto Scaling에 비효율적

### 실행 환경 버전 관리의 어려움

- 소스 코드 버전과 실제 실행 환경의 버전이 분리되어 관리됨
- 과거 환경으로의 롤백이 어렵고, 장애 재현이 곤란

### 리소스 제어의 한계

- 단일 서버 내 여러 애플리케이션이 리소스를 공유
- 특정 프로세스의 과도한 리소스 사용으로 전체 서비스에 영향 발생 가능

---

## Docker 컨테이너 도입 시 효과

### 실행 환경 표준화

- Dockerfile을 통해 OS, 라이브러리, 런타임을 포함한 **실행 환경 자체를 이미지로 정의**
- 개발/테스트/운영 환경을 완전히 동일하게 유지 가능
- 환경 차이로 인한 오류를 구조적으로 제거

### 서버 의존성 제거

- Docker 이미지는 OS에 독립적으로 실행 가능
- 서버는 단순히 컨테이너 실행 플랫폼 역할만 수행
- 특정 서버 환경에 대한 종속성 제거 및 인프라 유연성 확보

### 확장성 및 배포 속도 개선

- 이미지만 pull하면 즉시 실행 가능
- 서버 증설 시 애플리케이션 설치 과정 불필요
- Auto Scaling 환경에 최적화된 배포 구조 구현 가능

### 실행 환경 단위의 버전 관리

- Docker 이미지 태그를 통해 **소스 코드 + 실행 환경을 하나의 버전으로 관리**
- 특정 시점의 환경으로 즉시 롤백 가능
- 장애 재현 및 트러블슈팅 효율 대폭 향상

### 리소스 단위 제어

- 컨테이너 단위로 CPU, 메모리, I/O 제한 설정 가능
- 서비스 간 리소스 간섭 최소화
- 안정적인 멀티 서비스 운영 구조 확보

---

## CI/CD 자동화와의 결합 효과

Docker 컨테이너는 CI/CD 파이프라인과 결합할 때 그 효과가 극대화된다.

### 자동화 배포 흐름(예시)

1. GitHub Actions를 통해 소스 코드 변경 감지
2. Docker 이미지 자동 빌드
3. 이미지 저장소(ECR 등)에 이미지 푸시
4. 운영 서버에서 최신 이미지 pull
5. 컨테이너 자동 실행 및 교체

### 기대 효과

- 배포 과정의 완전 자동화
- 인적 개입 최소화로 배포 안정성 향상
- 빠른 배포 및 롤백 체계 확보
- 표준화된 컨테이너 기반 CI/CD 운영 체계 확립

## 컨테이너 도입 범위

### Docker 도입 범위 및 기본 전제

- 대상 서비스:  Web Backend(Spring Boot) + Chat Backend(Spring Boot) + AI Backend(Fastapi) + GPU inference server (Runpod)
- Docker 도입 범위
    - **애플리케이션 계층 전체 컨테이너화**
    - **DB 계층은 제외**
        
        DB 데이터의 영속성과 백업/복구 측면에서 AWS RDS 관리형 서비스를 그대로 유지.
        
- 컨테이너 오케스트레이션

## 컨테이너 관리 전략

### 레지스트리

- AWS ECR
    
    AWS 서비스이기 때문에 ECR에 컨테이너를 저장하면 Private Subnet에서 bastion이나 NAT Gateway없이 ECR 접근이 가능하여 관리가 용이함.
    

### Dockerfile 작성 규칙

### 태그 관리 정책

- latest 태그와 git short sha256을 기준으로 tag 부여
    
    latest 태그는 편하게 현재 최신 버전을 확인하기 위해 사용하고, sha256 태그는 commit hash 기준의 정확한 배포와 롤백을 위해 사용한다.


# 3. 서비스 별 CICD와 Dockerfile (미완)

- CICD 도커 버전으로 변경
- 스테이징 서버 분리 여부 결정 필요
- CD를 어떤 방식으로 할 건지 결정 필요 (무관한 FE, Runpod Serverless 먼저 진행)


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


### 3. SSH 배포 대비 구조적 차이 요약

항목 | SSH + Nginx | S3 + CloudFront
-- | -- | --
서버 관리 | EC2/VM 필요 | 서버리스
배포 방식 | rsync/scp + symlink | S3 sync
롤백 | symlink 전환 | 이전 빌드 재업로드
캐시 | Nginx 설정 | CloudFront 정책
확장성 | 서버 스케일 필요 | 자동 글로벌 확장

### 4. 권장 GitHub Variables / Secrets

Secrets

  - `AWS_ROLE_ARN`

Variables

  - `AWS_REGION`
  - `S3_BUCKET_NAME`
  - `CLOUDFRONT_DISTRIBUTION_ID`


## [ AI - Runpod Serverless ]

- GitHub Actions 기반으로 할 지, runpod serverless 에서 지원하는 GitHub 리포지토리 직접 연결 방식으로 할 지 결정 필요

### 1. 우선 GitHub Actions 기반 CI/CD 워크플로우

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
  IMAGE_NAME: docker.io/${{ secrets.DOCKERHUB_USERNAME }}/my-ai-worker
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

      - name: Set up QEMU (multi-arch)
        uses: docker/setup-qemu-action@v3

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Build & Push (linux/amd64)
        uses: docker/build-push-action@v6
        with:
          context: ./runpod-worker
          file: ./runpod-worker/Dockerfile
          push: true
          platforms: linux/amd64
          tags: |
            ${{ env.IMAGE_NAME }}:${{ env.IMAGE_TAG }}
            ${{ env.IMAGE_NAME }}:latest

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

- **Checkout**: 리포지토리 소스를 러너로 가져옵니다.
- **QEMU / Buildx 세팅**: 멀티 아키텍처 빌드(특히 `linux/amd64`)를 안정적으로 수행합니다.
- **Docker Registry 로그인**: Docker Hub(또는 GHCR)에 푸시하기 위해 인증합니다.
- **Build & Push**: 워커 이미지를 빌드 후 레지스트리에 푸시합니다. Runpod 배포는 보통 `linux/amd64` 플랫폼을 전제로 안내됩니다.
- **Runpod Template 업데이트**: Runpod REST API로 **Template의 `imageName`을 새 태그로 교체**합니다. Template 업데이트는 연결된 endpoint에 **rolling release를 트리거**합니다.

### 3. Runpod Serverless Worker용 Dockerfile

Runpod Serverless 워커는 보통 **runpod python SDK 설치 + handler 스크립트 실행** 형태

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

### 4. Secrets

- `DOCKERHUB_USERNAME` : Docker Hub 아이디
- `DOCKERHUB_TOKEN` : Docker Hub access token/password
- `RUNPOD_API_KEY` : Runpod API Key (REST API는 `Authorization: Bearer <token>` 방식)
- `RUNPOD_TEMPLATE_ID` : Runpod Template ID (Endpoint가 참조하는 템플릿)


## [ AI - fastAPI ]

- CD 배포방식 논의 후 결정


## [ BE - 일반 API ]

- CD 배포방식 논의 후 결정

## [ BE - 채팅서버 ]

- CD 배포방식 논의 후 결정


<br/>


# 4. 오토스케일링 도입 여부 (미완)

오토스케일링은 EC2의 기능인 ASG를 이용한다. ASG는 EC2와 자동으로 연동되어 스케일 변동 시, ELB 수동 연결이 필요 없으며, 자동 복구 기능도 지원한다.

## 서비스 별 적용/미적용 이유

- 현재 서버는 크게 Web Backend(Spring Boot), Chat Backend(Spring Boot), AI Backend(Fastapi), GPU inference server (Runpod Serverless) 로 구성된다.
- Web Backend는 v3 기준에서도 요청 처리 시간이 짧고 트래픽 패턴이 안정적이므로 **고정 용량 + 여유 버퍼 구성으로 충분하며 오토스케일링의 우선 대상이 아니다.**
- Chat Backend는 v3 기준에서 **CCU(동시연결유저 수)와 fanout 기반 MPS가 급격히 증가하는 구조**로, 단일 인스턴스 또는 정적 용량으로는 피크 트래픽 시 안정적인 메시지 전달을 보장할 수 없다. 따라서 **연결 수 및 메시지 처리량 기준의 오토스케일링이 필수적이다.**
- AI Backend는 v3 기준에서 요청당 처리 시간이 길어 동시 실행 수가 빠르게 증가하므로, 정적 워커 수로는 피크 트래픽 시 응답 지연을 제어할 수 없다.

따라서 **in-flight 요청 수 또는 큐 길이 기반의 오토스케일링이 필요하다.**

- GPU inference Server는 AI Backend에 마찬가지로 요청당 처리 시간이 길어 동시 실행 수가 빠르게 증가하며, VRAM 제약으로 인해 최대 동시 실행 수가 크게 제한되므로 i**n-flight 요청 수 또는 큐 길이 기반의 오토스케일링이 필요하다.**

## 오토스케일링 구현 방식

- 결정 필요

## 오토스케일링 배포 방법

- 결정 필요

## 오토스케일링시 서비스 간 통신 방법

- 여기서 오토스케일링을 억지로 다른방법으로라도 적용을 해 볼지, 아님 이렇게 복잡하다는 것을 문서화를 한 후, "쿠버네티스를 쓰자"는 결론으로 갈 지


<br/>

#5. 무중단 배포

## 무중단 배포 전략 설정
- 롤링 / 카나리 / 블루그린 등등 ...

