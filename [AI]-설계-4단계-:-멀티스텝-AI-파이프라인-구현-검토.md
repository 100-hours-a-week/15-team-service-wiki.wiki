# 설계 4단계: 멀티스텝 AI/파이프라인 구현 검토

## 1. 멀티스텝 체인/파이프라인 다이어그램 및 역할 설명

### 1-1. 이력서 생성 파이프라인

초기 품질 확보를 위해 **계획 + 생성 + 평가 3단계 구조**를 채택했습니다.

* **데이터 수집:** GitHub API를 통해 README, 코드, 의존성 파일, 커밋 메시지, PR을 수집합니다
* **프로젝트 계획:** 포지션별 규칙에 따라 프로젝트별 이력서 작성 전략을 수립합니다
* **이력서 생성:** 계획을 바탕으로 이력서를 생성합니다
* **품질 평가:** 생성된 이력서의 품질을 평가하고, 부족하면 피드백과 함께 재생성을 요청합니다
* **스키마 검증:** Pydantic으로 최종 이력서가 JSON 스키마에 맞는지 검증합니다

```mermaid
flowchart TD
    Input["입력: 레포지토리 URL, 포지션, OAuth 토큰"]

    subgraph Collect ["데이터 수집"]
        direction TB
        README["README 파싱"]
        Code["코드 분석"]
        Deps["의존성 파일 파싱"]
        Commits["커밋 메시지 수집"]
        PRs["PR 수집"]
    end

    Planner["프로젝트 계획"]
    Generator["이력서 생성"]
    Evaluator["품질 평가"]
    Check{"통과?"}
    Retry{"반려 횟수 < 2?"}
    Validate["스키마 검증 Pydantic"]
    Output["출력: 이력서 JSON"]

    Input --> Collect
    Collect --> Planner
    Planner --> Generator
    Generator --> Evaluator
    Evaluator --> Check
    Check -->|Yes| Validate
    Check -->|No| Retry
    Retry -->|Yes| Generator
    Retry -->|No| Validate
    Validate --> Output
```

**LLM 호출 횟수:**
| 시나리오 | 호출 횟수 | 모델 |
|----------|:--------:|------|
| Plan | 1회 | Gemini |
| 1회 통과 | 1 + 1 = 2회 | vLLM + Gemini |
| 1회 반려 후 통과 | 1 + 2 + 2 = 5회 | Gemini + vLLM×2 + Gemini×2 |
| 2회 반려 후 강제 통과 | 1 + 3 + 3 = 7회 | 최대 |

---

### 1-2. 이력서 수정 파이프라인

기존 이력서와 수정 요청을 입력받아 분류, 계획, 수정, 평가를 거치는 비동기 파이프라인입니다.

* **수정 분류:** Gemini가 수정 요청의 유형과 범위를 분류합니다
* **범위 판정:** out_of_scope 요청은 거절 사유와 함께 즉시 종료합니다
* **수정 계획:** Gemini가 범위 내 요청에 대한 수정 전략을 수립합니다
* **이력서 수정:** vLLM이 계획에 따라 이력서를 수정합니다
* **평가:** Gemini가 수정 결과를 검증하며, 반려 시 최대 1회 재시도합니다

```mermaid
flowchart TD
    Input2["입력: 기존 이력서, 수정 내용"]
    Classify["수정 종류 분류 Gemini"]
    Decision{"범위 내 요청?"}
    Reject["거절 응답 반환"]
    Plan["수정 계획 Gemini"]
    Edit["이력서 수정 vLLM"]
    Evaluate["평가 Gemini"]
    Retry{"재시도?"}
    Validate2["스키마 검증 Pydantic"]
    Output2["출력: 수정된 이력서"]
    END2["종료"]

    Input2 --> Classify
    Classify --> Decision
    Decision -->|out_of_scope| Reject
    Decision -->|범위 내| Plan
    Reject --> END2
    Plan --> Edit
    Edit --> Evaluate
    Evaluate --> Retry
    Retry -->|반려, 최대 1회| Edit
    Retry -->|통과| Validate2
    Validate2 --> Output2
```

---

### 1-3. 면접 질문 생성 파이프라인

LangGraph 워크플로우로 질문을 생성하고, 코드 레벨 검증으로 품질을 보장하는 파이프라인입니다.

* **질문 생성:** 이력서와 포지션을 분석하여 면접 질문을 생성합니다
* **코드 검증:** dimension 커버리지, category 중복, 유효성을 코드로 검증합니다
* **재시도:** 검증 실패 시 피드백과 함께 1회 재생성합니다

```mermaid
flowchart TD
    Input3["입력: 이력서, 포지션, 면접유형"]

    Generate["질문 생성 vLLM"]
    Validate["코드 레벨 검증"]
    Check3{"통과?"}
    Retry3{"재시도 횟수 < 1?"}
    SaveContext["인메모리 저장소 질문 메타데이터 보관"]
    Output3["출력: 면접 질문 JSON + AI 세션 ID"]

    Input3 --> Generate
    Generate --> Validate
    Validate --> Check3
    Check3 -->|Yes| SaveContext
    Check3 -->|No| Retry3
    Retry3 -->|Yes| Generate
    Retry3 -->|No| SaveContext
    SaveContext --> Output3
```

**검증 항목:**
| 면접 유형 | 검증 내용 |
|----------|----------|
| 기술면접 | category 중복 없음, 포지션 허용 카테고리 내 존재 |
| 인성면접 | 필수 dimension 4개 커버리지: 협업, 갈등해결, 성장마인드, 실패경험 |

**인성면접 dimension 목록:**
| dimension | 설명 |
|-----------|------|
| 협업 | 팀워크와 협력 경험 |
| 갈등해결 | 의견 충돌 및 갈등 해결 경험 |
| 성장마인드 | 학습과 성장 과정 |
| 실패경험 | 실패에서 배운 교훈 |
| 우선순위 | 업무 우선순위 판단 |
| 사용자관점 | 사용자 중심 사고 |
| 자기소개 | 자기 PR |
| 장단점 | 강점과 약점 분석 |
| 기타 | 그 외 인성 질문 |

**질문 수 결정:**
- 고정값이 아닌 min/max 범위를 LLM에 제공
- LLM이 이력서 내용의 풍부함에 따라 적절한 질문 수를 결정
- 포지션별 기술 카테고리 수에 따라 최대 질문 수 제한

**질문 메타데이터 저장:**
- API 응답에는 questionId와 text만 포함
- intent, related_project, dimension, category는 인메모리 저장소에 보관
- 채팅 시 질문별 컨텍스트 조회, 피드백 생성 시 활용

---

### 1-4. 면접 채팅 파이프라인

LangGraph의 interrupt 메커니즘을 활용한 멀티턴 대화 파이프라인입니다.

* **응답 생성:** vLLM이 사용자 답변에 대해 리액션과 꼬리질문을 생성합니다
* **사용자 대기:** interrupt로 워크플로우를 일시 중단하고 사용자 입력을 기다립니다
* **상태 유지:** LangGraph SQLite checkpointer가 대화 이력을 관리합니다

```mermaid
flowchart TD
    Input4["입력: AI 세션 ID, 질문 ID, 사용자 답변"]
    Respond["응답 생성 vLLM"]
    HasFollowUp{"꼬리질문 필요?"}
    Wait["사용자 대기 interrupt"]
    CheckTurn{"최대 턴?"}
    Output4["출력: 리액션 + 꼬리질문 + 턴 번호"]

    Input4 --> Respond
    Respond --> HasFollowUp
    HasFollowUp -->|Yes| Output4
    HasFollowUp -->|No| Output4
    Output4 -->|다음 턴| Wait
    Wait -->|사용자 답변| CheckTurn
    CheckTurn -->|No| Respond
    CheckTurn -->|Yes| Output4
```

**꼬리질문 로직:**
| 상황 | 동작 |
|------|------|
| 답변이 충분히 깊음 | 리액션만 반환, 꼬리질문 없음 |
| 답변이 부족함 | 리액션 + 꼬리질문 제공 |
| "모르겠습니다" 첫 번째 | 힌트와 함께 재시도 유도 |
| "모르겠습니다" 두 번째 | 다음 질문으로 이동 |

**턴 수 제한:**
| 설정 | 값 |
|------|-----|
| 최대 채팅 턴 수 | 10 |
| 최대 꼬리질문 턴 수 | 4 |

**상태 영속화:**
- SQLite AsyncSaver로 checkpointer 구현
- 질문별 고유 thread_id: `chat-{session_id}-{question_id}`
- checkpointer 미사용 시 단일 LLM 호출로 fallback

---

### 1-5. 음성 인식 파이프라인

음성 데이터를 텍스트로 변환하는 전처리 성격의 파이프라인입니다.

* **전처리:** 노이즈 제거 및 무음 구간 제거를 통해 오디오 품질을 확보합니다
* **음성 인식:** ASR 모델로 음성을 텍스트로 변환합니다

```mermaid
flowchart TD
    InputSTT["입력: S3 음성 파일 키"]
    Download["S3 다운로드"]
    Preprocess["전처리 노이즈/무음 제거"]
    STT["음성 텍스트 변환"]
    OutputSTT["출력: 텍스트"]

    InputSTT --> Download
    Download --> Preprocess
    Preprocess --> STT
    STT --> OutputSTT
```

---

### 1-6. 면접 피드백 파이프라인

질문과 사용자 답변을 분석하여 개별 피드백과 종합 피드백을 생성하는 파이프라인입니다. 개별 피드백은 RAG 기반으로 기술 지식을 참조하고, 종합 피드백은 Tavily 기업 검색 결과를 활용합니다.

#### 개별 피드백

```mermaid
flowchart TD
    InputFB["입력: 질문, 답변, 포지션, 면접유형"]
    IsTech{"기술면접?"}
    Retrieve["Qdrant 검색 질문 + 출제의도"]

    subgraph Parallel ["병렬 실행"]
        Evaluate["검색 품질 평가"]
        Generate["피드백 생성"]
    end

    OutputFB["출력: 점수, 강점, 개선사항, 모범답변"]

    InputFB --> IsTech
    IsTech -->|Yes| Retrieve
    IsTech -->|No| Generate
    Retrieve --> Parallel
    Evaluate --> OutputFB
    Generate --> OutputFB
```

#### 종합 피드백

```mermaid
flowchart TD
    subgraph ParallelExec ["병렬 실행"]
        Individual["개별 피드백 × N 최대 10개 동시"]
        TavilySearch["Tavily 기업 검색 기업명 있을 때만"]
    end

    Merge["결과 취합"]
    Overall["종합 피드백 생성"]
    OutputOF["출력: 종합점수, 요약, 핵심강점, 핵심개선사항"]

    ParallelExec --> Merge
    Merge --> Overall
    Overall --> OutputOF
```

**LLM 호출 횟수:**
| 구분 | 기술면접 | 인성면접 |
|------|:------:|:------:|
| 개별 피드백 당 | 2회: vLLM 생성 + Gemini 평가 | 1회: vLLM 생성 |
| 종합 피드백 | 1회: vLLM | 1회: vLLM |
| 질문 5개 총합 | 11회 | 6회 |

---

## 2. 사용 모델 및 도구 목록

### 2-1. 프레임워크

| 항목 | 명칭 | 선정 이유 및 기대 효과 |
|------|------|------------------------|
| 워크플로우 관리 | LangGraph | 이력서 생성의 계획→생성→평가 루프, 면접 채팅의 interrupt 기반 멀티턴, 피드백의 RAG 조건부 분기를 상태 기반 워크플로우로 구현 |
| 에이전트 프레임워크 | LangChain | 다양한 모델 및 도구와의 연동성을 보장하며, 구조화된 JSON 출력 생성이 용이 |
| LLM 모니터링 | Langfuse | LLM 호출 추적, 비용 분석, 프롬프트 버전 관리에 활용 |
| 벡터 DB | Qdrant | 기술 지식 RAG 검색, 포지션별 카테고리 필터링 지원 |

### 2-2. 모델

| 모델 | 용도 | 선택 이유 | 기대 효과 |
|------|------|----------|----------|
| vLLM 호스팅 LLM | 콘텐츠 생성 | OpenAI 호환 API로 모델 교체 용이, 빠른 추론 속도 | 이력서 생성, 질문 생성, 채팅, 피드백 등 모든 생성 작업 통합 |
| Google Gemini | 평가/분석 | Extended Thinking으로 깊은 분석 가능, 우수한 평가 품질 | 이력서 품질 평가, 검색 품질 평가, 수정 분류/계획 |
| Gemini Embedding | 벡터 변환 | 1536차원, 한국어 기술 문서에 우수한 임베딩 품질 | RAG 검색 정확도 향상 |
| Qwen3-ASR-1.7B | 음성 인식 | 1.7B 경량 모델로 낮은 GPU 사용량, 다국어 음성 인식 지원, End-to-End 아키텍처로 별도 언어 모델 불필요 | GPU 리소스 절약 및 실시간에 가까운 STT 처리 가능 |

### 2-3. 외부 도구

| 도구 | 용도 | 선택 이유 | 기대 효과 |
|------|------|----------|----------|
| GitHub API | 레포지토리 분석 | 메타데이터, 코드, 의존성 파일 접근 가능 | README 없이도 코드 분석 기반 이력서 생성 |
| Tavily Search API | 기업 정보 검색 | LLM 최적화 응답, 실시간 웹 검색 | 종합 피드백에 기업 인재상 맞춤 평가 반영 |
| Qdrant | 기술 지식 검색 | 벡터 검색 + 필터링 지원, 임베디드 모드 가능 | 개별 피드백에 기술 지식 기반 근거 제공 |

---

## 3. 멀티스텝 구조 도입의 이점과 서비스 요구 관련성

### 3-1. 이력서 생성 - 계획 + 생성 + 평가
대부분의 취준생 GitHub 레포지토리는 README 문서화가 부실합니다. Python 코드로 README, 코드, 의존성 파일, 커밋 메시지, PR을 수집하고, Gemini가 포지션별 전략을 계획한 뒤 vLLM이 생성합니다. Gemini가 품질을 검증하여 초기 품질을 확보하며, 반려 횟수를 최대 2회로 제한합니다.

### 3-2. 이력서 수정 - 분류 + 계획 + 수정 + 평가
수정 요청의 종류가 다양하므로 Gemini가 먼저 분류하고 계획을 세운 뒤 vLLM이 수정합니다. 비동기 콜백으로 처리하여 사용자 경험을 유지합니다.

### 3-3. 면접 질문 생성 - 생성 + 코드 검증 + 재시도
질문 수를 min/max 범위로 LLM에 위임하고, 코드 레벨 검증으로 dimension 커버리지와 category 유효성을 보장합니다. 검증 실패 시 구체적인 피드백과 함께 1회 재시도합니다. 질문 메타데이터는 인메모리 저장소에 보관하여 후속 채팅과 피드백에서 활용합니다.

### 3-4. 면접 채팅 - interrupt 기반 멀티턴
LangGraph의 interrupt 메커니즘으로 질문별 멀티턴 대화를 구현합니다. SQLite checkpointer로 대화 이력을 영속화하고, 답변 깊이에 따라 꼬리질문을 제공합니다. 성의없는 답변에는 한 번 더 기회를 주고, 최대 4회까지 꼬리질문을 허용합니다.

### 3-5. 음성 인식 - 순차 파이프라인
전처리 단계에서 무음 구간을 필터링하면 음성 인식 모델의 처리 효율이 높아지고 환각 현상이 방지됩니다.

### 3-6. 면접 피드백 - RAG + 병렬 처리 + 기업 검색
기술 면접 피드백에 Qdrant RAG를 활용하여 기술 지식 기반 근거를 제공합니다. 개별 피드백은 최대 10개까지 병렬 처리하고, Tavily 기업 검색도 병렬로 실행하여 응답 시간을 최소화합니다.
