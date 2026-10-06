# P7 派发提示词（DeepSeek 4.1 Flash 窗口用）

用法：每个并发窗口开一个新对话，把下面「提示词正文」整段贴上，并把开头的【卡路径】换成对应卡片路径。

## 并发分配表

| 窗口 | 卡路径 | 前置 |
|---|---|---|
| 窗口 1 | `D:\1-WORK\1-gongzuoqu\Dalizi-Dispatcher\docs\impl\cards\F1-p7-terminal-archive.md` | 无，立即开跑 |
| 窗口 2 | `D:\1-WORK\1-gongzuoqu\Dalizi-Dispatcher\docs\impl\cards\F2-p7-render-board-focus-project.md` | 无，立即开跑 |
| 窗口 3 | `D:\1-WORK\1-gongzuoqu\Dalizi-Dispatcher\docs\impl\cards\F3-p7-board-project-chips.md` | 无，立即开跑 |
| 窗口 4 | `D:\1-WORK\1-gongzuoqu\Dalizi-Dispatcher\docs\impl\cards\F4-p7-dlz-ops-skill-board-focus.md` | 无，立即开跑 |
| 窗口 5 | `D:\1-WORK\1-gongzuoqu\Dalizi-Dispatcher\docs\impl\cards\F5-p7-restart-e2e.md` | **串行**：等 F1/F2/F3 全部回传 PASS 后才发 |

## 提示词正文（复制时把【卡路径】替换掉）

```
你是 Dalizi-Dispatcher 项目的执行窗口。现在读任务卡：【卡路径】

严格按卡执行：GOAL / 现状锚点 / 执行步骤 / PASS 标准 / 禁止事项全部照做。卡上写"已核实/已取证"的锚点直接采信，不要重复探索；不做卡外扩张，不改卡外任何文件。每一步留证（命令原文 + 关键输出）。

本机环境铁律：
1. Bash 工具命令行里出现 .ps1 文件名或 "PowerShell" 字样会被安全层拦截——需要 PowerShell 时用 PowerShell 工具，不要绕。
2. git 提交一律 per-command 身份：git -c user.name="WorkBuddy" -c user.email="workbuddy@localhost" commit ...；禁止改全局 git 配置；禁止 push。
3. git index.lock 冲突 = 并发窗口正在提交，等 5 秒重试（最多 5 次）；只 git add 卡上点名的文件。
4. 沙箱会在命令结束时清杀进程树——不要把服务留到"下一条命令"再用；需要连续验证的在同一条命令内串行做完。
5. Node 运行时优先用：C:\Users\Arthur\.workbuddy\binaries\node\versions\22.22.2-3\node.exe
6. 测试/验收命令一律按卡上写的原样跑，不自由发挥替代品。

完成后：把完成报告写到卡上指定路径（PASS/FAIL/BLOCKED + 证据 + 偏差声明），然后在对话里回传同样的内容。报告必须诚实——部分完成就写 PARTIAL 并说清哪条 PASS 标准没满足；遇到卡上没写的情况，STOP 并在回传里说明，不要自行决策扩张。
```
