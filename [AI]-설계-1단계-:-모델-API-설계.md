## API 엔드포인트 목록

| **HTTP Method** |         **엔드포인트**          |                **기능 설명**                 |
| :-------------: | :------------------------: | :--------------------------------------: |
|      POST       |  /api/v1/resume/generate   |  사용자가 선택한 레포지토리, 포지션을 토대로 이력서 생성 결과 반환   |
|      POST       | /api/v1/resume/generate/mock | E2E 테스트용 이력서 생성 모킹 엔드포인트 |
|       GET       |          /health           |                   헬스체크                   |
|      POST       |    /api/v2/resume/edit     |    사용자에게 수정할 부분 입력 받은 후, 비동기 콜백으로 수정 결과 반환    |
|      POST       |    /api/v2/interview       | 선택한 이력서로 모의 면접 질문 생성 후 세션 ID와 질문 목록 반환 |
|      POST       | /api/v2/interview/chat     | 면접 질문별 멀티턴 대화, 꼬리질문 및 리액션 제공 |
|      POST       |  /api/v2/stt/transcribe    |       사용자의 음성 답변을 텍스트 형태로 변환 결과 반환       |
|      POST       |  /api/v2/interview/end     | 개별 피드백과 종합 피드백을 병렬로 생성하여 반환  |

---
## API 입력과 출력 형식 명세서

### 이력서 생성
`/api/v1/resume/generate`

### **Request**

|     필드      |         타입          |            설명            |
| :---------: | :-----------------: | :----------------------: |
|  repoUrls   |     `string[]`      | 이력서 생성에 사용할 레포지토리 url 목록, 최대 10개 |
|  position   |      `string`       |          희망 포지션          |
|   company   | `string` \| `null`  |       희망 기업          |
| githubToken |      `string`       |     Github OAuth 토큰      |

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

### **Response**

|  필드   |    타입    |  설명  |
| :---: | :------: | :--: |
| jobId | `string` | UUID |

**202 Accepted**
```json
{
  "jobId": "550e8400-e29b-41d4-a716-446655440000"
}
```

**400 Bad Request**
```json
{
  "status": "failed",
  "error": {
    "code": "Error Code",
    "message": "Error Message"
  }
}
```

### **Callback**

|   필드   |    타입    |       설명       |
| :----: | :------: | :------------: |
| jobId  | `string` |      UUID      |
| status | `string` |     작업 결과      |
| resume | `object` | 생성된 이력서 데이터    |
| error  | `object` |  에러 정보         |

**성공 시**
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
        "description": "RESTful API 기반 백엔드 서버 개발, JWT 인증 및 JPA를 활용한 데이터 관리 구현"
      }
    ]
  }
}
```

**실패 시**
```json
{
  "jobId": "550e8400-e29b-41d4-a716-446655440000",
  "status": "failed",
  "error": {
    "code": "Error Code",
    "message": "Error Message"
  }
}
```

---

### 헬스 체크
`/health`

### **Response**

|   필드   |    타입    |      설명      |
| :----: | :------: | :----------: |
| status | `string` | 서버 헬스 체크 |

**200 OK**
```json
{
  "status": "UP"
}
```

---

### 이력서 수정
`/api/v2/resume/edit`

### **Request**

|      필드       |    타입    |     설명      |
| :-----------: | :------: | :---------: |
|   resumeId    | `number` | 이력서 식별자 |
|    content    | `object` | 수정할 이력서 데이터 |
| requestMessage | `string` |   수정할 내용, 최대 1000자    |

```json
{
  "resumeId": 1,
  "content": {
    "projects": [
      {
        "name": "commit-web-backend",
        "repoUrl": "https://github.com/user/commit-web-backend",
        "techStack": ["Java", "Spring Boot", "JPA"],
        "description": "RESTful API 기반 백엔드 서버 개발, JWT 인증 구현"
      }
    ]
  },
  "requestMessage": "기술 스택에 Docker 추가해줘"
}
```

### **Response**

비동기 콜백 방식으로 처리

|  필드   |    타입    |  설명  |
| :---: | :------: | :--: |
| jobId | `string` | UUID |

**202 Accepted**
```json
{
  "jobId": "550e8400-e29b-41d4-a716-446655440000"
}
```

### **Callback**

**성공 시**
```json
{
  "jobId": "550e8400-e29b-41d4-a716-446655440000",
  "status": "success",
  "content": {
    "projects": [
      {
        "name": "commit-web-backend",
        "repoUrl": "https://github.com/user/commit-web-backend",
        "techStack": ["Java", "Spring Boot", "JPA", "Docker"],
        "description": "RESTful API 기반 백엔드 서버 개발, JWT 인증 구현"
      }
    ]
  },
  "message": "기술 스택에 Docker를 추가했습니다"
}
```

**실패 시**
```json
{
  "jobId": "550e8400-e29b-41d4-a716-446655440000",
  "status": "failed",
  "error": {
    "code": "Error Code",
    "message": "Error Message"
  }
}
```

---

### 면접 질문 생성
`/api/v2/interview`

### **Request**

|      필드       |    타입    |   설명    |
| :-----------: | :------: | :-----: |
|   resumeId    | `number` | 이력서 식별자 |
|    content    | `object` | 이력서 데이터 |
|     type      | `string` |  면접 종류: "technical" 또는 "behavioral"  |
|   position    | `string` | 희망 포지션  |

```json
{
  "resumeId": 1,
  "content": {
    "projects": [
      {
        "name": "commit-web-backend",
        "repoUrl": "https://github.com/user/commit-web-backend",
        "techStack": ["Java", "Spring Boot", "JPA"],
        "description": "RESTful API 기반 백엔드 서버 개발, JWT 인증 구현"
      }
    ]
  },
  "type": "technical",
  "position": "backend"
}
```

### **Response**

|      필드       |     타입     |    설명    |
| :-----------: | :--------: | :------: |
|    status     |  `string`  |  수행 결과   |
|  aiSessionId  |  `string`  | AI 세션 식별자 |
|   questions   | `object[]` |  질문 목록   |

**Questions 항목**

|      필드       |    타입    |       설명       |
| :-----------: | :------: | :------------: |
|  questionId   | `string` |    질문 식별자      |
|     text      | `string` |    질문 텍스트      |


**200 OK**
```json
{
  "status": "success",
  "aiSessionId": "session-550e8400",
  "questions": [
    {
      "questionId": "q-001",
      "text": "Spring Boot에서 JPA를 사용할 때 N+1 문제를 어떻게 해결하셨나요?"
    },
    {
      "questionId": "q-002",
      "text": "팀 프로젝트에서 의견 충돌이 있었던 경험을 공유해주세요"
    }
  ]
}
```

**400 Bad Request / 500 Internal Server Error**
```json
{
  "status": "failed",
  "error": {
    "code": "Error Code",
    "message": "Error Message"
  }
}
```

---

### 면접 채팅
`/api/v2/interview/chat`

### **Request**

|      필드       |    타입    |     설명      |
| :-----------: | :------: | :---------: |
|  aiSessionId  | `string` | AI 세션 식별자   |
|  questionId   | `string` | 질문 식별자      |
|    answer     | `string` | 사용자 답변, 최대 5000자      |

```json
{
  "aiSessionId": "session-550e8400",
  "questionId": "q-001",
  "answer": "저는 N+1 문제를 해결하기 위해 fetch join을 사용했습니다"
}
```

### **Response**

|        필드         |    타입    |       설명       |
| :---------------: | :------: | :------------: |
|      status       | `string` |    수행 결과       |
|      message      | `string` | 면접관 리액션        |
| followUpQuestion  | `string` | 꼬리질문           |
|    turnNumber     | `number` | 현재 턴 번호        |

**200 OK**
```json
{
  "status": "success",
  "message": "fetch join을 활용하신 경험이 있군요",
  "followUpQuestion": "fetch join 외에 다른 해결 방법도 고려해보셨나요?",
  "turnNumber": 1
}
```

**꼬리질문 없이 다음 질문으로 이동하는 경우**
```json
{
  "status": "success",
  "message": "좋은 답변 감사합니다",
  "followUpQuestion": null,
  "turnNumber": 2
}
```

---

### 사용자 음성 답변 텍스트 변환
`/api/v2/stt/transcribe`

### **Request**

|    필드    |    타입    |         설명          |
| :------: | :------: | :-----------------: |
|  s3Key   | `string` | S3에 업로드된 음성 파일 경로 키  |
| language | `string` | 언어 코드, 기본값 "ko"     |

```json
{
  "s3Key": "audio/12345.webm",
  "language": "ko"
}
```

### **Response**

|   필드   |    타입    |   설명    |
| :----: | :------: | :-----: |
| status | `string` |  수행 결과  |
|  text  | `string` | 변환된 텍스트 |

**200 OK**
```json
{
  "status": "success",
  "text": "저는 N+1 문제를 해결하기 위해 fetch join을 사용했습니다"
}
```

**400 Bad Request / 500 Internal Server Error**
```json
{
  "status": "failed",
  "error": {
    "code": "Error Code",
    "message": "Error Message"
  }
}
```

---

### 면접 종료 및 피드백
`/api/v2/interview/end`

### **Request**

|      필드       |     타입     |       설명       |
| :-----------: | :--------: | :------------: |
|  aiSessionId  |  `string`  |  AI 세션 식별자     |
| interviewType |  `string`  |    면접 종류: "technical" 또는 "behavioral"       |
|   position    |  `string`  |   희망 포지션       |
|    company    |  `string`  | 희망 기업          |
|   messages    | `object[]` | 질문-답변 쌍 목록, 최대 20개      |

**Messages 항목**

|       필드        |    타입    |     설명      |
| :-------------: | :------: | :---------: |
|     turnNo      | `number` | 질문 순번       |
|    question     | `string` | 질문 텍스트      |
|     answer      | `string` | 사용자 답변, 최대 5000자      |
| answerInputType | `string` | 입력 방식: "text" 또는 "stt" |
|     askedAt     | `string` | 질문 시각       |
|    answeredAt   | `string` | 답변 시각       |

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
      "answer": "저는 N+1 문제를 해결하기 위해 fetch join을 사용했습니다",
      "answerInputType": "text",
      "askedAt": "2026-03-12T14:30:00",
      "answeredAt": "2026-03-12T14:31:30"
    }
  ]
}
```

### **Response**

|       필드        |     타입     |    설명    |
| :-------------: | :--------: | :------: |
|     status      |  `string`  |  수행 결과   |
|    feedbacks    | `object[]` | 질문별 피드백  |
| overallFeedback |  `object`  | 종합 피드백   |

**Feedbacks 항목**

|     필드      |     타입     |    설명    |
| :---------: | :--------: | :------: |
|   turnNo    |  `number`  | 질문 순번    |
|    score    |  `number`  | 점수 1-10  |
|  strengths  | `string[]` |   강점    |
| improvements | `string[]` | 개선사항    |
| modelAnswer |  `string`  |  모범 답변   |

**Overall Feedback 항목**

|       필드        |     타입     |    설명    |
| :-------------: | :--------: | :------: |
|  overallScore   |  `number`  | 종합 점수    |
|     summary     |  `string`  | 종합 요약    |
|  keyStrengths   | `string[]` | 핵심 강점    |
| keyImprovements | `string[]` | 핵심 개선사항  |

**200 OK**
```json
{
  "status": "success",
  "feedbacks": [
    {
      "turnNo": 1,
      "score": 7,
      "strengths": [
        "fetch join을 실무에서 직접 적용한 경험을 구체적으로 설명함"
      ],
      "improvements": [
        "@EntityGraph, batch size 설정 등 다른 대안도 함께 언급하면 더 완성도 높은 답변"
      ],
      "modelAnswer": "N+1 문제는 fetch join, @EntityGraph, 또는 batch size 설정으로 해결할 수 있습니다. fetch join은 JPQL에서 join fetch 키워드를 사용하여 연관 엔티티를 한 번의 쿼리로 조회합니다"
    }
  ],
  "overallFeedback": {
    "overallScore": 7,
    "summary": "JPA와 REST API에 대한 기본 개념을 잘 이해하고 있으며 실무 경험을 구체적으로 설명함",
    "keyStrengths": [
      "fetch join 등 JPA 최적화 기법에 대한 실무 적용 경험"
    ],
    "keyImprovements": [
      "대안 기술에 대한 비교 분석 능력을 보여주면 더 좋은 인상을 줄 수 있음"
    ]
  }
}
```

**400 Bad Request / 500 Internal Server Error**
```json
{
  "status": "failed",
  "error": {
    "code": "Error Code",
    "message": "Error Message"
  }
}
```
