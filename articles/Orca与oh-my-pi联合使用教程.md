# Orca + oh-my-pi 联合使用教程：一句话需求 → 交付

本文讲一套可落地的组合：**Orca ADE 管隔离、并行和交付，oh-my-pi（`omp`）管分层模型调度**。目标是让一句需求触发“架构、验证物、回归、计划、任务卡”交给强模型，“照单执行的小改动和回归跑”交给弱模型，人只在关键节点拍板。

文中版本与配置依据本机实测：Orca `1.4.312`、oh-my-pi `omp/19.7.0`，Windows x64。资料截至 2026 年 12 月。Orca 官方文档在 `https://orca.dev/docs`，oh-my-pi 文档在 `https://omp.sh/docs`，源码在 `https://github.com/can1357/oh-my-pi`。

> 先说边界：这套组合能显著缩短“从一句话到可审交付”的往返次数，但它不是无人驾驶。放手尺度默认为 Yolo，**worktree 只是隔离目录，不是安全沙箱**；涉及凭据、生产环境、不可逆操作的步骤，仍然要人确认。

---

## 1. 结论速览

| 问题 | 结论 |
|---|---|
| 两者各管什么 | Orca 管**每个任务一个隔离 worktree、并行窗口、差异审查、提交/PR**；omp 管**任务内按角色把子步骤分给强模型或弱模型** |
| 怎么做到“一句话交付” | 在 Orca 里用 `omp --model codexzh/gpt-6.2-sol:high` 启动强模型会话；omp 的 Prewalk + 子代理把“规划/评审”留在强模型，“批量执行/回归”切给 `@smol` |
| 强模型放哪 | `default` / `slow` / `plan` 角色 → `gpt-6.2-sol`；如已在 `models.yml` 注册，`gpt-6.2-astra` 可做影子评审（`advisor` 角色）；用于架构、起草验证物、回归判据、开发计划、任务卡 |
| 弱模型放哪 | `smol` 角色 → `gpt-6-luna` 或 `glm-5.3-flash`；用于按任务卡做机械改动、跑回归、收集日志 |
| Orca 里怎么指定模型 | OMP 在工作区里**必须用 `provider/id` 精确写法**（`--model codexzh/gpt-6.2-sol`）；`@deep` 这类角色只在 omp 自己的启动行生效 |
| 并行在哪 | 多个 Orca worktree，每个跑一个 omp 会话；会话内再由 omp 用 `task`/`sonic`/`scout` 并行派发子代理 |
| 最小可复制样板 | 第 4 节的 `models.yml` + `config.yml`；第 6 节的“一句话”提示词模板 |
| 本机现状要补什么 | omp 当前只登录了 Ollama 一组模型，**需要先按第 4 节配好 `codexzh` / `glm` 两个 provider**，教程里的强弱模型才存在 |

---

## 2. 为什么是这两个，而不是二选一

| 能力 | Orca 的强项 | omp 的强项 |
|---|---|---|
| 隔离 | 每个任务一个 `git worktree`，独立分支、目录、终端、浏览器 | 单会话内子代理共享工作目录 |
| 并行 | 多 worktree 同时跑多个智能体，差异并排比较 | 一个主会话派生多个子代理，各自独立上下文 |
| 模型分层 | 每个 worktree 起步时可指定模型/角色 | **角色（role）+ Prewalk + 子代理类型**分层调度 |
| 审查交付 | 行级批注、Annotate AI Diff、提交/推送/PR | 子代理可限制为只读 `reviewer`/`scout` |

一句话概括：**Orca 把“任务”拆开并行，omp 把“一个任务内部”继续拆开分层**。两者叠加，才同时具备“并行试错”和“贵模型想、便宜模型做”。

需要补充的一点：Orca 对 Pi 和 OMP 是预配置智能体，官方标注为 Auto-setup、hooks、status、结构化聊天（structured chat），后台辅助进程会作为子行显示。这意味着你在 Orca 里选 OMP 就能拿到状态灯和聊天界面，不需要自己写集成。

---

## 3. 分层心智模型：哪些活给谁

先建立一张分工表，后面所有配置都是围绕它展开的。

| 工作类型 | 交给 | omp 对应角色/子代理 | 说明 |
|---|---|---|---|
| 读需求、定架构边界 | 强模型 | `@slow` / `@plan` | 只读探索可用 `scout`，但架构判断留主模型 |
| 起草验证物（测试、验收脚本、金样数据） | 强模型 | `@slow` 主会话 | 验证物定义“什么算对”，必须高准确率 |
| 制定回归判据、CI 检查清单 | 强模型 | `@slow` 主会话 | 输出断言，而非“应该没问题” |
| 拆开发计划、写任务卡 | 强模型 | `@slow` 主会话（可选委派自定义 `architect`） | 任务卡要含文件范围、验收命令 |
| 任务卡内的机械改动 | 弱模型 | `sonic` / `task`（`@smol`） | 逐文件小改、格式化、脚手架 |
| 跑回归、收集失败输出 | 弱模型 | `sonic` / `scout` | 执行 + 汇总，不做判断 |
| 代码评审 | 强模型 | `reviewer`（`@slow`） | 评审不能和被评审共用上下文 |
| 安全评审 | 强模型 | `security-reviewer` | 专注漏洞发现 |

关键约束只有一条：**判断类工作（读、定、评、卡数量）不上弱模型；执行类工作（改、跑、收集）不占用强模型的主循环**。违反它就会出现“弱模型自作主张改错，或强模型把时间花在重复抄文件上”。

---

## 4. 一次性配置：让强/弱模型真实存在

### 4.1 先确认 omp 现状

```powershell
omp --version
omp models
```

本机 `omp models` 只列出 Ollama 一组模型，没有 `glm-5.3-flash` 也没有 `gpt-6-luna`。所以第一步是把已有订阅的端点接进 omp，否则后面的角色指向的都是空名。

### 4.2 provider 配置写入 `models.yml`

omp 的 provider/模型元数据放在 `%USERPROFILE%\.omp\agent\models.yml`（旧版本是 `models.json`，会迁移）。API Key 用**环境变量名**，不写明文：

```yaml
providers:
  codexzh:
    api: openai-responses
    baseUrl: https://api.codexzh.com/v1
    apiKey: CODEXZH_API_KEY
    models:
      - id: gpt-6.2-sol
        name: GPT-6.2 Sol
        reasoning: true
        contextWindow: 272000
        maxTokens: 128000
      - id: gpt-6-luna
        name: GPT-6 Luna
        reasoning: true
        contextWindow: 272000
        maxTokens: 128000
  glm:
    type: openrouter
    baseUrl: https://open.bigmodel.cn/api/paas/v4
    apiKey: ZAI_API_KEY
    models:
      - id: glm-5.3-flash
        name: GLM Flash
        reasoning: true
        contextWindow: 200000
        maxTokens: 65536
```

要点：

- `api` 决定协议：`openai-responses` 与 `openai-completions` 的鉴权头不同，端点给错会直接连不上。
- 自定义 provider 名会按名字推断“引擎类型”来决定思考开关的发送方式；`glm` 走兼容网关时显式写 `type: openrouter` 只影响思考参数的形状。若你的 GLM 走官方 OpenAI 兼容端点且思考参数报错，把 `type` 去掉让它自动探测，或参考官方 `docs/models.md` 的 `compat.thinkingFormat`。
- 先在 PowerShell 设好密钥环境变量，再验证：

```powershell
$env:CODEXZH_API_KEY = "<你的 codexzh key>"
$env:ZAI_API_KEY     = "<你的 GLM key>"
omp models
```

`omp models` 的表格里应出现 `codexzh (2)` 与 `glm (1)`，且 `gpt-6.2-sol` 的思考档位显示 `low,medium,high,xhigh,max`。这一步在本机隔离目录实测通过；只做配置解析验证，**未向真实端点发请求**。

> 安全：密钥只放环境变量或 omp 的加密凭据存储（`omp secrets` / `/login`），不要写进 `models.yml` 明文，也不要把 `~/.omp/agent/` 整体发给别人。

### 4.3 角色映射写入 `config.yml`

角色决定“什么用途用哪个模型”。写进 `%USERPROFILE%\.omp\agent\config.yml`：

```yaml
modelRoles:
  default: codexzh/gpt-6.2-sol:high
  slow: codexzh/gpt-6.2-sol:xhigh
  plan: codexzh/gpt-6.2-sol:high
  task: "@default"
  smol: glm/glm-5.3-flash
prewalk:
  enabled: true
  from: "@slow"
  into: "@smol"
task:
  eager: always
```

各键含义：

| 键 | 作用 | 为什么要这样设 |
|---|---|---|
| `default` | 普通回合、主循环 | 用 `gpt-6.2-sol:high` 保证判断质量 |
| `slow` | 深度推理与评审 | 架构、验证物、任务卡用 `xhigh` |
| `plan` | Plan 模式专用 | 规划阶段同样走强模型 |
| `smol` | 轻量/低成本工作，Prewalk 默认交接目标 | 指向便宜的 `glm-5.3-flash`（或 `codexzh/gpt-6-luna`） |
| `task` | 通用子代理的默认模型 | `@default` 继承主模型 |
| `prewalk.enabled/from/into` | 每个新会话默认开启“强模型规划+首改，弱模型接着做” | 就是用弱模型干小任务的杠杆 |
| `task.eager: always` | 让主模型更主动把工作拆给子代理 | 否则模型经常“自己全做”，分层失效 |

验证：

```powershell
omp config get modelRoles --json
omp config get prewalk.enabled
omp render-system
```

`config get modelRoles --json` 回显完整角色表；`config get prewalk.enabled` 回 `true`；`render-system` 输出的 `# Delegation` 段应出现 “MUST fan work to `task`”，最后一行 `Model:` 应是 `codexzh/gpt-6.2-sol`。本机隔离目录均已验证。`omp config get` 只接受单个键，`prewalk` 这类分组要写成 `prewalk.enabled`、`prewalk.from` 等具体键。

注意 `smol` 只想用 `gpt-6-luna` 时把它改成 `codexzh/gpt-6-luna` 即可；想让弱模型同时具备较长上下文，选 `glm-5.3-flash`（200K）。

### 4.4 在 Orca 里确认 omp 已被识别

打开 Orca → **Settings → Agents**，确认 **OMP** 一行显示“已安装”。如果 `omp` 不在 `PATH`，在该行展开把可执行文件完整路径填进 **Command**：

```
C:\Users\floyd\AppData\Local\omp\omp.exe
```

OMP 的“自动 setup”会往你的 `~/.pi/agent/extensions` 或 `~/.omp` 注入状态钩子；这是 Orca 管理的内容，不要手工删。想强制让 Orca 在 OMP 上放开确认，可在该行默认参数里加 `--yolo`（Orca 对 OMP 默认会预填等价参数）。

### 4.5 把配置注册为可复用预设

在 omp 会话里把当前角色保存为预设，方便在 Orca 里按会话切换：

```
/modelpreset save layered
```

以后单次启动可以 `omp --preset layered`。同一个 `~/.omp/agent/config.yml` 同时被命令行和 Orca 里的 OMP 读取，所以 Orca 的 OMP 会话只要指向这个 agent 目录就能用该预设。只想调角色时直接改 `modelRoles`，不必用预设。

---

## 5. 在 Orca 里启动 omp 的三种姿势

Orca 对 OMP 有结构化聊天支持，启动时用 **Settings → Agents** 里保存的 Command/Arguments；新会话会把你在 Orca 里选的模型写在 omp 启动行。下表的命令可以直接在 Orca 的 **Blank Terminal** 里手敲，或用 **Quick Commands** 固化：

| 姿势 | 启动命令 | 适用 |
|---|---|---|
| 强模型主会话（推荐默认） | `omp --model codexzh/gpt-6.2-sol:high` | 一句话需求、需要判断与拆卡 |
| 计划先行再实现 | `omp --model codexzh/gpt-6.2-sol`，会话内 `/plan` 或启动时 `--plan-yolo --plan-yolo-into glm/glm-5.3-flash` | 大改动，先出计划再执行 |
| 纯弱模型提速 | `omp --model glm/glm-5.3-flash --no-prewalk` | 已有明确任务卡，只要执行 |

三条硬规则（本机与 Orca 文档一致）：

1. **在 Orca 工作区里用 `provider/id` 精确选择模型。** OMP 的结构化聊天连接只接受目录里列出的精确 `provider/id`；`@slow` 这类角色解析发生在 OMP 自己的启动行。写 `--model @slow` 到 Orca 聊天模型选择框会得到 `Unknown ACP model`。
2. **重启 Orca 后，OMP 会话要用角色才依赖 OMP ≥ 18.1.9。** 用精确 `provider/id` 的会话不受影响；以角色启动的会话在重启后由 Orca 调 OMP 自己的 `/model` 重新应用，旧版本会报 “Update OMP to 18.1.9 or later”。本机 `19.7.0` 满足。
3. **一个 worktree 一个主会话。** 不要在同一目录里再开第二个 omp 抢文件；要并行就在 Orca 里再开 worktree。

### 5.1 子代理类型速查（omp 内置 + 自定义）

| Agent | 默认模型角色 | 工具 | 用来做 |
|---|---|---|---|
| `task` | `@task`（=默认） | 全量 | 通用多步工作 |
| `sonic` | `@smol` | 全量 | 机械、数据收集，几乎不用推理 |
| `scout` | `@smol` | 只读 | 快速摸清代码库，返回压缩摘要 |
| `reviewer` | `@slow` | 只读+shell+LSP | 质量/安全评审 |
| `security-reviewer` | 会话模型 | 只读+LSP | 证据驱动的漏洞发现 |

想让架构类工作也显式走强模型、且不出实现代码，就加一个自定义只读 agent（`%USERPROFILE%\.omp\agent\agents\architect.md`）：

```markdown
---
name: architect
description: 只读架构师。给出方案、任务卡与验收标准，不写实现代码。
tools:
  - read
  - grep
  - glob
  - ast_grep
  - find
model:
  - "@slow"
---
你是架构师。输出方案、任务卡（每张含 id、标题、负责的 agent、验收命令）。禁止修改任何文件。
```

自定义 agent 文件放在目录里即会被发现，不会被内置同名 agent 覆盖，也不需要重启；`omp render-system` 本身不列出子代理清单，验证方式是在会话里让主模型先 `task` 一个 `architect` 做小切片，然后按它对任务卡字段的实际遵守程度调整 `description` 与正文。不必一开始就写输出 schema，先让计划可读即可；需要结构化任务卡时再加 `output` 字段约束。

---

## 6. “一句话交付”的主流程

### 6.1 一句话进入

在 Orca 建一个 worktree，启动强模型主会话，只发一句需求，例如：

```text
把订单模块的库存扣减改成幂等：重复提交同一订单只扣一次，并补一个能稳定复现并发重复扣减的测试。
```

不要手动补“先计划、再写测试、再改”。下面三件事由 omp 自动完成：

1. 主模型（`@slow`）探索代码、给出架构判断、写 todo。
2. Prewalk 在**第一次编辑**时把会话切到 `smol`（弱模型），后续按 todo 批量实现。
3. `task.eager: always` 让主循环把可拆的切片派给 `task`/`sonic` 子代理并行做。

### 6.2 把“验证物”钉死

一句话交付是否可靠，取决于验证物是否在弱模型动手前就定好。在提示词里用最短的话把它变成强模型的职责：

```text
要求：
1. 先用强模型写一个能稳定复现重复扣减的测试，并说明它的失败断言，这一步不要交给低推理模型。
2. 再实现修复，机械改动可以交给弱模型，但每张任务卡必须附验收命令。
3. 最后跑测试与回归，把命令和真实输出贴出来，不要只说“通过”。
```

Prewalk 的交接恰好发生在这两步之间：强模型写完测试（第一次编辑）后，剩余实现交给弱模型。

### 6.3 计划先行（大改动）

大改动建议先让 omp 进 Plan 模式，只读产出计划，人批准后再执行：

```text
/plan
```

或在会话外直接进入“出计划→切执行模型”的流程，不中途停下等人：

```powershell
omp --model codexzh/gpt-6.2-sol --plan-yolo --plan-yolo-into glm/glm-5.3-flash
```

`--plan-yolo` 用 `plan` 角色读代码并出计划，自动批准后切到执行目标（默认 `smol`）实现；`--plan-yolo-into` 单独使用没有效果，必须与 `--plan-yolo` 同时给出。这等价于“强模型只负责想，弱模型负责做”。计划需要人看时不要用 `--plan-yolo`，用 `/plan` 然后手动放行。

---

## 7. 强模型与小模型的交接契约

分层能不能稳定，取决于交接是否只有一种口径。建议每个项目维护一份固定格式的**任务卡清单**，由强模型产出，弱模型只消费。

### 7.1 任务卡格式

```
[卡号] 标题
范围：允许修改的文件（通配）
动作：一句话描述要做什么
禁止：不允许触碰的文件/目录/接口
验收：必须跑通的确切命令，以及期望输出片段
归属：sonic（机械）| task（多步）
```

强模型一次只交一批卡；弱模型每完成一张，由其所属子代理回报原样命令输出。任何一张卡“验收命令失败”，子代理不做猜测性修复，回报失败并停，交回主模型（`@slow`）重新判断。这条规则就是“弱模型接不住时自动上抛”。

### 7.2 哪些活绝不能下沉

| 不该给弱模型 | 原因 |
|---|---|
| 并发/幂等/状态机逻辑判断 | 需要读多处上下文并对齐语义 |
| 决定测试“对还是错” | 弱模型容易把失败解释成预期 |
| 改公共接口签名、协议字段 | 影响面跨模块，错一处全链路返工 |
| 安全相关修复 | 需要证据链和威胁模型 |

机械且可验收的才下沉：改名、格式化、按模板补脚手架、批量替换已知模式、跑命令收日志。

### 7.3 小模型的批量改写要“全有或全无”

让弱模型对一批文件执行同一类改写（例如批量替换某个 API 名）时，最怕它改到一半失败留下半成品。可行的护栏是：给每张卡一个**隔离的候选索引**，在卡内文件相对“上一张成功卡”的检查点真的发生变化时，才把这张卡并入真实索引。

```powershell
$repo = (Resolve-Path .).Path
$idx  = Join-Path $repo '.git/cardIdx'

# 准备工作：提交一次基线，清掉子代理可能留下的暂存
git add -A
git commit -m "baseline" --allow-empty | Out-Null
Set-Location (git rev-parse --show-toplevel)   # 统一从仓库根出发

$base = git rev-parse 'HEAD^{tree}'     # 检查点：上一张成功卡对应的树
function Get-CardState([string[]]$files, [string]$parent) {
    Remove-Item $idx -Force -ErrorAction SilentlyContinue
    $saved = $env:GIT_INDEX_FILE
    $env:GIT_INDEX_FILE = $idx
    try {
        git read-tree $parent
        if ($LASTEXITCODE -ne 0) { return $null }
        git add -- $files
        $out = @(git write-tree)             # git 的输出是字符串数组，必须拼成一个
        if ($LASTEXITCODE -ne 0 -or $out.Count -ne 1) { return $null }
        return $out[0].Trim()
    } finally {
        $env:GIT_INDEX_FILE = $saved
    }
}

foreach ($card in @(@('a.txt'), @('b.txt'), @('c.txt'))) {
    $now = Get-CardState $card $base
    if (-not $now -or $now -eq $base) {
        Write-Host ("card {0} failed" -f ($card -join ','))   # 卡没生效
    } else {
        git update-index --add -- $card                       # 并入真实索引
        $base = $now
    }
}
# 最后 git diff --cached --name-only 应只包含成功卡的文件
```

三点必须写进任务卡模板，否则这套护栏会被绕过：

- **子代理不许自己 `git add`。** 骨架用 `git add -A` 提交基线来清场；若子代理先把卡内文件暂存了，候选索引里 `git add -- @files` 会变成空操作，卡被误判为失败（这里会报错而不是误通过，比较安全的方向）。
- **卡内文件必须是已跟踪文件，删除另有流程。** 新增和删除都先交给主模型（`@slow`）确认，再由基线提交或 `git update-index --add --remove` 显式处理；不要在候选循环里用 `--remove` 处理整张卡，那会把同卡的修改也一起丢掉。
- **每张卡仍要人工核对候选清单。** 弱模型顺手暂存无关文件可能让检查点“有变化”，所以成功卡并入后用 `git diff --cached --name-only` 对一遍；对不上就丢弃。

回环语义：失败卡的候选索引直接丢弃，真实索引不动；成功卡才通过 `update-index` 合并。这样“卡没生效”和“无关脏改动”不会混在一起进入交付。

注意 PowerShell 5.1 的三处坑：不支持 `||` 短路，要写成 `if ($LASTEXITCODE -ne 0)`；整段脚本存到 `.ps1` 时必须是 **UTF-8 with BOM**，否则中文被按 GBK 读成乱码或解析报错；`git read-tree ""` 会报 `Not a valid object name`，所以父树必须是一个真实树对象（`git rev-parse 'HEAD^{tree}'`），不能用空串代替。

任务卡清单本身也可以由脚本规范化生成，避免弱模型写格式写乱。把下面内容存成 `.ps1` 再执行；脚本里有中文，**必须存为 UTF-8 with BOM**，否则 Windows PowerShell 5.1 会按 GBK 读出乱码甚至解析报错：

```powershell
$lines = @('# 任务卡', '', '- [ ] [C1] 改名', '- [x] [C2] 已完成')
$path  = Join-Path (Resolve-Path .).Path 'tasks.md'
[IO.File]::WriteAllText($path, ($lines -join "`r`n") + "`r`n", (New-Object System.Text.UTF8Encoding $true))

# 校验：卡片数与编码
$cards = (Get-Content $path -Encoding UTF8 | Select-String '^- \[[ x]\] \[C\d+\]').Count
$bom   = ([IO.File]::ReadAllBytes($path))[0] -eq 239
"cards=$cards bom=$bom"   # 期望 cards=2 bom=True
```

---

## 8. 并行与组合：Orca 在管什么，omp 在管什么

### 8.1 Orca 层的并行

| Orca 手段 | 用法 | 什么时候用 |
|---|---|---|
| 多 worktree + 不同模型 | 同题开两个 worktree：一个 `gpt-6.2-sol`，一个 `glm-5.3-flash` 或多模型组合 | 不确定走哪种方案，赛马 |
| Worktree Jump Palette（`Ctrl+Shift+J`） | 在高负载时快速跳任务 | 同时跑 5 个以上 |
| Annotate AI Diff | 对弱模型改动行级批注，`Send to agent` 合并成一条带行号的修正提示 | 弱模型执行偏差 |
| Orchestration（实验性） | `orca orchestration worker-start --agent omp --model codexzh/gpt-6.2-sol:high` | 需要依赖、回执、协调者的结构化委派 |

一句话场景里最常用的是前两项。Orchestration 对“多张任务卡彼此依赖”有用，普通并行不需要上。

### 8.2 omp 层的并行

omp 会话内用 `task` 一次派多个互不依赖的切片（例如并行迁移三个包），或让 `scout` 并行摸三个子系统。它和 Orca worktree 并行的区别是：omp 子代理共享同一个工作目录，**只适合文件不重叠的切片**；文件会重叠时，回到 Orca 用 worktree 隔离。

这也解释了两者的边界：**目录级隔离用 Orca，任务内分工用 omp**。

### 8.3 一个组合范例

需求：给 `api`、`web`、`worker` 三个子仓统一升级日志库。

1. Orca：把三仓组成多仓项目，建一个任务文件夹，三个成员仓各一个 worktree。
2. 每个 worktree 启动 `omp --model codexzh/gpt-6.2-sol:high`。
3. 每个会话里一句话：“按 `AGENTS.md` 的日志规范升级到新库，先写升级前后对比测试”。强模型定方案、写测试，弱模型做机械替换。
4. 三个 worktree 各自审 diff；一致的批量问题用 Annotate 批量发回；最后分别提交、开 PR。

---

## 9. 回归测试怎么落到弱模型而不失真

“回归交给小模型”成立的前提是回归命令是**确定性的**，弱模型只负责执行和如实回传。

| 回归层级 | 谁跑 | 交付证据 |
|---|---|---|
| 单元测试 | `sonic` 子代理 | 命令 + 原始失败输出 |
| 集成/端到端 | `sonic` | 同上，附运行环境 |
| 静态检查/lint | `sonic` | 退出码 + 变更文件 |
| 人工 UI/验收 | 人 | 截图/录屏 + 结论 |

规则：

- 弱模型只能**回传**命令输出，不得把“测试挂了”改写成“测试通过”。
- 失败后不许弱模型猜着改；失败交回主模型重新判读。
- 每个任务卡的“验收”必须是可复制命令，不是形容词。

校验判据本身仍由强模型写：断言、期望值、失败态。弱模型只接手“跑一遍并把结果贴出来”。

---

## 10. Worktree、权限与安全边界

- **隔离 ≠ 安全**：worktree 隔离文件，不隔离网络和凭据。OMP 默认在 Orca 中放开确认，等于是本地全权限；敏感环境要么切 **Manual**，要么用一个不含生产密钥的 profile。
- **多账号/profile**：omp 支持 `--profile <name>` 与 `PI_CODING_AGENT_DIR` 隔离会话、设置和缓存。做“左手实验、右手交付”时，用单独 profile 跑实验，避免污染主配置。
- **密钥**：`models.yml` 用环境变量名；会话密钥用 `omp secrets`；不要把 `~/.omp/agent/`、`~/.pi/agent/models.json` 发出去。
- **归档前清理**：Orca 删除 worktree 会连分支一起删并二次确认；omp 会话记录在 `~/.omp/agent/sessions`，可按需清理。

---

## 11. 故障排查

| 现象 | 原因 | 处理 |
|---|---|---|
| OMP 聊天首条发送报 `Unknown ACP model: @slow` | 在 Orca 的模型选择里写了角色而非精确 id | 改成 `codexzh/gpt-6.2-sol` 或 `glm/glm-5.3-flash` |
| 重启 Orca 后 OMP 会话模型变了/报错 | OMP 版本过低无法回放角色 | 升级到 ≥ 18.1.9（本机 19.7.0 正常） |
| omp 一直用强模型不交给弱模型 | Prewalk 未触发（没有 todo 或没有编辑） | 确认 `prewalk.enabled: true`，任务里明确“先计划再改”；或用 `/prewalk` 手动武装 |
| 子代理根本不被调用 | 委派策略保守 | 设 `task.eager: always`；或在提示里明确“按切片并行委派” |
| `omp models` 里看不到强/弱模型 | provider 没配或 key 没设 | 回到第 4 节，检查 `models.yml` 与 `$env:` 变量 |
| 弱模型改造留下半成品 | 批量改写没有回滚护栏 | 采用 7.3 的 `write-tree` 检查点 |
| Orca 里 OMP 显示未安装 | 不在 `PATH` | **Settings → Agents → OMP → Command** 填完整路径 |

---

## 12. 最短落地清单

1. `omp models` 看到强/弱模型已存在（第 4 节）。
2. `config.yml` 配好 `default/slow/plan = gpt-6.2-sol`、`smol = glm-5.3-flash 或 gpt-6-luna`、`prewalk`、`task.eager`。
3. Orca 里 OMP 认作已安装；新建 worktree，用 `omp --model codexzh/gpt-6.2-sol:high` 起步。
4. 一句话需求 + “先写复现测试再改、机械改动交给弱模型、回归贴真实输出”。
5. 看 Prewalk 是否在首次编辑后切到 `smol`；看 `Alt+A` 的 Agent Hub 里子代理用的哪个模型。
6. 在 Orca Diff 里审查，批量偏差用 Annotate 发回，最后提交/PR。

这套组合的价值不在任何单点功能，而在于：**Orca 让“任务之间”并行、可审查；omp 让“任务之内”按能力分层**。把强模型花在判断上、弱模型花在重复劳动上，一句话才真正走到交付。
