# LIG VS — Cline for Visual Studio 2022 (17.0 and 17.12)

[한국어](README.ko.md) · **English**

> A VSIX port of [Cline](https://github.com/cline/cline) for Visual Studio 2022. The agent runtime is **not** reimplemented in C#: `@cline/sdk` runs in a Node sidecar while the extension provides the WebView2 UI, process lifecycle, named-pipe JSON-RPC and Visual Studio host adapters.

![Version](https://img.shields.io/badge/product-3.0.7-blue)
![Visual Studio](https://img.shields.io/badge/Visual%20Studio-2022%2017.0%20%7C%2017.12%2B-5C2D91)
![Runtime](https://img.shields.io/badge/runtime-VSIX%20%2B%20WebView2%20%2B%20Node-339933)
![Air-gapped](https://img.shields.io/badge/air--gapped-bundled%20runtimes-lightgrey)

| | |
|---|---|
| Extension name | `VS AI Agent (Cline Port)` |
| Target IDE | Visual Studio 2022, 17.0 line and 17.12+, amd64 |
| VSIX project | `src/extension/VsClineAgent.csproj` |
| Target framework | .NET Framework 4.8 (17.0 profile), 4.7.2 (17.12 profile) |

## Features

Cline-style chat inside Visual Studio: file read/edit/search, command execution, task history, change cards with VS diffs, tool-approval UI, follow-up questions, SDK checkpoints, MCP settings-file servers, rules/workflows/skills toggling and local hooks. Provider catalogs cover Ollama, LM Studio, LiteLLM, OpenAI-compatible endpoints, OpenRouter, Requesty, Groq and Vercel AI Gateway. For air-gapped use the WebView2 Fixed Version Runtime, Node runtime, SDK dependencies and NuGet packages are bundled in the VSIX or local packages.

**Implementation status** — *Working:* tool window, WebView2 UI, sidecar lifecycle, JSON-RPC, SDK sessions/history/events, approvals, workspace file tools (`.clineignore`-aware), change tracking, command host adapter, diagnostics under `%LOCALAPPDATA%\VsClineAgent\logs`. *Partial:* command execution vs. the VS terminal pane, checkpoints diff/undo, MCP (no marketplace/OAuth/resource listing), browser tools, OAuth-backed providers, worktree service, hooks/subagents/scheduled agents. *Not implemented:* first-class VS terminal integration, upstream-level file-change Review/Undo, Chrome-debugging browser actions, MCP marketplace and OAuth callback, worktree conflict recovery UX. Details: [`docs/PortFidelityGaps.md`](docs/PortFidelityGaps.md).

## Architecture

```mermaid
flowchart LR
  subgraph VS["Visual Studio 2022"]
    host[VSIX host<br/>src/extension] --> wv[WebView2 UI<br/>src/webview React/Vite]
    host --> adapters[VS host adapters<br/>files · diff · commands]
  end
  host <-- "named-pipe JSON-RPC" --> sc[Node sidecar<br/>src/sidecar + @cline/sdk]
  sc --> llm[(LLM provider / local Ollama)]
  sc --> mcp[(MCP servers)]
  pk[packaging/vs2022-17.0 and 17.12<br/>SDK · framework · manifest only] -.-> host
```

One shared source tree produces both VSIX variants; everything version-specific lives only under `packaging/vs2022-17.0/` and `packaging/vs2022-17.12/`.

```text
src/extension/  VSIX host and VS adapters      src/shared/   TypeScript shared by WebView and sidecar
src/sidecar/    Node sidecar + @cline/sdk      src/webview/  React/Vite WebView UI
packaging/      per-version manifests          contracts/    RPC contracts
artifacts/WebApp  generated, tracked on purpose (see docs/GeneratedArtifacts.md)
vendor/         local NuGet feed, optional WebView2 runtime      docs/  scripts/  tests/
```

## Quick start

```powershell
cd src/sidecar; npm install; npm run build
cd ../webview;  npm install; npm run build
cd ../..;       .\scripts\Build-VsixVariants.ps1 -Configuration Release
```

Outputs: `src/extension/bin/17.0/Release/VsClineAgent17.vsix` and `src/extension/bin/17.12/Release/VsClineAgent.vsix`. Install the VSIX, restart Visual Studio, open **View > AI Agent**, then choose a provider and model (e.g. local Ollama: base URL `http://localhost:11434/v1`, model `qwen3-coder:latest`). End users do not need Node.js; the VSIX ships its own runtime.

Air-gapped builds: run `.\scripts\Download-Packages.ps1` on a connected machine, and bundle WebView2 with `.\scripts\Bundle-WebView2Runtime.ps1 -SourceCab <cab>` (or `-SourceRuntime <dir>`); see [`docs/AirGapBuild.md`](docs/AirGapBuild.md). Verify before publishing with `scripts/Verify-Repository.ps1` (add `-RequireTrackedArtifacts` for WebView changes).

## Requirements

- Visual Studio 2022 17.x with the *Visual Studio extension development* workload
- .NET Framework 4.7.2 and 4.8 Developer Packs
- Node.js 22+ (development only); WebView2 Runtime or Fixed Version Runtime

## Contributing rules

See [`AGENTS.md`](AGENTS.md): this is the only feature-development source for both variants, shared behavior lives under `src/`, product version changes only in `packaging/ProductVersion.props`, and `legacy/` is read-only history.

## License and provenance

Derived from [Cline](https://github.com/cline/cline) (baseline recorded in [`docs/UpstreamBaseline.md`](docs/UpstreamBaseline.md)). This repository contains no LICENSE file of its own; check the upstream project's license terms before redistributing. Bundled third-party runtimes and NuGet packages under `vendor/` keep their own licenses.
