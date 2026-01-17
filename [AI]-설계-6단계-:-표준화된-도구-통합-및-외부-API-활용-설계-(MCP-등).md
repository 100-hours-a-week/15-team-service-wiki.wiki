# 설계 6단계: 표준화된 도구 통합 및 외부 API 활용 설계

## 1. 외부 시스템 상호작용 시나리오

| 시나리오 | 외부 서비스 | 용도 |
|----------|------------|------|
| 이력서 생성 | GitHub API | 레포지토리 메타데이터, 코드, README 수집 |
| 면접 질문 생성 | Brave Search API | 기업 인재상, 채용 트렌드 검색 |
| 면접 질문 음성 변환 | ElevenLabs API | 텍스트 → 음성 변환 (TTS) |

---

## 2. 도구·서비스 통합 다이어그램

```mermaid
flowchart TB
    subgraph FastAPI["FastAPI (EC2)"]
        subgraph Agent["LangChain Agent"]
            Tool["Tool 직접 구현<br/>• GitHub API"]
            MCP["MCP Client<br/>• Brave Search"]
        end
    end

    subgraph External["외부 서비스"]
        GitHub["GitHub API<br/>(REST)"]
        BraveMCP["Brave Search<br/>MCP Server"]
        BraveAPI["Brave Search API"]
    end

    subgraph Frontend["Frontend"]
        Eleven["ElevenLabs API<br/>(REST)"]
    end

    Tool -->|REST| GitHub
    MCP -->|MCP Protocol| BraveMCP
    BraveMCP -->|REST| BraveAPI
```

---

## 3. 도구별 역할 및 통합 방식

### 3.1 GitHub API (Tool 직접 구현)

| 항목 | 내용 |
|------|------|
| **역할** | 이력서 생성을 위한 레포지토리 분석 |
| **호출 목적** | README, 코드 파일, 의존성 파일, 커밋 메시지 수집 |
| **통합 방식** | REST API 직접 호출 (Tool) |
| **MCP 미사용 이유** | 사용자별 OAuth 토큰 동적 처리 필요 |

### 3.2 Brave Search API (MCP)

| 항목 | 내용 |
|------|------|
| **역할** | 면접 질문 생성 시 기업 정보 검색 |
| **호출 목적** | 기업 인재상, 채용 공고, 면접 후기 검색 |
| **통합 방식** | MCP (Model Context Protocol) |
| **MCP 사용 이유** | 사용자별 인증 불필요, MCP 표준 경험 축적 |

### 3.3 ElevenLabs API (REST)

| 항목 | 내용 |
|------|------|
| **역할** | 면접 질문 텍스트를 음성으로 변환 |
| **호출 목적** | 모의 면접 시 질문 음성 재생 |
| **통합 방식** | REST API (Frontend에서 직접 호출) |
| **Backend 미처리 이유** | 음성 스트리밍은 Frontend에서 직접 처리가 효율적 |

---

## 4. 통합 방법이 서비스에 미치는 영향

### 4.1 확장성

| 측면 | 설명 |
|------|------|
| **MCP 도입** | 향후 새로운 검색 엔진(Tavily 등) 추가 시 MCP Server만 교체 |
| **Tool 패턴** | 새로운 외부 API 추가 시 Tool 함수만 추가하면 확장 가능 |
| **Frontend 분리** | TTS 로직이 Frontend에 있어 Backend 변경 없이 TTS 서비스 교체 가능 |

### 4.2 유지보수성

| 측면 | 설명 |
|------|------|
| **관심사 분리** | GitHub(이력서), Brave(면접), ElevenLabs(음성)로 명확히 분리 |
| **장애 격리** | 외부 API 장애 시 해당 기능만 영향, 전체 서비스 정상 운영 |
| **디버깅 용이** | Tool별 로깅으로 외부 API 호출 추적 가능 |

### 4.3 에러 처리 및 Fallback 전략

| 서비스 | Fallback 전략 |
|--------|--------------|
| **GitHub API** | Rate Limit 도달 시 캐시된 분석 결과 활용, 재시도 로직 |
| **Brave Search** | 검색 실패 시 기업 정보 없이 일반 질문 생성 |
| **ElevenLabs** | TTS 실패 시 텍스트만 표시 (음성 없이 진행) |