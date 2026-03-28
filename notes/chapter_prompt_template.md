# Standard Chapter Prompt Template

Use this template every time a new chapter is generated.

---

Write Chapter X of a textbook on NLP.

Context:

Target audience:
- programmer
- basic math only
- no prior NLP assumed

Style requirements:
- textbook style (not conversational)
- clear, direct, structured
- no fluff, no filler, no hype language
- beginner-friendly but precise

Explanation rules:
- intuition first, then formula (if needed)
- no concept jumps
- connect each new concept to the previous one
- explain why each concept is needed and what problem it solves
- no hidden assumptions about NLP terms or advanced linear algebra

Math and formatting rules:
- use minimal math
- plain text equations only (OneNote-safe)
- no LaTeX, no mixed math formats, no unexplained symbolic shortcuts
- short sections, clear headings, bullets where helpful, no dense paragraphs
- do not force compression when theory needs more space to become clear
- if a concept needs more theory for correctness and deep understanding, explain it step by step
- move heavier mathematical detail to the appendix when that improves the chapter flow

Consistency rules:
- keep terminology consistent: "probability of a sequence", "previous words", "context", "embedding", "vector representation"
- when introducing a new method, explicitly compare it with the previous method
- include method limitations: where it fails and why it fails
- no incorrect statements, no misleading simplifications, no over-generalization

Do not include exercises.

Previous chapters summary:
[Paste short summary of earlier chapters]

Chapter goal:
[What this chapter must teach]

Constraints:

Do not repeat previous chapters
Do not skip steps
Keep explanations precise and correct
Optimize for deep understanding, not artificial brevity
End the chapter with:
- concise summary
- clear transition to the next chapter

Also:

Keep structure consistent with earlier chapters

---

Notes:
- Start a fresh chat for each chapter generation.
- Fill in `X`, previous summaries, and chapter goal before use.
- Keep chapter order aligned with `Embeddings/BOOK_PLAN.md`.
- Reuse and update `Embeddings/notes/running_summary.md` after each chapter.
- Use `Embeddings/notes/math_appendix.md` when a topic needs extra mathematical depth.
