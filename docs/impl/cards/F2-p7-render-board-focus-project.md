# F2-p7：render_board 加可选 project 参数，回显 focus_project（代码卡）

**模型档**：执行型（低设计自由度）｜ **预计**：30-40 分钟｜ **并发**：可与 F1/F3/F4 同时进行（与 F3 同库不同文件，各自只 `git add` 自己名下的文件）

## GOAL
给 `render_board` MCP 工具加唯一可选参数 `project`，服务端**不过滤数据**，仅在 `structuredContent` 回显 `focus_project`，供看板 widget 默认选中项目过滤。含单元测试，原子提交。

## 现状锚点（主窗口已核实行号，基于 main @ 8cf2633）
- 仓库：`D:\1-WORK\1-gongzuoqu\Dalizi-Dispatcher`，分支 `main`，ESM（`"type": "module"`），测试 `npm test` = `node --test`。
- `src/mcp-server.js`：
  - 第 5 行 `import * as z from "zod/v4";`
  - `boardTool` 定义在 234-258 行（`async () =>`，两个 structuredContent 分支：readToken 为 null / 非 null）
  - `registerTool("render_board", ...)` 在 260-271 行，`inputSchema: z.object({})`
- `src/http-mcp-server.js:7` 复用 `createMcpServer`（本改动自动覆盖线上 HTTP 服务）。
- 既有契约测试：`test/mcp.test.js` 第 268 行起 `test("render_board publishes {jobs, board_url, read_token, generated_at, notice} ...")`——**照抄它的调用方式**写新用例。

## 执行
1. `src/mcp-server.js` registerTool 处：
   - `inputSchema` 改为 `z.object({ project: z.string().min(1).max(64).optional() })`
   - `description` 末尾追加：`Optional "project" is echoed back as focus_project so the board UI can preselect that project filter; the server never filters jobs.`
2. `boardTool` 改为 `async (args) => { ... }`，函数体开头加：
   ```js
   const focusProject = typeof args?.project === "string" && args.project.length > 0 ? args.project : null;
   ```
   两个 structuredContent 对象字面量都加字段 `focus_project: focusProject,`（null 分支与非 null 分支都要）。
   上方按文件既有中文注释风格补一行注释（P7：焦点项目透传回显，服务端不回滤，过滤发生在 widget render 层）。
3. `test/mcp.test.js`：在第 268 行那个 render_board 测试内（或紧邻新增 test），加两类断言：
   - 不带参数调用 → `structuredContent.focus_project === null`，且 `jobs` 字段仍在（数组）
   - 带 `{ project: "wxmp" }` 调用 → `structuredContent.focus_project === "wxmp"`
   调用方式严格照抄既有测试（client/callTool 或直调，按文件现状）。
4. 定向测试：`node --test test/mcp.test.js` → 全绿。
5. 全量回归：`npm test` → 全绿。
6. 原子提交（只加这两个文件）：
   ```
   git add src/mcp-server.js test/mcp.test.js
   git -c user.name="WorkBuddy" -c user.email="workbuddy@localhost" commit -m "feat(P7): render_board 可选 project 参数回显 focus_project"
   ```
   若遇 `index.lock` 已存在：等 5 秒重试（F3 并发窗口在提交别的文件），最多 5 次。

## PASS 标准
- 定向 + 全量测试全绿；`git log --oneline -1` 为新提交；`git status --porcelain` 除 `?? docs/research/2026-10-05-board-project-filter-research.md` 与 `?? docs/impl/cards/` 外无其他改动。

## 禁止
- 禁止改 `dispatcher.js`/`job-store.js`/`board.html`/`http-mcp-server.js`；禁止改 `BOARD_SUMMARY_FIELDS`；禁止做任何服务端 jobs 过滤；禁止 push；禁止动 `.dispatcher-data/`；禁止新增依赖。

## 输出
完成报告写到 `docs/impl/cards/reports/F2-completion.md`：状态 + 改动 diff 摘要 + 两次测试输出尾部 + commit hash + 偏差声明。对话里回传同样内容。
