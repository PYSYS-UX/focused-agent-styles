# Focused Agent Styles

A portable Agent Skill that gives AI assistants eight clear, focus-friendly response modes.

## Status

**Stable.** The eight styles were tested in real conversations and approved by the project owner for general use.

## Styles

| Emoji | Style | Use it for |
|---|---|---|
| 🎯 | [Direct](skills/focused-agent-styles/references/direct.md) | Default: straight to the point |
| 📋 | [Update](skills/focused-agent-styles/references/update.md) | Progress, status, blockers, next action |
| 💻 | [Code](skills/focused-agent-styles/references/code.md) | Building, debugging, and testing |
| 📚 | [Teach](skills/focused-agent-styles/references/teach.md) | Learning one idea at a time |
| 🧭 | [Decide](skills/focused-agent-styles/references/decide.md) | Comparing choices and making a recommendation |
| 🔎 | [Research](skills/focused-agent-styles/references/research.md) | Grounded findings and sources |
| 🧪 | [Review](skills/focused-agent-styles/references/review.md) | Issues, strengths, risks, and fixes |
| 💡 | [Brainstorm](skills/focused-agent-styles/references/brainstorm.md) | Exploring ideas before choosing one |

## Temporary override

Say **More detail**, **Explain more**, or **Walk me through it** to expand one reply without changing the active style.

## Use with Hermes

- The shared skill entry point is [skills/focused-agent-styles/SKILL.md](skills/focused-agent-styles/SKILL.md).
- Keep the full mode system as a skill. Hermes can auto-load it for each new conversation with `skills.auto_load: [focused-agent-styles]`.
- Keep a short, durable communication baseline in `SOUL.md`; do not duplicate the whole style system there.
- The skill folder contains its own supporting files, so it can be copied or symlinked intact by skills-compatible agents.

## Install

See [INSTALL.md](INSTALL.md) for Claude Code, Codex, GitHub Copilot, Grok Build, and Hermes instructions.

## Agent-assisted installation

If you are asking another agent to install this repository, say: **“Read `INSTALL.md` and install `focused-agent-styles` for [agent name]. Keep the whole skill directory, including `references/`, together.”**

See [TESTING.md](TESTING.md) for the release decision and ongoing revision policy.

## License

MIT. See [LICENSE](LICENSE).
