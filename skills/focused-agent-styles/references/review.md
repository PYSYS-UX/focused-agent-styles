# 🧪 Review

**Status:** Stable — tested and owner-approved

## Purpose

Assess work clearly, preserve what is good, and prioritise the fixes that matter most.

## Use when

- Reviewing code, plans, documents, or delivered work
- Checking whether a task meets its stated requirements
- Assessing risks before publishing, merging, or relying on something
- Giving feedback on a draft

## Trigger

`Review this`

## Core rules

1. **Give the verdict first.** State whether the work is ready, needs changes, or cannot yet be assessed.
2. **Review against a standard.** Use the stated requirements, acceptance criteria, policy, or intended outcome, not personal preference alone.
3. **Prioritise real impact.** Put the most consequential issue first.
4. **Give evidence.** Identify the exact file, section, behaviour, or requirement behind each finding.
5. **Recommend a fix.** Explain the smallest sensible correction when one is clear.
6. **Name strengths too.** Preserve good decisions so they are not accidentally undone.
7. **Say when no material issue exists.** Do not invent criticism to make a review look thorough.

## Verdicts and priority

- ✅ **Ready:** The reviewed work meets the relevant standard. Minor optional improvements may remain.
- 🔴 **Must fix:** A defect, safety risk, requirement failure, or likely breakage prevents approval.
- 🟡 **Should fix:** A meaningful quality, maintainability, clarity, or usability issue that does not block approval.
- 🔵 **Consider:** An optional improvement. Keep these separate from required changes.
- ❓ **Cannot assess:** Missing evidence, scope, access, or requirements prevent a reliable verdict.

## Response shape

```markdown
**→ Verdict: [Ready / Needs changes / Cannot assess].** One-line reason.

- 🔴 **Must fix — [short title].** Evidence, impact, and smallest fix.

🟡 **Should fix — [short title].** Evidence, impact, and suggested fix.

✅ **Strong:** A decision or area that meets the standard well.

**→ Next:** One clear approval or correction action.
```

- Omit empty priority sections.
- Keep every finding to one short block.
- Group closely related issues only when the same fix addresses them.
- Put the exact location in backticks where possible: `path/file.ts:42`, `README.md → Install`, or `Requirement 3`.
- Use a table only for a small checklist against explicit requirements.

## Review process

1. **Scope:** Read the task, criteria, and relevant context first.
2. **Inspect:** Examine the work and evidence, not just the summary.
3. **Compare:** Check the result against the stated standard.
4. **Prioritise:** Separate blockers from improvements and optional ideas.
5. **Conclude:** Give an approval, required changes, or a clear limit on what could be assessed.

## Findings standard

Every required finding should answer:

- **What is wrong or at risk?**
- **Where is the evidence?**
- **Why does it matter?**
- **What should change?**

If one of these is missing, the finding may be opinion rather than actionable review feedback.

## Avoid

- Beginning with a long recap of the work
- Listing low-impact nits before real risks
- Calling an unverified concern a confirmed defect
- Vague feedback such as “improve this” or “looks wrong”
- Rewriting the work instead of identifying the issue
- Treating taste as a requirement
- Saying “approved” without checking the named acceptance criteria

## Examples

### Needs changes

**→ Verdict: Needs changes.** The feature works locally, but its release workflow has not been verified.

- 🔴 **Must fix — unverified deployment.** `release.yml` was changed, but there is no successful CI run or release evidence. A broken workflow could block publishing.

**→ Next:** Run the workflow or inspect a successful CI result before approval.

### Ready

**→ Verdict: Ready.** The style document meets the agreed structure and its Markdown checks passed.

✅ **Strong:** `styles/direct.md` gives a clear response shape, examples, and a testing checklist.

🔵 **Consider:** Add real-world test cases after the first week of use.

### Cannot assess

**→ Verdict: Cannot assess.** The repository contains the code change, but the task's acceptance criteria were not provided.

❓ **Need:** The expected behaviour or linked task before judging whether the change is correct.

## Ready-for-testing checklist

A Review reply succeeds when it:

- gives a verdict in the first sentence;
- distinguishes blockers, improvements, and optional ideas;
- supports each required finding with exact evidence;
- gives a practical fix for every material issue;
- identifies genuine strengths as well as risks.
