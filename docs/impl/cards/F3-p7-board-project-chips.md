# F3-p7：board.html 项目 chips 过滤（前端卡）

**模型档**：执行型（低设计自由度，UI 规格已锁）｜ **预计**：45 分钟｜ **并发**：可与 F1/F2/F4 同时进行（与 F2 同库不同文件，各自只 `git add` 自己名下的文件）

## GOAL
给看板 widget `src/board.html` 加一行项目过滤 chips：默认"全部"，单选切换，**只过滤终态列**（排队/执行中列永远全量可见），支持 `focus_project` 默认选中。纯前端 render 级过滤，零依赖、零新网络请求、CSP 不变。

## 现状锚点（主窗口已核实行号，基于 main @ 8cf2633）
- 文件：`D:\1-WORK\1-gongzuoqu\Dalizi-Dispatcher\src\board.html`（单文件：CSS 24-132 / DOM 134-165 / JS module 166-868）
- 既有先例直接沿用：
  - `TERMINAL_VISIBLE_LIMIT = 5`（186 行）与 `terminalShowAll` 模块级状态（210 行）→ 新状态同级声明
  - `render()`（482-518 行）：三列分桶渲染；终态分支 496-511；截断行 516-517
  - `onToolResult()`（724-737 行）：`replaceJobs` 后调 `render()`
  - CSS 变量全在 `:root`（24-41 行），新样式只准用既有 `--dlz-*` 变量
- 数据事实：jobs Map 的每个 job 都带 `project` 字段（三通道均有）；个别 job 可能缺 project → 归 `"—"`。
- 语义锁定：**过滤只作用终态列**；queued/active 两列任何情况下渲染全量（在跑任务永不隐藏）。

## 执行（规格锁定，照做不自由发挥）
1. **DOM**（`#notice` 142 行之前、`</header>` 之后）：插 `<nav id="project-bar" class="project-bar" hidden></nav>`。
2. **CSS**（样式区内追加）：
   ```css
   .project-bar { display: flex; flex-wrap: wrap; gap: 6px; margin: 0 0 10px; }
   .project-bar[hidden] { display: none; }
   .chip { border: 1px solid var(--dlz-border); background: var(--dlz-bg-2); color: var(--dlz-text-2); border-radius: 999px; padding: 2px 10px; font: inherit; font-size: 11px; cursor: pointer; }
   .chip:hover { border-color: var(--dlz-blue-fg); }
   .chip.active { background: var(--dlz-blue-bg); color: var(--dlz-blue-fg); border-color: var(--dlz-blue-fg); font-weight: 600; }
   .chip .chip-count { opacity: .75; margin-left: 3px; }
   ```
3. **JS 状态**（210 行 `terminalShowAll` 旁）：`let projectFilter = null;`（null = 全部；模块级，会话内保留，重载复位）。
4. **新函数 `renderChips()`**：从 `jobs` 统计 `project → count`（缺失归 `"—"`）；生成 chips：`全部(总N)` + 各项目按 count 降序、同 count 按名字升序；每个 chip `<button type="button" class="chip" data-project="...">`，计数用 `<span class="chip-count">`；选中项加 `.active`；点击：全部 → `projectFilter = null`，其他 → `projectFilter = 该值`，然后 `render()`；若 `projectFilter !== null` 且不在当前项目集合 → 复位 `null`；`jobs.size === 0` 时 `projectBar.hidden = true`，否则 false。用 `replaceChildren` 重建。
5. **`render()` 集成**：函数开头先调 `renderChips()`；终态分支（496 行 `else if (key === "terminal")` 内）：`list` 先过 `const filtered = projectFilter === null ? list : list.filter((t) => (typeof t.project === "string" && t.project.length > 0 ? t.project : "—") === projectFilter);`——后续摘要计数/露 5 条/展开其余全部改用 `filtered`；`count.textContent` 终态列显示 `filtered.length`；过滤中（`projectFilter !== null`）时 `terminalSub` 最前面加文本 `项目 ${projectFilter} · `；`filtered.length === 0` 时行区显示 `（该项目无终态任务）`；截断行（516-517）过滤中追加 ` · 已按项目过滤`。**queued/active 分支一行不动。**
6. **`onToolResult`**（726 行 `replaceJobs(...)` 之后、`render()` 之前）插：
   ```js
   const focusProject = typeof payload.focus_project === "string" && payload.focus_project.length > 0 ? payload.focus_project : null;
   if (projectFilter === null && focusProject !== null) projectFilter = focusProject;
   ```
   （renderChips 会对不存在的项目自动复位 → 未知 focus 优雅降级为"全部"。）
7. **语法验收门**：把 `<script type="module">` 内容提取成临时 `.mjs` 跑 `node --check` 必须通过（提取用 node 一行脚本，例如读文件正则切出 script 标签内容写 `D:\3-huancun\board-check.mjs`，再 `node --check D:\3-huancun\board-check.mjs`）。
8. **原子提交**（只加这一个文件）：
   ```
   git add src/board.html
   git -c user.name="WorkBuddy" -c user.email="workbuddy@localhost" commit -m "feat(P7): 看板项目 chips 过滤 + focus_project 默认选中（非终态列豁免）"
   ```
   `index.lock` 冲突等 5 秒重试，最多 5 次。

## PASS 标准
- `node --check` 通过；`git show --stat HEAD` 仅 `src/board.html`；全量 `npm test` 不劣化（本卡不动测试，跑了确认即可）；`git status --porcelain` 除 untracked research/cards 外干净。

## 禁止
- 禁止动三条数据通道函数体（`connectSse`/`startPolling`/`pollBoard`/`onToolResult` 除指定插入点）；禁止改 CSP/`boardResourceMeta`；禁止引外部依赖/外部请求；禁止过滤 queued/active 列；禁止把过滤状态持久化到 localStorage（会话级即可）；禁止 push；禁止改其他文件。

## 输出
完成报告写到 `docs/impl/cards/reports/F3-completion.md`：状态 + 插入点清单（行号）+ node --check 输出 + npm test 尾部 + commit hash + 偏差声明。对话里回传同样内容。
