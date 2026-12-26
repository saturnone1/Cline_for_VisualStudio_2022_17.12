# LIG VS — Visual Studio 2022용 Cline (17.0 / 17.12)

**한국어** · [English](README.md)

> [Cline](https://github.com/cline/cline)을 Visual Studio 2022로 옮긴 VSIX 프로젝트입니다. 에이전트 런타임을 C#으로 다시 구현하지 않고, `@cline/sdk`를 Node 사이드카에서 실행하며 확장은 WebView2 UI, 프로세스 수명 관리, Named Pipe JSON-RPC, Visual Studio 호스트 어댑터를 제공합니다.

![Version](https://img.shields.io/badge/product-3.0.7-blue)
![Visual Studio](https://img.shields.io/badge/Visual%20Studio-2022%2017.0%20%7C%2017.12%2B-5C2D91)
![Runtime](https://img.shields.io/badge/runtime-VSIX%20%2B%20WebView2%20%2B%20Node-339933)
![Air-gapped](https://img.shields.io/badge/air--gapped-bundled%20runtimes-lightgrey)

| | |
|---|---|
| 확장 이름 | `VS AI Agent (Cline Port)` |
| 대상 IDE | Visual Studio 2022, 17.0 계열 및 17.12+, amd64 |
| VSIX 프로젝트 | `src/extension/VsClineAgent.csproj` |
| 대상 프레임워크 | .NET Framework 4.8(17.0 프로필), 4.7.2(17.12 프로필) |

## 주요 기능

Visual Studio 안의 Cline 스타일 채팅: 파일 읽기·편집·검색, 명령 실행, 작업 기록, VS diff를 여는 변경 카드, 도구 승인 UI, 후속 질문, SDK 체크포인트, MCP 설정 파일 서버, 규칙/워크플로/스킬 토글, 로컬 훅. 공급자 카탈로그는 Ollama, LM Studio, LiteLLM, OpenAI 호환 엔드포인트, OpenRouter, Requesty, Groq, Vercel AI Gateway를 다룹니다. 폐쇄망용으로 WebView2 Fixed Version Runtime, Node 런타임, SDK 의존성, NuGet 패키지를 VSIX 또는 로컬 패키지에 번들합니다.

**구현 상태** — *동작:* 도구 창, WebView2 UI, 사이드카 수명 관리, JSON-RPC, SDK 세션·기록·이벤트, 승인, 작업 공간 파일 도구(`.clineignore` 반영), 변경 추적, 명령 호스트 어댑터, `%LOCALAPPDATA%\VsClineAgent\logs` 진단. *부분:* VS 터미널 창과의 명령 실행 통합, 체크포인트 diff/되돌리기, MCP(마켓플레이스·OAuth·리소스 목록 미완), 브라우저 도구, OAuth 기반 공급자, 워크트리, 훅/서브에이전트/예약 에이전트. *미구현:* VS 터미널 창 통합, 업스트림 수준 파일 변경 검토·되돌리기, Chrome 디버깅 브라우저 동작, MCP 마켓플레이스·OAuth 콜백, 워크트리 충돌 복구 UX. 자세한 내용: [`docs/PortFidelityGaps.md`](docs/PortFidelityGaps.md).

## 구조

```mermaid
flowchart LR
  subgraph VS["Visual Studio 2022"]
    host[VSIX 호스트<br/>src/extension] --> wv[WebView2 UI<br/>src/webview React/Vite]
    host --> adapters[VS 호스트 어댑터<br/>파일 · diff · 명령]
  end
  host <-- "Named Pipe JSON-RPC" --> sc[Node 사이드카<br/>src/sidecar + @cline/sdk]
  sc --> llm[(LLM 공급자 / 로컬 Ollama)]
  sc --> mcp[(MCP 서버)]
  pk[packaging/vs2022-17.0, 17.12<br/>SDK · 프레임워크 · 매니페스트만] -.-> host
```

하나의 공통 소스 트리에서 두 VSIX 변형을 만들며, 버전별 차이는 `packaging/vs2022-17.0/`과 `packaging/vs2022-17.12/`에만 둡니다.

```text
src/extension/  VSIX 호스트와 VS 어댑터         src/shared/   WebView·사이드카 공용 TypeScript
src/sidecar/    Node 사이드카 + @cline/sdk      src/webview/  React/Vite WebView UI
packaging/      버전별 매니페스트               contracts/    RPC 계약
artifacts/WebApp  생성물이지만 의도적으로 추적(docs/GeneratedArtifacts.md)
vendor/         로컬 NuGet 피드, 선택형 WebView2 런타임      docs/  scripts/  tests/
```

## 빠른 시작

```powershell
cd src/sidecar; npm install; npm run build
cd ../webview;  npm install; npm run build
cd ../..;       .\scripts\Build-VsixVariants.ps1 -Configuration Release
```

결과: `src/extension/bin/17.0/Release/VsClineAgent17.vsix`, `src/extension/bin/17.12/Release/VsClineAgent.vsix`. VSIX를 설치하고 Visual Studio를 재시작한 뒤 **View > AI Agent**에서 공급자와 모델을 선택합니다(예: 로컬 Ollama는 Base URL `http://localhost:11434/v1`, 모델 `qwen3-coder:latest`). 최종 사용자는 Node.js를 설치할 필요가 없습니다.

폐쇄망 빌드: 인터넷 가능한 PC에서 `.\scripts\Download-Packages.ps1`를 실행하고 `.\scripts\Bundle-WebView2Runtime.ps1 -SourceCab <cab>`(또는 `-SourceRuntime <dir>`)로 WebView2를 번들합니다. [`docs/AirGapBuild.md`](docs/AirGapBuild.md)를 참고하십시오. 게시 전에는 `scripts/Verify-Repository.ps1`을 실행하고 WebView 변경 시 `-RequireTrackedArtifacts`를 추가합니다.

## 요구 환경

- *Visual Studio extension development* 워크로드가 있는 Visual Studio 2022 17.x
- .NET Framework 4.7.2 및 4.8 Developer Pack
- Node.js 22+(개발 전용), WebView2 Runtime 또는 Fixed Version Runtime

## 기여 규칙

[`AGENTS.md`](AGENTS.md) 참고: 이 저장소가 두 변형의 유일한 기능 개발 소스이며, 공통 동작은 `src/`에 두고, 제품 버전은 `packaging/ProductVersion.props`에서만 바꾸며, `legacy/`는 읽기 전용 기록입니다.

## 라이선스 및 출처

[Cline](https://github.com/cline/cline)에서 파생되었습니다(기준선은 [`docs/UpstreamBaseline.md`](docs/UpstreamBaseline.md)). 이 저장소에는 자체 LICENSE 파일이 없으므로 재배포 전에 업스트림 프로젝트의 라이선스 조건을 확인하십시오. `vendor/`의 서드파티 런타임과 NuGet 패키지는 각자의 라이선스를 따릅니다.
