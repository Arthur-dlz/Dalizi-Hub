# F4-p7 完成报告：dlz-ops 技能加"看板带焦点项目"口径

- **卡片**：`docs/impl/cards/F4-p7-dlz-ops-skill-board-focus.md`
- **状态**：**PASS**
- **执行时间**：2026-10-06 00:34
- **目标文件**：`C:\Users\Arthur\.workbuddy\skills\dlz-ops\SKILL.md`（用户级技能，不在任何 git 仓库，直接编辑）

## 执行结果

按卡执行步骤 1–3 全部完成：

1. 第 20 行（映射表"看板"行）整行替换 —— 完成。
2. 第 72 行（速查节同款行）整行替换 —— 完成。
3. 回读两行核对 —— 替换准确；表头分隔行 `|---|---|` 仍在，Markdown 表格未断裂。

## 证据

### 备份（PASS 标准要求的 diff 自证前置）

```
$ cp "C:\Users\Arthur\.workbuddy\skills\dlz-ops\SKILL.md" "D:\3-huancun\dlz-ops-before.md"
BACKUP_OK
-rw-r--r-- 1 Arthur 197121 5727 Oct  6 00:34 D:/3-huancun/dlz-ops-before.md
```

### diff 自证（改动前后仅两行变化）

```
$ diff -u "D:\3-huancun\dlz-ops-before.md" "C:\Users\Arthur\.workbuddy\skills\dlz-ops\SKILL.md"
--- D:/3-huancun/dlz-ops-before.md	2026-10-06 00:34:38.323702500 +0800
+++ C:/Users/Arthur/.workbuddy/skills/dlz-ops/SKILL.md	2026-10-06 00:34:48.614808000 +0800
@@ -17,7 +17,7 @@
 | 用户说 | 执行 |
 |---|---|
 | 派活 / 派个任务 / 让 X 干 Y | `dispatch_task`（按下方速查表补参数） |
-| 看板 / 现在跑着啥 / 盯一下 | `render_board`（**新对话首次调用**；旧对话可能吃到宿主缓存的旧卡片，此时改用浏览器看板） |
+| 看板 / 现在跑着啥 / 盯一下 | `render_board`（**新对话首次调用**。**带 `project` 参数** = 当前工作区的项目别名——先读注册表 `D:\1-WORK\1-gongzuoqu\Dalizi-Dispatcher\.dispatcher-data\project-registry.json` 解析，工作区无对应别名时才不带参；用户明说"全部看板/所有项目"则不带参。widget 顶部 chips 可手动切换项目。旧对话可能吃到宿主缓存的旧卡片，此时改用浏览器看板） |
 | XX 任务咋样了 / 进度 | `get_task`（job_id 从对话上下文取；要卡片用 `render_task_card`） |
 | 收结果 / 结果给我看看 | `get_task` 后用人话转述 final_text / error / 用量，不 dump 原始 JSON |
 | 打开看板（网页） | 拼 `http://127.0.0.1:18490/board?read_token=<token>`，token 现读 `D:\1-WORK\agent\dalizihub-bridge\secrets\dispatcher-http-read-token.txt`（只读使用，不复制进对话/文档） |
@@ -69,6 +69,6 @@
 
 - "派活给 codex 在 wxmp 把 R2 单测跑了" → `dispatch_task{agent:"codex", project:"wxmp", task:"跑 R2 单元测试", model:"gpt-6-sol"}`
 - "大狸子，派个 agy 的活，查一下 th9320 的构建脚本" → `dispatch_task{agent:"antigravity", project:"th9320", task:"查一下构建脚本", model:"gemini-3.8-flash-medium"}`
-- "看板" → `render_board`（新对话）；旧对话先提醒"看浏览器看板更稳"
+- "看板" → `render_board`（新对话；按当前工作区注册表别名带 `project` 参数，要全量明说才不带）；旧对话先提醒"看浏览器看板更稳"
 - "刚才那个任务咋样了" → `get_task`（取对话中最近的 job_id）
 - "收结果 68235ae8" → `get_task`（短 id 提示需全值，从看板/上下文补全）→ 人话转述结果
```

### 行数核对（无增删行）

```
$ wc -l "C:\Users\Arthur\.workbuddy\skills\dlz-ops\SKILL.md" "D:\3-huancun\dlz-ops-before.md"
   74 C:/Users/Arthur/.workbuddy/skills/dlz-ops/SKILL.md
   74 D:/3-huancun/dlz-ops-before.md
```

## PASS 标准逐条核对

| PASS 标准 | 结论 |
|---|---|
| 仅第 20、72 行变化，其余行零改动 | **满足**——diff 仅两个 hunk（第 20 行、第 72 行），其余行全未触及 |
| 表头分隔行仍在、Markdown 表格未断裂 | **满足**——第 18 行 `\|---\|---\|` 回读仍在 |

## 禁止事项核对

- 未动红线节、其他映射行、frontmatter —— 满足（diff 无相关变化）。
- 未把 read_token 或任何 secrets 写进技能文件 —— 满足（新写入内容仅引用注册表路径，无凭据）。
- 未改其他技能 —— 满足（仅编辑 `dlz-ops/SKILL.md` 一个文件）。

## 偏差声明

1. 首次编辑第 72 行时报 `EBUSY: resource busy or locked`（本机已知 Windows 文件锁抖动），**原样重试一次即成功**；未改变操作内容，最终结果与卡要求一致。
2. 报告输出目录 `docs/impl/cards/reports/` 执行前不存在，按卡指定输出路径 `mkdir -p` 创建后写入；此为本卡明确的输出路径，非卡外扩张。
3. 无其他偏差，无卡外文件改动。
