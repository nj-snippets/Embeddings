# Metadata Schema Appendix

This appendix gives a practical view of metadata for retrieval systems.

Metadata is not extra decoration.
It is often the difference between:

- semantically related retrieval
- operationally correct retrieval

---

## 1. Why Metadata Matters

Embeddings primarily capture approximate semantic relatedness.
But many real retrieval decisions also depend on:

- version
- language
- source authority
- tenant
- access permissions
- document type
- time

Without metadata, semantically similar but operationally wrong results can rank highly.

---

## 2. Common Metadata Fields

### Identity fields
- document_id
- chunk_id
- source_id

### Source fields
- source_path
- source_url
- repository or system name

### Structure fields
- document_title
- section_heading
- subsection_heading
- chunk_order
- parent_id

### Time and version fields
- created_at
- updated_at
- effective_date
- version
- status (draft, active, archived)

### Classification fields
- document_type
- language
- product
- business_unit
- topic

### Access fields
- tenant_id
- visibility_label
- acl_id

Not every system needs every field.
But many systems need more than only text plus vector.

---

## 3. How Metadata Is Used

Metadata often supports four jobs.

### 3.1 Filtering

Examples:
- only active documents
- only English documents
- only version 4.2
- only content visible to the current user

### 3.2 Ranking support

If the ranking system uses metadata, it can prefer:

- newer documents
- policy pages over casual discussion pages
- exact product matches
- chunks under the most relevant heading

### 3.3 Debugging

Metadata helps answer questions such as:

- where did this chunk come from?
- why was this stale policy retrieved?
- did the result come from the wrong tenant?

### 3.4 Traceability

Users and system owners often need to know:

- the source document
- the source section
- the version or date of the evidence

That is important for trust and maintenance.

---

## 4. Minimal Practical Record Schema

For many organizational retrieval systems, a good starting schema is:

- document_id
- chunk_id
- document_title
- section_heading
- source_url or source_path
- version or effective_date
- document_type
- language
- tenant_id or visibility label

This is not the only schema.
It is just a strong baseline.

---

## 5. Common Metadata Failures

Retrieval systems often fail because metadata is missing, wrong, or unused.

Examples:

- old and new document versions are mixed together
- chunks do not keep their section heading
- tenant boundaries are not enforced
- document type is missing, so policy and chat text are mixed
- titles are lost during ingestion

These are not minor issues.
They often become visible later as ranking or RAG failures.

---

## 6. Final Guideline

When designing metadata, ask:

- what must be true for this result to be operationally correct?

That question usually leads to better schema design than asking only:

- what text should we embed?

Good retrieval systems need both:

- semantic representation
- metadata for filtering, structure, and traceability
