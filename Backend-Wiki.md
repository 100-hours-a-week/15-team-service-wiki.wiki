# CommitMe Backend Wiki

### [🔗 CommitMe 바로가기](commit-me.com)
[Backend Repository](https://github.com/100-hours-a-week/15-team-service-be) <br />
[Chat backend Repository](https://github.com/100-hours-a-week/15-team-service-chat)

<br />

## 목차
> - [개발 일정](#개발-일정)
> - [컨벤션 룰](#컨벤션-룰)
> - [트러블 슈팅](#트러블-슈팅)
> - [ERD](#ERD)
> - [API](#API)
> - [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-CI/CD-파이프라인)
> - [코드 품질 관리 도구](#코드-품질-관리-도구)

<br />

## 개발 일정
| 기간 | 주요 작업 |
|------|-------------|
| 01/19 ~ 01/30 | [스프린트 1(V1 개발)](https://midnight-catcher-3a7.notion.site/1-2d17d817ab0a8168993ed4f4f270feeb?source=copy_link) |
| 02/02 ~ 02/06 | V1 운영 |
| 02/09 ~ 02/27 | [스프린트 2(V2 개발)](https://midnight-catcher-3a7.notion.site/2-2d17d817ab0a81e380bcc57912e48139?source=copy_link) |
| 03/02 ~ 03/06 | V2 운영 |
| 03/09 ~ 03/20 | [스프린트 3(V3 개발)](https://midnight-catcher-3a7.notion.site/3-2d17d817ab0a8196aa12d78fa3f2f532?source=copy_link) |

클릭 시 구체적인 스프린트 플랜을 확인하실 수 있습니다.

<br />

## 컨벤션 룰

### 1. 코드 스타일 가이드

### 1-1. EditorConfig 설정

설정 항목 | 값 | 설명
-- | -- | --
charset | utf-8 | 파일 인코딩을 UTF-8로 통일
end_of_line | lf | 줄바꿈 문자를 LF로 통일 (OS 간 충돌 방지)
indent_style | space | 들여쓰기에 탭 대신 스페이스 사용
insert_final_newline | true | 스페이스 4칸 들여쓰기
trim_trailing_whitespace | true | 파일 끝에 빈 줄 삽입
trim_trailing_whitespace | true | 줄 끝 공백 자동 제거
max_line_length | 120 | 한 줄 최대 120자 제한

### 2. CheckStyle 설정

항목 | 규칙
-- | --
클래스명 | UpperCamelCase 사용 (예: UserService, OrderController)
변수명 및 메서드명 | lowerCamelCase 사용 (예: getUserById, orderList)
상수명 | UPPER_SNAKE_CASE 사용 (예: MAX_RETRY_COUNT)
패키지명 | 소문자만 사용, 단어 구분 없이 연속 작성 (예: com.commitme.service)
탭 사용 | 탭 문자 사용 금지, 스페이스 4칸으로 대체
줄 바꿈 | 연산자 앞에서 줄 바꿈, 다음 줄은 들여쓰기 8칸
최대 라인 길이 | 120자 초과 금지
제어문 블록 {} | 단일 문장이라도 중괄호 필수 사용
연산자 배치 | 이항 연산자 양쪽에 공백 1칸 (예: a + b, x == y)
import 순서 | java → javax → org → com 순, 그룹 간 빈 줄 구분, wildcard import 금지
주석 스타일 | 클래스·메서드는 Javadoc(/** */), 인라인 설명은 // 사용

### 3. 커밋 메시지 컨벤션
> ** 커밋 메시지는 Type: message 형식을 따르며, 아래의 규칙을 따릅니다. **  

**제목 규칙**

- 형식은 `Type: 제목`을 사용합니다.
- Type 첫 글자는 대문자여야 합니다.
- 제목 끝에 마침표(.)를 사용하지 않습니다.
- 제목은 최소 5자 이상이어야 합니다.
- 전체 헤더는 72자를 초과하지 않아야 합니다.

타입 | 설명
-- | --
feat | 새로운 기능 추가
fix | 버그 수정
refactor | 기능 변경 없는 코드 리팩토링
styles | 코드 포맷팅, 세미콜론 누락 등 스타일 변경 (로직 무관)
build | 빌드 시스템 또는 외부 의존성 변경
chore | 그 외 자잘한 작업 (패키지 업데이트 등)
docs | 문서 추가 및 수정
test | 테스트 코드 추가 및 수정
deploy | 배포 관련 작업

#### 커밋 메시지 형식
<pre><code>Type: 제목

본문 (선택 사항)
</code></pre>

예시
<pre><code>
feat: 사용자 로그인 기능 추가

- 무상태(Stateless) 구조 유지를 위해 JWT 기반 인증 방식 적용
- AccessToken / RefreshToken 발급 로직 구현
- 토큰 만료 시 자동 갱신 처리 추가

Resolves: #42
</code></pre>

- 제목과 본문 사이에 반드시 빈 줄을 삽입하여야 합니다.
- 무엇을, 왜 변경했는지를 중심으로 작성합니다. 어떻게는 코드를 통해 설명합니다.
- 변경으로 인한 사이드 이펙트나 주의사항이 있다면 명시해야 합니다.

<br />

## 트러블 슈팅
- [[2026-02-15] 트러블슈팅-Redis 메시지 역직렬화 실패(LinkedHashMap 캐스팅 오류)](https://github.com/100-hours-a-week/15-team-service-wiki/issues/48)
- [[2026-02-16] 트러블슈팅-SSE 연결 시 406 발생 및 연결 수립 실패](https://github.com/100-hours-a-week/15-team-service-wiki/issues/49)
- [[2026-02-22] 트러블슈팅-SSE Async 재디스패치로 인한 401/403 재진입 로그 제거](https://github.com/100-hours-a-week/15-team-service-wiki/issues/50)
- [[2026-03-19] 트러블슈팅-Batch 삭제 작업 시 페이징 오프셋 사용으로 인한 삭제 누락 해결](https://github.com/100-hours-a-week/15-team-service-wiki/issues/85)
- [[2026-03-19] 트러블슈팅-프로덕션 Outbox RabbitMQ publish TimeoutException 이슈](https://github.com/100-hours-a-week/15-team-service-wiki/issues/89)
- [[2026-03-21] 트러블슈팅-스케줄러 스레드 블로킹으로 인한 Outbox RabbitMQ confirm 대기](https://github.com/100-hours-a-week/15-team-service-wiki/issues/90)

<br />

## ERD
> ERD 이미지 삽입

[ERD 페이지](https://github.com/100-hours-a-week/15-team-service-wiki/wiki/%5BBE%5D-ERD)
[ERD Cloud (작성 중)](https://www.erdcloud.com/d/fCfH9rQqNXPjAtYG2)

<br />

## API
1. [API 인증 흐름](API 인증 흐름 링크)
2. [API 응답 규격](응답 규격 링크)
3. [에러 메세지 목록](에러 목록 링크)

- [API 명세서 - Google Sheet](https://docs.google.com/spreadsheets/d/1JsrgAgVs8Fo7Fz9zryJ9MeqZxTijdXHMaHkTLxzco58/edit?usp=sharing)

<br />

## 배포 환경 및 CI/CD 파이프라인
> 관련 구성 및 파이프라인 설명 작성

<br />

## 코드 품질 관리 도구
> 예시 <br>

| 도구 | 역할 | 목적 |
|------|-------------|-------------|
| .editorconfig | 에디터별 코드 스타일 설정 통일 | IDE에 관계없이 들여쓰기, 인코딩, 줄바꿈 등 기본 포맷을 일관되게 유지 |
| Checkstyle | Java 코드 스타일 정적 분석 | 네이밍, 줄 길이, import 순서 등 컨벤션 위반을 빌드 단계에서 자동 검출 |
| JaCoCo | 테스트 커버리지 측정 | 단위 테스트가 얼마나 코드를 커버하는지 리포트로 시각화하여 품질 기준 충족 여부 확인 |
| Java Test Fixtures | 테스트용 공통 픽스처 모듈 관리 | 테스트 간 공유 객체(Mock, Stub 등)를 별도 모듈로 분리하여 중복 제거 및 재사용성 향상 |
| SonarQube | 종합 코드 품질 정적 분석 | 버그, 취약점, 코드 스멜, 중복 코드 등을 지속적으로 모니터링하여 전반적인 코드 품질 관리 |