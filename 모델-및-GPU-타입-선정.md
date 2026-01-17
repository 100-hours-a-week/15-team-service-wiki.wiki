# AI 모델 선정 및 평가 결과

## 1. 모델 선정 개요
프로젝트의 주요 기능인 **이력서 생성**과 **모의 면접 피드백**을 수행하기 위해 총 4가지의 후보 LLM 모델을 Langfuse의 `LLM-as-a-judge` 방식을 통해 평가했다. 각 기능별 핵심 지표를 기준으로 최적의 모델을 선정했다.

### 후보 모델 목록
1. **LGAI-EXAONE-3.5-7.8B**
2. **SKT A.X 4.0 Light-7B**
3. **Qwen-Qwen3-14B-FP8**
4. **OpenAI-GPT-OSS-20B**

### 평가 지표 설명 (Definitions)
본 평가에 사용된 주요 지표의 정의는 다음과 같다.
- **Answer Correctness (정확성)**: 생성된 답변이 정답(Ground Truth)과 얼마나 일치하는지 측정하는 지표 (0~1 점수, 높을수록 좋음).
- **Hallucination (환각)**: 모델이 주어진 컨텍스트와 무관하거나 사실이 아닌 정보를 생성했는지 판단하는 지표 (0~1 점수, **낮을수록 좋음**).
- **Faithfulness (충실성)**: 생성된 답변이 입력된 컨텍스트(Context)에 기반하여 작성되었는지, 왜곡이 없는지 측정하는 지표 (0~1 점수, 높을수록 좋음).
- **Relevance (관련성)**: 사용자의 질문이나 의도에 대해 얼마나 적절하고 관련된 답변을 제공했는지 평가하는 지표 (0~1 점수, 높을수록 좋음).
- **Helpfulness (유용성)**: 답변이 사용자에게 실질적인 도움이 되는 구체적인 정보를 담고 있는지 평가하는 지표 (0~1 점수, 높을수록 좋음).
- **Latency (지연 시간)**: 요청 전송 후 응답 완료까지 소요된 평균 시간.


## 2. 기능별 평가 및 선정 결과

### 실험 환경
>GPU: NVIDIA L4 (24GB)  
CUDA: 12.8  
평가 방식: LLM as a Judge (gpt-4o)


### 2.1 이력서 생성 (Resume Generation)
이력서 생성 기능은 사용자 경험에 직결되는 서류의 정확성(Correctness)과 무결성(Low Hallucination)이 가장 중요하다.

#### 평가 결과 (Evaluation Metrics)
| 모델 | Latency (Avg) | **Answer Correctness** | **Hallucination** | **Faithfulness** |
| :--- | :--- | :--- | :--- | :--- |
| **SKT A.X 4.0 Light-7B** | **1m 24s** | **0.9820 (1위)** | **0.0067** | 0.9667 |
| **OpenAI-GPT-OSS-20B** | 1m 0s | 0.9467 (2위) | 0.0100 | 0.9200 |
| **LGAI-EXAONE-3.5-7.8B** | 4m 15s | 0.9267 | 0.0800 | 0.9800 |
| **Qwen-Qwen3-14B-FP8** | 1m 39s | 0.7833 | 0.0200 | 0.9567 |


### 2.2 모의 면접 피드백 (Mock Interview Feedback)
면접 피드백 기능은 사용자의 답변에 대해 얼마나 **관련성(Relevance)** 있고 **도움이 되는(Helpfulness)** 조언을 제공하는지가 핵심이다.

#### 평가 결과 (Evaluation Metrics)
| 모델 | Latency | **Relevance** | **Helpfulness** | **Faithfulness** | **Hallucination** |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **LGAI-EXAONE-3.5-7.8B** | 4m 1s | **0.9900 (1위)** | **0.9350 (1위)** | 0.9350 | 0.0200 |
| **SKT A.X 4.0 Light-7B** | 2m 40s | 0.9000 | 0.9300 (2위) | 0.9050 | 0.0222 |
| **OpenAI-GPT-OSS-20B** | 2m 7s | 0.9550 | 0.9300 | 0.6550 | 0.2650 (높음) |
| **Qwen-Qwen3-14B-FP8** | 4m 16s | 0.9500 | 0.9150 | 0.6000 | 0.1500 |


#### 최종 선정 모델: SKT A.X 4.0 Light-7B
- **선정 근거**:
    1. **이력서 생성 최적**: Correctness 점수 **0.9820(1위)**, Hallucination **0.0067(최저)** 로 정확성과 신뢰성 모두 우수.
    2. **면접 피드백 준수**: Helpfulness **0.9300(2위)** 로 1위 모델과 동등 수준이며, Faithfulness **0.9050** 로 신뢰할 수 있는 피드백 제공.
    3. **단일 모델 운영 효율성**: 두 기능 모두에서 안정적인 성능을 보여 인프라 운영 및 유지보수 효율성 극대화.

---

## 3. 인프라 선정 근거 (Infrastructure Strategy)
본 프로젝트는 NVIDIA L40S (48GB)를 기반으로 운용하기로 결정했다. 이는 가상화된 GPU 환경(RunPod Serverless 등)에서의 비용 효율성과 실제 추론 성능을 종합적으로 고려한 결과이다.

### 3.1 RunPod Serverless 비용 분석 (Cost-Effectiveness)
A100 대비 L40S는 서버리스 과금 체계에서 명확한 가격 우위를 점하고 있다. (2026년 RunPod 기준)
- **L40S (48GB)**: 가용 서버 리소스 비용이 A100 대비 약 **38% 저렴**함 (초당 과금액 기준).
- **A100 (80GB)**: 높은 HBM 메모리 대역폭을 제공하나, 7B~20B 규모의 모델 추론 시에는 L40S 대비 초당 비용 부담이 큼.

### 3.2 추론 성능 비교 (Performance Analysis)
- **최신 아키텍처 (Ada Lovelace)**: L40S는 FP8 정밀도를 지원하여, 기존 Ampere 아키텍처(A100) 대비 동일 체급 LLM 추론 시 더 높은 처리량(Throughput)을 보여줌.
- **메모리 적합성**: **SKT A.X 4.0 Light-7B** 모델은 48GB VRAM 환경에서도 충분히 여유롭게 작동하며, KV Cache 활용 시에도 안정적인 Latency를 유지함.