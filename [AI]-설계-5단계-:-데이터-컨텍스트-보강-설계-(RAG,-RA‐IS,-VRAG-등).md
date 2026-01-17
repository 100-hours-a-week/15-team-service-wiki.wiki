# 설계 5단계: 데이터/컨텍스트 보강 설계

## 1. 서비스별 RAG 도입 검토

### 1.1 텍스트/LLM 서비스 - RAG 미도입

**검토한 RAG 적용 시나리오:**

| 시나리오 | 필요 데이터 | 검토 결과 |
|----------|------------|----------|
| 면접 질문 생성 시 유사 질문 검색 | 기술 면접 질문 DB | ❌ 고품질 데이터 확보 어려움 |
| 피드백 생성 시 모범 답변 참조 | 모범 답변 DB | ⚠️ 임베딩 모델 + 벡터 DB 구축 비용 대비 효과 불명확 |
| 기업 정보 검색 | 기업 정보 DB | ❌ 실시간 웹 검색이 더 적합 |
    
**미도입 이유:**

| 이유 | 설명 |
|------|------|
| **서비스 특성** | 이력서 생성은 사용자 GitHub 데이터 분석이 핵심, 외부 지식 검색 불필요 |
| **데이터 확보 어려움** | 고품질 면접 Q&A 데이터셋 확보 어려움 (저작권, 개인정보) |
| **실시간성 요구** | 기업 인재상/채용 트렌드는 수시 변경 → 벡터 DB보다 웹 검색 적합 |
| **LLM 내재 지식 충분** | 기술 면접 질문 패턴, 기술 개념(Spring, JPA 등)은 LLM 학습 데이터로 충분 |

**대안 전략:** 웹 검색 (Brave MCP) + 프롬프트 컨텍스트 증강

### 1.2 음성 서비스 - Speech RAG 미도입

**Speech RAG 개념:**
- 음성과 텍스트를 동일 임베딩 공간에 매핑
- 음성 쿼리로 관련 정보 직접 검색

**미도입 이유:**

| 이유 | 설명 |
|------|------|
| **서비스 특성** | STT는 단순 변환 (음성 → 텍스트), 검색 기능 불필요 |
| **문제 정의** | 기술 용어 인식률 저하가 핵심 문제 → 검색이 아닌 모델 개선 필요 |

**대안 전략:** LoRA 파인튜닝으로 기술 용어 인식률 향상

---

## 2. 서비스별 데이터 흐름도

### 2.1 이력서 생성 (v1) - 생성 + 평가 에이전트

```mermaid
flowchart LR
    subgraph Input["입력"]
        Repos["GitHub URL"]
        Position["희망 포지션"]
        Token["OAuth 토큰"]
    end

    subgraph Collect["데이터 수집 (Python)"]
        Parse["README, 코드, 의존성 파싱"]
    end

    subgraph Agents["에이전트"]
        Generator["이력서 생성 Agent"]
        Evaluator["평가 Agent"]
    end

    subgraph Validate["검증 (Pydantic)"]
        Schema["스키마 검증"]
    end

    Output["이력서 JSON"]

    Input --> Collect
    Collect --> Generator
    Generator --> Evaluator
    Evaluator -->|반려 시 재생성| Generator
    Evaluator -->|통과| Validate
    Validate --> Output
```

**구조 설명:**
- **데이터 수집**: Python 코드로 처리 (LLM 불필요)
- **이력서 생성**: 생성 Agent + 평가 Agent (LLM 2~6회 호출)
- **반려 제한**: 최대 2회 반려 후 강제 통과
- **검증**: Pydantic 스키마로 구조 검증 (LLM 불필요)

### 2.2 면접 질문 생성 (v2)

```mermaid
flowchart LR
    subgraph Input["입력"]
        Resume["이력서 데이터"]
        Position["포지션"]
        Company["기업명 (선택)"]
        Type["면접 유형"]
    end

    subgraph Search["웹 검색 (MCP)"]
        Brave["Brave Search"]
    end

    subgraph Agent["질문 생성 Agent"]
        LLM["LLM 호출 (1회)"]
    end

    Output["면접 질문 JSON"]

    Input --> Search
    Search --> Agent
    Agent --> Output
```

**조건부 검색**: 기업명이 있을 때만 웹 검색 실행

**RAG 없이 가능한 이유:**
- 기술 면접 질문 패턴은 LLM이 이미 학습
- 이력서 데이터가 컨텍스트로 입력됨
- 기업 특화 정보는 웹 검색으로 실시간 보완

### 2.3 면접 결과 분석 (v2)

```mermaid
flowchart LR
    subgraph Input["입력"]
        QnA["질문 + 사용자 답변"]
        Type["면접 유형"]
        Position["포지션"]
    end

    subgraph Agent["피드백 생성 Agent"]
        LLM["LLM 호출 (1회)"]
    end

    subgraph Output["출력"]
        Feedback["종합 피드백"]
        ModelAnswer["질문별 모범 답변"]
    end

    Input --> Agent
    Agent --> Output
```

**외부 검색 불필요**: 기술 개념(Spring, JPA 등)은 LLM 내재 지식으로 충분

---

## 3. 데이터/지식 소스

### 3.1 LLM 서비스 데이터 소스

| 서비스 | 데이터 소스 | 선택 이유 |
|--------|------------|----------|
| 이력서 생성 | GitHub API | 사용자 고유 데이터, 실시간 수집 |
| 면접 질문 생성 | 이력서 + Brave Search | 기업 정보는 실시간성 중요 |
| 면접 결과 분석 | API 입력 (QnA) | 사용자 답변 기반 분석 |

### 3.2 STT 파인튜닝 데이터 소스

| 항목 | 내용 |
|------|------|
| **데이터셋** | AI Hub "전문 분야 심층 인터뷰" |
| **선택 이유** | 기술 면접과 유사한 도메인, 전문 용어 포함 |
| **목적** | 기술 용어 한국어 인식률 향상 |

---

## 4. STT 정확도 향상 전략: LoRA 파인튜닝

### 4.1 파인튜닝 필요성

| 문제 | 예시 |
|------|------|
| 기술 용어 오인식 | "쿠버네티스" → "구버네티스" |
| 영어-한국어 혼용 | "JPA" → "제이피에이" |
| 약어 인식 실패 | "CI/CD" → "씨아이씨디" |

### 4.2 파인튜닝 계획

| 항목 | 내용 |
|------|------|
| **Base 모델** | Faster-Whisper large-v3 |
| **기법** | LoRA (Low-Rank Adaptation) |
| **학습 데이터** | AI Hub 전문 분야 심층 인터뷰 |
| **목표** | 기술 용어 WER 90%+ 정확도 |

### 4.3 예상 효과

| 지표 | Before | After (목표) |
|------|:------:|:-----------:|
| 전체 WER | 15~20% | < 10% |
| 기술 용어 정확도 | 70% | 90%+ |
