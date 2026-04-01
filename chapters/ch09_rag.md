# Chapter 9: Retrieval-Augmented Generation (RAG)

---

## 1. Introduction: From Retrieved Passages to Answers

In the previous chapters, we studied retrieval and ranking.

That gave us an important capability:

- given a query, find relevant pieces of text from a larger collection
- improve the candidate list with better ordering
- select passages that are likely to help answer the user

But many practical systems need one more step.

They do not just return documents.
They produce an answer.

Example:

User query:
- "Can I get a refund after renewing an annual plan?"

A retrieval system may return:
- a billing policy page
- a refund FAQ
- a subscription terms document

That is useful, but the user usually wants a direct response, not a list of files to read.

This leads to a common modern design:

1. retrieve relevant text from external knowledge
2. give that text to a language model
3. ask the model to generate an answer grounded in that text

This is called **Retrieval-Augmented Generation**, usually shortened to **RAG**.

The phrase is descriptive:

- **retrieval** means the system looks up outside information
- **augmented** means the model input is expanded with that information
- **generation** means the model produces natural-language output

This chapter explains that pipeline in a practical way.

The key idea is simple:

**A language model answers better when it is given the right context at the right time.**

---

## 2. Why RAG Exists

A large language model already contains a great deal of information in its parameters.

So why retrieve anything at all?

Because parametric knowledge has important limits.

### 2.1 Model memory is not the same as a database

A trained model does not store knowledge like a clean table of facts.

It stores statistical patterns learned from data.

That makes it powerful, but also imperfect.

The model may:

- know an old version of a fact
- blur similar facts together
- answer confidently when it is uncertain
- fail to recall a detail that appears in a document the user actually owns

If you need answers from:

- company manuals
- internal tickets
- legal policies
- product documentation
- recent reports
- private notes

then the model cannot be expected to know them reliably in advance.

### 2.2 Retrieval gives the model access to external knowledge

RAG solves this by separating two roles:

- retrieval finds useful source text
- generation turns that source text into an answer

This changes the system from:

- "answer from model memory alone"

to:

- "answer using model ability plus retrieved evidence"

That is a major practical improvement.

### 2.3 RAG is often better than fine-tuning for changing knowledge

If your knowledge base changes often, updating model weights through fine-tuning or retraining whenever the knowledge changes is usually slower and costlier than updating the retrieval corpus and index.

RAG can be updated more simply:

1. add or replace documents
2. re-embed or re-index them
3. retrieve from the updated collection

So RAG is especially attractive when the knowledge source is:

- large
- private
- changing
- domain-specific

---

## 3. The Core Idea of RAG

At a high level, a RAG system does this:

1. receive a user query
2. retrieve relevant text chunks
3. build a context from those chunks
4. send query plus context to a language model
5. generate an answer

A compact way to describe it is:

answer = generator(query, retrieved_context)

But that simple equation hides several important design choices:

- what counts as the query
- how retrieval is done
- which chunks are selected
- how those chunks are arranged
- how the prompt is written
- how much context fits
- what happens when retrieval goes wrong

Those details determine whether the system feels useful or unreliable.

So RAG is not one model.
It is a **pipeline**.

---

## 4. The RAG Pipeline, End to End

A practical RAG system usually has two phases:

- an **offline phase**, where documents are prepared for retrieval
- an **online phase**, where a user asks a question and the system responds

### 4.1 Offline phase

Before any user query arrives, the system often does the following:

1. collect documents
2. split documents into chunks
3. compute embeddings for the chunks
4. store the chunks, embeddings, and metadata in an index

This work is often done ahead of time because it would be too slow to do for every query.
In smaller or more dynamic systems, some parts may be updated lazily or incrementally.

### 4.2 Online phase

At answer time, the system usually does this:

1. rewrite or normalize the query if needed
2. embed the query
3. retrieve top candidate chunks
4. optionally rerank them
5. build a final context window
6. construct a prompt
7. ask the language model to generate an answer

This chapter focuses mainly on that online process, but the offline choices matter just as much.

In particular, chunking and indexing strongly affect what can be retrieved later.

---

## 5. Step 1: The Query

The RAG pipeline starts with a query, but "query" can mean more than the raw user text.

### 5.1 The raw query

Sometimes the raw question is enough.

Example:
- "How do I rotate API keys without downtime?"

The system can embed that text directly and search for similar chunks.

### 5.2 The effective query

In practice, systems often improve the query before retrieval.

They may:

- remove obvious formatting noise
- include short conversation history
- expand abbreviations
- rewrite vague questions into clearer search text

Example:

User asks:
- "What about the timeout issue?"

If the previous turn discussed a database connection problem, the system may rewrite the retrieval query as:
- "database connection timeout issue and recommended fix"

That is often better for retrieval than the raw sentence alone.

### 5.3 Query formulation matters

Retrieval quality depends heavily on how the question is expressed.

A vague query may retrieve broad but unhelpful passages.
A more specific query may retrieve the exact section needed.

So even before retrieval begins, one practical lesson is:

**Bad queries produce bad context.**

---

## 6. Step 2: Retrieval

After the query is prepared, the system retrieves relevant chunks from the document collection.

This usually follows the retrieval methods from Chapters 7 and 8:

- encode the query as a vector
- compare it to stored chunk vectors
- return the top k candidates
- optionally rerank them

Many practical systems also use hybrid retrieval, combining vector search with lexical search for exact terms, IDs, version strings, or code symbols.

### 6.1 Why chunks are retrieved instead of whole documents

Many RAG systems do not retrieve full documents first.
They retrieve smaller units such as:

- paragraphs
- sections
- overlapping passages
- code blocks
- FAQ entries

This is because full documents are often too large and too mixed in topic.

A user may need only one small part of a long manual.
If retrieval returns the whole manual, the useful part may be buried.

So the retrieval unit is usually a chunk, not an entire file.

### 6.2 Top k retrieval

A common retrieval step is:

- retrieve the top k most similar chunks

For example:
- k = 5
- k = 10
- k = 20

This is not a fixed law.
It is a trade-off.

If k is too small:
- useful evidence may be missed

If k is too large:
- weak or distracting context may be added

### 6.3 Retrieval is recall-oriented

In many RAG systems, the retrieval stage is designed to avoid missing relevant evidence.

That means it is often tuned more for recall than for perfect final ordering.

Why?

Because once a chunk is missing, the generator cannot use that source evidence.
A later stage cannot recover grounded context that was never retrieved.

This is one of the most important facts in RAG:

**Grounded answer quality is capped by retrieval quality.**

But final context selection must still rebalance toward precision.
Retrieving more is not always better if it fills the prompt with weak evidence.

---

## 7. Chunking: The Retrieval Unit

Chunking is one of the most practical and most underestimated parts of RAG.

A language model may appear to be the central component, but poor chunking can damage the entire pipeline before generation even begins.

### 7.1 Why chunking is needed

Documents are often too large to embed and retrieve effectively as single units.

A long page may contain:

- an overview
- several procedures
- exceptions
- a troubleshooting section
- version-specific notes

If all of that becomes one embedding, the representation may blur the topics together.

Then a query about one small detail may not match strongly enough.

Chunking solves this by breaking the document into smaller pieces that are more focused.

### 7.2 Small chunks vs large chunks

This creates a trade-off.

Small chunks:

- are more focused
- retrieve specific facts better
- reduce topic mixing

But they may:

- lose surrounding context
- split explanations in awkward places
- omit definitions needed to interpret the text

Large chunks:

- preserve more context
- keep explanations together
- may help when reasoning needs multiple sentences

But they may:

- contain too many topics
- reduce retrieval precision
- waste context window space

So chunk size is not just a formatting choice.
It changes retrieval behavior.

### 7.3 Common chunking strategies

Practical systems often use one of these strategies.

**Fixed-size chunks**

Split by a simple rule such as:
- every N tokens
- every N characters

Advantages:
- easy to implement
- predictable size
- works reasonably well as a baseline

Weaknesses:
- may cut across sentence or section boundaries
- ignores document structure

**Structure-aware chunks**

Split using document organization such as:
- headings
- paragraphs
- list items
- code blocks
- sections

Advantages:
- often preserves meaning better
- keeps related information together

Weaknesses:
- chunk sizes may vary widely
- document structure may be messy or inconsistent

**Sliding-window chunks**

Create overlapping chunks such as:
- tokens 1-200
- tokens 151-350
- tokens 301-500

Advantages:
- reduces damage from boundary cuts
- helps when an answer spans adjacent text

Weaknesses:
- increases storage
- creates near-duplicate chunks
- can cause repeated context later

### 7.4 Overlap

Chunk overlap is a common practical trick.

If one chunk ends just before an important sentence and the next chunk starts just after it, retrieval may miss the full explanation.

Adding overlap helps preserve continuity.

But too much overlap creates redundancy.

Then retrieval may return several chunks that say almost the same thing, wasting context budget.

### 7.5 There is no universal best chunk size

The best chunking strategy depends on the task.

Examples:

- FAQ style knowledge often works well with small, focused chunks
- legal or policy text often needs larger sections
- code retrieval may benefit from function-level or class-level chunks
- technical manuals may need structure-aware sections plus overlap

So chunking should be chosen based on how the source text is used, not only on a default number.

### 7.6 Attach structural context to each chunk

One of the most common mistakes in organizational knowledge systems is to store only the raw chunk text.

That often removes exactly the information that makes the chunk interpretable.

Example:

Suppose a chunk says:

- "must be approved within 30 days"

By itself, that is incomplete.

What must be approved?
Expense reimbursement?
Contractor access?
Vacation requests?

Now suppose we keep the nearby structure too:

- document title: "Travel Reimbursement Policy"
- section heading: "Manager approval"
- subsection heading: "Submission deadline"

Now the chunk is much more meaningful.

This leads to an important practical rule:

**A good chunk is not only a span of text. It is a span of text plus enough surrounding structure to preserve meaning.**

Useful structural context often includes:

- document title
- section heading
- subsection heading
- nearby question title in FAQ data
- source type such as policy, manual, ticket, or code file

This structure can be stored as metadata, prepended to the chunk text, or both.

### 7.7 Tables, lists, and code need special handling

Not all information is stored as plain paragraphs.

Many organizational documents contain:

- tables
- bullet lists
- numbered procedures
- configuration blocks
- code samples

These structures are easy to damage during ingestion.

#### Tables

A table row often depends on:

- the table title
- the column names
- neighboring rows

If a row is chunked by itself, it may become meaningless.

Example:

- "30 days | manager approval required"

Without column names, this is unclear.

So table-aware chunking should preserve:

- table title
- column headers
- row grouping when needed

#### Lists and procedures

Numbered instructions often depend on order.

If a five-step procedure is split carelessly, a retrieved chunk may contain step 4 without steps 1 to 3.

That can make a correct chunk useless in practice.

So list-aware chunking should preserve:

- list numbering
- nearby steps when necessary
- the heading that defines the procedure

#### Code and configuration

Code blocks and config files also require structure.

Examples:

- a function without its signature
- a YAML fragment without the key path
- a SQL clause without the surrounding query

may all retrieve badly or confuse downstream generation.

For code-like content, useful chunk boundaries often follow:

- function definitions
- class definitions
- config sections
- command blocks plus short explanation

### 7.8 Parent-child retrieval

One useful design for context preservation is **parent-child retrieval**.

The basic idea is:

- store smaller child chunks for precise matching
- keep links to a larger parent unit such as the full section or document

At retrieval time, the system can:

1. retrieve the child chunk because it matches the query well
2. expand to the parent section for richer context

This is useful because it combines two strengths:

- small chunks often improve precision, and can improve recall for isolated facts
- larger parent units preserve the surrounding meaning

Example:

- child chunk: one paragraph about password expiration
- parent unit: the full "Account Security" section

The child chunk helps the system find the right location.
The parent section helps the system preserve the larger rule, exceptions, and surrounding explanation.

### 7.9 Hierarchical and multi-resolution retrieval

Some systems go one step further and use more than one retrieval level.

Examples:

- first retrieve a document, then retrieve a section inside it
- first retrieve a section, then retrieve the most relevant paragraph inside that section
- retrieve both short fact chunks and larger explanatory chunks

This is useful when one unit size is not enough.

Small units are good for exact matching.
Large units are good for preserving context.

So a hierarchical design can combine both.

A helpful way to think about this is:

- coarse retrieval finds the right area
- fine retrieval finds the right evidence inside that area

This idea becomes especially important in large organizational corpora where documents are long and structured.

For a compact pattern catalog, see the chunking patterns appendix.

---

## 8. Step 3: Ranking and Context Selection

The retrieved set is usually not the final context.

A RAG system often has to decide which pieces actually deserve space in the prompt.

### 8.1 Retrieval and reranking

A common design is:

1. retrieve a larger candidate set quickly
2. rerank it with a stronger model
3. keep only the best few chunks

Example:
- retrieve top 20
- rerank them
- keep top 5

This follows the same logic as Chapter 8.

Fast retrieval is good for recall.
More careful ranking improves the quality of what reaches generation.

### 8.2 Filtering weak results

Not every retrieved chunk should be used.

Some may be:

- too weakly related
- duplicates of stronger chunks
- from the wrong product version
- from the wrong document type
- semantically similar but not answer-bearing

So systems often apply rules such as:

- remove near-duplicates
- require matching metadata
- keep diversity across sources
- drop scores below a threshold

### 8.3 Context selection is not only about relevance

The goal is not merely to find text that is related.
The goal is to assemble text that helps answer the question.

These are not always the same.

Example:

For the query:
- "Can contractors access the internal VPN?"

A chunk about:
- "employee network access policy"

may be semantically related, but a chunk that explicitly says:
- "contractors are not allowed to access the internal VPN"

is far more useful.

So the context builder should prefer answer-bearing evidence, not only topic similarity.

---

## 9. Step 4: Context Building

Once the system has selected useful chunks, it must turn them into model input.

This step is often called **context building**.

### 9.1 What context building does

Context building usually decides:

- which chunks to include
- in what order
- with what labels or citations
- how much of each chunk to keep
- whether document titles or metadata should be added

This matters because language models are sensitive to input formatting.

Two prompts containing the same facts can perform differently if one is organized clearly and the other is cluttered or repetitive.

### 9.2 Ordering the chunks

There are several common ways to order retrieved context:

- by retrieval score
- by reranking score
- by document order
- by a hybrid rule

Ordering affects readability and attention.

If a model sees the most relevant evidence first, it may answer more reliably.
If related chunks from the same document appear together, the explanation may be easier to follow.

There is no single correct order, but arbitrary ordering is usually a bad idea.

### 9.3 Preserving source information

It is often helpful to keep metadata with each chunk, such as:

- document title
- section heading
- URL
- date
- source ID

This helps in several ways:

- the model can distinguish sources
- the final answer can include citations
- debugging becomes easier
- users can inspect where the answer came from

### 9.4 Avoiding noisy context

More context is not always better.

A long prompt full of loosely related passages can confuse the model.

This is a recurring theme in RAG:

**Useful context helps generation; noisy context hurts it.**

So context building is partly an information selection problem.

### 9.5 Reconstructing context after retrieval

Retrieval often returns small units because they can improve targeting and reduce topic mixing, though the best unit size depends on the task and corpus.

But small retrieved units do not always read well by themselves.

So context building often has to reconstruct part of the original structure.

Examples:

- add the document title back
- add the section heading back
- include the previous paragraph if it defines a term
- include the next paragraph if it contains an exception
- merge adjacent chunks from the same section

This is an important practical idea:

**The best retrieval unit is not always the best generation unit.**

You may retrieve with one unit size and assemble context with another.

### 9.6 Context assembly for organizational knowledge

In organizational systems, the answer often depends on more than one isolated sentence.

It may depend on:

- a policy statement
- a heading that scopes the policy
- an exception later in the same section
- a version label or effective date
- a table that defines thresholds

This means context assembly should often preserve:

- scope
- source
- version
- exceptions
- nearby definitions

Example:

A chunk that says:

- "refunds are not available after renewal"

may still be incomplete if the nearby text says:

- "except where local law requires otherwise"

If the exception is dropped, the final generated answer may be confidently wrong.

So context assembly is not only about packing as many relevant chunks as possible.
It is about preserving the logical structure of the source material.

### 9.7 Deduplication and diversity

When retrieval uses overlap or repeated source material, the top results may contain near-duplicates.

If all of them are inserted into the prompt, the model wastes attention on repeated evidence.

So many systems explicitly do two things:

- remove near-duplicate chunks
- keep some diversity across documents or sections

This helps the prompt contain:

- less repetition
- more unique evidence
- better coverage of the answer space

That is especially useful when the relevant answer may require both:

- one direct rule
- one supporting exception or clarification

For canonical metadata examples, see the metadata schema appendix.

---

## 10. Step 5: Prompt Construction

After context is assembled, the system must tell the language model what to do with it.

That instruction layer is the prompt.

### 10.1 The basic prompt pattern

A simple RAG prompt often includes:

- a system instruction
- the user question
- the retrieved context
- a rule about how to answer

Conceptually:

- instruction: answer using the provided sources
- context: retrieved passages
- question: user query

The model is then asked to generate an answer grounded in that material.

### 10.2 Why prompt construction matters

The same retrieved evidence can produce different outputs depending on the prompt.

A weak prompt might encourage the model to answer freely from prior knowledge.
A stronger prompt can encourage grounded behavior.
But prompts only bias the model's behavior; they do not guarantee perfect grounding.

Good RAG prompts usually make the task explicit.

Examples of useful instructions:

- answer only from the provided context
- say that the answer is not available if the context is insufficient
- cite the supporting source
- do not invent missing details
- keep the answer concise

These do not guarantee perfect grounding, but they improve the odds.

### 10.3 Practical prompt structure

A common textbook-style prompt layout is:

1. role or system instruction
2. short behavior rules
3. retrieved context blocks
4. user question
5. answer format instruction

This structure makes the job clear.

For example, the prompt may tell the model:

- you are answering from the supplied documents
- if the documents do not contain the answer, say so
- cite the relevant chunk IDs
- do not rely on outside knowledge

The key principle is not fancy wording.
It is clarity.

### 10.4 Prompting for uncertainty

One of the most useful prompt behaviors in RAG is controlled abstention.

The model should be allowed to say:

- the retrieved context does not answer the question
- the evidence is incomplete
- the sources conflict

Without that option, the model is more likely to improvise.

---

## 11. Step 6: Generation

Now the model generates an answer from the query plus the retrieved context.

This is the "generation" part of RAG.

### 11.1 What the generator is doing

The generator is not querying the external corpus by itself in this step.
It is reading the provided prompt and continuing the text in a useful way.
It may still draw on parametric knowledge during generation.

Ideally, it does three things:

1. identify the relevant evidence inside the context
2. combine that evidence into a coherent response
3. express the answer clearly for the user

So the generator acts partly like a reader and partly like a writer.

### 11.2 What generation is good at

A language model is often valuable here because it can:

- summarize multiple passages
- combine scattered details
- rewrite technical text in simpler language
- answer in the format the user asked for
- explain steps rather than only quoting source text

This is where RAG becomes more than retrieval.

A search engine returns passages.
A RAG system can turn those passages into a direct answer.

### 11.3 What generation is not guaranteed to do

Even with good context, the model may still:

- misread a passage
- merge details from different chunks incorrectly
- overgeneralize from incomplete evidence
- answer beyond what the sources justify

So generation should not be treated as exact reasoning over facts.
It is a probabilistic process guided by the prompt and context.

That is why source quality and prompt design remain important.

---

## 12. Context Limits and Token Budgets

Language models have limited input windows.

That means only a finite amount of text can be sent in one prompt.

This creates one of the main engineering constraints in RAG.

### 12.1 Everything competes for tokens

The context window must hold all of the following:

- system instructions
- conversation history
- retrieved chunks
- the current question
- space for the answer

So the true budget for retrieved evidence is smaller than the model's full context limit.

If a model supports a maximum of M tokens, then roughly:

available_context = M - instructions - history - question - answer_budget

This is not a difficult equation, but it has major practical consequences.
Different APIs handle limits differently: some separate input and output budgets, while others enforce a combined total.

### 12.2 Why long context is not a complete solution

A larger context window helps, but it does not remove the need for selection.

Why not?

Because long prompts still have costs:

- more latency
- higher price
- more irrelevant material
- harder prompt management
- more distraction, redundancy, and position effects

So simply "stuffing everything in" is rarely the best design.

### 12.3 Truncation is dangerous

If context is too long, something must be cut.

Naive truncation can be harmful because it may remove:

- the exact answer sentence
- the section header that explains the chunk
- the later part of a procedure
- the exception that changes the rule

So truncation should be deliberate.

### 12.4 Compression and summarization

Some systems deal with context limits by compressing information before final generation.

Examples:

- summarize multiple retrieved chunks
- extract only answer-bearing sentences
- merge duplicates
- keep headings plus key lines

This can help, but compression also adds risk.
A summary stage can lose detail or introduce error.

So compression is not free.
It trades space for potential information loss.

---

## 13. Common Failure Modes

RAG systems often look straightforward on diagrams, but they fail in many distinct ways.

Understanding those failures is essential.

### 13.1 Wrong retrieval

The system retrieves passages that are related to the topic but not actually useful for the question.

Example:

Query:
- "How long do audit logs remain available?"

Retrieved chunk:
- a page about system monitoring in general

This is a retrieval failure.

The chunk may look semantically close, but it does not contain the needed fact.

Causes may include:

- weak embeddings
- vague queries
- poor chunking
- bad metadata filters
- approximate search errors
- weak reranking

### 13.2 Missing context

Sometimes the right information exists in the corpus, but it is not retrieved at all.

This may happen because:

- the relevant chunk was split badly
- the query wording did not match
- top k was too small
- the answer was in an adjacent chunk
- filtering removed the right passage
- indexing was incomplete or stale

This failure is especially serious because generation cannot recover grounded use of missing evidence.

If the evidence never enters the prompt, the model cannot ground the answer in that evidence, even though it may still answer from prior knowledge.

### 13.3 Hallucination

A hallucination is an answer that sounds plausible but is not supported by the provided context, or is simply false.
In citation-heavy systems, it is useful to separate unsupported claims from false claims: a statement can be true in the world but still be ungrounded relative to the retrieved sources.

In RAG, hallucination can still happen even when retrieval works reasonably well.

The model may:

- fill in missing details from prior knowledge
- guess the most likely continuation
- combine source fragments incorrectly
- state stronger conclusions than the text supports

This is why RAG reduces hallucination risk, but does not eliminate it.

### 13.4 Context overload

The system retrieves too much material or too much repetitive material.

Then the prompt becomes crowded.

The model may:

- focus on weak evidence
- miss the key sentence
- average across conflicting chunks
- produce vague answers because the context is noisy

So one failure mode is not too little context, but too much bad context.

### 13.5 Conflicting sources

Different documents may disagree.

For example:

- an old policy says one thing
- a newer policy says another
- one manual describes version 2
- another describes version 3

If both are retrieved together and the prompt does not handle versioning or dates clearly, the model may produce an inconsistent answer.

### 13.6 Good retrieval, bad synthesis

Sometimes the correct evidence is present, but the answer is still wrong.

This happens when the generation step fails to synthesize correctly.

For example, the answer may require:

- combining two clauses from different chunks
- following a conditional rule
- noticing an exception
- comparing dates or limits

The retrieved text may be enough, but the model may still reason poorly over it.

### 13.7 No-answer situations

A user may ask something the corpus does not contain.

If the system is not designed to abstain, it may still answer confidently.

This is dangerous because the presence of retrieved context can make the answer look grounded even when it is not.

So a robust RAG system needs a clear behavior for:
- no evidence
- weak evidence
- conflicting evidence

---

## 14. Why RAG Still Hallucinates

Because this issue is so important, it deserves separate emphasis.

A common beginner belief is:

- "If I use RAG, hallucinations are solved."

That is false.

RAG helps because it gives the model external evidence.
But the generator is still a language model.

It still predicts text probabilistically.

### 14.1 Retrieval does not force obedience

The model sees the retrieved context, but it is not a symbolic proof engine.

It can still:

- ignore part of the context
- misuse a passage
- answer from prior habits
- produce text that merely sounds reasonable

### 14.2 The model may bridge gaps too aggressively

Suppose the context says:

- premium users receive phone support
- trial users receive email support

Now the user asks:
- "Do standard paid users receive phone support?"

If "standard paid users" is not explicitly described, the model may guess based on partial analogy.

That guess may sound smooth and professional, but it is still unsupported.

### 14.3 Better grounding is a system property

Hallucination control does not come from one trick.
It usually requires several parts working together:

- good retrieval recall
- strong reranking
- clean context construction
- prompt rules for abstention
- source citation
- evaluation on real failures

So grounded generation is not automatic.
It must be engineered.

---

## 15. Practical Limitations of RAG

RAG is useful, but it is not magic.

A realistic system has several limits.

### 15.1 Retrieval depends on representation

If the embeddings do not capture the domain well, retrieval quality will be weak.

Specialized language, abbreviations, code, tables, and formulas can all cause problems.

### 15.2 Documents may not be text-friendly

Many real sources are messy:

- PDFs with broken layout
- tables split across lines
- scanned images
- mixed code and prose
- duplicated headers and footers

If ingestion is poor, retrieval quality drops before modeling even begins.

### 15.3 Chunking can never be perfect for every query

A chunk size that works well for one kind of question may work badly for another.

This is a structural limitation.
One segmentation cannot optimize every future information need.

### 15.4 Latency and cost increase with pipeline complexity

A production RAG system may include:

- query rewriting
- embedding
- vector search
- reranking
- prompt building
- generation
- citation formatting

Each stage adds time and cost.

So better quality often competes with speed and budget.

### 15.5 Maintenance is continuous

A RAG system is not trained once and finished.

It often requires ongoing work:

- updating documents
- rebuilding indexes
- tracking stale content
- monitoring failure cases
- tuning chunking and prompts
- evaluating answer quality

In practice, RAG is as much an information system as it is an NLP system.

### 15.6 Some tasks need more than text retrieval

If the answer depends on:

- exact database state
- real-time API results
- multi-step calculations
- permissions logic
- structured business rules

then plain text RAG may be insufficient.

In such cases, the system may need tools, databases, or structured reasoning in addition to retrieval.

So RAG is powerful, but it is only one design pattern.

---

## 16. A Practical Mental Model

A useful way to think about RAG is this:

- retrieval decides what the model gets to read
- context building decides what the model sees clearly
- prompting decides what the model is asked to do
- generation decides how the answer is expressed

If any one of those stages is weak, answer quality suffers.

This also explains why debugging RAG can be difficult.

When an answer is wrong, the root cause may be:

- the wrong query
- the wrong chunking
- the wrong retrieval result
- poor reranking
- noisy prompt construction
- insufficient context budget
- generator hallucination

So "the model answered badly" is often too vague.
A RAG pipeline should be analyzed stage by stage.

---

## 17. Summary

Retrieval-Augmented Generation combines external retrieval with language-model generation. The basic pipeline is straightforward: prepare documents as chunks, embed and index them, turn the user question into a retrieval query, retrieve relevant chunks, optionally rerank them, build a context window, and ask the model to answer from that context. The practical difficulty is that every stage matters. Chunking determines what can be found. Retrieval determines what evidence is available. Context building determines what fits into the prompt. Prompt construction influences whether the model stays grounded or improvises. Context limits force selection because not all relevant text can fit. RAG often improves factuality, freshness, and domain specificity, but it can still fail through wrong retrieval, missing context, noisy prompts, conflicting sources, and hallucinated generation. In practice, RAG is best understood not as a single model feature, but as a pipeline for giving a generator access to useful evidence at answer time.

---

## 18. What Comes Next

Now we have the full path from embeddings to retrieval, ranking, and grounded generation.

But building a RAG system is not the same as knowing whether it works well.

We still need to answer questions such as:

- how do we measure retrieval quality separately from answer quality
- how do we detect hallucinations and unsupported claims
- how do we evaluate end-to-end system behavior on real queries

In the next chapter, we will study debugging and optimization for retrieval and RAG systems, including how to measure whether the right evidence was found and how to improve weak stages in the pipeline.

---

## 19. Output of Chapter

Reader understands:

- what RAG is and why it is useful
- how the end-to-end RAG pipeline works
- how query formulation affects retrieval
- why chunking is central to practical performance
- how context is selected and assembled for generation
- why prompt construction affects grounded behavior
- how context limits create token-budget trade-offs
- what common RAG failure modes look like
- why RAG reduces but does not eliminate hallucination
- what practical limitations remain in real systems
