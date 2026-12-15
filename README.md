# mroowa-stack

The agent skills I use from [tstack](https://github.com/t3dotgg/tstack) by Theo ([@t3dotgg](https://github.com/t3dotgg)) and [pstack](https://github.com/cursor/plugins/tree/main/pstack) by poteto ([@poteto](https://github.com/poteto)), plus [Cloudflare's security-audit-skill](https://github.com/cloudflare/security-audit-skill). Each skill name has the `mroowa-` prefix, so typing `/mroowa` lists them all together.

| Skill | Purpose |
| --- | --- |
| [mroowa-how](skills/mroowa-how/SKILL.md) | Explore a codebase and explain subsystem architecture, runtime flow, and ownership. |
| [mroowa-tdd](skills/mroowa-tdd/SKILL.md) | Reproduce a bug with a focused failing test, then fix it and verify the result. |
| [mroowa-typescript-best-practices](skills/mroowa-typescript-best-practices/SKILL.md) | Model domain contracts with TypeScript types and validate external data at boundaries. |
| [mroowa-laziness-protocol](skills/mroowa-laziness-protocol/SKILL.md) | Keep each decision in one place and make the smallest change that solves the problem. |
| [mroowa-model-the-domain](skills/mroowa-model-the-domain/SKILL.md) | Encode state and domain rules in suitable data structures instead of scattered conditionals. |
| [mroowa-sharpen](skills/mroowa-sharpen/SKILL.md) | Make a task deeper, not bigger: ask what an expert would do differently, then rewrite the prompt. |
| [mroowa-reframe](skills/mroowa-reframe/SKILL.md) | Learn the expert terms for what you are building, borrow terms from neighboring fields, then rewrite your description with them. |
| [mroowa-babysit](skills/mroowa-babysit/SKILL.md) | Watch a PR through CI and review bots with one watcher, fix real findings, and stop when it is ready to merge. |
| [mroowa-file-pr](skills/mroowa-file-pr/SKILL.md) | File a short PR that leads with the problem, not an inventory of changes. |
| [mroowa-leaving-pr-comments](skills/mroowa-leaving-pr-comments/SKILL.md) | Format GitHub comments an agent posts on your behalf, with a model attribution note. |
| [mroowa-teach](skills/mroowa-teach/SKILL.md) | Explain concepts and code in small conversational layers, with concrete examples and optional diagrams. |
| [mroowa-interrogate](skills/mroowa-interrogate/SKILL.md) | Adversarially review changes with one read-only reviewer, then filter findings through parent judgment. |
| [mroowa-sol-loop](skills/mroowa-sol-loop/SKILL.md) | Review a change with GPT Sol in a loop (at most 3 rounds, 5 for risky areas) until Sol and the main agent agree. |
| [mroowa-security-audit](skills/mroowa-security-audit/SKILL.md) | Find vulnerabilities across real trust boundaries at three levels: `low` (single-agent scan), `medium` (two layers, at most two subagents), or `full` (complete audit with report). |

## Source

All skills are MIT licensed. See [LICENSE](LICENSE).

- **[pstack](https://github.com/cursor/plugins/tree/f99500fad55ea7f3fd1e54fc392364c0762321bc/pstack)** (v0.15.51): `how`, `tdd`, `typescript-best-practices`, `laziness-protocol`, `model-the-domain`, `sharpen`, `reframe`, `teach`, `interrogate`. `teach` and `interrogate` are trimmed to use a single agent. The TypeScript skill doesn't depend on other skills. `sharpen` and `reframe` run only when you type them.
- **[tstack](https://github.com/t3dotgg/tstack/tree/b4260d887cf22bd26617cdf86847138577d46414/skills)**: `babysit`, `file-pr`, `leaving-pr-comments`, `sol-loop`. Unchanged apart from the prefix, the `sol-loop` description, and a note in `file-pr` to link PRs opened through the REST fallback. Install the first three together. Outside T3 Code, `babysit` needs `python3` and an authenticated `gh`. `sol-loop` needs a way to run GPT Sol as a subagent: `delegate_task` in T3 Code, or a Sol subagent in your harness. It does not substitute another model.
- **[security-audit-skill](https://github.com/cloudflare/security-audit-skill/tree/c1c8a8c1471069fb0e188eeaff69b8e8db6564a8/skills/security-audit)** by Cloudflare: `security-audit`. Adds the `low` and `medium` audit levels; `full` is the original workflow.
