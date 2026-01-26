# OpenCode 로직 플로우 분석

## 1. 프로젝트 개요

**OpenCode**는 오픈소스 AI 기반 개발 도구로, Claude Code와 유사하지만 다음과 같은 특징을 가짐:
- 100% 오픈소스
- 다중 AI 프로바이더 지원 (Claude, OpenAI, Google, 로컬 모델 등 20+)
- TUI (Terminal UI) 중심 설계
- LSP (Language Server Protocol) 내장 지원
- 클라이언트/서버 아키텍처 (원격 실행 가능)
- CLI, Web, Desktop 인터페이스 제공

**기술 스택**: Bun 런타임, TypeScript, SolidJS, Hono, Vercel AI SDK, Turbo 모노레포

---

## 2. 전체 아키텍처 다이어그램

```
┌─────────────────────────────────────────────────────────────┐
│                      User Interface                         │
│  ┌──────────┐  ┌──────────────┐  ┌────────────────────┐     │
│  │   CLI    │  │  TUI (Ink)   │  │  Web/Desktop App   │     │
│  │ (yargs)  │  │  (SolidJS)   │  │   (SolidJS+Vite)   │     │
│  └────┬─────┘  └──────┬───────┘  └────────┬───────────┘     │
│       │               │                    │                 │
│       └───────────────┼────────────────────┘                 │
│                       │ RPC / HTTP                           │
├───────────────────────┼─────────────────────────────────────┤
│                       ▼                                      │
│              ┌────────────────┐                               │
│              │  Hono Server   │  ← REST API + SSE Events     │
│              └───────┬────────┘                               │
│                      │                                       │
│  ┌───────────────────┼───────────────────────┐               │
│  │                   │                       │               │
│  ▼                   ▼                       ▼               │
│ ┌──────────┐  ┌─────────────┐  ┌───────────────────┐        │
│ │ Session  │  │   Agent     │  │  Tool Registry    │        │
│ │ Manager  │  │  (Prompt    │  │  (Built-in +      │        │
│ │          │  │   Loop)     │  │   MCP + Plugin)   │        │
│ └────┬─────┘  └──────┬──────┘  └────────┬──────────┘        │
│      │               │                   │                   │
│      │        ┌──────┴──────┐            │                   │
│      │        │ LLM Stream  │            │                   │
│      │        │ (AI SDK)    │            │                   │
│      │        └──────┬──────┘            │                   │
│      │               │                   │                   │
│  ┌───┴───┐    ┌──────┴──────┐    ┌───────┴───────┐          │
│  │Storage│    │  Provider   │    │  Permission   │          │
│  │(SQLite)│   │ (20+ LLMs) │    │   System      │          │
│  └───────┘    └─────────────┘    └───────────────┘          │
│                                                              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐    │
│  │   LSP    │  │   MCP    │  │  Plugin  │  │   Bus    │    │
│  │ (40+     │  │ (Local/  │  │ (Hooks/  │  │ (Event   │    │
│  │ servers) │  │  Remote) │  │  Auth)   │  │  System) │    │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘    │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. 애플리케이션 시작 플로우

### 3.1 엔트리포인트

**파일**: `packages/opencode/src/index.ts`

```
bin/opencode (실행 파일)
    │
    ▼
src/index.ts
    │
    ├── process.on("unhandledRejection") → 에러 핸들러 등록
    ├── process.on("uncaughtException")  → 에러 핸들러 등록
    ├── process.env 설정 (AGENT=1, OPENCODE=1)
    │
    ▼
yargs CLI 파싱
    │
    ├── middleware: 로깅 초기화
    │
    ├── 커맨드 등록:
    │   ├── TuiThreadCommand (기본 - TUI 실행)
    │   ├── RunCommand       ("run" - 단일 메시지 실행)
    │   ├── ServeCommand     ("serve" - HTTP 서버)
    │   ├── AuthCommand      ("auth" - 인증)
    │   ├── AgentCommand     ("agent" - 에이전트 관리)
    │   ├── MCPCommand       ("mcp" - MCP 서버 관리)
    │   ├── ModelsCommand    ("models" - 모델 목록)
    │   ├── GenerateCommand  ("generate" - 코드 생성)
    │   ├── ExportCommand    ("export" - 세션 내보내기)
    │   ├── ImportCommand    ("import" - 세션 가져오기)
    │   ├── UpgradeCommand   ("upgrade" - 업데이트)
    │   └── ... 기타 커맨드
    │
    ▼
커맨드 handler 실행
```

### 3.2 TUI 시작 플로우 (기본 커맨드)

**파일**: `packages/opencode/src/cli/cmd/tui/thread.ts`, `app.tsx`, `worker.ts`

```
TuiThreadCommand.handler()
    │
    ├── 1. Worker 스레드 생성 (Bun Worker)
    │      └── worker.ts 실행
    │           ├── HTTP 서버 시작 (Hono)
    │           ├── SDK 클라이언트 초기화
    │           └── 이벤트 스트리밍 구독
    │
    ├── 2. RPC 통신 채널 설정
    │      └── Rpc.client()로 Worker 래핑
    │           ├── fetch() → HTTP 요청 위임
    │           ├── server() → 서버 시작
    │           ├── reload() → 설정 리로드
    │           └── shutdown() → 정리
    │
    ├── 3. 터미널 감지
    │      ├── 배경색 감지 (dark/light)
    │      ├── Kitty 키보드 프로토콜
    │      └── OpenTUI 렌더링 (60 FPS)
    │
    └── 4. Context Provider 체인 렌더링
           │
           ArgsProvider (CLI 인자)
           └── ExitProvider
               └── KVProvider (키-값 저장소)
                   └── ToastProvider (알림)
                       └── RouteProvider (라우팅)
                           └── SDKProvider (API 클라이언트)
                               └── SyncProvider (상태 동기화)
                                   └── ThemeProvider (테마)
                                       └── LocalProvider (사용자 설정)
                                           └── KeybindProvider (단축키)
                                               └── PromptStashProvider
                                                   └── DialogProvider
                                                       └── CommandProvider
                                                           └── FrecencyProvider
                                                               └── <App /> 렌더링
```

---

## 4. 서버 & API 아키텍처

### 4.1 HTTP API 구조

**파일**: `packages/opencode/src/server/server.ts`

```
Hono 서버
│
├── 글로벌 엔드포인트
│   ├── GET  /global/health     → 서버 상태 확인
│   ├── GET  /global/event      → SSE 이벤트 스트림
│   └── POST /global/dispose    → 리소스 정리
│
├── 세션 엔드포인트
│   ├── POST /session                           → 새 세션 생성
│   ├── GET  /session                           → 세션 목록
│   ├── GET  /session/:sessionID                → 세션 상세
│   ├── POST /session/:sessionID/message        → ★ 메시지 전송 (핵심)
│   ├── POST /session/:sessionID/prompt_async   → 비동기 메시지
│   ├── POST /session/:sessionID/command        → 커맨드 실행
│   └── POST /session/:sessionID/shell          → 쉘 명령 실행
│
├── 메시지 엔드포인트
│   ├── GET   /session/:sessionID/message                        → 메시지 목록
│   ├── GET   /session/:sessionID/message/:messageID             → 메시지 상세
│   └── PATCH /session/:sessionID/message/:messageID/part/:partID → 파트 업데이트
│
├── 프로젝트 엔드포인트 (/project)
├── PTY 엔드포인트 (/pty)           → 가상 터미널
├── 프로바이더 엔드포인트 (/provider)  → LLM 설정
└── 도구 엔드포인트 (/tool)           → 도구 정의
```

### 4.2 인증

- Basic Auth (선택): `OPENCODE_SERVER_PASSWORD`
- CORS: localhost, tauri://, *.opencode.ai 허용

---

## 5. 핵심 메시지 처리 플로우 (End-to-End)

### 5.1 사용자 메시지 → AI 응답 전체 과정

```
[사용자가 TUI에서 메시지 입력]
        │
        ▼
    PromptRef.submit()
        │
        ▼
    POST /session/:sessionID/message
    { parts: [{type: "text", text: "..."}], model, agent }
        │
        ▼
┌─────────────────────────────────────────────────┐
│  SessionPrompt.prompt()                          │
│                                                  │
│  1. 사용자 메시지 생성 (파트: text, files 등)     │
│  2. 메시지를 세션 스토리지에 저장                  │
│  3. SessionPrompt.loop() 호출                    │
└──────────────────┬──────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────┐
│  SessionPrompt.loop() [메인 실행 루프]            │
│                                                  │
│  while (not finished) {                          │
│                                                  │
│    Step 1: 메시지 히스토리 가져오기               │
│            │                                     │
│            ▼                                     │
│    Step 2: 모델/도구/시스템 프롬프트 준비         │
│            │                                     │
│            ▼                                     │
│    Step 3: LLM.stream() 호출                     │
│            │                                     │
│            ▼                                     │
│    Step 4: 스트림 이벤트 처리                     │
│            ├── reasoning-start/delta/end          │
│            ├── text-start/delta (텍스트 청크)     │
│            ├── tool-input-start/end (도구 호출)   │
│            └── finish (완료)                      │
│            │                                     │
│            ▼                                     │
│    Step 5: 도구 호출 처리 (있는 경우)             │
│            ├── 권한 검증 (PermissionNext)          │
│            ├── tool.execute(args) 실행             │
│            ├── 결과를 메시지 파트로 저장           │
│            └── 다음 루프 반복                      │
│            │                                     │
│            ▼                                     │
│    종료 조건: finish_reason === "end_turn"        │
│  }                                               │
└──────────────────┬──────────────────────────────┘
                   │
                   ▼
    [완성된 어시스턴트 메시지 반환]
        │
        ▼
    SSE 이벤트로 TUI에 전달
        │
        ▼
    SolidJS 시그널 업데이트 → UI 렌더링
```

### 5.2 LLM 스트리밍 상세

**파일**: `packages/opencode/src/session/llm.ts`

```
LLM.stream()
    │
    ├── 1. Provider.getProvider(providerID) → 프로바이더 인스턴스
    │
    ├── 2. Provider.getModel(providerID, modelID) → AI 모델
    │
    ├── 3. 시스템 프롬프트 구성
    │      ├── Header (프로바이더별)
    │      ├── Agent 프롬프트 또는 Provider 프롬프트
    │      ├── 커스텀 시스템 프롬프트
    │      └── 사용자 시스템 지시사항
    │
    ├── 4. 플러그인 트랜스폼 적용
    │      └── Plugin.trigger("tool.execute.before/after")
    │
    ├── 5. 도구 목록 결정
    │      └── resolveTools(agent, permissions)
    │
    ├── 6. streamText() 호출 (Vercel AI SDK)
    │
    └── 7. 스트림 이벤트 처리
           ├── reasoning 토큰 (확장 사고)
           ├── 텍스트 청크
           ├── 도구 호출
           └── 완료 신호
```

### 5.3 토큰 관리

- 입력/출력/추론/캐시 토큰 추적
- 프로바이더별 비용 계산
- 최대 출력 토큰: 기본 32,000
- 모델 변형 지원 (추론 노력 수준)

---

## 6. 도구 시스템

### 6.1 도구 레지스트리

**파일**: `packages/opencode/src/tool/registry.ts`

```
ToolRegistry.tools(providerID, agent)
    │
    ├── 내장 도구 로드
    │   ├── bash       → 쉘 명령 실행
    │   ├── read       → 파일 읽기 (git diff 지원)
    │   ├── write      → 파일 생성/수정
    │   ├── edit       → 코드 편집 (문자열 치환)
    │   ├── glob       → 파일 패턴 매칭
    │   ├── grep       → 정규식 코드 검색
    │   ├── websearch  → 웹 검색 (Exa)
    │   ├── webfetch   → HTTP 요청
    │   ├── task       → 하위 작업 실행
    │   ├── todo       → Todo 목록 관리
    │   ├── question   → 사용자 상호작용
    │   ├── skill      → 저장된 스킬 실행
    │   ├── lsp        → LSP 코드 인텔리전스 (실험)
    │   └── batch      → 배치 작업 (실험)
    │
    ├── 커스텀 도구 로드
    │   └── Config.directories() → {tool,tools}/*.{js,ts} 스캔
    │
    ├── 플러그인 도구 로드
    │   └── Plugin.list() → 플러그인 제공 도구
    │
    └── MCP 도구 로드
        └── MCP.tools() → 연결된 MCP 서버 도구
```

### 6.2 도구 실행 플로우

```
도구 호출 수신 (LLM 응답)
    │
    ▼
인자 파싱 (Zod 스키마 검증)
    │
    ▼
Plugin.trigger("tool.execute.before")
    │
    ▼
권한 검증 (PermissionNext)
    ├── allow → 실행 진행
    ├── ask   → 사용자에게 질의
    └── deny  → 거부
    │
    ▼
tool.execute(args, ctx) 실행
    │
    ▼
출력 잘라내기 (제한 초과 시)
    │
    ▼
Plugin.trigger("tool.execute.after")
    │
    ▼
결과 반환: { title, output, metadata, attachments? }
```

### 6.3 파일 편집 도구 상세

```
Edit 도구 실행
    │
    ├── 1. 프로젝트 경로 확인 (Instance.containsPath)
    ├── 2. 파일 잠금 (FileTime.withLock) → 동시 편집 방지
    ├── 3. 현재 내용 읽기
    ├── 4. diff 생성
    ├── 5. 권한 요청 (ctx.ask() + diff 메타데이터)
    ├── 6. 파일 쓰기 (승인 시)
    ├── 7. File.Event.Edited 발행
    ├── 8. FileTime 추적 업데이트
    └── 9. LSP 서버 알림 (workspace/didChangeWatchedFiles)
```

---

## 7. 권한 시스템 (PermissionNext)

```
권한 체크 플로우:

요청: { tool, action, path/command }
    │
    ▼
규칙 병합:
    ├── 기본 규칙 (defaults)
    ├── 에이전트별 규칙 (Agent.permission)
    └── 사용자 오버라이드 (config)
    │
    ▼
패턴 매칭 (glob 패턴):
    ├── 파일 경로 패턴  (예: "src/**/*.ts")
    ├── 커맨드 패턴     (예: "git *")
    └── 도구 이름 패턴  (예: "bash")
    │
    ▼
액션 결정:
    ├── allow → 즉시 허용
    ├── deny  → 즉시 거부
    └── ask   → 사용자에게 확인 요청 (TUI 다이얼로그)
```

---

## 8. LSP (Language Server Protocol) 통합

### 8.1 LSP 서버 관리

**파일**: `packages/opencode/src/lsp/`

```
LSP.init()
    │
    ├── 설정에서 서버 목록 로드 (config.lsp + 내장 40+ 서버)
    │
    ├── 파일 접근 시: LSP.getClients(file)
    │      │
    │      ├── 확장자 → 서버 매칭
    │      ├── 루트 디렉토리 감지 (NearestRoot)
    │      │   └── 마커 파일 검색 (package.json, Cargo.toml 등)
    │      └── schedule() → server.spawn(root)
    │
    └── LSPClient.create()
           ├── JSON-RPC 연결 초기화
           ├── initialize 요청 전송 (capabilities)
           └── 진단 알림 핸들러 등록

지원 서버 예시:
    TypeScript, Python (Pyright/ty), Go (gopls),
    Rust (rust-analyzer), Java (JDTLS), C/C++ (clangd),
    Vue (Volar), Svelte, Ruby (Solargraph), PHP 등
```

### 8.2 LSP 도구 기능

```
LSP 도구 (실험적):
    ├── goToDefinition      → 정의 찾기
    ├── findReferences      → 참조 찾기
    ├── hover               → 호버 정보
    ├── documentSymbol      → 파일 내 심볼
    ├── workspaceSymbol     → 워크스페이스 심볼 검색
    ├── goToImplementation  → 구현체 찾기
    └── callHierarchy       → 호출 계층 분석
```

### 8.3 진단 처리

```
파일 편집
    │
    ▼
LSP.touchFile(file)
    │
    ▼
LSPClient.notify.open(file)
    │
    ▼
LSP 서버가 파일 분석
    │
    ▼
textDocument/publishDiagnostics 알림
    │
    ▼
LSPClient가 진단 맵 업데이트
    │   (150ms 디바운스 → 구문/의미 분석 대기)
    │
    ▼
Bus.publish(Event.Diagnostics)
    │
    ▼
Edit/Read 도구에서 진단 조회 가능
```

---

## 9. MCP (Model Context Protocol) 통합

### 9.1 MCP 클라이언트 관리

**파일**: `packages/opencode/src/mcp/`

```
MCP.create(name, config)
    │
    ├── local 타입:
    │   └── StdioClientTransport(command, args, cwd, env)
    │
    └── remote 타입:
        └── StreamableHTTPClientTransport(url, headers, authProvider)
            또는 SSEClientTransport(url, headers, authProvider)
    │
    ▼
Client.connect(transport)
    │
    ▼
client.listTools()
    │
    ▼
상태: "connected" | "failed" | "needs_auth" | "needs_client_registration"
```

### 9.2 MCP OAuth 인증

```
MCP.startAuth(mcpName)
    │
    ├── 암호화 state 매개변수 생성
    ├── McpOAuthProvider 생성
    ├── StreamableHTTPClientTransport 생성
    ├── 연결 시도 (OAuth 트리거)
    └── 인증 URL 반환
    │
    ▼
[사용자가 브라우저에서 인증]
    │
    ▼
MCP.authenticate(mcpName)
    │
    ▼
MCP.finishAuth(code)
    │
    ▼
새 토큰으로 재연결
```

---

## 10. 플러그인 시스템

### 10.1 플러그인 아키텍처

**파일**: `packages/opencode/src/plugin/`

```
플러그인 로딩 순서:

1. 내부 플러그인
   ├── CodexAuthPlugin
   └── CopilotAuthPlugin

2. 내장 플러그인
   ├── opencode-anthropic-auth@0.0.9
   └── @gitlab/opencode-gitlab-auth@1.3.0

3. 커스텀 플러그인
   └── config.plugin 배열에서 로드
```

### 10.2 플러그인 훅

```
사용 가능한 훅:
    ├── auth                 → 인증 프로바이더 설정
    ├── tool                 → 커스텀 도구 정의
    ├── event                → 이벤트 핸들링
    ├── config               → 설정 수정
    ├── tool.execute.before  → 실행 전 훅
    └── tool.execute.after   → 실행 후 훅
```

### 10.3 GitHub Copilot 통합

```
Copilot 인증 플로우:

GitHub Copilot 선택
    │
    ├── github.com 또는 Enterprise 선택
    │
    ▼
디바이스 코드 요청 (GitHub API)
    │
    ▼
URL + 사용자 코드 표시
    │
    ▼
인증 완료 폴링
    │
    ▼
리프레시 토큰 저장
    │
    ▼
Bearer 토큰으로 Authorization 헤더 주입
```

---

## 11. 이벤트 버스 시스템

### 11.1 이벤트 아키텍처

**파일**: `packages/opencode/src/bus/`

```
GlobalBus.emit("event", {...})
    │
    ▼
이벤트 리스너 트리거
    │
    ▼
RPC emit (Worker → 프론트엔드)
    │
    ▼
SolidJS 시그널 업데이트 → TUI 재렌더링
```

### 11.2 이벤트 타입

| 카테고리 | 이벤트 | 설명 |
|---------|--------|------|
| Session | created, updated, deleted, diff, error | 세션 수명 주기 |
| Message | user.created, assistant.created, part.updated | 메시지 수명 주기 |
| Command | executed | 커맨드 실행 |
| Permission | requested, approved, denied | 권한 관리 |
| Server | connected, heartbeat | 서버 상태 |
| LSP | client.diagnostics | 코드 진단 |
| File | edited | 파일 변경 |

---

## 12. 메시지 구조 (MessageV2)

```typescript
Message = {
  info: {
    id: string,
    sessionID: string,
    parentID: string,
    role: "user" | "assistant",
    model: { providerID, modelID },
    time: { created, updated },
    finish: "end_turn" | "tool-calls" | "unknown" | null,
    cost: number,
    tokens: { input, output, reasoning, cache },
  },
  parts: [
    // 텍스트
    { type: "text", text: string },
    // 파일 첨부
    { type: "file", path: string, content: string },
    // 도구 호출
    { type: "tool", toolID: string, args: object, result: object },
    // 에이전트
    { type: "agent", agentID: string },
    // 하위 작업
    { type: "subtask", sessionID: string },
    // 추론 (확장 사고)
    { type: "reasoning", text: string },
    // 압축 (컨텍스트 요약)
    { type: "compaction" },
  ]
}
```

---

## 13. 세션 관리

### 13.1 세션 수명 주기

```
세션 생성 (POST /session)
    │
    ▼
메시지 교환 루프
    ├── 사용자 메시지 → 어시스턴트 응답
    ├── 도구 호출 → 도구 결과
    └── 반복
    │
    ▼
세션 상태:
    ├── title: 자동 생성 (첫 메시지 기반)
    ├── version: 메시지 버전 추적
    ├── diff: { additions, deletions, files }
    └── time: { created, updated, archived }
    │
    ▼
세션 종료/보관
```

### 13.2 스냅샷 & 복원

- 세션 상태의 시점별 스냅샷 저장
- Git worktree 기반 코드 상태 보존
- 이전 상태로 롤백 가능

---

## 14. 핵심 디자인 패턴

### 14.1 Instance-Scoped State
```typescript
Instance.state()
// 현재 프로젝트 디렉토리에 바인딩된 상태
// 자동 정리 (disposal) 지원
// 세션, 커맨드, 에이전트, 도구에 사용
```

### 14.2 Bus-Based Events
```typescript
BusEvent.define("session.created", z.object({...}))
// 타입 안전 이벤트 정의 (Zod)
// 글로벌 이벤트 레지스트리
// 판별 유니온으로 타입 안전성 보장
```

### 14.3 FN Wrapper
```typescript
fn(zodSchema, handler)
// 자동 입력 검증
// Zod 스키마에서 타입 추론
// API 함수 전반에 사용
```

### 14.4 Lazy Initialization
```typescript
lazy(() => expensiveInit())
// 지연 초기화
// 싱글톤 패턴 공유
```

### 14.5 Provider Transform
```
어댑터 패턴으로 다양한 LLM 프로바이더 정규화
프로바이더별 옵션/매개변수 통일
프로바이더 특이사항 처리
```

---

## 15. 주요 파일 위치 요약

| 영역 | 파일 경로 | 설명 |
|------|----------|------|
| **엔트리포인트** | `packages/opencode/src/index.ts` | CLI 진입점 |
| **TUI** | `packages/opencode/src/cli/cmd/tui/` | 터미널 UI |
| **서버** | `packages/opencode/src/server/server.ts` | HTTP API 서버 |
| **세션** | `packages/opencode/src/session/prompt.ts` | 메시지 처리 루프 |
| **LLM** | `packages/opencode/src/session/llm.ts` | AI 모델 스트리밍 |
| **프로바이더** | `packages/opencode/src/provider/provider.ts` | LLM 프로바이더 관리 |
| **도구** | `packages/opencode/src/tool/` | 도구 시스템 |
| **도구 레지스트리** | `packages/opencode/src/tool/registry.ts` | 도구 등록/탐색 |
| **LSP** | `packages/opencode/src/lsp/` | 언어 서버 통합 |
| **MCP** | `packages/opencode/src/mcp/` | 모델 컨텍스트 프로토콜 |
| **플러그인** | `packages/opencode/src/plugin/` | 플러그인 시스템 |
| **이벤트 버스** | `packages/opencode/src/bus/` | 이벤트 시스템 |
| **권한** | `packages/opencode/src/permission/` | 권한 관리 |
| **설정** | `packages/opencode/src/config/config.ts` | 설정 스키마/로딩 |
| **파일 관리** | `packages/opencode/src/file/` | 파일 작업 |
| **에이전트** | `packages/opencode/src/agent/` | 에이전트 정의 |

---

## 16. 요약 플로우 다이어그램

```
사용자 입력
    │
    ▼
CLI/TUI → HTTP API (Hono)
    │
    ▼
SessionPrompt.prompt()
    │
    ▼
┌─── SessionPrompt.loop() ◄──────────────┐
│         │                                │
│         ▼                                │
│   메시지 히스토리 + 도구 목록 준비        │
│         │                                │
│         ▼                                │
│   LLM.stream() → AI 프로바이더           │
│         │                                │
│         ▼                                │
│   스트림 이벤트 처리                      │
│    ├── 텍스트 → 파트 생성                 │
│    ├── 추론 → 파트 생성                   │
│    └── 도구 호출 ──────────────┐          │
│         │                      │          │
│         ▼                      ▼          │
│   finish_reason 확인    도구 실행          │
│    ├── end_turn → 종료   ├── 권한 확인    │
│    └── tool-calls ──────►├── execute()    │
│                          ├── 결과 저장    │
│                          └────────────────┘
│         │
│         ▼
│   완성된 어시스턴트 메시지
│         │
│         ▼
└── SSE 이벤트 → TUI 업데이트 → 사용자에게 표시
```
