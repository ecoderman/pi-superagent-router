# pi-superagent-router（中文）

[English](README.md) · **中文**

![ci](https://github.com/ecoderman/pi-superagent-router/actions/workflows/ci.yml/badge.svg)
![license](https://img.shields.io/badge/license-MIT-blue.svg)

**给 [pi coding agent](https://github.com/badlogic/pi-mono) 写的一个极简 super-agent 扩展。**

> **0.5.0 · 记忆层重做。** 源码约 2.5k 行，无运行时依赖，无守护进程，无数据库。

## 问题背景

**问题：** 同一个会话聊上几轮，上下文很容易被工具输出撑满；同时开多个会话，你的注意力又盯不过来——通常能跟住的也就三到五个会话。真正限制并行的是注意力，不是模型。多写几条指令也没用：编排者自己的上下文才是瓶颈，而且每加一条指令，都在挤占任务本身的空间。

**做法：把「决定」和「执行」分开。** 只读的 Router 负责判断、派活、记账；每个 worker 在自己的会话里动手，只把摘要交回来。

**效果：** 主会话里始终只有一个负责派活的 Router，实际改动全部交给 worker 完成。

## 架构设计

### 实现形式

做成一个 **pi 扩展**：不做事件接入，不重写并发层，也不用再装一个 CLI 来当 worker。两条安装命令，装完即用——几乎零配置。

### 项目结构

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
test/                      六个文件，78 个用例
examples/router.json
.github/workflows/ci.yml
```

### Agent 层级

```
你
└── Router（主会话）      读 · 查 · 派活 · 记账          没有 write / edit / bash
    └── worker（独立会话） read · write · edit · bash · subagent
        └── 嵌套 worker    能力同上
```

- worker 看不到 Router 的对话；Router 也看不到 worker 的过程，只收到最终报告。
- 账本之所以可信，是因为 Router 只能通过扩展提供的 `router_*` 工具记账，手上没有 `edit` / `write`，改不了 `tasks.json` 文件本身。

### 设计原则

1. **Router 只管派活，不动手（只读）**——Router 手上没有写文件、跑命令的工具，所以它改不了任何东西。这样每个改动是谁做的、属于哪次任务，都查得到，不会出现「不知道谁动的」。（要是 Router 也能改文件，你就永远说不清一个改动是谁做的。）
2. **跨会话只传结论，不传过程**——worker 干完只交回一段摘要，Router 这边只留一行「详情见 `read: task/t1`」。原始日志、大段输出都留在 worker 那边，Router 的上下文不会被撑爆。细节是指针，不是正文。
3. **AI能改哪类记忆，看改错了会连累多大范围**——只影响当前会话或当前项目的记忆，让 AI 自己写；一旦是所有项目都要遵守的规则，必须人来批准。因为前者写错顶多毁一个项目，后者写错会悄悄改掉所有项目的行为。
4. **每轮塞进上下文的记忆有硬上限**——最多 4096 字符 / 60 行，放不下的旧内容直接剪掉，最后一行 `budget:` 写明剪了什么。上限是死规定，不会越聊越长。
5. **发出去就不等（不做等待）**——Router 派完任务立刻返回、接着干别的，worker 的报告会自己以消息送回来，不用反复去问「好了没」，也不 sleep、不轮询。

## 机制详解

### Agent 之间怎么交互：一次派发的完整走法

| 步骤 | 谁 | 发生什么 |
| --- | --- | --- |
| 1. 开任务 | Router | 一条任务包含五样东西：目标、边界、验收标准、交付物、失败之后怎么办。`key` 负责幂等：同一个目标重复提交，不会开出第二条任务。 |
| 2. 派发 | Router | 调用 pi-subagents 自带的 `subagent` 工具，派给 `router-worker`，跑在独立会话里，可选 worktree 隔离。 |
| 3. 绑定 | 扩展 | 运行编号（runId）会自动绑到任务上，之后每条记录都能对应到「到底是哪一次跑出来的」。 |
| 4. 执行 | worker | 读、写、改、跑命令，必要时还能再开子 worker。它看不到 Router 的对话。 |
| 5. 报告 | worker | 每个节点一条报告：进展 / 受阻 / 可交付 / 失败 / 丢弃，带原因码，必要时附一个问题。 |
| 6. 记账 | Router | 更新账本、决定下一步；只有任务受阻或需要你拍板时，才会来打扰你。 |
| 7. 验收 | 你 | 用 `/router task t1` 看报告时间线，用 `/router audit` 看自己批准过什么。 |

两条规则防止它越跑越乱：**只有摘要跨边界**——一条任务在主会话里只占一行，细节留在 `read: task/t1` 后面；**不做等待**——派发立即返回，报告以消息形式到达，不轮询、不 sleep。

```
你      /router new 加一个 CONTRIBUTING.md，并在 README 里链上它
Router  t1 已开 · 已派发 · 边界：只动 CONTRIBUTING.md 和 README.md
        验收：链接能跳转，别的文件不碰
  ...
Router  t1 完成 · 2 个文件 · run 4c1e · 详情见 read: task/t1
```

### 权限：三道墙

| 墙 | 怎么保证 |
| --- | --- |
| Router 不能改代码 | `write` / `edit` / `apply*` 在工具层被拦截；`bash` / `powershell` / `cp` / `mv` / `rm` 同样。查仓库改用 `router_inspect`（`git-status` / `git-log` / `git-diff` / `tree`，argv 固定）。 |
| Router 不能给自己立规矩 | 它能写项目记忆和待审候选，但没有写 `global.md` 的工具，也没有 promote 命令。全局规则只能由人批准。 |
| worker 看不到对话 | 各自独立会话，只有报告跨过边界。 |

三道墙都由扩展强制执行，不靠提示词约定——提示词在长会话里一定会被破例，而且破了也没人知道。

### 记忆：四层 + 一个待审区

| 层 | 文件 | 谁能写 | 留多久 | 会注入吗 |
| --- | --- | --- | --- | --- |
| 全局 | `global.md`（home 下） | **人**（`/router promote`） | 永久 | 进，全部 |
| 项目 | `<仓库>/.pi/memory.md` | **模型**（`router_project_note`） | 跟着仓库走 | 进，按日期取最近的 |
| 会话 | `sessions/<id>.json` | 模型（`router_note`） | 7 天清理，最多 50 条 | 进 |
| 待审 | `candidates.md`（home 下） | **模型**（`router_candidate`） | 直到人处理，最多 5 条 | **只进计数** |

**分层的依据是「错了影响多大」，不是「听起来多重要」**：项目内写错只毁一个项目，所以让 AI 自己写；跨项目的规则写错会悄悄改掉所有项目的行为，所以必须人批。

**项目记忆跟着仓库走**：写在 `<仓库>/.pi/memory.md`，按日期分节、每行带来源，所以 `git diff` 就是审计记录，review、回滚、换机器都成立。

```markdown
## 2026-11-25
- 测试用 node --test 跑，不装 jest。（来源 t4）
- 锁文件在 tasks.lock，别和第二把锁混用。（来源 t2）
```

注入时**从最新一节往前取**，装进项目层的 1200 字符预算；装不下的早期小节整节省略，并标注 `…(N older sections omitted)`。

### 待审区：AI 提名，人批准

`candidates.md` 里只放「换个项目也成立、且关于用户」的判断，一行一条，必须带来源：

```markdown
- [c1] 用户偏好中文提交信息。（来源 t4 / 2026-11-25）
- [c2] 用户看结论先于过程。（来源 t9 / 2026-11-26） · 已升 2026-11-27
```

规则只有四条：正文 ≤200 字、必须带来源、未处理最多 5 条、**待审正文永不进注入**——没被批准的判断不该影响模型的行为，只有条数会计入 `budget:` 行。

### 审计：只记人做的决定

`audit.jsonl` 不是操作日志，而是一本**签名簿**：只记录「谁在什么时候把什么权力交给了 AI」。

| kind | 什么时候出现 |
| --- | --- |
| `promote` | 你批准一条候选，它进了 `global.md` |
| `revoke` | 你撤回一条全局规则 |
| `grant` | 你调整了 AI 的权限（比如允许它写项目记忆） |
| `migrate` | 一次性迁移旧记忆 |

```jsonl
{"n":1,"at":"2026-11-25T10:02:11Z","kind":"promote","target":"global","candidate":"c1","source":"t4 / 2026-11-25","text":"用户偏好中文提交信息。"}
```

`n` 是自增编号，`/router revoke <n>` 用它定位。任务的开启、派发、状态变更**不写审计**——这些事实在 `tasks.json` 和 git 里都有，混进来只会把真正重要的几行淹掉。

### 工作流水：只记形状，不当真相源

`events.jsonl` 记录「什么时候、哪条任务、从什么状态变成什么状态」，一行约 100 字，不存报告正文：

```jsonl
{"at":"09:08:45","kind":"open","taskId":"t1","project":"router-demo","session":"01a2…"}
{"at":"09:08:47","kind":"dispatch","taskId":"t1","runId":"f4c10a5c"}
{"at":"09:08:47","kind":"status","taskId":"t1","from":"queued","to":"running"}
{"at":"09:14:58","kind":"status","taskId":"t1","from":"running","to":"done"}
```

它存在的理由只有一个：`tasks.json` 只保留当前值，算不出「一次任务跑了多久、并行峰值多少、有多少时间花在等人」——而这几项数字正是「限制并行的是注意力」的唯一证据。写入失败不会影响任务本身；读取时一律以 `tasks.json` 为准。

### 记忆注入：每一轮都有上界

每轮开始前都会从磁盘重新组装一次（不是从对话历史里累积，所以是一份有界快照）：

| 层 | 预算（字符） | 装什么 |
| --- | --- | --- |
| `global` | 800 | 跨项目原则（8–12 条） |
| `project` | 1,200 | 本项目按日期取最近几节 |
| `session` | 600 | 本次会话的焦点与笔记 |
| `tasks` | 1,400 | 本项目未结束任务，每条一行 |
| **合计** | **4,096 字符 / 60 行** | 含末尾清单行 |

超限时**从最后一层往前整层丢弃**——先丢任务，再丢会话，再丢项目，`global` 一定保住——然后才对还留下的那一层做截断。每一次裁剪都看得见：

```
## session
…(truncated 120 chars)
## open tasks
t1 [done] snake-html-game — … · read: task/t1
…
budget: global 320/800 · project 900/1200 · session 480/600 · tasks 0/1400 · candidates 2 pending
```

两道闸防止窗口被吃满：**先摘要化**——一条任务只占一行（key 40 / 目标 80 / 最近报告 60 / 下一步 60 字符），细节全部留在指针后面；**再封顶**——就是上面那张预算表。这个上限管的是注入的记忆块，不是整份输入；对话历史由宿主负责压缩，本扩展不再重复做一遍。

## 快速开始

```bash
pi install npm:pi-subagents
pi install git:github.com/ecoderman/pi-superagent-router
```

```bash
cd 你的项目 && pi
```

```
> 把 src/store.ts 的锁收尾理一遍，顺手把漏释放的地方修掉，测试要保持通过
Router  t1 已开 · 已派发 · 边界：src/store.ts
        验收：锁一定会释放，现有测试保持绿色
  ...
Router  t1 完成 · 1 个文件 · run 4c1e · 详情见 read: task/t1
```

```
试一试快捷命令：
/router status                                             # 显示未结束任务的状态
/router task t1                                            # 显示它做了什么，以及为什么
/router candidates                                         # 显示待审的全局记忆候选
/router promote c1                                         # 批准 c1 进 global.md
/router audit                                              # 我批准过什么
/router revoke 3                                           # 撤回审计第 3 号那条
```

## 依赖

| 依赖 | 为什么需要 |
| --- | --- |
| [pi](https://github.com/badlogic/pi-mono) `>= 1.5` | 宿主运行时 |
| [pi-subagents](https://github.com/nicobailon/pi-subagents) | 提供 `subagent` 工具和 worker 运行时；没有它，Router 只能记账、派不出活 |
| Node.js `>= 20` | 扩展由 pi 的 TypeScript 加载器加载；测试套件需要 `>= 22.6` |

`router-worker` 随包发布（`"pi": { "subagents": { "agents": ["./agents"] } }`），不用手动拷贝。

## 工具

| 工具 | 作用 |
| --- | --- |
| `router_task_open` / `_update` / `_list` / `_get` | 账本：按 key 幂等、reason 码、按需取详情 |
| `router_project_note` | 写项目记忆（存在仓库内，按日期分节，带来源） |
| `router_note` | 会话记忆：更新焦点 + 追加短笔记 |
| `router_candidate` | 提交待审的全局记忆候选（≤200 字，必须带来源） |
| `router_memory_read` | 读 `global` / `project` / `session` / `candidates` |
| `router_workers` | 查看 runId、状态、会话路径、最后一条报告 |
| `router_inspect` | `git-status` / `git-log` / `git-diff` / `tree`，argv 固定 |

派活直接用 pi-subagents 自带的 `subagent` 工具——不额外包装一层，也不重复实现。

## 命令

| 命令 | 作用 |
| --- | --- |
| `/router status` | 每个未结束任务一行，附 open / running / needs-human 计数 |
| `/router tasks` | 与 `status` 相同 |
| `/router task <id>` | 单个任务的完整报告时间线 |
| `/router digest` | 本轮实际注入系统提示的那一段——模型真正看到的 |
| `/router memory [scope] [query]` | 读 `global` / `project` / `session` / `candidates`；`query` 按行过滤 |
| `/router candidates` | 待审候选列表（带 `[cN]` 编号） |
| `/router promote <cN>` | 批准候选进 `global.md`，同时记一行审计 |
| `/router revoke <n>` | 撤回审计第 `n` 号那条全局规则 |
| `/router audit` | 审计视图（编号倒序，只含人的决定） |
| `/router session` | 当前会话的焦点与最近笔记 |
| `/router new <目标>` | 开任务并派发（也就是"说目标"的命令写法） |
| `/router spawn <id>` | 派发一个已开但没派出去的 queued 任务 |

## 配置

`~/.pi/agent/router.json`，全部可选：

| 字段 | 默认 | 含义 |
| --- | --- | --- |
| `scope` | `"global"` | 所有项目共用一个 home；设为 `project` 时改用 `<cwd>/.pi/router` |
| `home` | `~/.pi/agent/router` | 存储根目录（`PI_ROUTER_HOME` 可覆盖） |
| `routerReadOnly` | `true` | 移除并拦截 `write` / `edit` / `bash` |
| `workerModel` | `null` | 只作为提示文案；本扩展自己不派 worker |
| `maxOpenShown` | `20` | digest 里显示几行任务 |

## 状态存在哪

| 文件 | 装什么 | 谁写 |
| --- | --- | --- |
| `tasks.json` | 任务当前值 + 报告链 | 扩展 |
| `events.jsonl` | 状态变迁、派发的短行 | 扩展（尽力而为） |
| `global.md` | 全局规则 | 人（promote） |
| `candidates.md` | 待审候选 | 模型 |
| `audit.jsonl` | 人的批准与撤销 | 人 |
| `sessions/<id>.json` | 会话草稿 | 模型，7 天清理 |
| `<仓库>/.pi/memory.md` | 项目记忆 | 模型 |

`scope: "project"` 时，前六项整体搬进 `<cwd>/.pi/router`；项目记忆永远在仓库里。

## 局限

- **不是沙箱。** worker 用你的用户权限执行，不弹审批；多个 worker 改同一个仓库记得开 `worktree: true`。
- **不是自主编码器。** 它只把你给的目标派下去，不替你规划项目。
- **不是工作流引擎。** 并行、重试、worktree、mission 都是 pi-subagents 的活。
- **不是事件驱动的。** 它听的是你，不是 GitHub、飞书或 CI。
- **候选不能自动生效。** 全局规则必须人批；这是设计约束，不是待办。
- **报告不能翻页。** 详情最多回最近 20 条；更早的还在账本里，但没有工具能取。
- **还没做报告归档。** 账本只增不减；等 `tasks.json` 超过 5 MB 或加载超过 200 ms 时再拆。
- **还不稳定。** 0.x 阶段，工具接口可能在次版本间变化。

## 测试

78 个单元测试，`tsc --noEmit` 无报错。CI：Node 22/24 跑测试，Node 20 做类型检查。另外在干净项目里用 `pi install` 实测过：10 个 `router_*` 工具、无 `write`、能从包内发现 `router-worker`，一次真实派活能产出文件并自动绑定 runId。

## 致谢

执行、并发与 worktree 隔离来自 [`pi-subagents`](https://github.com/nicobailon/pi-subagents)；Router / worker 分工、工单账本与写权限分域的思路受 DeepSeek 的 [`dsh-superagent-prototype`](https://github.com/deepseek-ai/dsh-superagent-prototype)（MIT）启发。本项目是独立、非官方的极简实现，与两者均无隶属关系。MIT 许可。
