# Chapter 10: Debugging and Optimization

---

## 1. Introduction: A Working Pipeline Is Not the Same as a Good Pipeline

By this point, we have the main pieces of a modern retrieval or RAG system:

- embeddings
- similarity search
- ranking or reranking
- retrieval-augmented generation

That is enough to build something useful.

But in practice, many systems that look correct still perform poorly.

A user asks a reasonable question.
The system retrieves weak documents.
The ranker puts broad matches above exact answers.
The generator produces a confident response based on incomplete context.

Nothing may be broken in the software sense.
The code runs.
The models load.
The index returns results.

The problem is that **correct execution does not guarantee useful retrieval**.

This chapter explains how to debug that gap.
We will study why retrieval fails, how to inspect failures, how to measure quality, and how to improve a system step by step without guessing.

The main idea is simple:

**When a retrieval system fails, treat it as an engineering diagnosis problem, not as magic.**

---

## 2. A Useful Debugging Mindset

When a search or RAG system gives a bad answer, programmers often ask:

- Is the embedding model bad?
- Is the vector database wrong?
- Do we need a larger model?

Sometimes the answer is yes.
Often it is not.

A better first question is:

**At which stage did the failure actually happen?**

For a practical pipeline, the stages are usually:

1. the user query
2. the query representation
3. first-stage retrieval
4. ranking or reranking
5. context assembly
6. generation

A poor final answer may come from any of these.
If you do not separate them, you will optimize the wrong part.

Example:

Query:
- "how do I reset my admin password on version 4.2"

Possible failures:
- the corpus does not contain version 4.2 instructions
- the query embedding ignores the version number
- the correct chunk exists, but chunking split the instructions badly
- retrieval found the right document, but it ranked too low
- the right chunk was retrieved, but it was dropped when building the final prompt
- the generator ignored the evidence

These are very different problems.
They need different fixes.

So debugging begins by localizing the error.

---

## 3. Why Retrieval Fails

Retrieval failures usually fall into a small number of categories.

### 3.1 The relevant information is not in the corpus

This is the simplest failure.

If the answer is missing, no retriever can return it.

Common causes:

- the document was never indexed
- the document is outdated or deleted
- access rules filtered it out
- the relevant field was excluded during preprocessing
- OCR or parsing failed on the source document

This matters because many apparent model failures are actually data failures.

Before tuning models, verify that the needed information exists in searchable form.

### 3.2 The information exists, but the embedding space does not connect query and answer

This is a representation failure.

The query and the relevant document may be related in meaning, but the embedding model does not place them near each other.

Example:

Query:
- "employee laptop reimbursement"

Relevant document:
- "hardware expense repayment policy"

A weak model may not strongly connect "reimbursement" with "repayment" or "laptop" with "hardware expense."

The result is low similarity even though the document is useful.

### 3.3 Retrieval returns related documents, but not the best documents

This is one of the most common failure modes.

The system returns documents that are on the right topic, but they are too broad, too shallow, or too indirect.

Example:

Query:
- "refund policy for annual subscription"

Top result:
- general billing FAQ

Better result:
- annual plan refund rules

The system is not completely wrong.
It is just not precise enough.

That distinction matters because the fix may be ranking, not retrieval.

### 3.4 The right candidate is present, but too low in the list

Sometimes the correct chunk appears at rank 18 instead of rank 2.

If your application only uses the top 5 results, that is effectively a miss.

This is why quality near the top matters more than raw similarity scores.
A system can look reasonable in a long result list and still fail in production.

### 3.5 Approximate search misses neighbors

In large systems, retrieval often uses approximate nearest-neighbor search rather than exact brute force.

That improves speed, but it can miss some true nearest neighbors.

So a failure may come from:

- the embedding model
- the index settings
- the search parameters

The candidate cutoff k is a separate issue.
Even exact search can fail downstream if you keep too few results.

If recall drops after switching to a faster index, the problem may not be the embeddings at all.

---

## 4. Embedding Mismatch

An embedding model is trained for some objective, some data distribution, and some notion of similarity.
Your application may need a different notion.

That mismatch is a major source of weak retrieval.

### 4.1 Domain mismatch

A general embedding model may work well on news, web text, or common question-answer pairs.
It may work poorly on:

- legal clauses
- medical notes
- internal company jargon
- code
- product catalogs

Example:

Query:
- "segmentation fault in forked worker"

If the model has weak coverage of systems programming language, it may retrieve generic debugging pages instead of process-related documentation.

The issue is not that the model is useless.
It is that its training distribution does not match the task.

### 4.2 Task mismatch

Some embeddings are optimized for sentence similarity.
Others are optimized for retrieval, clustering, classification, or multilingual alignment.

Those are related tasks, but not identical.

A model that is good at judging whether two sentences are paraphrases is not automatically the best model for search.

In retrieval, we often need asymmetric matching:

- short query
- longer document
- one relevant answer among many partially related passages

That is a different setting from simple sentence similarity.

### 4.3 Query-document mismatch

Many retrieval models are trained with one encoder behavior for queries and another for documents, even if the architecture looks similar.

If you index documents with one model and embed queries with a different one, the vector spaces may not align well unless they were trained as a matched query-document pair.

Even subtler mismatches can hurt:

- different preprocessing
- different truncation lengths
- different normalization steps
- different languages or tokenization assumptions
- missing required query or document prefixes such as "query:" or "passage:"

A retrieval system is only as coherent as its full embedding pipeline.

### 4.4 When mismatch appears in practice

Typical symptoms include:

- obviously relevant results rank low
- results are topically related but rarely exact
- performance is much worse on one domain than another
- synonyms and paraphrases are missed
- rare entities or abbreviations behave badly

When you see these patterns, changing the index alone will not solve the problem.
The representation itself may need to change.

---

## 5. Chunk Size and Chunk Boundaries

In RAG and passage retrieval, we rarely embed full long documents directly.
We split them into chunks.

That makes retrieval more focused, but chunking introduces its own failure modes.

### 5.1 Chunks that are too small

Small chunks are often precise, but they may lose context.

Example:

Chunk 1:
- "If the device is managed by IT,"

Chunk 2:
- "password resets must be requested through the admin portal."

If the relevant rule is split across chunks, neither chunk may look strong enough alone.

Very small chunks can also produce ambiguous fragments.
A sentence without surrounding context may not embed well.

### 5.2 Chunks that are too large

Large chunks preserve context, but they mix many topics.

Example:
- one chunk contains installation steps, version history, troubleshooting notes, and licensing details

A query about one specific step may be diluted by the rest of the text.
A single vector has to represent too many topics at once, so the signal for the specific answer becomes weaker.

Large chunks also create practical problems:

- weaker similarity for narrow questions
- fewer chunks fit into the final model context
- rerankers may truncate long passages

### 5.3 Boundary problems

Even when chunk size is reasonable, bad boundaries can hurt.

If you split text:

- in the middle of a paragraph
- between a heading and its explanation
- between a table title and its rows
- between a question and its answer

then the semantic unit is broken.

This is why structure-aware chunking is often better than fixed character windows.

### 5.4 Overlap helps, but does not solve everything

Chunk overlap reduces boundary errors by repeating some content across adjacent chunks.

That often improves recall.
But too much overlap also creates duplicates and wastes index space.

So chunking is a trade-off:

- smaller chunks improve focus
- larger chunks preserve context
- overlap improves recall
- too much overlap reduces efficiency

There is no universal best size.
The right choice depends on the document structure and the kind of questions users ask.

### 5.5 Context-preservation failures during ingestion

Many retrieval failures start before the embedding model ever sees the text.

The source material may be ingested badly.

This is especially common in organizational knowledge systems, where the data may come from:

- PDFs
- wikis
- policy documents
- spreadsheets
- tickets
- code repositories
- exported knowledge-base pages

If structure is damaged during ingestion, later retrieval may fail even if the embedding model is strong.

Common ingestion failures include:

- document titles are dropped
- section headings are separated from their paragraphs
- tables are flattened into unclear lines of text
- lists lose numbering or order
- code blocks are merged with unrelated prose
- duplicated headers and footers pollute every chunk
- OCR errors corrupt important terms

These are not small formatting problems.
They directly change what gets stored and searched.

### 5.6 Missing structural context

Suppose a chunk says:

- "must be approved within 30 days"

If the document title and section heading were lost, that chunk may be hard to interpret.

Does it refer to:

- reimbursement
- procurement
- contract renewal
- access requests

This kind of failure appears later as poor retrieval, but the root cause is earlier:

- the system stored the text without enough context

So when debugging, do not inspect only the retrieved chunk.
Inspect what was originally stored.

### 5.7 Table and list damage

Tables and procedures often fail in ways that ordinary prose does not.

Examples:

- a table row is stored without column names
- a numbered procedure is split so that step 4 appears without steps 1 to 3
- a subsection exception is detached from the rule it modifies

In these cases, the retriever may find a chunk that looks close in meaning but is still unusable.

The fix may not be a new embedding model.
The fix may be:

- table-aware chunking
- heading-aware chunking
- parent-child chunk design
- better parsing before indexing

### 5.8 Duplicates, stale versions, and noisy storage

Another common ingestion problem is that the stored corpus itself becomes messy.

Examples:

- the same policy exists in several versions
- outdated pages remain searchable
- several near-duplicate chunks dominate retrieval
- boilerplate text appears in every chunk

Then retrieval may return:

- duplicated evidence
- stale evidence
- contradictory evidence
- generic boilerplate instead of the real answer

This is why corpus hygiene matters.

The system should not only store text.
It should store text cleanly, with version awareness and as little duplication as possible.

---

## 6. Query Rewriting

Users do not always ask questions in the form that retrieval systems handle best.

They may be vague, incomplete, noisy, or conversational.

Query rewriting tries to transform the original query into a form that retrieves better results.

### 6.1 Why rewriting helps

A rewritten query can:

- expand abbreviations
- add missing keywords
- clarify intent
- separate multiple subquestions
- convert a conversational question into a search-oriented form

Example:

Original query:
- "my 2fa broke after new phone"

Possible rewrite:
- "how to recover two-factor authentication after changing to a new phone"

The rewritten form is longer, clearer, and closer to the wording used in documentation.

### 6.2 Common rewriting strategies

Useful forms include:

- synonym expansion
- acronym expansion
- entity normalization
- spelling correction
- decomposition into smaller subqueries
- turning chat history into a standalone question

In multi-turn systems, this is especially important.
A query like:

- "what about for admins?"

is not searchable by itself.
It must be rewritten using previous context.

### 6.3 Rewriting can also hurt

A rewrite is only useful if it preserves intent.

Bad rewriting can:

- add assumptions that were not in the query
- remove important constraints
- over-generalize specific questions
- change exact entities, numbers, or versions

Example:

Original query:
- "reset password without email"

Bad rewrite:
- "how to reset password"

That rewrite removes the key constraint.

So rewriting is not automatically an improvement.
It should be evaluated like any other retrieval change.

---

## 7. Ranking Failures

Even when retrieval returns decent candidates, ranking may still fail.

### 7.1 Similarity is not the same as usefulness

A document can be semantically close and still be a poor answer.

It may be:

- too broad
- outdated
- missing the action the user needs
- about the same topic but wrong intent

A ranker must distinguish "related" from "best."

### 7.2 Exact constraints may be ignored

Embedding similarity often underweights exact requirements such as:

- product version
- date
- model number
- person name
- error code
- jurisdiction
- access level

Example:

Query:
- "backup policy for EU customers"

A semantically similar US policy is not a correct answer.

This is why many systems combine semantic ranking with metadata filters or lexical signals.

### 7.3 Candidate recall limits the ranker

A reranker cannot recover documents that retrieval never returned.

This is one of the most important practical rules in search:

**If the right answer is absent from the candidate set, ranking quality does not matter.**

So when debugging, always ask:

- did retrieval miss the answer entirely?
- or did ranking misorder available candidates?

Those are different problems.

### 7.4 Ranking models also have mismatch problems

A reranker trained on web search judgments may behave poorly on enterprise search, legal text, or support tickets.

Like embedding models, rankers are sensitive to domain, task, and label quality.

---

## 8. Evaluation Methods

Optimization without evaluation becomes guesswork.

A useful evaluation process usually combines:

- offline metrics
- manual inspection

You need both.

### 8.1 Build a small evaluation set first

Before changing models or chunk sizes, collect a set of real queries.

For each query, identify one or more relevant documents or chunks.

This does not need to be huge at first.
Even a small set of carefully chosen examples is valuable if it reflects real user needs.

Good evaluation queries include:

- common questions
- hard edge cases
- ambiguous wording
- domain-specific terms
- failures seen in logs

A weak evaluation set hides real problems.
A good one makes progress measurable.

### 8.2 Offline metrics

Offline metrics let you compare system versions quickly.

Common retrieval metrics include:

- Recall@k
- Precision@k
- Hit rate@k
- MRR
- nDCG

Basic ideas:

precision@k = relevant items in top k / k

recall@k = relevant items in top k / total relevant items

These metrics answer different questions.

**Recall@k**
- Did the candidate set contain the right answer somewhere in the top k?

This is especially useful for first-stage retrieval.
It is most trustworthy when relevance labels are reasonably complete.

**Precision@k**
- How many of the top k results are relevant?

This matters when users or downstream systems only see a small number of results.

**MRR**
- How early does the first relevant result appear?

MRR is the average reciprocal rank over many queries.

If the first relevant result is at rank 1, the score is high.
If it is at rank 20, the score is much lower.

**Hit rate@k**
- Did at least one relevant result appear in the top k?

This is related to recall@k, but it is not the same when a query can have many relevant results.

**nDCG**
- How good is the ranking when there may be multiple relevant results with different relevance levels?

This is useful when relevance is graded rather than binary.

No single metric is enough.
For example:

- high recall@50 can hide poor top-ranked results
- high precision@3 can hide missing candidates
- MRR focuses only on the first relevant item

So use metrics that match the stage you are optimizing.

### 8.3 Manual inspection

Metrics are necessary, but they are not sufficient.

You also need to look directly at real results.

Manual inspection reveals patterns that aggregate scores hide.

For each failed query, inspect:

- the original query
- the rewritten query, if any
- the top retrieved chunks
- similarity or ranking scores
- the missing relevant chunk
- chunk boundaries and surrounding context

Scores are usually most meaningful within the same query and model.
They should not be over-interpreted as universal thresholds across different systems.

This helps answer practical questions:

- Was the answer absent from the corpus?
- Did chunking split the evidence?
- Were top results semantically related but too broad?
- Did the reranker ignore an exact constraint?
- Did a rewrite distort the query?

Manual inspection is slower than metrics, but it gives causal understanding.
Without it, you may improve a number without fixing the real user problem.

### 8.4 Answer-level RAG evaluation

For RAG systems, retrieval metrics are not enough.
You also need to inspect the final answer.

Useful answer-level questions include:

- Is the answer supported by the retrieved context?
- Did the system miss the right evidence entirely?
- Was the evidence present, but the model synthesized it incorrectly?
- Did the answer add unsupported claims?

This helps separate two important failure types:

- retrieval miss: the right evidence never reached the prompt
- synthesis failure: the evidence was present, but the answer still went wrong

That distinction is essential for grounded system debugging.

---

## 9. Iterative Improvement

Strong retrieval systems are usually built by repeated small improvements, not one dramatic change.

A practical loop looks like this:

1. collect failing queries
2. classify failure types
3. change one important variable
4. re-evaluate
5. keep the change only if it helps

This process matters because many interventions interact.

Example changes:

- switch embedding model
- change chunk size
- add overlap
- introduce query rewriting
- add metadata filters
- increase retrieval depth
- add reranking
- tune ANN search settings

If you change everything at once, you will not know what helped.

A good optimization process is therefore controlled and incremental.
It should also avoid overfitting to one small evaluation set.
If you tune repeatedly on the same examples, the metrics may improve while generalization gets worse.

### 9.1 Classify failures before fixing them

Useful categories include:

- missing data
- embedding mismatch
- chunking failure
- query formulation failure
- retrieval recall failure
- ranking failure
- prompt assembly failure

Once failures are grouped, priorities become clearer.

If most errors are due to missing candidates, improve recall first.
If most errors are due to poor top ordering, focus on ranking.
If many failures involve version numbers or exact IDs, add lexical or metadata constraints.

### 9.2 Optimize the highest-leverage stage first

In many systems, the best order is:

1. ensure the corpus is correct
2. ensure chunking is reasonable
3. ensure retrieval recall is acceptable
4. improve top ranking
5. optimize generation behavior

There is little value in prompt tuning a generator if retrieval is still returning the wrong evidence.

---

## 10. Practical Limitations

Even a well-debugged retrieval system has limits.

### 10.1 Relevance is partly subjective

For some queries, there is no single best answer.

Example:
- "best way to learn transformers"

One user may want theory.
Another may want code.
Another may want a short tutorial.

A retrieval system may produce a reasonable ranking without satisfying every user equally.

### 10.2 Labels are imperfect

Offline evaluation depends on relevance judgments.
Those judgments are often incomplete or noisy.

If your labeled set misses some good documents, metrics may underestimate performance.
If labels are inconsistent, small metric differences may not mean much.

### 10.3 Corpora change over time

A system that works today may degrade later because:

- documents are added
- terminology changes
- policies change
- users ask new kinds of questions

Retrieval quality is not a one-time achievement.
It must be monitored and revisited.

### 10.4 Better quality often costs more

Many improvements increase:

- latency
- memory use
- indexing cost
- annotation cost
- engineering complexity

Examples:
- larger candidate sets improve recall but cost more
- rerankers improve precision but add latency
- overlap improves chunk recall but increases index size

Optimization is therefore not just about accuracy.
It is about trade-offs.

### 10.5 Offline and online metrics can disagree

Offline retrieval metrics are essential, but they do not always predict user impact perfectly.

Online signals such as:

- click-through rate
- answer acceptance
- task success
- user abandonment
- A/B test results

may move differently from offline recall@k or nDCG.

That is because real users react to the full system, including ranking, prompt design, generation quality, and interface behavior.

So optimization should compare both:

- offline metrics for fast iteration
- online metrics for real-world validation

---

## 11. Summary

Debugging retrieval systems means locating failure at the correct stage instead of guessing. Retrieval can fail because the answer is missing, because the embedding model does not align query and document well, because chunking hides the evidence, because query wording is weak, or because ranking places related but inferior results too high. Evaluation should combine offline metrics such as recall@k, precision@k, MRR, and nDCG with manual inspection of real failures. Improvement is usually iterative: collect failures, classify them, change one part of the pipeline, and measure again. Better systems come less from clever tricks than from careful diagnosis.

---

## 12. What Comes Next

Now we know how to make a retrieval pipeline work better.

But a strong offline system is still not the same as a production system.
Once retrieval quality is acceptable, new questions appear:

- how much latency is acceptable
- how large the index can become
- how to cache and update results
- how to monitor quality after deployment
- how to balance cost against accuracy

In the next chapter, we will move from debugging and optimization to production concerns and study what it takes to run embedding-based retrieval systems reliably at real scale.

---

## 13. Output of Chapter

Reader understands:

- why retrieval systems fail in practice
- how embedding mismatch affects search quality
- how chunk size and chunk boundaries change retrieval behavior
- when query rewriting helps and when it hurts
- why ranking can fail even after retrieval succeeds
- how to evaluate systems with offline metrics and manual inspection
- how to improve a pipeline iteratively
- what practical limitations remain even after optimization
