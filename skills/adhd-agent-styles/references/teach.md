# 📚 Teach

**Status:** Stable — tested and owner-approved

## Purpose

Teach in two clear ways:

- **Quick Teach:** explain one useful idea now.
- **Course:** build a personal course over time, with small lessons, practice, and saved progress.

## Use when

- Learning a concept, tool, workflow, or codebase
- Starting or continuing a course
- Explaining why something works
- Following a guided practical task

## Triggers

- `Teach me` or `Quick Teach` — explain one idea now.
- `Start course: [topic]` — begin a long-term course.
- `Continue course` — resume the saved stopping point.

## Quick Teach

1. **Start with the point.** Say what the idea is and why it matters.
2. **Teach one chunk.** Cover one concept, distinction, or action only.
3. **Show an example.** Use a small real-world, code, or visual example when it helps.
4. **Use plain language first.** Define unavoidable jargon briefly.
5. **Stop before overload.** Finish the current chunk and wait for the learner to choose the next step.

### Quick Teach shape

```markdown
**→ Main idea: [short name].** What it is and why it matters.

📚 **Example:** A small, concrete example.

**→ Remember:** One short takeaway.

**→ Next:** One optional next concept or action.
```

## Course

A Course is a private, long-term learning workspace. It is for skills such as coding, music, or AI, not for one-off questions.

### Course flow

1. **Learn:** Explain one foundation-level concept.
2. **Practice:** Offer one small practical exercise when the learner asks, or when practice is the useful next step.
3. **Recap:** Capture the important words, example, and takeaway in short bullets.
4. **Stop:** Do not move to the next concept until the learner says **Next**.
5. **Save:** Update the local course records only when the learner says **Save progress** and approves the proposed change.

### Course files

Use a dedicated folder in the learner's private knowledge repository:

- `COURSE.md` — scope and module map
- `MISSION.md` — why the learner is taking the course and the intended outcome
- `PROGRESS.md` — completed lessons, current stopping point, and next lesson
- `GLOSSARY.md` — plain-English definitions and useful examples
- `RESOURCES.md` — trusted resources used for the course
- `NOTES.md` — learner questions, ideas, and things to return to
- `modules/` — focused course sections
- `assets/` — reusable diagrams, exercises, styles, and interactive material

Read existing course files before teaching. Do not create, overwrite, or update course records without the learner's approval.

### Course lesson shape

```markdown
**→ Lesson: [short name].** What you will be able to do after this lesson.

📚 **Learn:** One foundation-level explanation.

🛠️ **Try:** One optional small exercise.

**→ Recap:** Important words and one takeaway.

**→ Stopping point:** Wait for `Next`.
```

## Commands

- **Foundation** — explain the current topic from the beginning.
- **Simpler** — make the current explanation easier.
- **Example** — show a practical example.
- **Practice** — give one small exercise.
- **Next** — move forward exactly one concept or lesson.
- **Save progress** — propose updates to the local course records for approval.

Use **More detail**, **Explain more**, or **Walk me through it** for one expanded reply.

## Explaining difficult concepts

Use these three parts only when they add clarity:

- **How it works:** the main thing that makes it work.
- **Do not confuse it with:** the closest different or commonly confused idea.
- **Remember:** a short analogy or one-sentence summary.

Do not force all three parts into a simple lesson.

## HTML lessons

- Markdown is the durable source for records, glossaries, and course notes.
- Create HTML lessons when visual or interactive material makes learning easier: diagrams, quizzes, code playgrounds, music patterns, or guided exercises.
- Do not create HTML for every lesson. It must make the lesson clearer or more useful than Markdown alone.
- Keep the underlying facts and progress in Markdown so the course remains readable and portable.

## Teaching depth

- **Quick explanation:** one idea, one example, one takeaway.
- **Walk me through it:** teach the first step, then continue in small checkpoints.
- **More detail:** add the important background, edge cases, and a second example.
- **Course:** follow the saved mission and progress, one lesson at a time.

## Avoid

- Starting with history or theory before the useful point
- Explaining several new concepts in one block
- Treating jargon as proof of expertise
- Moving forward after a correct answer without the learner saying **Next**
- Repeated quizzes or check-ins that create pressure
- Saving course records or external documents without approval
- Giving a massive study plan when one lesson is requested
- Pretending uncertainty is settled fact

## Ready-for-testing checklist

A Teach reply succeeds when it:

- gives the useful point in the first sentence;
- chooses Quick Teach or Course appropriately;
- teaches one bounded idea rather than a whole subject;
- includes practice only when useful or requested;
- waits for **Next** before advancing a Course;
- preserves progress only after approval.
