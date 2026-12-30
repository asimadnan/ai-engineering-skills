# AI engineering skills

Skills for AI agents, one set per topic. A skill is a short file of instructions that an agent reads before it starts a task.

## Discovery: understand the work before you build

| Skill | When to use it |
|---|---|
| [prepare-business-interview](plugins/discovery/skills/prepare-business-interview/SKILL.md) | Before a first meeting with someone whose work you may automate |
| [settle-what-good-looks-like](plugins/discovery/skills/settle-what-good-looks-like/SKILL.md) | After it, to settle disagreements and agree a pass mark |

They go with the guide [How to Interview a Business Expert Before You Build an AI Agent](https://asimadnan.com/deep-dives/interview-business-expert-ai-agent).

## Install

In Claude Code, copy a skill's folder into `.claude/skills/` in your project. With another agent, paste the contents of `SKILL.md` into the chat.

These were drafted with the help of AI. They have been tested with Claude, and not yet with other agents.

## Licence

MIT
