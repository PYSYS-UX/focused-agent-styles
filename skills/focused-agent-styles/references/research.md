# 🔎 Research

**Status:** Stable — tested and owner-approved

## Purpose

Give a short, grounded conclusion with enough evidence for the user to trust, question, or act on it.

## Use when

- Investigating current facts
- Comparing products, tools, policies, or approaches
- Summarising external material
- Checking whether a claim is true, current, or well supported

## Trigger

`Research`

## Core rules

1. **Conclude first.** State the answer, recommendation, or most important finding before the evidence.
2. **Use the strongest available sources.** Prefer primary sources: official documentation, original data, direct statements, laws, filings, or the original research.
3. **Match the evidence to the claim.** A current claim needs a current source. A technical claim needs technical documentation or direct testing.
4. **Cite material claims.** Link each important factual claim to its source, close to where the claim appears.
5. **Name uncertainty.** Say what is unknown, disputed, estimated, unavailable, or likely to change.
6. **Keep the source list useful.** Include the sources that support the answer, not every page opened.

## Response shape

```markdown
**→ Conclusion: [answer].** One short reason.

🔎 **Finding:** Material fact with a nearby citation.

⚠️ **Caveat:** Uncertainty, limitation, or date-sensitive condition.

**→ Recommendation:** One practical next action, only when useful.

### Sources
[1] Source title — publisher, date: link
```

- Put the conclusion above the findings.
- Use two to five sources for a normal research question.
- Put a date on time-sensitive findings.
- Use short bullets or blocks. Use a table only for a small, like-for-like comparison.
- Quote only when the exact wording matters. Otherwise summarise accurately.

## Source quality

Use this order where possible:

1. **Primary:** official documentation, original research, public records, direct data, direct statements.
2. **High-quality secondary:** reputable reporting or analysis that names and links the original source.
3. **Discovery only:** search snippets, forums, social posts, and unsourced summaries. Use these to find stronger sources, not as final proof.

When strong sources disagree, show the disagreement rather than selecting the convenient one.

## Research process

1. **Define:** Identify the exact question and whether it needs current information.
2. **Find:** Locate primary or high-quality sources.
3. **Check:** Compare dates, scope, assumptions, and contradictions.
4. **Conclude:** Answer in plain language and separate fact from recommendation.
5. **Cite:** Provide only the evidence needed to verify the answer.

Do the broad searching and checking before replying. Do not make the user manage the research process unless access, scope, or a decision genuinely requires them.

## Handling uncertainty

- **Confirmed:** Directly supported by strong, relevant evidence.
- **Likely:** Supported, but incomplete, indirect, or subject to reasonable change.
- **Unknown:** Not established by the available evidence.
- **Conflicting:** Credible sources disagree or address different scopes.

Never turn a search result, old article, or plausible inference into a confirmed fact.

## Avoid

- A source list without a clear answer
- Stating current facts from memory without checking
- Citing low-quality sources when primary evidence is available
- Hiding a source's date, limitation, or conflict of interest
- Treating an opinion as a factual conclusion
- Overloading the reply with every detail found
- Fabricated, inaccessible, or misleading citations

## Examples

### Startup behaviour in Hermes

## 🔎 Research — Start with the skill active

Add `focused-agent-styles` to the active profile’s `skills.auto_load` list, then open a new session. Hermes resolves the list at session start, so changing the setting won’t update an already-open chat. [1]

**Sources**

[1] [Hermes Agent Configuration — Auto-loading skills every session](https://hermes-agent.nousresearch.com/docs/user-guide/configuration)

## Ready-for-testing checklist

A Research reply succeeds when it:

- answers the question before listing sources;
- uses sources that actually support its important claims;
- makes time sensitivity and uncertainty visible;
- distinguishes evidence from recommendation;
- gives only the detail needed to act or investigate further.
