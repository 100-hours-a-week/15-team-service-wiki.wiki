# 설계 6단계: 표준화된 도구 통합 및 외부 API 활용 설계

## 1. 외부 시스템 상호작용 시나리오

| 시나리오 | 외부 서비스 | 용도 |
|----------|------------|------|
| 이력서 생성 | GitHub API | 레포지토리 메타데이터, 코드, README 수집 |
| 면접 종합 피드백 | Tavily Search API | 기업 인재상, 채용 트렌드 검색 |
| 면접 개별 피드백 | Qdrant + Gemini Embedding | 기술 지식 RAG 검색 |
| 오디오 저장 | AWS S3 | 음성 파일 저장소 |
| 프롬프트 관리 | Langfuse | 프롬프트 버전 관리, LLM 호출 추적 |

---

## 2. 도구·서비스 통합 다이어그램

```mermaid
flowchart TB
    subgraph FastAPI["FastAPI 서버"]
        subgraph Domain["도메인 레이어"]
            Resume["이력서 생성/수정"]
            Feedback["면접 피드백"]
        end

        subgraph Infra["인프라 레이어"]
            GitHubTool["GitHub 클라이언트 REST"]
            TavilyTool["Tavily 클라이언트 REST"]
            QdrantTool["Qdrant 클라이언트 REST/gRPC"]
            S3Tool["S3 클라이언트 SDK"]
            LangfuseTool["Langfuse 클라이언트 SDK"]
        end
    end

    subgraph External["외부 서비스"]
        GitHub["GitHub API"]
        Tavily["Tavily Search API"]
        QdrantDB["Qdrant DB"]
        S3["AWS S3"]
        Langfuse["Langfuse Cloud"]
    end

    Resume --> GitHubTool
    Feedback --> TavilyTool
    Feedback --> QdrantTool

    GitHubTool -->|REST| GitHub
    TavilyTool -->|REST| Tavily
    QdrantTool -->|REST/gRPC| QdrantDB
    S3Tool -->|SDK| S3
    LangfuseTool -->|REST| Langfuse
```

---

## 3. 도구별 역할 및 통합 방식

### 3.1 GitHub API

| 항목 | 내용 |
|------|------|
| **역할** | 이력서 생성을 위한 레포지토리 분석 |
| **호출 목적** | README, 코드 파일, 의존성 파일, 커밋 메시지, PR 수집 |
| **통합 방식** | REST API 직접 호출, httpx AsyncClient |
| **인증** | 사용자별 OAuth 토큰 동적 처리 |

**성능**
- 응답 시간: 평균 200~500ms/요청
- Rate Limit: 인증 시 5,000 req/hour
- 최대 동시 요청: 15개, asyncio.Semaphore 제어

**제약 조건**
- 사용자별 GitHub OAuth 토큰 필요
- Private 레포지토리 접근 시 권한 확인 필요

### 3.2 Tavily Search API

| 항목 | 내용 |
|------|------|
| **역할** | 종합 피드백 생성 시 기업 인재상 검색 |
| **호출 목적** | 기업 인재상, 핵심가치, 채용 기준 검색 |
| **통합 방식** | REST API, AsyncTavilyClient |
| **사용 시점** | 면접 종료 시 종합 피드백 생성, company 필드가 있을 때만 |

**검색 설정**
- 검색 깊이: advanced
- 최대 결과: 5건
- 시간 범위: 최근 1년
- 제외 도메인: 개인 블로그, 학습 플랫폼, 소셜 미디어 등 25개

**성능**
- 응답 시간: 평균 300~800ms/요청
- 타임아웃: 10초

**Graceful Fallback**
- API 키 미설정 시: 빈 문자열 반환, 피드백 품질에 영향 없음
- 검색 실패 시: 빈 문자열 반환, 기업 정보 없이 일반 종합 피드백 생성

### 3.3 Qdrant Vector DB + Gemini Embedding

| 항목 | 내용 |
|------|------|
| **역할** | 기술 면접 개별 피드백에 지식 기반 근거 제공 |
| **호출 목적** | 질문과 관련된 기술 지식 문서 검색 |
| **통합 방식** | REST/gRPC |
| **사용 시점** | 기술 면접 개별 피드백 생성 시 |

**벡터 DB 설정**
- 컬렉션: tech_knowledge_base
- 벡터 차원: 1536
- 임베딩 모델: gemini-embedding-001
- 데이터 규모: 5,221 포인트
- 운영 모드: Server 또는 Embedded
- 검색 방식: Dense Only

**검색 설정**
- 초기 Top-K: 5, 재시도 Top-K: 7
- 점수 임계값: 0.65
- 포지션별 카테고리 필터링
- 임베딩 호출 타임아웃: 30초

### 3.4 AWS S3

| 항목 | 내용 |
|------|------|
| **역할** | 음성 파일 저장소 |
| **호출 목적** | 사용자 음성 답변 파일 다운로드 |
| **통합 방식** | aioboto3 AsyncClient |
| **사용 흐름** | 프론트엔드 → S3 업로드 → AI 서버에서 다운로드 → STT 처리 |

### 3.5 Langfuse

| 항목 | 내용 |
|------|------|
| **역할** | 프롬프트 관리 및 LLM 호출 추적 |
| **호출 목적** | 프롬프트 버전 관리, 비용 추적, 성능 모니터링 |
| **통합 방식** | Langfuse SDK |
| **Graceful Fallback** | 연결 실패 시 로컬 프롬프트 상수 사용 |

---

## 4. 통합 방법이 서비스에 미치는 영향

### 4.1 확장성

| 측면 | 설명 |
|------|------|
| **RAG 확장** | Qdrant 컬렉션에 카테고리 추가만으로 검색 범위 확장 |
| **검색 도구 교체** | Tavily 클라이언트 교체만으로 다른 검색 서비스 전환 가능 |

### 4.2 유지보수성

| 측면 | 설명 |
|------|------|
| **관심사 분리** | GitHub은 이력서, Qdrant+Tavily는 피드백, S3는 음성 저장으로 명확히 분리 |
| **장애 격리** | 외부 API 장애 시 해당 기능만 영향, 전체 서비스 정상 운영 |
| **디버깅 용이** | Langfuse 추적으로 LLM 호출 체인 전체 가시성 확보 |

### 4.3 에러 처리 및 Fallback 전략

| 서비스 | Fallback 전략 |
|--------|--------------|
| **GitHub API** | Rate Limit 도달 시 재시도 로직, Semaphore 15개 동시 제한 |
| **Tavily Search** | API 키 미설정 또는 검색 실패 시 빈 문자열 반환, 일반 피드백 생성 |
| **Qdrant** | Embedded 모드로 서버 없이 로컬 동작 가능, 검색 실패 시 빈 컨텍스트로 피드백 생성 |
| **Langfuse** | 연결 실패 시 로컬 프롬프트 상수 사용 |
