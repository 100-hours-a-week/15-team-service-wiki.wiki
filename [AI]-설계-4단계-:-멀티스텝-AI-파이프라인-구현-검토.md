# 설계 4단계: 멀티스텝 AI/파이프라인 구현 검토

## 1. 멀티스텝 체인/파이프라인 다이어그램 및 역할 설명

### 1-1. 이력서 생성 파이프라인

초기 품질 확보를 위해 **생성 + 평가 2개 에이전트 구조**를 채택했습니다.
데이터 수집은 Python 코드로 처리하고, 평가 Agent가 반려 시 피드백과 함께 재생성을 요청합니다. (최대 2회 반려)

* **데이터 수집 (Python):** GitHub API를 통해 README, 코드, 의존성 파일을 수집합니다.
* **이력서 생성 Agent:** 수집된 데이터를 바탕으로 이력서를 생성합니다.
* **평가 Agent:** 생성된 이력서의 품질을 평가하고, 부족하면 피드백과 함께 재생성을 요청합니다.
* **스키마 검증 (Pydantic):** 최종 이력서가 JSON 스키마에 맞는지 검증합니다.

```mermaid
flowchart TD
    Input["입력: 레포지토리 URL, 포지션, OAuth 토큰"]
    
    subgraph Collect ["데이터 수집 (Python)"]
        direction TB
        README["README 파싱"]
        Code["코드 분석 (import문)"]
        Deps["의존성 파일 파싱"]
    end
    
    Generator["이력서 생성 Agent"]
    Evaluator["평가 Agent"]
    Check{"통과?"}
    Retry{"반려 횟수 < 2?"}
    Validate["스키마 검증 (Pydantic)"]
    Output["출력: 이력서 JSON"]

    Input --> Collect
    Collect --> Generator
    Generator --> Evaluator
    Evaluator --> Check
    Check -->|Yes| Validate
    Check -->|No| Retry
    Retry -->|Yes| Generator
    Retry -->|No| Validate
    Validate --> Output
```

**LLM 호출 횟수:**
| 시나리오 | 호출 횟수 |
|----------|:--------:|
| 1회 통과 | 2회 |
| 1회 반려 후 통과 | 4회 |
| 2회 반려 후 강제 통과 | 6회 (최대) |

---

### 1-2. 이력서 수정 파이프라인

기존 이력서와 수정 요청을 자연어로 입력받아 처리하는 단순 구조입니다.

* **이력서 수정 (LLM):** 기존 이력서 문맥을 파악하여 요청사항만 반영합니다.
* **스키마 검증 (Pydantic):** 최종 출력이 시스템 포맷에 맞는지 검증합니다.

```mermaid
flowchart TD
    Input2["입력: 기존 이력서, 수정 내용"]
    LLM2["이력서 수정 (LLM 1회)"]
    Validate2["스키마 검증 (Pydantic)"]
    Output2["출력: 수정된 이력서"]

    Input2 --> LLM2
    LLM2 --> Validate2
    Validate2 --> Output2
```

---

### 1-3. 면접 질문 생성 파이프라인

Agent가 Tool Calling으로 웹 검색을 조건부 실행하는 파이프라인입니다.

* **질문 생성 Agent:** 이력서와 포지션을 분석하여 면접 질문을 생성합니다.
* **웹 검색 Tool (MCP):** 기업명이 있을 경우 Agent가 Brave Search를 호출하여 인재상, 채용 트렌드를 검색합니다.

```mermaid
flowchart TD
    Input3["입력: 이력서, 포지션, 면접유형, 기업(선택)"]
    
    subgraph Agent3 ["질문 생성 Agent"]
        CompanyCheck{"기업 정보 있음?"}
        Search["웹 검색 Tool (Brave MCP)"]
        Generate["질문 생성"]
    end
    
    Output3["출력: 면접 질문 JSON"]

    Input3 --> Agent3
    CompanyCheck -->|Yes| Search --> Generate
    CompanyCheck -->|No| Generate
    Generate --> Output3
```

---

### 1-4. 음성 인식 파이프라인

음성 데이터를 텍스트로 변환하는 전처리 성격의 파이프라인입니다.

* **전처리:** 노이즈 제거 및 무음 구간 제거를 통해 오디오 품질을 확보합니다.
* **음성 인식:** Faster-Whisper로 음성을 텍스트로 변환합니다.

```mermaid
flowchart TD
    InputSTT["입력: 음성 파일 (webm)"]
    Preprocess["전처리 (노이즈/무음 제거)"]
    STT["음성 인식 (Faster-Whisper)"]
    OutputSTT["출력: 텍스트"]

    InputSTT --> Preprocess
    Preprocess --> STT
    STT --> OutputSTT
```

---

### 1-5. 면접 결과 분석 파이프라인

질문과 사용자 답변을 분석하여 피드백을 생성하는 파이프라인입니다.

* **피드백 생성 Agent:** QnA 데이터를 바탕으로 모범 답변과 피드백을 생성합니다. (LLM 내재 지식 활용)

```mermaid
flowchart TD
    InputEval["입력: QnA 목록, 면접유형, 포지션"]
    Agent5["피드백 생성 Agent (LLM 1회)"]
    OutputEval["출력: 종합 피드백, 질문별 모범답변"]

    InputEval --> Agent5
    Agent5 --> OutputEval
```

---

## 2. 사용 모델 및 도구 목록

### 2-1. 프레임워크

| 항목 | 명칭 | 선정 이유 및 기대 효과 |
|------|------|------------------------|
| 워크플로우 관리 | LangGraph | 이력서 생성의 생성 → 평가 → 재생성 루프 관리에 필수적입니다. 상태 기반 워크플로우로 반려 횟수 추적 및 조건부 분기를 구현합니다. |
| 에이전트 프레임워크 | LangChain | 다양한 모델 및 도구와의 연동성을 보장하며, Tool Calling을 통해 구조화된 출력 생성이 용이합니다. |
| LLM 모니터링 | LangFuse | LLM 호출 추적, 비용 분석, 품질 평가에 활용합니다. 모델 테스트 시 성능 비교 및 프롬프트 최적화에 사용합니다. |

### 2-2. 모델

| 모델 | 용도 | 선택 이유 | 기대 효과 |
|------|------|----------|----------|
| SKT A.X 4.0 Light-7B | LLM 추론 | 한국어 특화 모델로 이력서, 면접 등 한국어 문맥 이해에 최적화 | 단일 모델로 모든 기능 처리 가능하여 인프라 운영 효율성 극대화 |
| Faster-Whisper (large-v3) | 음성 인식 | CTranslate2 기반 최적화로 빠른 추론 속도와 낮은 메모리 사용량. 한국어 음성 인식 정확도 우수 | GPU 리소스 절약 및 실시간에 가까운 STT 처리 가능 |

### 2-3. 외부 도구

| 도구 | 용도 | 선택 이유 | 기대 효과 |
|------|------|----------|----------|
| GitHub API | 레포지토리 분석 | 메타데이터, 코드, 의존성 파일 접근 가능 | README 없이도 코드 분석 기반 이력서 생성 |
| Brave Search (MCP) | 웹 검색 | 표준 프로토콜 지원, 무료 티어 제공 | 기업 인재상, 면접 정보 검색으로 맞춤형 질문 생성 |

---

## 3. 멀티스텝 구조 도입의 이점과 서비스 요구 관련성

### 3-1. 이력서 생성 - 생성 + 평가 에이전트
대부분의 취준생 GitHub 레포지토리는 README 문서화가 부실합니다. Python 코드로 README, 코드, 의존성 파일을 수집하고, 생성 Agent가 이를 종합하여 이력서를 생성합니다. 평가 Agent가 품질을 검증하여 초기 품질을 확보하며, 반려 횟수를 최대 2회로 제한하여 GPU 비용을 예측 가능하게 관리합니다.

### 3-2. 이력서 수정 - 단순 LLM 호출
이미 생성된 이력서에 수정 요청만 반영하면 되므로 단순 LLM 호출로 충분합니다.

### 3-3. 면접 질문 생성 - 조건부 웹 검색
기업명 입력 여부에 따라 웹 검색(Brave MCP)을 조건부 실행합니다. 기업 정보가 있으면 인재상과 채용 트렌드를 검색하여 맞춤형 질문을 생성합니다.

### 3-4. 음성 인식 - 순차 파이프라인
전처리 단계에서 무음 구간을 필터링하면 음성 인식 모델의 처리 효율이 높아지고 환각 현상이 방지됩니다.

### 3-5. 면접 결과 분석 - 단일 에이전트
QnA 데이터를 입력받아 LLM 내재 지식을 활용하여 모범 답변과 피드백을 생성합니다. 기술 개념(Spring, JPA 등)은 LLM 학습 데이터로 충분하므로 외부 검색 없이 처리합니다.