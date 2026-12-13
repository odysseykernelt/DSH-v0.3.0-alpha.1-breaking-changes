# DSH v0.3.0-alpha.1 破坏性变更清单

DeepSeek Harness 从 **v0.2.2-rc.5** 到 **v0.3.0**（tag `dsh-v0.3.0-rc.1`）的升级指南里，会打碎现有插件的部分。

官方 upgrade-guide 一共 **78 个条目**，多数是新增功能；这份清单只挑会改签名、删 API、换语义的，按「插件会碰到哪一层」归类，每条给影响面和改法。

> 口径：只按官方 guide 原文整理，不含个人环境信息。你的插件是否命中，用第七节的方法自查。

---

## 一页速览

| 层 | 最致命的变化 |
|---|---|
| 工具注册 | `ToolExecutor` → `ToolRegistry`；`register(tool,{when})`/`schemas()`/`resolve()`/`executable()`/`definitions()` 全部移除 |
| Agent | `AgentLoop.createAgent/resume/createFromData` 转私有；`agents:` 配置数组不再支持，写了直接配置校验失败 |
| Session | `Session.create`/`fromRestore`、`SessionStore.create/prepare/fork` 全移除，改 `ctx.sessionData` + `ctx.sessions` |
| 事件 | `ctx.emit()` 改为跑完所有监听器后抛 `AggregateError` |
| 前端 | React 19、前端包动态加载、slot props 标准化、`dsh-client-ui-rewind` 整包移除 |
| 运行时 | Node 最低 **24.22.3** / 26.13.1 |

---

## 一、工具注册（影响面最广）

目录项：`v0.2.3-alpha.2/tool-registry-roots`、`v0.2.3-alpha.2/invalid-tool-arguments-code`

- 包改名：`@deepseek-ai/dsh-tool-executor-native` → `@deepseek-ai/dsh-tool-registry-native`；`-ptc` 同理。插件名 `native-tool-registry` / `ptc-tool-registry`，Loader 行名 `tool-registry-native` / `tool-registry-ptc`。配置字段不变。
- `setExecutor()` → `ctx.tools.setRoot(registry)`。`ToolExecutor { sections?, describe(), execute() }` 换成 `ToolRegistry`（`register()`、`include()`、`get()`、`getAll()`，**没有 `execute()`**）。
- 移除：`register(tool, { when })`、`resolve()`、`executable()`、`definitions()`、`schemas()`、`ResolvedToolSet`、`ToolActivationContext`、`ToolActivationError`；PTC 的 `/run-code` 入口、`createRunCodeTool()`、`RunCodeConfig`；不再产生 `TOOL_ACTIVATION_FAILED`。
- `TOOL_EXECUTOR_UNAVAILABLE` 改名 `TOOL_REGISTRY_UNAVAILABLE`。
- PTC 根注册表下 `ctx.tools.get()` 只能看到 `run_code`。
- `@deepseek-ai/dsh-tools/pipeline`：`executeToolBatch(input, pipeline)` 去掉 `maxParallel`，改用 `DEFAULT_MAX_PARALLEL_TOOL_CALLS`；`ToolExecutionSource.get()` 改必需；`reject(name, nested)` → `reject(exec)`；`ToolNotFoundError(toolName, callable?)`。
- 工具提示词段改由 `ToolDefinition.guidance` 承载。

要点：**单参 `ctx.tools.register(tool)` 还活着**（ToolRegistry 仍暴露 `register()`，作用域注册保留）；死的是带谓词的二参形式、`schemas()` 那一套批量声明、以及 `resolve()`。

## 二、Agent 创建

目录项：`v0.2.3-alpha.4/agent-creation-registry`、`v0.2.3-alpha.4/declarative-agent-config`

- `AgentLoop.createAgent()` / `resume()` / `createFromData()` 改私有；改用 `ctx.agents.create()` / `resume()` / `createFromData()`，返回 `AgentHandle`，所有权绑在调用方上下文上。
- `ctx.agentLoop.create(id, options?, meta?)` 保留，返回 `ctx.agents.create()` 建的 `Agent`。
- 启动器标识机制移除：`CONFIGURED_AGENT_IDENTITIES_KEY`、`LauncherAgentIdentity`、`ConfiguredAgentIdentities`、`ctx.configuredAgentIdentities` 全部不存在。
- `dsh-agent-loop` 不再接受 `agents` 配置数组（`agents[].id/provider/model/reasoningEffort/maxTokens/cwd/sessionId/resumeSessionId`），也不再于插件加载时创建/恢复 Agent。**仍写 `agents:`（含 `agents: []`）的 profile / overlay 会在加载时配置校验失败。**
- `agent-loop/config-start-failed` 事件移除，监听器要删。
- `maxParallelToolCalls` 仍是唯一配置字段。
- 迁移：需要固定标识的，首次创建、之后恢复；捕获 `SessionPersistenceNotFoundError` 再创建；用 `ctx.effect()` 绑 `handle.dispose()`。

## 三、Session

目录项：`v0.2.3-alpha.3/session-construction-data`、`session-data-package`、`session-store-package`、`session-empty-seed`、`tool-call-parent`；`v0.2.3-alpha.4/session-data-service-binding`、`session-projection-publication`、`session-projection-stopped-units`、`session-state-map`、`session-panel-activities-api`、`projection-cache-cached-snapshot-options`；`v0.2.3-alpha.3/session-panel-indicator-removed`

- 移除：`Session.create`、`Session.fromRestore`、`SessionStore.create(id, options)`、`SessionStore.prepare`、`SessionStore.fork`；隐式 `session-<n>` id 也移除。
- 移除类型：`CreateSessionOptions`、`PrepareSessionOptions`、`RestoredSessionOptions`、`SessionForkSource`。
- 新路径：
  - `ctx.sessionData.create(id, meta?, options?)` 或 `create(header, options?)`（header 由 `buildSessionHeader(id, meta?)` 建）
  - `ctx.sessionData.open(id, { mode: 'write' })`；恢复用 `mode: 'restore'`
  - `parentData.fork(childId, { at, meta? })`，`at` 必填
  - `ctx.sessions.prepare(data, options)`
  - `Session.fromData(data, options)`（不经 Store）
  - 发布流程：`await data.flush()` → `enter(session)` → `announce(session)`，teardown 后调用方关数据
- fork 默认继承源 cwd，`meta.cwd` 可覆盖。
- 存储格式、文件、事件、血缘字段不变。

## 四、事件

目录项：`v0.2.3-alpha.3/cordis-emit-error-isolation`、`cordis-listener-removal-snapshot`

- `ctx.emit()` 现在**跑完全部监听器再抛 `AggregateError`**，message 为 `one or more listeners of event "<name>" failed`，`.errors` 按监听器顺序存抛出的值。
- 监听器返回的 promise 被拒时，只以 error 级记到该监听器的 logger，不再逃逸成 unhandledRejection。
- 会踩到的写法：按监听器错误类型 catch 的、`await ctx.plugin()` / fiber 期望拿到那个错误的、依赖进程级 unhandledRejection 的。
- `ctx.parallel()` 仍是 AggregateError 行为；`ctx.serial()` 在第一个拒绝处停止，不能直接替代 emit。
- Cordis 上游升到 4.0.0-rc.12，Loader / Include API、YAML 解析、配置校验都要适配。

## 五、前端 / Web 插件

- `react-19-client-runtime`：前端 React 19。
- `client-packages-dynamic-plugins`：前端插件包改动态加载。
- `hoc-slot-children-outlet`：slot children outlet 变化。
- `slot-class-name-props` / `theme-standard-prop` / `responsive-standard-props`：slot 的 `className`、`theme`、`responsive` 改标准 props。
- `chat-node-presentation-hook`：聊天节点呈现 hook 变化。
- `general-settings-group-slots`：通用设置分组 slot。
- alpha.2 新增、alpha.3 又删除：会话状态面板指示器 API（`session-panel-indicators` → `session-panel-indicator-removed`）。
- `v0.3.0-alpha.1/client-ui-rewind-removed`：`@deepseek-ai/dsh-client-ui-rewind` bundle、`ctx.rewind` 服务、`rewind` Remote、已发消息下的撤回按钮全部移除。装过的要 `dsh plugin --profile <name> remove @deepseek-ai/dsh-client-ui-rewind`，并清 `cordis.patch.yml` / `compatibility.json`。
- 前端插件包标准化：`ui-slots`、`ui-primitives`、`ui-dockkit`、`ui-react` 以插件包形式提供，样式在挂载时安装。
- 按包启用实验性 JS 与样式隔离；依赖旧插槽 DOM 层级的选择器要改。
- Cordis 插件配置从「仅后端读取」改成前后端都可读，volatile 实时同步。

## 六、其他

- `node-24-22-3`：Node 最低 24.22.3 / 26.13.1。
- `invalid-tool-arguments-code`：工具失败返回结构化错误名 + 错误码，部分错误码改名（如 `TOOL_EXECUTOR_UNAVAILABLE` → `TOOL_REGISTRY_UNAVAILABLE`）。
- `office-tools-renamed-document`：Office 工具改名，统一走 `/office`。
- 模型目录与请求默认值：`models-remote`、`pi-ai-model-catalog`、`pi-ai-request-defaults`、`pi-ai-1-9-model-catalog`。
- `environment-protocol-1`：环境协议升到 1。
- Node PTC 改为常驻 scoped REPL；Python PTC 移除。
- 其余条目：`directory-picker-composition`、`factory-content-roots`、`list-item-roots`、`conversation-focus-kinds`、`bundle-row-package-selection`、`time-context-reminder`、`voice-input-cloud-default`、`headless-session-preset`、`unrecorded-session-preset`、`working-directory-context-plugin`、`liveshare-plugin-offer-waits-for-bundles`、`deepseek-chat-import-bundle-retired`、`desktop-channel-convergence`、`desktop-three-channels`、`desktop-files-remote`、`message-feedback-live-sessions`、`cordis-inspect-providers-host-runner`、`sdk-cordis-inspect`、`apply-patch-default-on`、`workspace-changes-timeout`、`sqlite-event-rows`、`ptc-state-loss`、`ptc-bootstrap-protocol`、`subagent-continuable-provider`、`forge-*`（local-changes-head / review-lists-host-scope / viewer-list-rows / viewer-list-queries / tool-missing-failure）、`exec-host-rename`、`exec-host-ssh-bootstrap-settings`、`exec-host-ssh-node-runtime`、`app-cast-frame-rate`、`cua-*`（macos-show / macos-other-spaces / macos-window-obscured / macos-window-watches / windows-partial-observations / windows-user-active / windows-identities / system-input-default / application-authorization / macos-foreground-input）。

---

## 七、自查方法

1. 升到 rc.1 后看插件页：失败 / 禁用 / 需重启的提示会直接点名插件。
2. `dsh <profile> --dump-config`，确认 `agent-loop` 那一行没有 `agents` 键。
3. 按插件引用的包对号：

| 插件在做什么 | 命中 |
|---|---|
| 引 `dsh-tool-executor-*`，或调 `setExecutor` / `register(x,{when})` / `schemas` | 工具注册类 |
| 引 `dsh-agent-loop`，或调 `agentLoop.createAgent/resume/createFromData` | Agent 类 |
| 调 `Session.create/fromRestore`、`SessionStore.create/prepare/fork` | Session 类 |
| 按监听器错误类型 catch、依赖 unhandledRejection | 事件类 |
| 前端用 slot 的 className/theme/responsive、hoc-slot children、chat-node hook | 前端类 |
| peer 依赖写死在 `^0.2.x` / `<0.3.0-0` | 会被 peer 校验拦，不会进运行时 |

4. 每项 guide 都有中文版：`docs/upgrade-guide/<ver>/<item>/guide.zh.md`，`raw.githubusercontent.com` 可直读。
5. **peer 依赖也会拦人**：DSH 对 `engines.dsh` 和 `@deepseek-ai/*` peer 做版本校验，上限不含 0.3.0 的直接不允许激活。这类问题不改代码，改 package.json 里的 range 再发版。

## 八、升级顺序建议

1. 先备份 profile 目录：`cordis.yml`、`cordis.patch.yml`、插件清单。
2. 别原地升。新建临时 profile 装 rc.1，一次只加回一个插件。
3. 先摘掉 peer 卡死的，再处理 API 要改的，最后才是前端。
4. 启动日志里的 peer 警告会点名谁没激活，比插件页更早看到。
5. 前端那一批（React 19 + 动态加载 + slot props）改动最碎，单独留时间。

---

## 相关链接

- Release：<https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.3.0-rc.1>
- 升级指南目录：<https://github.com/deepseek-ai/deepseek-harness/tree/dsh-v0.3.0-rc.1/docs/upgrade-guide>

## 许可

内容整理自 DeepSeek Harness 官方升级指南，随便转、随便改，不用署名。
