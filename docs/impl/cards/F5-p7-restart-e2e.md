# F5-p7：重启 dispatcher + 端到端验证（运维验证卡，串行收尾）

**模型档**：执行型｜ **预计**：30 分钟｜ **串行**：必须等 F2、F3 均 PASS 且 F1 完成后才开工

## GOAL
重启 watchdog 托管的 dispatcher 加载 F2/F3 新代码，端到端验证工具层回显与 widget chips 渲染，样本回灌验证后恢复归档态。

## 现状锚点
- dispatcher：node 进程跑 `src/http-mcp-server.js`，监听 127.0.0.1:18490，watchdog 托管（`D:\1-WORK\agent\dalizihub-bridge\run\watchdog-restarts.json` 今日 06:13:49 有自动拉起记录——杀进程后 watchdog 会自动重启它）。
- 当前 0 非终态任务，重启无任务损失。
- 浏览器看板 URL：`http://127.0.0.1:18490/board?read_token=<token>`，token 现读 `D:\1-WORK\agent\dalizihub-bridge\secrets\dispatcher-http-read-token.txt`（**token 不许写进报告/对话/任何文件**）。
- 归档 manifest：`D:\1-WORK\1-gongzuoqu\Dalizi-Dispatcher\.dispatcher-data\archive\2026-10-05\manifest.json`。
- 本窗口有 dlz MCP 连接器（render_board 等四工具可直接调）与 edge-headless-testing 技能。

## 执行
1. **前置核对**：`cd D:\1-WORK\1-gongzuoqu\Dalizi-Dispatcher && git log --oneline -3` 应看到 F2、F3 两个 `feat(P7)` 提交；缺一则 STOP 回传 BLOCKED。
2. **重启**：取 PID（PowerShell：`Get-NetTCPConnection -LocalPort 18490 -State Listen | Select-Object -First 1 -ExpandProperty OwningProcess`）→ `Stop-Process -Id <PID> -Force -Confirm:$false` → 轮询等 18490 重新 LISTEN（每 2s 一次，最多 30s）。超时未起：上报 FAIL 并附 `D:\1-WORK\agent\dalizihub-bridge\logs\` 最新日志尾部，**不要**自行跑安装/注册类脚本。
3. **E2E-A（工具层）**：
   - `render_board()` 无参 → structuredContent：`focus_project === null`、`jobs` 为 `[]`（归档后空板）。
   - `render_board({ "project": "wxmp" })` → `focus_project === "wxmp"`、`jobs` 仍 `[]`。
4. **E2E-B（widget 视觉，样本回灌）**：
   - 从 manifest 的 `jobs` 数组挑 3 个不同项目（wxmp / dlz-main / dlz-canary 各一），把对应文件从 `archive\2026-10-05\` **移回** `.dispatcher-data\` 顶层。
   - 加载 edge-headless-testing 技能，无头浏览器打开 `http://127.0.0.1:18490/board?read_token=<token>` 截图到 `D:\1-WORK\1-gongzuoqu\Dalizi-Dispatcher\docs\impl\cards\reports\F5-board-chips.png`。
   - 截图须可见：顶部 chips 行含"全部"+ 3 个项目 chip（带计数）；再开 `...&` 不行——chips 点击无法无头模拟就目检首屏即可（点击行为由主窗口验收时人工复核）。
   - **样本复位**：把 3 个文件移回 `archive\2026-10-05\`（恢复归档态），`ls .dispatcher-data\*.json` 应只剩 registry/roots。
5. **git 收尾**：`git status --porcelain` 确认无意外改动（卡与报告属 docs，不提交，留主窗口统一入库）。

## PASS 标准
- 步骤 2 服务回活；步骤 3 两个调用回显正确；步骤 4 截图存在且目检含 chips 行、样本已复位归档。

## 禁止
- 禁止改任何源码（发现 bug 原样回传 FAIL + 证据）；禁止删除 archive 任何文件；token 禁止落地；禁止动 watchdog 安装/计划任务；禁止 push。

## 输出
完成报告写到 `docs\impl\cards\reports\F5-completion.md`：状态 + git log 证据 + 两参调用回显 JSON + 截图路径 + 样本复位证据 + 偏差声明。对话里回传同样内容。
