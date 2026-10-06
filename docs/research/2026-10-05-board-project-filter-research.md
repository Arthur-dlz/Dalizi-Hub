# DLZ 看板项目过滤 — 交互模式调研与方案选型（2026-10-05）

状态：**调研完成，待 HUMAN 裁决选型**
触发事件：HUMAN 试跑检查任务后反馈"列表里面一大堆不相干的东西"（看板 51 张卡混杂 canary/跨项目/陈旧终态卡）。

---

## 1. 问题取证（已核实，非推测）

### 1.1 数据面
- 任务存储：`.dispatcher-data/*.json`（一任务一文件），共 **70 个真实 job**。
- 项目构成：`dlz-canary` 27 + `dlz-t5-canary` 12 = **39 张健康检查卡（56%）**；`dlz-main` 24；`wxmp` 6；`cliproxy` 1。
- 全部 70 张均为终态（52 COMPLETED / 18 FAILED）；**48 张 >7 天**，24h 内仅 1 张。

### 1.2 机制面（源码锚点）
- `render_board` MCP 工具 **零参数**（schema 空 properties，实证）。
- `dispatcher.js:42` `BOARD_TERMINAL_WINDOW = 50`：无在跑任务时顶格加载最新 50 条终态 → "51 张卡"是机制上限，非异常。
- `board.html:186,508-510`：UI 已有终态收拢（默认露 5 条 + "展开其余 N 条"），但**跨项目无过滤**。
- `mcp-server.js:69` `BOARD_SUMMARY_FIELDS` 已含 `project` 字段 → widget 数据里**本来就有项目维度**，纯前端过滤零契约变更可行。
- 三条数据通道（tool-result 初载 / SSE diff 合并 / `dlz://board` 资源轮询全量替换）全部汇入同一 `jobs` Map 后统一 `render()` → **render 级过滤天然兼容三通道**。

---

## 2. 业界成熟案例调研（一手文档）

### 2.1 Linear — "默认排除完成态 + 个人视图偏好自动持久化"
- Team Issues 页默认分 **Active / Backlog** 两个视图：Active 只含 Unstarted+Started，**Completed/Canceled 默认不进 Active**，但始终可从 All issues 触达（非删除、非归档）。
- Display options（Shift+V）：个人调整即改即存（无需按保存），紫点标记"个人化视图"；"Set as default"才推给全团队；"Reset to default"一键回退。
- 过滤器（F 键）：按属性出 chips，带匹配计数；临时过滤可 `⌥V` 存为命名 View。
- Canceled/Duplicate 列收进右侧 **Hidden columns tray**（可折叠托盘，永远排最后），不删数据。
- 出处：linear.app/docs/default-views、linear.app/docs/display-options。

### 2.2 GitHub Projects — "保存视图 = 过滤配置的一键切换，永不动数据"
- 视图（Board/Table/Roadmap）= **布局+过滤+排序+分组的保存配置**，切换视图是非破坏性的，从不改底层条目。
- 过滤栏 qualifier 语法（`status:todo assignee:@me`）；看板布局里**点卡片上的字段值即可按该值过滤**，再点取消。
- 官方推荐视图集：Board（日常）/ Backlog 表（分拣）/ My Work（@me）/ By Repo（分组）。
- 内置 **auto-archive** 工作流：Done 项超过 N 天自动隐藏（默认关）。
- 出处：docs.github.com filtering-projects；社区实践指南。

### 2.3 Jira — "快速过滤器按钮行 + 看板级子过滤器（分层过滤）"
- **Quick Filters**：板顶按钮行，管理员预配 JQL，终端用户一键开关。两个出厂默认：
  - `Only My Issues` = `assignee = currentUser()`（**调用者上下文相关**——正是"默认本工作区"的同构）
  - `Recently Updated` = `updatedDate >= -1d`
- **Kanban 子过滤器**（板级、管理员层）：`status != Done OR (status = Done AND resolutiondate >= -10d)` —— "完成超过 N 天的默认隐藏"是 Jira 看板的标准做法（也有内置设置项"隐藏 2 周前完成的"）。
- 多层过滤语义：板过滤器 ⊇ 子过滤器 ⊇ 快速过滤器，逐层收窄；报表始终反映全量板过滤器（过滤不影响数据完整性）。
- 出处：confluence.atlassian.com Configuring Quick Filters；Atlassian Community 1199117。

---

## 3. 可迁移模式提炼

| # | 模式 | 来源 | 对 DLZ 的意义 |
|---|---|---|---|
| P1 | **过滤只动呈现不动数据**，全量永远可触达 | GH Projects / Linear / Jira 共识 | 与 DLZ "终态窗口 + 归档可恢复"哲学一致 |
| P2 | **板顶快速过滤按钮行**（单选/多选 chips + 计数） | Jira Quick Filters / Linear F | 交互最简、案例最多，DLZ 直接可用 |
| P3 | **调用者上下文默认值**（currentUser() 同构） | Jira `Only My Issues` | "默认只展示本工作区"= render_board 加可选 project 参数，由调用方（agent/技能）按当前 cwd 解析传入 |
| P4 | **默认排除陈旧完成态**（N 天/最近 K 条），一键展开全量 | Linear Active / Jira 子过滤器 / GH auto-archive | DLZ 已有雏形（露 5 条），项目过滤应与其叠加而非替代 |
| P5 | **视图偏好会话级自动持久**，无显式保存动作 | Linear display options | board.html 已有先例（terminalShowAll 模块级状态），沿用 |

---

## 4. DLZ 方案设计（三案）

### 方案 A（推荐）：客户端快速过滤 chips + 焦点项目默认（P2+P3+P4+P5）

**交互**：
- 板顶标题下加一行项目 chips：`全部` | `wxmp` | `dlz-main` | `dlz-canary` | …（按当前 jobs 动态生成，带计数）。
- 单选 chips：点选即 render 级过滤，再点/点"全部"取消；**过滤状态会话内保留，重载复位**（沿用 terminalShowAll 先例）。
- **焦点项目**：`render_board` 新增唯一可选参数 `project`；服务端不回滤数据，仅在 structuredContent 回显 `focus_project`；widget 初载时若存在则默认选中该 chip。无参数调用 = 现状"全部"，完全向后兼容。
- **非终态豁免**：排队/执行中两列**不受项目过滤影响**（任何项目的活任务永远可见，防"派了活在别的项目却看不见"）；过滤只作用于终态列。这是 Linear"Active 永远前置"模式的 DLZ 化。
- 与既有"终态露 5 条 + 展开其余"叠加：过滤后终态仍只露 5 条，展开显示该过滤全集。

**改动面**（全部小步、可独立验收）：
1. `mcp-server.js`：registerTool 的 inputSchema 加 `project?: string`；boardTool 透传回显 `focus_project`（≈10 行）。
2. `board.html`：chips 行 DOM/样式 + `projectFilter` 模块状态 + `render()` 终态列过滤分支 + `onToolResult` 读 `focus_project`（≈80 行，纯前端零依赖）。
3. `dlz-ops` 技能：口语"看板"时按当前工作区解析项目别名传入 `project`（文档改动）。
4. 测试：mcp-server 单测加"带 project 参数回显 focus_project / 不带不破坏旧契约"；board.html 无测试基建，手工三通道验证。

**不动**：`dispatcher.js` listBoard、`BOARD_TERMINAL_WINDOW=50`、SSE/资源轮询契约、数据文件。

### 方案 B：服务端过滤（render_board(project) 直接回滤 jobs）
- 优点：widget 零改动。
- 致命伤：**SSE 与资源轮询通道不按会话过滤**（共享端点无会话概念），初载过滤后增量推送仍会"漏回"全量 → 通道语义分裂，诚实标注原则被破坏；多窗口不同项目互相干扰。不推荐。

### 方案 C：纯前端 chips，无焦点默认
- 零服务端改动，但 widget 无从得知调用者工作区，"默认本工作区"实现不了，每次手动点 chip。作为 A 砍掉 P3 的降级保底。

---

## 5. 与"终态卡归档"的关系

两件事**正交互补**，非二选一：
- 项目过滤解决"看的时候乱"（呈现层，本文方案）。
- 归档解决"数据面越积越多"（70 张终态、39 张 canary）：对应 GitHub auto-archive 模式。可随时独立执行（可恢复归档 + manifest，方案已备：移 `.dispatcher-data/archive/2026-10-05/`，幂等索引独立持久化于 `run/idempotency-index.jsonl` 不受影响）。

---

## 6. 待 HUMAN 裁决

1. **选型**：A（推荐）/ C（降级保底）/ 其他。
2. 非终态豁免规则是否接受（任何项目的在跑任务永远可见）。
3. 归档 70 张终态卡是否同期执行（独立动作，可后置）。

## 附：顺带发现
- HUMAN 当天 15:31 的检查任务实际 **FAILED**：`antigravity_missing_terminal_result`（gemini-3.8-flash-medium），10-01 另有一次同款；09-26 codex 一次 `codex_launch_error`。看板杂是表象，任务失败值得单独排查 antigravity runner 的终态产出。
