# F2-p7 完成报告：render_board 可选 project 参数回显 focus_project

- **状态**：PASS
- **卡**：`docs/impl/cards/F2-p7-render-board-focus-project.md`
- **执行窗口**：WorkBuddy 执行窗口（F2）
- **基线**：`main` @ `8cf2633`（执行开始时 HEAD；结束时工作区叠加了并发 F3 提交 `50096e2` 与本卡提交 `2061fd9`）
- **完成时间**：2026-10-06 00:40（GMT+8）

## 交付物 / 改动 diff 摘要

原子提交 **`2061fd9`**（2 文件，+19 / -6），只含本卡点名文件：

```
 src/mcp-server.js | 10 +++++++---
 test/mcp.test.js  | 15 ++++++++++++---
 2 files changed, 19 insertions(+), 6 deletions(-)
```

### `src/mcp-server.js`
- `boardTool` 由 `async () =>` 改为 `async (args) =>`，函数体开头新增：
  - 注释：`// P7：焦点项目透传回显，服务端不回滤，过滤发生在 widget render 层。`
  - `const focusProject = typeof args?.project === "string" && args.project.length > 0 ? args.project : null;`
- 两个 `structuredContent` 分支（readToken 为 null / 非 null）均新增 `focus_project: focusProject,`。
- `registerTool("render_board", ...)`：
  - `inputSchema` 由 `z.object({})` 改为 `z.object({ project: z.string().min(1).max(64).optional() })`
  - `description` 末尾追加：`Optional "project" is echoed back as focus_project so the board UI can preselect that project filter; the server never filters jobs.`

### `test/mcp.test.js`
- 按卡 step 3 新增两类断言（`render_board publishes ...` 测试内）：
  - 不带参数调用 → `focus_project === null` 且 `jobs` 仍为数组；
  - 带 `{ project: "wxmp" }` 调用 → `focus_project === "wxmp"`，且 `jobs.length` 与不带参数时一致（证明服务端不回滤）。
- 同步更新两处被本次契约变更打破的既有精确断言（必要机械修改，见偏差声明）：
  - 第 61 行（stdio 四工具测试）与第 287 行：`boardTool.inputSchema.properties` 由 `[]` → `["project"]`；
  - 第 302 行：structuredContent 精确键集加入 `"focus_project"`。

## 测试输出（尾部）

### 1) 定向测试 `node --test test/mcp.test.js`
```
1..8
# tests 8
# pass 8
# fail 0
# duration_ms 1862.1063
```

### 2) 全量回归 `npm test`
```
1..206
# tests 206
# pass 206
# fail 0
# duration_ms 26887.592
```

> 注：首次全量运行时工作区出现过 5 个失败（`test/task-card.test.js` 的 CH3 board widget 用例），
> 全部落在并发窗口 F3 **尚未提交**的 `src/board.html` 新增 `renderChips/makeChip` 路径内，
> 与本卡改动无关。F3 随后提交 `50096e2`（仅 board.html）后，当前树全量 206/206 全绿。
> 归属已用隔离基线回归确证（见下）。

### 归属隔离取证（证明 5 个失败与本卡无关）
在 `D:\3-huancun\f2-verify`（`git archive HEAD` 导出的基线树 + node_modules 目录联接，不触碰工作区）：
- 基线 HEAD（8cf2633，无 F3 改动、无本卡改动）→ `206 pass / 0 fail`
- 基线 + 本卡两文件改动 → `206 pass / 0 fail`
故 5 个失败 100% 归因于 F3 提交前的 board.html 中间态。

## PASS 标准核对

| PASS 项 | 结果 | 证据 |
| --- | --- | --- |
| 定向测试全绿 | ✅ | `node --test test/mcp.test.js` → 8/8 |
| 全量测试全绿 | ✅ | `npm test` → 206/206（当前树） |
| `git log --oneline -1` 为新提交 | ✅ | `2061fd9 feat(P7): render_board 可选 project 参数回显 focus_project` |
| `git status --porcelain` 仅 `?? docs/research/2026-10-05-board-project-filter-research.md` 与 `?? docs/impl/cards/` | ✅ | 见下 |

`git status --porcelain` 实测：
```
?? docs/impl/cards/F1-p7-terminal-archive.md
?? docs/impl/cards/F2-p7-render-board-focus-project.md
?? docs/impl/cards/F3-p7-board-project-chips.md
?? docs/impl/cards/F4-p7-dlz-ops-skill-board-focus.md
?? docs/impl/cards/F5-p7-restart-e2e.md
?? docs/impl/cards/P7-DISPATCH-PROMPT.md
?? docs/impl/cards/reports/
?? docs/research/2026-10-05-board-project-filter-research.md
```
（均在 `?? docs/impl/cards/` 与指定 research 文件范围内，无其他改动。）

## 偏差声明

1. **更新了既有精确断言（必要机械修改）**：卡 step 3 未点名，但既有 `test/mcp.test.js`
   第 61/287 行断言 `inputSchema.properties` 为空、第 302 行断言 structuredContent 精确键集，
   会被本卡**强制要求**的 `project` 入参与 `focus_project` 字段直接打破。为使卡自定的
   「全量测试全绿」成立，对这三处做了最小必要同步（仅改期望值，未削弱断言强度）。
   两处 `inputSchema.properties` 断言收紧为 `["project"]`，键集断言新增 `"focus_project"`。
2. **并发窗口影响**：执行期间 F3 窗口并发修改 `src/board.html`。本卡提交只 `git add`
   点名的两个文件，未触碰 `board.html`，亦未暂存/提交 F3 的工作。首次全量失败的 5 个
   CH3 用例属 F3 中间态，已用隔离基线回归确证归属（见上）。
3. **无卡外扩张**：未改 `dispatcher.js`/`job-store.js`/`board.html`/`http-mcp-server.js`，
   未改 `BOARD_SUMMARY_FIELDS`，未做服务端 jobs 过滤，未 push，未动 `.dispatcher-data/`，未新增依赖。

## 未决 / 遗留

- 无。本卡范围内全部完成。
