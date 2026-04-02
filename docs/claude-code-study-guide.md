# Claude Code 源码深度学习指南

> 基于 `@anthropic-ai/claude-code` v2.1.88 从 npm 包 sourcemap 还原的源码分析  
> 源码路径: `restored-src/src/`  
> 约 1,884 个 TS/TSX 文件，4,683 行入口文件

---

## 第一阶段：项目总览

### 一句话定义

Claude Code 是 Anthropic 官方的终端 AI 编程助手 —— 一个基于 TypeScript + React (Ink) 的 CLI/TUI 应用，核心能力是把用户的自然语言请求转化为 Claude API 调用，并通过工具系统（文件读写、Shell 执行、MCP 服务、LSP 等）完成真实的编程任务。

### 架构分层

```
┌─────────────────────────────────────────────────────────────┐
│  Layer 0: 入口与 CLI 框架                                     │
│  main.tsx (4683行) + Commander.js                            │
│  职责: 参数解析、初始化、分流(交互/无头/远程)                      │
├─────────────────────────────────────────────────────────────┤
│  Layer 1: UI 渲染层 (React + Ink)                            │
│  screens/REPL.tsx, components/*, ink/*                      │
│  职责: 终端 TUI 渲染、用户输入、消息展示                         │
├─────────────────────────────────────────────────────────────┤
│  Layer 2: 会话引擎                                           │
│  QueryEngine.ts (SDK/无头) + query.ts (查询循环)              │
│  职责: 管理对话生命周期、组装 system prompt、驱动 API 循环        │
├─────────────────────────────────────────────────────────────┤
│  Layer 3: 工具调度层                                          │
│  services/tools/toolOrchestration.ts + toolExecution.ts      │
│  职责: 并发/串行调度工具、权限检查、结果收集                       │
├─────────────────────────────────────────────────────────────┤
│  Layer 4: 工具实现层                                          │
│  tools/*Tool/*.ts (35+ 工具)                                 │
│  职责: 具体工具逻辑 (Bash, FileEdit, Grep, Agent, MCP...)     │
├─────────────────────────────────────────────────────────────┤
│  Layer 5: 服务层                                             │
│  services/api/* (Claude API), services/mcp/* (MCP 协议)      │
│  services/compact/* (上下文压缩), services/analytics/*         │
│  职责: 外部 API 交互、协议实现、遥测                             │
├─────────────────────────────────────────────────────────────┤
│  Layer 6: 状态与基础设施                                       │
│  state/store.ts + AppStateStore.ts + bootstrap/state.ts      │
│  utils/* (564 文件), hooks/* (104 文件)                       │
│  职责: 全局状态管理、权限、配置、文件操作、Git 集成                │
└─────────────────────────────────────────────────────────────┘
```

### 核心目录及职责

| 目录 | 文件数 | 职责 |
|------|--------|------|
| `src/main.tsx` | 1 (4683行) | **唯一入口**，CLI 参数解析、初始化、分流到 REPL 或 headless |
| `src/QueryEngine.ts` | 1 | 会话引擎类，持有消息历史、驱动 query 循环 |
| `src/query.ts` | 1 | 核心查询循环 `query()` —— while(true) 循环驱动 API 调用和工具执行 |
| `src/tools.ts` | 1 | 工具注册表，`getAllBaseTools()` 返回所有可用工具 |
| `src/commands.ts` | 1 | 命令注册表，`getCommands()` 合并内置 + 插件 + 技能 |
| `src/Tool.ts` | 1 (793行) | **Tool 泛型接口定义**，所有工具的基础类型 |
| `src/tools/` | 184 | 35+ 工具实现目录 |
| `src/commands/` | 189 | 80+ slash 命令实现 |
| `src/services/api/` | ~20 | Claude API 调用、流式响应、重试 |
| `src/services/mcp/` | ~20 | MCP 协议客户端、连接管理 |
| `src/services/tools/` | ~10 | 工具调度引擎（并发控制、流式执行） |
| `src/services/compact/` | ~10 | 上下文自动压缩 |
| `src/state/` | 6 | AppState Store (Zustand-like) |
| `src/bootstrap/state.ts` | 1 (300+行) | Session 级全局状态（遥测、模型、设置等） |
| `src/skills/` | 20 | 技能系统（bundled + 用户自定义） |
| `src/components/` | 389 | React/Ink UI 组件 |
| `src/hooks/` | 104 | React hooks（权限、状态、UI） |
| `src/utils/` | 564 | 工具函数（Git、权限、消息处理、配置等） |
| `src/ink/` | 96 | 自定义终端渲染引擎 |

### 层间协作关系

```
用户输入
  │
  ▼
main.tsx ──Commander解析──▶ REPL模式 / Headless模式
  │                           │
  │                   ┌───────┴──────┐
  │                   ▼              ▼
  │             REPL.tsx        cli/print.ts
  │                   │              │
  │                   ▼              ▼
  │            processUserInput() ◄──┘
  │                   │
  │                   ▼
  │            QueryEngine.submitMessage()
  │                   │
  │                   ▼
  │              query() 循环
  │              ┌─────────────────────────┐
  │              │ 1. 组装 system prompt    │
  │              │ 2. 消息规范化            │
  │              │ 3. 自动压缩检查          │
  │              │ 4. API 调用 (claude.ts)  │
  │              │ 5. 流式解析响应          │
  │              │ 6. 工具调度 (runTools)   │
  │              │ 7. 结果回注消息          │
  │              │ 8. 回到步骤 1 如需继续   │
  │              └─────────────────────────┘
  │                   │
  │                   ▼
  │              渲染输出到终端
  ▼
AppState Store ◄─── 全局状态更新
```

### 最值得优先读的 10 个文件

| 优先级 | 文件路径 | 理由 |
|--------|----------|------|
| 1 | `src/Tool.ts` | **核心抽象** — Tool 接口定义，理解它就理解了整个工具系统的契约 |
| 2 | `src/query.ts` | **核心循环** — 理解 `query()` 就理解了 Claude Code 的心脏 |
| 3 | `src/QueryEngine.ts` | **会话引擎** — 把 query 循环包装为可复用的会话管理器 |
| 4 | `src/main.tsx` (重点 900-1100, 2200-3100) | **入口与初始化** — 理解程序如何启动和分流 |
| 5 | `src/services/tools/toolOrchestration.ts` | **工具调度** — 并发/串行分区策略 |
| 6 | `src/state/AppStateStore.ts` | **状态定义** — AppState 的完整结构 |
| 7 | `src/tools/BashTool/BashTool.tsx` | **工具范例** — 最典型的工具实现 |
| 8 | `src/utils/processUserInput/processUserInput.ts` | **输入处理** — 用户输入如何变成消息 |
| 9 | `src/commands.ts` | **命令系统** — 所有 slash 命令的注册和查找 |
| 10 | `src/utils/systemPrompt.ts` | **Prompt 组装** — system prompt 的优先级逻辑 |

---

## 第二阶段：主链路追踪

### "用户启动 Claude Code → 输入请求 → 模型响应 → 工具调用 → 状态更新" 全链路

#### 步骤 1: 进程启动 — 性能敏感的副作用

**文件**: `src/main.tsx:1-20`

```
profileCheckpoint('main_tsx_entry')  // 打启动性能标记
startMdmRawRead()                     // 并行启动 MDM 子进程 (plutil/reg query)
startKeychainPrefetch()               // 并行启动 macOS Keychain 读取 (OAuth + API key)
```

启动时非常注意性能：这三个副作用必须在模块 import 之前执行，因为后续 ~135ms 的 import 可以和这些 IO 并行。

#### 步骤 2: CLI 参数解析 — Commander.js

**文件**: `src/main.tsx:902-1006`

```typescript
const program = new CommanderCommand()
program.name('claude')
  .argument('[prompt]', 'Your prompt')
  .option('-p, --print', 'Print response and exit')
  .option('-c, --continue', 'Continue most recent conversation')
  .option('-r, --resume [value]', 'Resume by session ID')
  .option('--model <model>', 'Model for session')
  // ... 30+ 选项
  .action(async (prompt, options) => { ... })
```

关键分支判断：
- 有 `-p` → headless 模式 (非交互)
- 有子命令 → 执行子命令 (如 `claude mcp add`)
- 否则 → 交互式 REPL 模式

#### 步骤 3: 初始化序列

**文件**: `src/main.tsx:1868-2050`

```
init()                          // entrypoints/init.js — 安全上下文、Telemetry
getTools(toolPermissionContext)  // 加载所有工具
getCommands(cwd)                // 加载所有命令（内置 + 插件 + 技能）
getAgentDefinitionsWithOverrides() // 加载 agent 定义
initBundledSkills()             // 注册内置技能
getMcpToolsCommandsAndResources() // 连接 MCP 服务器
```

这些调用大量使用 `Promise.all` 并行化。

#### 步骤 4: 模式分流

**文件**: `src/main.tsx:2218-2860`

**Headless 模式** (`-p` flag):
```
src/main.tsx:2584 → 创建 headlessStore (createStore)
src/main.tsx:2825 → import('src/cli/print.js').runHeadless(...)
  → 内部创建 QueryEngine 并调用 submitMessage()
```

**交互式 REPL 模式**:
```
src/main.tsx:2218 → createRoot() 创建 Ink 渲染根
src/main.tsx:2926 → 构造 initialState: AppState
src/main.tsx:3071 → 构造 sessionConfig
src/replLauncher.tsx:12 → launchRepl(root, appProps, replProps, renderAndRun)
  → 渲染 <App><REPL /></App>
```

#### 步骤 5: REPL 接收用户输入

**文件**: `src/screens/REPL.tsx`

REPL 是一个 React 组件，包含:
- 输入框 (PromptInput)
- 消息列表 (Messages)
- 状态栏 (Footer)

用户按回车 → 触发提交 → 调用 `processUserInput()`

#### 步骤 6: 用户输入处理

**文件**: `src/utils/processUserInput/processUserInput.ts:85-150`

```typescript
export async function processUserInput({
  input, mode, setToolJSX, context, ...
}) {
  // 1. 检查是否是 /slash 命令
  // 2. 执行 UserPromptSubmit hooks
  // 3. 处理图片粘贴
  // 4. 处理 agent @mention
  // 5. 获取 attachment 消息 (CLAUDE.md, memory, skills)
  // 6. 构建 UserMessage
  // 返回 { messages, shouldQuery, allowedTools }
}
```

如果是 `/commit` 这样的 slash 命令，直接由命令系统处理，不进入 API 循环。如果是普通文本，返回 `shouldQuery: true`。

#### 步骤 7: QueryEngine.submitMessage() — 会话入口

**文件**: `src/QueryEngine.ts:209-500`

```typescript
async *submitMessage(prompt, options) {
  // 1. 解构配置 (tools, commands, mcpClients, ...)
  // 2. 构建 system prompt:
  //    fetchSystemPromptParts() → defaultSystemPrompt + userContext + systemContext
  //    asSystemPrompt([customPrompt || defaultSystemPrompt, memoryPrompt, appendSystemPrompt])
  // 3. 构建 processUserInputContext (消息、状态访问器、文件缓存...)
  // 4. 调用 processUserInput() 处理用户输入
  // 5. 将新消息推入 mutableMessages
  // 6. 持久化 transcript
  // 7. 进入 query 循环 (via yield* 或 for-await)
}
```

#### 步骤 8: System Prompt 组装

**文件**: `src/utils/systemPrompt.ts:41-122`, `src/utils/queryContext.ts:44-74`

优先级从高到低：
```
1. overrideSystemPrompt → 完全覆盖一切
2. coordinator mode → 协调器专用 prompt
3. agent definition prompt → 自定义 agent 的 prompt
   - proactive 模式: 追加到 default
   - 普通模式: 替换 default
4. customSystemPrompt → SDK 传入的自定义 prompt
5. defaultSystemPrompt → getSystemPrompt() 生成的标准 prompt
6. appendSystemPrompt → 始终追加到末尾
```

`getSystemPrompt()` 内部（`constants/prompts.ts`）拼接了:
- 基础身份指令
- 工具描述 (每个 tool.prompt() 的输出)
- 环境信息 (OS, shell, git status, cwd)
- MCP server 指令
- 当前日期
- 用户配置的 CLAUDE.md 内容

#### 步骤 9: query() 核心循环

**文件**: `src/query.ts:219-500+`

这是 Claude Code 的**心脏**——一个 `while(true)` 异步生成器循环：

```typescript
export async function* query(params: QueryParams) {
  yield* queryLoop(params, consumedCommandUuids)
}

async function* queryLoop(params, consumedCommandUuids) {
  let state: State = { messages, toolUseContext, turnCount: 1, ... }

  while (true) {
    // [A] 消息预处理
    //   - getMessagesAfterCompactBoundary() → 获取压缩边界后的消息
    //   - applyToolResultBudget() → 大工具结果裁剪
    //   - snipCompactIfNeeded() → 片段压缩 (feature flag)
    //   - microcompact → 微压缩
    //   - applyCollapsesIfNeeded() → 上下文折叠 (feature flag)

    // [B] 自动压缩
    //   autocompact() → 如果 token 超过阈值，调用 Claude 生成摘要替代旧消息

    // [C] API 调用
    //   yield* from API stream (services/api/claude.ts)
    //   → 流式接收 assistant message (text + tool_use blocks)

    // [D] 流式工具执行 (StreamingToolExecutor)
    //   → 边收流边排队工具调用
    //   → stream 结束后执行 runTools()

    // [E] 工具调度 (toolOrchestration.ts)
    //   → partitionToolCalls(): 分析哪些工具可并行
    //   → read-only 工具并发执行
    //   → 写操作工具串行执行
    //   → 收集 tool results

    // [F] 消息回注
    //   → 将 tool results 作为 UserMessage 推入 messages

    // [G] 继续判断
    //   → stop_reason === 'tool_use' → continue (回到循环顶部)
    //   → stop_reason === 'end_turn' → return Terminal
    //   → stop_reason === 'max_tokens' → recovery 尝试 (最多3次)
    //   → maxTurns 限制检查

    // [H] 队列命令消费
    //   → 检查 messageQueue 中是否有待处理的 slash 命令
    //   → 如果有，注入命令消息并 continue
  }
}
```

#### 步骤 10: API 调用

**文件**: `src/services/api/claude.ts`

```typescript
// 核心函数（推测命名，实际导出见 query.ts 的 deps.fetch）
// 使用 @anthropic-ai/sdk 的 Beta Messages API
// 支持流式 (stream: true)
// 构建参数: system prompt, messages, tools schema, model, max_tokens, thinking, betas
```

请求通过 `@anthropic-ai/sdk` 发出，使用 Beta API 支持 extended thinking、tool use、cache 等功能。

#### 步骤 11: 工具调度

**文件**: `src/services/tools/toolOrchestration.ts:19-82`

```typescript
export async function* runTools(toolUseMessages, assistantMessages, canUseTool, toolUseContext) {
  for (const { isConcurrencySafe, blocks } of partitionToolCalls(toolUseMessages, toolUseContext)) {
    if (isConcurrencySafe) {
      // 并发执行 read-only 工具 (最大并发 10)
      yield* runToolsConcurrently(blocks, ...)
    } else {
      // 串行执行写操作工具
      yield* runToolsSerially(blocks, ...)
    }
  }
}
```

`partitionToolCalls()` 的分区策略：
- 每个工具通过 `tool.isConcurrencySafe(input)` 声明自己是否只读
- 连续的只读工具被分到同一个并发批次
- 一旦遇到非只读工具，单独成一个串行批次

#### 步骤 12: 单个工具执行

**文件**: `src/services/tools/toolExecution.ts`

```
runToolUse(toolUse, assistantMessage, canUseTool, toolUseContext)
  │
  ├─ 1. findToolByName() → 找到对应 Tool 对象
  ├─ 2. tool.inputSchema.safeParse(input) → Zod 校验输入
  ├─ 3. canUseTool() → 权限检查 (hooks/useCanUseTool.tsx)
  │     ├─ hasPermissionsToUseTool() → 规则匹配
  │     ├─ 自动模式分类器 (feature flag)
  │     └─ 用户交互询问 (ask behavior)
  ├─ 4. executePreToolUseHooks() → 执行前置钩子
  ├─ 5. tool.call(input, context, progressCallback) → 实际执行
  ├─ 6. executePostToolUseHooks() → 执行后置钩子
  └─ 7. 构建 ToolResultBlockParam → 作为 UserMessage 返回
```

#### 步骤 13: 状态更新

**文件**: `src/state/store.ts`, `src/state/AppStateStore.ts`

```typescript
// store.ts — 极简状态管理 (类 Zustand)
export function createStore<T>(initialState, onChange?) {
  let state = initialState
  const listeners = new Set<Listener>()
  return {
    getState: () => state,
    setState: (updater) => { /* 通知 listeners */ },
    subscribe: (listener) => { /* 注册/注销 */ }
  }
}
```

`AppState` 通过 `setAppState(prev => ({ ...prev, ... }))` 更新，React 组件通过 `useAppState()` hook 订阅变化，实现 TUI 实时刷新。

#### 步骤 14: 输出渲染

**REPL 模式**: React/Ink 组件树自动重渲染 → 终端输出
**Headless 模式**: QueryEngine 的 `AsyncGenerator` yield 消息 → `cli/print.ts` 格式化输出到 stdout

---

## 第三阶段：核心模块拆解

### 3.1 `src/main.tsx` — 程序入口

**模块职责**: CLI 入口，负责参数解析、初始化所有子系统、分流到不同执行模式

**核心函数**:
- Commander `.action()` 回调 (~2000 行) — 主逻辑
- `logSessionTelemetry()` — 遥测
- `isBeingDebugged()` — 反调试保护

**关键依赖**:
- `@commander-js/extra-typings` — CLI 框架
- `./replLauncher.js` — REPL 启动
- `./cli/print.js` — headless 执行
- `./entrypoints/init.js` — 安全/信任初始化
- `./services/mcp/client.js` — MCP 连接
- `./state/store.js` — 状态创建

**最重要的设计点**:
1. **性能优先的启动序列**: 第 1-20 行的三个副作用 (`profileCheckpoint`, `startMdmRawRead`, `startKeychainPrefetch`) 必须在 import 之前执行，利用 import 时间做并行 IO
2. **Feature Flags 的 DCE (Dead Code Elimination)**: 大量使用 `feature('COORDINATOR_MODE')` 等编译时常量，配合 `require()` 实现条件编译，未启用的功能在构建时被完全移除
3. **延迟 require 打破循环依赖**: 如 `getTeammateUtils = () => require('./utils/teammate.js')`

**建议继续跟读**: `src/entrypoints/init.ts`, `src/interactiveHelpers.tsx`

---

### 3.2 `src/QueryEngine.ts` — 会话引擎

**模块职责**: 封装会话状态和查询生命周期，一个 QueryEngine 实例 = 一个对话

**核心类型**:
```typescript
// QueryEngineConfig — 构造参数
type QueryEngineConfig = {
  cwd: string
  tools: Tools
  commands: Command[]
  mcpClients: MCPServerConnection[]
  agents: AgentDefinition[]
  canUseTool: CanUseToolFn
  getAppState: () => AppState
  setAppState: (f: (prev: AppState) => AppState) => void
  initialMessages?: Message[]
  readFileCache: FileStateCache
  customSystemPrompt?: string
  appendSystemPrompt?: string
  maxTurns?: number
  maxBudgetUsd?: number
  thinkingConfig?: ThinkingConfig
  // ...
}

// QueryEngine class
class QueryEngine {
  private mutableMessages: Message[]        // 消息历史（跨 turn 持久）
  private abortController: AbortController  // 取消控制
  private totalUsage: NonNullableUsage      // token 用量累计
  private readFileState: FileStateCache     // 文件状态 LRU 缓存
  private discoveredSkillNames: Set<string> // turn 内技能发现追踪

  async *submitMessage(prompt, options): AsyncGenerator<SDKMessage> { ... }
}
```

**关键依赖**:
- `./query.js` — 实际查询循环
- `./utils/processUserInput/processUserInput.js` — 输入预处理
- `./utils/queryContext.js` — system prompt 组装
- `./services/api/claude.js` — API 调用

**最重要的设计点**:
1. **AsyncGenerator 模式**: `submitMessage()` 返回 `AsyncGenerator<SDKMessage>`，允许调用方 (SDK/REPL) 以流的方式消费结果
2. **两次 processUserInputContext 构建**: 第一次在 slash 命令处理前（line 335），第二次在处理后（line 492），因为 slash 命令可能改变模型、工具列表等
3. **Transcript 持��化时机**: 在进入 query 循环之前就持久化用户消息（line 450），确保进程被杀也能 `--resume`

**建议继续跟读**: `src/query.ts`, `src/cli/print.ts`

---

### 3.3 `src/query.ts` — 查询循环

**模块职责**: 核心 while(true) 循环，驱动 API 调用 → 工具执行 → 继续/终止

**核心类型**:
```typescript
type QueryParams = {
  messages: Message[]
  systemPrompt: SystemPrompt
  userContext: { [k: string]: string }
  systemContext: { [k: string]: string }
  canUseTool: CanUseToolFn
  toolUseContext: ToolUseContext
  fallbackModel?: string
  querySource: QuerySource
  maxTurns?: number
  taskBudget?: { total: number }
}

// 循环内部状态
type State = {
  messages: Message[]
  toolUseContext: ToolUseContext
  autoCompactTracking: AutoCompactTrackingState | undefined
  maxOutputTokensRecoveryCount: number
  turnCount: number
  transition: Continue | undefined  // 上一次迭代为什么继续
}
```

**关键依赖**:
- `./services/tools/toolOrchestration.js` — `runTools()`
- `./services/compact/autoCompact.js` — 自动压缩
- `./services/compact/snipCompact.js` — 片段压缩
- `./utils/attachments.js` — memory/skill 附件注入
- `./query/config.js` + `./query/deps.js` — 配置和依赖注入

**最重要的设计点**:
1. **复合压缩策略**: 每次循环迭代都执行 `snip → microcompact → contextCollapse → autocompact` 四层压缩，确保上下文不会溢出
2. **max_tokens 恢复机制**: 如果 API 返回 `max_output_tokens`，最多重试 3 次（line 164 `MAX_OUTPUT_TOKENS_RECOVERY_LIMIT`）
3. **依赖注入测试友好**: `QueryDeps` 接口允许注入 mock（`deps.microcompact`, `deps.autocompact`, `deps.uuid` 等）
4. **Thinking 规则注释**: line 152-163 的 "wizard rules" 解释了 thinking block 的 API 约束——必须保持到轨迹结束

**建议继续跟读**: `src/query/config.ts`, `src/query/transitions.ts`, `src/query/stopHooks.ts`

---

### 3.4 `src/Tool.ts` — 工具抽象

**模块职责**: 定义所有工具的统一接口契约

**核心类型** (精简):
```typescript
type Tool<Input, Output, P extends ToolProgressData> = {
  // 身份
  name: string
  aliases?: string[]

  // Schema
  inputSchema: z.ZodSchema<Input>   // Zod 校验
  outputSchema?: z.ZodSchema<Output>

  // 行为标志
  isEnabled: () => boolean
  isReadOnly: () => boolean
  isDestructive: () => boolean
  isConcurrencySafe: (input: Input) => boolean  // 决定能否并发

  // 执行
  call: (input: Input, context: ToolUseContext, progress: (p: P) => void) => Promise<Output>

  // 权限
  checkPermissions: (input: Input, context: ToolUseContext) => Promise<PermissionResult>

  // Prompt 贡献
  prompt: (context: ToolUseContext) => string  // 写入 system prompt 的工具描述

  // 加载策略
  shouldDefer?: boolean      // 延迟加载（不写入初始 prompt）
  alwaysLoad?: boolean       // 即使 deferred 也始终加载

  // MCP 标记
  isMcp?: boolean
  mcpInfo?: { serverName: string; toolName: string }
}

// 执行上下文
type ToolUseContext = {
  options: { commands, tools, mcpClients, mainLoopModel, ... }
  abortController: AbortController
  readFileState: FileStateCache
  getAppState: () => AppState
  setAppState: (f) => void
  handleElicitation?: (serverName, params) => Promise<ElicitResult>
  queryTracking?: QueryChainTracking
  // ...
}
```

**最重要的设计点**:
1. **`isConcurrencySafe` 是工具并发的关键**: 返回 true 的工具可以和其他 safe 工具并发，false 则必须串行
2. **`shouldDefer` 延迟加载**: 不常用的工具不写入 system prompt（节省 token），等到模型实际需要时才加载
3. **`ToolPermissionContext`**: 使用 `DeepImmutable<>` 包装，防止意外修改权限状态

**建议继续跟读**: 任意一个具体工具实现（如 `tools/BashTool/BashTool.tsx`）

---

### 3.5 `src/state/*` — 状态管理

**模块职责**: 全局可观察状态，驱动 UI 更新和跨模块通信

**核心文件**:

| 文件 | 职责 |
|------|------|
| `state/store.ts` (35行) | 极简 Store 实现 (getState/setState/subscribe) |
| `state/AppStateStore.ts` (200+行) | AppState 类型定义，`getDefaultAppState()` |
| `state/AppState.ts` | React context provider，`useAppState()` hook |
| `state/onChangeAppState.ts` | Store 变化时的副作用 |
| `bootstrap/state.ts` (300+行) | Session 级全局状态 (非 Store，直接的模块变量) |

**AppState 结构** (关键字段):
```typescript
type AppState = DeepImmutable<{
  settings: SettingsJson
  verbose: boolean
  mainLoopModel: ModelSetting
  toolPermissionContext: ToolPermissionContext  // 权限规则
  mcp: { clients, tools, commands, resources } // MCP 状态
  plugins: { enabled, disabled, errors }       // 插件状态
  kairosEnabled: boolean                       // Assistant 模式
  replBridgeEnabled: boolean                   // 远程桥接
  // ... 50+ 字段
}> & {
  tasks: { [taskId]: TaskState }               // 可变：含函数类型
  agentNameRegistry: Map<string, AgentId>      // 可变：agent 名称注册
}
```

**最重要的设计点**:
1. **不是 Redux/Zustand**: 自己实现的 35 行 Store，无 middleware、无 selector 优化，靠 `Object.is` 做变化检测
2. **DeepImmutable 但有例外**: `tasks` 和 `agentNameRegistry` 因为包含函数类型/Map 无法冻结，排除在 DeepImmutable 之外
3. **双层状态**: `AppState`(Store) 用于 UI 绑定的状态；`bootstrap/state.ts` 用于不需要 UI 响应的 session 元数据（遥测计数器、模型字符串等）

**建议继续跟读**: `src/state/AppState.ts`（React context 绑定）, `src/hooks/useAppState.ts`

---

### 3.6 `src/services/tools/*` — 工具调度

**模块职责**: 管理工具执行的并发控制、流式执行、结果收集

**核心文件**:

| 文件 | 职责 |
|------|------|
| `toolOrchestration.ts` (189行) | 入口 `runTools()` — 分区 + 并发/串行调度 |
| `toolExecution.ts` | 单个工具执行: 校验 → 权限 → hooks → call → hooks |
| `StreamingToolExecutor.ts` | 流式执行: 边收 API stream 边排队工具 |

**`partitionToolCalls()` 策略**:
```
[Glob, Grep, FileRead, FileEdit, Bash]
→ 分区为:
  Batch 1: [Glob, Grep, FileRead]  (isConcurrencySafe=true, 并发执行)
  Batch 2: [FileEdit]               (isConcurrencySafe=false, 串行)
  Batch 3: [Bash]                   (isConcurrencySafe=false, 串行)
```

**最重要的设计点**:
1. **最大并发度 10**: `getMaxToolUseConcurrency()` 默认 10，可通过 `CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY` 环境变量调整
2. **StreamingToolExecutor**: 在 API stream 还在接收时就开始执行已完成的工具，减少端到端延迟
3. **Context modifier 模式**: 工具执行可能修改上下文（如 `FileEditTool` 更新 `readFileState`），通过 `contextModifier` 回调安全地合并

**建议继续跟读**: `src/services/tools/StreamingToolExecutor.ts`

---

### 3.7 `src/services/mcp/*` — MCP 协议

**模块职责**: 管理 MCP (Model Context Protocol) 服务器的连接、工具、命令、资源

**核心文件**:

| 文件 | 职责 |
|------|------|
| `types.ts` (259行) | MCP 配置 schema (Zod)、连接状态类型 |
| `client.ts` | `getMcpToolsCommandsAndResources()` — 连接所有 MCP 服务器 |
| `config.ts` | MCP 配置解析和去重 |
| `channelPermissions.ts` | MCP 服务器的权限管理 |

**MCP 连接状态机**:
```
PendingMCPServer → ConnectedMCPServer (成功)
                 → FailedMCPServer (错误)
                 → NeedsAuthMCPServer (需要认证)
                 → DisabledMCPServer (被禁用)
```

**配置来源 (ConfigScope)**:
```
'local' | 'user' | 'project' | 'dynamic' | 'enterprise' | 'claudeai' | 'managed'
```

**传输协议**:
```
'stdio' | 'sse' | 'sse-ide' | 'http' | 'ws' | 'sdk'
```

**最重要的设计点**:
1. **MCP 工具被包装为 Tool 对象**: 连接后的 MCP server 暴露的工具会被转化为标准 `Tool` 接口，和内置工具统一调度
2. **MCP 技能 (MCP Skills)**: Feature flag 控制，MCP server 的 prompts 也可以作为 skill 暴露

**建议继续跟读**: `src/services/mcp/client.ts`（完整连接流程）

---

### 3.8 `src/skills/*` — 技能系统

**模块职责**: 技能是可复用的 prompt 模板，可被模型或用户通过 `/` 命令调用

**核心文件**:

| 文件 | 职责 |
|------|------|
| `bundledSkills.ts` | `BundledSkillDefinition` 类型 + `registerBundledSkill()` |
| `bundled/index.ts` | `initBundledSkills()` — 注册所有内置技能 |
| `loadSkillsDir.ts` | 从文件系统加载用户自定义技能 |

**技能的本质是 Command**: 技能被注册为 `Command` 对象（type: 'prompt'），统一到命令系统中：
```typescript
const command: Command = {
  type: 'prompt',
  name: definition.name,
  source: 'bundled',
  loadedFrom: 'bundled',
  getPromptForCommand: async (args, ctx) => { ... },  // 返回 ContentBlockParam[]
}
```

**技能来源** (`loadedFrom`):
```
'commands_DEPRECATED' | 'skills' | 'plugin' | 'managed' | 'bundled' | 'mcp'
```

**SkillTool 的执行方式** (`tools/SkillTool/SkillTool.ts`):
- 模型调用 `Skill` 工具 → 找到匹配的 Command → 调用 `getPromptForCommand()` 获取 prompt
- 将 prompt 注入到当前对话上下文（或 fork 成子对话）

**最重要的设计点**:
1. **Skill ≠ Tool**: Skill 是 prompt 模板（Command 类型），Tool 是执行能力。SkillTool 是一个把 skill 暴露为 tool 的桥梁
2. **Bundled skill 的文件解压**: 技能可以附带文件（`files` 字段），首次调用时解压到磁盘，后续读取

**建议继续跟读**: `src/tools/SkillTool/SkillTool.ts`, `src/skills/bundled/` 下的具体技能

---

### 3.9 `src/commands.ts` — 命令系统

**模块职责**: 注册和管理所有 slash 命令，合并多个来源

**命令来源**:
```
内置命令 (80+) ← commands.ts 直接 import
  + bundled skills ← getBundledSkills()
  + 用户技能目录 ← getSkillDirCommands()
  + 动态技能 ← getDynamicSkills()
  + 插件命令 ← getPluginCommands()
  + 插件技能 ← getPluginSkills()
  + 内置插件技能 ← getBuiltinPluginSkillCommands()
```

**Command 类型** (`types/command.ts`):
```typescript
// 三种命令变体 (discriminated union)
type Command =
  | PromptCommand    // 执行 getPromptForCommand() 生成 prompt 注入对话
  | LocalCommand     // 执行 load() 函数，轻量级 JS 逻辑
  | LocalJSXCommand  // 返回 React 组件渲染到 TUI
```

**关键依赖的 Feature Flags**:
```
COORDINATOR_MODE, KAIROS, PROACTIVE, BRIDGE_MODE, VOICE_MODE,
HISTORY_SNIP, WORKFLOW_SCRIPTS, EXPERIMENTAL_SKILL_SEARCH, ...
```

大量命令是条件加载的：
```typescript
const voiceCommand = feature('VOICE_MODE')
  ? require('./commands/voice/index.js').default : null
```

---

## 第四阶段：7 步阅读路线图

### Step 1: 理解工具契约
**读**: `src/Tool.ts` (793行，全部读完)  
**目标**: 理解 Tool 泛型接口的每个字段含义  
**读完应能回答**:
- 一个工具需要实现哪些方法？
- `isConcurrencySafe` 和 `isReadOnly` 有什么区别？
- `ToolUseContext` 里有哪些信息可用？
- `shouldDefer` 是如何节省 token 的？
- 权限检查的 `PermissionResult` 有哪些类型？

### Step 2: 理解一个具体工具的完整实现
**读**: `src/tools/BashTool/BashTool.tsx` + `src/tools/GrepTool/GrepTool.ts`  
**目标**: 从具体实现理解抽象接口  
**读完应能回答**:
- `call()` 方法怎么拿输入、怎么返回结果？
- BashTool 如何判断命令是否只读（`isConcurrencySafe`）？
- 工具的 `prompt()` 方法返回什么？
- 权限检查在什么时机被调用？

### Step 3: 理解查询循环
**读**: `src/query.ts` (重点 200-500 行)  
**辅助**: `src/query/config.ts`, `src/query/transitions.ts`  
**目标**: 理解 while(true) 循环的完整流程  
**读完应能回答**:
- 一轮循环做了哪几件事？顺序是什么？
- 什么条件下循环会继续？什么条件下终止？
- 压缩有几层？执行顺序是什么？
- `max_output_tokens` 恢复是怎么工作的？
- 消息队列（命令注入）在循环的哪个位置被消费？

### Step 4: 理解会话引擎
**读**: `src/QueryEngine.ts` (全部)  
**辅助**: `src/utils/processUserInput/processUserInput.ts`  
**目标**: 理解用户输入到 query 循环的完整路径  
**读完应能回答**:
- `submitMessage()` 在调用 `query()` 之前做了哪些准备？
- system prompt 是怎么组装的？优先级顺序？
- processUserInput 处理了哪些输入类型？
- slash 命令和普通文本的分流点在哪？
- transcript 持久化的时机和原因？

### Step 5: 理解状态和启动
**读**: `src/state/store.ts` + `src/state/AppStateStore.ts` + `src/main.tsx` (重点行 900-1100 CLI 定义, 2200-3100 初始化)  
**目标**: 理解系统如何从 0 到可运行  
**读完应能回答**:
- AppState 有多少个字段？哪些是可变的？
- Store 的 subscribe 机制是怎么工作的？
- main.tsx 的初始化序列中哪些是并行的？
- REPL 模式和 headless 模式在哪里分流？
- Feature flags 是怎么实现死代码消除的？

### Step 6: 理解工具调度和 MCP
**读**: `src/services/tools/toolOrchestration.ts` + `src/services/tools/toolExecution.ts` + `src/services/mcp/types.ts`  
**目标**: 理解多工具并发和外部服务集成  
**读完应能回答**:
- partitionToolCalls 的分区策略具体是什么？
- 并发执行时的 context modifier 怎么处理？
- 单个工具执行经过哪些步骤？
- MCP server 有哪些连接状态？
- MCP 工具如何被包装成标准 Tool？

### Step 7: 理解命令和技能系统
**读**: `src/commands.ts` + `src/skills/bundledSkills.ts` + `src/tools/SkillTool/SkillTool.ts`  
**辅助**: 选一个内置技能看实现（如 `src/skills/bundled/` 下的文件）  
**目标**: 理解可扩展性机制  
**读完应能回答**:
- Command 的三种类型 (Prompt/Local/LocalJSX) 各自怎么执行？
- Skill 和 Command 是什么关系？
- SkillTool 是怎么把 skill 暴露给模型的？
- 命令来自哪些来源？加载顺序是什么？
- 如何添加一个新的 bundled skill？

---

## 第五阶段：学习笔记

### 项目一句话定义

Claude Code 是一个**基于 TypeScript + React/Ink 的终端 AI 编程助手**，通过 Tool-use 驱动的 while(true) 循环，让 Claude 模型能操作本地文件系统、执行 Shell 命令、连接 MCP 服务，完成真实的编程任务。

### 架构总览

```
CLI 入口 (Commander.js)
    ↓
初始化子系统 (Tools, Commands, MCP, State, Skills, Plugins)
    ↓
分流 ─── 交互模式 → React/Ink REPL
      └── 无头模式 → QueryEngine → stdout
    ↓
用户输入 → processUserInput()
    ↓
QueryEngine.submitMessage()
    ↓
query() while(true) 循环:
  压缩 → API 调用 → 流式解析 → 工具调度 → 结果回注 → 继续/终止
    ↓
渲染输出
```

### 请求主链路

1. **入口**: `main.tsx` Commander `.action()` 回调
2. **初始化**: `init()` + `getTools()` + `getCommands()` + MCP 连接 (并行)
3. **分流**: headless → `cli/print.ts`; 交互 → `screens/REPL.tsx`
4. **输入处理**: `processUserInput()` — slash 命令分流 / 普通文本构建 UserMessage
5. **会话管理**: `QueryEngine.submitMessage()` — 组装 system prompt + 创建 ToolUseContext
6. **查询循环**: `query()` — while(true) { 压缩 → API → 工具 → 回注 }
7. **API 调用**: `services/api/claude.ts` — Beta Messages API 流式调用
8. **工具调度**: `toolOrchestration.ts` — 分区 + 并发/串行执行
9. **工具执行**: `toolExecution.ts` — 校验 → 权限 → hooks → call → hooks
10. **状态更新**: `store.setState()` → React 重渲染

### 核心抽象

| 抽象 | 文件 | 说明 |
|------|------|------|
| `Tool<Input, Output, Progress>` | `Tool.ts` | 所有工具的统一接口 |
| `Command` (discriminated union) | `types/command.ts` | 三种命令变体 |
| `Message` (discriminated union) | `types/message.ts` | 所有消息类型 |
| `Store<T>` | `state/store.ts` | 极简可观察状态 |
| `AppState` | `state/AppStateStore.ts` | 全局应用状态 |
| `ToolUseContext` | `Tool.ts` | 工具执行环境 |
| `SystemPrompt` (branded type) | `utils/systemPromptType.ts` | 名义类型的 string[] |
| `MCPServerConnection` (union) | `services/mcp/types.ts` | MCP 连接状态机 |
| `BundledSkillDefinition` | `skills/bundledSkills.ts` | 内置技能定义 |
| `QueryParams` / `State` | `query.ts` | 查询循环的输入和内部状态 |

### 关键设计模式

1. **AsyncGenerator 驱动循环**: `query()` 和 `runTools()` 都是 `async function*`，yield 消息给上层消费。这让 REPL 和 SDK 可以用同一个引擎，只需不同的消费方式
2. **Feature Flag DCE**: `feature('FLAG_NAME')` 是编译时常量，配合 `require()` 实现条件编译。未启用的代码块在构建时被完全移除，不占用 bundle 体积
3. **分区并发**: `partitionToolCalls()` 将工具调用分为 read-only 批次（并发）和 write 批次（串行），在安全性和性能间取得平衡
4. **Branded Types**: `SystemPrompt` 使用 `__brand` 实现名义类型，防止普通 string[] 被误用为 system prompt
5. **DeepImmutable + 例外**: AppState 大部分用 `DeepImmutable<>` 保护，但 `tasks` 和 `agentNameRegistry` 因为含函数/Map 必须排除
6. **延迟加载 + 打破循环**: 大量 `const X = () => require('...')` 既延迟了模块加载，又打破了循环依赖
7. **复合压缩管线**: snip → microcompact → contextCollapse → autocompact，四层压缩确保长对话不溢出上下文窗口

### 我目前最应该关注的模块

1. **`query.ts`** — 这是整个系统的心脏，理解它就理解了 80% 的运行时行为
2. **`Tool.ts`** — 这是整个工具系统的契约，所有工具都实现这个接口
3. **`toolOrchestration.ts`** — 理解工具如何被安全高效地调度

### 后续深挖问题清单

- [ ] `services/compact/autoCompact.ts` — 自动压缩的触发条件和摘要生成策略是什么？
- [ ] `services/api/claude.ts` 的完整 API 调用构造 — betas、cache、tool choice 如何配置？
- [ ] `hooks/useCanUseTool.tsx` — 权限决策的完整流程（auto mode classifier 如何工作？）
- [ ] `tools/AgentTool/AgentTool.ts` — 子 agent 的创建和通信机制
- [ ] `services/tools/StreamingToolExecutor.ts` — 流式工具执行如何与 API stream 协作？
- [ ] `screens/REPL.tsx` 完整结构 — 输入框、消息渲染、状态栏如何组合？
- [ ] `ink/*` — 自定义终端渲染引擎和标准 Ink 有什么区别？
- [ ] `bridge/` — 远程桥接模式如何工作？
- [ ] `coordinator/` — 多 agent 协调器模式的架构
- [ ] `services/compact/snipCompact.ts` — snip 压缩和 autocompact 的区别和协作
- [ ] `utils/permissions/` — 完整的权限系统（mode, rules, classifier, hooks）
- [ ] `entrypoints/` — SDK 入口和 CLI 入口的差异
- [ ] `migrations/` — 配置迁移系统如何保证向后兼容
- [ ] `utils/model/model.ts` — 模型选择、fallback、deprecation 逻辑

### 关键文件速查表

| 你想了解... | 去读... |
|------------|--------|
| 程序怎么启动 | `src/main.tsx:900-1100` (CLI), `2200-3100` (初始化) |
| 一次请求的完整流程 | `src/query.ts:219-500` |
| 工具怎么定义 | `src/Tool.ts` |
| 工具怎么被调用 | `src/services/tools/toolOrchestration.ts` + `toolExecution.ts` |
| 状态怎么管理 | `src/state/store.ts` + `AppStateStore.ts` |
| system prompt 怎么组装 | `src/utils/systemPrompt.ts` + `utils/queryContext.ts` |
| 命令怎么注册 | `src/commands.ts` |
| 技能怎么工作 | `src/skills/bundledSkills.ts` + `tools/SkillTool/SkillTool.ts` |
| MCP 怎么连接 | `src/services/mcp/client.ts` + `types.ts` |
| 权限怎么检查 | `src/hooks/useCanUseTool.tsx` + `utils/permissions/` |
| 上下文怎么压缩 | `src/services/compact/autoCompact.ts` |
| UI 怎么渲染 | `src/screens/REPL.tsx` + `src/components/` |
| API 怎么调用 | `src/services/api/claude.ts` |

---

> **关于推测标注**: 本文档中所有分析均基于实际代码阅读。由于源码是从 sourcemap 还原，部分函数命名和行号可能因 minification 有微小偏差。`services/api/claude.ts` 的内部 API 调用函数名称未完整确认（只读了前 100 行），为推测推断。其他分析均有代码证据支持。

> **覆盖度**: 本文档覆盖了项目约 20% 最核心的代码路径。剩余 80% 建议按"后续深挖问题清单"逐项展开，每个问题对应 1-3 个文件的深读。
