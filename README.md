# ResumeBot — AI 이력서·면접 도우미

![Next.js](https://img.shields.io/badge/Next.js%2016-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React%2019-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin%202.3-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot%204.0-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Python](https://img.shields.io/badge/Python%203.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Google ADK](https://img.shields.io/badge/Google%20ADK%202.0-4285F4?style=for-the-badge&logo=google&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Keycloak](https://img.shields.io/badge/Keycloak-4D4D4D?style=for-the-badge&logo=keycloak&logoColor=white)

이력서를 AI와 대화하며 다듬고, 커버레터를 쓰고, 모의 면접까지 한 자리에서 준비하는 **풀스택 AI 서비스**입니다. 이 저장소는 프로젝트 전체를 소개하고, 프론트엔드·백엔드·AI 에이전트 저장소를 연결하는 대표 저장소입니다.

## 한눈에

사용자는 기존 이력서를 올려 AI의 분석을 받고, 채팅으로 내용을 고쳐 나갑니다. 완성한 이력서는 PDF·이미지로 내보내고, 지원할 회사에 맞춘 커버레터와 직무별 모의 면접까지 이어서 할 수 있습니다. 프론트엔드(Next.js)·백엔드(Kotlin/Spring WebFlux)·AI 에이전트(Python/Google ADK)를 독립 서비스로 나누고, Keycloak SSO로 인증을 처리하는 **리액티브 마이크로서비스 아키텍처**로 구성했습니다.

![업로드한 이력서를 분석하고 보강 질문을 던지는 화면](docs/screenshots/04-resume-analysis.png)

<p align="center"><sub>이력서를 올리면 AI가 구조를 분석하고, 빠진 내용을 되묻는 것으로 대화가 시작됩니다</sub></p>

## 주요 기능

- **이력서 개선** — AI가 이력서를 읽고 부족한 부분을 되묻습니다. 이력서 상태에 따라 2~5개의 보강 질문을 만들고, 답변을 반영해 STAR 방법론과 ATS 기준에 맞춰 문장을 다시 씁니다.
- **AI 커버레터** — 지원 회사·직무 정보를 매칭해 맞춤형 자기소개서를 생성하고 검증합니다.
- **모의 면접** — 직무에 맞춘 질문으로 면접을 진행하고, 답변마다 코칭과 종합 피드백을 제공합니다(사람이 답하고 AI가 되묻는 HITL 대화형).
- **문서 내보내기** — 완성한 이력서를 PDF·PNG·TXT로 저장합니다.

### 화면

**이력서 개선 — 대화형 인터뷰**

이력서에 적힌 내용을 근거로 묻고, 답변을 문장에 녹입니다.

![이력서 인터뷰 화면](docs/screenshots/05-resume-interview.png)

**모의 면접 — 종합 리포트**

답변마다 코칭이 붙고, 마지막에 영역별 강점·보완점을 정리합니다.

![면접 종합 피드백 화면](docs/screenshots/14-interview-feedback.png)

**AI 커버레터**

채용공고의 요구 역량을 이력서 경험과 맞춰 작성합니다.

![커버레터 생성 결과](docs/screenshots/11-cover-letter-result.png)

**문서 내보내기**

PDF·PNG·TXT 중 필요한 형식으로 내려받습니다.

![내보내기 화면](docs/screenshots/09-export.png)

<details>
<summary><b>완성된 이력서 전문 보기</b></summary>

섹션별 에이전트가 병렬로 생성한 결과를 조립하고, 품질 검증을 통과한 이력서입니다.

![완성된 이력서 전문](docs/screenshots/08-resume-detail.png)

</details>

<details>
<summary><b>나머지 화면 보기</b> — 랜딩 · 대시보드 · 업로드 · 생성 완료 · 이력서 목록 · 커버레터 입력 · 면접 시작</summary>

랜딩

![랜딩](docs/screenshots/01-landing.png)

대시보드

![대시보드](docs/screenshots/02-dashboard.png)

이력서 업로드

![이력서 업로드](docs/screenshots/03-upload.png)

생성 완료 — 품질 점수와 개선 제안

![이력서 생성 완료](docs/screenshots/06-resume-result.png)

이력서 목록

![이력서 목록](docs/screenshots/07-resume-list.png)

커버레터 입력

![커버레터 입력](docs/screenshots/10-cover-letter-form.png)

면접 유형 선택

![면접 시작](docs/screenshots/12-interview-start.png)

답변별 코칭

![면접 코칭](docs/screenshots/13-interview-coaching.png)

</details>

## 시스템 아키텍처

브라우저 UI는 백엔드를 직접 부르지 않습니다. 모든 요청은 Next.js 안의 BFF 프록시를 거칩니다. BFF가 로그인 세션을 확인하고 Keycloak 토큰을 백엔드 요청에 주입하면, 백엔드(resume-core)가 AI 에이전트 응답을 SSE로 실시간 중계합니다.

```mermaid
flowchart TB
    User([사용자])
    subgraph Client["resume-client · Next.js 16"]
        UI["React 19 UI"]
        BFF["BFF 프록시<br/>(세션 검증 · 토큰 주입)"]
    end
    KC[("Keycloak<br/>SSO · JWT")]
    subgraph Core["resume-core · Spring WebFlux"]
        HEX["헥사고날 아키텍처<br/>유스케이스 · 포트 · 어댑터"]
    end
    subgraph Agent["resume-adk-agent · Google ADK 2.0"]
        WF["그래프 Workflow<br/>resume_upgrade · cover_letter · interview"]
    end
    DB[("PostgreSQL<br/>R2DBC")]
    Gemini[["Google Gemini"]]

    User -->|"로그인"| KC
    User --> UI
    UI --> BFF
    BFF -->|"Bearer JWT"| HEX
    HEX <-->|"HTTP · SSE"| WF
    WF -.-> Gemini
    HEX --> DB
    BFF -.->|"SSE 스트리밍"| UI
    KC -.->|"JWT 검증"| HEX
```

1. **로그인** — 사용자는 Keycloak SSO로 인증하고, Next.js(NextAuth)가 토큰을 세션에 담습니다.
2. **요청** — UI 호출은 BFF 프록시를 거치며, BFF가 로그인 세션을 확인하고 Keycloak 토큰을 백엔드 요청에 주입합니다.
3. **중개** — resume-core가 요청을 받아 AI 에이전트 세션을 만들고 응답을 SSE로 중계합니다.
4. **AI 처리** — resume-adk-agent가 그래프 Workflow로 이력서/커버레터/면접을 처리하고 Gemini를 호출합니다.
5. **저장·스트리밍** — 결과는 PostgreSQL(R2DBC)에 저장되고, SSE로 프론트에 실시간 전달됩니다.

## 기술 스택

| 계층 | 저장소 | 핵심 기술 |
|------|--------|-----------|
| 프론트엔드 | [resume-client](https://github.com/samhyun/resume-client) | Next.js 16 · React 19 · TypeScript · Tailwind CSS · NextAuth + Keycloak · SSE · BFF |
| 백엔드 | [resume-core](https://github.com/samhyun/resume-core) | Kotlin 2.3 · JDK 25 · Spring Boot 4.0 (WebFlux) · Project Reactor · R2DBC/PostgreSQL · Flyway · Thymeleaf + wkhtmltopdf |
| AI 에이전트 | [resume-adk-agent](https://github.com/samhyun/resume-adk-agent) | Python 3.11+ · Google ADK 2.0 (그래프 Workflow) · Gemini 2.5 Flash · Pydantic |
| 인증 | Keycloak (비공개) | Keycloak SSO · 커스텀 User Storage SPI (Kotlin) · Keycloakify 테마 |

## 저장소 구성

코드는 아래 세 공개 저장소에서 각각 관리합니다. 이 대표 저장소에는 프로젝트 설명과 스크린샷만 두며, 인증(Keycloak) 계층은 비공개 저장소라 아키텍처 설명에만 포함합니다.

### [resume-client](https://github.com/samhyun/resume-client) — 프론트엔드
AI와 대화하며 이력서를 다듬는 웹 클라이언트. BFF가 세션 검증과 백엔드 인증 헤더 구성을 맡고, SSE 응답을 타이핑 애니메이션으로 렌더링합니다.

### [resume-core](https://github.com/samhyun/resume-core) — 백엔드
사용자와 AI 에이전트 사이를 중개하는 리액티브 백엔드. 헥사고날 아키텍처와 WebFlux + R2DBC 기반 데이터 처리를 적용하고, 이력서 CRUD·문서 내보내기를 담당합니다.

### [resume-adk-agent](https://github.com/samhyun/resume-adk-agent) — AI 에이전트
Google ADK 2.0 그래프 Workflow 기반 대화형 에이전트 3종(이력서 개선·커버레터·모의 면접). HITL과 병렬 섹션 생성을 활용합니다.

### 인증 (Keycloak) — 비공개
Keycloak SSO로 로그인을 처리하고, 커스텀 User Storage Provider SPI(Kotlin)로 외부 사용자 스토어를 연동합니다. 로그인 UI는 Keycloakify(React) 테마로 커스터마이징했습니다.

## 로컬에서 실행

세 공개 저장소를 각각 클론합니다.

```bash
git clone https://github.com/samhyun/resume-core.git
git clone https://github.com/samhyun/resume-adk-agent.git
git clone https://github.com/samhyun/resume-client.git
```

각 서비스는 독립 실행되며, 상세 절차는 저장소별 README를 참고하세요. 권장 실행 순서는 다음과 같습니다.

1. **Keycloak** — SSO/인증 서버 기동
2. **[resume-core](https://github.com/samhyun/resume-core#로컬-개발)** — 백엔드 API (`./gradlew bootRun`, 기본 8081)
3. **[resume-adk-agent](https://github.com/samhyun/resume-adk-agent#시작하기)** — AI 에이전트 (`adk api_server agents/`, 기본 8000)
4. **[resume-client](https://github.com/samhyun/resume-client#시작하기)** — 프론트엔드 (`pnpm dev`, 기본 3000)

> [!NOTE]
> 전체 UI 흐름을 실행하려면 PostgreSQL, Gemini API 접근 권한, Keycloak realm과 클라이언트 설정이 필요합니다. Keycloak 구현과 설정은 비공개 저장소에 있어 이 저장소만으로 로그인 환경까지 그대로 재현되지는 않습니다. 세 공개 서비스의 설치, 빌드, 테스트 방법과 환경변수는 각 README에서 확인할 수 있습니다.

## 기술적으로 신경 쓴 점

- **헥사고날 아키텍처 (resume-core)** — 유스케이스가 포트(인터페이스)에만 의존하도록 구성해, 외부 시스템을 갈아끼워도 비즈니스 로직은 건드리지 않습니다.
- **리액티브 I/O와 블로킹 작업 격리** — Spring WebFlux + R2DBC로 API와 DB 구간을 `Mono`/`Flux` 파이프라인으로 연결했습니다. 문서 렌더링과 외부 프로세스 실행은 `boundedElastic` 스케줄러로 분리해 이벤트 루프를 막지 않도록 했습니다.
- **ADK 그래프 Workflow + HITL** — 분기·재시도·병렬 실행에서도 입력이 흔들리지 않도록 LLM 노드에 이전 결과를 명시적으로 주입하고, 사람 개입 지점(HITL)에서 워크플로를 멈췄다 재개합니다. 중간 산출물은 사용자에게 숨깁니다.
- **섹션 병렬 생성 + 품질 검증 루프** — 이력서를 경력·기술·프로젝트 등 섹션으로 나눠 에이전트가 동시에 씁니다. 결과를 합치는 단계는 LLM 없이 순수 함수로 처리해 불필요한 호출을 줄였습니다. 완성본은 validator가 점수를 매겨 기준에 못 미치면 개선 제안과 함께 다시 생성합니다.
- **BFF 인증 중개** — 브라우저의 API 호출은 Next.js 프록시를 거칩니다. 프록시가 세션을 검증하고 Keycloak 토큰을 백엔드 요청에 주입합니다.
- **SSE 실시간 스트리밍** — 서버는 완성 문장을 SSE로 보내고, 클라이언트가 한 글자씩 그려 대화하는 느낌을 만듭니다.
- **인증·소유권 보안** — 사용자 식별자는 요청 본문이 아니라 JWT의 `sub` 클레임에서만 파생해 사칭을 막고, 리소스 접근 시 소유권을 검증합니다.

## License

[MIT](LICENSE)
