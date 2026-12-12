# T9 Texting

Your agent has a flip phone now. It still knows the difference between “tests passed” and “shipped.”

```text
tmrw works. lmk if 3:30 p.m. PT is good.
PR #42 is up. tests pass locally; CI is still running.
```

A Markdown-only [Agent Skill](https://agentskills.io/specification) for the agent's replies to you. It leaves code, commands, dates, errors, and messages drafted for other people alone. No dependencies, hooks, credentials, or runtime.

## Install manually

Clone this repository. Copy the entire `skills/t9-texting` directory into the appropriate skills folder:

| Agent | Personal (all projects) | Project only |
| --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills) | `~/.agents/skills/` | `.agents/skills/` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills/` | `.claude/skills/` |

The installed path should end in `t9-texting/SKILL.md`. Start a fresh session if the agent doesn't see it. Other Agent Skills hosts can use the same directory if they support local skills.

## Use it

- Codex: invoke `$t9-texting`.
- Claude Code: invoke `/t9-texting`.
- In chat: say `t9 on`, `t9 lite`, `t9 max`, or `t9 off`. Try explicit invocation if the agent doesn't pick up the wording.
- For default-on, add a line to the agent's own standing instructions: “Use t9-texting in classic mode for direct replies to me unless I say t9 off. Leave artifacts and high-stakes instructions unstyled.”

The mode is a writing instruction, not a host setting. Whether it sticks across turns or context compaction depends on the host. There is no numeric encoding or token-saving guarantee.

See the [skill](skills/t9-texting/SKILL.md) and [smoke tests](tests/smoke-tests.md).
