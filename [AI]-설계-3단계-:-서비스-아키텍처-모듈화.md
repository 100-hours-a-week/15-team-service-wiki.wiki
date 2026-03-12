# 설계 3단계: 서비스 아키텍처 모듈화

## 1. 서비스 아키텍처 다이어그램

```mermaid
flowchart LR
    subgraph External ["외부 서비스"]
        GitHub["GitHub API"]
        Tavily["Tavily Search API"]
        S3["AWS S3"]
        WhisperSTT["Whisper STT 서버"]
    end

    subgraph LLM_Servers ["LLM 추론"]
        vLLM["vLLM 서버"]
        Gemini["Google Gemini API"]
    end

    subgraph VectorDB ["벡터 DB"]
        Qdrant["Qdrant"]
    end

    Backend["백엔드 서버"]

    subgraph AI ["AI 서버"]
        subgraph Domain ["도메인 모듈"]
            ResumeGen["이력서 생성"]
            ResumeEdit["이력서 수정"]
            InterviewGen["면접 질문 생성"]
            InterviewChat["면접 채팅"]
            InterviewFeedback["면접 피드백"]
            STTModule["음성 인식"]
        end

        subgraph Infra ["인프라 모듈"]
            GitHubClient["GitHub 클라이언트"]
            CallbackClient["콜백 클라이언트"]
            TavilyClient["Tavily 클라이언트"]
            S3Client["S3 클라이언트"]
            LLMClient["LLM 클라이언트"]
            STTClient["STT 클라이언트"]
            QdrantClient["Qdrant 클라이언트"]
            LangfuseClient["Langfuse 클라이언트"]
        end
    end

    Backend <--> Domain

    ResumeGen --> GitHubClient
    ResumeGen --> CallbackClient
    ResumeEdit --> CallbackClient
    InterviewFeedback --> TavilyClient
    InterviewFeedback --> QdrantClient
    ResumeGen & ResumeEdit & InterviewGen & InterviewChat & InterviewFeedback --> LLMClient
    STTModule --> S3Client
    STTModule --> STTClient

    CallbackClient --> Backend
    GitHubClient --> GitHub
    TavilyClient --> Tavily
    S3Client --> S3
    LLMClient --> vLLM
    LLMClient --> Gemini
    STTClient --> WhisperSTT
    QdrantClient --> Qdrant
```


## 2. 모듈별 책임과 기능 설명

### 2-1. 도메인 모듈

도메인 모듈은 각 비즈니스 기능의 핵심 로직을 담당합니다. 각 모듈은 독립적인 책임을 가지며, 서로 다른 모듈에 영향을 주지 않고 수정하거나 확장할 수 있습니다.

#### 이력서 생성 모듈

이력서 생성 모듈은 GitHub 레포지토리를 분석하여 이력서를 자동 생성하는 책임을 가집니다. 레포지토리 URL과 희망 포지션을 입력받아 데이터 수집, 프로젝트별 계획 수립, 이력서 생성, 품질 평가까지 전체 워크플로우를 관리합니다.

이 모듈은 **계획 + 생성 + 평가** 3단계 구조를 사용합니다. 데이터 수집은 Python 코드로 처리하여 LLM 호출을 최소화하고, 프로젝트별 이력서 전략을 계획한 뒤 vLLM이 생성하고, Gemini가 품질을 검증합니다. 반려 횟수는 최대 2회로 제한하여 비용을 예측 가능하게 관리합니다.

| 책임 | 설명 |
|------|------|
| 데이터 수집 | README, 의존성 파일, 커밋 메시지, PR 파싱 |
| 프로젝트 계획 | 포지션별 규칙 기반 이력서 전략 수립 |
| 이력서 생성 | 계획을 바탕으로 이력서 초안 생성 |
| 품질 평가 | 생성된 이력서의 완성도 검증 및 피드백 반영 |

#### 이력서 수정 모듈

이력서 수정 모듈은 기존 이력서에 사용자의 수정 요청을 반영하는 책임을 가집니다. 비동기 콜백 방식으로 처리하며, 수정 요청을 분류하고 계획을 세운 뒤 수정을 실행합니다.

| 책임 | 설명 |
|------|------|
| 수정 분류 | 수정 요청의 유형과 범위 파악 |
| 수정 계획 | 수정 전략 수립 |
| 이력서 업데이트 | 기존 내용을 유지하면서 요청사항만 반영 |
| 포맷 검증 | 수정된 이력서가 시스템 포맷에 맞는지 확인 |

#### 면접 질문 생성 모듈

면접 질문 생성 모듈은 이력서와 포지션을 기반으로 면접 질문을 생성하는 책임을 가집니다. LangGraph 워크플로우로 질문을 생성하고, 코드 레벨 검증으로 품질을 보장합니다.

질문 수는 고정값이 아닌 min/max 범위를 LLM에 제공하여, 이력서 내용의 풍부함에 따라 LLM이 적절한 질문 수를 결정합니다. 생성된 질문의 메타데이터는 API 응답에 포함되지 않고 인메모리 저장소에 보관하여 채팅 및 피드백 생성 시 활용합니다.

| 책임 | 설명 |
|------|------|
| 이력서 분석 | 기술 스택과 프로젝트 경험 파악 |
| 질문 생성 | 포지션과 면접 유형에 맞는 질문 목록 생성 |
| 코드 레벨 검증 | dimension 커버리지, category 중복, 유효성 확인 |
| 세션 생성 | AI 세션 ID 발급, 질문 컨텍스트 인메모리 저장, 세션 메타데이터 보관 |

#### 면접 채팅 모듈

면접 채팅 모듈은 질문별 멀티턴 대화를 관리하는 책임을 가집니다. LangGraph의 interrupt 메커니즘을 활용하여 상태를 유지하면서 꼬리질문과 리액션을 제공합니다. SQLite 기반 checkpointer로 대화 이력을 영속화합니다.

| 책임 | 설명 |
|------|------|
| 답변 깊이 판단 | 사용자 답변의 충실도 평가 |
| 꼬리질문 생성 | 답변이 부족할 경우 후속 질문 제공 |
| 리액션 생성 | 면접관 스타일의 간결한 반응 |
| 재시도 유도 | 성의없는 답변에 한 번 더 기회 제공, 두 번째는 다음 질문 이동 |

#### 음성 인식 모듈

음성 인식 모듈은 사용자의 음성 답변을 텍스트로 변환하는 책임을 가집니다. S3에 저장된 음성 파일을 다운로드하고, 전처리 후 Faster-Whisper 모델로 변환합니다.

| 책임 | 설명 |
|------|------|
| 오디오 다운로드 | S3에서 음성 파일 다운로드 |
| 오디오 전처리 | 노이즈 제거, 무음 구간 필터링 |
| 음성 인식 요청 | Whisper STT 서버로 변환 요청 전달 |
| 결과 반환 | 변환된 텍스트 반환 |

#### 면접 피드백 모듈

면접 피드백 모듈은 모의 면접 기록을 분석하여 피드백을 생성하는 책임을 가집니다. 개별 피드백은 RAG 기반으로 기술 지식을 참조하고, 종합 피드백은 Tavily 기업 검색 결과를 활용합니다.

| 책임 | 설명 |
|------|------|
| 개별 피드백 | RAG 기반 질문별 점수, 강점, 개선사항, 모범 답변 생성 |
| 종합 피드백 | 전체 패턴 분석 + 기업 인재상 맞춤 평가 |
| 검색 품질 평가 | Qdrant 검색 결과의 관련성 평가 |

### 2-2. 프레임워크

| 항목 | 명칭 | 용도 |
|------|------|------|
| 워크플로우 관리 | LangGraph | 이력서 생성, 면접 질문, 채팅, 피드백의 상태 기반 워크플로우 |
| 에이전트 프레임워크 | LangChain | LLM 호출, 구조화된 출력 생성 |
| LLM 모니터링 | Langfuse | LLM 호출 추적, 프롬프트 관리, 비용 분석 |
| 벡터 DB | Qdrant | 기술 지식 저장 및 RAG 검색 |


## 3. 모듈 간 인터페이스 설계

### 3-1. 통신 방식 개요

```mermaid
flowchart LR
    subgraph Communication ["통신 방식"]
        REST["REST API"]
        Callback["비동기 콜백"]
    end

    Backend["백엔드 서버"] -->|REST| AI["AI 서버"]
    AI -->|REST| vLLM["vLLM 서버"]
    AI -->|REST| Gemini["Gemini API"]
    AI -->|REST| Tavily["Tavily Search"]
    AI -->|REST| Whisper["Whisper STT 서버"]
    AI -->|gRPC/REST| Qdrant["Qdrant"]
    AI -->|Callback| Backend
```

| 통신 구간 | 방식 | 설명 |
|-----------|------|------|
| 백엔드 ↔ AI 서버 | REST API | httpx 비동기 HTTP 클라이언트 사용 |
| AI 서버 → vLLM 서버 | REST API | OpenAI 호환 엔드포인트 호출 |
| AI 서버 → Gemini API | REST API | Google GenAI SDK 호출 |
| AI 서버 → Tavily Search | REST API | AsyncTavilyClient 호출 |
| AI 서버 → Whisper STT 서버 | REST API | GPU 기반 음성 인식 요청 |
| AI 서버 → Qdrant | REST/gRPC | 벡터 검색 및 임베딩 호출 |
| AI 서버 → 백엔드 | HTTP POST | 비동기 작업 완료 후 콜백 전송 |

### 3-2. 외부 API 명세

#### 이력서 생성 API

**엔드포인트:** `POST /api/v1/resume/generate`

**처리 방식:** 비동기 콜백

**Request:**
```json
{
  "repoUrls": [
    "https://github.com/user/commit-web-backend",
    "https://github.com/user/chatbot-frontend"
  ],
  "position": "backend",
  "company": "kakao",
  "githubToken": "ghp_xxxxxxxxxxxx"
}
```

**Response:**
```json
{
  "jobId": "550e8400-e29b-41d4-a716-446655440000"
}
```

**Callback:**
```json
{
  "jobId": "550e8400-e29b-41d4-a716-446655440000",
  "status": "success",
  "resume": {
    "projects": [
      {
        "name": "commit-web-backend",
        "repoUrl": "https://github.com/user/commit-web-backend",
        "techStack": ["Java", "Spring Boot", "JPA"],
        "description": "RESTful API 기반 백엔드 서버 개발"
      }
    ]
  }
}
```

#### 이력서 수정 API

**엔드포인트:** `POST /api/v2/resume/edit`

**처리 방식:** 비동기 콜백

**Request:**
```json
{
  "resumeId": 1,
  "content": {
    "projects": [...]
  },
  "requestMessage": "기술 스택에 Docker 추가해줘"
}
```

**Response:**
```json
{
  "jobId": "550e8400-e29b-41d4-a716-446655440000"
}
```

**Callback:**
```json
{
  "jobId": "550e8400-e29b-41d4-a716-446655440000",
  "status": "success",
  "content": {
    "projects": [...]
  },
  "message": "기술 스택에 Docker를 추가했습니다"
}
```

#### 면접 질문 생성 API

**엔드포인트:** `POST /api/v2/interview`

**처리 방식:** 동기

**Request:**
```json
{
  "resumeId": 1,
  "content": {
    "projects": [...]
  },
  "type": "technical",
  "position": "backend"
}
```

**Response:**
```json
{
  "status": "success",
  "aiSessionId": "session-550e8400",
  "questions": [
    {
      "questionId": "q-001",
      "text": "Spring Boot에서 JPA를 사용할 때 N+1 문제를 어떻게 해결하셨나요?"
    }
  ]
}
```

#### 면접 채팅 API

**엔드포인트:** `POST /api/v2/interview/chat`

**처리 방식:** 동기

**Request:**
```json
{
  "aiSessionId": "session-550e8400",
  "questionId": "q-001",
  "answer": "저는 fetch join을 사용했습니다"
}
```

**Response:**
```json
{
  "status": "success",
  "message": "fetch join을 활용하신 경험이 있군요",
  "followUpQuestion": "fetch join 외에 다른 해결 방법도 고려해보셨나요?",
  "turnNumber": 1
}
```

#### 음성 인식 API

**엔드포인트:** `POST /api/v2/stt/transcribe`

**처리 방식:** 동기

**Request:**
```json
{
  "s3Key": "audio/12345.webm",
  "language": "ko"
}
```

**Response:**
```json
{
  "status": "success",
  "text": "저는 N+1 문제를 해결하기 위해 fetch join을 사용했습니다"
}
```

#### 면접 피드백 API

**엔드포인트:** `POST /api/v2/interview/end`

**처리 방식:** 동기, 내부 병렬 처리

**Request:**
```json
{
  "aiSessionId": "session-550e8400",
  "interviewType": "technical",
  "position": "backend",
  "company": "kakao",
  "messages": [
    {
      "turnNo": 1,
      "question": "Spring Boot에서 JPA를 사용할 때 N+1 문제를 어떻게 해결하셨나요?",
      "answer": "저는 fetch join을 사용했습니다",
      "answerInputType": "text",
      "askedAt": "2026-03-12T14:30:00",
      "answeredAt": "2026-03-12T14:31:30"
    }
  ]
}
```

**Response:**
```json
{
  "status": "success",
  "feedbacks": [
    {
      "turnNo": 1,
      "score": 7,
      "strengths": ["fetch join 적용 경험을 구체적으로 설명함"],
      "improvements": ["다른 대안 기법도 함께 언급하면 더 좋은 답변"],
      "modelAnswer": "N+1 문제는 fetch join, @EntityGraph, batch size 설정으로 해결합니다"
    }
  ],
  "overallFeedback": {
    "overallScore": 7,
    "summary": "기술적 이해도가 높으며 실무 경험을 잘 설명함",
    "keyStrengths": ["JPA 최적화 실무 적용 경험"],
    "keyImprovements": ["대안 기술 비교 분석 능력 보완"]
  }
}
```


## 4. 모듈화로 기대되는 효과

### 4-1. 개발 측면

각 파이프라인을 독립적으로 개발하고 테스트할 수 있습니다. 이력서 생성 모듈을 개발하는 동안 면접 채팅 모듈은 다른 팀원이 병렬로 작업할 수 있습니다.

새로운 기능 추가가 쉬워집니다. 채팅 모듈 추가처럼 기존 모듈에 영향 없이 새로운 도메인 모듈을 추가할 수 있습니다.

### 4-2. 운영 측면

장애 격리가 가능합니다. 음성 인식 모듈에 문제가 생겨도 이력서 생성이나 면접 질문 생성 기능은 정상 동작합니다.

외부 서비스 변경에 유연하게 대응할 수 있습니다. LLM 모델을 교체할 때 LLM 클라이언트만 수정하면 되고, STT 서비스를 교체할 때도 STT 클라이언트만 수정하면 됩니다.


## 5. 서비스 시나리오 부합 근거

### 5-1. LLM 모델 교체 시나리오

더 좋은 한국어 모델이 출시되어 LLM을 교체해야 할 때, LLM 클라이언트 모듈만 수정하면 됩니다. vLLM 서버의 모델을 교체하거나 Gemini 평가 모델을 업그레이드할 때 도메인 모듈은 코드 수정이 필요 없습니다.

### 5-2. STT 서비스 교체 시나리오

Whisper 모델을 업그레이드하거나 LoRA 파인튜닝된 모델로 교체할 때, STT 클라이언트 모듈만 수정하면 됩니다. 음성 인식 모듈은 STT 클라이언트의 인터페이스만 사용하므로 영향을 받지 않습니다.

### 5-3. 면접 평가 기준 변경 시나리오

면접 피드백의 평가 기준이나 프롬프트를 변경해야 할 때, 면접 피드백 모듈만 수정하면 됩니다. RAG 검색 범위 조정이나 Tavily 검색 쿼리 변경도 해당 모듈 내에서 처리됩니다.

### 5-4. 벡터 DB 확장 시나리오

RAG 검색 범위를 기술 면접에서 인성 면접으로 확장하거나, 새로운 카테고리를 추가할 때 Qdrant 클라이언트와 피드백 워크플로우만 수정하면 됩니다.
