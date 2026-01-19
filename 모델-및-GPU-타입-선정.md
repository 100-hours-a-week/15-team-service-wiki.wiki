# AI 모델 선정 및 평가 결과

## 1. 모델 선정 개요

프로젝트의 주요 기능인 **이력서 생성** 과 **모의 면접 피드백** 을 수행하기 위해 총 4가지의 후보 LLM 모델을 Langfuse의 `LLM-as-a-Judge` 방식을 통해 평가하였다. 각 기능별 핵심 지표를 기준으로 최적의 모델을 선정하였다.

### 1.1 후보 모델 목록

1. **LGAI-EXAONE-3.5-7.8B**
2. **SKT A.X 4.0 Light-7B**
3. **Qwen-Qwen3-14B-FP8**
4. **OpenAI-GPT-OSS-20B**

### 1.2 평가 지표 설명

본 평가에 사용된 주요 지표의 정의는 다음과 같다.

- **Answer Correctness (정확성)** : 생성된 답변이 정답(Ground Truth)과 얼마나 일치하는지 측정하는 지표이다. (0~1 점수, 높을수록 우수)
- **Hallucination (환각)** : 모델이 주어진 컨텍스트와 무관하거나 사실이 아닌 정보를 생성했는지 판단하는 지표이다. (0~1 점수, **낮을수록 우수**)
- **Faithfulness (충실성)** : 생성된 답변이 입력된 컨텍스트(Context)에 기반하여 작성되었는지, 왜곡이 없는지 측정하는 지표이다. (0~1 점수, 높을수록 우수)
- **Relevance (관련성)** : 사용자의 질문이나 의도에 대해 얼마나 적절하고 관련된 답변을 제공했는지 평가하는 지표이다. (0~1 점수, 높을수록 우수)
- **Helpfulness (유용성)** : 답변이 사용자에게 실질적인 도움이 되는 구체적인 정보를 담고 있는지 평가하는 지표이다. (0~1 점수, 높을수록 우수)
- **Latency (지연 시간)** : 요청 전송 후 응답 완료까지 소요된 평균 시간이다.

---

## 2. 기능별 평가 및 선정 **결과**

### 2.1 실험 환경

> GPU: NVIDIA L4 (24GB)  
> CUDA: 12.8  
> 평가 방식: LLM-as-a-Judge (GPT-4o)

### 2.1.1 실험 데이터

| 데이터셋 | 샘플 수 | 입력 형식 | 설명 |
| :--- | :--- | :--- | :--- |
| resume.csv | 15개 | `input` (position, github_data) | GitHub 프로젝트 정보 기반 이력서 생성 평가 |
| interview.csv | 10개 | `input` (question, user_answer) | 면접 Q&A 기반 피드백 생성 평가 |

#### 이력서 생성 데이터 구성

- 난이도: Easy(6개), Medium(6개), Hard(3개)
- 포지션: Backend, Frontend, Fullstack
- 입력 정보: package.json/build.gradle, README, 코드 스니펫

#### 면접 피드백 데이터 구성

- 답변 품질: good(2개), partial(2개), wrong(2개), vague(2개), no_answer(2개)
- 카테고리: CS 기본, Framework, Database, DevOps, Architecture

### 2.2 이력서 생성 (Resume Generation)

이력서 생성 기능은 사용자 경험에 직결되는 서류의 정확성(Correctness)과 무결성(Low Hallucination)이 가장 중요하다.

#### 이력서 생성 평가 결과

| 모델 | Latency (Avg) ↓ | **Answer Correctness** ↑ | **Hallucination** ↓ | **Faithfulness** ↑ |
| :--- | :-------------- | :----------------------- | :------------------ | :----------------- |
| **SKT A.X 4.0 Light-7B** | 1m 24s | **0.9820 (1위)** | **0.0067 (1위)** | 0.9667 |
| OpenAI-GPT-OSS-20B | **1m 0s (1위)** | 0.9467 (2위) | 0.0100 | 0.9200 |
| LGAI-EXAONE-3.5-7.8B | 4m 15s | 0.9267 | 0.0800 | **0.9800 (1위)** |

> **↑** 높을수록 우수 | **↓** 낮을수록 우수

#### 이력서 생성 결과 예시
**입력 데이터**

> ```json
> {
>     "position": "frontend",
>     "github_data": {
>         "files": {
>             "package.json": {
>                 "dependencies": {
>                     "react": "^18.2.0",
>                     "simple-peer": "^9.11.0",
>                     "socket.io-client": "^4.7.0",
>                     "zustand": "^4.4.0"
>                 }
>             }
>         },
>         "readme": "",
>         "code_snippets": [
>             "\nexport function useVideoCall() {\n  const [peers, setPeers] = useState(new Map());\n\n  const startCall = async (roomId) => {\n    const stream = await navigator.mediaDevices.getUserMedia({ video: true, audio: true });\n    socket.emit('join-room', roomId);\n    socket.on('user-joined', (userId) => {\n      const peer = new Peer({ initiator: true, stream });\n      peer.on('signal', (signal) => socket.emit('signal', { to: userId, signal }));\n      peer.on('stream', (remoteStream) => setStreams(prev => new Map(prev).set(userId, remoteStream)));\n      setPeers(prev => new Map(prev).set(userId, peer));\n    });\n  };\n  return { startCall };\n}\n"
>         ]
>     }
> }

**생성 결과 (JSON)**

**좋은 결과**
>```json
>{
>    "techStack": [
>        "React 18",
>        "TypeScript",
>        "TanStack Query",
>        "Tailwind CSS",
>        "Recharts"
>    ],
>    "project": {
>        "name": "Admin Dashboard",
>        "description": "React 기반의 관리자 대시보드로, 실시간 데이터 시각화, 사용자 관리, 다크 모드 기능을 제공합니다.",
>        "highlights": [
>            "실시간 데이터 시각화",
>            "사용자 관리 기능",
>            "다크 모드 지원",
>            "Tailwind CSS로 디자인",
>            "TanStack Query를 통한 데이터 처리"
>        ]
>    }
>}
>```


**나쁜 결과(json 안에 주석 포함, 설명 단락)**

>```json
> {
>     "techStack": [
>         "React",          // 주요 frontend 라이브러리로 사용 중 (버전: 18.2.0)
>         "WebRTC (via simple-peer)", // 간단한 피어 투 피어 통신을 위한 라이브러리 사용
>         "Socket.IO",      // 실시간 양방향 통신을 위한 클라이언트 라이브러리 사용
>         "Zustand",        // 상태 관리 라이브러리 사용
>         "JavaScript"      // 코드 샘플 및 의존성 파일을 통해 사용 언어 명시
>     ],
>     "project": {
>         "name": "비디오 채팅 애플리케이션",  // 코드 샘플을 통해 추론한 프로젝트 명칭
>         "description": "이 프로젝트는 실시간 비디오 채팅 기능을 제공하는 웹 애플리케이션으로, 사용자들이 특정 룸에 가입하여 일대일 또는 그룹 채팅을 진행할 수 있습니다. Socket.IO와 WebRTC 기반의 기술 스택을 활용하여 안정적이고 실시간 통신을 지원합니다.",
>         "highlights": [
>             "실시간 비디오 및 오디오 채팅 기능 구현", // `startCall` 함수를 통해 사용자 미디어 접근 및 피어 연결 시작
>             "룸 기반의 사용자 관리 및 연결", // `join-room` 이벤트를 통해 룸에 가입하고 사용자 연결 추적
>             "상태 관리를 위한 Zustand 사용", // 애플리케이션 상태를 효율적으로 관리하기 위한 상태 관리 라이브러리 적용
>             "클라이언트-서버 실시간 통신 구현", // Socket.IO를 통한 실시간 데이터 전송 및 이벤트 핸들링
>             "간단한 피어 투 피어 통신 구조 설계 (간단한 피어 라이브러리 사용)" // `simple-peer`를 통한 피어 투 피어 연결 지원
>         ]
>     }
> }
> ```
>
> **설명:**
>
> - **techStack**: 주요 기술 스택을 추출했습니다. 여기에는 프론트엔드 프레임워크인 React와 함께 실시간 통신을 위한 Socket.IO, WebRTC 기반의 피어 투 피어 통신 라이브러리인 `simple-peer`, 상태 관리를 위한 Zustand가 포함되었습니다. JavaScript는 코드 작성 언어로 명시되었습니다.
> - **project**:
>   - **name**: 프로젝트의 기능을 고려해 "비디오 채팅 애플리케이션"으로 추정했습니다. 실제 프로젝트 이름이 README나 다른 문서에 명시되어 있다면 이를 수정해야 합니다.
>   - **description**: 프로젝트의 주요 목적과 사용된 기술 스택에 대한 간략한 설명을 제공했습니다.
>   - **highlights**: 코드 샘플에서 확인된 주요 기능들을 요약했습니다. 특히, 실시간 통신과 상태 관리에 중점을 뒀습니다.

### 2.3 모의 면접 피드백 (Mock Interview Feedback)

면접 피드백 기능은 사용자의 답변에 대해 얼마나 **관련성(Relevance)** 있고 **도움이 되는(Helpfulness)** 조언을 제공하는지가 핵심이다.

#### 면접 피드백 평가 결과

| 모델 | Latency ↓ | **Relevance** ↑ | **Helpfulness** ↑ | **Faithfulness** ↑ | **Hallucination** ↓ |
| :--- | :-------- | :-------------- | :---------------- | :----------------- | :------------------ |
| LGAI-EXAONE-3.5-7.8B | 4m 1s | 0.9500 | **0.9350 (1위)** | **0.9350 (1위)** | **0.0200 (1위)** |
| **SKT A.X 4.0 Light-7B** | 2m 40s | 0.9000 | 0.9300 (2위) | 0.9050 | 0.0222 |
| OpenAI-GPT-OSS-20B | **2m 7s (1위)** | **0.9550 (1위)** | 0.9300 | 0.6550 | 0.2650 (높음) |
| Qwen-Qwen3-14B-FP8 | 4m 16s | 0.9500 | 0.9150 | 0.6000 | 0.1500 |

> **↑** 높을수록 우수 | **↓** 낮을수록 우수

#### 최종 선정 모델: SKT A.X 4.0 Light-7B

- **선정 근거**:
    1. **이력서 생성 최적** : Correctness 점수 **0.9820(1위)** , Hallucination **0.0067(최저)** 로 정확성과 신뢰성 모두 우수하다.
    2. **면접 피드백 준수** : Helpfulness **0.9300(2위)** 로 1위 모델과 동등 수준이며, Faithfulness **0.9050** 으로 신뢰할 수 있는 피드백을 제공한다.
    3. **단일 모델 운영 효율성** : 두 기능 모두에서 안정적인 성능을 보여 인프라 운영 및 유지보수 효율성을 극대화할 수 있다.

---

## 3. 인프라 선정 근거

### 3.1 GPU 선정: NVIDIA L40S (48GB)

#### RunPod Serverless 비용 분석

A100 대비 L40S는 서버리스 과금 체계에서 명확한 가격 우위를 점하고 있다. (2026년 RunPod 기준)

- **L40S (48GB)** : 가용 서버 리소스 비용이 A100 대비 약 **38% 저렴** 하다. (초당 과금액 기준)
- **A100 (80GB)** : 높은 HBM 메모리 대역폭을 제공하나, 7B~20B 규모의 모델 추론 시에는 L40S 대비 초당 비용 부담이 크다.

#### 추론 성능 비교

- **최신 아키텍처 (Ada Lovelace)** : L40S는 FP8 정밀도를 지원하여, 기존 Ampere 아키텍처(A100) 대비 동일 체급 LLM 추론 시 더 높은 처리량(Throughput)을 보여준다.
- **메모리 적합성** : **SKT A.X 4.0 Light-7B** 모델은 48GB VRAM 환경에서도 충분히 여유롭게 작동하며, KV Cache 활용 시에도 안정적인 Latency를 유지한다.

### 3.2 서빙 방식 비교

| 항목 | Serverless | Dedicated Instance |
|------|------------|-------------------|
| **과금 방식** | 초당 과금 (유휴 시 무과금) | 시간당 과금 (24시간) |
| **Cold Start** | 있음 (1 ~ 2분) | 없음 |
| **자동 스케일링** | 자동 | 수동 설정 |
| **예상 비용 (L40S)** | $0.00037/sec | $1.33/hour |

> [RunPod Serverless 가격표](https://www.runpod.io/pricing)
