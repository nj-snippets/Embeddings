# Chunking Patterns Appendix

This appendix collects practical chunking patterns for organizational knowledge systems.

The goal is not to give one universal best chunk size.
The goal is to show how chunking should follow document structure, retrieval goals, and downstream use.

---

## 1. Core Principle

A chunk should be:

- small enough to retrieve precisely
- large enough to preserve meaning

This is the central chunking trade-off.

---

## 2. Common Chunking Patterns

### 2.1 Fixed-size chunks

Pattern:
- split every N tokens

Useful when:
- you need a simple baseline
- the source text has weak structure

Risks:
- breaks headings from content
- breaks procedures mid-step
- breaks tables and code awkwardly

### 2.2 Paragraph chunks

Pattern:
- each paragraph is one chunk

Useful when:
- paragraphs are already coherent units
- documents are mostly prose

Risks:
- some paragraphs depend heavily on headings
- one paragraph may still be too small for rules with exceptions

### 2.3 Section-aware chunks

Pattern:
- chunk by heading and subsection boundaries

Useful when:
- documents are policies, manuals, or structured knowledge pages

Benefits:
- preserves scope better
- keeps related rules together

Risks:
- some sections become too large

### 2.4 Sliding-window chunks

Pattern:
- overlapping windows such as 1-200, 151-350, 301-500 tokens

Useful when:
- boundaries are uncertain
- answers often span adjacent text

Risks:
- creates duplicates
- wastes storage and prompt budget if not deduplicated later

### 2.5 Parent-child chunks

Pattern:
- store small child chunks for retrieval
- keep links to larger parent sections or documents

Useful when:
- you want both precision and context preservation

Benefits:
- precise matching from child chunks
- richer expansion from parent sections

### 2.6 Multi-resolution chunking

Pattern:
- store several levels at once, such as section-level and paragraph-level chunks

Useful when:
- the corpus is large and highly structured
- queries vary between broad topical search and exact fact lookup

---

## 3. Structure-Specific Patterns

### 3.1 Policy documents

Usually preserve:
- title
- section heading
- subsection heading
- effective date or version
- exceptions near the rule

### 3.2 FAQ data

Usually preserve:
- question title
- answer body
- product or version metadata

### 3.3 Tables

Usually preserve:
- table title
- column headers
- grouped rows when needed

Do not store isolated rows unless they are still interpretable.

### 3.4 Procedures and numbered steps

Usually preserve:
- step order
- heading for the procedure
- nearby prerequisite or warning text

### 3.5 Code and configuration

Usually preserve:
- function signature plus body
- class definition boundaries
- config section names
- short surrounding explanation when needed

---

## 4. What to Store with Each Chunk

Useful fields often include:

- chunk text
- chunk ID
- document ID
- title
- parent heading
- source path or URL
- version or date
- document type
- tenant or access tag

Chunking and metadata should be designed together.

---

## 5. What to Watch For

Common chunking failure signs:

- retrieved chunks are vague without their heading
- rules are separated from exceptions
- table rows lose meaning
- retrieval returns many near-duplicates
- one vector blurs too many topics
- exact answer exists but never appears in top results

These often point to chunking problems, not only embedding problems.

---

## 6. Final Guideline

Do not ask only:

- what chunk size should I use?

Also ask:

- what unit of meaning am I trying to preserve?
- what will this look like when retrieved alone?
- what structure must stay attached for the chunk to make sense?

That is the right way to design chunking for large organizational knowledge bases.
