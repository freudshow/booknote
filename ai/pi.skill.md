在 Pi 中，技能通过 `/skill:<技能名>` 调用。启动新会话后，若刚安装过技能，先执行：

```
/reload
```

`grill-me` 实际上是一个路由器，它的内容要求继续调用 `grilling`。Pi 没有 Claude Code 的 `Skill` 工具，所以建议直接调用：

```
/skill:grilling
```

然后输入目标，例如：

```
/skill:grilling
我想给这个项目增加用户登录功能。请逐轮追问，检查需求、边界条件和技术方案，暂时不要修改文件。
```

Pi 当前默认没有启用 `plan-mode` 扩展。可以临时这样启动：

```
$plan = "$env:APPDATA\npm\node_modules\@earendil-works\pi-coding-agent\examples\extensions\plan-mode\index.ts"
pi -e $plan --plan
```

进入后可用：

```
/plan
```

或按 `Ctrl+Alt+P` 切换计划模式。然后按这个顺序使用：

```
/plan
/skill:grilling
我准备实现……请先通过提问澄清设计，完成后输出 Plan，不要修改文件。
```

计划模式下只能读取和分析，不能编辑文件。完成 grilling 并确认方案后，再执行 `/plan` 退出计划模式，然后让 Pi 执行计划。

`oh-my-pi` 如果兼容 Pi 的命令接口，使用相同的 `/plan`、`/skill:grilling` 和 `Ctrl+Alt+P`。
