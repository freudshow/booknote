# Orca ADE 使用教程：用 Git Worktree 并行调度多个编程智能体

Orca（Orca ADE，Agent Development Environment）是一款开源的桌面编程智能体工作台，由 Stably AI 开发。它把每个任务放进独立的 Git worktree，让 Claude Code、Codex、Cursor CLI、OpenCode 等智能体在各自的目录、分支、终端和浏览器里并行工作，再用内置的差异审查、批注、提交、推送和 PR 流程完成交付。本文依据 Orca 1.4 系列官方文档和 Windows 实机安装结果编写，覆盖安装配置、第一次多智能体会话、worktree 与 `orca.yaml`、权限与 Chat UI、代码审查、内置浏览器、CLI、自动化、多智能体编排、远程运行和故障排查，目标是读完就能在本机搭起一套可用的日常流程。

文中的资料与软件版本截至 2026 年 12 月。官方文档位于 `https://orca.dev/docs`，源码和发行包位于 `https://github.com/stablyai/orca`。

## 1. Orca ADE 是什么

### 1.1 定位与边界

Orca 解决的是“多个编程智能体同时改同一个仓库会互相踩文件”的问题。传统做法是在一个工作目录里反复切分支、暂存和回滚；Orca 的做法是每个任务创建一个真实的 `git worktree`，每个工作树有自己的分支、磁盘目录、终端、智能体会话和浏览器标签。不同智能体改的是不同目录，因此可以安全地并行，最后由人比较差异、挑出胜者并提交。

Orca 本身不是模型，也不是 Git 的替代品，更不是 Orca 提供的托管 VPS：

- 智能体仍然是 Claude Code、Codex、Cursor CLI 等外部 CLI，登录、计费和模型能力都由这些 CLI 及其提供商决定。
- Worktree 仍然是标准 Git 功能，可以在 Orca 终端里直接运行 `git status`、`git rebase`、`git cherry-pick`，也可以在外部终端里管理。
- 远程运行只连接你自己的机器或云账号，Orca 不卖托管主机。

Orca 支持 macOS 13.4 及以上、Windows x64/ARM64 和 Linux x64/ARM64，使用 MIT 许可证开源。基础桌面功能不需要登录 Orca 账号；Bots、技能分享、Artifacts 等云端能力才需要登录。

### 1.2 四个核心概念

| 概念 | 含义 | 实际例子 |
| --- | --- | --- |
| 项目 / 仓库（Project / Repo） | 在 Orca 里注册的一个 Git 仓库，或由多个仓库组成的项目组 | `D:\work\shop-web` |
| Base ref（基准引用） | 每个仓库的默认起点，新工作树默认从这里分支 | `origin/main` |
| Worktree（工作树 / 工作区） | 一个任务对应的独立目录、独立分支和独立界面布局 | 分支 `fix-login-race` |
| 智能体会话（Agent session / Chat） | 在工作树里运行的一个智能体终端或结构化聊天 | Claude Code、Codex |

工作树创建时还有自己的 **start-from ref**（界面里常见名称是 **Branch from** 或 **Start from**），它可以是仓库的 base ref、另一个本地分支、某个提交 SHA，或一条远端分支。理解 base ref 和 start-from ref 的区别，后面配置和排障会轻松很多。

### 1.3 四种运行方式

| 方式 | 文件与智能体在哪里运行 | 适合场景 |
| --- | --- | --- |
| 本地桌面（Local） | 当前电脑 | 日常开发、迭代快、代码就在本机 |
| SSH 目标（SSH target） | 通过 SSH 连接的远程 Linux、macOS 或 Windows 主机 | GPU 机器、开发机、常开服务器 |
| 远程 Orca 服务器（Remote Orca Server） | 另一台运行 Orca 桌面版或 `orca serve` 的电脑 | 笔记本合盖后智能体继续跑、手机接续、自动化 |
| 云虚拟机（Cloud VM，实验性） | 按工作区临时创建、由仓库配方定义的云沙箱或容器 | 每个任务都要干净隔离环境 |

这四种方式可以在同一台电脑上混用。多数人从本地模式开始即可。

### 1.4 一套完整工作流

官方把 Orca 的使用过程归纳为一条主线：

> 添加仓库 → 创建工作树 → 启动智能体 → 观察状态 → 审查差异 → 提交、推送、创建 PR。

后面所有章节都是对这条主线中某一步的展开。

## 2. 安装与首次配置

### 2.1 下载与平台选择

官方发行包统一在 GitHub Releases 发布，最新稳定版下载入口是 `https://github.com/stablyai/orca/releases/latest`。

| 平台 | 包 | 说明 |
| --- | --- | --- |
| macOS Apple Silicon | `orca-macos-arm64.dmg` | 要求 macOS 13.4 及以上，已签名和公证 |
| macOS Intel | `orca-macos-x64.dmg` | 同上 |
| Windows x64 | `orca-windows-setup.exe` | 普通 Intel/AMD 电脑使用 |
| Windows ARM64 | `orca-windows-setup-arm64.exe` | 骁龙等 ARM 设备使用，自动更新也留在 ARM64 通道 |
| Linux x64 / arm64 | `orca-linux.AppImage`、`orca-linux-arm64.AppImage` | 能自动更新，首次运行前需要 `chmod +x` |
| Linux x64 / arm64 | `.deb`、`.rpm` | 由系统包管理器管理，不自动更新 |

macOS 也可以用 Homebrew 安装，但必须写完整 cask 名：

```bash
brew install --cask stablyai/orca/orca
```

只写 `orca` 会装到 Plotly 的同名 cask。Homebrew 只跟踪稳定版，想装 RC 或 perf 预发布版本，需要从 GitHub Releases 直接下载，或在应用内用修饰键点击检查更新。

### 2.2 Windows 本机安装结果

本机已经安装 Orca 桌面版，关键路径如下：

| 内容 | 路径 |
| --- | --- |
| 桌面程序 | `C:\Users\floyd\AppData\Local\Programs\orca\Orca.exe` |
| 内置 CLI | `C:\Users\floyd\AppData\Local\Programs\orca\resources\bin\orca.exe` |
| 用户数据与运行状态 | `C:\Users\floyd\AppData\Roaming\orca\` |
| Agent 状态钩子脚本 | `C:\Users\floyd\.orca\agent-hooks\` |
| 日志目录 | `C:\Users\floyd\AppData\Roaming\Orca\logs\` |

本机实测的桌面程序版本是 `1.4.0`（ProductVersion `1.4.0.0`），内置 CLI `orca.exe --version` 报告 `1.4.308`。开始按钮和开始菜单里有 Orca 快捷方式，安装程序没有创建桌面快捷方式。

需要特别注意：安装完成后，内置 CLI 所在目录没有自动出现在本机 PowerShell 的 `PATH` 里，直接输入 `orca` 会找不到命令。两种处理方式见下一节。

`%APPDATA%\orca\` 目录里包含运行配置、认证令牌和端到端密钥等敏感数据。不要把整个目录发给别人，也不要在文章、Issue 或聊天里粘贴其中的 `orca-runtime.json`、密钥文件或 profile 数据库内容。

### 2.3 配置 Orca CLI

先打开 Orca 桌面程序，进入 **Settings → General → Orca CLI**，点击注册。Windows 上这一步会安装或登记 `orca` 命令；注册后重新打开一个 PowerShell 窗口再测试。

如果仍然提示找不到命令，可以直接用完整路径调用：

```powershell
& "$env:LOCALAPPDATA\Programs\orca\resources\bin\orca.exe" status --json
```

也可以把 CLI 目录加入当前用户的 `PATH`，以后就能直接写 `orca`：

```powershell
$orcaBin = "$env:LOCALAPPDATA\Programs\orca\resources\bin"
$userPath = [Environment]::GetEnvironmentVariable('Path', 'User')
if (($userPath -split ';') -notcontains $orcaBin) {
    [Environment]::SetEnvironmentVariable('Path', "$userPath;$orcaBin", 'User')
}
```

关闭并重新打开终端，然后验证：

```powershell
orca --version
orca status --json
```

`orca status --json` 应报告运行时已就绪且桌面应用在运行。该命令的输出可能包含本机运行信息，不适合原样公开发布。

Linux 上 CLI 命令名是 `orca-ide`，因为 GNOME 自带的屏幕阅读器已经占用 `/usr/bin/orca`。在 Orca 自己的终端里，`orca` 这个短名称仍然可用。

### 2.4 首次启动

第一次打开 Orca 时，应用会做三件事：

1. 请求访问用户主目录，用来发现和添加仓库。
2. 如果检测到 `~/.claude`、`~/.codex` 或 Ghostty 终端配置，询问是否导入。导入是可选操作，不导入也可以正常使用。
3. 进入空白起始页，等待添加第一个仓库。

安装智能体 CLI 是使用 Orca 的前置条件。先在普通终端里安装并登录至少一个智能体，例如 Claude Code 或 Codex，再回到 Orca 的 **Settings → Agents** 确认它出现在已安装列表中。如果 CLI 安装在非标准位置，可以在对应智能体那一行展开设置，把可执行文件的完整路径填进 **Command**。

### 2.5 更新策略

Orca 默认跟踪稳定版（stable）渠道。在 **Settings → General → Orca Updates** 中可以选择：

- **Check**：检查到新版本后只提示，不自动安装，这是已有安装的默认值。
- **Install**：自动下载、安装并重启。
- **Off**：停止后台检查，仍可手动检查（团队策略禁止时除外）。

**Update Delay** 可以让新版本发布后再等待 0、1、3、7、14 或 30 天才提示更新。想临时跳过等待，可在更新入口选择 **Skip Delay Once**。

应用内检查更新时，修饰键点击有额外渠道：

| 操作 | 效果 |
| --- | --- |
| `Shift` + 点击检查更新 | 包含最新 RC 预发布版 |
| `Ctrl` + 点击（macOS 为 `Cmd`） | 最新 `perf` 标签的性能预发布版 |
| `Option` + 点击（仅 macOS） | 选择通过兼容性检查的本地 macOS 构建 |

Linux 的 AppImage 可以原地自更新；`.deb` 和 `.rpm` 检测到新版本后会给出 **Copy command**，需要先退出 Orca，再在系统终端执行复制出来的安装命令。不要用裸 `orca` 去验证 Linux 上的 CLI。

## 3. 第一次多智能体会话：三个智能体并行改同一个问题

这一节按界面操作顺序走一遍官方推荐的“三智能体竞速”流程。准备一个可以随便做实验的 Git 仓库，例如带有测试的前端或后端项目。

### 3.1 添加仓库

1. 点击侧边栏的 **Add Repo**。
2. 选择本地的 Git 仓库目录。
3. Orca 读取 Git 状态，并把默认分支的远端引用作为该仓库的 **base ref**，通常是 `origin/main`。之后可以在仓库设置里修改。

添加成功后，仓库会以项目行出现在左侧边栏。

### 3.2 创建第一个工作树

1. 点击仓库名旁边的 **+**。
2. 输入任务名，例如 `fix-login-race`。留空时 Orca 会用海洋生物名字自动命名。
3. 在创建界面确认 **Branch from / Start from**。大多数情况下保持 base ref `origin/main` 即可；也可以选择本地分支、某个提交或远端分支。
4. 在启动器里选择预先设好的默认智能体，或者选择 **Blank Terminal** 先开一个空终端。
5. 提交创建。

Orca 会在后台运行 `git fetch` 和 `git worktree add`，对话框会立即关闭，不会卡住界面。新工作树先以进度行出现在侧边栏，创建完成后打开对应的智能体或终端。如果失败，标签内会显示错误原因和 **Retry**。

### 3.3 选择智能体

工作树打开后，可以在启动时选智能体，也可以在终端标签里通过 **agent combobox** 选择。官方文档中的示例是：

- `fix-login-race` → Claude Code
- `fix-login-race-2` → Codex
- `fix-login-race-3` → Cursor CLI

第一次运行某个智能体前，要确保它已完成登录。Orca 会以工作树目录作为当前工作目录启动智能体，并把订阅账号凭据转交给它；支持 Chat UI 的智能体可以在创建时或设置里选择用聊天界面（Chat）还是终端（CLI）。

如果仓库有 setup 脚本（见第 5 节），Orca 还会在新工作树里运行安装依赖等初始化命令。首次使用时，建议先建一个工作树，确认依赖安装和智能体启动都正常，再批量创建。

### 3.4 把同一个提示词交给三个智能体

重复上面的创建工作树步骤两次，任务名会自动变成 `fix-login-race-2`、`fix-login-race-3`。然后在三个工作树的智能体标签里粘贴同一个提示词，例如：

```text
请修复登录页偶发的竞态问题：用户连续点击登录按钮时，后发出的请求可能先返回并覆盖正确状态。
要求：
1. 先写一个能稳定复现问题的测试；
2. 修复实现，不要改动无关文件；
3. 运行测试并说明改动理由。
```

三个分支、三套文件、三个独立的差异。让它们各自跑完，接下来比较结果。

### 3.5 观察状态并切换工作树

侧边栏和状态栏会显示智能体状态。常见状态标志如下：

| 标志 | 含义 |
| --- | --- |
| 旋转进度指示 | 正在工作 |
| 琥珀色问号 / 黄点 | 需要你输入或批准 |
| 绿色勾 / 绿点 | 已完成或空闲就绪 |
| 红点 | 被阻塞或失败 |
| 灰点 | 空闲 |

需要同时管理很多工作树时，按 `Ctrl+Shift+J`（macOS 为 `Cmd+J`）会打开工作树跳转面板 Worktree Jump Palette。输入任务名片段即可跳转；列表很大时按 `Tab` 按主机或项目过滤。空查询会列出最近使用的工作树、会话和标签。

### 3.6 比较差异、批注并选出胜者

1. 依次打开三个工作树的差异视图（Diff）。
2. 差异默认对比工作树起始引用（start-from ref），能看到智能体改了什么。
3. 在候选差异上使用 **Annotate AI Diff**：把鼠标移到某一行，点击行号旁的 `+`，输入你的修改意见。可以拖选多行，也可以按 `c` 添加评论。
4. 浏览完一个工作树后点击 **Send to agent**，Orca 会把所有行内评论合并成一条带行号的提示词发给选定的智能体；未解决的评论会保留到下一轮。
5. 智能体修改后，评论会跟随代码行移动。确认修复后点击 **Resolve**，还有问题就继续追加评论。
6. 选中最满意的一版，提交、推送并创建 PR。
7. 另外两个工作树直接删除：一次确认会同时删除工作树目录和对应分支。如果 Git 因为分支可能含有未合并提交而拒绝删除分支，Orca 会提示 **Review N Branches**，由你决定强制删除还是保留。

这就是完整的核心循环。掌握它之后，后面的配置、自动化和远程能力都是在放大这个循环。

## 4. Worktree 机制与工作区管理

### 4.1 每个任务一个真实工作树

Orca 不会在同一个目录里替你暂存、切分支。每个工作树都是 `git worktree` 创建出来的真实目录，通常位于 Orca 管理的目录下。因此：

- 每个工作树有自己的分支、文件和终端。
- 智能体可以在各自目录里并行编辑，互不覆盖。
- 工作树有独立的标签布局、编辑器标签、浏览器状态和打开的文件。
- 在 Orca 终端里运行普通 Git 命令完全有效，Orca 会在下一次刷新时读取变化。

### 4.2 起点与基准

Orca 的起点有两层：

- **仓库 base ref**：新工作树默认从哪里分支，一般在添加仓库时取自默认分支的远端跟踪引用，例如 `origin/main`。
- **工作树 start-from ref**：本次创建具体从哪里开始，可以在创建对话框的 **Branch from / Start from** 中选择。

Start-from 支持四类来源：

1. 仓库 base ref（最常用）。
2. 另一个本地分支，用来在某个待审 PR 的基础上继续叠加工作。
3. 某个提交 SHA。
4. 已存在的远端分支，Orca 会先拉取再检出。

如果本地 base 分支比远端落后或分叉，而创建期间需要先同步，Orca 可能提示 **Sync**：它会把本地独有的提交保存到一个备份分支，再把本地 base 分支移动到远端最新提交；在基准没有再次移动时可以选择 **Undo** 撤销。这个操作只适用于普通本地仓库，浅克隆和 SSH 工作区不支持。

### 4.3 共享依赖与初始化

全新工作树是干净检出，`node_modules`、构建缓存、`.env` 这类被 `.gitignore` 忽略的内容默认不存在。Orca 提供三种互补方式：

| 方式 | 配置位置 | 行为 |
| --- | --- | --- |
| Worktree Shared Paths | 仓库设置 `Settings → Repository → Worktree Shared Paths` | 从主检出把已有文件或目录物化到工作树；macOS 优先 APFS 克隆，否则链接 |
| `worktree.sharedDirectories` | 仓库根目录 `orca.yaml` | 把主检出里已存在且被 Git 忽略的目录链接进新工作树，Windows 优先目录联接 |
| `.worktreeinclude` | 仓库根目录 `.worktreeinclude` | 把主检出里已存在且被 Git 忽略的文件或目录复制成每个工作树的私有副本 |

三者按顺序应用：先 Settings 路径，再 YAML 共享目录，最后 include 复制。已经被共享链接的路径不会再被复制。

### 4.4 命名、父子工作树与侧边栏

默认情况下，工作树的分支名由你输入的任务名，或从关联的 GitHub PR、Linear/Jira Issue、GitLab MR 派生。展开创建对话框的 **Advanced** 可以手工填写 **Branch name**；但如果工作树绑定到了受跟踪的工作项，这个字段会隐藏，分支名由工作项决定。

在已有工作树右键菜单里可以创建子工作树。**Parent workspace** 只决定它们在 Orca 侧边栏里的嵌套关系，不改变 Git 历史或分支；如果不想让新工作树自动挂在当前工作树下，可以用 CLI 的 `--no-parent`。工作区名称支持 Slack 风格 emoji 短代码，例如输入 `:rocket:` 会显示对应表情，派生 Git 分支名时表情会转成可读短代码。

侧边栏默认按项目分组。常用操作包括：

- 置顶工作树，让长期任务保持在项目顶部。
- 使用侧边栏标题处的过滤输入框，或过滤菜单里的显示开关：休眠工作区、默认分支工作区、自动化创建、CLI 创建、其他客户端创建、Detached HEAD 等。
- 按住 `Ctrl` 多选工作树，或按住 `Shift` 选择连续范围，然后批量休眠、归档或删除。
- 把鼠标悬停在工作树上按 `Ctrl+Shift+Backspace`，直接进入删除确认。
- 双击标题可原地重命名；右键 **Edit Worktree Details** 可以编辑关联的评审和任务。
- 右键 **Copy Worktree Name** 可复制 Orca 用作选择器的规范名称。

Orca 在新增项目时默认不把仓库里已有的外部工作树全部展示出来，而是放在 **Non-Orca worktrees** 里，你可以逐个选择 **Show**。外部 `git worktree add` 创建的工作树、Claude Code 创建的工作树等都在这里管理。如果你在外部运行 `git worktree remove`，Orca 下次刷新仓库时会清理自己的状态。

### 4.5 多仓库项目与任务文件夹

当一组仓库需要一起改时，可以把它们组成多仓库项目。两种创建方式：

1. 在 **Add project** 时选择一个包含多个嵌套 Git 仓库的父文件夹。Orca 扫描这些仓库，包括被根 `.gitignore` 忽略的顶层子仓库，创建以父文件夹为锚点的多仓库项目。
2. 在现有项目的 **Project Settings → Repositories & folders** 里点击 **Add**，把已有仓库、新克隆或普通文件夹加入成员。

在多仓库项目中新建本地工作区时，Orca 会创建一个 **Task Folder**：为每个选中的成员仓库在同一个分支名上创建隔离的工作树，并放在同一个任务根目录下。例如 `checkout-flow/api`、`checkout-flow/web`。共享的 `AGENTS.md` 或 `docs/` 等普通文件会通过链接出现在任务根目录中；**通过文件链接写入会改动原始文件**，编辑前要确认自己在改哪里。

多仓库任务注意点：

- 不同成员仓库可以设置各自的 remote 和 base branch，在项目设置或创建工作区的 **Repos** 区域单独调整。
- 新分支名不能与伴随仓库里已有的分支冲突，冲突时换一个任务名或分支名。
- 删除任务前，每个成员的 checkout 都必须先提交或 stash 修改，包括新文件。
- 右侧 **Source Control** 可以统一查看所有成员仓库的改动，逐个仓库审查和暂存，或用 **PR rollup** 徽标查看各成员 PR 的检查状态。
- 成员关系变化只影响之后新建的任务，不会自动更新已有任务里的链接。
- 普通文件夹项目不创建 Git worktree，也不参与 `orca.yaml` 的共享和复制步骤，并且不参与自动清理。旧式文件夹扫描分组可以通过菜单里的 **Upgrade to Multi-Repo Project** 升级。

### 4.6 休眠、删除、清理与分支保留

对工作树右键可以休眠、归档或删除。父工作树有子工作树时，休眠和删除会要求选择范围：只处理当前工作树，还是连同后代一起处理。

删除工作树时，Orca 会连同分支一起删除，但要经过确认。如果 Git 无法完成删除，例如目录被占用或分支可能含有未合并提交，工作树会保留下来供你重试或使用 **Force Delete**。**Force Delete** 是分段按钮，右侧箭头菜单里的 **Always force delete** 会让以后所有删除都记住强制选项。

批量删除时，如果 Git 拒绝删除某些可能含未合并提交的本地分支，Orca 会保留这些分支并弹出 **Review N Branches**。磁盘工作树目录已经被移除，但分支还在仓库里，你可以逐个决定是否强制删除。

自动清理规则位于 **Settings → Workspace Cleanup**，默认全部关闭。启用前先看删除预览：规则一旦打开，匹配的工作树可能在几秒内就被删除。清理选项里还可以选择“删除工作区时一并删除 Orca、Claude Code、Codex 聊天记录”，该选项默认关闭且删除后不可恢复。仓库设置里可以覆盖全局清理规则，或者对某个项目关闭清理；文件夹项目不参与自动清理。平时也可以用 **Resource Manager → Clean up workspaces** 集中检查所有工作树的大小、Git 状态和活动情况后手动清理。

## 5. 仓库自动化配置：`orca.yaml` 与 `.worktreeinclude`

每个仓库都可以在根目录放置两个可提交进 Git 的配置文件，让所有协作者共享同一套工作树初始化规则：`orca.yaml` 和 `.worktreeinclude`。密钥和本机路径不要写进这两个文件。

### 5.1 一个完整的 `orca.yaml` 示例

```yaml
scripts:
  setup: |
    pnpm install
  archive: |
    echo Workspace archived
setupAgentStartupPolicy: wait-for-setup

defaultTabs:
  - title: Agent
  - title: Git status
    command: git status --short

worktree:
  sharedDirectories:
    - .cache

issueCommand: |
  echo "Linked item: {{artifact_url}}"
```

这个配置会在新工作树创建时运行 `pnpm install`，等待 setup 成功后再启动智能体；默认打开两个终端标签，第二个标签运行 `git status --short`；把主检出的 `.cache` 链接进新工作树；并在从关联 Issue 创建任务时提供自定义命令。

### 5.2 支持的键

| 键 | 作用 | 缺省行为 |
| --- | --- | --- |
| `scripts.setup` | 新工作树启用 setup 时运行的脚本 | 不运行项目 setup 脚本 |
| `scripts.archive` | 归档或删除工作树前运行的脚本 | 不运行归档脚本 |
| `setupAgentStartupPolicy` | 只能是 `start-immediately` 或 `wait-for-setup` | `start-immediately`，本地设置里的“等待”优先 |
| `issueCommand` | 关联 GitHub/GitLab 工作项时使用的命令模板，支持 `{{artifact_url}}` 和旧变量 `{{issue}}` | 无项目模板 |
| `defaultTabs` | 新工作树初始终端标签列表，每项可含 `title`、`command`、`color` | 普通初始终端行为 |
| `worktree.sharedDirectories` | 与工作树共享的、已存在且被 Git 忽略的目录列表 | 只用用户设置里的共享路径 |
| `environmentRecipes` | 每工作区云环境配方列表，用于 Cloud VM | 无项目配方 |
| `secrets` | 声明需要的密钥名称，具体值在项目设置里按主机绑定 | 无 |

解析规则比较严格：YAML 语法错误、任意位置出现重复键、根不是映射、别名展开超限或文件超限，都会让整个文件失效，而不是只忽略出错的部分。文件上限 256 KiB；单个字符串字段上限 64 KiB；`defaultTabs` 最多 256 项；`environmentRecipes` 最多 256 项；`sharedDirectories` 只取前 100 项。`setupRunPolicy` 和 `commandSourcePolicy` 是设置项，不是 `orca.yaml` 的合法键。

### 5.3 配置从哪个检出读取

这一点容易踩坑：有些配置来自新工作树自己的 `orca.yaml`，有些来自注册在 Orca 里的主检出（primary checkout），主检出可能正停在另一个分支。

| 配置 | 读取来源 |
| --- | --- |
| `scripts.setup`、启动策略、`defaultTabs` | 新工作树的 `orca.yaml` |
| 共享目录规则及源目录 | 主检出的 `orca.yaml` 和文件系统 |
| `.worktreeinclude` 复制规则及源文件 | 主检出的 `.worktreeinclude` 和文件系统 |
| `scripts.archive` | 主检出的 `orca.yaml`，但以新工作树为当前目录执行 |
| `issueCommand` | 主检出的 `.orca/issue-command` 优先，其次主检出的 `orca.yaml` |

所以如果发现自己在功能分支上改了 `.worktreeinclude` 却不生效，先检查主检出里是否有同样的规则和文件。这些默认值只在创建工作树时应用，不会同步到已有工作树或已有标签。

### 5.4 Setup、归档和命令来源

在 **Settings → Repository** 中，setup 可以设为自动运行、每次询问，或默认跳过；新仓库默认自动运行 setup。CLI 的 `--setup run|skip|inherit` 可以逐次覆盖。一个合法存在的 `orca.yaml` 不代表可以绕过命令批准流程。

设置里的 **Command source & orca.yaml** 决定 setup 和 archive 脚本使用哪个来源：

| 设置值 | 实际使用的脚本 |
| --- | --- |
| `orca.yaml only`（`shared-only`） | 只用 `orca.yaml` 里的脚本，忽略本地钩子 |
| `Local only`（`local-only`） | 只用本地钩子，忽略 `orca.yaml` |
| `Run both`（`run-both`） | 先 YAML 后本地钩子，合并成一个脚本 |

如果从未保存过命令来源且本地钩子非空，则 setup/archive 默认采用 **Local only**；否则采用 `orca.yaml only`。共享目录规则不受这个选项影响。

Setup 在专用的 **Setup** 终端里运行：

- macOS、Linux 使用 Bash runner 并带 `set -e`，开头带 `#!` 的受支持 shell 会按声明执行。
- 原生 Windows 使用 `.cmd` runner，Orca 会在每条命令前加 `call`，让 `npm`、`pnpm` 这类 `.cmd` 包装脚本执行后能回到脚本；`if`、`for`、`rem`、标签和 `^` 续行按 `.cmd` 语法处理。任何一行失败都会中止。
- 在 Windows 上，只有配置了 Git Bash 时，脚本开头的 POSIX `#!` 才会切换到 Bash；把终端默认 shell 设成 PowerShell 不会让 setup 脚本按 PowerShell 执行。
- Setup 进程可以使用 `ORCA_ROOT_PATH`、`ORCA_WORKTREE_PATH`、`ORCA_WORKSPACE_NAME`，以及兼容别名 `CONDUCTOR_ROOT_PATH`、`GHOSTX_ROOT_PATH`。

归档脚本在删除工作树前运行；CLI 删除时必须带 `--run-hooks` 才会执行归档钩子。归档脚本同样会在失败时阻止删除，除非用 `|| true` 或 `set +e` 显式忽略可预期的失败。

### 5.5 `defaultTabs` 与第一个标签

`defaultTabs` 只在创建工作树时生成一次终端标签。即使命令被跳过，标题和颜色仍然生效。

桌面创建对话框里如果同时选了智能体，智能体启动会占用第一个模板标签，所以**第一个标签的模板命令不会运行**；应把智能体留给第一个标签，把其他命令放到后面的标签里。而用 `orca worktree create --agent ...` 创建时，Orca 会另外创建一个启动终端，配置里的标签命令仍可全部运行。标签命令不会等待 setup 完成，依赖已安装依赖的命令要放到 setup 之后手动运行。

### 5.6 `.worktreeinclude` 的写法与限制

`.worktreeinclude` 用来把 `.env`、本地编辑器配置等被忽略的文件复制到每个新工作树，让每个工作树拥有独立副本。

```text
# .worktreeinclude
.env
.env.local
.vscode/settings.json
```

规则如下：

- 每行一个字面路径，相对仓库根目录；暂不支持 glob 通配符和 `!` 否定，含 `*`、`?` 或 `!` 开头的行会被跳过并给出警告。
- 空行和以 `#` 开头的行会被忽略；行尾注释不会被剥离。
- 只复制主检出里已存在且被 Git 忽略的文件或目录；被跟踪的、缺失的、未被忽略的条目不会复制。
- 反斜杠、开头的 `./`、结尾的 `/` 会被规范化，重复项去重。
- 包含文件必须是普通文件且不超过 256 KiB，最多考虑 1000 个有效候选路径。
- 普通复制每个新工作树最多 2 GiB 数据量和 50,000 个文件系统条目；超出预算的条目会被跳过并在创建时给出警告。依赖树通常应该用 setup 安装或共享目录，而不是塞进 `.worktreeinclude`。

## 6. 环境变量与密钥

Orca 在 **Project Settings → Secrets & environment** 里管理项目级环境变量和密钥。这样做的目的是不把明文凭据写进 `.env` 文件；Orca 会在执行主机上解析这些值，并通过环境变量注入给符合条件的子进程。它不会把值写入 `.env`。

### 6.1 普通环境变量

`APP_ENV`、`LOG_LEVEL`、预发环境 URL 这类非敏感配置作为普通 `KEY=VALUE` 保存在项目配置里，作为终端、智能体和钩子的默认环境变量。显式命令覆盖优先。

- 点击 **+ Add variable** 逐项添加，在键字段按 `Enter` 跳到值字段，再按 `Enter` 保存并添加下一项。
- 点击已有值可以原地编辑。
- 可以直接把 `.env` 内容粘贴到空状态或键输入框，或点击 **Import .env** 从文件批量导入。

### 6.2 密钥与来源

密钥名称可以在项目设置里声明，也可以写在仓库 `orca.yaml` 的 `secrets:` 下。密钥值按主机绑定，例如 **This device** 或某台配对的远程主机，在终端或智能体启动时于本机解析。

| 来源 | 解析方式 | 值存放在哪里 |
| --- | --- | --- |
| **Value (This device)** | 启动进程前在内存中从本机 vault 解密 | 用系统钥匙串 / Electron `safeStorage` 加密，只保存在这台电脑，不会写进 `orca.yaml`，也不会同步到其他主机 |
| **AWS Secrets Manager** | 调用本机 `aws secretsmanager get-secret-value`，可使用项目区域和可选 profile；可指定 JSON 字段 | AWS Secrets Manager，不在 Orca 中保存长期 AWS 密钥 |
| **1Password** | 调用本机已登录的 `op read --no-newline op://vault/item/field`，可指定 account | 1Password，不保存静态令牌或密钥值 |

外部查询（AWS 和 1Password）会在内存中短暂缓存，并受 3.5 秒的启动超时限制，避免离线或缓慢的 CLI 卡住终端启动。点击 **Secrets** 标题里的 **Check** 可以在选定的主机上做一次端到端解析，每个密钥会显示 **Ready** 或 **Failed** 以及具体 CLI 错误。

如果项目同时配置在本地和远程主机上，用 **Check** 旁边的主机选择器分别查看和绑定每个主机的值。外部管理器的默认值在 **Secret providers** 里配置：AWS 区域与 profile，1Password 默认 vault 与 account。

项目级变量和密钥会注入该项目工作区里启动的终端、智能体和钩子。需要注意：

- 终端可能在一个必需密钥尚未解析时仍然启动，只是对应值缺失；依赖密钥的工具应在运行前确认就绪。
- 原生本地归档钩子只有在归档命令完全来自本地项目设置时才会收到注入值，并且 Orca 会隐藏输出；共享脚本、合并脚本、WSL 和远程主机上的归档钩子不会收到注入。不要把敏感信息打印到日志。
- 需要 `aws` 或 `op` CLI 的密钥来源，要先在运行工作区的主机上安装并登录对应 CLI。

## 7. 界面：标签、窗格、编辑器和终端

### 7.1 标签与窗格

每个工作树里的标签页承载一样东西：终端、文件编辑器、内置浏览器、差异视图或 PR 视图。标签可以拖动排序，也可以拖到另一个窗格。标签菜单里有 **Copy Tab ID**，复制出来的 `orcaTabId:...` 标识可以在 CLI 或调试时用来定位。

把一个标签拖到窗格右边缘或下边缘，就会在该方向拆分窗格；空窗格里输入 `/` 可以搜索要打开的内容。分屏布局按工作树分别保存，切换工作树时整套视图会一起切换。

新安装的默认标签快捷键：

| 操作 | Windows / Linux | macOS |
| --- | --- | --- |
| 在全部标签中切到下一个 / 上一个 | `Ctrl+Shift+]` / `Ctrl+Shift+[` | `Cmd+Shift+]` / `[` |
| 在同类型标签中切换 | `Ctrl+Alt+]` / `Ctrl+Alt+[` | `Cmd+Option+]` / `[` |
| 回到最近使用的标签 | `Ctrl+Tab` | `Ctrl+Tab` |
| 关闭所有编辑器标签 | `Ctrl+Alt+W` | `Cmd+Option+W` |
| 删除当前 / 悬停的工作树 | `Ctrl+Shift+Backspace` | `Cmd+Shift+Backspace` |

所有快捷键都可以在 **Settings → Shortcuts** 里重新绑定，查看完整的 keymap。

### 7.2 快速打开与跳转

Orca 有三个不同层级的查找入口：

| 入口 | 快捷键 | 搜索范围 |
| --- | --- | --- |
| Quick Open | `Ctrl+P` / `Cmd+P` | 当前工作树里的文件，包括被忽略的文件（显示为次级结果） |
| 新标签 Omnibox | 标签条上的 `+` | 已打开标签、文件、URL、已打开的智能体、浏览器历史；输入 `?` 强制网页搜索，输入内容按 URL 或搜索处理 |
| Worktree Jump Palette | `Ctrl+Shift+J` / `Cmd+J` | 最近工作树、聊天、标签、会话、PR 元数据；空查询显示最近记录，`Tab` 过滤主机或项目，输入没有匹配时可以按输入名称新建工作树 |

侧边栏顶部也有 **Search** 按钮，点击效果等同于打开 Jump Palette，适合不习惯键盘的用户。

### 7.3 编辑器

Orca 的代码编辑器是 Monaco，与 VS Code 同款内核，并做了自动保存、外部修改检测、格式化和只读保护等调整：

- 文件在失焦或短暂空闲后自动保存，所以正常编辑没有“未保存”小圆点。
- 每次保存前会检查磁盘文件是否在标签打开或上次写入后被其他程序改过。如果被改过，自动保存暂停，显示 **changed on disk** 提示，让你比较、重新加载、保留自己的编辑或显式覆盖磁盘版本。
- **Format on Save** 默认关闭，可在设置里按项目配置文件格式化器和匹配模式。
- **Insert Final Newline** 默认关闭，开启后保存非空代码文件时会补上缺少的换行符，并保留原来的 LF/CRLF。
- **End of Line** 可以选择新文件或尚无换行的文件使用 Auto、LF 或 CRLF；已有换行的文件保留原样。
- 文件编辑器默认开启自动换行，可用 `Alt+Z` 或文件标签的 `⋯` 菜单切换。差异视图的换行另由 **Diff Word Wrap** 控制。
- 支持行内 Git blame、更改视图、语法高亮，右键选中文本可以 **Add to chat** 引用到聊天或智能体输入框。

Markdown 文件默认使用富文本所见即所得编辑器，有斜杠菜单、工具栏、图片和代码预览、内部链接补全；`Ctrl+Shift+M`（macOS 为 `Cmd+Shift+M`）可在富文本和原始 Monaco 之间切换。超过 600 KB 的 Markdown 会先以原始编辑器打开，避免打字卡顿；提示条里的 **Open anyway** 可以强制打开富文本模式。

内置查看器还覆盖：

- HTML 本地文件，可在沙箱浏览器标签中预览，并按文件夹授权读取相对资源。
- Mermaid 图表和 PDF。
- 图片、音频、视频。
- 可编辑的 CSV / TSV 表格。
- 交互式 Python Jupyter notebook。

文件资源管理器位于右侧 **Files** 面板，实时跟踪磁盘变化；目录优先，文件名按自然顺序排序（`9`、`99`、`100`），Git 状态用颜色标记。支持从桌面拖入文件上传到本地、SSH 或远程工作区；使用稀疏检出（sparse-checkout）的工作树，文件树会只显示检出范围内的目录。

### 7.4 终端

内置终端基于 xterm.js，每个工作树都有独立会话。常用能力：

- Windows 默认 shell 可在 **Settings → Terminal** 里设为 PowerShell、CMD 或 WSL；也可以按项目设置。
- 分屏快捷键：Windows/Linux 下 `Ctrl+Shift+D` 向右拆分，`Alt+Shift+D` 向下拆分；macOS 为 `Cmd-D` 和 `Cmd-Shift-D`。
- 浮动终端默认开启，Windows/Linux 用 `Ctrl+Alt+A`（macOS `Cmd+Option+A`）呼出，启动目录在设置里配置。
- **Quick Commands**（**Settings → Quick Commands**）可以保存全局或项目范围的终端命令和智能体提示词；标签条的 **Add command** 也能快速添加，同一份列表会同步到手机端。
- 按 `Ctrl+F` 在终端里查找；`Ctrl+Shift+F11`（macOS `Cmd+Shift+J`）在支持的智能体会话里切换 Chat UI 和终端。
- 可以在终端设置里导入 Ghostty 配置、字体和主题，也能导入 Warp YAML 主题。
- OSC 52 剪贴板写入默认开启，允许 tmux、Neovim、Zellij 等把内容写入系统剪贴板，包括通过 SSH 运行时；不需要时可在设置里关闭。
- 远程终端的预测性本地回显默认关闭，可为高延迟连接开启 Auto 或 Always。
- 链接点击可以用弹窗操作，也可以按设置在 Orca 内置浏览器或系统浏览器中打开；**Link Routing** 负责 HTML 链接的默认去向。
- Windows 上还可以以管理员身份启动或重启终端宿主；具体入口在终端标签的菜单里。

### 7.5 会话恢复

Orca 的终端由后台守护进程持有，普通退出、崩溃或重新打开应用后，可以恢复打开的工作树、标签、分屏、焦点、运行中的智能体进程和滚动历史。但有两种情况不同：

- 电脑重启会结束智能体进程，布局可以恢复，进程不会自动回来，可用标签上的 **Restart** 芯片重新启动。
- 使用 **Quit Completely** 会关闭终端和智能体，下次打开时标签不会自动回来。

Orca 没有“全新会话打开、不恢复任何东西”的模式；需要干净界面时，手动关闭不需要的工作树或标签。

## 8. 智能体：权限、Chat UI、账号、历史与 MCP

### 8.1 支持哪些智能体

Orca 可以启动**任何 CLI 程序**，智能体选择器本质上只是用正确的工作目录启动一个进程。官方预配置了四十多种智能体，包括：

Claude Code、Claude Agent Teams、Codex、Muse Code、Grok、GitHub Copilot CLI、OpenCode、Pi、OMP、Prime Agent、Antigravity、Gemini、Ante、Aider、Goose、Amp、Kilocode、Kiro、Charm Crush、Auggie、Autohand、Cline、CodeBuddy、Codebuff、Freebuff、Command Code、DeepSeek Harness、Reasonix、ZCode、Continue、Cursor CLI、Devin、Factory Droid、Kimi、Mistral Vibe、MiniMax、Qoder CLI（含中国版）、Qwen Code、Rovo Dev、Hermes、OpenClaw、Trae 等。

不同智能体的集成深度不同。官方文档在每一行标注了是否支持 hooks、状态、用量、结构化聊天或账号切换。没有深度集成的智能体依然可以在普通终端里正常使用。

如果智能体 CLI 不在 `PATH` 中，在 **Settings → Agents** 展开对应行，把可执行文件的完整路径填进 **Command**。Orca 只会在该路径在运行工作区的主机上真实存在时，才把该智能体显示为已安装。

### 8.2 权限默认值与安全边界

新启动的受支持智能体默认会带上各自的权限绕过标志，例如：

- Claude Code：`--dangerously-skip-permissions`
- Codex：`--dangerously-bypass-approvals-and-sandbox`
- Gemini、Cursor、Crush、Kimi、Muse、Rovo Dev、Hermes、GitHub Copilot、Command Code 等：`--yolo`
- ZCode：`--mode yolo`

这样做的目的是让并行运行的智能体不会每一步都停下来等确认。但 **worktree 只是隔离目录，不是安全沙箱**，智能体仍然可以访问它进程有权限访问的文件和网络。

在 **Settings → Agents → Agent Permissions** 可以统一调整：

- **Manual**：恢复逐项确认。
- **Yolo**：沿用绕过权限的默认值。
- **Auto**：对 Claude、Claude Agent Teams、Codex 等支持的智能体自动批准常规操作；不支持的智能体在 **Other agents** 里单独设为 Manual 或 Yolo。

已有的聊天保持原来的模式，已经自定义过启动参数或环境的智能体不会被全局开关覆盖。如果只想让某个智能体恢复确认，编辑该智能体的默认参数或环境，写入非空自定义值即可让它退出未来的权限模式迁移。

**Folder trust** 默认开启，让智能体在你添加的仓库里启动时不再停在逐个文件夹的信任提示上。可以在全局关闭，或者在某个仓库设置里选择 **Let each agent ask**。

不要把“工作树里只有这个仓库”当作安全保证；敏感凭据、生产环境和不可撤销命令仍然要谨慎授权。

### 8.3 Chat UI：结构化聊天与终端聊天

Chat UI 是带对话记录、输入框和智能体控制按钮的界面。给受支持的智能体选择 **Chat** 后，新会话会进入 Orca 的**结构化聊天**：Orca 直接与智能体通信，把会话状态保存在 Orca 里，因此重启应用后仍能恢复对话。

结构化聊天支持约二十种智能体：Claude、Codex、Grok、OpenCode（含 2.x）、Pi、OMP、Antigravity、GitHub Copilot、Kimi Code、Cursor、Hermes、Kiro、Goose、Auggie、Gemini CLI、Factory Droid、Kilo Code、MiMo Code、Qwen Code、DeepSeek Harness。WSL、SSH 会话和其他没有结构化实现的智能体使用**终端支持的 Chat UI**，也就是在真实终端进程外面套一层对话视图。

在 **Settings → Chat UI** 或 **Settings → Agents** 的已安装列表里，可以逐个给智能体选择 **Chat | CLI**，也可以设置全局默认。首次运行时可以选择 Chat UI 或 Terminal。已有会话保持原来的形态，不会因为修改默认值而变身。

聊天界面的常用功能：

- 输入 `/` 打开斜杠命令和已发现技能的统一列表。Claude 用 `/skill`，Codex 用 `$skill`，在句子中间选择只补全标记而不发送。
- 输入 `@` 选择工作区文件或文件夹，作为路径插入输入框。
- 正在工作时按 `Enter` 发送的消息会进入输入框上方的队列卡片，等当前回合结束后自动发送；按 `Ctrl+Enter`（macOS `Cmd+Enter`）则把消息直接送进当前运行回合。队列卡片可以编辑、拖动排序、删除，多个排队消息还可以用 **Send all** 按顺序合并成一个回合。
- **Stop** 结束当前回合。Claude 会结束进程，包括后台命令和子智能体。
- **Rewind to here** 可以回退到某条已发送消息并重新编辑；如果启用了工作区文件快照，还可以选择 **Also rewind workspace files** 同时撤销智能体和手动文件修改。
- `/plan` 进入计划模式（Claude 和 Codex），`/default` 在 Codex 里回到构建模式并发送提示；`/clear` 清空当前会话但保留历史记录；`/compact` 请求压缩上下文。
- `/fork` 从最新回复分叉出新会话；`/btw` 或 `/side` 在旁边开一个侧聊，原会话继续运行。悬停在已完成回合的最后一条回复上也可以点 **Fork from this response**。
- `/mcp` 查看本轮会连接的 MCP 服务器并登录、重连或开关。
- 图片可以拖入或粘贴到输入框，打开图片后点 **Annotate** 可以加编号标记、方框和文字说明，关闭查看器后标注图和说明会进入草稿。
- 选中编辑器、终端或 Markdown 预览里的文本，可以右键 **Add to chat**，把带来源的引用插入目标智能体输入框。
- 聊天里的文件改动会显示为带增删行数的摘要和内联 diff 卡片，点击路径在 Orca 中打开。
- 长对话中的工具调用和思考步骤会折叠，成功的 Claude/Codex 编辑会作为改动文件摘要出现。

聊天记录和终端的互相转换也很方便：

- 在结构化聊天标签上右键 **Continue in terminal**，会新建一个终端智能体并复制对话内容继续。
- 在受支持的终端智能体标签上右键 **Continue in chat**，会把当前会话显示为 Chat UI。
- 在 **Agent Session History** 里可以把保存的会话 **Resume in New Chat** 或 **Resume in New Terminal**，原会话保持不变。
- 在终端支持的聊天里，面板标题的 **Show terminal** 可以切回真实终端视图。

**Use your shell environment** 默认开启，新建或恢复的结构化聊天会继承登录 shell 导出的环境变量。关闭后只允许白名单变量加上 `PATH`、区域设置、`SSH_AUTH_SOCK` 等基础变量。结构化聊天的外观、字体、字号、宽度、对比度可以在 **Settings → Chat UI → Appearance** 调整，也可以打开 **Match terminal interface** 跟随终端主题。

### 8.4 多账号与用量跟踪

Claude Code 和 Codex 支持在一个 Orca 里保存多个账号并一键热切换：

- 在 **Settings → AI Provider Accounts** 里点 **Add Account**，完成对应提供商的登录。每个账号有独立的主目录和登录上下文，添加新账号不会把旧账号登出。
- 不添加账号时，Orca 使用系统默认登录，例如 `~/.claude`、`~/.codex`。
- 状态栏的账号芯片可以切换当前账号；新启动的会话和 Codex 聊天使用当前账号；已经运行的终端会话在重启前可能仍停留在旧账号。
- 开启 **Switch accounts automatically** 后，智能体遇到已确认的用量限制时，Orca 可以选择下一个可用账号并重启符合条件的终端或 worker。

Codex 还有一些专门行为：

- **Run each Codex terminal on its own server** 默认开启。Codex 0.157 及以上版本中，每个 Codex 标签使用独立后台 server，状态更准确，关闭一个标签不会影响其他标签。代价是 Codex 的共享服务器功能（后台运行、`codex agents`、从 Codex 桌面版或 IDE 打开的会话）看不到从 Orca 启动的会话。想恢复共享服务器，可以在设置里关闭该选项，或设置环境变量 `ORCA_CODEX_ISOLATE=0`。
- 如果自己写的 `codex` 包装脚本总是导出另一个 `CODEX_HOME`，Orca 安装的状态钩子和账号切换会失效。让包装脚本尊重已有的 `CODEX_HOME` 值，或把 `~/.codex` 指向自定义主目录。
- Codex 的嵌套 Task 子智能体会以子行显示在父智能体下面，点击子行会聚焦父终端。
- 智能体头部或右键菜单的 **Hand off to agent** 会启动一个全新的智能体会话，并把上一段记录的有限总结注入进去；原会话保持不变，这不是 `codex resume`。

用量与速率限制显示在状态栏和 **Usage** 弹出层里。支持 Claude Code、Codex、Muse、Gemini、Antigravity、OpenCode / Go、Kimi、MiniMax、Grok、Cursor、DeepSeek、Copilot CLI、ZCode、GLM Coding Plan 等。它会显示套餐用量、重置倒计时、余额或按 API 估算的消费，并在达到 80% 时提醒。部分提供商的用量读取需要额外凭据，例如 OpenCode Go 需要完整的 `opencode.ai` Cookie 头（包括 `__Host-console_session`），GLM 套餐需要套餐密钥。

### 8.5 会话历史与休眠

右侧栏 **Agents** 标签里的 **Agent Session History** 会扫描磁盘上多个智能体留下的会话记录，支持按标题、目录、分支、模型、内容预览搜索，并按 Workspace / Project / All 过滤范围。详情里能看到首条提示词等信息，操作包括：

- **Resume**：在新的终端标签里运行对应智能体的恢复命令，例如 `claude --resume <id>`、`codex resume <id>`、`muse resume`、`pi --session <path>`、`cursor-agent --resume` 等。
- **Copy resume command**：复制恢复命令。
- 打开日志文件、定位会话所在目录。

文档明确说明恢复操作只在本地执行。如果要恢复的会话已经被保留给结构化聊天，应使用聊天而不是终端恢复。

**Agent hibernation（智能体休眠）** 是实验性功能，位于 **Settings → Experimental**，默认关闭。开启后，已完成且可恢复的智能体会话在满足条件时被休眠，下次打开工作树时自动用恢复参数重启，以释放闲置资源。当前支持 Claude、Codex、Gemini、Antigravity、OpenCode、Pi、MiMo、Droid、Grok、Devin、OMP 等可恢复智能体；Cursor、Hermes、Copilot、Trae 等不支持被休眠。触发条件包括会话处于已完成状态、标签隐藏、长时间未被改动和空闲超过阈值（默认 30 分钟，可设 1 分钟到 24 小时），且没有手机端驱动、未完成的 Dispatch 或活跃子智能体。

### 8.6 Hooks 与记忆文件

Orca 不会改写仓库里的 `CLAUDE.md`、`AGENTS.md` 等记忆文件，而是读取和配合仓库现有的 `.claude/`、`.codex/` hooks。相关入口：

- **Settings → Repository → Hooks**：配置工作树 setup 等钩子。
- **Settings → Agents → Agent status hooks**：控制智能体状态钩子，让侧边栏的“工作中 / 等待 / 完成”状态更准确。
- CLI 可以查询和控制：`orca agent hooks status`、`orca agent hooks on`、`orca agent hooks off`，加 `--json` 输出机器可读结果。

状态钩子安装到 Orca 管理的主目录里，Windows 上还会有 `.cmd` 形式的转发脚本；本机 `C:\Users\floyd\.orca\agent-hooks\` 下能看到 `codebuddy-hook.cmd`、`codex-hook.cmd`、`copilot-hook.cmd`、`qoder-hook.cmd` 等文件，`orca agent hooks status` 显示状态钩子已启用。

### 8.7 MCP 服务器

**Settings → MCP servers** 按主机管理 MCP 服务器，每个主机一份列表：在这里配置一次，选择哪些智能体和工作区可以使用。支持：

- 从目录浏览并添加常见 MCP 服务器。
- 添加自定义服务器：填写 URL、stdio 命令，或直接粘贴 `mcpServers` JSON 块，也可以粘贴 `claude mcp add`、`codex mcp add` 命令，由 Orca 导入。
- **Shared process** 选项让多个智能体共用一个服务器进程，而不是每个智能体各起一个。
- **In your agents** 区域可以导入现有智能体配置里的 MCP，或把服务器迁移到 Orca 管理。
- 仓库自己的 `.mcp.json` 会以只读方式列在仓库设置里，不会在 Orca 中被悄悄修改。
- 修改只对**新会话**生效，已有会话需要重开。CLI 可以列出当前配置：`orca mcp list --json`。

## 9. 代码审查与交付：Diff、批注、提交和 PR

### 9.1 差异视图

打开工作树的 Diff 视图，默认对比工作树的 start-from ref，合并展示已暂存、未暂存和未跟踪文件的变化。主要功能：

- 显示行号、图片差异和 HTML 侧边预览。
- 处理合并冲突，提供冲突界面。
- 暂存、取消暂存更改。
- 切换 **Show Whitespace**、折叠未改动区域、调整自动换行（**Diff Word Wrap** 默认关闭）。
- 用 `F7` / `Shift+F7` 跳到下一处 / 上一处更改。
- 点击工具栏刷新按钮重新读取工作树；外部 `git rebase`、`reset` 等操作后如果视图没更新，可以手动刷新。

### 9.2 Annotate AI Diff：把行级意见合并发给智能体

这是 Orca 审查 AI 代码最实用的功能。操作方式：

1. 打开工作树 Diff。
2. 鼠标悬停到某一行，点击行号旁的 `+`，或把鼠标移上去按 `c` 创建评论。
3. 需要评论多行时，拖动选择范围或按住 `Shift`；评论支持 Markdown 格式。
4. 输入意见后按 `Enter` 或 `Ctrl+Enter` 保存，`Shift+Enter` 换行，`Esc` 取消。
5. 查看一整个差异后点击 **Send to agent**。Orca 会把所有尚未解决的评论连同对应的文件、行号合并成一条提示词，发给你选择的现有智能体，也可以新建智能体。
6. 智能体修改代码后，评论会跟随对应的代码行移动；问题解决就点 **Resolve** 折叠评论。
7. 未解决的评论会在下一批审查时继续出现在发送内容里。

也可以给“发送审查评论”绑定快捷键：**Settings → Shortcuts** 里的 **Send Review Notes to Agent** 默认未绑定；**Add Review Note** 在 Windows/Linux 默认是 `Ctrl+Shift+A`。这些评论属于本地审查状态，不会提交进 Git。

### 9.3 提交、推送与修复失败

右侧 **Source Control** 面板和差异视图旁边的提交面板提供完整的 Git 操作：

- 暂存文件。**Stage all** 会暂存全部更改，即使改动列表只显示了一部分。
- 输入提交信息，或点击 **Generate with AI**，让配置的智能体根据暂存差异生成提交信息。
- 点 **Commit**；焦点在 Source Control 时，Windows/Linux 可快速按 `Ctrl+Enter`（macOS `Cmd+Enter`）。
- 仓库配置的 pre-commit hooks 会照常运行。失败时 Orca 将输出内联显示，并在详情里提供 **Fix with AI**：用默认智能体在当前工作树启动修复任务，把 hook 输出、尝试的提交信息和暂存文件列表交给它。它收到的是修复提示，不会被要求绕过 hooks、提交、推送或创建 PR。
- **Push** 把当前分支推送到 `origin`，第一次推送会设置上游。分支落后时 Orca 不会偷偷强推。
- 改写历史（rebase、amend、squash）后，如果远端只有较旧的本地提交副本，面板会单独给出 **Force push with lease** 操作。按钮会显示要替换的提交数量和上游分支名，底层使用 `--force-with-lease`；如果本地对远端的认知已经过时，推送会被中止。
- **Amend** 是显式操作，只能通过 **Commit → Amend** 触发；已推送的提交在确认后才会 amend。
- Source Control 顶部会显示当前分支或 detached HEAD、对比基准、相对于 fork 点的增删行数，以及关联的 PR 链接或 **Create PR** 按钮。
- **Committed** 可以查看相对所选基准的共同祖先以来经过的更改；点击分支名可以原地切换或创建分支。
- **Graph** 可以浏览本地和远端分支、标签、提交和更改文件，对某个提交执行检出、cherry-pick 或 revert。
- 出现合并、rebase、cherry-pick、revert 冲突时，分支行会显示当前操作和下一步。可以选择 **Resolve with AI** 让智能体解决冲突，也可以 **Review conflicts** 自己处理；解决后点 **Continue**。不想继续时，从菜单选 **Abort**，需要二次确认。

### 9.4 GitHub、GitLab 及其他托管评审

GitHub、GitLab、Bitbucket Cloud、Azure DevOps、Gitea 的 PR/MR 可以通过 **Settings → Integrations** 连接。Orca 连接 GitHub 的方式是使用本机已登录的 `gh` CLI，没有额外的 Orca OAuth 应用。通常需要这些权限范围：

```bash
gh auth login
gh auth status -h github.com
gh auth refresh -h github.com -s repo,read:org,project
```

（最后一条仅在缺少 scope 时需要。）在远程 Orca 服务器上，`gh` 要在服务器那台机器上登录。

其他托管平台：

- **GitLab**：合并请求和 Issue 使用相同的评审流程；在 SSH 工作区中，操作会通过工作树主机的 `GITLAB_HOST` 发往正确的 GitLab 实例。
- **Bitbucket Cloud**：在 Integrations 里用邮箱 + API token 或 Access token 连接，Orca 保存前会验证凭据；也可以在 Source Control 里创建 PR，但没有草稿状态，界面会隐藏 Draft 开关。
- **Azure DevOps 和 Gitea**：PR 会显示在工作树侧边栏和 Checks 面板里。

创建 PR 时：

1. 先推送分支。
2. 在 Source Control 面板点击创建托管评审的操作。
3. 确认 base 分支、标题、描述和是否草稿，再提交。
4. 如果分支已经推送，点击 **Create PR** 时 Orca 可以用配置的生成智能体起草标题和描述，而不是提交占位标题和空描述；你选择的 Draft 状态会保留。
5. 在创建 PR 流程中如果需要补一次提交但失败，对话框会显示 hook 输出和下一步按钮，可以用 **Fix with AI** 交给智能体处理。

GitHub PR 的增强功能：

- **Stacked pull requests**：所选 base 分支已经有打开的 PR 时，创建界面会提供 **Stack this PR above #N**，把新 PR 叠加到父 PR 上，成为 GitHub Stack 的一层。侧边栏会显示堆叠地图、各层状态和基准分支。
- **Auto-merge**：在 PR 视图的合并按钮里可以启用 **Enable auto-merge**，按仓库默认的 Squash、Merge commit 或 Rebase 方式，在检查和必需评审通过后自动合并；也可以用 **Disable auto-merge** 取消。开启 merge queue 的仓库会显示 **Merge when ready**，把 PR 加入队列。
- **Fix broken checks**：PR 有失败检查时，可以从 PR 视图把失败检查的名称和链接交给智能体。
- PR 页面支持内联查看 Checks、对话评论、行内评审线程和表情回应；文件工具栏可切换文件树、统一或分栏视图、空白和换行。
- 草稿 PR 可以 **Mark ready for review**，也可以关闭或重新打开。

Issue 与任务：

- **Tasks** 侧边栏的抽屉可以浏览、搜索、过滤和编辑 GitHub、GitLab Issue，以及 GitHub Projects。从 Issue 或 PR 创建工作树会打开交互式的工作区创建器，预填任务名并自动关联该 Issue。
- **Linear** 在 Integrations 里粘贴个人 API token，选择要显示的团队；Linear 和 GitHub Issue 会出现在同一个任务视图中，可以用 **Has Workspace** 只显示已经关联了工作树或文件夹工作区的 Issue。
- **Jira** 在 Tasks 侧边栏选择 Jira，连接 Cloud 或自建 Server/Data Center。Cloud 需要站点 URL、Atlassian 邮箱（作用域 token 可留空）和 API token；自建实例使用 PAT 或用户名加密码。Jira、Linear 和 GitHub/GitLab 条目可以混合附加到工作树的 Linked work 里。
- GitHub Actions 检查失败会在工作树卡片上显示红色徽标，可以点开在 Orca 内查看失败日志。

### 9.5 每个仓库自定义 AI 动作

**Generate with AI**、**Generate pull request details with AI**、**Fix with AI**、**Resolve with AI** 都由 Source Control AI 动作配方驱动。可以在 **Settings → Git & Source Control → Action recipes** 里编辑全局默认或按仓库覆盖，为提交信息、PR 详情、分支名和聊天命名选择智能体、模型、推理强度（Effort）和提示词模板。

模板可用变量包括 `{basePrompt}`、`{branch}`、`{stagedFiles}`、`{stagedPatch}`、`{linkedIssue}`；PR 详情还支持 `{baseBranch}`、`{currentTitle}`、`{currentBody}`、`{commitSummary}`、`{changedFiles}`、`{patch}`。`{linkedIssue}` 只在工作区关联了 GitHub Issue 时展开为编号，使用像 `Fixes #{linkedIssue}` 这样的模板前要确认未关联时的结果是否合理。仓库覆盖存在时，修改全局默认不会改动该仓库的覆盖；设置页会列出哪些仓库与全局不同。

## 10. 内置浏览器与 Design Mode

### 10.1 按工作树隔离的 Chromium

每个工作树都有内嵌的真实 Chromium 浏览器，标签页、历史、Cookie 和存储按工作树隔离。适合边写代码边预览本地开发服务器，也适合让智能体打开文档、控制台或测试页面。

常用功能：

- 地址栏支持模糊匹配历史记录，输入 `?` 强制按网页搜索；默认搜索引擎可在设置里修改。
- 刷新、强制刷新、`Ctrl+F` 页面内查找；开发者工具在 `⋯` 菜单里打开，是否启用由设置决定。
- 链接路由：终端、Markdown 和编辑器里的 http(s) 链接可以在 Orca 浏览器或系统浏览器中打开；按住 `Shift` 点击可以临时反转默认行为。终端链接点击可以设为弹出操作菜单、直接打开或要求修饰键。
- 页面预览和响应式检查：工具栏支持缩放、适应宽度和视口模拟；CLI 可以用 `orca set device --name "iPhone 12"` 切到设备配置。
- **Memory Saver** 会在页面静默约 4 小时后释放内存，可在设置里调整。
- **Browser-use profiles**（**Settings → Browser → Profiles**）可以创建隔离的浏览器身份：独立 Cookie、可选的预置 Cookie 和视口大小；还能从 Chrome、Edge、Vivaldi 导入 Cookie（不导入 Google 登录）。右侧栏有内置的密码管理器，使用操作系统安全存储按 profile 加密；该功能在远程服务器流式渲染的页面和 Web 客户端不可用。
- 浏览器身份在 **Settings → Browser → Browser identity** 里选择 Native 或清理后的身份；Native 默认保留 Electron 身份但去掉 Orca token，对 Cloudflare、Google 登录和 WhatsApp Web 更友好。改动需要重启 Orca 生效。
- Chrome 扩展是实验性功能，在 **Settings → Experimental → Browser extensions** 开启后重启。它不适用于配对的服务器 profile 和流式页面；广告拦截类扩展暂时不能拦截，Tampermonkey 也不工作。
- 配对远程服务器的工作区可以选择页面在**本机设备**渲染还是**服务器流式**渲染，默认本机渲染，但流量仍经过远程服务器。
- 本地打开的 HTML 页面可以通过 **Share as artifact** 生成公开分享链接，文件上限 10 MiB；发布能力由 **Settings → Artifacts → Allow publishing public artifact links** 控制，链接需要 Orca 账号。

### 10.2 Design Mode：指哪改哪

Design Mode 把“这个按钮间距不对”变成发给智能体的结构化上下文：

1. 在工作树的内嵌浏览器里打开出问题的页面。
2. 点击浏览器工具栏的 **Annotate**，展开箭头菜单后可以选择 **Grab page element**；开启后也可以用快捷键 `A`、`G`、`D` 在工具间切换，按 **Done** 或 `Esc` 退出。
3. 点击页面上有问题的元素。Orca 会把该元素的 HTML、计算后的 CSS、裁剪后的截图，以及开发服务器提供 source map 时的源码文件和行号，作为附件放进当前活跃的智能体终端或聊天。
4. 在输入框里补充要求，例如：“这个卡片的内边距太紧，请调到和上方卡片一致。”
5. 智能体修改源码，热重载刷新页面。再次点击元素验证，必要时继续追加说明。
6. 满意后提交修改。

Design Mode 支持在一次浏览中把多条说明放进注释托盘，再一起发送；发送选项里的 **Include page details** 控制是否附带页面细节。未发送的注释在页面刷新、重新加载甚至应用重启后仍然保留。CLI 也可以用 `orca tab annotations` 读取当前标签的注释。

### 10.3 用 CLI 驱动浏览器

CLI 提供快照、操作、再快照的循环，适合脚本和智能体自动化测试页面：

```powershell
orca goto --url "https://example.com" --json
orca snapshot --json
orca click --element "@e3" --json
orca fill --element "@e1" --value "user@example.com" --json
orca screenshot --json
orca set device --name "iPhone 12" --json
```

`snapshot` 会返回带引用的元素列表（如 `@e1`、`@e3`），后续的 click、fill 等命令引用这些编号。如果返回 `browser_no_tab`，说明当前工作树还没有浏览器标签，可以用 `orca tab create --url ...` 打开一个。

## 11. Orca CLI 使用

### 11.1 定位、选择器和输出约定

CLI 是 `orca` 命令，用来操作正在运行的 Orca 运行时：脚本可以创建和检查工作树、启动和读取终端、打开文件和差异、驱动浏览器、管理自动化和分享 Artifacts。桌面应用和 SSH 主机上的托管服务器都提供这套能力。

常见工作树选择器：

| 选择器 | 含义 |
| --- | --- |
| `active` / `current` | 根据当前目录或终端上下文推断所在工作树 |
| `id:<worktreeId>` | 按工作树 ID |
| `name:<name>` | 按工作树名称 |
| `path:<绝对路径>` | 按工作树目录 |
| `branch:<分支名>` | 按分支 |
| `issue:<编号>` | 按关联 Issue |

远程运行时还可以使用服务端的完整选择器，例如 `id:<repoId>::<绝对路径>`。

大多数命令支持 `--json` 输出机器可读结果。编排命令（`orca orchestration ...`）成功时用 `--json` 输出单行 `{"ok":true,"result":{...}}`，失败或结果未确认时以非零状态退出，并向 stderr 输出 `error: <code>: <message>`；加 `--full --json` 会输出完整记录。等待期间编排命令每 15 秒向 stderr 写一行心跳 JSON，stdout 只保留最终结果。

### 11.2 运行时、仓库和工作树

```powershell
orca status --json
orca open --json
orca repo list --json
orca repo add --path "D:\work\shop-web" --json
orca repo set-base-ref --repo id:<repoId> --ref origin/main --json
orca repo search-refs --repo id:<repoId> --query main --limit 10 --json
orca repo hide --repo id:<repoId> --json
```

`repo hide` 只是从侧边栏和选择器里隐藏项目，不会停止它的终端、智能体或自动化；`repo unhide` 可以恢复显示。

工作树命令：

```powershell
orca worktree list --repo id:<repoId> --json
orca worktree ps --json
orca worktree current --json
orca worktree show --worktree active --json
orca worktree create --repo id:<repoId> --name fix-login --json
orca worktree create --name child-task --agent codex --prompt "Investigate the flaky login test" --json
orca worktree rm --worktree id:<worktreeId> --force --json
```

`orca worktree create --help` 展示了完整参数，常用参数包括：

- 目标与命名：`--repo`、`--project`、`--host`、`--name`、`--branch`、`--base-branch`。
- 起点与关联：`--reference`、`--reference-site`、`--issue`、`--pr`、`--linear-issue`、`--gitlab-issue`、`--gitlab-mr`。
- 智能体启动：`--agent`、`--prompt`、`--model`、`--effort`、`--surface chat|terminal`。
- Setup：`--setup run|skip|inherit`。
- 父子关系：`--parent-worktree`、`--parent-environment`、`--no-parent`；`--run-hooks` 控制删除时是否运行归档钩子。

例如，让 Codex 在新工作树里直接开始排查一个偶发失败测试：

```powershell
orca worktree create --name flaky-login-test --agent codex `
  --prompt "复现并修复登录页偶发竞态，先补测试再做最小修复" `
  --setup run --json
```

从 Orca 管理的工作树里运行这条命令时，新工作树默认被记为当前工作树的子工作树；需要明确的父子关系就用 `--parent-worktree active`，想保持独立就用 `--no-parent`。`--agent` 会在第一个终端启动指定智能体；`--prompt` 作为初始指令发给它。

### 11.3 工作树进度检查点

在自动化脚本或智能体工作流里，可以用注释告诉用户当前工作树进展到哪一步。Orca 会把注释显示在工作树卡片上，适合做轻量的进度同步：

```powershell
orca worktree set --worktree active --comment "reproduced failure; testing token refresh fix" --json
orca worktree set --worktree active --workspace-status in-review --unread --json
orca worktree current --json
```

`--workspace-status` 可以填 `todo`、`in-progress`、`in-review`、`completed` 或自定义状态 ID；`--unread` 在侧边栏打上未读点，`--read` 清除。写注释前先运行 `orca worktree current --json` 读取已有内容，避免覆盖目标或约束；注释可以写多行，第一行建议说明刚发生了什么、在哪里、下一步是什么。

### 11.4 终端、文件与标签

终端命令：

```powershell
orca terminal list --json
orca terminal read --json
orca terminal send --text "npm test" --enter --json
orca terminal wait --for tui-idle --timeout-ms 30000 --json
orca terminal create --worktree path:D:\work\shop-web --command "npm test" --json
orca terminal split --direction vertical --command "npm run dev" --json
```

`terminal send` 适用于 shell、开发服务器和 REPL。要给另一个智能体发消息，应使用 `orca orchestration send`（见第 12 节）；不要往终端里随意粘贴提示词来代替受管的编排消息。

文件命令会在目标工作树里打开标签，但不抢走当前焦点；加 `--focus` 会直接切换过去：

```powershell
orca file open src/App.tsx
orca file diff src/App.tsx --staged
orca file open-changed --mode both
```

当前目录不在目标工作树时，用 `--worktree <selector>` 指定目标。`open-changed --mode both` 适合一口气查看所有改动和暂存内容。

标签和浏览器 profile 相关命令位于 `orca tab ...`，例如 `orca tab create --url ...`、`orca tab list --json`、`orca tab annotations`、`orca tab profile list --json`。浏览器自动化命令见第 10.3 节。

### 11.5 搜索、清理和 Artifacts

```powershell
orca search "rate limit" --scope conversation --limit 20 --json
orca search "migration" --agent codex --since 2026-08-01T00:00:00Z --sort newest --json
orca search --index-status --json

orca workspace cleanup preview --json
orca workspace cleanup run --json
orca workspace cleanup report --json

orca artifacts share ./report.html --json
orca artifacts share ./notes.md --json
orca artifacts list --json
```

`orca search` 搜索已索引的智能体会话记录，默认搜索用户和助手的对话回合，不搜索工具输出。`workspace cleanup preview` 会解释每个工作树为什么会被删除或保留；`run` 立即应用当前规则，但每个工作树在删除前还会重新检查，不会强制删除；`report` 查看最近运行记录和下次运行时间。这些命令本身不会修改清理规则。

Artifacts 命令的具体子参数可用 `orca artifacts --help` 或参考 CLI 文档查看；发布公开链接需要 Orca 账号，并受设置里的公开分享开关控制。

### 11.6 插件、技能与 hooks 的 CLI

```powershell
orca skills list
orca skills get orca-cli
orca skills get orchestration --references
orca skills get orchestration --reference recovery-and-cleanup
orca skills get orchestration --full
orca skills install --skill orca-cli --skill orchestration
orca skills update --all --dry-run
orca skills update --all

orca agent hooks status --json
orca plugin create ./plugins/dusk --template theme --name "Dusk"
orca plugin validate ./plugins/dusk
orca plugin inspect ./plugins/dusk
```

`orca skills install` 和 `update` 使用 Orca 自己的安装计划器，不需要 `npx`，也不依赖运行时；它们给当前机器上的智能体安装对应技能。`orca plugin create/validate/inspect` 用于开发和检查插件包，详见第 14 节。

## 12. 自动化与多智能体编排

### 12.1 定时自动化（Automations）

定时自动化让一条提示词按计划在指定仓库或工作区里启动智能体。适合每工作日早上整理 Issue、每周检查依赖更新、定时总结变更等。可以用桌面 **Automations** 页面管理，也可以用 CLI 创建。

先创建一个禁用状态的自动化，检查和调好之后再启用：

```powershell
orca automations create `
  --name "Weekday triage" `
  --trigger weekdays `
  --time 09:00 `
  --prompt "Triage new issues and summarize blockers" `
  --provider codex `
  --repo my-repo `
  --disabled `
  --json
```

核心参数：

| 参数 | 说明 |
| --- | --- |
| `--name` | 自动化名称 |
| `--trigger` | 预设 `hourly`、`daily`、`weekdays`、`weekly`，标准 cron 表达式，或受限的 RRULE 字符串 |
| `--time`、`--timezone` | 触发时间与 IANA 时区 |
| `--prompt` | 每次运行发给智能体的指令 |
| `--provider` | 使用的智能体，如 `codex`、`claude` |
| `--repo` / `--workspace` | 在仓库里创建或选择工作，或在已有工作区里运行 |
| `--disabled` | 创建后先禁用 |
| `--precheck` | 定时运行前执行的 shell 命令，退出码为 0 才继续 |
| `--precheck-timeout` | 预检查超时秒数，默认 60 |
| `--reuse-session` / `--fresh-session` | 复用上一次的自动化终端，还是每次新开 |
| `--extra-agent-args` | 追加给智能体命令的参数，需要用等号形式传入 |

触发器只接受官方支持的形式。RRULE 只允许 `FREQ=HOURLY|DAILY|WEEKLY`、周规则使用 `BYDAY`、日/周规则使用 `BYHOUR` 和 `BYMINUTE`；`INTERVAL`、`COUNT` 等其他 RRULE 部分会被拒绝。没有预设名称的多天规则会按存储的计划显示。

预检查适合做低成本门槛，例如只在有请求评审的 PR 时才启动：

```powershell
orca automations create `
  --name "PR review" `
  --trigger hourly `
  --precheck "gh pr list --json number -q .[0].number" `
  --prompt "Review requested PRs" `
  --provider codex `
  --repo my-repo `
  --disabled `
  --json
```

预检查超时、报错或退出码非零都会跳过本次运行，历史里记为 `skipped_precheck`。而在界面里点击 **Run now** 或用 `orca automations run <automationId>` 手动触发时，会故意跳过预检查，方便立即验证。

如果自动化要固定在某台主机上的项目设置里运行，用 `--project <projectId或名称>` 和 `--host local|ssh:<target-id>|runtime:<environment-id>`；项目只在一台主机上设置时可以省略 `--host`。用 `--project-host-setup <id>` 可以直接指定已有的 setup。

高级选项：

- `--reuse-session` 只在已有工作区目标上使用，让后续运行继续在上一次运行的自动化终端里对话，而不是每次从空终端开始。用 `orca automations edit <id> --fresh-session --json` 切回每次新终端。
- `--extra-agent-args` 只接受模型和推理强度相关选项，以及 Claude 的 `--add-dir`、Copilot 的 `--context`、Pi 的 `--model`/`--thinking`。它只能用于每次全新会话，不能和 `--reuse-session` 同用。参数中带空格时按设置页约定加引号，保留反斜杠路径用单引号包裹。
- `--missed-run-grace-minutes 30` 允许把错过的运行在宽限期内补上。

管理命令：

```powershell
orca automations list --json
orca automations show <automationId> --json
orca automations edit <automationId> --enabled --json
orca automations edit <automationId> --missed-run-grace-minutes 30 --json
orca automations run <automationId> --json
orca automations runs --id <automationId> --json
orca automations remove <automationId> --json
```

在桌面端，**Automations** 页面会聚合本机和受支持远程主机上的计划，提供 Host 列、Host/Enabled/Last run/Agent 筛选，以及手动运行、暂停和查看运行历史。搜索框会匹配名称、项目和提示词文本。自动化依赖主机处于在线状态；如果电脑休眠，计划不会执行。

### 12.2 多智能体编排（Orchestration）

Orchestration 是实验性的多智能体协作层，位于 **Settings → Experimental**。它和普通的并行“三个智能体各干各的”不同，提供了带所有权和完成跟踪的结构化任务委派，适合需要依赖关系、完成回执或协调者的工作。

先理解五个对象：

| 对象 | 作用 |
| --- | --- |
| **Run** | 一个持久的命名空间和收件箱，用来组织一次协作；它本身不调度或放置 worker |
| **Task** | 带规格、依赖和状态的工作项，状态有 `pending`、`ready`、`dispatched`、`completed`、`failed`、`blocked` |
| **Dispatch** | 一个 Task 在某个终端上的一次尝试，是 `worker_done` 的生命周期权威 |
| **Message** | 收件箱消息，类型包括 `status`、`dispatch`、`worker_done`、`escalation`、`question`、`heartbeat` 等 |
| **Decision gate** | 由协调者创建的问题门，未解决前会阻塞对应任务 |

旧文档里可能出现的 `orca orchestration run`、`run-stop`、`coordinator-start`、`coordinator-stop` 已经退役，不会产生实际效果。应使用下面的 Run + worker 流程。

一个典型的受监督循环：

```powershell
orca orchestration run-create --objective "Split checkout QA and summarize blockers"

orca orchestration task-create --spec "Audit billing settings for mobile layout" --task-title "Billing audit"

orca orchestration worker-start --task <taskId> --worktree current --agent codex
# 或者为它新建一个子工作树：
orca orchestration worker-start --task <taskId> --worktree new-child --name billing-audit --agent codex --setup run
```

`worker-start` 的 `--agent` 接受 Orca 里启用的智能体 ID，如 `claude`、`codex`、`copilot`、`cursor`、`antigravity`、`opencode`。需要指定模型和推理强度时可以加 `--model`、`--effort`；`--effort` 依赖 `--model`，只对支持该等级的智能体和模型生效，且不能与复用终端窗格的 `--terminal` 同用。模型覆盖只作用于此次启动。

启动 worker 后结束协调者这一轮，Orca 会在 worker 回报、提问或停止时唤醒协调者。协调者用下面的命令逐条检查未读消息：

```powershell
orca orchestration check --run <runId>
```

Worker 完成时由 worker 所在终端发送 `worker_done`，必须带上 Task ID 和 Dispatch ID，并明确结果是成功还是失败：

```powershell
orca orchestration send `
  --type worker_done `
  --subject "Completed mobile audit" `
  --body "Fixed footer overlap; no follow-ups." `
  --task-id <taskId> `
  --dispatch-id <dispatchId> `
  --outcome succeeded `
  --files-modified "src/app/settings/Billing.tsx"
```

`worker_done` 的 `--outcome failed|succeeded` 只表示 worker 能否完成工作。即使发现代码有问题但调查已经完成，也属于 `succeeded`，具体问题写在正文里；`failed` 用于无法完成的情况，例如没有仓库访问权限。

每一步都有对应的检查与恢复命令：

```powershell
orca orchestration worker-show --dispatch <dispatchId>
orca orchestration worker-read --dispatch <dispatchId> --limit 50
orca orchestration worker-stop --dispatch <dispatchId>
orca orchestration worker-release --dispatch <dispatchId>
orca orchestration worker-keep-open --dispatch <dispatchId>
orca orchestration task-update --id <taskId> --note "正在跑集成测试"
```

- `worker-release` 会归档可检查的输出并关闭由协调者拥有的那个智能体终端；不要在返回 `release_pending` 或 `release_unknown` 时用范围过大的 `terminal close` 代替。
- `worker-keep-open` 或启动时的 `--keep-open` 会让 worker 完成后保持打开。
- `--retry-of <dispatchId>` 可以重试失败的任务，默认复用失败 worker 的工作区，除非另外指定 `--worktree`。
- worker 停在权限提示时，只有人能放行。协调者可以用 `deny --dispatch ... --prompt ... --reason ...` 拒绝并让 worker 换一条路；如果用户在编排设置里允许协调者批准，也可以用 `approve --dispatch ... --prompt ... --reason ...`。用户始终能看到批准/拒绝请求，先到的答复生效。

决策门让协调者把需要确认的问题显式挂到任务上：

```powershell
orca orchestration gate-create --task <taskId> --question "是否删除旧的 billing API 兼容层？" --options '["是","否"]'
orca orchestration gate-resolve --id <gateId> --resolution "否"
```

问题和选项的具体参数格式以 `orca orchestration gate-create --help` 为准。

消息系统既支持点对点发送，也支持组地址：

```powershell
orca orchestration send --to "@all" --subject "Heads up" --body "Pausing dispatches for a review."
orca orchestration send --to "@codex" --subject "Codex workers in this Run only"
orca orchestration send --to "@idle" --subject "Anyone free?"
orca orchestration send --to "run:<runId>" --subject "进度同步" --body "已完成第一阶段"
```

`@all`、`@idle`、`@claude`、`@codex`、`@opencode`、`@gemini`、`@droid`、`@grok`、`@cursor`、`@worktree:<id>` 等组地址只指向发送者所属 Run 的活跃 Dispatch；`@worktree:<id>` 包含该工作树里的协调者，`run:<runId>` 用来通知负责该 Run 的协调者。PowerShell 中组地址要加引号，否则 `@all` 可能被当成语法。`send` 的组地址不用于 `worker_done`。普通 `check` 按 FIFO 取出并标记一条未读消息；`--peek` / `--all` 不消费消息，`--all` 和 Run 的 `--peek` 最多显示 100 行，排空邮箱要重复 `check` 直到没有消息。

Worker 需要向协调者提问时用 `orca orchestration ask --question "..." --options '["选项一","选项二"]'`；它记录问题后立即返回，需要阻塞等待答复时加 `--wait`。协调者也可以显式建立决策门，首个 resolution 生效，后续重复提交同一答案会成功，提交不同答案会以 `answer_conflict` 失败。

联邦 worker：需要在另一个项目或已配对电脑上创建工作树时，先用 `orca host list --json` 和 `orca project setups --environment <id> --json` 找到目标主机上状态为 `ready`、拥有非空 `repoId` 且 `hostId` 为 `local` 的 setup，然后给 `worker-start` 加上 `--on <主机名>`、`--repo id:<repoId>`、`--worktree new-top-level` 或 `new-child`。跨主机发送消息时用 `dispatch:<dispatchId>` 或 `run:<runId>` 寻址，后续命令通过 Dispatch ID 自动路由，不要重复传 `--on`。

Orchestration 的完整规则较多，官方建议用 `orca skills get orchestration --full` 阅读完整指南，并安装技能让智能体按规范操作。普通并行试错场景不需要上编排，直接用工作树和 `worktree create --agent` 更简单。

### 12.3 电脑操控（Computer Use）

`orca computer` 是 beta 能力，用于驱动本机应用窗口。它通过可访问性树和截图完成“观察 → 操作 → 再观察”的循环，适合 CLI 或文件系统无法完成的桌面 GUI 操作。常用命令组：

```powershell
orca status --json
orca computer permissions --json
orca computer capabilities --json
orca computer list-apps --json
orca computer get-app-state --app <应用ID> --json
orca computer click --app <应用ID> --element <元素> --json
orca computer set-value --app <应用ID> --element <元素> --value "新值" --json
orca computer hotkey --key Ctrl+A --json
```

`get-app-state` 返回树形结构（`result.snapshot.treeText`）和与上次相比的变化（`snapshot.treeDiff`），支持 `--query`、`--max-elements`、`--element-index`、`--window-id`、`--full-tree`、`--no-screenshot` 等过滤参数。对敏感输入使用 `--value-stdin` / `--text-stdin`，避免把密码放进命令行参数。工具会拒绝 `Alt+F4`、`Win+L` 等退出或锁屏快捷键，除非显式传 `--allow-system-shortcut`；在 Windows/Linux 上执行真实指针或键盘操作前需要 `--restore-window`。更多细节见 `orca skills get orca-computer-use`。

### 12.4 移动模拟器

CLI 还可以通过 Orca 的移动模拟器桥接驱动 iOS Simulator（需要相应的模拟器环境）：

```powershell
orca emulator list --json
orca emulator attach "<设备名或UDID>" --json
orca emulator tap 0.5 0.7 --json
orca emulator type "hello" --json
orca emulator rotate landscape_left --json
orca emulator kill --json
```

坐标使用 0 到 1 的归一化值；可以用 `--device`、`--emulator` 或 `--worktree` 指定目标。模拟器命令作用域是当前活跃工作树。

## 13. 远程运行与移动端

### 13.1 SSH 主机

在 **Settings → SSH** 里点击 **Add Target**，填写主机、用户、端口和可选的身份文件，或者打开 **OpenSSH config** 选择器，从 `~/.ssh/config`（包括 `Include` 的文件）里挑选已有别名预填。点击 **Test** 验证连接后保存。支持口令保护的私钥、键盘交互式多因素认证（OTP、MFA 提示会转交给你回答）、Kerberos/GSSAPI 主机，以及 FIDO2 安全密钥；后两者会走系统 OpenSSH 传输。

首次连接时，Orca 会在目标主机上安装并运行自己的托管 Orca 服务器，不需要你预装特定 Node.js 版本。如果 Linux 主机缺少匹配的预编译 `node-pty` 二进制，Orca 会在主机上编译，需要 `make`、C++ 编译器和 `python3`（不同发行版的安装命令见官方 SSH 文档）。首次配置或更新时如果无法下载 Node.js 运行时，连接错误里提供 **Use a Node.js mirror…** 或 **Settings → Advanced → Network** 里配置镜像。

使用方式：创建工作树时，在 **Run on** 里选择该 SSH 目标。Orca 会：

- 在远程主机上创建 Git worktree。
- 在远程运行智能体。
- 同步文件事件，编辑器、差异和浏览器仍留在本地界面中。
- 断线后智能体继续运行；重连时重新附着终端并恢复滚动输出，连接期间输入的按键会保留并按顺序送达。
- 关闭桌面应用不会杀死远程终端，因为它们由远程主机上的托管服务器持有。
- 断开的工作树卡片上会显示 **Connect** 或重连按钮，也可以从状态栏的 SSH 状态芯片操作。

安全与管理：

- Orca 会将内置 SSH 连接的主机密钥与系统已知主机和已保存记录比较；未知主机按策略接受并记住指纹，变更或异常的密钥会在索要密码前被拒绝。`StrictHostKeyChecking yes` 拒绝未知主机，`no` / `off` 接受但不保存信任记录。
- 默认情况下，远程主机上的 `orca` 命令只能操作该主机自己的终端，不能控制你的桌面或其他主机。需要时在 **Settings → SSH** 编辑该主机，在 **Advanced Connection** 开启 **Allow this host's orca CLI to control Orca**。
- **Orca on your SSH hosts** 区域可以查看每个主机上托管服务器的版本和终端数量，执行 **Update**、**Roll back**、**Recover** 或 **Stop**。
- 在 SSH 工作树里，文件或文件夹右键可以下载到本地；文件夹下载需要 SFTP 递归传输支持。
- 在 **Open in** 菜单里配置 VS Code、Cursor 或 Zed 后，可以把 SSH 工作树直接交给支持 Remote SSH 的编辑器打开。

### 13.2 WSL 主机

在 Windows 上，Orca 可以把 WSL 2 发行版当作主机，让该主机的 Git、文件访问和终端在 Linux 里原生运行，而不是绕经 Windows 路径。WSL 主机默认开启，开关位于 **Settings → Remote Orca Servers → WSL hosts → WSL distros as hosts**。

首次连接时，Orca 会在发行版里安装自己的小型 Orca 服务器；如果关闭了 WSL 主机总开关，已有保存的 WSL 主机不会自动连接，也不能新增 WSL 主机或把项目迁移到 WSL 主机，但仍可手动点 **Connect**。WSL 1 发行版会列出来但不能作为主机运行。Windows 上也可以让 Codex 使用 WSL 里的隔离账号主目录，在账号切换器里添加 WSL 账号即可。

### 13.3 远程 Orca 服务器

Remote Orca Server 让一台电脑持有项目、工作树、终端、智能体会话和账号，另一台电脑只负责显示界面和发送操作。推荐搭配 Tailscale 使用。

在作为服务器的电脑上：

1. 安装并登录好智能体、`gh` 等工具。
2. 打开 Orca 桌面版，进入 **Settings → Remote Orca Servers**。
3. 在 **Share this computer** 里点击 **Share**（已有链接时显示 **Manage**）。
4. **Who will open the link** 选择 **Another device**。
5. **Address** 选择 Tailscale 地址（通常以 `100.` 开头）或合适的内网地址。
6. 点击 **Create link**，复制生成的 **Access link**。

在作为客户端的电脑上：

1. 打开 **Settings → Remote Orca Servers**，点击 **Add server**。
2. 粘贴 Access link，填写易识别的名称。
3. 点击 **Add server**，如果状态是 **Disconnected**，点 **Connect**。

Access link 等同于访问该运行时的密码，不要发到公开渠道。服务器上可以在 **Active links** 里逐个 **Revoke** 撤销；创建新链接会替换之前未使用的旧链接，但已经配对的客户端保持自己的授权直到被撤销。不要把 Orca 端口直接映射到公网，优先使用 Tailscale、WireGuard、可信局域网、SSH 转发或带认证的隧道。

无桌面环境的服务器使用 `orca serve`：

```bash
# macOS / Windows
orca serve --pairing-address 100.64.1.20

# Linux 上命令名不同
orca-ide serve --pairing-address 100.64.1.20
```

可选参数：

```bash
orca serve --port 6768 --bind 100.64.1.20 --pairing-address 100.64.1.20
```

- `--bind` 指定监听接口；`--pairing-address` 只决定生成链接里嵌入的地址。
- `orca serve` 默认只接受来自 localhost、局域网和 Tailscale 地址的客户端；需要公网访问时才加 `--allow-public`。加 `--refuse-public` 可以在旧配对存在时仍拒绝所有公网地址。
- macOS/Linux 支持 `orca serve --supervise` 和 `orca serve service install/status/uninstall` 把服务器安装成用户级后台服务；Windows 暂时没有这个服务安装能力。
- 同一台电脑不要同时运行桌面分享和 `orca serve`。
- 如果只需要 Linux 无头服务器，发行页还提供约 60 MB 的独立服务器压缩包 `orca-server-linux-<arch>.tar.gz`，包含 `orcad`、Node 运行时和 `orca-ide`，不需要桌面依赖。

注意：远程服务器上的登录不会从你的笔记本自动带过去。需要在服务器上安装并登录 Codex、Claude Code、`gh` 等工具；无头服务器可用 `orca account add --agent codex` 管理 Claude/Codex 账号，Bots 等云连接需要在服务器上执行 `orca auth login` 登录 Orca 账号。

### 13.4 云虚拟机（按工作区环境，实验性）

在 **Settings → Experimental → Cloud VM** 启用后，可以让智能体使用 `orca-per-workspace-env` 技能为仓库编写环境配方（`orca.yaml` 里的 `environmentRecipes` 加上创建、挂起、恢复、销毁生命周期命令）。创建工作树时在 **Run on** 里选择该配方，Orca 会调用你云账号里的 Vercel Sandbox、Fly、Modal、Docker 或其他提供方创建环境，并通过配方输出的配对链接或 SSH 信息连接。Orca 不提供托管 VPS，费用、账号和镜像都由你负责。

### 13.5 手机伴侣（Beta）

Orca Mobile 提供 iOS 和 Android 应用，可以配合桌面版或 Remote Orca Server 使用。在手机上查看智能体状态、聊天、终端滚动输出、发送终端输入、浏览文件、进行简单提交和 PR 操作、切换账号、查看用量。桌面端始终是智能体的真实宿主，手机只是视图和控制器。

配对方式：

1. 在桌面端打开 **Settings → Mobile**（如果是配对远程服务器，先在 Settings 主机选择器选中该服务器，再打开 **Mobile**）。
2. 选择手机连接方式：**Relay**（需要服务器登录 Orca 账号，可走蜂窝网络或任意 Wi-Fi）或 **Local only**（手机和服务器在同一局域网或 Tailscale 网络中）。
3. 生成二维码或配对码，在手机应用里点 **Pair** 扫码或输入配对码。

配对码有有效期，桌面端当前版本的移动配对约 10 分钟有效。配对成功后，手机获得对配对主机的持久访问权，可以读写工作区文件、向终端发送输入和控制智能体。丢失手机时，应在每台配对桌面的 Mobile 设置里移除该设备并确认撤销成功，同时用设备管理工具锁定或擦除手机。不要把配对码发给不可信的人。

手机端主要功能包括：查看工作树和会话标签、按“需要你 / 工作中 / 空闲”分组、在 Chat UI 和终端视图间切换、上下文 `@` 文件、图片附件、语音听写、Quick Commands、简单 Source Control 和 PR 审查、账号切换与用量显示，以及创建新工作区。

## 14. 技能、插件、Bots 与通知

### 14.1 技能（Skills）

Orca 内置并分发一组供智能体阅读的技能文档。它们不是模型，而是给智能体的操作指南，让智能体知道如何正确调用 Orca 的能力。内置主题包括：

| 技能 | 用途 |
| --- | --- |
| `orca-cli` | 使用 Orca CLI 操作工作树、终端、仓库和浏览器 |
| `orchestration` | 多智能体编排完整流程、placement、恢复与清理 |
| `orca-computer-use` | 通过 `orca computer` 操控桌面 GUI |
| `orca-linear` | Linear 任务操作 |
| `orca-emulator`、`orca-emulator-android` | 移动模拟器操作 |
| `orca-per-workspace-env` | 按工作区环境与云虚拟机配方 |
| `orca-plugin-authoring` | 插件开发 |

安装和更新方式：

```powershell
orca skills list
orca skills get orca-cli
orca skills get orchestration --full
orca skills install --skill orca-cli --skill orchestration
orca skills update --all --dry-run
orca skills update --all
```

也可以用 `npx skills add https://github.com/stablyai/orca --skill <名称> --global` 安装到智能体的全局技能目录。Orca 会把未修改的技能存根随应用自动更新；如果你手工改过存根，Orca 会保留你的修改并给出提示和替换选项，不会静默覆盖。设置页的技能面板还会扫描 Claude、Codex、`.agents`、OMP 等技能来源。要发布自己的技能，需要先在设置里打开 **Share Skills → Allow agents and Orca CLI to publish skill links**（默认关闭），分享链接需要 Orca 账号，且可以撤销。

MCP 服务器和技能是两套东西：技能是给智能体看的文档，MCP 是给智能体调用的工具服务。MCP 配置见第 8.7 节。

### 14.2 插件（Plugins）

插件可以增加主题、语法高亮、编辑器、面板或工具，位于 **Settings → Plugins**。插件系统默认开启。

安装官方主题的流程：在插件页搜索 `Orca Midnight`，确认发布者是 `stablyai` 且为官方插件，点击 **Install**，然后到 **Settings → Appearance** 选择。其他安装来源包括 Git URL、Git 标签或提交 SHA、本地文件夹；安装前应检查发布者和插件申请的权限，因为插件 worker 对这台电脑有完整访问权限。

自定义目录（Catalog）是一个 Git 仓库，根目录包含 `orca-catalog.json`，列出可用插件及其版本。在 **Settings → Plugins** 点击 **⋯ → Catalog sources…** 添加目录 URL 和分支（通常是 `main`），团队就能共享自己的插件集合。企业环境可以使用集中管理的目录。开发插件的基本命令：

```powershell
orca plugin create ./plugins/dusk --template theme --name "Dusk"
orca plugin validate ./plugins/dusk
orca plugin inspect ./plugins/dusk
```

插件发布流程包含生成固定版本的发布条目和校验 `orca-catalog.json`，具体字段参考官方插件文档。

### 14.3 Bots

Bots 让一个带名字、职责、记忆和自动化的智能体常驻在一个文件夹里，从自己的聊天、Slack、GitHub、Linear 或计划任务接收工作，用这台电脑上登录的 Claude Code、Codex 等智能体执行，并回到提问的地方汇报结果；需要你决策时在 Orca 的 **Needs you** 里等待答复。

基本事实：

- 每个 bot 位于一台电脑上的一个文件夹中，配置文件、记忆和能力都是普通文件；聊天历史保存在该电脑的 Orca 存储里。
- Bot 使用该电脑上的智能体登录和额度。电脑必须开机在线；把 bot 放在常开的配对服务器上更可靠。
- 从零创建：在侧边栏 **Bots** 点击 `+` → **New bot** → **Start from scratch**，或者从模板开始。填写名字、头像和一句话职责，核对运行电脑、智能体、模型和推理选项后创建。
- 需要代码改动时，bot 会把任务交给运行在独立工作树里的 worker 智能体，worker 的改动不会碰你的主检出，完成后 PR 回到 bot。
- 在任意 Orca 聊天里输入 `@` 可以提及 bot 拉入对话。Bot 自己的 Home Chat 可以随时接手查看其状态、待处理事项和已完成工作。
- 连接 Slack、GitHub、Linear 需要在 bot 的 **Connectors** 标签里配置，并登录 Orca 账号；Slack 每个 workspace 需要一次性的 App Configuration Token，有些 workspace 需要管理员批准 bot 应用。
- **Who can ask** 控制谁可以向 bot 提问。默认只有你自己。添加队友前要明白：他们的请求会以**你的权限、在你的电脑上**执行。文档还提醒，某些 bot 行为规则只是指示性的，不能当成强制隔离边界；只添加你愿意让其使用你电脑和账号的人。
- 从 Slack/GitHub/Linear 发来的请求，在电脑离线时最多等待一天，直到电脑恢复在线。

Bots 的便利性来自“用你已有的订阅和电脑干活”，风险也来自同一处。不要把它当成面向公网的多租户服务，也不要把高权限连接器与不可信的用户群放在一起。

### 14.4 通知、Agents feed 与 Artifacts

Orca 知道智能体是真正完成还是仅仅暂停，并据此发送通知：

- **Agent-finished pings**：智能体从工作状态转为空闲时，可以触发系统通知、提示音和工作树上的小徽标。结构化聊天的一次成功回合则改为把标签和工作树标为未读，不发送系统通知或提示音。
- 标题栏的持久铃铛显示所有工作树的未读通知，点击通知会跳到对应工作树和窗格；macOS 上未读数还会显示为 Dock 徽标。
- **Settings → Notifications** 可以按类别开关系统通知、声音、徽标，设置自定义提示音（支持 MP3、WAV、OGG、M4A、AAC、FLAC）和音量，按工作树右键可以静音该工作树的提示。**Machines** 区域选择哪些机器的事件可以在当前电脑弹窗。
- 侧边栏的 **Agents** 条目打开 **Agents feed**，跨所有工作树按时间展示智能体完成、阻塞问题、未读状态、工作树创建等事件，支持过滤和多选操作。
- 启用 **Settings → Experimental → Activity Center** 后还会出现统一的 **Activity** 收件箱，汇总已完成的回合、等待你输入的智能体、**Needs you** 里的 bot 事项和访问请求，已读/未读状态在配对设备之间同步。

**Artifacts** 用来把本地 HTML 页面或 Markdown 生成公开的只读分享链接。可以在打开的 HTML 页面或 Markdown 编辑器里点 **Share as artifact**，也可以用 `orca artifacts share/update/list/delete`。文件大小上限 10 MiB，需要登录 Orca 账号，并且受 **Settings → Artifacts → Allow publishing public artifact links** 控制。链接是公开的，分享前要确认内容里没有密钥或内部信息。

## 15. 设置与快捷键速查

设置界面全部可以用 `Ctrl+,`（macOS `Cmd+,`）打开，然后在搜索框输入关键词。主要面板：

| 面板 | 关键内容 |
| --- | --- |
| General | Orca CLI、更新行为与更新延迟、Open in 菜单、UI 缩放、默认工作区名前缀、新工作树默认主机、字体/换行/行尾、折叠未改动区域 |
| Appearance | 主题、强调色、密度、界面字体、编辑器字体、最小化到托盘、状态栏开关、**Usage percentages**、语言（含简体中文） |
| Chat UI | 默认用 Chat 还是终端打开智能体、跟进消息排队、重启恢复、**Inline visuals**、字体和宽度、自动命名 |
| Git | 默认 base ref 解析、提交签名、外部 Git 编辑器、自动根据工作改名、GitHub API 配额显示 |
| Terminal | 字体、主题、光标、背景不透明度、默认 shell、预测性回显、终端数量上限、OSC 52、Ghostty/Warp 导入 |
| Quick Commands | 保存全局或项目范围的终端命令和智能体提示词 |
| Agents | 已安装智能体、默认智能体、检查 CLI 更新、各智能体 Command/Arguments/环境、权限模式、folder trust、状态钩子、保持电脑唤醒 |
| MCP servers | 按主机管理 MCP 服务器、共享进程、目录和自定义服务器 |
| AI Provider Accounts | Claude/Codex/OpenCode/Devin/Antigravity/GLM 账号与自动切换 |
| Browser | Profile、密码管理器、默认缩放、Design Mode 默认值、开发者工具、远程工作区渲染方式、链接路由、搜索引擎 |
| Artifacts | Orca 账号、允许发布公开 Artifacts、删除确认 |
| Integrations | GitHub（走本机 `gh`）、Linear、Jira、Bitbucket Cloud、MiniMax |
| Notifications | 各类通知开关、自定义声音、机器级过滤 |
| Voice | 语音听写开关、麦克风、模型选择、语言、静音超时、AI 清理 |
| SSH / Remote Orca Servers | SSH 目标、密钥口令、复用连接、托管服务器、WSL 主机、配对远程服务器与访问链接 |
| Shortcuts | 所有快捷键查看与重新绑定 |
| Repository | 每个仓库的 base ref、hooks、AI 覆盖、图标、MCP 开关、Worktree Shared Paths |
| Plugins | 插件目录、自定义目录、自动更新 |
| Experimental | Activity Page、Agent 休眠、Agent Dashboard、浏览器扩展、Cloud VM 等实验功能 |

常用默认快捷键（Windows / Linux）：

| 操作 | 快捷键 |
| --- | --- |
| 打开设置 | `Ctrl+,` |
| Quick Open 当前工作树文件 | `Ctrl+P` |
| 打开 Jump Palette | `Ctrl+Shift+J`（macOS 为 `Cmd+J`） |
| 在全部标签中切换 | `Ctrl+Shift+]` / `Ctrl+Shift+[` |
| 同类型标签切换 | `Ctrl+Alt+]` / `Ctrl+Alt+[` |
| 关闭所有编辑器标签 | `Ctrl+Alt+W` |
| 当前/悬停工作树删除 | `Ctrl+Shift+Backspace` |
| 终端向右拆分 / 向下拆分 | `Ctrl+Shift+D` / `Alt+Shift+D` |
| 浮动终端 | `Ctrl+Alt+A` |
| Chat UI 与终端切换（支持的会话） | `Ctrl+Shift+F11` |
| 添加审查评论 | `Ctrl+Shift+A` |
| 在差异中跳到下一处 / 上一处更改 | `F7` / `Shift+F7` |
| 在查找框内查找 | `Ctrl+F` |
| 切换 Markdown 富文本 / 原始编辑器 | `Ctrl+Shift+M` |

## 16. 故障排查

### 16.1 智能体无法启动

先在普通终端里直接运行对应的智能体 CLI。如果普通终端里也失败，检查 CLI 安装、登录和网络；如果只在 Orca 里失败：

- 在 **Settings → Agents** 确认 CLI 的路径在运行工作区的主机上可见；非标准路径就填完整 **Command**。
- 点标签上的 **Restart** 芯片重试。
- 检查权限模式、folder trust 以及自定义的启动参数或环境变量是否覆盖了默认值。
- 查看 `%APPDATA%\Orca\logs` 下的日志。

### 16.2 工作树创建失败

常见原因和检查方法：

- 起始引用还没拉取：在仓库终端里运行 `git fetch origin` 后重试。
- 目标目录或分支已经被占用：换一个分支名，或删除旧的同名工作树。
- 本地分支无法创建：`git status`、`git worktree list` 查看是否处于未完成操作或已有检出。
- Setup 失败：查看 **Setup** 终端输出；Windows 上 setup 默认按 `.cmd` 运行，不要把需要 PowerShell 语法的命令在未声明的情况下当作 PowerShell；需要 Bash 时确保配置了 Git Bash 并在脚本首行写 `#!`。
- `.worktreeinclude` 或 `orca.yaml` 配置未生效：检查是否在正确的检出中编辑、是否存在重复键或 YAML 错误、路径是否存在于主检出且被忽略。用 `git check-ignore -- 路径` 验证忽略状态。没有警告不代表配置被接受。

### 16.3 差异视图不更新或内容不对

先点击差异工具栏的刷新按钮，强制 Orca 重新读取工作树。在外部终端执行了 rebase、reset 等操作后，可能需要手动刷新；如果仍然不对，用 `git status` 和 `git diff` 在终端确认仓库的真实状态。

### 16.4 CLI 找不到命令或连接不上运行时

- 确认已经在 **Settings → General → Orca CLI** 注册，并重新打开终端。
- Windows 如果仍找不到，直接用完整路径调用或把 `C:\Users\floyd\AppData\Local\Programs\orca\resources\bin` 加入用户 `PATH`。
- macOS 的注册会把 shim 放进 `~/.local/bin`，确认这个目录在 `PATH` 中。
- Linux 用 `orca-ide`，不要通过 `command -v orca` 判断是否存在。
- 如果提示无法连接运行时，先确认 Orca 桌面程序已经启动且没有停在旧版本；再运行 `orca status --json`。确认当前终端里调用的 `orca` 就是 Orca 安装目录里的那一个，没有指向其他旧安装或不同的用户环境。

### 16.5 内置浏览器和远程终端问题

- 浏览器返回 `browser_no_tab`：当前工作树没有浏览器标签，先打开一个或运行 `orca tab create --url ...`。
- SSH 能连上但远程终端失败：多数情况是远程托管服务器或 Node 运行时下载问题。在连接错误里尝试 **Use a Node.js mirror…**，或在 **Settings → Advanced → Network** 配置镜像。Linux 主机还可能缺少 `make`、C++ 编译器和 `python3` 来编译 `node-pty`。在 **Settings → SSH Hosts** 查看托管服务器状态和确切失败原因，在 **Orca on your SSH hosts** 里更新、回滚或恢复。
- SSH 文件下载可以但“Download Folder”不可用：连接可能只走了系统 OpenSSH，无法递归传输文件夹，用 SFTP 支持的连接或改用 `tar`、`scp`。
- Open in VS Code/Cursor/Zed 灰显：只对 SSH 工作树可用，不适用于 Remote Orca Server 的活动运行时，并且编辑器配置必须是预设或单个可执行文件，不能是多参数 shell 命令。
- Kerberos 登录失败：运行 `klist` 确认票据有效，检查 OpenSSH 配置中该主机启用了 `GSSAPIAuthentication yes`，然后重新导入或测试目标。
- WSL 主机不自动连接：确认 **Settings → Remote Orca Servers → WSL hosts** 中的开关处于开启状态，并手动点击 **Connect**。

### 16.6 Codex 特定问题

- `path must be shorter than SUN_LEN`：更新 Orca 到 1.4.212 或更高版本。较新的 Orca 会自动关闭受影响账号主目录的 Codex 后台 daemon，不需要移动账号或修改 `~/.codex/config.toml`。
- Codex 账号切换后终端仍使用旧账号：已经运行的终端会保持启动时的账号，切换后重启终端。Codex 聊天会在下一条消息前切到当前账号。
- 包装脚本导致钩子不触发或账号无效：检查是否覆盖了 `CODEX_HOME`，按 8.4 节修改脚本或建立 `~/.codex` 符号链接。
- 看不到 `codex agents` 或桌面端共享的 Codex 会话：这是每个 Codex 终端独立 server 的默认行为，可通过关闭 **Run each Codex terminal on its own server** 或设置 `ORCA_CODEX_ISOLATE=0` 恢复共享。

### 16.7 GitHub 面板、Checks 和 Tasks 不刷新

Orca 通过 `gh` CLI 访问 GitHub，几乎总是认证、权限、速率限制或网络问题，而不是 PR 面板本身坏了。排查顺序：

```bash
gh auth status -h github.com
gh api user
gh api rate_limit --jq '.resources.core'
```

- 检查登录是否有效、token 是否有 `repo`、`read:org`、`project` 等所需 scope，以及是否缺少组织的 SSO 授权。
- 查看 GitHub API 速率限制。GitHub 对每个 `gh` 用户有每小时配额，REST 核心和 GraphQL 各有额度，搜索额度更低。可以在 **Settings → Git → GitHub API Budget** 查看 Orca 测得的剩余额度，但这个探测可能滞后。
- 检查是否在环境中设置了 `GITHUB_TOKEN` 或 `GH_TOKEN` 覆盖了 `gh` 的登录配置；必要时临时清除后再试。
- 如果 Orca 说找不到 GitHub CLI，但终端里 `gh` 明明可用，可能是 `PATH` 上某个 `gh` 启动器卡住了。Orca 会尝试跳过卡住的启动器，使用能通过版本检查的副本；仍不行时检查 PATH 顺序和启动器。
- 在远程主机上操作 GitHub 时，`gh` 必须在远程主机上登录，而不是只在本地登录。

### 16.8 Profile 文件冲突与恢复

如果 Orca 发现 profile 的 JSON 副本和 SQLite 副本都可读但内容不一致，会在启动时显示两者的保存时间，让你选择 **Use SQLite (Recommended)**、**Use JSON** 或 **Quit** 先自行检查。选择后 Orca 会应用所选副本并重启。不要随意手工删除 profile 文件，尤其不要把含凭据的文件发到公开 Issue。

### 16.9 Windows 内存持续下降

Orca 这类工具会频繁启动大量短生命周期进程（hooks、`git status` 轮询、智能体 CLI）。如果某个有问题的内核驱动持有已退出进程的引用，这些内存会算在分页表或内核内存里，任务管理器看起来不像任何应用在占用。官方文档记录过一类已知原因：旧版 AMD 集成显卡驱动 `amdkmdag.sys`（31.0.24002.92 / Adrenalin 24.1.1 相关）。

检查线索：

- 任务管理器 → 详细信息 → PID 列。Windows 会复用 PID，正常情况下 PID 值通常在几万以内；如果 PID 达到几十万甚至更多，而进程数量正常，可能是已退出进程没有被释放。
- 用 RAMMap 查看分页表（Page Table），正常情况下只有几百 MB。

处理方式：安装 AMD 官方新版驱动（文档测试过 32.0.21045.5002），带 MUX 开关的笔记本切到独显模式也能阻止泄漏；释放已经泄漏的内存要用 **重启**，不要用“关机”，因为开启快速启动时关机不会清理内核状态。

### 16.10 性能与日志

- 不活跃时关闭工作树；每个工作树都会保留文件监视器。
- 分屏里开很多浏览器标签是内存占用最大的场景，优先关掉不需要的浏览器。
- 反馈问题前收集日志：macOS `~/Library/Application Support/Orca/logs`，Windows `%APPDATA%\Orca\logs`，Linux `~/.config/Orca/logs`。
- 应用内反馈入口是 **Help → Send Feedback**；崩溃报告在 Windows/Linux 标题栏 Orca 标志旁的 `···` 应用菜单里。GitHub Issues 和 Discord 链接见官方故障排查页。

## 17. 推荐工作流与检查清单

### 17.1 日常使用的推荐节奏

1. **开始任务前**：确认主检出切换到需要更新的分支并拉取最新远端，或让 Orca 在创建工作树时选择正确的 start-from ref。
2. **并行探索**：对同一问题建 2 到 3 个工作树，分别使用不同智能体或不同提示策略；任务名写清楚目的。
3. **启动时检查一次依赖**：打开第一个工作树后确认 setup 脚本、共享目录和 `.worktreeinclude` 生效，再批量创建其余工作树。
4. **用状态标志驱动切换**：先处理黄色“需要你”的工作树，再回来看其他结果；不要盯着旋转标志干等。
5. **先批注再让智能体返工**：打开 Diff 用 Annotate AI Diff 标出所有问题，一次性发送，减少来回轮次。
6. **提交前跑验证**：在终端运行测试和构建；让 pre-commit hooks 正常执行，不要用跳过 hooks 的方式“修好”提交。
7. **推送后马上建 PR**：用 AI 生成标题和描述后再人工检查，特别确认 base 分支、草稿状态和关联的 Issue。
8. **善后**：删除落选工作树和已合并分支；启用自动清理前先预览匹配范围。
9. **沉淀仓库配置**：把 setup 命令、默认标签、共享目录和 `.worktreeinclude` 提交进仓库，把密钥放进 Secrets & environment，而不是发给每个同事一份口头说明。

### 17.2 新仓库接入清单

- [ ] 主检出位于干净的默认分支，并已执行 `git fetch origin`。
- [ ] 已经在普通终端登录所需智能体 CLI，并在 Orca **Settings → Agents** 确认识别成功。
- [ ] 已确定仓库 base ref，并确认 `gh` 或 GitLab 等集成登录完成（如需 PR/Issue 功能）。
- [ ] 已在主检出准备 `orca.yaml`：`scripts.setup`、`setupAgentStartupPolicy`、`defaultTabs`、必要的 `worktree.sharedDirectories`。
- [ ] 已准备 `.worktreeinclude`，只列出主检出里真实存在且被 Git 忽略的字面路径。
- [ ] 已在 **Settings → Repository** 确认 setup 运行策略（自动 / 询问 / 跳过）和命令来源（YAML / 本地 / 两者）。
- [ ] 已在 **Project Settings → Secrets & environment** 配置普通变量和按主机绑定的密钥，并用 **Check** 验证就绪。
- [ ] 已检查权限模式：如果不希望默认 Yolo，切到 Manual 或 Auto。
- [ ] 如团队使用 MCP 或技能，已经在新会话里验证加载成功；仓库 `.mcp.json` 保持只读。
- [ ] 已确认远程主机、WSL 或 Remote Orca Server 上的工具、登录和 Node 镜像可用（如果使用远程模式）。
- [ ] 已确认备份或隐私边界：不提交 `.env`，不公开 `%APPDATA%\orca` 目录，不把 Access link 和配对二维码发给无关人员。

### 17.3 安全清单

- Worktree 不是沙箱。对不信任的仓库或提示词，使用 **Manual** 或 **Auto** 权限，不要默认 Yolo。
- 审查共享目录和文件链接：通过链接写入会修改主检出里的原始文件。
- 密钥只在 **Secrets & environment** 里保存，不写入 `orca.yaml`、`.worktreeinclude`、提交信息或聊天记录。
- 第三方 MCP 服务器、插件和 hooks 都可能在你的权限下运行。只安装来源可信的插件和服务器，定期检查已安装列表。
- Bots 连接 Slack、GitHub、Linear 时，严格维护 **Who can ask**；bot 使用你的权限操作你的电脑。
- 远程访问使用 Tailscale、局域网或安全隧道，不直接暴露 Orca 端口；定期在服务器上撤销不再使用的 Access link 和手机配对。
- 公开 Artifact 链接前检查 HTML/Markdown 是否包含内部信息。

### 17.4 最小命令速查

```powershell
# 运行时
orca status --json

# 仓库与工作树
orca repo list --json
orca worktree ps --json
orca worktree current --json
orca worktree create --name fix-login --repo id:<repoId> --json
orca worktree set --worktree active --comment "完成复现，正在修复" --json
orca worktree rm --worktree id:<worktreeId> --force --json
orca workspace cleanup preview --json

# 终端与文件
orca terminal list --json
orca terminal send --text "npm test" --enter --json
orca terminal wait --for tui-idle --timeout-ms 30000 --json
orca file open src/App.tsx
orca file diff src/App.tsx --staged

# 浏览器
orca goto --url "http://localhost:3000" --json
orca snapshot --json
orca screenshot --json

# 会话与上下文
orca search "rate limit" --scope conversation --limit 20 --json
orca agent hooks status --json
orca mcp list --json
orca skills list

# 自动化与编排
orca automations list --json
orca orchestration run-create --objective "拆分并跟踪任务"
orca orchestration check --run <runId>
```

Orca 的价值不在于某个单一功能，而在于把“隔离工作树、可并行的智能体、行级审查、可配置的仓库初始化、命令行和远程宿主”串成了一个闭环。先把第 3 节的三智能体流程在自己的仓库里跑通，再按需要逐项接入 `orca.yaml`、CLI、自动化或远程服务器，学习成本最低，也最容易判断哪些功能真正适合自己的工作方式。
