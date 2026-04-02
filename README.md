# Claude Code Source Snapshot

> This repository contains a Claude Code source snapshot for educational and defensive security research. It is **not affiliated with, endorsed by, or maintained by Anthropic**.

---

## Quick Start

### Prerequisites

- [Bun](https://bun.sh) runtime
- Node.js 18+ (optional, Bun is preferred)

### Install Dependencies

```bash
bun install
```

### Start

```bash
bun dev
```

This launches the interactive REPL (terminal UI). The entry point is `src/dev-entry.ts`, which scans for missing imports and routes to `src/main.tsx` when all dependencies are resolved.

### Other Commands

```bash
bun start        # same as bun dev
bun dev --help   # show available flags
bun dev --version # show version
```

---

## How the Snapshot Became Accessible

[Chaofan Shou (@Fried_rice)](https://x.com/Fried_rice) publicly noted that Claude Code source material was reachable through a `.map` file exposed in the npm package:

> **"Claude code source code has been leaked via a map file in their npm registry!"**
>
> — [@Fried_rice, March 31, 2026](https://x.com/Fried_rice/status/2038894956459290963)

The published source map referenced unobfuscated TypeScript sources hosted in Anthropic's R2 storage bucket.

---

## Project Overview

Claude Code is Anthropic's CLI for interacting with Claude from the terminal to perform software engineering tasks.

- **Language**: TypeScript
- **Runtime**: Bun
- **Terminal UI**: React + [Ink](https://github.com/vadimdemedes/ink)
- **Scale**: ~1,900 files, 512,000+ lines of code

### Directory Structure

```
src/
├── main.tsx                 # Entrypoint (Commander.js CLI)
├── commands.ts              # Command registry
├── tools.ts                 # Tool registry
├── QueryEngine.ts           # LLM query engine
├── commands/                # Slash commands (~50)
├── tools/                   # Agent tools (~40)
├── components/              # Ink UI components (~140)
├── services/                # External service integrations
├── bridge/                  # IDE / remote-control bridge
├── coordinator/             # Multi-agent coordinator
├── plugins/                 # Plugin system
├── skills/                  # Skill system
└── ...
```

### Tech Stack

| Category | Technology |
|---|---|
| Runtime | [Bun](https://bun.sh) |
| Language | TypeScript (strict) |
| Terminal UI | React + [Ink](https://github.com/vadimdemedes/ink) |
| CLI Parsing | Commander.js |
| Schema Validation | Zod v4 |
| Code Search | ripgrep |
| Protocols | MCP, LSP |
| API | Anthropic SDK |
| Telemetry | OpenTelemetry + gRPC |
| Feature Flags | GrowthBook |
| Auth | OAuth 2.0, JWT, macOS Keychain |

---

## Research Disclaimer

- This is an **educational and defensive security research archive**.
- The original Claude Code source remains the property of **Anthropic**.
- This repository is **not affiliated with Anthropic** in any way.
