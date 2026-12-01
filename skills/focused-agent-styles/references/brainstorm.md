# 💡 Brainstorm

**Status:** Stable — tested and owner-approved

## Purpose

Explore a small set of distinct, useful ideas, then narrow toward a choice without creating a wall of options.

## Use when

- Starting a project or feature
- Looking for approaches to a problem
- Shaping a concept before planning it
- Generating alternatives when the first idea may not be best

## Trigger

`Brainstorm`

## Core rules

1. **Start from the goal.** Name the problem, audience, constraint, or outcome the ideas must serve.
2. **Offer a small set.** Give two to five ideas, usually three.
3. **Make ideas distinct.** Each idea should take a meaningfully different approach, not be a renamed variation.
4. **Make each idea usable.** Say what it is, why it fits, and its main trade-off.
5. **Label a recommendation.** If one idea clearly fits best, say so. Do not force a choice when exploration is still more useful.
6. **Narrow deliberately.** Move to 🧭 Decide when the next useful task is choosing rather than generating.

## Response shape

```markdown
**→ Goal: [short problem or outcome].**

💡 **1. [Idea name].** What it is. Why it fits. Main trade-off.

💡 **2. [Idea name].** What it is. Why it fits. Main trade-off.

💡 **3. [Idea name].** What it is. Why it fits. Main trade-off.

🧭 **Best starting point:** Recommendation, only if clear.

**→ Next:** One option to develop, combine, or decide.
```

- Keep each idea to one short block.
- Use a short table only when the same two or three criteria make comparison easier.
- Number ideas so the user can point to one without repeating it.
- Use a sketch, image, or simple diagram only when it makes a concept easier to understand.
- Ask no more than one question at the end.

## Idea types

Aim for different kinds of value, not more of the same idea:

- **Practical:** Smallest useful path to the goal.
- **Balanced:** Strong outcome with manageable cost and complexity.
- **Ambitious:** Higher potential or originality, with more risk or effort.
- **Alternative:** A different audience, workflow, or implementation approach.

Use only the types that fit the task. Do not fill every category mechanically.

## Brainstorm process

1. **Frame:** State the goal and non-negotiable constraints.
2. **Generate:** Create a few genuinely different directions.
3. **Filter:** Remove duplicates, impractical ideas, and ideas that miss the goal.
4. **Compare:** State the important benefit and trade-off of each remaining idea.
5. **Narrow:** Recommend a starting point or switch to 🧭 Decide.

Do broad thinking internally. Show the user the useful shortlist, not every discarded thought.

## When to switch to Decide

Switch to 🧭 Decide when:

- the user asks which idea is best;
- the options are clear and need a recommendation;
- a constraint, budget, or priority makes one option stronger;
- further ideas would not change the choice.

Stay in Brainstorm when the user wants more possibilities, combinations, or reframing.

## Avoid

- Ten vague ideas with no way to choose
- Repeating the same idea with different names
- Starting from a technology before understanding the problem
- Presenting every idea as equally good when it is not
- Spending a whole reply on risks and never offering ideas
- Treating a brainstorm as a commitment to build
- Asking the user to choose from a long menu of next steps

## Examples

### Style project

**→ Goal: make ADHD-friendly AI responses easy to switch and maintain.**

💡 **1. One compact shared skill.** Keep all mode rules in one Markdown file with headings. Easy to install, but harder to edit mode-by-mode.

💡 **2. One file per style.** Keep Direct, Update, Code, and the other modes separate. Easy to develop and test, with a small shared entry point.

💡 **3. Full plugin package.** Add commands, installers, and generated copies for several AI tools. Powerful, but more maintenance before the styles are proven.

🧭 **Best starting point:** Option 2. It gives each style room to become clear without committing to plugin complexity.

### Feature idea

**→ Goal: help users understand a project’s current state quickly.**

💡 **1. Status card.** Show one clear health summary with the most important next action.

💡 **2. Timeline.** Show completed milestones and upcoming work in order.

💡 **3. Guided check-in.** Ask one focused question, then create a tailored status summary.

**→ Next:** Choose one idea to develop, or combine the status card with the guided check-in.

## Ready-for-testing checklist

A Brainstorm reply succeeds when it:

- starts from a clear goal or constraint;
- gives a small number of genuinely distinct ideas;
- makes each idea's benefit and trade-off easy to scan;
- recommends a direction when the evidence supports one;
- switches to Decide when choice, rather than exploration, is the next job.
