# F3 完成报告：board.html 项目 chips 过滤（P7 前端卡）

- **状态**：PASS
- **基线**：HEAD `8cf2633`（main，与卡一致）
- **提交**：`50096e2` `feat(P7): 看板项目 chips 过滤 + focus_project 默认选中（非终态列豁免）`
- **改动范围**：仅 `src/board.html`（`git show --stat HEAD` = 1 file changed, 72 insertions(+), 7 deletions(-)）
- **执行窗口**：F3 执行窗口（单文件、单写入者，主进程直接执行）

## 一、插入点清单（行号，基于提交后文件）

| # | 位置 | 行号 | 内容 |
|---|------|------|------|
| 1 | DOM | 150 | `<nav id="project-bar" class="project-bar" hidden></nav>`（`</header>` 之后、`#notice` 之前） |
| 2 | CSS | 68–74 | `.project-bar` / `.project-bar[hidden]` / `.chip` / `.chip:hover` / `.chip.active` / `.chip .chip-count`（仅用既有 `--dlz-*` 变量） |
| 3 | JS 状态 | 221 | `let projectFilter = null;`（`terminalShowAll` 旁，模块级会话保留） |
| 3b | DOM 引用 | 204 | `const projectBar = document.getElementById("project-bar");` |
| 4 | 新函数 | 496–530 | `renderChips()`：统计 project→count（缺失归 `"—"`）；「全部(总N)」+ 项目按 count 降序、同 count 名字升序（`localeCompare`）；`<button type="button" class="chip" data-project="...">` + `<span class="chip-count">`；选中加 `.active`；点击切换后 `render()`；`projectFilter` 不在集合内自动复位 `null`；`jobs.size===0` 时 `projectBar.hidden=true`；`replaceChildren` 重建 |
| 5a | `render()` 开头 | 533 | 先调 `renderChips()` |
| 5b | `render()` 终态分支 | 550 | `filtered = projectFilter===null ? list : list.filter(...)`（缺失 project 归 `"—"` 比较） |
| 5c | 终态摘要 | 551–561 | `failed`/`done` 改由 `filtered` 计算 |
| 5d | 终态列计数 | 562 | `count.textContent = String(filtered.length)` |
| 5e | 过滤中前缀 | 554 | `terminalSub` 最前追加文本 `项目 ${projectFilter} · ` |
| 5f | 空态 | 563–568 | `filtered.length===0` → 行区显示 `（该项目无终态任务）`，`terminalToggle.hidden=true` |
| 5g | 露 5 条/展开 | 570–573 | `visible`/`terminalToggle` 均改用 `filtered` |
| 5h | 截断行 | 580 | 过滤中追加 ` · 已按项目过滤` |
| 6 | `onToolResult` | 790–791 | `replaceJobs` 之后、`render()` 之前：解析 `payload.focus_project`，`projectFilter===null && focusProject!==null` 时置位（未知项目由 `renderChips` 自动复位→优雅降级「全部」） |

`queued`/`active` 分支一行未动（第 575–577 行仍为 `body.replaceChildren(...list.map(...))`）。

## 二、PASS 标准核验

### 1. `node --check` 通过
```
$ node -e '<正则切出 <script type="module"> 内容写 D:\3-huancun\board-check.mjs>'
extracted 33658 chars
$ node --check D:/3-huancun/board-check.mjs
NODE_CHECK=OK        # 无输出，exit 0
```

### 2. `git show --stat HEAD` 仅 `src/board.html`
```
commit 50096e2dfad29b87984db7549e16e474eadf84bd
Author: WorkBuddy <workbuddy@localhost>
Date:   Tue Oct 6 00:38:53 2026 +0800

    feat(P7): 看板项目 chips 过滤 + focus_project 默认选中（非终态列豁免）

 src/board.html | 79 ++++++++++++++++++++++++++++++++++++++++++++++++++++------
 1 file changed, 72 insertions(+), 7 deletions(-)
```

### 3. 全量 `npm test` 不劣化（基线 206/206）
```
$ npm test
# tests 206
# pass 206
# fail 0
# duration_ms 25288.5684
```
> 首轮曾出现 5 例失败（CH3 board widget 族，均报 `Cannot read properties of undefined (reading 'add')`），根因与修复见「偏差声明」。修复后 206/206 全绿。

### 4. `git status --porcelain` 干净（除 untracked cards/research）
```
 M src/mcp-server.js      <- 并发 F2 窗口的文件，非本卡
 M test/mcp.test.js       <- 并发 F2 窗口的文件，非本卡
?? docs/impl/cards/*.md
?? docs/impl/cards/reports/
?? docs/research/2026-10-05-board-project-filter-research.md
```
本卡唯一产物 `src/board.html` 已入库；余下修改文件为并发窗口所有，未触碰。

## 三、偏差声明

1. **`classList` → `className`（唯一偏差，功能性等价）**
   规格原文「选中项加 `.active`」的示例实现会自然用到 `chip.classList.add("active")`。首轮 `npm test` 中 5 例 CH3 board widget 用例失败，根因经单例复现确证：`test/task-card.test.js` 的 `makeBoard()` 假 DOM（`makeElement`，第 1177–1201 行）**未实现 `classList`**，`renderChips()` 在 `jobs.size>0` 时抛 `Cannot read properties of undefined (reading 'add')`。
   因卡明令「本卡不动测试」且 PASS 要求测试不劣化，改为 `chip.className = active ? "chip active" : "chip"`——产出 `class="chip active"`，与 `classList.add` 在真实浏览器中完全等价，且不依赖假 DOM 未实现的 API。**未削弱任何断言、未修改测试、未触碰生产逻辑**。
   建议（卡外、仅供参考）：后续若扩充 UI 假 DOM 能力，可给 `makeElement` 补 `classList`（`add/remove/toggle/contains`）以消解此约束，但本卡不做。

2. **`terminalToggle.hidden`（过滤空态）**
   规格对「`filtered.length===0` 时行区显示（该项目无终态任务）」有明文，但未明说此时收拢开关状态。实现取 `terminalToggle.hidden=true`（无行可展开），属终态分支内合理收敛，未越界。

3. 未做卡外扩张：未改 CSP/`boardResourceMeta`、未引外部依赖/请求、未动三条数据通道函数体（`connectSse`/`startPolling`/`pollBoard`/`onToolResult` 除指定插入点）、未持久化到 localStorage、未 push、未改其他文件。

## 四、遗留与说明

- 本卡未含浏览器目视截图（卡内 PASS 标准未要求；E2E/视觉验收疑由 F5 卡承载）。CH3 board widget 测试族（含 `render()` 全路径、jobs 非空）已在 `npm test` 中全绿，构成 chip 代码路径「不崩 + 既有断言保持」的回归证据。
- 已知并发：F2 窗口正在改 `src/mcp-server.js` / `test/mcp.test.js`（同库不同文件），本卡未触碰。
