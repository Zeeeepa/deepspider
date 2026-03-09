# CODEBASE ANALYSIS: DeepSpider (智能爬虫工程平台)
Generated: 2026-03-09
Analyst: Claude (parallel 9-agent exploration)

---

## 1. Repository Topology

### Top-Level Directory Tree (annotated)

```
deepspider/                          # Root — npm package (v0.5.0, MIT)
├── bin/
│   └── cli.js                       # CLI entrypoint — command routing (version/help/config/update/fetch/agent)
├── src/                             # 136 JS source files — main application code
│   ├── agent/                       # AI Agent system (core orchestration layer)
│   │   ├── index.js                 # DeepSpider Agent factory — middleware stack composition
│   │   ├── run.js                   # Agent runtime — REPL loop + browser CDP message handling
│   │   ├── setup.js                 # Configuration validation (API key, model, base URL)
│   │   ├── logger.js                # Logging utility
│   │   ├── sessions.js              # Thread-based session management with checkpointing
│   │   ├── ai/                      # Ollama local model support
│   │   ├── cache/                   # Query result caching with similarity scoring
│   │   ├── callbacks/               # Stream event callbacks (real-time output)
│   │   ├── core/                    # PanelBridge, RetryManager, StreamHandler
│   │   ├── errors/                  # ErrorClassifier, SpiderError — typed error system
│   │   ├── middleware/              # 9 custom middleware modules (report, filterTools, subagent, recovery, guard, validation, memoryFlush, toolAvailability, subagentSessionManager)
│   │   ├── prompts/                 # System prompts (baseline + specialized: fullAnalysis, trace, decrypt, extract)
│   │   ├── router/                  # Complexity-based request routing
│   │   ├── rules/                   # Rule engine + patterns
│   │   ├── skills/                  # Domain skills with evolved versions (config.js, evolve.js)
│   │   ├── subagents/               # 4 subagents: crawler, reverse, captcha, anti-detect
│   │   └── tools/                   # 90+ tools organized by category (33 files)
│   │       ├── ai/                  # AI analysis tools (analyze, encryption, crawler)
│   │       ├── http/                # HTTP tools (smartFetch, httpFetch)
│   │       └── [24 other tool files]
│   ├── analyzer/                    # Static code analysis layer
│   │   ├── ASTAnalyzer.js           # Babel-based AST traversal
│   │   ├── CallStackAnalyzer.js     # Function dependency analysis
│   │   ├── EncryptionAnalyzer.js    # Encryption pattern identification
│   │   └── Deobfuscator.js          # Code deobfuscation utilities
│   ├── browser/                     # Browser automation layer (Patchright + CDP)
│   │   ├── client.js                # BrowserClient — Patchright lifecycle, CDP binding
│   │   ├── cdp.js                   # CDP session wrapper
│   │   ├── EnvBridge.js             # Environment bridge
│   │   ├── defaultHooks.js          # Default injection scripts for data capture
│   │   ├── collector.js             # Data collection coordinator
│   │   ├── collectors/              # RequestCryptoLinker, ResponseSearcher, ScriptCollector
│   │   ├── hooks/                   # Runtime data capture hooks
│   │   ├── interceptors/            # NetworkInterceptor, ScriptInterceptor, AntiDebugInterceptor
│   │   └── ui/                      # Browser panel UI (analysisPanel, selector, confirmDialog)
│   ├── cli/                         # CLI command layer
│   │   ├── config.js                # Config re-export
│   │   └── commands/                # version, help, config, update, fetch
│   ├── config/                      # Configuration management
│   │   ├── settings.js              # Env → file → defaults hierarchy
│   │   ├── paths.js                 # Unified path constants (~/.deepspider/)
│   │   ├── index.js                 # Config exports
│   │   ├── patterns/crypto.js       # Cryptography pattern database
│   │   └── profiles/               # Browser fingerprint profiles (Chrome, Firefox, Safari JSON)
│   ├── core/                        # Infrastructure
│   │   ├── Sandbox.js               # isolated-vm execution environment (128MB default)
│   │   ├── PatchGenerator.js        # Code patch generation
│   │   └── EnvMonitor.js            # Environment variable monitoring
│   ├── env/                         # Browser environment simulation
│   │   ├── HookBase.js              # Hook base class
│   │   ├── CryptoHook.js            # CryptoJS/RSA hook injection
│   │   ├── NetworkHook.js           # Network monitoring hooks
│   │   ├── AsyncHook.js             # Promise/async tracking
│   │   ├── CookieHook.js            # Cookie access interception
│   │   ├── AntiAntiDebug.js         # Counter-anti-debugging
│   │   ├── EnvCodeGenerator.js      # Hook script code generation
│   │   ├── EnvDumper.js             # Environment serialization
│   │   ├── EnvExtractor.js          # Environment extraction
│   │   ├── BrowserAPIList.js        # Browser API enumeration
│   │   └── modules/                 # DOM, BOM, WebAPI mocks (location, navigator, fetch, xhr, storage, etc.)
│   ├── mcp/
│   │   └── server.js                # MCP server (stdio transport) — exposes allTools
│   ├── store/                       # Data persistence layer
│   │   ├── DataStore.js             # Centralized store (727 lines) — site-based, dedup, cleanup
│   │   ├── Store.js                 # High-level store abstraction
│   │   └── Validator.js             # Data validation
│   └── index.js                     # Library main entry — exports agent, tools, subagents, core modules
├── test/                            # 8 test files + 14 obfuscation samples
│   ├── *.test.js                    # analyze, envdump, flow, hooks, plugin, refactor, samples, webcrack
│   └── samples/                     # v1_ob_basic.js through v12_polymorphic.js
├── .github/workflows/
│   └── publish.yml                  # CI/CD: pnpm install → lint → npm publish (on v* tag)
├── package.json                     # v0.5.0, 19 dependencies, Node.js >=18
├── CLAUDE.md                        # Comprehensive developer guide for AI assistants
├── AGENTS.md                        # Trellis AI collaborator instructions
├── README.md / README_EN.md         # Public documentation (Chinese + English)
├── .env.example                     # Environment variable template
└── eslint.config.js                 # ESLint v9 flat config
```

### Architectural Layers

| Layer | Directory | Purpose | Dependencies |
|-------|-----------|---------|-------------|
| **CLI** | `bin/`, `src/cli/` | User-facing command interface | → Agent, Config |
| **Agent** | `src/agent/` | AI orchestration, middleware, tools, subagents | → Browser, Store, Analyzer, Core, Config |
| **Browser** | `src/browser/` | Patchright automation, CDP interception, UI | → Store |
| **Store** | `src/store/` | Data persistence, deduplication, cleanup | → Config (paths) |
| **Analyzer** | `src/analyzer/` | Static AST analysis, encryption detection | Independent |
| **Core** | `src/core/` | Sandbox (isolated-vm), patches, monitoring | → Env |
| **Env** | `src/env/` | Browser environment simulation + hooks | Independent |
| **Config** | `src/config/` | Settings, paths, patterns, profiles | Independent |
| **MCP** | `src/mcp/` | MCP protocol server for external integration | → Agent (tools) |

**Ambiguous/Redundant directories:** None identified. Clean separation across all layers.


---

## 2. Entrypoints & Execution Flows

### Entrypoint 1: CLI (`bin/cli.js`)

**Trigger:** `deepspider [command] [args]`

**Control Flow:**
1. `import 'dotenv/config'` → load `.env` file
2. Parse `process.argv` → route to command handler
3. Routes:
   - `--version/-v` → `src/cli/commands/version.js` → reads `package.json` version
   - `--help/-h` → `src/cli/commands/help.js` → displays usage
   - `config [sub]` → `src/cli/commands/config.js` → get/set/list/reset/path
   - `fetch <url>` → `src/cli/commands/fetch.js` → cycletls lightweight HTTP
   - `update` → `src/cli/commands/update.js` → npm registry check
   - `[URL]` or no args → **Agent Mode** (default path below)

### Entrypoint 2: Agent Mode (`src/agent/run.js :: init()`)

**Trigger:** `deepspider https://example.com` or bare `deepspider`

**Control Flow:**
1. **Parse args** → extract URL, `--persist`, `--resume`, `--debug` flags
2. **Validate config** → `ensureConfig()` checks API key, model
3. **Create agent** → `createDeepSpiderAgent()` assembles 17-middleware stack
4. **Launch browser** (if URL provided):
   - `BrowserClient.launch()` → Patchright chromium (headless=false)
   - Register CDP binding `__deepspider_send__`
   - Inject default hooks via `context.addInitScript()`
   - `setupPage()` → NetworkInterceptor + ScriptInterceptor + AntiDebugInterceptor
   - Navigate to target URL
5. **Session management** → check for existing sessions, restore if `--resume`
6. **Interaction loop** (dual-source):
   - **Browser CDP messages** → `onMessage(data)` → types: analysis, generate-config, chat, choice, confirm-result, resume
   - **CLI readline** → user types in terminal → enriched with browser context → streamed to agent

**Lifecycle hooks:**
- **Startup:** dotenv → config validation → agent creation → browser launch → hook injection
- **Teardown:** browser cleanup → CDP session detach → process exit

### Entrypoint 3: MCP Server (`src/mcp/server.js`)

**Trigger:** External MCP client (e.g., Claude Code) connects via stdio

**Control Flow:**
1. Create `Server` instance (name: 'deepspider', version: '1.0.0')
2. Register `ListToolsRequestSchema` handler → map allTools to MCP tool definitions
3. Register `CallToolRequestSchema` handler → look up tool → `tool.invoke(args)`
4. Start `StdioServerTransport` → listen for MCP protocol messages

### Entrypoint 4: Library Import (`src/index.js`)

**Trigger:** `import { createDeepSpiderAgent } from 'deepspider'`

**Exports:** `createDeepSpiderAgent`, `allTools`, `allSubagents`, `Sandbox`, `PatchGenerator`, analyzers, `BrowserClient`, `Store`

### Dead/Unreachable Entrypoints

None identified. All entrypoints are registered and reachable.

---

## 3. Data Flows & Architecture Diagrams

### 3a. Component Diagram (text)

```
┌─────────────────────────────────────────────────────────────────┐
│                        CLI (bin/cli.js)                          │
└───────────────────────────────┬─────────────────────────────────┘
                                │
                    ┌───────────▼──────────┐
                    │   Agent Orchestrator  │
                    │  (src/agent/index.js) │
                    │   17 middlewares      │
                    │   LangChain + Claude  │
                    └───┬────────┬─────┬───┘
                        │        │     │
          ┌─────────────▼─┐  ┌──▼───┐ │  ┌──────────────┐
          │ BrowserClient  │  │ 90+  │ │  │  4 Subagents  │
          │  (Patchright)  │  │Tools │ │  │  crawler      │
          │  CDP Binding   │  └──┬───┘ │  │  reverse      │
          └───┬───┬───┬────┘     │     │  │  captcha      │
              │   │   │          │     │  │  anti-detect   │
    ┌─────────▼┐ ┌▼──┐ ┌▼────┐  │     │  └──────────────┘
    │ Network  │ │Scr│ │Anti │  │     │
    │Intercept │ │ipt│ │Dbg  │  │     │
    └────┬─────┘ └─┬─┘ └─────┘  │     │
         │         │             │     │
    ┌────▼─────────▼─────────────▼─────▼──────┐
    │            DataStore (src/store/)         │
    │  Site-based storage, dedup, cleanup       │
    │  ~/.deepspider/data/sites/{hostname}/     │
    └─────────────────────────────────────────┘
```

### 3b. Sequence Diagram — Primary Use-Case: Website Analysis & Crawler Generation

```
User                CLI            Agent           BrowserClient       DataStore
  │                  │               │                  │                 │
  │─deepspider URL──▶│               │                  │                 │
  │                  │──init()──────▶│                   │                 │
  │                  │               │──launch()────────▶│                 │
  │                  │               │                   │─startSession()─▶│
  │                  │               │                   │─addInitScript()─│
  │                  │               │                   │─setupPage()─────│
  │                  │               │                   │  (CDP binding)  │
  │                  │               │◀─page ready───────│                 │
  │                  │               │──navigate(URL)───▶│                 │
  │                  │               │                   │                 │
  │ (browse, login, trigger APIs)    │                   │                 │
  │                  │               │     ◀─CDP events──│                 │
  │                  │               │                   │──saveResponse()▶│
  │                  │               │                   │──saveScript()──▶│
  │                  │               │                   │                 │
  │─"analyze this"──▶│──chatStream()▶│                   │                 │
  │                  │               │─getSiteList()──────────────────────▶│
  │                  │               │─getRequestList()───────────────────▶│
  │                  │               │─analyze_js_source()                 │
  │                  │               │─understand_encryption()             │
  │                  │               │─delegate_to(crawler-subagent)       │
  │                  │               │   └─generate_full_crawler()         │
  │                  │               │   └─artifact_save(crawler.py)       │
  │◀──stream output──│◀─────────────│                   │                 │
  │ (Python crawler)  │               │                   │                 │
```

### 3c. Sequence Diagram — Secondary Use-Case: Lightweight HTTP Fetch

```
User               CLI              cycletls
  │                 │                   │
  │─fetch <URL>────▶│                   │
  │                 │──smartFetch()─────▶│
  │                 │                   │─TLS fingerprint spoof
  │                 │                   │─HTTP request
  │                 │◀─response─────────│
  │◀─JSON output────│                   │
```

### Data Entry/Exit Points

| Entry | Source | Handler |
|-------|--------|---------|
| HTTP requests | Browser CDP `Network.requestWillBeSent` | `NetworkInterceptor.onRequest()` |
| HTTP responses | Browser CDP `Network.loadingFinished` | `NetworkInterceptor.onLoadingFinished()` |
| JS scripts | Browser CDP `Debugger.scriptParsed` | `ScriptInterceptor.onScriptParsed()` |
| CLI input | `process.stdin` (readline) | `src/agent/run.js` REPL loop |
| Browser panel | CDP binding `__deepspider_send__` | `BrowserClient.onMessage()` |
| Environment | `.env`, `process.env`, `~/.deepspider/config/settings.json` | `src/config/settings.js` |

| Exit | Destination | Handler |
|------|-------------|---------|
| Responses JSON | `~/.deepspider/data/sites/{host}/responses/` | `DataStore.saveResponse()` |
| Scripts JS | `~/.deepspider/data/sites/{host}/scripts/` | `DataStore.saveScript()` |
| Reports MD | `~/.deepspider/output/reports/` | `saveAnalysisReport()` tool |
| Crawler code | `~/.deepspider/output/` | `artifact_save()` tool |
| Stream output | `process.stdout` | `StreamHandler` → readline |

### Unvalidated Data Flows

- **CDP binding payloads** (`__deepspider_send__`): Parsed with `JSON.parse()` in a try-catch (`src/browser/client.js:140`), but message content is trusted without schema validation.
- **HTTP response bodies** from `NetworkInterceptor`: Stored raw without content-type validation (`src/browser/interceptors/NetworkInterceptor.js:70`).


---

## 4. APIs, Interfaces & Public Contracts

### Library Exports (`src/index.js`)

| Export | Type | Purpose |
|--------|------|---------|
| `createDeepSpiderAgent(options)` | Function | Factory — creates configured agent with middleware stack |
| `allTools` | Array<Tool> | All 90+ LangChain-compatible tool definitions |
| `allSubagents` | Array<Subagent> | 4 subagent definitions (crawler, reverse, captcha, anti-detect) |
| `Sandbox` | Class | isolated-vm execution environment (128MB heap, 5s timeout default) |
| `PatchGenerator` | Class | Code transformation patch generator |
| `ASTAnalyzer` | Class | Babel-based AST parser and traverser |
| `EncryptionAnalyzer` | Class | Encryption pattern identification |
| `Deobfuscator` | Class | Code deobfuscation pipeline |
| `CallStackAnalyzer` | Class | Function dependency graph builder |
| `BrowserClient` | Class | Patchright browser lifecycle + CDP binding |
| `Store` | Class | High-level data store facade |

### CLI Commands (`bin/cli.js`)

| Command | Parameters | Output |
|---------|------------|--------|
| `deepspider <url>` | URL, `--persist`, `--resume`, `--debug` | Interactive agent session |
| `deepspider fetch <url>` | URL | JSON HTTP response (cycletls) |
| `deepspider config get <key>` | Config key name | Current value |
| `deepspider config set <key> <val>` | Key, value | Confirmation |
| `deepspider config list` | — | All config key-value pairs |
| `deepspider config reset` | — | Resets to defaults |
| `deepspider --version` | — | Version string |
| `deepspider --help` | — | Usage help text |
| `deepspider update` | — | npm registry version check |

### Core Tool Categories (abbreviated — 90+ total)

**AI Analysis (3 tools — `src/agent/tools/ai/`):**
- `analyzeJsSource({code, context})` → `{analysis: string}` — AI understands minified JS
- `understandEncryption({code, samples})` → `{algorithm, params, pythonImpl}` — encryption identification
- `generateFullCrawler({requirements, samples, encryption})` → `{files: Object}` — multi-file Python project

**HTTP (2 tools — `src/agent/tools/http/`):**
- `smartFetch({url, method, headers, body})` → `{status, headers, body}` — auto-switches cycletls ↔ Patchright
- `httpFetch({url, ...})` → `{status, headers, body}` — standard HTTP

**Browser Runtime (10+ tools — `src/agent/tools/runtime.js` + `browser.js`):**
- `launchBrowser({headless})`, `navigateTo({url})`, `clickElement({selector})`, `scrollPage({direction})`, `fillInput({selector, value})`, `getInteractiveElements()`, `getPageInfo()`, `waitForNavigation()`, etc.

**Store (5+ tools — `src/agent/tools/store.js`):**
- `getSiteList()`, `getRequestList({site, sessionId})`, `searchInResponses({query})`, `getRequestDetail({id})`, `getRequestInitiator({url})`

**File Operations (5 tools — `src/agent/tools/file.js`):**
- `artifactSave({path, content})`, `artifactLoad({path})`, `artifactEdit({path, changes})`, `artifactGlob({pattern})`, `artifactGrep({pattern, path})`

**Code Execution (2 tools — `src/agent/tools/nodejs.js`, `python.js`):**
- `runNodeCode({code})` → `{output}` — isolated-vm sandbox with network protection
- `executePythonCode({code})` → `{output}` — Python environment for validation

### MCP Interface (`src/mcp/server.js`)

- Protocol: MCP (Model Context Protocol) over stdio
- Exposes all `allTools` as MCP-compatible tool definitions via `zodToJsonSchema()`
- Custom schema stripping: removes `$schema`, `propertyNames`, converts `additionalProperties: {}` → `true`
- No versioning or deprecation markers

### Interfaces Lacking Documentation/Validation

- **Subagent tool schemas** (`src/agent/middleware/subagent.js`): `context` parameter is `z.record(z.string(), z.string()).optional()` — no constraints on keys
- **Store query parameters**: No input validation on `searchInResponses({query})` — accepts any string
- **CDP message types** (`src/browser/client.js:onMessage`): No enum validation on message `type` field

---

## 5. Core Files, Functions & Data Structures

### Top 20 Most Critical Files

| # | File | Lines | Role | Dependency Count |
|---|------|-------|------|-----------------|
| 1 | `src/agent/index.js` | 449 | Agent factory — middleware stack composition | High (all middlewares, tools, subagents) |
| 2 | `src/store/DataStore.js` | 727 | Centralized data persistence | Medium (config, crypto) |
| 3 | `src/browser/client.js` | 314 | Browser lifecycle + CDP | Medium (interceptors, store, hooks) |
| 4 | `src/agent/run.js` | ~300 | Agent runtime — REPL + CDP messaging | High (agent, browser, sessions) |
| 5 | `src/agent/tools/index.js` | ~200 | Tool registration + coreTools array | High (all 33 tool files) |
| 6 | `src/agent/middleware/subagent.js` | ~250 | Subagent routing + context passing | Medium (subagents, sessions) |
| 7 | `src/agent/prompts/system.js` | ~400 | All system prompts (baseline + specialized) | Low |
| 8 | `src/browser/interceptors/NetworkInterceptor.js` | ~150 | CDP Network domain interception | Medium (store) |
| 9 | `src/browser/interceptors/ScriptInterceptor.js` | ~120 | CDP Debugger domain interception | Medium (store) |
| 10 | `src/agent/subagents/crawler.js` | ~200 | Crawler generation subagent | Medium (tools, prompts) |
| 11 | `src/agent/subagents/reverse.js` | ~200 | Reverse engineering subagent | Medium (tools, prompts) |
| 12 | `src/config/settings.js` | ~150 | Env → file → defaults hierarchy | Low |
| 13 | `src/core/Sandbox.js` | ~200 | isolated-vm execution environment | Low |
| 14 | `src/agent/middleware/filterTools.js` | ~60 | Tool name filtering + prompt replacement | Low |
| 15 | `src/agent/middleware/memoryFlush.js` | ~50 | Proactive memory flush at 85k tokens | Low |
| 16 | `src/env/CryptoHook.js` | ~180 | CryptoJS/RSA runtime hooking | Low |
| 17 | `src/analyzer/EncryptionAnalyzer.js` | ~200 | Pattern-based encryption detection | Low |
| 18 | `src/agent/tools/ai/analyze.js` | ~100 | AI JS source analysis tool | Low |
| 19 | `src/agent/tools/ai/encryption.js` | ~120 | AI encryption understanding tool | Low |
| 20 | `src/mcp/server.js` | ~100 | MCP protocol server | Medium (tools) |

### Core Domain Models

**DataStore Site Structure** (`src/store/DataStore.js`):
```
{
  responses: Map<hash, {url, method, status, headers, body, timestamp, sessionId}>,
  scripts: Map<hash, {url, source, timestamp, sessionId}>,
  sessions: [{id, startTime, endTime, pages}],
  meta: {hostname, createdAt, lastAccess, size}
}
```

**Agent Options** (`src/agent/index.js`):
```
{
  apiKey: string,          // Anthropic API key
  model: string,           // e.g. 'claude-opus-4-6'
  baseUrl?: string,        // API base URL
  maxTokens: 16384,        // Output token limit
  temperature: 0,          // Deterministic
  browser?: BrowserClient, // Optional browser instance
  store?: DataStore,       // Optional data store
  persist?: boolean,       // Session persistence
  onReport?: Function,     // Report callback
}
```

**Configuration Hierarchy** (`src/config/settings.js`):
```
Priority: Environment variables > File config > Defaults
  DEEPSPIDER_API_KEY → apiKey
  DEEPSPIDER_MODEL → model
  DEEPSPIDER_BASE_URL → baseUrl
  File: ~/.deepspider/config/settings.json
```

### Shared Utilities (3+ module usage)

- `src/config/paths.js` — Used by: DataStore, Config, CLI, Agent
- `src/agent/errors/SpiderError.js` — Used by: all agent modules
- `src/agent/tools/utils.js` — Used by: all tool modules
- `src/store/Validator.js` — Used by: DataStore, Store

---

## 6. Frameworks, Libraries & Tech Stack

### Languages & Runtimes

| Language | Version | Source |
|----------|---------|--------|
| JavaScript (ESM) | ES2022+ | `package.json` type: "module" |
| Node.js | ≥18.0.0 | `package.json` engines field |

### Major Frameworks & Libraries

| Library | Version | Purpose |
|---------|---------|---------|
| `deepagents` | ^0.1.12 | AI agent framework (LangChain-based) |
| `langchain` | * | LLM orchestration, middleware, tools |
| `@langchain/anthropic` | * | Claude model provider |
| `@langchain/langgraph` | * | Agent graph execution |
| `@langchain/core` | * | Core message types, checkpointing |
| `patchright` | * | Anti-detection browser (Playwright fork) |
| `@anthropic-ai/sdk` | * | Anthropic API client |
| `@anthropic-ai/bedrock-sdk` | * | AWS Bedrock integration |
| `@modelcontextprotocol/sdk` | ^1.9.0 | MCP server implementation |
| `isolated-vm` | * | Secure JS sandbox (V8 isolate) |
| `cycletls` | * | TLS-fingerprint-spoofing HTTP client |
| `zod` | * | Runtime schema validation |
| `dotenv` | * | Environment variable loading |
| `chalk` | * | Terminal output coloring |
| `ora` | * | Terminal spinners |
| `semver` | * | Semantic version comparison |
| `@anthropic-ai/tokenizer` | * | Token counting |
| `crypto-js` | * | Cryptography utilities |
| `md5` | * | MD5 hashing (deduplication) |

### Build Pipeline

- **Package manager:** pnpm (CI uses `pnpm install --frozen-lockfile`)
- **No bundler/transpiler:** Native ESM, runs directly on Node.js 18+
- **Linting:** ESLint v9 flat config (`eslint.config.js`)
- **Testing:** Node.js native `--test` module (`pnpm test`)
- **No TypeScript** — pure JavaScript with JSDoc comments

### Running Locally

```bash
# Install
npm install -g deepspider    # or: pnpm install

# Configure
deepspider config set apiKey sk-ant-api03-xxx
deepspider config set model claude-opus-4-6

# Run
deepspider https://example.com  # Full agent mode
deepspider fetch https://api.example.com  # Lightweight HTTP
```

### CI/CD

- **Pipeline:** `.github/workflows/publish.yml`
- **Steps:** `pnpm install --frozen-lockfile` → `pnpm run lint` → `npm publish`
- **Trigger:** Push tag matching `v*`
- **Registry:** npmjs.com

### Containerization

None. No Dockerfile or docker-compose configuration.

### Dependency Concerns

- No lock file version conflicts detected
- `deepagents` version `^0.1.12` — very early-stage dependency (pre-1.0)
- `langchain` uses wildcard `*` version — potential for breaking changes


---

## 7. Capabilities, Features & Use-Cases

### Core Value Proposition

DeepSpider is an **AI-native intelligent web scraping platform** that compresses 3 days of reverse-engineering work into 10 minutes. It uses Claude as its reasoning core (handling 80% of analysis) with browser automation tools for verification (15%) and extensible capabilities (5%). The platform covers the full lifecycle of web scraping: analysis → reverse engineering → CAPTCHA handling → anti-detection → crawler generation.

### Discrete Features

1. **AI-driven JS reverse engineering** — understands minified/obfuscated code without deobfuscation
2. **Encryption algorithm identification** — CryptoJS/RSA hook injection + AI pattern recognition
3. **Complete crawler generation** — multi-file Python projects (config.py, crypto.py, crawler.py)
4. **Real browser data capture** — Patchright + CDP: Network/Script/AntiDebug interception
5. **TLS fingerprint spoofing** — cycletls for lightweight requests with Chrome/Firefox/Safari TLS profiles
6. **CAPTCHA handling** — OCR (ddddocr), slide trajectory, click target detection
7. **Anti-detection** — browser fingerprint profiles, proxy IP pool, request feature spoofing
8. **Interactive analysis panel** — browser-embedded UI for element selection and analysis
9. **Session persistence** — checkpoint-based resume for long-running sessions
10. **MCP server integration** — expose all tools to external AI assistants
11. **Subagent delegation** — specialized AI agents for complex subtasks
12. **Memory management** — proactive flush at 85k tokens before summarization at 100k
13. **Human-in-the-loop** — optional approval gates for tool invocations
14. **Skill evolution** — dynamic learning from analysis sessions
15. **Sandbox execution** — isolated-vm (128MB) for safe code verification

### Example Use-Cases

```
Use-case 1: Reverse-engineer an encrypted API
Trigger: deepspider https://protected-api.com → user navigates → triggers API call
Flow: NetworkInterceptor captures request → AI analyzes JS source → identifies encryption
      → reverse subagent generates Python decryption → sandbox verifies → artifact saved
Output: Python module (crypto.py) that replicates the website's encryption logic

Use-case 2: Generate a complete crawler for an e-commerce site
Trigger: deepspider https://shop.example.com → user selects target data on page
Flow: Browser panel → element selector → AI analyzes page structure → crawler subagent
      → generateFullCrawler() → multi-file Python project → end-to-end test
Output: Complete Python project: config.py, crypto.py, crawler.py, requirements.txt

Use-case 3: Quick API data extraction
Trigger: deepspider fetch https://api.example.com/data
Flow: CLI → cycletls with TLS fingerprint spoofing → response captured
Output: JSON response body printed to stdout

Use-case 4: CAPTCHA bypass for login flow
Trigger: User encounters CAPTCHA during analysis session
Flow: Agent detects CAPTCHA → delegates to captcha subagent → OCR/slide/click
      → verification passed → continues original task
Output: Authentication cookie captured, session continues

Use-case 5: Anti-detection web scraping
Trigger: Target site blocks automated browsers
Flow: Agent detects blocking → delegates to anti-detect subagent → fingerprint rotation
      → proxy switching → request feature modification → retry
Output: Successful page load with anti-detection measures active
```

### Partially Implemented / TODO

- **Captcha subagent** (`src/agent/subagents/captcha.js`): Defined with tool list but limited integration testing
- **Anti-detect subagent** (`src/agent/subagents/anti-detect.js`): Proxy pool management referenced but no pool infrastructure
- **Skill evolution** (`src/agent/skills/evolve.js`): Skill persistence exists but unclear trigger mechanism
- **Ollama support** (`src/agent/ai/ollama.js`): Local model support defined but no integration tests

### Capability Gaps vs Documentation

- README promises "打码平台集成" (CAPTCHA platform integration) — no external CAPTCHA service integration found
- README mentions "代理IP池管理" (Proxy IP pool management) — no pool infrastructure implementation

---

## 8. Code Quality & Onboarding Assessment

### Naming Consistency

- **Files:** Consistent PascalCase for classes (DataStore.js, BrowserClient.js), camelCase for utilities — **Good**
- **Functions:** Consistent camelCase — **Good**
- **Variables:** Consistent camelCase — **Good**
- **Constants:** Mix of UPPER_CASE (`FLUSH_THRESHOLD`, `EXCLUDED_STATE_KEYS`) and camelCase — **Minor inconsistency**
- **Tool names:** Consistent camelCase with verb_noun pattern — **Good**

### Modularity Assessment

- **Single-responsibility:** Generally well-maintained. Each middleware, tool, and interceptor has one clear purpose
- **Coupling:** Agent layer has high coupling to all other layers (intentional — orchestrator pattern)
- **Cohesion:** High within each module. Store, Browser, and Config layers are self-contained
- **Circular dependencies:** None detected
- **Tool count concern:** 90+ tools in a single conversation may strain LLM context. `createFilterToolsMiddleware` and `createToolAvailabilityMiddleware` mitigate this

### Test Coverage

**Tested:**
- AST analysis (`analyze.test.js`)
- Environment dumping (`envdump.test.js`)
- End-to-end flows (`flow.test.js`)
- Hook injection (`hooks.test.js`)
- Plugin system (`plugin.test.js`)
- Code refactoring (`refactor.test.js`, `refactor-full.test.js`)
- Webpack unpacking (`webcrack.test.js`)
- 12 obfuscation samples (`samples.test.js`)

**Untested (high risk):**
- DataStore persistence and cleanup logic (727 lines, no tests)
- BrowserClient lifecycle and CDP binding (314 lines, no tests)
- Middleware chain interactions (9 middlewares, no integration tests)
- Subagent execution and result handling
- MCP server protocol compliance
- Session persistence/resume
- Error recovery paths

### Documentation Level

- **CLAUDE.md:** Excellent — comprehensive AI developer guide with architecture, methodology, tool list
- **README.md:** Good — Chinese + English, feature list, quick start, architecture diagram
- **Inline comments:** Chinese throughout — good for Chinese-speaking developers, barrier for others
- **JSDoc/docstrings:** Minimal — function signatures not consistently documented
- **Architecture docs:** CLAUDE.md serves this purpose well; no separate architecture doc

### Error Handling

- **SpiderError** with `is_bubble_up` flag for controlled error propagation — **Good pattern**
- **ErrorClassifier** for categorizing errors (transient/permanent/network/parse) — **Good**
- **toolRetryMiddleware** with `maxRetries: 0` — **Critical gap** (immediate failure, no retries)
- **CDP health checks** with timeout — **Good** (prevents stalls)
- **Browser graceful degradation** — **Good** (continues if browser fails)
- **Missing:** No structured logging to external systems, no error telemetry

### Onboarding Difficulty: **Medium**

**Justification:**
- ✅ CLAUDE.md is an excellent onboarding document for AI developers
- ✅ Clean module separation makes navigation intuitive
- ✅ `bin/cli.js` → `src/agent/run.js` → `src/agent/index.js` path is linear
- ⚠️ 90+ tools with 33 files requires time to understand tool categorization
- ⚠️ All comments in Chinese — barrier for non-Chinese speakers
- ⚠️ Deep LangChain/LangGraph knowledge required to understand middleware composition
- ⚠️ `deepagents` framework internals are not documented in this repo

### Top 5 Most Confusing Parts for New Developers

1. **Middleware stack composition** (`src/agent/index.js:102-126`): 17 middlewares with ordering dependencies, no documentation on why this order matters
2. **Tool filtering logic** (`createFilterToolsMiddleware` + `createToolAvailabilityMiddleware`): Two separate mechanisms with unclear interaction
3. **Subagent session management** (`subagentSessionManager.js` + `subagentRecovery.js`): Complex state passing between parent and child agents
4. **Custom fetch wrapper** (`src/agent/index.js:37-60`): Zod schema stripping is a non-obvious workaround
5. **Store deduplication** (`DataStore.js`): MD5-based hash key generation with session-aware filtering requires careful reading


---

## 9. Strengths, Risks & Strategic Assessment

### Top 5 Architectural Strengths

1. **AI-First Architecture (Evidence: `src/agent/index.js:47-74`, `CLAUDE.md`)**
   The v2.0 rewrite fundamentally inverts the traditional tool-driven approach. AI handles 80% of analysis (direct code understanding, encryption recognition) while tools serve as verification. This eliminates the fragile AST-based deobfuscation pipelines that plague traditional scrapers.

2. **17-Middleware Composable Stack (Evidence: `src/agent/index.js:102-126`)**
   Clean separation of concerns via LangChain middleware: memory management (85k token flush), tool filtering, subagent delegation, session recovery, tool guards. Each middleware is independently testable and replaceable.

3. **CDP-Native Data Capture (Evidence: `src/browser/interceptors/`)**
   Zero-delay interception at the browser protocol level. NetworkInterceptor captures all XHR/Fetch traffic; ScriptInterceptor captures all JS sources; AntiDebugInterceptor prevents infinite debugger loops. This provides richer data than proxy-based approaches.

4. **Intelligent Deduplication & Cleanup (Evidence: `src/store/DataStore.js:35-65`)**
   Content-hash-based deduplication (MD5), session-aware isolation, automatic 3-tier cleanup (7-day expiry → 100MB/site → 500MB total), concurrent lock management with FIFO queue. Prevents unbounded storage growth.

5. **Subagent Specialization (Evidence: `src/agent/subagents/`)**
   Four specialized AI agents (crawler, reverse, captcha, anti-detect) with isolated contexts and tool sets. Enables complex multi-step tasks without polluting the main agent's context window.

### Top 5 Technical Risks

1. **Zero Tool Retry Logic (Evidence: `src/agent/index.js:113` — `maxRetries: 0`)**
   Tool invocations fail immediately with no retry. Transient network errors, temporary browser stalls, or API rate limits will abort the entire operation. **Severity: High**

2. **Ephemeral Default State (Evidence: `src/agent/index.js:75` — `SqliteSaver(':memory:')`)**
   In-memory SQLite checkpointing by default. All session state is lost on process termination. While `--persist` flag exists, it's not the default. **Severity: Medium-High**

3. **Single-Process Architecture (Evidence: entire codebase — no worker/cluster patterns)**
   No distributed processing, no worker pools, no message queues. The 500MB storage cap and single-threaded event loop limit throughput. Cannot scale horizontally. **Severity: High for production use**

4. **Pre-1.0 Framework Dependency (Evidence: `package.json` — `deepagents: ^0.1.12`)**
   Core framework at v0.1.x with breaking changes likely. Wildcard `*` versions on LangChain packages compound the risk. Any upstream change could break the entire system. **Severity: Medium**

5. **No Observability Infrastructure (Evidence: absence across entire codebase)**
   No structured logging (only `console.log`/`chalk`), no metrics collection, no error telemetry, no trace correlation. Debugging production issues requires manual log inspection. **Severity: Medium for production use**

### Anti-Patterns Identified

- **Tool Explosion:** 90+ tools in a single agent context risks exceeding LLM tool limits and increases prompt tokens. Partially mitigated by filtering middleware.
- **Implicit State Passing:** Subagent results rely on TRUST_SIGNAL string matching (`src/agent/middleware/subagent.js:38`) rather than structured result types.
- **Configuration Sprawl:** Settings loaded from 3 sources (env, file, defaults) with no validation schema — accepts any values silently.

### Implementation Comprehensiveness Rating

**Rating: 3 — MVP**

**Justification:**
- ✅ Primary use-cases work end-to-end (website analysis, crawler generation, HTTP fetch)
- ✅ Core architecture is sound (AI-first, middleware composition, CDP interception)
- ✅ Data persistence with deduplication and cleanup
- ⚠️ Zero retry logic for tool failures
- ⚠️ Ephemeral by default (in-memory state)
- ⚠️ No distributed processing or horizontal scaling
- ⚠️ Captcha/anti-detect subagents are partially implemented
- ⚠️ No containerization, no monitoring, no production hardening
- ❌ No integration tests for critical paths (DataStore, BrowserClient, middleware chain)
- ❌ No rate limiting, no incremental updates, no scheduling

### Suitability Assessment

**Best suited for:**
- Interactive exploratory web scraping sessions (user + AI collaboration)
- Complex site reverse engineering (encrypted APIs, anti-detection)
- One-off data extraction from difficult-to-scrape sites
- Developer tooling / research (understanding how sites work)
- Educational purposes (clean architecture demonstrates AI agent patterns)

**Ill-suited for:**
- High-volume enterprise data pipelines (>1GB/day)
- Real-time streaming data ingestion
- Multi-tenant SaaS deployments
- Automated scheduled batch jobs
- Systems requiring fault tolerance and guaranteed delivery

---

## Live Web Data Ingestion Engine — Effectiveness Rating

### Overall: 3.5 / 5 (Strong MVP, Not Production-Grade)

| Dimension | Score | Evidence |
|-----------|-------|---------|
| **Data Capture** | 5/5 | CDP-native interception (Network + Script + AntiDebug), zero-delay, captures all XHR/Fetch |
| **Data Quality** | 4/5 | Content-hash dedup, session isolation, AI-driven analysis prevents hallucination |
| **Anti-Detection** | 4/5 | Patchright (anti-detect fork), TLS spoofing (cycletls), fingerprint profiles, CryptoHook |
| **Reliability** | 2/5 | Zero retry logic, ephemeral state default, no fallback strategies |
| **Scalability** | 2/5 | 500MB hard cap, single-threaded, no distributed workers, no pagination |
| **Maintainability** | 3.5/5 | Clean layers, good docs (CLAUDE.md), but 90+ tools add complexity |
| **Testing** | 2/5 | Only analyzer tests; no DataStore, BrowserClient, or integration tests |
| **Production Readiness** | 2/5 | No containerization, monitoring, logging infra, or error telemetry |

**Summary:** DeepSpider excels at *intelligent*, *interactive* web data capture — particularly for sites with complex anti-scraping measures. Its AI-first approach is genuinely innovative for this domain. However, it is fundamentally an **interactive tool**, not a **data pipeline**. For live web data ingestion at scale, it lacks the reliability guarantees (retry, backpressure, dead-letter queues), scalability patterns (workers, sharding), and operational infrastructure (monitoring, alerting) that production ingestion systems require.

---

*Analysis produced by parallel codebase exploration. All findings reference actual source files.*
*Files analyzed: 136 source files + 22 test files + 8 config/docs = ~166 total across 260 repository files.*

