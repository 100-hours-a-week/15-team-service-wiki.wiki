# GitHub 분석을 통한 개발자 취업준비 지원 서비스 📱 CommitMe

### 프로젝트 기간: 2025.12.22 ~ 2026.03.26 <br>
### [CommitMe 바로가기](commit-me.com)

<br>

##  목차
> - [프로젝트 소개](#프로젝트-소개)
> - [주요 기능](#주요-기능)
> - [팀원 소개](#팀원-소개)
> - [기술 스택](#기술-스택)
> - [개발 일정](#개발-일정)
> - [아키텍처 구조](#아키텍처-구조)
> - [API 명세서](#api-명세서)
> - [하위 위키 보기](#하위-위키-보기)

<br>

## 프로젝트 소개
- **서비스명**: CommitMe
- **목표**: GitHub 분석 기반으로 취업 준비의 방향성을 잡아주고, 이력서/면접연습 등으로 개발자 취준생들의 취업 경쟁력을 높여주기 위한 서비스

<br>

## 주요 기능
- 기능 1 : 사용자가 기여한 GitHub Repository들의 Commit log 기반 이력서 생성
- 기능 2 : 작성한 이력서 기반 면접 예상 시나리오 연습 (AI Agent)
- 기능 3 : AI 채팅을 통해 기존 이력서를 지속적으로 수정 및 개선
- 기능 4 : 지원기업 맞춤형 이력서 생성 및 면접 시나리오 제공

<br>

## 팀원 소개

| 이름 | 역할 | 주요 업무 |
|------------------|------|------------|
| day.hong(홍대의) | PM/클라우드 | - 기획 총괄 <br/> - 추가예정 |
| jun.bae(배준범) | 클라우드 | - 클라우드 아키텍처 설계 <br> - 추가예정 |
| joy.yoon(윤정온) | 클라우드 | - |
| theta.shin(신윤지) | 백엔드 | - 기획 <br/> - 이력서/알림/채팅 등의 비즈니스 로직 구현 <br /> - 메시징 시스템 적용을 통한 비동기 흐름 구현 |
| zero.ahn(안민영) | 백엔드 | - 기획 <br/> 비즈니스 로직 구현 (추가예정) |
| ned.hong(홍성진) | AI | 모델 구성 및 최적화 <br/> - 추가예정 |

<br>

## 기술 스택

| 분류 | 기술 |
|------|------|
| Frontend | JavaScript, React, TailwindCSS |
| Backend | Java, Spring Boot, Redis, Redis Pub/Sub, RabbitMQ, MySQL, MongoDB, Python, FastAPI |
| DevOps | GitHub Actions, Docker, Nginx, AWS |

<br>

## 개발 일정

| 기간 | 주요 작업 |
|------|-----------|
| 12/22 ~ 01/04 | 서비스 기획, 기술 검토 |
| 01/05 ~ 01/18 | 설계 (ERD, API, 인프라) 세팅 (Git, 서버, 디스콰이엇) |
| 01/19 ~ 02/01 | MVP 개발 |
| 02/02 ~ 02/08 | 1차 배포 및 출시 |
| 02/09 ~ 03/01 | V2 업데이트 개발 |
| 03/02 ~ 03/08 | 2차 업데이트 배포 |
| 03/09 ~ 03/22 | V3 업데이트 개발 |
| 03/23 ~ 03/26 | 3차 업데이트 배포 |

<br>

## 아키텍처 구조
> (이미지 첨부 예정)

<br>

## API 명세서
- [Google Sheet](https://docs.google.com/spreadsheets/d/1JsrgAgVs8Fo7Fz9zryJ9MeqZxTijdXHMaHkTLxzco58/edit?usp=sharing)

<br>

## ERD 설계
- [ERD Cloud](https://www.erdcloud.com/d/fCfH9rQqNXPjAtYG2)

<br>

## 하위 위키 보기
- [Frontend Wiki 바로가기](https://github.com/100-hours-a-week/15-team-service-wiki/wiki/Frontend-Wiki)
- [Backend Wiki 바로가기](https://github.com/100-hours-a-week/15-team-service-wiki/wiki/Backend-Wiki)