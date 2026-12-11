# Focused Agent Styles

One skill, eight ways to answer. When the skill is active, replies are short by default and start with the style name. The agent chooses a style for the task; you can always name the one you want.

## Start here

1. **Install it.** Follow [Install for your agent](INSTALL.md), or copy this prompt into your agent:

   > Read https://github.com/PYSYS-UX/focused-agent-styles and its INSTALL.md. Show me how to install Focused Agent Styles for the app I’m using and how to activate it in a new chat. Ask which app if you can’t tell. Don’t change anything until I approve.

2. **Start a new chat.** Some agents can load the skill automatically; others need you to select it. Use the exact command or picker in the [installation guide](INSTALL.md). Pasting the URL alone does not install it.
3. **Ask normally.** “What is a README?” calls for **Direct**. “Give me three ideas” calls for **Brainstorm**. “Which would you choose?” calls for **Decide**. The first reply should show the chosen style, not a separate welcome message.
4. **Take control when you want.** Say **“Use Review”** to choose a style, or **“More detail”** to expand just one reply. You don’t need eight commands.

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
