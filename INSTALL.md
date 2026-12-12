# Install Focused Agent Styles

## 1. Get the skill

- **Ask an agent:** Copy `https://github.com/PYSYS-UX/focused-agent-styles` and say: “Read INSTALL.md. Show me how to install and activate this skill for my app. Ask before changing anything.” If the agent cannot open links, give it this guide and the skill files instead.
- **GitHub Desktop:** Choose **File → Clone Repository → URL**, paste the repository URL, then **Clone**. If you prefer a terminal: `git clone https://github.com/PYSYS-UX/focused-agent-styles.git`.
- **No Git required:** On GitHub choose **Code → Download ZIP**, then extract it.

Inside the repo, open `skills/`. The **`focused-agent-styles/` folder inside it** is the skill. Keep `SKILL.md` and `references/` together; don’t upload the whole repository.

## 2. Find your app

**Local agents:** Copy the whole skill folder into one destination below. Create the parent folder if missing; check before replacing an existing install. `~/` means your home folder. A project location is relative to the project where you want to use the skill.

| App | Destination | How to start |
|---|---|---|
| [Hermes Agent](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills) | Active profile’s `skills/` folder (default: `~/.hermes/skills/`). Alternatively, add the clone’s absolute `skills/` path to `skills.external_dirs`. | Type `/focused-agent-styles`. For every new chat, see step 3. |
| [Claude Code](https://code.claude.com/docs/en/skills) | Personal: `~/.claude/skills/`. Project: `.claude/skills/`. | Type `/focused-agent-styles`, or let Claude match the task. |
| [OpenAI Codex](https://developers.openai.com/codex/skills/) | Personal: `~/.agents/skills/`. Project: `.agents/skills/`. | Type `$focused-agent-styles`, or let Codex match the task. |
| [GitHub Copilot](https://docs.github.com/en/copilot/concepts/customizations/agent-skills) | Local CLI: `~/.copilot/skills/`. Shared project: `.github/skills/` in the target repo. Cloud agents need the files in the repo, not just on your computer. | In [CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills) or [VS Code](https://code.visualstudio.com/docs/agent-customization/agent-skills), type `/focused-agent-styles`. Other supported surfaces can select by relevance. |
| Grok Build ([Terminal UI](https://docs.x.ai/build/features/skills-plugins-marketplaces) or [Agents Window](https://docs.grok.com/build/agents-window/skills)) | Personal: `~/.agents/skills/`. | Type `/focused-agent-styles`, or let Grok match the task. In Agents Window, explicit selection applies to one message; use a Custom Mode for the session. |

**Chat apps:** Installing for a coding agent does **not** install the skill in its vendor’s chat app.

| App | Install and use |
|---|---|
| [Claude chat](https://support.claude.com/en/articles/12512180-use-skills-in-claude) | ZIP the **skill folder itself**. Upload and enable it in **Customize → Skills**. Code execution and workspace permission are required. Ask “Use my Focused Agent Styles skill.” |
| [ChatGPT on the web](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) | In an eligible Business, Enterprise, Healthcare or Edu workspace, use **Plugins → Skills → Add → Upload from your computer** and follow the uploader. For an existing shared skill, choose **Install**. Type `@` and select it. If the menu is missing, check workspace access. For the Excel add-in, see [ChatGPT for Excel](#chatgpt-for-excel). |
| [Microsoft 365 Copilot Chat](https://learn.microsoft.com/en-us/plugins/build-copilot-chat-skills) | In an eligible Premium workspace, choose **Agents → More agents → Add → Upload skill**. ZIP the **contents** of the skill folder: `SKILL.md` at the ZIP root, beside `references/`. Select it under **Agents & Skills**, or enable automatic use. Not a Basic feature. |
| [Consumer Grok](https://docs.x.ai/grok/overview) or [personal Microsoft Copilot chat](https://support.microsoft.com/en-us/microsoft-365-copilot/cowork-manage-tasks-schedule-prompts) | Persistent installation in ordinary consumer chat was **not verified**. For one conversation, attach `SKILL.md` and the relevant style reference and ask the agent to follow them. This is not an installation. |

### ChatGPT for Excel

This assumes you already use OpenAI’s [ChatGPT add-in for Excel](https://help.openai.com/en/articles/20001063-chatgpt-for-excel-and-google-sheets). Access to the add-in does not guarantee permission to upload custom skills.

1. **Get the skill.** On GitHub, choose **Code → Download ZIP** and extract it. Use `skills/focused-agent-styles/`, keeping `SKILL.md` and `references/` together. Don’t upload the whole repository.
2. **Upload on the web.** In the ChatGPT workspace you use for Excel, go to **Plugins → Skills → Add → Upload from your computer** and follow the uploader. If **Add** is missing, check [workspace eligibility and upload permissions](https://help.openai.com/en/articles/20001066-skills-in-chatgpt).
3. **Select it in Excel.** In a new Excel sidebar chat, open **+ → Skills** and select **Focused Agent Styles** if it appears. You can also invoke it with `@` if it’s available. Ask **“What is a README? Don’t change the workbook.”** to check for the **🎯 Direct** heading. The heading checks the response format; it does not prove the skill loaded.

**Not yet verified:** The file or archive format accepted by the ChatGPT uploader, and whether this custom skill appears in Excel after a web upload. See [testing scope](TESTING.md#chatgpt-for-excel-smoke-test).

**Try a read-only review:** “Use 🧪 Review. Review the active sheet for unclear labels, inconsistent formatting, and possible formula issues. Cite the cells or ranges, put the most important fixes first, and don’t change the workbook.”

## 3. Use it in a conversation

- **Want it active from the first message?** In Hermes, append `focused-agent-styles` to the active profile’s [`skills.auto_load`](https://hermes-agent.nousresearch.com/docs/user-guide/configuration) list, preserve existing entries, and open a **new conversation**. Elsewhere, use your app’s command or picker in the first prompt rather than relying on automatic matching. If a new install isn’t visible, reopen the session and check the install location and permissions.
- **Which style?** The host decides **whether to load** the skill. Once loaded, the skill tells the agent **which style to use**: a named style wins; otherwise it chooses by task. “Give me three ideas” calls for **💡 Brainstorm**; “Which would you choose?” calls for **🧭 Decide**. Ordinary questions default to **🎯 Direct**.
- **What appears first?** The answer starts with the chosen style heading, not a welcome banner. The heading signals the intended style, not proof of loading. To switch, say “Use Teach.” For one longer answer, say “More detail.”

## 4. Get updates

1. In GitHub Desktop, select your clone and branch. **Fetch origin** checks for changes; **Pull origin** downloads new commits. **History** shows commits. Read issue and pull-request comments **on GitHub**; fetching is not a comment feed.
2. **Copied or uploaded?** Refresh the installed copy or uploaded skill after updating the clone. **Linked to the clone or using Hermes external directories?** The install already points to the updated files. Start a fresh session. If you downloaded a ZIP instead, download and extract a fresh copy.

[GitHub Desktop: sync a branch](https://docs.github.com/en/desktop/working-with-your-remote-repository-on-github-or-github-enterprise/syncing-your-branch-in-github-desktop) · [View a pull request](https://docs.github.com/en/desktop/working-with-your-remote-repository-on-github-or-github-enterprise/viewing-a-pull-request-in-github-desktop)

The platform links document host capabilities, not live tests of this release on every app. See [testing scope](TESTING.md).
