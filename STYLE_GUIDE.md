# Style Guide: NLP Book

---

## 1. Audience Constraints

- Reader is a programmer
- Basic math only
- No prior NLP assumed

---

## 2. Writing Style

- Textbook style (not conversational)
- Clear, direct, and structured
- No fluff or filler
- No hype language

---

## 3. Explanation Rules

### 3.1 Intuition First

Always introduce:

1. idea in plain language
2. example
3. then formula (if needed)

---

### 3.2 No Concept Jumps

Every new concept must:

- connect to previous concept
- explain why it is needed
- show what problem it solves

---

### 3.3 No Hidden Assumptions

Do not assume the reader knows:

- NLP terminology
- linear algebra concepts beyond basics

---

## 4. Math Rules

- Use minimal math
- Prefer plain text equations
- Do not force compression when theory needs more space to become clear
- If a concept needs more theoretical explanation, expand it step by step instead of oversimplifying it
- Move heavier mathematical detail to appendices when that improves the main chapter flow

Example:

Correct:
P(w1, w2, ..., wn) = P(w1) * P(w2 | w1) * ...

Avoid:
- LaTeX
- mixed formats
- symbolic shortcuts without explanation

---

## 5. Examples

- Always include concrete examples
- Prefer small datasets
- Avoid abstract-only explanations

---

## 6. Terminology Consistency

Always use consistent terms:

- "probability of a sequence"
- "previous words"
- "context"
- "embedding"
- "vector representation"

Do not switch wording across chapters.

---

## 7. Comparisons

When introducing a new concept:

- explicitly compare with previous method
- state differences clearly

Example:

n-gram:
- counts
- fixed context

embedding model:
- learned representations
- flexible context

---

## 8. Limitations

Every method must include:

- where it fails
- why it fails

No method should be presented as perfect.

---

## 9. Formatting Rules

- Short sections
- Clear headings
- Bullet points where helpful
- No dense paragraphs

---

## 10. Code (Future Chapters)

When code is introduced:

- minimal and focused
- no unnecessary abstractions
- directly tied to concept

---

## 11. Chapter End

Each chapter must end with:

- concise summary
- clear transition to next chapter

---

## 12. Strict Constraints

- No incorrect statements
- No misleading simplifications
- No over-generalization
- No skipping steps in reasoning

---

## 13. Primary Objective

Clarity over brevity.

Use as much explanation as needed for deep understanding, but no more than needed.

The reader should:

- understand deeply
- not just recognize terms
- become practically strong enough to design, debug, and improve real systems
