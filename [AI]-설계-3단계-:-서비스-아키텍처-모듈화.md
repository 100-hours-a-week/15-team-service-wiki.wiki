# 설계 3단계: 서비스 아키텍처 모듈화

## 1. 서비스 아키텍처 다이어그램

```mermaid
flowchart LR
    subgraph External ["외부 서비스"]
        GitHub["GitHub API"]
        Brave["Brave Search MCP"]
        S3["AWS S3"]
    end

    subgraph GPU ["GPU 서버"]
        LLM["LLM 추론 서버"]
        STT["STT 서버"]
    end

    Backend["백엔드 서버"]

    subgraph AI ["AI 서버"]
        subgraph Domain ["도메인 모듈"]
            ResumeGen["이력서 생성"]
            InterviewGen["면접 질문 생성"]
            ResumeEdit["이력서 수정"]
            InterviewResult["면접 결과 분석"]
            STTModule["음성 인식"]
        end
        
        subgraph Infra ["인프라 모듈"]
            GitHubClient["GitHub 클라이언트"]
            CallbackClient["콜백 클라이언트"]
            MCPClient["MCP 클라이언트"]
            S3Client["S3 클라이언트"]
            LLMClient["LLM 클라이언트"]
            STTClient["STT 클라이언트"]
        end
    end

    Backend <--> Domain
    
    ResumeGen --> GitHubClient
    ResumeGen --> CallbackClient
    InterviewGen --> MCPClient
    ResumeGen & ResumeEdit & InterviewGen & InterviewResult --> LLMClient
    STTModule --> S3Client
    STTModule --> STTClient
    
    CallbackClient --> Backend
    GitHubClient --> GitHub
    MCPClient --> Brave
    S3Client --> S3
    LLMClient --> LLM
    STTClient --> STT
```


## 2. 모듈별 책임과 기능 설명

### 2-1. 도메인 모듈

도메인 모듈은 각 비즈니스 기능의 핵심 로직을 담당합니다. 각 모듈은 독립적인 책임을 가지며, 서로 다른 모듈에 영향을 주지 않고 수정하거나 확장할 수 있습니다.

#### 이력서 생성 모듈

이력서 생성 모듈은 GitHub 레포지토리를 분석하여 이력서를 자동 생성하는 책임을 가집니다. 레포지토리 URL과 희망 포지션을 입력받아 데이터 수집, 이력서 생성, 품질 평가까지 전체 워크플로우를 관리합니다.

이 모듈은 **생성 Agent + 평가 Agent** 2개 에이전트 구조를 사용합니다. 데이터 수집은 Python 코드로 처리하여 LLM 호출을 최소화하고, 평가 Agent가 품질을 검증하여 초기 품질을 확보합니다. 반려 횟수는 최대 2회로 제한하여 GPU 비용을 예측 가능하게 관리합니다.

이 모듈을 분리한 이유는 GitHub 분석 로직이 복잡하고 처리 시간이 길기 때문입니다. 레포지토리 크기에 따라 수십 초에서 수 분이 소요될 수 있어 비동기 콜백 방식으로 처리해야 합니다.

| 책임 | 설명 |
|------|------|
| 데이터 수집 | README, 코드, 의존성 파일 파싱 |
| 이력서 생성 | 수집된 데이터를 바탕으로 이력서 초안 생성 |
| 품질 평가 | 생성된 이력서의 완성도 검증 및 피드백 반영 (최대 2회 반려) |

#### 이력서 수정 모듈

이력서 수정 모듈은 기존 이력서에 사용자의 수정 요청을 반영하는 책임을 가집니다. 이력서 데이터와 자연어 수정 요청을 입력받아 요청 사항만 정확히 반영한 수정된 이력서를 반환합니다.

이 모듈을 분리한 이유는 이력서 생성과 수정의 복잡도가 다르기 때문입니다. 생성은 에이전트 협업이 필요하지만, 수정은 단순 LLM 호출로 충분합니다. 두 기능을 하나의 모듈에 합치면 단순한 수정 요청에도 불필요한 복잡성이 추가됩니다.

| 책임 | 설명 |
|------|------|
| 이력서 업데이트 | 기존 내용을 유지하면서 요청사항만 반영 |
| 포맷 검증 | 수정된 이력서가 시스템 포맷에 맞는지 확인 (Pydantic) |

#### 면접 질문 생성 모듈

면접 질문 생성 모듈은 이력서와 포지션을 기반으로 면접 질문을 생성하는 책임을 가집니다. 기업 정보가 입력되면 Agent가 Tool Calling으로 MCP 웹 검색을 수행하여 해당 기업의 인재상과 채용 트렌드를 파악하고 맞춤형 질문을 생성합니다.

이 모듈을 분리한 이유는 면접 질문 생성에 조건부 웹 검색 로직이 필요하기 때문입니다. 기업 정보 유무에 따라 웹 검색 수행 여부가 달라지는데, 이 분기 로직을 다른 모듈과 섞으면 코드가 복잡해집니다. 또한 v3에서 기업 맞춤형 기능을 확장할 때 이 모듈만 수정하면 됩니다.

| 책임 | 설명 |
|------|------|
| 이력서 분석 | 기술 스택과 프로젝트 경험 파악 |
| 기업 정보 검색 | Tool Calling으로 MCP 웹 검색 (기업명 있을 때만) |
| 질문 생성 | 포지션과 면접 유형에 맞는 질문 목록 생성 |

#### 음성 인식 모듈

음성 인식 모듈은 사용자의 음성 답변을 텍스트로 변환하는 책임을 가집니다. S3에 저장된 음성 파일 URL을 입력받아 파일을 다운로드하고, 전처리 후 STT 서버로 전달하여 변환된 텍스트를 반환합니다.

이 모듈을 분리한 이유는 음성 처리와 텍스트 처리의 특성이 다르기 때문입니다. 음성 인식은 S3에서 파일 다운로드, GPU 기반 STT 모델 호출, 전처리로 노이즈 제거와 무음 구간 필터링이 필요합니다. 다른 텍스트 기반 모듈과 분리하면 음성 처리 로직을 독립적으로 최적화할 수 있습니다.

| 책임 | 설명 |
|------|------|
| 오디오 다운로드 | S3에서 음성 파일 다운로드 |
| 오디오 전처리 | 노이즈 제거, 무음 구간 필터링 |
| 음성 인식 요청 | STT 서버로 변환 요청 전달 |
| 결과 반환 | 변환된 텍스트 반환 |

#### 면접 결과 분석 모듈

면접 결과 분석 모듈은 모의 면접 기록을 분석하여 피드백을 생성하는 책임을 가집니다. 질문-답변 목록을 입력받아 단일 에이전트가 LLM 내재 지식을 활용하여 모범 답변과 피드백을 생성합니다.

이 모듈을 분리한 이유는 면접 피드백 생성이 독립적인 비즈니스 로직이기 때문입니다. 기술 개념(Spring, JPA 등)은 LLM 학습 데이터로 충분하므로 외부 검색 없이 처리합니다.

| 책임 | 설명 |
|------|------|
| 답변 평가 | 답변의 정확성과 논리적 구성 검증 |
| 모범 답변 생성 | LLM 내재 지식을 활용한 모범 답변 제시 |
| 피드백 생성 | 개선 항목 제안 및 종합 피드백 |

### 2-2. 프레임워크

| 항목 | 명칭 | 용도 |
|------|------|------|
| 워크플로우 관리 | LangGraph | 이력서 생성의 생성 → 평가 → 재생성 루프 관리 |
| 에이전트 프레임워크 | LangChain | Tool Calling, Agent 구현 |
| LLM 모니터링 | LangFuse | LLM 호출 추적, 비용 분석, 모델 테스트 |


## 3. 모듈 간 인터페이스 설계

### 3-1. 통신 방식 개요

```mermaid
flowchart LR
    subgraph Communication ["통신 방식"]
        REST["REST API\n(httpx)"]
        MCP["MCP Protocol\n(JSON-RPC)"]
        Callback["비동기 콜백\n(HTTP POST)"]
    end

    Backend["백엔드 서버"] -->|REST| AI["AI 서버"]
    AI -->|REST| GPU["GPU 서버"]
    AI -->|MCP| Brave["Brave Search"]
    AI -->|Callback| Backend
```

| 통신 구간 | 방식 | 설명 |
|-----------|------|------|
| 백엔드 ↔ AI 서버 | REST API | httpx 비동기 HTTP 클라이언트 사용 |
| AI 서버 → GPU 서버 | REST API | RunPod Serverless 엔드포인트 호출 |
| AI 서버 → Brave Search | MCP | JSON-RPC 기반 표준 프로토콜 |
| AI 서버 → 백엔드 (콜백) | HTTP POST | 비동기 작업 완료 후 결과 전송 |

### 3-2. 외부 API 명세 (백엔드 → AI 서버)

#### 이력서 생성 API

**엔드포인트:** `POST /api/v1/resume/generate`

**처리 방식:** 비동기 (콜백)

**Request:**
```json
{
  "repoUrls": [
    "https://github.com/user/commit-web-backend",
    "https://github.com/user/chatbot-frontend"
  ],
  "position": "backend",
  "githubToken": "ghp_xxxxxxxxxxxx",
  "callbackUrl": "https://spring-server.com/api/v1/resume/callback"
}
```

**Response (즉시 반환):**
```json
{
  "jobId": "550e8400-e29b-41d4-a716-446655440000"
}
```

**Callback (작업 완료 후):**
```json
{
  "jobId": "550e8400-e29b-41d4-a716-446655440000",
  "status": "success",
  "resume": {
    "techStack": ["Java", "Spring Boot", "JPA"],
    "projects": [
      {
        "name": "commit-web-backend",
        "repoUrl": "https://github.com/user/commit-web-backend",
        "description": "RESTful API 기반 백엔드 서버 개발"
      }
    ]
  }
}
```

#### 이력서 수정 API

**엔드포인트:** `POST /api/v2/resume/edit`

**처리 방식:** 동기

**Request:**
```json
{
  "resume": {
    "techStack": ["Java", "Spring Boot", "JPA"],
    "projects": [...]
  },
  "message": "기술 스택에 Docker 추가해줘"
}
```

**Response:**
```json
{
  "status": "success",
  "resume": {
    "techStack": ["Java", "Spring Boot", "JPA", "Docker"],
    "projects": [...]
  }
}
```

#### 면접 질문 생성 API

**엔드포인트:** `POST /api/v2/interview/generate`

**처리 방식:** 동기

**Request:**
```json
{
  "resume": {
    "techStack": ["Java", "Spring Boot", "JPA"],
    "projects": [...]
  },
  "interviewType": "technical",
  "position": "backend",
  "company": "kakao"
}
```

**Response:**
```json
{
  "status": "success",
  "questions": [
    {
      "questionId": "q-001",
      "text": "Spring Boot에서 JPA를 사용할 때 N+1 문제를 어떻게 해결하셨나요?"
    }
  ]
}
```

#### 음성 인식 API

**엔드포인트:** `POST /api/v2/interview/stt`

**처리 방식:** 동기

**Request:**
```json
{
  "audioUrl": "https://s3.amazonaws.com/bucket/audio/12345.webm"
}
```

**처리 흐름:**
```
프론트엔드 → S3 업로드 → AI 서버에 URL 전달 → S3에서 다운로드 → STT 처리
```

**Response:**
```json
{
  "status": "success",
  "text": "저는 N+1 문제를 해결하기 위해 fetch join을 사용했습니다."
}
```

#### 면접 결과 분석 API

**엔드포인트:** `POST /api/v2/interview/result`

**처리 방식:** 동기

**Request:**
```json
{
  "interviewType": "technical",
  "position": "backend",
  "qnaList": [
    {
      "questionId": "q-001",
      "question": "Spring Boot에서 JPA를 사용할 때 N+1 문제를 어떻게 해결하셨나요?",
      "answer": "저는 fetch join을 사용했습니다."
    }
  ]
}
```

**Response:**
```json
{
  "status": "success",
  "feedback": "전반적으로 기술적 이해도가 높습니다.",
  "results": [
    {
      "questionId": "q-001",
      "modelAnswer": "N+1 문제는 fetch join, @EntityGraph, batch size 설정으로 해결합니다.",
      "feedback": "fetch join을 언급한 점은 좋습니다."
    }
  ]
}
```


## 4. 모듈화로 기대되는 효과

### 4-1. 개발 측면

각 파이프라인을 독립적으로 개발하고 테스트할 수 있습니다. 이력서 생성 모듈을 개발하는 동안 면접 질문 생성 모듈은 다른 팀원이 병렬로 작업할 수 있습니다.

새로운 기능 추가가 쉬워집니다. v3에서 기업 맞춤형 이력서 기능을 추가할 때, 기존 이력서 생성 모듈을 수정하거나 새로운 도메인 모듈을 추가하면 됩니다. 다른 모듈에 영향을 주지 않습니다.

### 4-2. 운영 측면

장애 격리가 가능합니다. 음성 인식 모듈에 문제가 생겨도 이력서 생성이나 면접 질문 생성 기능은 정상 동작합니다.

외부 서비스 변경에 유연하게 대응할 수 있습니다. LLM 모델을 교체할 때 LLM 클라이언트만 수정하면 되고, 5개 도메인 모듈은 수정할 필요가 없습니다.


## 5. 서비스 시나리오 부합 근거

### 5-1. LLM 모델 교체 시나리오

더 좋은 한국어 모델이 출시되어 LLM을 교체해야 할 때, LLM 클라이언트 모듈만 수정하면 됩니다. 이력서 생성, 이력서 수정, 면접 질문 생성, 면접 결과 분석 모듈은 LLM 클라이언트를 통해 추론을 요청하므로 코드 수정이 필요 없습니다.

### 5-2. 웹 검색 도구 변경 시나리오

Brave Search 대신 다른 검색 도구를 사용해야 할 때, MCP 클라이언트 모듈만 수정하면 됩니다. MCP 프로토콜을 사용하므로 새로운 MCP 서버로 교체하거나, 직접 REST API 호출 방식으로 변경할 수 있습니다. 면접 질문 생성 모듈은 MCP 클라이언트의 인터페이스만 사용하므로 영향을 받지 않습니다.

### 5-3. 면접 평가 기준 변경 시나리오

면접 결과 분석의 평가 기준이나 프롬프트를 변경해야 할 때, 면접 결과 분석 모듈만 수정하면 됩니다. 다른 4개 도메인 모듈은 영향을 받지 않습니다.

### 5-4. GitHub 분석 로직 개선 시나리오

README가 없는 레포지토리 분석 정확도를 높이기 위해 분석 로직을 개선해야 할 때, 이력서 생성 모듈만 수정하면 됩니다. 이력서 수정, 면접 질문 생성 등 다른 모듈은 영향을 받지 않습니다.