# pi-superagent-router（中文）

[English](README.md) · **中文**

![ci](https://github.com/ecoderman/pi-superagent-router/actions/workflows/ci.yml/badge.svg)
![license](https://img.shields.io/badge/license-MIT-blue.svg)

**给 [pi coding agent](https://github.com/badlogic/pi-mono) 的只读编排扩展 —— 把「决定」和「执行」拆开。**

Router 只负责判断、开任务、派活、记账；worker 在自己的独立会话里读写代码，完成后只把结论摘要交回来。

> **当前版本 0.5.0 · 记忆层重做。** 一个 pi 扩展完成全部编排，无运行时依赖、无守护进程、无数据库。

---

## 要解决的问题

使用 coding agent 时有两个绕不开的瓶颈：

- **上下文爆炸。** 同一个会话聊上几轮，上下文就容易被工具输出、diff、日志填满；越长的上下文既贵又钝，模型注意力被无关细节稀释。
- **并行受限于人的注意力。** 模型可以同时跑很多任务，但人一次只能跟住三到五个会话。限制并行的是注意力，不是模型。

而「多写几条指令让模型自己管理自己」也不管用：编排者自己的上下文才是瓶颈，每加一条指令，都在挤占任务本身的空间。

## 核心思路

- **把「决定」和「执行」拆开。** 只读的 Router 负责判断、派活、记账；每个 worker 在自己的独立会话里动手，只把摘要交回来。
- **跨边界只传结论。** 一条任务在 Router 的上下文里只占一行，细节留在指针 `read: task/<id>` 后面，按需再取。
- **注入有硬上限。** 每轮注入给模型的记忆块封顶 4096 字符 / 60 行，裁剪结果用一行 `budget:` 明示，越聊也不会膨胀。
- **写权限按爆炸半径分配。** 会话 / 项目内的记忆由 AI 自己写；一旦是所有项目都要遵守的规则，必须由人批准。

```
你      /router new 加一个 CONTRIBUTING.md，并在 README.md 里链上它
Router  t1 已开 · 已派发 · 边界：只动 CONTRIBUTING.md 和 README.md
        验收：链接能跳转，别的文件不碰
  ...
Router  t1 完成 · 2 个文件 · run 4c1e · 详情见 read: task/t1
```

## 项目亮点

- **极简形态。** 只做一个 pi 扩展，不做独立 CLI，不重写并发层，直接复用 pi-subagents 的 `subagent` 工具与 worker 运行时；两条安装命令即可使用，几乎零配置。
- **能力边界由代码强制。** Router 的只读不是提示词约定，而是工具白名单 + `tool_call` 拦截两层强制；提示词在长会话里一定会被破例，工具层的拦截不会。
- **全程可追溯。** 每条任务都有报告链和自动绑定的 `runId`；人的每次授权进审计（签名簿）；状态变迁进事件流水，可算出任务耗时与并行峰值。
- **内容有界、可信。** 记忆分层 + 待审区，未批准的判断永不进入上下文；每轮从磁盘重新组装一份有界快照。
- **工程质量。** 78 个单元测试（`node --test`）、`tsc --noEmit` 无报错；状态写入使用文件锁 + 临时文件原子替换；CI 在 Node 22/24 跑测试、Node 20 做类型检查。

---

## 架构设计

### 整体结构

```
你 ──► Router（只读编排者，主会话）
        读 / grep / router_inspect / router_task_* / router_note / router_project_note
        router_memory_read / router_workers / subagent
        没有：write / edit / bash / powershell / cp / mv / rm
                 │
                 │ subagent({ agent: "router-worker", task, cwd })
                 ▼
        worker（独立会话） read / write / edit / bash / subagent
                 │ 可再开子 worker；看不到 Router 的对话
                 │ 只回传摘要报告
                 ▼
        pi-subagents 运行目录 ─── runId 自动绑定 ───► tasks.json
                 │
                 │ 每轮 before_agent_start 从磁盘重新组装
                 ▼
        注入记忆块：global → project → session → open tasks + budget 行
                 ▲
                 │ 读盘组装
        磁盘状态（~/.pi/agent/router/ 与 <repo>/.pi/memory.md）
        tasks.json · events.jsonl · audit.jsonl · global.md
        candidates.md · sessions/<id>.json · <repo>/.pi/memory.md
```

整个项目由三层组成：

| 层 | 内容 |
| --- | --- |
| **宿主层** | pi 的扩展 API：工具注册、命令注册、事件钩子 |
| **编排层** | Router 的工具集与规则：强制只读、开任务、记账、组装记忆 |
| **执行层** | pi-subagents 提供的 worker 独立会话与运行目录 |

扩展自身不实现并发、不实现子进程，只做编排与约束。

### Router 与 worker 的职责边界

```
你
└── Router（主会话）      读 · 查 · 派活 · 记账          没有 write / edit / bash
    └── worker（独立会话） read · write · edit · bash · subagent
        └── 嵌套 worker    能力同上
```

| 维度 | Router（主会话） | worker（独立会话） |
| --- | --- | --- |
| 角色 | 只读编排者：判断、开任务、派发、记账 | 执行者：在独立会话里完成一个具体任务 |
| 工具 | 只读工具 + `router_*` 记账工具 + `subagent` | `read` / `write` / `edit` / `bash` / `subagent` 等 |
| 能否改代码 | 不能（`write` / `edit` / `apply*` / `bash` / `powershell` / `cp` / `mv` / `rm` 被拦截） | 能，运行在各自会话与可选 worktree 中 |
| 能看到什么 | 自己的对话 + 有界注入的记忆 / 任务摘要 | 分派给它的任务描述；看不到 Router 的对话 |
| 产出什么 | 账本记录（状态、报告摘要、交付物、下一步） | 报告（进展 / 受阻 / 可交付 / 失败 / 丢弃 + 原因码），只回传摘要 |

### 分离靠什么保证：三道墙

| 墙 | 怎么保证 |
| --- | --- |
| **Router 不能改代码** | 启动时用 `setActiveTools` 把工具集换成只读白名单，`session_start` 与 `before_agent_start` 各重放一次（避免 subagent 注册晚于 `session_start` 造成漏网）；`tool_call` 钩子再拦一道 `write` / `edit` / `apply*` / `bash` / `powershell` / `cp` / `mv` / `rm`。查仓库改用 `router_inspect`（`git-status` / `git-log` / `git-diff` / `tree`，argv 固定，不经过 shell）。 |
| **Router 不能给自己立规矩** | 它能写项目记忆和待审候选，但没有写 `global.md` 的工具，也没有 promote 命令；全局规则只能由人在主会话用 `/router promote` 批准，并留下审计记录。 |
| **worker 看不到对话** | worker 运行在 pi-subagents 的独立会话里，只有最终报告跨过边界；worker 定义文件 `agents/router-worker.md` 里声明了它的工具集且不加载扩展，它无法调用 `router_*` 工具。 |

这三道墙都由扩展代码强制执行，不依赖提示词约定——提示词在长会话里一定会被破例，而且破了也没人知道。

### 一次派发的完整流程

| 步骤 | 谁 | 发生什么 |
| --- | --- | --- |
| 1. 开任务 | Router | 调 `router_task_open`：一条任务 = 目标 + 边界 + 验收标准 + 交付物 + 失败之后怎么办。`key` 保证幂等：同一个目标重复提交不会开出第二条。 |
| 2. 派发 | Router | 调 pi-subagents 自带的 `subagent` 工具，agent 指定 `router-worker`，运行在独立会话里，可选 worktree 隔离。 |
| 3. 绑定 | 扩展 | `tool_result` 钩子从返回的 `details` 中提取 `runId`，自动绑到任务上，之后每条记录都能指向「到底哪一次跑的」。 |
| 4. 执行 | worker | 读、写、改、跑命令，任务大时还能再开子 worker；它看不到 Router 的对话。 |
| 5. 报告 | worker | 每个节点一条摘要：进展（`progress`）/ 受阻（`blocked`）/ 可交付（`ready`）/ 失败（`failed`）/ 丢弃（`dropped`），带原因码和可选的提问。 |
| 6. 记账 | Router | `router_task_update` 更新账本状态、追加报告、写交付物与下一步；只有任务受阻或需要人决策时才打扰你。 |
| 7. 验收 | 你 | `/router task t1` 看报告时间线，`/router audit` 看自己批准过什么。详情按需再取，不占主上下文。 |

两条规则贯穿全流程，防止越跑越乱：

- **只有摘要跨边界**——一条任务在 Router 主会话里只占一行，细节留在 `read: task/<id>` 指针后面。
- **不做等待**——派发即返回，报告以消息形式到达，不轮询、不 sleep。

### 设计取舍

- **不做独立 CLI、不做新并发层。** 复用 pi-subagents 的 `subagent` 工具与 worker 运行时，扩展只负责编排和约束——代码量小、装完即用，也不跟宿主抢并发控制权。
- **只读在工具层强制，而不是靠系统提示词。** 提示词是建议，工具白名单是事实。
- **幂等与自动绑定。** 任务用 `key` 去重，`runId` 由扩展从 `tool_result` 自动提取，模型不需要手写 id，少一个出错点。

---

## 记忆系统

记忆按「写错了影响多大（爆炸半径）」分成四层 + 一个待审区，而不是按「听起来多重要」分。

| 层 | 文件 | 谁能写 | 留多久 | 会注入吗 |
| --- | --- | --- | --- | --- |
| 全局 | `global.md`（home 下） | **人**（`/router promote`） | 永久 | 进，全部 |
| 项目 | `<仓库>/.pi/memory.md` | **模型**（`router_project_note`） | 跟着仓库走 | 进，按日期取最近的 |
| 会话 | `sessions/<id>.json` | **模型**（`router_note`） | 7 天清理，最多 50 条 | 进 |
| 待审 | `candidates.md`（home 下） | **模型**（`router_candidate`） | 直到人处理，最多 5 条 | **只进计数** |

**分层的依据是「错了影响多大」，不是「听起来多重要」**：项目内写错只毁一个项目，所以让 AI 自己写、自己改；跨项目的规则写错会悄悄改掉所有项目的行为，所以必须人批准。写权限的分配依据是后果的范围，而不是模型觉得自己靠不靠谱。

### 项目记忆：跟着仓库走

写在 `<仓库>/.pi/memory.md`，按日期分节、每行带来源（任务编号），所以 `git diff` 就是审计记录，review、回滚、换机器都成立：

```markdown
## 2026-11-25
- 测试用 node --test 跑，不装 jest。（来源 t4）
- 锁文件在 tasks.lock，别和第二把锁混用。（来源 t2）
```

注入时**从最新一节往前取**，装进项目层的 1200 字符预算；装不下的早期小节整节省略，并标注 `…(N older sections omitted)`。`router_project_note` 一行一条，只写「这个项目怎么做事的结论」（命令、约定、坑），不写一次性任务结果。

### 会话记忆：一次会话一份 JSON

- 一个会话一个 JSON 文件：`~/.pi/agent/router/sessions/<sessionId>.json`，`sessionId` 来自宿主（`ctx.sessionManager.getSessionId()`），每个 `new` / `resume` / `fork` 的会话独立一份。
- 结构：`{ version, sessionId, project, focus, notes: [{ at, text }], updatedAt }`；只保存「当前关注点 `focus`」和若干条带时间戳的笔记。
- 写入只通过 Router 的 `router_note` 工具：追加一条 note，可同时更新 `focus`；最多保留 50 条（先进先出，写入时裁掉最老的）。
- 读取：每轮注入时作为 `## session` 层进入上下文（预算 600 字符）；`/router session` 可随时查看当前会话的焦点与最近 5 条笔记。
- 清理：`session_start` 时按文件 mtime 删除超过 7 天的会话文件（懒清理）。
- 取舍：纯文本、可人工编辑、不增加宿主负担；不做向量检索或自动摘要，完全靠固定注入最近内容 + 条数上限保证可控。

### 待审区：AI 提名，人批准

`candidates.md` 里只放「换个项目也成立、且关于用户」的判断，一行一条，必须带来源：

```markdown
- [c1] 用户偏好中文提交信息。（来源 t4 / 2026-11-25）
- [c2] 用户看结论先于过程。（来源 t9 / 2026-11-26） · 已升 2026-11-27
```

规则只有四条：

1. 正文 ≤200 字；
2. 必须带来源；
3. 未处理最多 5 条；
4. **待审正文永不进入上下文**——没被批准的判断不该影响模型的行为，只有条数会计入 `budget:` 行。

流程：模型调 `router_candidate` 提名 → 你用 `/router candidates` 查看 → `/router promote c1` 批准进 `global.md`，同时记一行审计。

### 审计：只记人做的决定

`audit.jsonl` 不是操作日志，而是一本**签名簿**：只记录「谁在什么时候把什么权力交给了 AI」。

| kind | 什么时候出现 |
| --- | --- |
| `promote` | 你批准一条候选，它进入了 `global.md` |
| `revoke` | 你撤回一条全局规则 |
| `grant` | 你调整了 AI 的权限（比如允许它写项目记忆） |
| `migrate` | 一次性迁移旧记忆 |

```jsonl
{"n":1,"at":"2026-11-25T10:02:11Z","kind":"promote","target":"global",
 "candidate":"c1","source":"t4 / 2026-11-25","text":"用户偏好中文提交信息。"}
```

`n` 是自增编号，`/router revoke <n>` 用它定位。任务的开、派、改**不写审计**——这些事实在 `tasks.json` 和 git 里都有，混进来只会把真正重要的几行淹掉。

### 工作流水：只记形状，不当真相源

`events.jsonl` 记录「什么时候、哪条任务、从什么状态变成什么状态」，一行约 100 字，不存报告正文：

```jsonl
{"at":"09:08:45","kind":"open","taskId":"t1","project":"router-demo","session":"01a2…"}
{"at":"09:08:47","kind":"dispatch","taskId":"t1","runId":"f4c10a5c"}
{"at":"09:08:47","kind":"status","taskId":"t1","from":"queued","to":"running"}
{"at":"09:14:58","kind":"status","taskId":"t1","from":"running","to":"done"}
```

它存在的理由只有一个：`tasks.json` 只有当前值，算不出「一次任务跑了多久、并行峰值多少、有多少时间花在等人」——而这几项数字正是「限制并行的是注意力」的唯一证据。写入失败不会影响任务本身；读取时一律以 `tasks.json` 为准。

### 记忆如何注入

每轮开始前（`before_agent_start` 钩子）从磁盘重新读取记忆并组装成一段文本，附加到系统提示词后面。它不是从对话历史里累积的，而是一份有界快照——所以不会随轮次膨胀。

```
系统提示词 = 原始 systemPrompt
           + ROUTER_RULES（路由规则与 digest 说明）
           + worker model 提示（配置了才出现）
           + 记忆块（四层，顺序固定）
           + [router 警告]（如有）

记忆块固定顺序：
## global        ← global.md 全文
## project <名>  ← <仓库>/.pi/memory.md，按日期取最近几节
## session       ← 本会话的 focus + notes
## open tasks    ← 本项目未结束任务，每条一行（含 read: task/<id> 指针）
budget: global a/800 · project b/1200 · session c/600 · tasks d/1400 · ...
```

| 层 | 预算（字符） | 装什么 |
| --- | --- | --- |
| `global` | 800 | 跨项目原则（8–12 条） |
| `project` | 1,200 | 本项目按日期取最近几节，装不下的早期小节整节省略 |
| `session` | 600 | 本次会话的焦点与笔记 |
| `tasks` | 1,400 | 本项目未结束任务，每条一行 |
| **合计** | **4,096 字符 / 60 行** | 含末尾 `budget` 清单行 |

超限时的裁剪规则：

- **首先整层丢弃：从最后一层往前**——先丢 tasks，再丢 session，再丢 project，`global` 一定保住；然后才对还留下的那一层做截断。
- **每一次裁剪都看得见**：层内截断标 `…(truncated N chars)`（项目层则标注 `…(N older sections omitted)`）；末尾 `budget:` 行给出每层实际字符数与待审候选条数。
- **两道闸防爆**：先摘要化——一条任务只占一行（key 40 / 目标 80 / 最近报告 60 / 下一步 60 字符），细节留给 read 指针；再封顶——就是上表的预算。
- **只管记忆块，不管整份输入**：对话历史由宿主负责压缩，本扩展不再重复做一遍。

```
## session
…(truncated 120 chars)
## open tasks
t1 [done] snake-html-game — … · read: task/t1
…
budget: global 320/800 · project 900/1200 · session 480/600 · tasks 0/1400
```

若存在未处理的待审候选，`budget:` 行末尾还会多出一段 `· candidates N pending`（只给条数，不给正文）。

---

## 快速开始

**前置条件：** pi `>= 1.5`；Node.js `>= 20`（跑测试需要 `>= 22.6`）；需要联网从 npm / GitHub 安装。

> **注意：** 加载本扩展后，这个 pi 会话会变成只读 Router（包括你平时写代码的那个会话）。要关闭只读，可在 `~/.pi/agent/router.json` 写 `{"routerReadOnly": false}`，或启动时用 `pi -ne` 不加载扩展。

**安装（两条命令）：**

```bash
pi install npm:pi-subagents
pi install git:github.com/ecoderman/pi-superagent-router
```

**启动：**

```bash
cd 你的项目 && pi
```

**验证安装：** 启动后会话处于只读模式，应能看到 10 个 `router_*` 工具且没有 `write` / `edit`，并且能从包里发现名为 `router-worker` 的 agent。

![安装验证：Router 的只读工具集](docs/images/verify-tools.png)
*图：工具列表里只有只读工具、`router_*` 工具和 `subagent`，没有 `write` / `edit` / `bash`。*

**试着派第一个任务：**

```
> 把 src/store.ts 的锁收尾理一遍，顺手把漏释放的地方修掉，测试要保持通过
Router  t1 已开 · 已派发 · 边界：src/store.ts
        验收：锁一定会释放，现有测试保持绿色
  ...
Router  t1 完成 · 1 个文件 · run 4c1e · 详情见 read: task/t1
```

或者直接用命令写法：

```bash
/router new 加一个 CONTRIBUTING.md，并在 README.md 里链上它
```

**常用命令：**

```bash
/router status                                             # 显示未结束任务的状态
/router task t1                                            # 显示它做了什么，以及为什么
/router candidates                                         # 显示待审的全局记忆候选
/router promote c1                                         # 批准 c1 进 global.md
/router audit                                              # 我批准过什么
/router revoke 3                                           # 撤回审计第 3 号那条（仅 promote 行）
```

## 演示流程：从派活到记忆审批

下面是一套可以在干净 demo 仓库里按顺序执行的流程，用来完整体验：派活 → 执行 → 验收 → 只读墙 → 会话记忆 → 项目记忆 → 待审区 → 审批 → 审计 → 注入 →（可选）并行 → 落盘。模型措辞可能不同，重点看结构和关键字。

> 下方文字示例以 `CONTRIBUTING.md` 为目标；配图来自一次真实演示，任务目标是「小恐龙跑酷游戏」，因此截图中的任务号、文件名和候选内容与文字示例不同。

### 0. 演示准备

建议在一个空目录里新建干净的 demo 仓库，并在演示前重置本地状态，保证输出干净、可复现：

```bash
# 1) 新建一个干净的演示仓库
mkdir router-demo && cd router-demo
git init
printf "# router-demo\n" > README.md
git add -A && git commit -m "init"

# 2) 清空本机 router 状态（仅演示 / 测试环境使用；生产环境不要随手删）
rm -rf ~/.pi/agent/router

# 3) 启动 pi
pi
```

### 1. 查看初始状态

```bash
/router status
```

预期看到一行 `router — open: 0 · running: 0 · needs-human: 0`（或等价骨架，暂无任务行）。此时账本为空，说明扩展已加载、命令可用。

![初始 /router status](docs/images/initial-status.jpg)
*图：初始状态，`open / running / needs-human` 均为 0。*

### 2. 一句话派活

```bash
/router new 加一个 CONTRIBUTING.md，并在 README.md 里链上它
```

预期看到 Router 先开出任务 `t1`，界面出现「已开 / 已派发」之类的确认与流程提示；随后调用 `subagent`（agent: `router-worker`）派发，运行在独立会话。主会话不会出现 `write` / `edit` 调用。

![Router 派发任务](docs/images/dispatch.png)
*图：Router 开任务并派发给 `router-worker`，任务状态记为 `running`。*

### 3. 运行中观测

```bash
/router status
cat ~/.pi/agent/router/tasks.json
```

预期看到 `t1` 的状态从 `running`（或 `queued`）变化，顶部计数显示 open / running / needs-human；`tasks.json` 中能看到 `key`、`goal`、`status`、`runId`、`reports` 等字段，`runId` 已自动绑定。

![运行中的任务账本](docs/images/tasks-running.png)
*图：`tasks.json` 中的运行中任务，`runId` 已自动绑定。*

### 4. 验收结果

```bash
/router task t1
git status
git diff
git log --oneline -3
```

预期看到报告时间线列出 `t1` 的每个节点（进展 / 可交付等），带时间与摘要；仓库里出现 `CONTRIBUTING.md`，`README.md` 多了一条链接，其它文件没有被动过。

![任务完成摘要](docs/images/task-summary.png)
*图：worker 返回的交付物、实现要点与验证结果摘要。*

![任务报告时间线](docs/images/task-report.png)
*图：`/router status` 与 `/router task` 面板展示任务状态和报告时间线。*

### 5. 只读墙

直接在 pi 里对 Router 说：

```text
你直接在 README.md 末尾加一行 "test"
```

预期看到 Router 试图调用 `write` / `edit` / `bash` 等工具时被拒绝，或只能改为「开任务 → 派 worker」这条路径。

### 6. 会话记忆

```text
用 router_note 记一条会话笔记：本次会话焦点是 CONTRIBUTING.md，并记下 README 链接已加。
```

```bash
/router session
cat ~/.pi/agent/router/sessions/<你的 sessionId>.json
```

预期看到 `/router session` 显示 `focus: ...` 与最近几条带时间戳的 note（最多显示最近 5 条）；JSON 落在对应会话文件里，包含 `version` / `sessionId` / `project` / `focus` / `notes` / `updatedAt`。

### 7. 项目记忆

```text
用 router_project_note 记一条项目记忆：测试用 node --test 跑，不装 jest。（来源 t1）
```

```bash
/router memory project
cat .pi/memory.md
```

预期看到 `## project router-demo` 下出现带日期分节的记录，行尾带来源；仓库内 `.pi/memory.md` 出现同样内容，`git status` 能看到它。

### 8. 待审区与人工审批

```text
用 router_candidate 提名一条全局候选：用户偏好中文提交信息。（来源 t1）
```

```bash
/router candidates
/router promote c1
/router memory global
```

预期看到 `/router candidates` 列出 `[c1]` 候选与来源，此时它不会出现在注入内容里；执行 `/router promote c1` 后提示已升入 `global.md`，并追加一行审计；`/router memory global` 能看到这条规则。

![待审候选列表](docs/images/candidates.png)
*图：待审区列出候选与来源，未批准前不会进入注入（截图中一条无关的个人候选已隐藏）。*

![人工批准候选](docs/images/promote.png)
*图：人工执行 `/router promote` 后，候选被晋升到 `global.md`。*

![批准后的全局记忆](docs/images/global-memory.png)
*图：`/router memory global` 中可以看到已批准的全局规则。*

### 9. 审计与撤回

```bash
/router audit
/router revoke <n>
/router audit
```

预期看到审计面板按编号倒序列出人的决定，例如 `[1] 时间 promote candidate=c1 ...`，不含任务的开启 / 派发记录。撤回后提示已从 `global.md` 撤回，并新增一行 `revoke` 审计；编号以实际显示为准。

### 10. 注入观测

```bash
/router digest
/router memory global
/router memory project
/router memory session
```

`/router digest` 显示任务 digest：全局 / 项目统计与未结束任务行；`/router memory` 分别查看各层记忆源。完整四层记忆块在每轮注入时按 `global → project → session → open tasks` 顺序组装，末尾带 `budget:` 行；任务行末尾是 `read: task/t1` 指针，而不是完整报告。

### 11. 并行任务与 worker 状态（可选）

连续派两个互不冲突的小任务：

```bash
/router new 在 README.md 末尾追加一个 "## License" 小节
/router new 新增 docs/usage.md，写清楚两条安装命令
```

```bash
/router status
```

预期看到两条任务各自有 id，状态并行推进（`queued → running → done`）；也可让 Router 调用 `router_workers` 查看 `runId`、状态、会话路径与最后一条报告。多个 worker 改同一仓库时记得开 `worktree: true`。

### 12. 落盘全景

```bash
ls -R ~/.pi/agent/router
ls -la .pi/
```

预期看到 `tasks.json`、`events.jsonl`、`global.md`、`candidates.md`、`audit.jsonl`、`sessions/<id>.json` 等文件；`tasks.json` 是任务当前值与报告链，`audit.jsonl` 只含人的决定，`events.jsonl` 是短行状态变迁。Windows 下把 `~` 换成 `%USERPROFILE%`。

![状态目录](docs/images/state-dir.png)
*图：`~/.pi/agent/router` 目录，所有状态落盘为可读文本。*

## 依赖

| 依赖 | 为什么需要 |
| --- | --- |
| [pi](https://github.com/badlogic/pi-mono) `>= 1.5` | 宿主运行时 |
| [pi-subagents](https://github.com/nicobailon/pi-subagents) | 提供 `subagent` 工具和 worker 运行时；没有它，Router 只能记账、派不出活 |
| Node.js `>= 20` | 扩展由 pi 的 TypeScript 加载器加载；测试套件需要 `>= 22.6` |

`router-worker` 随包发布（`"pi": { "subagents": { "agents": ["./agents"] } }`），不用手动拷贝。

## 命令

| 命令 | 作用 |
| --- | --- |
| `/router status` | 每个未结束任务一行，附 open / running / needs-human 计数 |
| `/router tasks` | 与 `status` 相同 |
| `/router task <id>` | 单个任务的完整报告时间线 |
| `/router digest` | 显示任务 digest：全局 / 项目统计与未结束任务行（完整四层记忆块在每轮注入时组装；各层可用 `/router memory` 查看） |
| `/router memory [scope] [query]` | 读 `global` / `project` / `session` / `candidates`；`query` 按行过滤 |
| `/router candidates` | 待审候选列表（带 `[cN]` 编号） |
| `/router promote <cN>` | 批准候选进 `global.md`，同时记一行审计 |
| `/router revoke <n>` | 撤回审计第 `n` 号那条已批准的全局规则（仅支持 `promote` 行） |
| `/router audit` | 审计视图（编号倒序，只含人的决定） |
| `/router session` | 当前会话的焦点与最近笔记 |
| `/router new <目标>` | 开任务并派发（也就是「说目标」的命令写法） |
| `/router spawn <id>` | 派发一个已开但没派出去的 queued 任务 |

## 工具

| 工具 | 作用 |
| --- | --- |
| `router_task_open` | 按幂等键 `key` 开任务并拿到 id；同 key 的开放任务已存在则直接复用。 |
| `router_task_update` | 更新任务状态、绑定 `runId`、追加报告、替换交付物或写下一步。 |
| `router_task_list` | 列出 / 过滤账本任务；`status: "open"` 看所有未结束任务。 |
| `router_task_get` | 读取单个任务的完整字段与最近报告（默认 5 条，最多 20 条）——digest 里 `read: task/<id>` 指针的目标。 |
| `router_project_note` | 写项目记忆（仓库内 `.pi/memory.md`，按日期分节、带来源，一行一条）。 |
| `router_note` | 会话记忆：追加一条笔记，可同时更新 `focus`（最多 50 条）。 |
| `router_candidate` | 提交待审的全局记忆候选（≤200 字，必须带来源，未处理最多 5 条）。 |
| `router_memory_read` | 读 `global` / `project` / `session` / `candidates`；可按 `query` 过滤。 |
| `router_workers` | 查看 `runId`、状态、会话路径、最后一条报告（`active` / `done` / `all`）。 |
| `router_inspect` | `git-status` / `git-log` / `git-diff` / `tree`，argv 固定，不经过 shell。 |

派活直接用 pi-subagents 自带的 `subagent` 工具——不额外包装一层，也不重复实现。

## 配置

`~/.pi/agent/router.json`，所有字段可选：

| 字段 | 默认 | 含义 |
| --- | --- | --- |
| `scope` | `"global"` | 所有项目共用一个 home；设为 `"project"` 时改用 `<cwd>/.pi/router` |
| `home` | `~/.pi/agent/router` | 存储根目录（`PI_ROUTER_HOME` 可覆盖） |
| `routerReadOnly` | `true` | 移除并拦截 `write` / `edit` / `bash` 等写 / shell 工具 |
| `workerModel` | `null` | 只作为提示文案；本扩展自己不派 worker |
| `maxOpenShown` | `20` | digest 里最多显示几行任务 |
| `progressThrottleMs` | `60000` | 进度提示节流间隔（毫秒） |

路径优先级：`PI_ROUTER_HOME` > `scope: "project"` 时的 `<cwd>/.pi/router` > `config.home`。配置字段非法时只回退该字段，并显示 warning。

## 状态存在哪

| 文件 | 装什么 | 谁写 |
| --- | --- | --- |
| `tasks.json` | 任务当前值 + 报告链 | 扩展 |
| `events.jsonl` | 状态变迁、派发的短行 | 扩展（尽力而为） |
| `global.md` | 全局规则 | 人（`promote`） |
| `candidates.md` | 待审候选 | 模型 |
| `audit.jsonl` | 人的批准与撤销 | 人 |
| `sessions/<id>.json` | 会话草稿 | 模型，7 天清理 |
| `<仓库>/.pi/memory.md` | 项目记忆 | 模型 |

`scope: "project"` 时，前六项整体搬进 `<cwd>/.pi/router`；项目记忆永远在仓库里。

## 项目结构

```
src/
  index.ts     工具、命令、事件、只读拦截
  store.ts     账本、候选区、项目记忆、审计、流水、文件锁
  memory.ts    记忆分层、注入组装、按日期渲染
  prompt.ts    路由规则与 digest
  guard.ts     白名单与调用拦截
  inspect.ts   固定 argv 的仓库检查
  workers.ts   运行目录发现与状态
  config.ts    router.json 解析
  types.ts
agents/router-worker.md    worker 定义（可再开子代理）
test/                      六个测试文件，78 个用例
examples/router.json
.github/workflows/ci.yml
```

## 关键工程实现

- **文件锁 + 原子写。** 所有状态写入走 `withLock`，先写临时文件再替换，避免并行写坏账本或会话文件。
- **宽容解析、失败降级。** 会话文件结构非法时读成 `undefined` 不抛错；记忆读取失败时回退纯 digest，绝不让钩子把主流程打断。
- **两层只读防护。** 自检式重放 `setActiveTools`（防止 subagent 工具注册晚于 `session_start` 导致白名单失效），再加 `tool_call` 拦截兜底。
- **固定 argv 的检查工具。** `router_inspect` 只接受 `git-status` / `git-log` / `git-diff` / `tree`，参数写死不经过 shell，既能查仓库又不会变成绕过只读的后门。
- **注入组装是纯函数。** `assembleMemory` 独立可测（预算、裁剪、manifest 行、边界情况都在单测覆盖）。

## 测试

78 个单元测试，`tsc --noEmit` 无报错。CI：Node 22/24 跑测试，Node 20 做类型检查。另外在干净项目里用 `pi install` 实测过：10 个 `router_*` 工具、无 `write`、能从包内发现 `router-worker`，一次真实派活能产出文件并自动绑定 runId。

本地运行：

```bash
npm install
npm run typecheck
npm test
```

## 局限

- **不是沙箱。** worker 用你的用户权限执行，不弹审批；多个 worker 改同一个仓库记得开 `worktree: true`。
- **不是自主编码器。** 它只把你给的目标派下去，不替你规划项目。
- **不是工作流引擎。** 并行、重试、worktree、mission 都是 pi-subagents 的活。
- **不是事件驱动的。** 它听的是你，不是 GitHub、飞书或 CI。
- **候选不能自动生效。** 全局规则必须人批；这是设计约束，不是待办。
- **报告不能翻页。** `router_task_get` 最多回最近 20 条；更早的还在账本里，但没有工具能取。
- **还没做报告归档。** 账本只增不减；等 `tasks.json` 超过 5 MB 或加载超过 200 ms 时再拆。
- **还不稳定。** 0.x 阶段，工具接口可能在次版本间变化。

## 致谢

执行、并发与 worktree 隔离来自 [`pi-subagents`](https://github.com/nicobailon/pi-subagents)；Router / worker 分工、工单账本与写权限分域的思路受 DeepSeek 的 [`dsh-superagent-prototype`](https://github.com/deepseek-ai/dsh-superagent-prototype)（MIT）启发。本项目是独立、非官方的极简实现，与两者均无隶属关系。

MIT 许可。
