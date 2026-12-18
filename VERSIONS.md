# 版本适配声明

> 本文件是 **dsh-workspace-preset 与宿主的兼容性权威记录**。
> DSH 每次升级后按 §4 复验；发现不兼容就发新版，并在 §2 的矩阵追加一行。
>
> - 当前插件版本：`0.1.2`
> - 声明兼容区间：`>=0.2.0-rc.2 <0.4.0`（写在 3 个 `@deepseek-ai/dsh-*` 的 `peerDependencies` 上）
> - 逐点核对过的宿主：`0.2.0-rc.2`（开发基线）、`0.2.3-alpha.2`、`0.3.0-rc.4`（2026-12-18）
>
> ⚠️ DSH 判定版本范围用的是 `semver.satisfies(runtimeVersion, range, { includePrerelease: true })`
> （`@deepseek-ai/dsh-app-boot` 的 `satisfies()`）。因此本插件区间里的 `<0.4.0` 能容纳
> `0.3.0-rc.4`；**换回普通 semver（默认拒绝预发布）时，`>=0.2.0-rc.2 <0.4.0` 并不包含
> `0.3.0-rc.4`**。以后改声明或换判定工具时必须按宿主的这套判定来。

---

## 1. 依赖的宿主契约

这个插件只做一件事：在新会话的第一个模型步之前，按工作区把 agent preset 切好。
它依赖的是下面这些**运行时行为**（不是导入的源码，跨版本请按符号名核对）：

| # | 依赖的宿主行为 | 出处（以 0.3.0-rc.4 为准，按符号名检索） | 一旦改动会怎样 |
|---|---|---|---|
| F1 | `agent/created` 是 **serial 事件**，payload `{ agent, source, signal? }`；监听器返回前宿主不放行该 agent 的输入队列 | `@deepseek-ai/dsh-agent` → `runtime-types.d.ts` 的 `'agent/created'` | 切晚了（首轮已用错预设）或根本不触发 |
| F2 | `agent.session.header` 有 `cwd`、`origin`、`parentSession`（后两者可选） | `@deepseek-ai/dsh-session` → `types.d.ts` 的 SessionHeader | G1/G2/G3 判错：子代理/分叉/无 cwd 的会话会被误切 |
| F3 | `ctx.workspaceRegistry.resolveByPath(cwd)` 异步存在，按真实路径规范化后返回 `{ id, path }` 或 `undefined` | `@deepseek-ai/dsh-workspace` → `resolveByPath()` | cwd 反查不到工作区 → 全部 `skip no-workspace`，插件静默不生效 |
| F4 | `ctx.agentPresets.composedPreset(agent.ctx)` 读当前已组合的 preset id | `@deepseek-ai/dsh-agent-preset-registry` → `composedPreset()` | G6 失效：会重复 select 同一个 preset |
| F5 | `ctx.agentPresets.select(agent, presetId)` 可 await；已开轮 / 会话已 started 时抛 `agent-preset/locked`，不存在时抛 `agent-preset/not-found` | 同上 → `select()`；锁定判据读的是 `turnBoundaryOf(...).openTurnStartSeq` 与 `agentPresetSelectable` | 切换失败；插件会 catch 并只 warn，会话仍按宿主默认创建 |
| F6 | **0.3.x 读空白会话**：`ctx.agents.turnBoundaryOf(session)` 返回 `{ lastTurn, openTurnStartSeq, ... }`（服务名 `agents`）；与 `select()` 内部同一份投影 | `@deepseek-ai/dsh-agent` → `AgentRegistry.turnBoundaryOf()` | G7 判错：老会话被回改，或空白会话复用不切 |
| F7 | **0.2.x 读空白会话的回退**：`ctx.sessionProjections.stateOf(session, 'turnBoundary')` 仍可用（0.3.0-rc.4 已标记 deprecated，首次读会打 warn） | `@deepseek-ai/dsh-session-projection` → `SessionProjectionRegistry.stateOf()` | 旧宿主上的 G7 失效；0.1.2 只在没有 `agents.turnBoundaryOf` 时才走这里 |
| F8 | `Config` 经 Loader 传给 `apply(ctx, config)`；字段是只读 volatile 引用（`.get()`），变更不重挂 fiber | `dsh-settings` / `cordis-plugin-loader` 的 volatile 通道 | 设置页看不到字段，或改了不生效；schema 见 `lib/schema.js` |
| F9 | 客户端：`ctx.slots.inject('settings.section', …)` + `ctx.slots.register({ name:'settings.section', id, order, label, locale, inject }, Component)`；`ctx.configForms.whileServed([id], …)`；`ctx.configForms.get(id)` 的 snapshot 有 `status/value/writable`，`form.set/unset/mutate` 可写 | `@deepseek-ai/dsh-client-ui-settings` → `contract/slots.d.ts`、`config-form.d.ts`、`config-form-types.d.ts` | 设置页消失、值不显示、保存失败 |
| F10 | 槽位标准 props `useForm`（由 `inject().hooks.form` 注入）、`useWorkspaces`（`SnapshotSelectorHook<WorkspaceSnapshot>`，`items[].workspaceId/path/title`）、`t` | `dsh-client-ui-settings` / `dsh-client-ui-workspace` 的客户端契约 | 控件读不到数据或无限重订阅 |
| F11 | 客户端 `ctx.remote.agentPresets.list()` 返回信封 `{ ok, value: { presets: [...] } }`（roster 含 `id/name/isDefault/broken`） | `@deepseek-ai/dsh-agent-preset-registry` → `typert.remote-client.d.ts` 的 `agentPresets/list`，Host 实现为 `remoteExportList()` | 下拉花名册为空或整页报错 |
| F12 | bundle 补丁的 insert 用**相对包根**的 `./lib/index.js` 锚定（不是裸包名）；`package.json` 同时声明 `dsh.bundle.patch` 与 `dsh.client`（platform web，注入 `@deepseek-ai/dsh-client-ui-settings`） | `@deepseek-ai/dsh-app-boot` 的 bundle/patch 装载；`cordis.patch.yml` | 条目在但 `apply()` 不执行，或没有设置页 |
| F13 | 客户端运行在 React 19（共享模块表）；组件用 `require('react').createElement`，无 JSX、无 `defaultProps`、无 `ReactDOM.render`，`useRef(0)` 带初值 | `@deepseek-ai/dsh-client-*` 的共享模块表 | 设置页渲染崩或控制台报 React 错 |

> 说明：F7 是历史路径，只服务于 0.2.x；**0.3.x 的 G7 永远以 F6 为第一优先**。
> 上面写的 `lib/*.js` / `client.js` 源码中不再有已弃用的 `stateOf` 直调（集中在 `readTurnBoundary()` 的回退分支）。

---

## 2. 当前适配矩阵

| 插件版本 | 宿主版本 | 状态 | 备注 |
|---|---|---|---|
| 0.1.0 | `0.2.0-rc.2` | ✅ 已验证 | 初版：per-workspace 新会话 preset；开发基线 |
| 0.1.1 | `0.2.0-rc.2` | ✅ 已验证 | 保存成功改成三层反馈（顶部横幅 / 行高亮 / 行内胶囊） |
| 0.1.1 | `0.2.3-alpha.2` | ✅ 已验证 | 功能清单基线；115 条断言全绿（41/41/33） |
| **0.1.2** | **`0.3.0-rc.4`** | ✅ 已验证（程序化 + 同宿主真机行为证据） | 2026-12-18 升级核对：① `turnBoundary` 读法迁到 `ctx.agents.turnBoundaryOf()`（旧宿主回退 `sessionProjections.stateOf`），消除 0.3.x 的 deprecated warn；② 三个 DSH peer 上界 `0.3.0` → `0.4.0`，避免 0.3.0 正式版被拒。测试 **117 条全绿**（纯逻辑 41 / 客户端结构 41 / Host 冒烟 35）+ 4 条变异检查。0.1.1 在 0.3.0-rc.4 的真机 probe 与设置页渲染见 §3。 |

**兼容区间**：`>=0.2.0-rc.2 <0.4.0`。DSH 只检查 `@deepseek-ai/dsh` / `@deepseek-ai/dsh-*` 的 peer；
本插件不是 `engines.dsh` 判定，改区间就改 `package.json` 的 `peerDependencies`。

---

## 3. 0.3.0-rc.4 升级核对（2026-12-18）

**起点与终点**：上一次已核对的宿主是 `0.2.3-alpha.2`（见 `功能清单与人工验收.md` 旧版头），
本次运行版本是 `0.3.0-rc.4`。按 `$DSH_INSTALL_DIR/docs/upgrade-guide/README.md` 的
v0.2.3-alpha.2 / alpha.3 / alpha.4 / v0.3.0-alpha.1 / rc.1 / rc.2 六段目录逐条筛查摘要；
与插件用到的 surface 相关的 6 篇读了全文（中文版）：

| 指南 | 判定 |
|---|---|
| `v0.2.3-alpha.2/react-19-client-runtime` | 相关。插件从共享模块表 `require('react')`，无 JSX / 已移除 API，`useRef(0)` 带初值 —— **无需改动** |
| `v0.2.3-alpha.2/bundle-row-package-selection` | 仅影响「裸包名」行；本插件行是相对路径 `./lib/index.js` —— **不适用** |
| `v0.2.3-alpha.2/responsive-standard-props` | 仅手工构造完整 Slot props 的代码需要补 hooks；本插件不构造 props —— **不适用** |
| `v0.2.3-alpha.2/theme-standard-prop` | 插件未注入私有主题源，只读 CSS 变量 —— **不适用** |
| `v0.2.3-alpha.4/session-state-map` | 相关。`sessionProjections.stateOf` 已弃用（0.3.0-rc.4 源码首次读打 warn）；改用 `ctx.agents.turnBoundaryOf()`（F6/F7） |
| `v0.2.3-alpha.4/unrecorded-session-preset` | 相关但方向安全：没有预设记录的会话现在会在 Web 首轮前记录一个预设；本插件只在空白会话上 `select()`，`agentPresets/select` 对空白会话仍接受（只对空白会话调用的客户端不需要改） |

其余条目经摘要判定不涉及本插件 surface，未逐篇打开：`general-settings-group-slots`（我们注册的是顶层
`settings.section`，不是内置 General Settings 行）、`cordis-emit-error-isolation` / `cordis-listener-removal-snapshot`
（我们的监听器自己 try/catch，不依赖别的监听器报错或同轮注销语义）、`agent-creation-registry` /
`declarative-agent-config`（插件不创建 Agent，只监听 `agent/created`），以及 CUA / Forge / pi-ai 模型目录 /
session panel activities / message-feedback / models Remote 等与插件无关的领域。

**源码核对（装出来的 0.3.0-rc.4 包，不按旧行号）**：

- `agent/created` 的 payload 与 serial 语义：`@deepseek-ai/dsh-agent` → `runtime-types.d.ts` → `'agent/created'`（F1）✅
- `ctx.workspaceRegistry.resolveByPath`：`dsh-workspace` → `resolveByPath()`（F3）✅
- `agentPresets.composedPreset` / `select` / Remote `agentPresets/list`：`dsh-agent-preset-registry` → `composedPreset()`、`select()`、`typert.remote-client.d.ts`（F4/F5/F11）✅
- `ctx.agents.turnBoundaryOf`：`dsh-agent` → `AgentRegistry`（`super(ctx, "agents")`）、`turnBoundaryOf()`；返回 `TurnBoundaryProjection` 仍含 `lastTurn` / `openTurnStartSeq`（F6）✅
- 客户端表单与槽位：`dsh-client-ui-settings` → `contract/slots.d.ts` 的 `settings.section` / `settings.section.view`、`config-form.d.ts` 的 `ConfigForms` / `whileServed()`、`config-form-types.d.ts` 的 `ConfigFormSnapshot` / `mutate` / `set` / `unset`（F9/F10）✅

**真机证据（插件 0.1.1，升级后重启的 pid=18744）**：

```
2026-12-18T10:01:10.637Z  apply-enter  pid=18744
2026-12-18T10:01:10.638Z  apply-done   pid=18744
2026-12-18T10:01:36.754Z  switched: agent=session-ac6bf075-… source=startup preset=cordis workspace=f8c640b7-…  pid=18744
2026-12-18T10:02:22.610Z  switched: agent=session-96f3be10-… source=startup preset=cocktail workspace=8f6bb9f6-… pid=18744
2026-12-18T10:03:10.258Z  switched: agent=session-09bd8111-… source=startup preset=cordis workspace=71ed68fa-… pid=18744
```

（`$DSH_HOME/workspace-preset/probe.log`，UTC 时间。）Host 侧「新会话按工作区切 preset」在 0.3.0-rc.4 上真实生效。

**设置页真机核对**：在 `http://127.0.0.1:3080`（Edge/浏览器，本会话）→ 账号菜单 → 设置 → 工作区预设：
标题「新会话预设（按工作区）」、总开关（checked）、「当前全局默认：standard」、各工作区的
徽标（跟随 / 已自定义）与下拉值（如本工作区 → `cordis`）都正确渲染，说明槽位注册、
`configForms.get` 的快照、`whileServed`、`remote.agentPresets.list()`、`useWorkspaces` 全部接通。
（仅做渲染核对，未在真机点击下拉保存；写路径由客户端结构测试与 0.3.0-rc.4 的 `ConfigForm` 类型签名核对。）

**本次发现并修复的兼容隐患（0.1.2）**：

1. **deprecated API**：0.1.1 每次新会话都会调 `ctx.sessionProjections.stateOf(session, 'turnBoundary')`，
   0.3.0-rc.4 里 `SessionProjectionRegistry.stateOf` 首次读取会 `logger.warn(...is deprecated...)`。
   0.1.2 新增 `lib/index.js` 的 `readTurnBoundary()`：先用 `ctx.get('agents')?.turnBoundaryOf(session)`（宿主
   `select()` 内部同一份投影，口径一致）；只有 `agents` 服务不存在（0.2.x）才回退 `sessionProjections.stateOf`。
   `inject` 列表仍是原来的三个服务（旧宿主也能加载），`agents` 通过可选 `ctx.get` 探测。
2. **版本区间将拒绝 0.3.0 正式版**：旧 peer 上界 `<0.3.0` 在 `0.3.0-rc.4` 因 `includePrerelease: true` 通过，
   但 `0.3.0` 正式版不满足 `<0.3.0` → 装载时会被判 `incompatible-version` 而停用。已把 3 个
   `@deepseek-ai/dsh-*` peer 全部改为 `>=0.2.0-rc.2 <0.4.0`（`schemastery` 的 `*` 不动）。

**没有改的东西**：`client.js`（0.3.0-rc.4 下设置页已实测正常）、`lib/schema.js`、`lib/resolve.js`、
`lib/target.js` 的门禁逻辑、落盘的配置键（`enabled` / `presetByWorkspace`，工作区 id → preset id）与
`cordis.patch.yml` 的锚定写法（行号引用也保持原样）。

---

## 4. 宿主升级后的复验流程（下次照做）

1. **确认运行版本**：`$env:DSH_INSTALL_DIR` 指向的 `@deepseek-ai/dsh` 版本；不要拿 profile 的
   `node_modules` 或旧 checkout 的 `package.json` 当运行版本。
2. **读新指南**：`$DSH_INSTALL_DIR/docs/upgrade-guide/README.md` 的标题行，节选从「上次核对版本」
   到当前版本之间的目录；按 §1 的 F 表逐条核「我们依赖的 surface」，只读命中项。
3. **源码符号复核**（不是行号）：`dsh-agent` → `'agent/created'`、`turnBoundaryOf`；
   `dsh-agent-preset-registry` → `composedPreset` / `select` / `agentPresets/list`；
   `dsh-workspace` → `resolveByPath`；`dsh-client-ui-settings` → `settings.section` / `ConfigForms` /
   `ConfigFormSnapshot`；`dsh-session` → SessionHeader 的 `cwd` / `origin` / `parentSession`。
4. **跑测试**：`node scripts/test-all.mjs` → 期望 `41/41` 纯逻辑、`41/41` 客户端结构、`35/35` Host 冒烟，
   另有 4 条变异检查全被逮到。若断言过时（因为接口改名）先改测试和实现再勾掉。
5. **真机核对**（重启 `dsh web` 后）：
   - 看 `$DSH_HOME/workspace-preset/probe.log` 新 pid 是否有 `apply-enter` / `apply-done`；
   - 在配置过的工区新建会话 → 出现 `switched: agent=… source=startup preset=… workspace=…`；
   - 打开 设置 → 工作区预设：标题、总开关、全局默认、工作区列表与各自下拉值；
   - 改一个下拉再改回去 → 出现「已保存。」横幅且 `profiles/web/cordis.patch.yml` 的 `workspace-preset` 段被更新。
6. **不兼容时**：改 `lib/index.js` / `client.js` 对应处 + 测试 + 本文 §1/§2/§3；`package.json` 版本 +1（patch），
   peer 区间按运行版本重定。不要用 `dsh plugin allow-version` 豁免代替修复声明。

**排查顺序**：`probe.log` 有没有 `apply-enter` → `skip:<reason>` 是哪道门（`unmapped` / `already-target` /
`no-workspace` / `resume-started` …）→ `select-failed` 的 code（`agent-preset/locked` / `not-found` / `invalid`）。
`skip:*` 每类每次进程只记一行。

---

## 5. 已知限制与未覆盖

- **真机只覆盖到 0.3.0-rc.4 + 插件 0.1.1**；`0.1.2` 的改动（`readTurnBoundary` 与新 peer 区间）由
  117 条程序化测试 + 类型/源码符号核对验证，**未在运行中的 Host 上热替换验证**（需要重装并重启）。
  `0.2.x` 的回退分支只在 Host 冒烟里用 `legacyAgents: true` 的单测覆盖，未在真实 0.2 宿主上重跑。
- 设置页的真机核对只到「页面渲染 + 值读对」；没在真机点下拉保存（写路径靠结构测试 + 0.3.0-rc.4
  `ConfigForm` 类型签名核对）。下次升级复验时补一次保存回环。
- 切换失败是设计上的安静降级：目标 preset 坏掉 → `select()` 抛 `agent-preset/invalid` → 插件只 warn，
  会话按宿主默认继续创建。因此「目标 preset 本身坏了」时看到的现象会是「工作区预设没生效」，不是本插件 bug。
- 本文件是**兼容性**记录；功能点、门禁顺序与人工验收步骤见 `功能清单与人工验收.md` /
  `docs/`（设计与取证文档写于早期版本，涉及的行号/接口为当时快照，不作现行契约）。
