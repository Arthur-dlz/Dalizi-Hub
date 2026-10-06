# F4-p7：dlz-ops 技能加"看板带焦点项目"口径（文档卡）

**模型档**：执行型｜ **预计**：15 分钟｜ **并发**：可与 F1/F2/F3 同时进行（动的是用户目录技能文件，与仓库完全无关）

## GOAL
更新用户级技能 `dlz-ops` 的看板映射口径：口语"看板"时按当前工作区解析项目别名，调 `render_board` 带 `project` 参数。

## 现状锚点
- 文件：`C:\Users\Arthur\.workbuddy\skills\dlz-ops\SKILL.md`（不在任何 git 仓库，直接编辑）
- 第 20 行 = 映射表"看板"行；第 72 行 = 速查节同款一行。
- 背景事实（写进卡供理解，不必写进技能）：render_board 已加可选 `project` 参数（F2 卡），回显 `focus_project`；widget 有 chips 可手动切换（F3 卡）；项目注册表 `D:\1-WORK\1-gongzuoqu\Dalizi-Dispatcher\.dispatcher-data\project-registry.json` 现读。

## 执行
1. 第 20 行整行替换为：
   `| 看板 / 现在跑着啥 / 盯一下 | `render_board`（**新对话首次调用**。**带 `project` 参数** = 当前工作区的项目别名——先读注册表 `D:\1-WORK\1-gongzuoqu\Dalizi-Dispatcher\.dispatcher-data\project-registry.json` 解析，工作区无对应别名时才不带参；用户明说"全部看板/所有项目"则不带参。widget 顶部 chips 可手动切换项目。旧对话可能吃到宿主缓存的旧卡片，此时改用浏览器看板） |`
2. 第 72 行整行替换为：
   `- "看板" → `render_board`（新对话；按当前工作区注册表别名带 `project` 参数，要全量明说才不带）；旧对话先提醒"看浏览器看板更稳"`
3. 回读这两行核对替换准确、无 Markdown 表格断裂（表头分隔行仍在）。

## PASS 标准
- 仅第 20、72 行变化，其余行零改动（可用改动前后副本 diff 自证：先复制原文件到 `D:\3-huancun\dlz-ops-before.md` 再编辑，完事 diff 只有两行）。

## 禁止
- 禁止动红线节、其他映射行、frontmatter；禁止把 read_token 或任何 secrets 写进技能文件；禁止改其他技能。

## 输出
完成报告写到 `D:\1-WORK\1-gongzuoqu\Dalizi-Dispatcher\docs\impl\cards\reports\F4-completion.md`：状态 + diff 输出 + 偏差声明。对话里回传同样内容。
