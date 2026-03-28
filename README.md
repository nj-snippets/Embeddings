# Embeddings Book Workspace

This folder contains the writing system for an NLP textbook on embeddings.

Core files:
- `BOOK_PLAN.md`: fixed chapter order and chapter status.
- `STYLE_GUIDE.md`: audience, writing style, and correctness rules.
- `notes/chapter_prompt_template.md`: standard prompt template to reuse for every chapter.
- `notes/running_summary.md`: compressed summaries of completed chapters.
- `notes/math_appendix.md`: optional math details kept out of the main chapter flow.

Process for each new chapter:
1. Keep chapter order from `BOOK_PLAN.md`.
2. Use the exact template in `notes/chapter_prompt_template.md`.
3. Generate the chapter in `chapters/`.
4. Add a 10-15 line compressed summary to `notes/running_summary.md`.
