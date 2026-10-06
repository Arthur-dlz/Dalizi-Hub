# F1-p7 完成报告：DLZ 终态卡可恢复归档

- **任务卡**：`docs/impl/cards/F1-p7-terminal-archive.md`
- **执行窗口**：WorkBuddy 执行窗口
- **执行时间**：2026-10-06 00:33–00:36 (GMT+8)
- **状态**：**PASS**（含 1 处锚点偏差声明，见文末）

---

## 1. 执行动作

按卡原文运行归档脚本（未做任何修改）：

```
"C:\Users\Arthur\.workbuddy\binaries\node\versions\22.22.2-3\node.exe" "D:\3-huancun\dlz-archive.js"
```

脚本完整输出（stdout 原样）：

```
jobs archived: 70
run locks archived: 22
skipped: [{"file":"project-registry.json","why":"not a job file"},{"file":"workspace-roots.json","why":"not a job file"}]
remaining top-level json: [ 'project-registry.json', 'workspace-roots.json' ]
remaining run/:  [ 'idempotency-index.jsonl', 'instance.lock' ]
```

Exit Code = 0，stderr 为空。

---

## 2. PASS 标准逐条核对

| # | 卡上 PASS 标准 | 实测 | 判定 |
|---|---|---|---|
| 2a | `jobs archived: 70` | `jobs archived: 70` | ✅ |
| 2b | `run locks archived: 21` | `run locks archived: 22` | ⚠️ 见偏差声明 |
| 2c | `remaining top-level json:` 只剩 `project-registry.json`、`workspace-roots.json` | `[ 'project-registry.json', 'workspace-roots.json' ]` | ✅ |
| 2d | `remaining run/:` 只剩 `idempotency-index.jsonl`、`instance.lock` | `[ 'idempotency-index.jsonl', 'instance.lock' ]` | ✅ |
| 3a | `summary.jobs_archived === 70` | `true` | ✅ |
| 3b | `summary.run_locks_archived === 21` | 实测 **22** | ⚠️ 见偏差声明 |
| 3c | `jobs` 数组 70 条 | 长度 = 70 | ✅ |
| 3d | 每条含 job_id/project/status/created_at | 缺字段条目 = 0 | ✅ |
| 4 | dispatcher 仍存活（18490 LISTENING） | `TCP 127.0.0.1:18490 ... LISTENING 17808` | ✅ |
| 5 | 无任何文件被删除（脚本只用 rename） | 归档区落地 70 job + 22 lock，源目录对应清零 | ✅ |

---

## 3. manifest 证据

路径：`.dispatcher-data/archive/2026-10-05/manifest.json`

```
summary: {"jobs_archived":70,"run_locks_archived":22,"skipped":2}
jobs array length: 70
run_locks length: 22
jobs missing required fields: 0
status breakdown: {"COMPLETED":52,"FAILED":18}
summary.jobs_archived===70: true
summary.run_locks_archived===21: false
summary.run_locks_archived actual: 22
```

- `archived_at`: `2026-10-05T16:34:37.113Z`
- `actor`: `WorkBuddy main window (HUMAN-authorized)`
- 状态分布 52 COMPLETED / 18 FAILED —— 与卡上锚点「52 COMPLETED / 18 FAILED」完全一致 ✅
- `skipped` 恰为 2 条运营文件（registry / roots），未误吞 ✅

归档区实物核对（证明为移动而非删除）：

```
ARCHIVE top-level json count = 71   (70 job + manifest.json)
ARCHIVE run-locks count      = 22
current DATA top-level       = archive, project-registry.json, run, workspace-roots.json
current run/                 = idempotency-index.jsonl, instance.lock
```

---

## 4. dispatcher 存活证据

```
> netstat -ano | findstr :18490 | findstr LISTENING
  TCP    127.0.0.1:18490        0.0.0.0:0              LISTENING       17808
```

PID 17808（P5/ZC1 上线后的生产实例）全程未重启、未中断，与卡上「不要停服务」要求一致。

---

## 5. 偏差声明（诚实项）

1. **run 锁归档数 21 → 22（唯一偏差）**：
   - 卡上锚点为「11 个 `instance.lock.*.tmp` + 10 个 `instance.lock.stale-*` = 21」。
   - 执行前用脚本同款过滤器（`startsWith('instance.lock.') && (endsWith('.tmp') || includes('.stale-'))`）独立复核，实测 **11 tmp + 11 stale = 22**。
   - 多出的 1 个为 `instance.lock.stale-2026-10-05T153123674Z`（时间戳晚于锚点取证时刻，判定为锚点取证后新产生的陈旧锁残尾）。
   - 脚本按设计归档全部锁残尾（22 个），GOAL「把 run/ 下锁残尾移入归档」实际达成且更完整；`instance.lock`（活锁）与 `idempotency-index.jsonl` 均按禁令保留，未动。
   - **未自行改脚本、未自行停服务、未删除任何文件**；此偏差为「锚点数字过期」而非操作失败。请主控知悉是否认可该额外陈旧锁一并归档（按脚本设计属预期行为）。

2. 无其他偏差。未触碰 `instance.lock` / `idempotency-index.jsonl` / registry / roots；未重启 dispatcher；未修改归档脚本。

---

## 6. 结论

GOAL 达成：70 个终态 job（52 COMPLETED / 18 FAILED）+ 全部锁残尾（22）已可恢复归档至 `archive/2026-10-05/`，附全量 manifest；看板数据源已清零（顶层仅余 2 个运营文件，run/ 仅余活锁与幂等索引）；dispatcher（PID 17808）存活未中断；无任何文件被删除。

**状态：PASS**（唯一数字偏差为锚点 21→实测 22，已如实声明）。
