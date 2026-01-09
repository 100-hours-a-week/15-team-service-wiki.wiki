## API 엔드포인트 목록

| **HTTP Method** |         **엔드포인트**          |                **기능 설명**                 |
| :-------------: | :------------------------: | :--------------------------------------: |
|      POST       |  /api/v1/resume/generate   |  사용자가 선택한 레포지토리, 포지션을 토대로 이력서 생성 결과 반환   |
|       GET       |       /api/v1/health       |                   헬스체크                   |
|      POST       |    /api/v2/resume/edit     |    사용자에게 수정할 부분 입력 받은 후, 이력서 수정 결과 반환    |
|      POST       | /api/v2/interview/generate | 선택한 이력서로 모의 면접 질문 생성 후 질문들과 오디오 변환 결과 반환 |
|      POST       |   /api/v2/interview/stt    |       사용자의 음성 답변을 텍스트 형태로 변환 결과 반환       |
|      POST       |  /api/v2/interview/result  | 모의 면접에서 사용자의 답변 피드백 및 모의 답변 결과 생성 결과 반환  |

---
## API 입력과 출력 형식 명세서

#### 이력서 생성 
`/api/v1/resume/generate`

###### **Request**

|     필드      |       타입        |            설명            |
| :---------: | :-------------: | :----------------------: |
|  repoUrls   |   `list[str]`   | 이력서 생성에 사용할 레포지토리 url 목록 |
|  position   |      `str`      |          희망 포지션          |
|   company   | `str` \| `null` |       희망 기업 (선택사항)       |
| githubToken |      `str`      |     Github OAuth 토큰      |
| callbackUrl |      `str`      |        결과 전송할 URL        |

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

###### **Response**

|  필드   |  타입   |  설명  |
| :---: | :---: | :--: |
| jobId | `str` | UUID |

**200 OK**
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

**500 Internal Server Error**
```json
{
  "status": "failed",
  "error": {
    "code": "Error Code",
    "message": "Error Message"
  }
}
```

###### **Callback**

|   필드   |   타입   |       설명       |
| :----: | :----: | :------------: |
| jobId  | `str`  |      UUID      |
| status | `str`  |     작업 결과      |
| resume | `dict` | 생성된 이력서 (성공 시) |
| error  | `dict` |  에러 정보(실패 시)   |

**성공 시**
```json
{
  "jobId": "550e8400-e29b-41d4-a716-446655440000",
  "status": "success",
  "resume": {
    "techStack": ["Java", "Spring Boot", "JPA", "TypeScript", "React"],
    "projects": [
      {
        "name": "commit-web-backend",
        "repoUrl": "https://github.com/user/commit-web-backend",
        "description": "RESTful API 기반 백엔드 서버 개발, JWT 인증 및 JPA를 활용한 데이터 관리 구현"
      },
      {
        "name": "chatbot-frontend",
        "repoUrl": "https://github.com/user/chatbot-frontend",
        "description": "실시간 채팅 UI 구현, 웹소켓을 활용한 메시지 송수신 기능 개발"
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

#### 헬스 체크
`/api/v1/health`

###### **Response**

|   필드   |  타입   |      설명      |
| :----: | :---: | :----------: |
| status | `str` | GPU 서버 헬스 체크 |

**200 OK**
```json
{
  "status": "healthy"
}
```

**500 Internal Server Error**
```json
{
  "status": "unhealthy",
  "error": {
    "code": "Error Code",
    "message": "Error Message"
  }
}
```

---

#### 이력서 수정
`/api/v2/resume/edit`

###### **Request**

|   필드    |   타입   |     설명      |
| :-----: | :----: | :---------: |
| resume  | `dict` | 수정할 이력서 데이터 |
| message | `str`  |   수정할 내용    |

```json
{
  "resume": {
    "techStack": ["Java", "Spring Boot", "JPA"],
    "projects": [
      {
        "name": "commit-web-backend",
        "repoUrl": "https://github.com/user/commit-web-backend",
        "description": "RESTful API 기반 백엔드 서버 개발, JWT 인증 구현"
      }
    ]
  },
  "message": "기술 스택에 Docker 추가해줘"
}
```

###### **Response**

|   필드   |   타입   |         설명         |
| :----: | :----: | :----------------: |
| status | `str`  |       수행 결과        |
| resume | `dict` | 수정된 이력서 데이터 (성공 시) |
| error  | `dict` |    에러 정보 (실패 시)    |

**200 OK**
```json
{
  "status": "success",
  "resume": {
    "techStack": ["Java", "Spring Boot", "JPA", "Docker"],
    "projects": [
      {
        "name": "commit-web-backend",
        "repoUrl": "https://github.com/user/commit-web-backend",
        "description": "RESTful API 기반 백엔드 서버 개발, JWT 인증 구현"
      }
    ]
  }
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

**500 Internal Server Error**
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

#### 면접 질문 생성
`/api/v2/interview/generate`

###### **Request**

|      필드       |   타입   |   설명    |
| :-----------: | :----: | :-----: |
|    resume     | `dict` | 이력서 데이터 |
| interviewType | `str`  |  면접 종류  |
|   position    | `str`  | 희망 포지션  |

```json
{
  "resume": {
    "techStack": ["Java", "Spring Boot", "JPA"],
    "projects": [
      {
        "name": "commit-web-backend",
        "repoUrl": "https://github.com/user/commit-web-backend",
        "description": "RESTful API 기반 백엔드 서버 개발, JWT 인증 구현"
      }
    ]
  },
  "interviewType": "technical",
  "position": "backend"
}
```

###### **Response**

|    필드     |      타입      |  설명   |
| :-------: | :----------: | :---: |
|  status   |    `str`     | 수행 결과 |
| questions | `list[dict]` | 질문 목록 |
|   error   |    `dict`    | 에러 정보 |

**Questions 항목**

|     필드     |  타입   |   설명   |
| :--------: | :---: | :----: |
| questionId | `str` | 질문 식별자 |
|    text    | `str` | 질문 텍스트 |


**200 OK**
```json
{
  "status": "success",
  "questions": [
    {
      "questionId": "q-001",
      "text": "Spring Boot에서 JPA를 사용할 때 N+1 문제를 어떻게 해결하셨나요?"
    },
    {
      "questionId": "q-002",
      "text": "RESTful API 설계 시 고려했던 점은 무엇인가요?"
    }
  ]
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

**500 Internal Server Error**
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

#### 사용자 음성 답변 텍스트 변환
`/api/v2/interview/stt`

###### **Request**

|    필드     |      타입      |    설명     |
| :-------: | :----------: | :-------: |
| audioFile | `file(webm)` | 사용자 음성 파일 |

```
POST /api/v2/interview/stt
Content-Type: multipart/form-data

audioFile: (binary file data)
```

###### **Response**

|   필드   |   타입   |   설명    |
| :----: | :----: | :-----: |
| status | `str`  |  수행 결과  |
|  text  | `str`  | 변환된 텍스트 |
| error  | `dict` |  에러 정보  |

**200 OK**
```json
{
  "status": "success",
  "text": "저는 N+1 문제를 해결하기 위해 fetch join을 사용했습니다."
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

**500 Internal Server Error**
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

#### 면접 결과
`/api/v2/interview/result`
###### **Request**

|      필드       |      타입      |   설명    |
| :-----------: | :----------: | :-----: |
| interviewType |    `str`     |  면접 종류  |
|   position    |    `str`     | 희망 포지션  |
|    qnaList    | `list[dict]` | 질의응답 목록 |

**Qna List 항목**

|     필드     |  타입   |   설명   |
| :--------: | :---: | :----: |
| questionId | `str` | 질문 식별자 |
|  question  | `str` | 질문 텍스트 |
|   answer   | `str` | 사용자 답변 |
```json
{
  "interviewType": "technical",
  "position": "backend",
  "qnaList": [
    {
      "questionId": "q-001",
      "question": "Spring Boot에서 JPA를 사용할 때 N+1 문제를 어떻게 해결하셨나요?",
      "answer": "저는 N+1 문제를 해결하기 위해 fetch join을 사용했습니다."
    },
    {
      "questionId": "q-002",
      "question": "RESTful API 설계 시 고려했던 점은 무엇인가요?",
      "answer": "HTTP 메서드를 적절히 사용하고 URI를 명확하게 설계했습니다."
    }
  ]
}
```

###### **Response**

|    필드    |      타입      |   설명   |
| :------: | :----------: | :----: |
|  status  |    `str`     | 수행 결과  |
| feedback |    `str`     | 종합 평가  |
| results  | `list[dict]` | 질문별 결과 |
|  error   |    `dict`    | 에러 정보  |

**Result 항목**

|     필드      |  타입   |   설명   |
| :---------: | :---: | :----: |
| questionId  | `str` | 질문 식별자 |
| modelAnswer | `str` | 모범 답변  |
|  feedback   | `str` |  피드백   |

**200 OK**
```json
{
  "status": "success",
  "feedback": "전반적으로 기술적 이해도가 높습니다. JPA와 REST API에 대한 기본 개념을 잘 이해하고 있습니다.",
  "results": [
    {
      "questionId": "q-001",
      "modelAnswer": "N+1 문제는 fetch join, @EntityGraph, 또는 batch size 설정으로 해결할 수 있습니다.",
      "feedback": "fetch join을 언급한 점은 좋습니다. 다른 대안도 함께 설명하면 더 좋은 답변이 됩니다."
    },
    {
      "questionId": "q-002",
      "modelAnswer": "RESTful API 설계 시 리소스 중심 URI, 적절한 HTTP 메서드 사용, 상태 코드 활용 등을 고려해야 합니다.",
      "feedback": "기본적인 내용은 잘 답변하셨습니다. 상태 코드 활용도 언급하면 더 완성도 높은 답변이 됩니다."
    }
  ]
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

**500 Internal Server Error**
```json
{
  "status": "failed",
  "error": {
    "code": "Error Code",
    "message": "Error Message"
  }
}
```

### v3 (이력서 생성 희망 기업 추가)

#### 이력서 생성 (v1 확장)
`/api/v3/resume/generate`
###### **Request**

|     필드      |       타입        |            설명            |
| :---------: | :-------------: | :----------------------: |
|  repoUrls   |   `list[str]`   | 이력서 생성에 사용할 레포지토리 url 목록 |
|  position   |      `str`      |          희망 포지션          |
|   company   | `str` \| `null` |       희망 기업 (선택사항)       |
| githubToken |      `str`      |     Github OAuth 토큰      |
| callbackUrl |      `str`      |        결과 전송할 URL        |
```json
{
  "repoUrls": [
    "https://github.com/user/commit-web-backend",
    "https://github.com/user/chatbot-frontend"
  ],
  "position": "backend",
  "company": "kakao",
  "githubToken": "ghp_xxxxxxxxxxxx",
  "callbackUrl": "https://spring-server.com/api/v1/resume/callback"
}
```

###### **Response**

|  필드   |  타입   |  설명  |
| :---: | :---: | :--: |
| jobId | `str` | UUID |

**200 OK**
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

**500 Internal Server Error**
```json
{
  "status": "failed",
  "error": {
    "code": "Error Code",
    "message": "Error Message"
  }
}
```

###### **Callback**

|   필드   |   타입   |       설명       |
| :----: | :----: | :------------: |
| jobId  | `str`  |      UUID      |
| status | `str`  |     작업 결과      |
| resume | `dict` | 생성된 이력서 (성공 시) |
| error  | `dict` |  에러 정보(실패 시)   |

**성공 시**
```json
{
  "jobId": "550e8400-e29b-41d4-a716-446655440000",
  "status": "success",
  "resume": {
    "techStack": ["Java", "Spring Boot", "JPA", "TypeScript", "React"],
    "projects": [
      {
        "name": "commit-web-backend",
        "repoUrl": "https://github.com/user/commit-web-backend",
        "description": "RESTful API 기반 백엔드 서버 개발, JWT 인증 및 JPA를 활용한 데이터 관리 구현"
      },
      {
        "name": "chatbot-frontend",
        "repoUrl": "https://github.com/user/chatbot-frontend",
        "description": "실시간 채팅 UI 구현, 웹소켓을 활용한 메시지 송수신 기능 개발"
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
