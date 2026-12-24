# Matt Pocock 技能安装记录与使用方法

本文记录本机安装 `mattpocock/skills` 版本 1.3.2 的实际操作，并说明如何在 DFCode、Pi Agent 和 Oh My Pi 中使用。命令使用 Windows PowerShell。

## 安装结果

| 智能体 | 本次实际操作 | 验证结果 |
| --- | --- | --- |
| DFCode | 把插件清单中的 27 个技能复制到 `%USERPROFILE%\.config\dfcode\skill` | 文件齐全；`dfcode skill list` 能列出 `grill-me`、`grilling` 等技能 |
| Pi Agent | 把同样的 27 个技能复制到 `%USERPROFILE%\.pi\agent\skills` | 文件齐全；Pi 文档确认该目录是全局技能目录 |
| Oh My Pi | 当时没有向其独立目录安装，也没有验证它能否自动发现 Pi 目录 | 本机 `omp` 使用独立的 `~/.omp` 配置；请使用下文的 `--skill` 方式显式加载并验证 |

**更正：**此前我说 Oh My Pi 与 Pi 共用技能目录，这一说法没有经过验证。本次复制操作只写入了上表中的 DFCode 和 Pi 目录，不能据此认定 Oh My Pi 已自动加载这些技能。

## 一、获取技能源文件

本次先在 Codex 中添加市场并安装插件：

```powershell
codex plugin marketplace add mattpocock/skills
codex plugin add mattpocock-skills@mattpocock
```

安装成功后，本机插件文件位于：

```text
C:\Users\floyd\.codex\plugins\cache\mattpocock\mattpocock-skills\1.3.2
```

其中 `.claude-plugin\plugin.json` 的 `skills` 数组列出 27 个正式技能。技能本身分布在 `skills\engineering` 和 `skills\productivity` 下；每个技能目录包含 `SKILL.md`，部分还带有其他文件。复制时需要保留完整目录。

该路径是 Codex 的版本化缓存路径。以后升级插件或在其他电脑操作时，应将下面的 `$sourceRoot` 改成实际版本的路径。Codex 安装插件本身不会自动安装到其他智能体。

## 二、复制到 Pi 和 DFCode

本次使用下面的 PowerShell 命令，按插件清单逐项复制。目标目录中的同名技能可能被覆盖；如已修改过同名技能，先备份或比较后再运行。

```powershell
$ErrorActionPreference = 'Stop'
$sourceRoot = 'C:\Users\floyd\.codex\plugins\cache\mattpocock\mattpocock-skills\1.3.2'
$manifest = Get-Content (Join-Path $sourceRoot '.claude-plugin\plugin.json') -Raw |
    ConvertFrom-Json

$destinations = @(
    "$env:USERPROFILE\.pi\agent\skills",
    "$env:USERPROFILE\.config\dfcode\skill"
)

foreach ($destination in $destinations) {
    New-Item -ItemType Directory -Force -Path $destination | Out-Null
    foreach ($skillPath in $manifest.skills) {
        $source = Join-Path $sourceRoot ($skillPath -replace '^\./', '')
        $skillName = Split-Path $source -Leaf
        Copy-Item -LiteralPath $source `
            -Destination (Join-Path $destination $skillName) -Recurse -Force
    }
}
```

例如，`skills\productivity\grill-me` 复制后分别成为：

```text
C:\Users\floyd\.pi\agent\skills\grill-me\SKILL.md
C:\Users\floyd\.config\dfcode\skill\grill-me\SKILL.md
```

这是按清单复制，不包含仓库中未列入插件清单的实验性或其他目录。两份副本不会随 Codex 插件更新而自动更新；升级后需要检查新清单并重新复制。

## 三、验证和使用

### DFCode

在 PowerShell 执行：

```powershell
dfcode skill list
```

输出中应能看到 `grill-me`、`grilling` 等技能。打开 DFCode 后，可以直接告诉它：

```text
请使用 grilling 技能审视这个方案。先逐轮提问，确认需求和设计，暂时不要修改代码。
```

### Pi Agent

进入项目目录并启动 Pi：

```powershell
cd D:\repo\daughter
pi
```

如果 Pi 在复制技能前已经启动，在 Pi 中输入 `/reload`；也可以重启 Pi。然后显式调用：

```text
/skill:grilling 我想实现一个功能，请逐轮追问需求和设计，暂时不要修改代码。
```

`grill-me` 是一个转发技能，其内容要求调用 `grilling`。它使用了特定宿主的 `Skill` 工具表述，因此在 Pi 中直接使用 `/skill:grilling` 更明确。其他技能同样可以用 `/skill:<技能名>` 调用，例如 `/skill:tdd`。

### Oh My Pi

本机可执行命令是 `omp`。根据本机 `omp --help`，可以用 `--skill` 显式加载发现路径之外的技能；以下命令加载已经复制到 Pi 目录的 `grilling`：

```powershell
omp --skill "$env:USERPROFILE\.pi\agent\skills\grilling"
```

进入后输入：

```text
请使用已加载的 grilling 技能，逐轮追问我的方案。先不要修改代码。
```

这是按本机帮助信息提供的显式加载方法，尚未通过实际模型会话验证。`omp` 支持独立配置和 profile，因此不要假设它默认扫描 Pi 的全局目录；如果命令未加载技能，请检查启动提示或 `omp --help`。同样可以将 `--skill` 后的路径换成其他技能目录。

## 四、在 Pi 中先规划再使用 grilling

本机 Pi 1.10.0 自带 `plan-mode` **示例扩展文件**，但当前配置没有默认启用它。可以在 PowerShell 临时加载并直接进入计划模式：

```powershell
$plan = "$env:APPDATA\npm\node_modules\@earendil-works\pi-coding-agent\examples\extensions\plan-mode\index.ts"
pi -e $plan --plan
```

进入后已经处于计划模式，直接输入：

```text
/skill:grilling 我准备实现……请先逐轮提问，明确需求和方案，最后给出计划，不要修改代码。
```

该扩展的 `/plan` 和 `Ctrl+Alt+P` 都是切换开关：已经通过 `--plan` 进入时，再执行一次会退出计划模式。它禁用内置编辑和写入工具，并过滤 Bash 命令，但其他活动工具可能仍可用；不要把它当作完整的安全沙箱。确认方案后，可按扩展提示选择执行，或退出计划模式再要求执行。

Oh My Pi 是独立程序，本机 `omp --help` 中的 `--plan` 接受的是模型名称，并非上述 Pi 示例扩展的开关。不要直接套用 Pi 的启动命令；请以 Oh My Pi 当前版本的界面命令和帮助为准。
