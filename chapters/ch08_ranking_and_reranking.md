# Chapter 8: Ranking and Re-ranking

---

## 1. Introduction: Retrieval Is Not the Same as Ordering

In Chapter 7, we moved from embeddings to retrieval.

Given a query, we used vector similarity to find nearby items in an index.
That is an important step, but it does not solve the full search problem.

Why not?

Because finding a candidate set is not the same as deciding the best order of results.

Suppose the query is:

- "how do I reset my password"

A retrieval system might return these documents:

- a step-by-step password reset guide
- a general account security page
- a page about password length rules
- a troubleshooting article about login failures

All of these may be somewhat related.
But they are not equally useful.

This is where **ranking** becomes important.

A practical search system usually has two jobs:

1. **Retrieve** a small set of plausible candidates from a large collection
2. **Rank** those candidates so the most relevant ones appear first

This chapter explains that distinction and shows how modern NLP systems improve quality by adding a second stage called **reranking**.

---

## 2. Retrieval vs Ranking

These two terms are closely related, but they describe different tasks.

### 2.1 Retrieval

Retrieval answers the question:

**Which items are worth considering at all?**

If you have:

- 10 thousand documents
- 1 million documents
- 100 million documents

you cannot run an expensive model on every document for every query.

So retrieval acts as a fast filter.
Its goal is to reduce a huge search space to a small candidate set.

Example:

- corpus size = 1,000,000 documents
- retrieve top 100 candidates

At this stage, the system is allowed to be somewhat approximate.
It mainly needs to avoid missing too many good results.

### 2.2 Ranking

Ranking answers a different question:

**Among the retrieved candidates, which ones should come first?**

Once the candidate set is small, the model can spend more computation on careful comparison.

So ranking is about:

- ordering candidates
- improving relevance near the top
- making the first few results more useful

This leads to a common architecture:

- first stage: retrieve quickly
- second stage: rank more accurately

That second stage is what we call **reranking** when it takes an already retrieved list and improves its order.

---

## 3. Why Precision and Recall Matter

To understand retrieval and ranking, we need two evaluation ideas:

- precision
- recall

These are basic concepts, but they describe an important trade-off.
For ranking tasks, we usually measure them at a cutoff such as precision@k or recall@k.
Many ranking evaluations also use order-aware metrics such as MRR or nDCG.

### 3.1 Precision

Precision asks:

**Of the items we returned, how many were actually relevant?**

Equation:

precision = relevant retrieved / total retrieved

Example:

- system returns 10 documents
- 7 are relevant

Then:

precision = 7 / 10 = 0.7

High precision means the returned results are mostly good.

### 3.2 Recall

Recall asks:

**Of all relevant items that exist, how many did we successfully return?**

Equation:

recall = relevant retrieved / total relevant items

Example:

- there are 20 relevant documents in the corpus
- system returns 7 of them

Then:

recall = 7 / 20 = 0.35

High recall means the system misses fewer good items.

### 3.3 Why the trade-off exists

In practice, improving one can hurt the other.

If the system returns only 2 results, and both are correct:

- precision may be high
- recall may be low

If the system returns 500 results:

- recall may improve
- precision may fall

This is why retrieval and ranking have different goals.

A first-stage retriever usually cares a lot about **recall**.
It wants the good documents to be somewhere in the candidate set.

A reranker usually cares more about **precision at the top**.
It wants the best documents to appear first.

This is the core intuition:

- first-stage retrieval is usually tuned for candidate-set recall
- ranking improves quality near the top of the list

---

## 4. Why Retrieval Alone Is Often Not Enough

Embedding retrieval is powerful, but it is still a rough approximation of relevance.

A bi-encoder style retrieval system often gives one vector to the query and one vector to each document.
Then it compares them with cosine similarity or dot product.

That is fast.
But it also compresses a lot of meaning into one fixed-size vector.

This creates several problems.

### 4.1 Fine details can be lost

These queries are related, but not identical:

- "how to reset password"
- "how to change password policy"
- "password reset email not received"

A single vector may place them near similar documents, but the exact user intent may differ.

### 4.2 Query-document interactions are limited

A retrieval vector can capture overall meaning.
But a bi-encoder may not fully capture detailed query-document relationships such as:

- negation
- exact entity matching
- phrase structure
- subtle differences in intent

Example:

- "python list sort descending"
- "python list not sorting descending"

These are close in topic, but not the same problem.

### 4.3 Relevance is not just similarity

A document can be semantically related and still be a poor answer.

For query:

- "refund policy for annual subscription"

a document about:

- general billing support

may be semantically close, but a document with the exact refund rules is more useful.

So similarity search is often a good first step, not the final decision.

---

## 5. Bi-encoders: Fast but Approximate

A **bi-encoder** encodes the query and document separately.

Conceptually:

- q = encoder(query)
- d = encoder(document)
- score = similarity(q, d)

The similarity is often:

- cosine similarity
- dot product

### 5.1 Why bi-encoders are useful

The main advantage is speed.

Because documents are encoded independently, we can precompute document embeddings offline.

That means:

- encode all documents once
- store their vectors in an index
- encode only the query at search time
- retrieve nearest neighbors quickly

This makes bi-encoders ideal for large-scale retrieval.

### 5.2 What bi-encoders capture well

They are usually good at:

- broad semantic similarity
- topic matching
- paraphrase-style matching
- fast retrieval over large corpora

Example:

- query: "reset my account password"
- document: "how to change your login password"

A good sentence embedding model may place these near each other even if the wording differs.

### 5.3 What bi-encoders miss

The weakness is that the query and document do not directly interact during encoding.

Each side is compressed separately.
Only the final vectors are compared.

So the model may miss:

- exact phrase alignment
- subtle contradictions
- word-level evidence
- fine-grained relevance judgments

This is why bi-encoders are often used for retrieval, but not as the final ranking model.

---

## 6. Cross-encoders: Slower but More Accurate

A **cross-encoder** processes the query and document together.

Conceptually:

- score = model(query, document)

Instead of making two independent embeddings and comparing them later, the model reads both texts in the same forward pass.

This allows much richer interaction.

### 6.1 Why cross-encoders are stronger rankers

Because the model sees both texts together, it can model fine-grained interactions between query tokens and document tokens.

It can better learn patterns such as:

- does this document answer this exact question?
- does this passage support or contradict the query?
- which words in the document matter most for this query?

This usually gives better ranking quality than a simple embedding similarity score.

### 6.2 Why cross-encoders are expensive

The disadvantage is that document vectors cannot be precomputed in the same useful way.

If the score depends on the specific query-document pair, then each new query requires a new model run for every candidate.

That is too expensive for large corpora.

Example:

- 1 query
- 1,000,000 documents

Running a cross-encoder on all pairs is usually impractical.

So cross-encoders are rarely used for first-stage retrieval.
They are mainly used after retrieval has already narrowed the candidate set.

---

## 7. Bi-encoder vs Cross-encoder

We can now state the contrast clearly.

### 7.1 Bi-encoder

Strengths:

- fast
- scalable
- supports ANN search
- document embeddings can be precomputed

Weaknesses:

- less precise
- weaker query-document interaction
- may miss fine-grained relevance

### 7.2 Cross-encoder

Strengths:

- more accurate ranking
- stronger token-level interaction
- better for subtle relevance decisions

Weaknesses:

- slow
- expensive
- not practical over very large candidate spaces

So the typical division of labor is:

- bi-encoder for retrieval
- cross-encoder for reranking

That combination gives a useful balance between speed and quality.

---

## 8. The Re-ranking Pipeline

A practical pipeline usually looks like this.

### 8.1 Step 1: Prepare document representations

Before queries arrive, build the first-stage retrieval system.
This may use a bi-encoder, a lexical method such as BM25, or a hybrid of both.

This is an offline step.

### 8.2 Step 2: Encode the query

At search time, prepare the query for the chosen first-stage retriever.

### 8.3 Step 3: Retrieve top N candidates

Use the first-stage retriever to get a candidate set.

Example:

- retrieve top 50
- or top 100
- or top 200

The exact number depends on latency and quality needs.

At this stage, the goal is not perfect ordering.
The goal is to avoid dropping good candidates too early.

### 8.4 Step 4: Re-score the candidates

Now run a cross-encoder on each query-document pair in the candidate set.

Example:

- cross_encoder(query, doc_1) -> 3.2
- cross_encoder(query, doc_2) -> 1.4
- cross_encoder(query, doc_3) -> 2.7

These scores are usually more reliable than raw embedding similarity for final ordering.
They are model scores, not calibrated probabilities.

### 8.5 Step 5: Sort by reranking score

Sort the candidates by the cross-encoder score.

This produces a better final ranking.

### 8.6 Step 6: Return the top results

Return the top k items to the user or pass them to a downstream system.

For example:

- top 5 search results
- top 3 support articles
- top 10 passages for question answering

This is the standard **retrieve, then rerank** pattern.

---

## 9. Why the Pipeline Works

The pipeline works because it separates two jobs that have different requirements.

### 9.1 Retrieval needs speed

At large scale, the system must search quickly.
Bi-encoders make this possible because they support precomputation and efficient nearest-neighbor lookup.

### 9.2 Ranking needs detail

Once the candidate set is small, the system can afford more careful comparison.
Cross-encoders use the extra computation to improve the ordering.

### 9.3 The stages compensate for each other

The first stage is broad but imperfect.
The second stage is precise but expensive.

Together they give a practical result:

- good coverage from retrieval
- better ordering from reranking

This is an example of a common engineering idea:

- use a cheap model to narrow the search
- use a stronger model on the smaller set

---

## 10. Practical Trade-offs

There is no single best pipeline for every application.
You have to choose based on constraints.

### 10.1 Candidate set size

If the first stage returns too few candidates, the reranker cannot recover missing documents.

This is important:

**A reranker can only reorder what it receives.**
It cannot rank a document that retrieval never found.

So if top 20 retrieval misses the correct answer, reranking those 20 will not fix the problem.

Larger candidate sets often improve recall, but they also increase cost.
This is really a recall-at-depth trade-off: reranking quality depends on whether the right item appears in the first-stage top N.

### 10.2 Latency

Each cross-encoder call adds runtime.

If you rerank:

- 10 documents, latency may be small
- 200 documents, latency may become noticeable
- 1000 documents, latency may become too high

So better quality usually costs more time.

### 10.3 Throughput

If your system handles many queries per second, cross-encoder reranking can become a bottleneck.

This matters in production systems such as:

- web search
- recommendation
- enterprise search
- support assistants

### 10.4 Model size

Larger models often rank better, but they are slower and more expensive.

Smaller models may be a better engineering choice if:

- response time is strict
- hardware is limited
- query volume is high

### 10.5 Domain mismatch

A model trained on general text may not rank well in a specialized domain such as:

- medicine
- law
- finance
- internal company documentation

Even a strong reranker can fail if it does not understand the vocabulary and relevance patterns of the domain.

---

## 11. Common Mistakes

Ranking systems often fail for simple reasons.

### 11.1 Re-ranking too few candidates

This is one of the most common mistakes.

If retrieval returns only a tiny set, recall may already be too low.
Then the reranker has no chance to fix the real problem.

### 11.2 Blaming the reranker for retrieval errors

If the correct document is absent from the candidate set, the reranker is not the cause.

You must diagnose the stages separately:

- did retrieval find the right candidates?
- did ranking order them well?

These are different questions.

### 11.3 Using similarity score as if it were true relevance

Cosine similarity is useful, but it is not the same as human relevance judgment.

A semantically related document may still be:

- too broad
- too shallow
- outdated
- off-task

### 11.4 Comparing scores across queries

A score of 0.82 for one query is not always directly comparable to 0.82 for another query.

What matters most is usually the order within the same query, not the raw number by itself.

### 11.5 Ignoring exact constraints

Some tasks need more than semantic similarity.

Examples:

- exact product ID
- correct version number
- language filtering
- metadata restrictions
- access permissions

A good system often combines semantic ranking with filters and business rules.

### 11.6 Using only one retrieval method when the task needs more

Dense retrieval is useful, but lexical matching still matters.

For some queries, exact keywords are critical.
For others, semantic similarity is more important.

In practice, many strong systems use hybrid methods rather than relying on only one signal.

### 11.7 Ignoring structure and metadata during ranking

In organizational search, semantic similarity alone is often not enough.

Two chunks may both be about the right topic, but one may be structurally much better than the other.

Example:

- one chunk comes from the exact policy section with the correct heading and version
- another chunk comes from a broad FAQ page that only mentions the same topic loosely

If ranking ignores structure and metadata, the broader but less useful chunk may appear above the exact answer.

This is common in real systems.

### 11.8 Ignoring useful ranking signals beyond raw similarity

Another common mistake is treating semantic similarity as the only ranking signal.

Ranking often improves when the system also considers signals such as:

- exact heading match
- document title match
- document type
- version or effective date
- source authority
- chunk position inside the document
- whether the chunk is near a section title
- metadata consistency with the query constraints

These signals do not replace semantic ranking.
They refine it.

Example:

For a query about:

- "refund rules for annual plan"

all of these may be semantically related:

- a billing FAQ
- a cancellation guide
- the exact annual-plan refund policy section

Metadata and structure can help push the exact policy section higher.

---

## 12. Limitations of Re-ranking

Re-ranking improves quality, but it does not remove all problems.

### 12.1 It cannot recover missing candidates

This is the most important limitation.

If retrieval misses the correct document, reranking cannot invent it.

So overall system quality is capped by first-stage recall.

### 12.2 It adds cost

Cross-encoders are slower than bi-encoders.
That means:

- more compute
- higher latency
- lower throughput

This may be unacceptable in some real-time systems.

### 12.3 Long documents remain difficult

A reranker often works on a chunk, passage, or truncated document rather than the full original text.

If the relevant evidence is far away or split across sections, ranking quality may still suffer.
Chunking and truncation can hide document-level context or separate evidence that should be considered together.

### 12.4 Relevance can be subjective

Different users may want different things from the same query.

Example:

- "python embeddings"

One user may want a machine learning explanation.
Another may want code examples.
Another may want a library recommendation.

A ranking model may produce a reasonable order, but "best" is not always unique.

### 12.5 Models still make semantic mistakes

Even strong rerankers can fail on:

- ambiguous wording
- rare entities
- domain jargon
- temporal changes
- misleading surface similarity

So reranking should be seen as an improvement, not a guarantee.

---

## 13. Summary

Retrieval and ranking solve different problems. Retrieval finds a manageable candidate set from a large corpus, while ranking decides the best order inside that set. First-stage retrieval is usually tuned for candidate-set recall so that good candidates are not missed. Ranking usually emphasizes quality near the top so that the best results appear first. Bi-encoders are fast and scalable because queries and documents are encoded separately, which makes them good for retrieval. Cross-encoders are slower but more accurate because they process query-document pairs jointly, which makes them good for reranking. The practical pipeline is therefore: retrieve candidates quickly, then rerank them with a stronger model. This improves quality, but it cannot recover items that retrieval failed to return.

---

## 14. What Comes Next

Now we have the missing piece between retrieval and generation.

A modern NLP system often does not stop after ranking documents.
Instead, it takes the top retrieved passages and gives them to a language model as context.

That leads directly to the next topic:

- how retrieval and ranking support generation
- how selected passages become model input
- how systems answer questions using external knowledge

In the next chapter, we will combine retrieval with generation and study the full Retrieval-Augmented Generation pipeline.

---

## 15. Output of Chapter

Reader understands:

- how ranking improves retrieval results
- why retrieval and ranking are different stages
- how precision and recall shape system design
- why bi-encoders are fast but approximate
- why cross-encoders are slower but more accurate
- how reranking pipelines work in practice
- what trade-offs and limitations remain
