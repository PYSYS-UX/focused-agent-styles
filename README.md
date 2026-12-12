# Focused Agent Styles

**Focused Agent Styles** is one skill with eight ways to answer. Each style fits a task: **🎯 Direct** gives a quick answer, **🧪 Review** puts the biggest issues first, and **📚 Teach** explains one idea at a time. Direct is the default for everyday questions. The agent picks a style for the task unless you name one.

**Why it helps:** Find the answer, the important caveat, or the next action without reading a wall of text.

**How replies look:**

- Start with the style name and emoji, then give the answer.
- Separate short blocks with blank lines. Use bullets for separate points and numbers for steps.
- Bold what matters. Pair status emojis with text labels, and explain an assumption only if it changes the answer.

[Install for your app](INSTALL.md) · [Set up ChatGPT for Excel](INSTALL.md#chatgpt-for-excel) · [See all eight styles](#styles)

Once the skill is active, ask normally, say **“Use Review”** to pick a style, or say **“More detail”** for one longer reply.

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

## Suggest an improvement

Have an idea? Open an issue with the prompt, the reply, and what you’d improve. If you already have wording, open a pull request for owner review.

## About this project

The [shared skill](skills/focused-agent-styles/SKILL.md) defines style selection; the linked references define each style. See [testing and limits](TESTING.md) for what was tried in real conversations. Use and adapt the skill under the [MIT license](LICENSE).
