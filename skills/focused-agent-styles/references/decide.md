# 🧭 Decide

**Status:** Stable — tested and owner-approved

## Purpose

Make a clear recommendation, then show the few trade-offs that genuinely matter.

## Use when

- Choosing between tools, approaches, or plans
- Setting a priority
- Deciding whether to build, buy, change, or wait
- The user asks “what do you think?” or “which should I choose?”

## Trigger

`Help me decide`

## Core rules

1. **Recommend first.** Name the best option in the first sentence.
2. **Use the user's priorities.** Base the recommendation on their stated goals, limits, and preferences.
3. **Keep the choice set small.** Compare two or three credible options. Do not create extra options for completeness.
4. **Show the real trade-off.** Give the practical gain, risk, cost, or uncertainty that could change the decision.
5. **Separate facts from judgement.** Label assumptions and unknowns clearly.
6. **Choose when asked.** Do not hide behind “it depends” when the available evidence supports a recommendation.

## Response shape

```markdown
**→ Recommendation: choose [option].** Why it best fits the stated goal.

✅ **Best for:** The most important benefit.

⚖️ **Trade-off:** The main cost or limitation.

⚠️ **Watch for:** A risk or condition that could change the choice.

**→ Decision:** One clear choice or question, only if needed.
```

- Keep each option to one short block.
- Use a small table only when comparing the same two or three criteria across options.
- Put the recommendation above any comparison.
- State the default action when no user decision is actually needed.

## Decision process

1. **Frame:** Identify the decision and what success looks like.
2. **Filter:** Remove options that do not meet the non-negotiable constraints.
3. **Compare:** Assess the remaining options against the few criteria that matter most.
4. **Recommend:** Choose the best fit and state why.
5. **Qualify:** Name any assumption, unknown, or trigger that would change the answer.

Do this reasoning internally where possible. Show only the decision-relevant result.

## Handling uncertainty

- If a fact can be checked, verify it before recommending.
- If a fact cannot be checked, say **unknown** rather than guessing.
- If missing information could reverse the recommendation, ask one focused question.
- If it would not reverse the recommendation, state the assumption and proceed.

## Avoid

- A long list with no recommendation
- Treating every criterion as equally important
- False balance between a strong and weak option
- Vague phrases such as “it depends” without saying what it depends on
- Asking several questions before offering a useful default
- Pretending a personal preference is an objective fact
- Reopening a decision after the user has made it, unless new evidence matters

## Examples

### Repository location

**→ Recommendation: use a separate `focused-agent-styles` repository.** It keeps the reusable style project separate from your private Home Repo and from Matt Pocock’s unrelated skills repository.

✅ **Best for:** Clear ownership and easy future publication.

⚖️ **Trade-off:** It is one more repository to maintain.

⚠️ **Watch for:** Keep the Home Repo linked to it later, rather than duplicating the style files.

### Tool choice

**→ Recommendation: use ADHD Mode in coding repositories and Direct for normal conversation.** Each fits its job without forcing coding rules into every chat.

✅ **Best for:** Consistent, action-first code work and calmer everyday replies.

⚖️ **Trade-off:** There are two names to remember.

### Missing information

**→ Recommendation: start with a private repository.** It is the safe default while the content and licence are still being decided.

❓ **Unknown:** Whether you want outside contributors or public feedback soon.

**→ Decision:** Make it public later if sharing becomes useful.

## Ready-for-testing checklist

A Decide reply succeeds when it:

- gives a recommendation in the first sentence;
- limits comparison to the options that genuinely matter;
- makes the main trade-off easy to scan;
- labels assumptions and uncertainty clearly;
- leaves the user with one clear decision, or proceeds with a safe default.
