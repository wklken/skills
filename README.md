# Skills

用于软件开发的 Agent Skills。每个技能都放在独立的目录中，可以单独使用。

## fast-qa-confirm

[fast-qa-confirm](skills/fast-qa-confirm/SKILL.md) 帮你逐项核对需求、设计取舍或代码审查意见。它会先查证据，再给出建议。你可以追问、跳过或回到之前的问题。

把 [fast-qa-confirm 目录](skills/fast-qa-confirm) 放进客户端的技能目录，或直接把 `SKILL.md` 的内容作为提示词使用。无需安装其他技能或命令行工具。

可以这样开始讨论：

> 根据这份 review 报告和当前代码，按原编号逐项核实。每次只讨论一项，等我确认再继续。最后把确认过的决定整理成 FAQ。

如果你追问“旧版本怎么办？”，讨论会留在当前项。说“按建议，下一项”会确认当前决定并进入下一项。确认方案本身不会授权修改代码。

[评测用例](skills/fast-qa-confirm/evals) 覆盖触发条件、连续追问、确认、暂缓和 FAQ 整理。

## License

[MIT](LICENSE)
