# DeskPet Harness

**음성 요청을 외부 업무의 실행과 확인 가능한 결과로 바꾸는 TypeScript 서비스입니다.** DeskPet의 온디바이스 파이프라인이 "PR 리뷰 요약해 줘"처럼 도구가 필요한 요청을 넘기면, Harness가 대상과 권한을 해석해 레몬클라우드 Eureka Process, GitHub, 그 밖의 MCP 도구로 작업을 수행합니다. 되돌리기 어려운 작업은 사용자 확인을 받은 뒤에만 실행하고, 실행 여부와 결과를 SQLite에 기록해 응답이 끊겨도 실제 상태를 다시 확인합니다.

> 한성대학교 기업연계 AI캡스톤디자인[A] 8팀 **DeskPet — Eureka Process 연동형 Headless 컴퓨팅 플랫폼**의 일부입니다. 전체 소개와 Jetson 실행은 [DeskPet Product](https://github.com/hansung-capstone-team-8-new-line/deskpet-product)에 있습니다.

## 하는 일

| 요청 | 처리 |
| --- | --- |
| **Eureka 업무 조작** | 조회·등록·완료·기한과 우선순위 변경, 보류·재개, 단계 추가·삭제·순서·시작·되돌리기·건너뛰기 등 24종 동작을 Eureka API로 직접 처리합니다. |
| **GitHub PR 검토** | 대상 PR과 현재 커밋을 확인해 변경 범위와 검토 상태를 요약합니다. 승인은 확인 질문을 거쳐 실행하고, 허용 목록 밖 저장소는 리뷰만 합니다. |
| **범용 도구 작업** | 클라우드 LLM이 요청을 해석하고, Agent Swarm이 Guide에 정의된 범위 안에서 MCP 도구를 직접 호출합니다. |
| **불명확한 발화** | 대화 맥락과 LLM Wiki를 참고해 의도를 다시 판단합니다. 정보가 부족하면 필요한 것만 묻고, 결과에 따라 Eureka 직접 처리·도구 작업·일상 대화로 넘깁니다. |
| **PR ↔ 업무 연결** | PR 제목·본문·브랜치의 `EU-업무번호`를 읽어 해당 단계 기록에 PR 주소를 자동으로 남깁니다. |

```mermaid
flowchart TD
    Pipeline["Swift 파이프라인"] <-->|"요청 · 질문 · 결과 · notice"| Server["인증된 WebSocket"]
    Server --> Direct["Eureka 직접 요청"]
    Server --> Triage["의도 해소"]
    Triage --> Swarm["Agent Swarm · MCP 도구"]
    Triage --> Talk["일상 대화로 재분기"]
    Swarm -->|"허가가 필요한 도구"| Permit["사용자 확인 대기"]
    Permit --> Swarm
    Direct --> Store["작업 기록 · 상태 투영 (SQLite)"]
    Swarm --> Store
    Store --> Server
    Store --> Web["웹 대시보드"]
    Talk --> Server
```

## 핵심 설계

**Guide 템플릿과 Agent Swarm.** 도구별 규칙은 `McpGuide` 템플릿으로 분리했습니다. GitHub는 첫 번째 구현이고, 등록되지 않은 MCP 서버는 기본 Guide로 연결됩니다. `SwarmCoordinator`가 작업을 나누고 각 `SwarmWorker`가 `@modelcontextprotocol/sdk`로 `tools/list`·`tools/call`을 직접 호출하므로, 중앙 서비스가 모든 도구 실행을 붙잡고 직렬화하지 않습니다. 병렬 묶음 조회처럼 직접 호출이 더 효율적인 경우에만 Fast-Path 어댑터를 씁니다. [LLM 연동](docs/llm-integration.md)

**필요한 곳에서만 묻는 안전 확인.** 사용자 허가는 Guide에 명시된 도구에만 요구합니다. 해당 Worker는 `PipelinePermissionQueue`에 확인 질문을 넣고 멈춰 있다가, 질문이 실제로 음성이나 화면으로 전달된 뒤(`question_delivered`) 받은 답변으로 재개합니다. 실행 직전에는 PR 상태와 head SHA를 다시 확인해, 확인받은 범위를 벗어나면 실행하지 않습니다.

**끊겨도 상태를 잃지 않는 실행 기록.** 쓰기 작업 전에 작업 ID를 SQLite 저널에 남겨 중복 제출을 막습니다. 응답이 사라지면 결과를 `unknown`으로 기록하고 읽기 조회로 실제 상태를 확인합니다. 음성 출력이 실패해도 업무 결과는 남습니다. [영속 저장소](docs/persistent-store.md)

**긴 작업의 비동기 처리.** 오래 걸리는 작업은 접수를 먼저 알리고 백그라운드에서 이어갑니다. 전체 고정 타임아웃 대신 진행이 멈췄을 때만 타임아웃을 내고, 중단된 작업 목록을 보고합니다. 결과는 notice로 파이프라인에 돌아가 원래 요청과 연결됩니다. [WebSocket 규약](docs/ws-protocol.md) · [파이프라인 연결](docs/pipeline-bridge.md)

## 웹 대시보드

Harness 서버가 대시보드도 함께 제공합니다.

- **현황**: 현재 업무 카드, 마감 리마인더, PR 연결, 확인 대기와 실행 결과
- **기록**: 세션별 발화, 라우팅 결과, 전달된 응답과 오류
- **Guide**: 공통·도구별 규칙과 기본 지시문 확인·편집, MCP Guide 규칙 추가
- **설정**: 연결, 승인 허용 저장소, Wi-Fi 연결, 업데이트(모든 DeskPet 저장소를 함께 받음)

[웹 UI](docs/web-ui.md)

## 실행

Node.js 22.13 이상과 pnpm 10이 필요합니다.

**모의 데이터로 둘러보기.** 가짜 GitHub·Eureka로 확인 대기, 성공, 실패, 결과 불명 상태를 재현합니다.

```sh
pnpm install --frozen-lockfile
pnpm web:fixture   # ws://127.0.0.1:8788, 보기 토큰 fixture-viewer-token-123
pnpm web:dev       # 다른 터미널에서 http://127.0.0.1:5173
```

**실제 서비스 연결.** `.env.example`을 `.env`로 복사해 `HARNESS_WS_TOKEN`, `GITHUB_TOKEN`, Eureka 인증값을 넣습니다. 클라우드 LLM은 `LLM_PROVIDER`로 Gemini 또는 OpenAI를 고릅니다. 쓰기 작업에는 SQLite 경로 `DESKPET_STORE_PATH`가 필요합니다. [환경 변수 예시](.env.example)

```sh
pnpm start --read-only   # 변경 요청을 막은 Harness + 대시보드 (127.0.0.1:8787)
pnpm start               # 쓰기 허용
```

Jetson에서 파이프라인·장치와 함께 띄우려면 [DeskPet Product](https://github.com/hansung-capstone-team-8-new-line/deskpet-product)의 `product.sh`를 사용하세요. Swift 쪽 연결 형식은 [파이프라인 연결 안내](docs/pipeline-handoff.md)에 있습니다.

| 소스 | 책임 |
| --- | --- |
| [packages/contracts](packages/contracts) · [packages/server](packages/server) | 메시지 스키마, WebSocket·HTTP, 파이프라인 변환 |
| [packages/harness](packages/harness) | Guide, Agent Swarm, 허가 큐, 작업 상태·영속화 |
| [packages/gateways](packages/gateways) · [packages/llm](packages/llm) | Eureka·GitHub 연결, LLM 공급자 |
| [packages/output](packages/output) · [packages/projector](packages/projector) | 출력 문구 검증, 업무 상태 투영 |
| [apps/web](apps/web) · [tests/e2e](tests/e2e) | 대시보드, 확인·중복·복구·연결 시나리오 |

`pnpm check`로 타입 검사, 린트, 테스트를 한 번에 실행합니다.

## 관련 저장소

| 저장소 | 역할 |
| --- | --- |
| [deskpet-product](https://github.com/hansung-capstone-team-8-new-line/deskpet-product) | Jetson 통합 실행 진입점 |
| [deskpet-pipeline](https://github.com/hansung-capstone-team-8-new-line/deskpet-pipeline) | 음성 런타임, 의도 라우터, 모듈 동시성 |
| **deskpet-harness** | Eureka·GitHub·MCP 도구 연동, 안전 확인, 웹 대시보드 |
| [deskpet-hardware](https://github.com/hansung-capstone-team-8-new-line/deskpet-hardware) | 장치 데몬, 표정·귀·오디오, 회로·케이스 설계 |

## 팀

한성대학교 기업연계 AI캡스톤디자인[A] 8팀 뉴라인 · 지도교수 오세종 · 산업체 멘토 레몬클라우드

| 이름 | 담당 |
| --- | --- |
| 손한솔 (팀장) | DeskPet Pipeline, 라우터 모델 학습, Target First 데이터 생성, 3단계 컨텍스트 분리, Harness MCP 범용화, Agent Swarm |
| 김도헌 | LLM Harness, Eureka API·GitHub MCP 게이트웨이, 웹 프론트엔드, LLM Wiki |
| 박종하 | 하드웨어, 회로, 3D 프린팅, 장치 제어 런타임, UI/UX |
