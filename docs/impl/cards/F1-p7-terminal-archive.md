# F1-p7：DLZ 终态卡可恢复归档（执行卡）

**模型档**：执行型（低设计自由度）｜ **预计**：10 分钟｜ **并发**：可与 F2/F3/F4 同时进行

## GOAL
运行已备好的归档脚本，把 `.dispatcher-data/` 下 70 个终态 job 文件与 `run/` 下 21 个锁残尾移入 `archive/2026-10-05/`（可恢复，带 manifest），并验证看板数据源清零、dispatcher 服务存活。

## 现状锚点（主窗口已取证，直接采信）
- 归档脚本已就绪：`D:\3-huancun\dlz-archive.js`（只移动不删除，自带 manifest 生成与结果打印）。**不要修改脚本**；报错原样回传。
- 数据目录：`D:\1-WORK\1-gongzuoqu\Dalizi-Dispatcher\.dispatcher-data\`
- 归档前状态：70 个真实 job 全部终态（52 COMPLETED / 18 FAILED），0 非终态；`run/` 下 11 个 `instance.lock.*.tmp` + 10 个 `instance.lock.stale-*`。
- dispatcher 进程 LIVE（监听 127.0.0.1:18490）。脚本做的是同卷 rename（原子），对活进程安全——不要停服务。

## 执行
1. 运行：
   ```
   "C:\Users\Arthur\.workbuddy\binaries\node\versions\22.22.2-3\node.exe" "D:\3-huancun\dlz-archive.js"
   ```
2. 核对脚本输出：
   - `jobs archived: 70`
   - `run locks archived: 21`
   - `remaining top-level json:` 只剩 `project-registry.json`、`workspace-roots.json`
   - `remaining run/:` 只剩 `idempotency-index.jsonl`、`instance.lock`
3. 读 `D:\1-WORK\1-gongzuoqu\Dalizi-Dispatcher\.dispatcher-data\archive\2026-10-05\manifest.json`，核对 `summary.jobs_archived === 70`、`summary.run_locks_archived === 21`、`jobs` 数组 70 条且每条含 job_id/project/status/created_at。
4. 验证 dispatcher 仍存活：`netstat -ano | findstr :18490 | findstr LISTENING` 有输出（或 PowerShell `Get-NetTCPConnection -LocalPort 18490 -State Listen`）。

## PASS 标准
- 上面 2/3/4 全部满足；无任何文件被删除（脚本只用 rename）。

## 禁止
- 禁止修改/重写归档脚本；禁止删除任何文件；禁止动 `instance.lock`、`idempotency-index.jsonl`、registry/roots 两个运营文件；禁止重启 dispatcher。

## 输出
完成报告写到 `D:\1-WORK\1-gongzuoqu\Dalizi-Dispatcher\docs\impl\cards\reports\F1-completion.md`（目录不存在则创建），内容：状态(PASS/FAIL) + 脚本完整输出 + manifest summary + netstat 证据 + 偏差声明。对话里回传同样内容。
