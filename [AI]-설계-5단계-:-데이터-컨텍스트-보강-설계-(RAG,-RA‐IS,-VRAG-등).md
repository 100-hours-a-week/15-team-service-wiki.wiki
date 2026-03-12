# 설계 5단계: 데이터/컨텍스트 보강 설계

## 1. 서비스별 RAG 도입 검토

### 1.1 텍스트/LLM 서비스 - 기술 면접 피드백에 RAG 도입

**RAG 적용 시나리오 검토 및 결과:**

| 시나리오 | 필요 데이터 | 검토 결과 |
|----------|------------|----------|
| 면접 질문 생성 시 유사 질문 검색 | 기술 면접 질문 DB | ❌ 사용자마다 프로젝트가 다르므로 유사 질문 검색이 어려움 |
| 기술 면접 피드백 시 지식 참조 | 기술 지식 DB | ✅ **도입 완료** - 피드백 근거의 정확성과 구체성 향상 |
| 기업 정보 검색 | 기업 인재상 DB | ❌ 실시간 웹 검색이 더 적합 |

**RAG 도입 영역: 기술 면접 개별 피드백**

| 항목 | 설명 |
|------|------|
| **벡터 DB** | Qdrant |
| **임베딩 모델** | Gemini Embedding gemini-embedding-001, 1536차원 |
| **컬렉션** | tech_knowledge_base |
| **데이터 규모** | 5,221 포인트 |
| **카테고리** | backend, frontend, mobile, database, devops, ai_ml, security, cs |
| **적용 범위** | 기술 면접 개별 피드백에서만 사용 |
| **검색 방식** | Dense Only - cosine similarity |

**포지션별 RAG 검색 카테고리:**

| 포지션 | 검색 카테고리 |
|--------|-------------|
| backend | backend, database, cs, security |
| frontend | frontend, cs |
| fullstack | frontend, backend, database, cs, security |
| mobile | mobile, frontend, cs |
| devops | devops, cs, security |
| ai | ai_ml, backend, database, cs |
| data | database, cs, ai_ml |
| security | security, cs, backend |

**RAG 검색 품질 관리:**

| 항목 | 값 |
|------|-----|
| 초기 검색 Top-K | 5 |
| 재시도 검색 Top-K | 7 |
| 점수 임계값 | 0.65 |
| 검색 품질 평가 | Gemini로 평가, 로깅 전용 |

### 1.2 음성 서비스 - Speech RAG 미도입

**미도입 이유:**

| 이유 | 설명 |
|------|------|
| **서비스 특성** | STT는 단순 변환이며 검색 기능이 불필요 |
| **문제 정의** | 기술 용어 인식률 저하가 핵심 문제 → 검색이 아닌 모델 개선 필요 |

**대안 전략:** LoRA 파인튜닝으로 기술 용어 인식률 향상

---

## 2. 서비스별 데이터 흐름도

### 2.1 이력서 생성 - 계획 + 생성 + 평가

```mermaid
flowchart LR
    subgraph Input["입력"]
        Repos["GitHub URL"]
        Position["희망 포지션"]
        Token["OAuth 토큰"]
    end

    subgraph Collect["데이터 수집"]
        Parse["README, 코드, 의존성, 커밋, PR 파싱"]
    end

    subgraph Pipeline["파이프라인"]
        Plan["프로젝트 계획 Gemini"]
        Generator["이력서 생성 vLLM"]
        Evaluator["품질 평가 Gemini"]
    end

    subgraph Validate["검증"]
        Schema["스키마 검증 Pydantic"]
    end

    Output["이력서 JSON"]

    Input --> Collect
    Collect --> Plan
    Plan --> Generator
    Generator --> Evaluator
    Evaluator -->|반려 시 재생성| Generator
    Evaluator -->|통과| Validate
    Validate --> Output
```

**구조 설명:**
- **데이터 수집**: Python 코드로 처리
- **프로젝트 계획**: Gemini가 포지션별 규칙 기반 전략 수립
- **이력서 생성**: vLLM이 계획 기반 생성
- **품질 평가**: Gemini Extended Thinking으로 검증
- **반려 제한**: 최대 2회 반려 후 강제 통과
- **검증**: Pydantic 스키마로 구조 검증

### 2.2 면접 질문 생성

```mermaid
flowchart LR
    subgraph Input["입력"]
        Resume["이력서 데이터"]
        Position["포지션"]
        Type["면접 유형"]
    end

    subgraph Workflow["LangGraph 워크플로우"]
        Generate["질문 생성 vLLM"]
        Validate["코드 검증"]
    end

    subgraph Store["인메모리 저장"]
        Context["질문 메타데이터 intent, category, dimension, related_project"]
    end

    Output["면접 질문 JSON questionId + text + AI 세션 ID"]

    Input --> Generate
    Generate --> Validate
    Validate -->|실패 시 재시도| Generate
    Validate -->|통과| Store
    Store --> Output
```

**외부 검색 미사용 이유:**
- 기술 면접 질문 패턴은 LLM이 이미 학습
- 이력서 데이터가 컨텍스트로 입력됨
- 코드 레벨 검증으로 품질 보장

### 2.3 면접 채팅

```mermaid
flowchart LR
    subgraph Input["입력"]
        Session["AI 세션 ID"]
        QID["질문 ID"]
        Answer["사용자 답변"]
    end

    subgraph Workflow["LangGraph interrupt 워크플로우"]
        Respond["응답 생성 vLLM"]
        Wait["사용자 대기 interrupt"]
    end

    subgraph Output["출력"]
        Message["리액션"]
        FollowUp["꼬리질문"]
        Turn["턴 번호"]
    end

    Input --> Respond
    Respond --> Output
    Output -->|다음 턴| Wait
    Wait -->|사용자 답변| Respond
```

**상태 관리:** LangGraph SQLite AsyncSaver checkpointer가 질문별 대화 이력을 영속화

### 2.4 면접 피드백

```mermaid
flowchart LR
    subgraph Input["입력"]
        QnA["질문-답변 쌍 목록"]
        Type2["면접 유형"]
        Position2["포지션"]
        Company["기업명"]
    end

    subgraph Parallel["병렬 실행"]
        subgraph Individual["개별 피드백 × N"]
            RAG["Qdrant RAG 기술면접만"]
            FeedbackGen["피드백 생성 vLLM"]
        end
        TavilySearch["Tavily 기업 검색 기업명 있을 때만"]
    end

    subgraph Overall["종합 피드백"]
        OverallGen["종합 피드백 생성 vLLM"]
    end

    subgraph Output["출력"]
        Feedbacks["질문별 피드백"]
        OverallFB["종합 피드백"]
    end

    Input --> Parallel
    RAG --> FeedbackGen
    Parallel --> Overall
    Overall --> Output
```

**RAG 활용:** 기술 면접 피드백에서만 Qdrant 검색으로 기술 지식 참조
**기업 맞춤:** company가 있으면 Tavily로 인재상 검색하여 종합 피드백에 반영

---

## 3. 데이터/지식 소스

### 3.1 LLM 서비스 데이터 소스

| 서비스 | 데이터 소스 | 선택 이유 |
|--------|------------|----------|
| 이력서 생성 | GitHub API | 사용자 고유 데이터, 실시간 수집 |
| 면접 질문 생성 | 이력서 데이터 | LLM 내재 지식 + 이력서 컨텍스트로 충분 |
| 면접 채팅 | 대화 이력 + 질문 컨텍스트 | checkpointer로 상태 관리 |
| 면접 개별 피드백 | Qdrant RAG + 사용자 답변 | 기술 지식 기반 근거 제공 |
| 면접 종합 피드백 | 개별 피드백 + Tavily 검색 | 기업 인재상 맞춤 평가 |

### 3.2 RAG 데이터 소스

| 항목 | 내용 |
|------|------|
| **벡터 DB** | Qdrant tech_knowledge_base |
| **데이터 규모** | 5,221 포인트 |
| **카테고리** | 8개: backend, frontend, mobile, database, devops, ai_ml, security, cs |
| **임베딩** | Gemini Embedding gemini-embedding-001 |
| **검색 방식** | Dense Only - 포지션별 카테고리 필터 + 코사인 유사도 |

### 3.3 STT 파인튜닝 데이터 소스

| 항목 | 내용 |
|------|------|
| **데이터셋** | AI Hub "전문 분야 심층 인터뷰" |
| **선택 이유** | 기술 면접과 유사한 도메인, 전문 용어 포함 |
| **목적** | 기술 용어 한국어 인식률 향상 |

### 3.4 세션 및 상태 관리

| 항목 | 내용 |
|------|------|
| **질문 컨텍스트** | 인메모리 저장소, TTL 3600초, 60초 주기 정리 |
| **세션 메타데이터** | 인메모리 저장소, 이력서 JSON + 포지션 + 면접유형 |
| **채팅 대화 이력** | SQLite AsyncSaver, 질문별 thread_id |
| **스킵 카운트** | 인메모리 저장소, 질문별 성의없는 답변 횟수 추적 |
