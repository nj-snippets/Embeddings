# Chapter 7: Similarity Search and Retrieval

---

## 1. Introduction: From Embeddings to Search

In the previous chapters, we built the main pieces needed for modern retrieval:

- words can be represented as vectors
- sentences and documents can also be represented as vectors
- vector similarity can be measured geometrically
- transformer-based models can produce richer text embeddings

That gives us a useful representation.

But representation alone is not enough.

A practical system usually needs to answer a question such as:

- Which documents are most similar to this query?
- Which support tickets are closest to this new ticket?
- Which product descriptions match this search request?
- Which text chunks should be retrieved before generation?

This is the retrieval problem.

Given a query vector and a large collection of stored vectors, we want to find the most similar items quickly.

This chapter explains how that works.

We will move from the geometric ideas of earlier chapters to the system problem of searching large collections of embeddings.

---

## 2. The Core Problem: Find Similar Items

Suppose we have a collection of text items:

- FAQ answers
- documents
- paragraphs
- support tickets
- code snippets

For each item, we create an embedding.

Now a user enters a query:

- "how do I reset my password"

We also convert that query into an embedding.

At that point, the task becomes:

**Given one query vector, find the stored vectors that are closest to it.**

This sounds simple, but it is the core of semantic search.

A traditional keyword search system asks:

- which items contain the same words?

An embedding-based retrieval system asks:

- which items have similar meaning in vector space?

This is often called **dense retrieval** because the search is based on dense vector representations.

This difference matters.

Example:

Query:
- "change account password"

Candidate documents:
- "steps to reset your password"
- "how to update billing address"
- "account login troubleshooting"

A keyword system may miss useful matches if the exact words differ.

A vector retrieval system can still return the first document because "change password" and "reset password" may have similar vector representations.

So retrieval is the practical use of embeddings at scale.

---

## 3. Retrieval as Nearest-Neighbor Search

The retrieval problem is usually framed as a nearest-neighbor search problem.

We have:

- one query vector q
- many stored vectors d1, d2, ..., dN

We compute a similarity score between q and each stored vector.

Then we return the top k items with the highest scores.

If we use cosine similarity, we search for the vectors with the largest cosine value.

If we use a distance measure, we search for the vectors with the smallest distance.

This is called nearest-neighbor search because we are looking for the nearest items in the embedding space.

Example:

Stored items:
- d1 = "reset your password"
- d2 = "download monthly invoice"
- d3 = "change login credentials"

Query:
- q = "how do I change my password"

If the embeddings are good, q should be near d1 and d3, and farther from d2.

So retrieval depends on two things:

- the quality of the embedding space
- the method used to search that space

A good search method cannot fix a bad embedding model.
A good embedding model still needs an efficient search method.

Both parts matter.

---

## 4. Similarity Metrics

To retrieve similar items, we need a rule for comparing vectors.

In practice, the most common choices are:

- cosine similarity
- dot product

Euclidean distance is also possible, but embedding retrieval systems often use cosine or dot product.

The reason is simple:

- cosine focuses on direction
- dot product mixes direction and length

That difference changes retrieval behavior.

### 4.1 Dot product

For vectors q and d:

dot(q, d) = sum_i q_i * d_i

The dot product tends to become larger when:

- the vectors point in similar directions
- the vectors have larger magnitudes

So dot product rewards both alignment and length.
If two vectors point in opposite directions, the score can become smaller or negative.

This can be useful if vector magnitude itself carries information.

### 4.2 Cosine similarity

For vectors q and d:

cosine(q, d) = dot(q, d) / (||q|| * ||d||)

Cosine similarity divides by the vector lengths.

So it mostly measures directional alignment rather than raw size.

This is often a better match for semantic similarity.

### 4.3 Why cosine is often preferred

In many embedding systems, vector length is affected by:

- training dynamics
- token frequency
- model-specific behavior

Those effects do not always correspond directly to meaning.

Cosine reduces the influence of length and emphasizes direction.

That is why cosine similarity is a common default for semantic retrieval.
But the best metric usually follows how the embedding model was trained and evaluated.

### 4.4 Cosine vs dot product in practice

The difference between cosine and dot product is important.

Suppose two document vectors point in almost the same direction, but one has much larger magnitude.

- cosine may treat them as very similar
- dot product may favor the longer vector much more strongly

So dot product can rank long-magnitude vectors higher even when their direction is not better aligned.

This is not always wrong.
It depends on how the embeddings were trained.

A useful practical rule is:

- if you want similarity mainly by direction, cosine is a strong default
- if your model was trained so that vector magnitude should matter, dot product may be appropriate

### 4.5 Normalization and an important special case

If all vectors are normalized to length 1, then:

cosine(q, d) = dot(q, d)

In that case, cosine and dot product produce the same ranking.

This is common in retrieval pipelines.

A system may normalize all stored vectors once during indexing and normalize the query vector at search time.
Then retrieval can use a dot product implementation while behaving like cosine search.

So when comparing systems, it is important to ask:

- are the vectors normalized?
- which metric is actually used during retrieval?

The metric and the preprocessing together define the search behavior.

---

## 5. Exact Search by Brute Force

The simplest retrieval method is brute-force search.

The idea is direct:

1. embed the query
2. compare it with every stored vector
3. compute a score for each one
4. sort by score
5. return the top k results

This method is also called exact search because it checks every candidate.

If the most similar item exists in the collection, brute-force search will find it, assuming the similarity metric is implemented correctly.

### 5.1 Example

Suppose we store four document vectors:

- d1 = password reset guide
- d2 = refund policy
- d3 = login troubleshooting
- d4 = server deployment notes

For the query:

- "cannot sign in to my account"

we compute:

- score(q, d1)
- score(q, d2)
- score(q, d3)
- score(q, d4)

Then we sort the results.

If d3 and d1 receive the highest scores, they are returned.

That is the entire retrieval process in its simplest form.

### 5.2 Why brute force is useful

Brute-force search has important strengths:

- simple to implement
- exact
- easy to debug
- useful as a baseline
- often good enough for small datasets

Exact search may be acceptable far beyond a few thousand vectors, depending on vector dimension, hardware, batching, latency targets, and query volume.

For learning and evaluation, it is especially valuable because it gives the true nearest neighbors under the chosen metric.

### 5.3 The cost of brute force

The weakness is speed.

If the collection has N vectors, brute-force search must compare the query with all N vectors.

That means the work grows linearly with the collection size.

More items mean more comparisons.

For a tiny dataset, this is fine.
For a very large dataset, it becomes expensive.

This is the main reason retrieval systems need something more advanced.

---

## 6. The Scaling Problem

Brute-force search becomes difficult when either of these grows:

- the number of vectors
- the number of queries per second

A system with a million stored vectors is very different from a system with ten thousand.

If every query must score all one million vectors, latency increases quickly.

This creates several practical problems.

### 6.1 Latency

Users expect retrieval to be fast.

A search that takes several seconds may feel broken, even if the results are good.

In real systems, latency often matters as much as accuracy.

### 6.2 Compute cost

Comparing a query against every vector requires repeated numerical operations.

At small scale, this is manageable.
At large scale, it becomes costly in CPU time, memory bandwidth, and infrastructure.

### 6.3 Memory pressure

Large vector collections take space.

If each item has a high-dimensional embedding and the corpus contains millions of items, storage and memory access become important engineering concerns.

### 6.4 Dynamic updates

Some systems constantly add, delete, or modify items.

A search method must handle not only many vectors, but also a changing collection.

### 6.5 The main trade-off

This leads to a key engineering trade-off:

- exact search gives the true nearest neighbors but can be slow
- faster search methods usually give approximate neighbors

This is the motivation for approximate nearest neighbors.

---

## 7. Approximate Nearest Neighbors (ANN)

Approximate nearest-neighbor search, usually called ANN, speeds up retrieval by avoiding a full comparison with every stored vector.

The central idea is:

**Do not search the entire collection equally. Search the most promising part of it first.**

ANN methods try to return results that are very close to the true nearest neighbors, but they do not guarantee a perfect answer every time.

That is why they are called approximate.

### 7.1 Intuition

Imagine searching for a restaurant in a large city.

A brute-force approach would inspect every restaurant.

A smarter approach would first narrow the search to neighborhoods that are likely to contain good matches.

ANN does the same thing in vector space.

Instead of checking everything, it tries to identify promising candidates quickly.

### 7.2 Why approximation is acceptable

In many retrieval systems, exact perfection is not necessary.

If the true best result is missed occasionally, but the system is much faster and still returns highly relevant items, that trade-off is often worthwhile.

This is especially true when retrieval is only the first stage of a larger pipeline.

For example:

- retrieval returns 50 candidates quickly
- a later ranking stage reorders those candidates more carefully

In that setting, retrieval mainly needs high recall:
it should bring back enough good candidates for later stages to work with.

### 7.3 ANN changes the objective

With brute-force search, the goal is:

- find the exact nearest neighbors

With ANN, the goal is usually:

- find very good neighbors much faster

So ANN optimizes for a balance between:

- speed
- memory
- recall

Here, recall often means something like recall@k:

- how often the approximate search returns items that overlap with the true top-k results from exact search

Higher recall is better, but usually slower.
Lower latency is faster, but may miss some good items.

This trade-off is central to retrieval engineering.

---

## 8. Basic Indexing Concepts

ANN methods rely on indexes.

An index is a data structure built over the stored vectors so that search can avoid scanning everything.

This idea is similar to indexing in ordinary databases.

A database index helps locate rows without reading every row.
A vector index helps locate candidate vectors without comparing against every vector.

The details vary, but most vector indexes use one or more of the following ideas.

### 8.1 Partition the space

One approach is to divide the vector space into regions.

At search time, the query is first mapped to the regions that look most relevant.

Then only the vectors in those regions are searched carefully.

Intuition:

- first choose likely areas
- then search inside them

This reduces the number of comparisons.

The risk is that the true nearest neighbor may be in a region that was not searched.

### 8.2 Build neighbor links

Another approach is to connect vectors to other nearby vectors, forming a graph.

Search begins from one or more entry points and moves through the graph toward vectors that look closer to the query.

Intuition:

- start somewhere in the space
- repeatedly move to better nearby candidates
- stop when no local move improves the result

This can work very well in practice.

The graph is designed so that local steps can still lead efficiently to good global neighbors.

### 8.3 Use compressed representations

A third idea is to store vectors in a compact approximate form.

Search first uses the compressed version to narrow the candidate set.
Then it may refine the results using the original vectors.

Intuition:

- use a cheap rough comparison first
- use a more accurate comparison only on a short list

This reduces memory use and speeds up search.

### 8.4 Two-stage search inside the index

Many practical indexes behave like this:

1. use a coarse method to generate candidates
2. use a finer method to score those candidates

So ANN itself often contains an internal retrieval-and-refinement process.

This is a useful pattern to remember because it appears again at larger system levels.

### 8.5 Index build time and query time

An index helps at query time, but it usually requires extra work beforehand.

This creates another trade-off:

- more index-building work can make later queries faster
- easier updates can make query quality or speed worse

So indexing is not free.
It shifts work from search time to preparation time.

---

## 9. Common ANN Styles

You do not need the full internal math to understand the main families of ANN methods.

A practical conceptual view is enough.

### 9.1 Cluster-first methods

These methods group vectors into coarse regions.

At query time, the system first chooses the most relevant regions, then searches only inside them.

Strengths:

- efficient for large collections
- easy to understand conceptually

Weaknesses:

- quality depends on how well the space was partitioned
- a good item can be missed if the wrong regions are chosen

### 9.2 Graph-based methods

These methods create links between nearby vectors and search by moving through the graph.

Strengths:

- often strong practical performance
- good balance of speed and quality

Weaknesses:

- can be more complex to build and maintain
- updates may be harder than in simpler structures

### 9.3 Compressed-search methods

These methods use compact approximations of vectors.

Strengths:

- lower memory use
- faster coarse comparisons

Weaknesses:

- some detail is lost
- extra refinement may be needed

Common examples you may see in practice are:

- IVF for coarse partitioning
- HNSW for graph-based search
- PQ for vector compression

The important point is not the exact algorithm names.
The important point is that ANN works by reducing the search space before full comparison.

---

## 10. Vector Databases, Conceptually

A vector index solves the search problem.
A vector database wraps that capability into a usable storage and retrieval system.

Examples:

- FAISS and hnswlib are vector search libraries
- Qdrant, Milvus, Weaviate, and Pinecone are vector database or managed vector search systems

Conceptually, a vector database stores:

- vectors
- item identifiers
- original text or references
- metadata such as language, date, category, or access rules
- one or more indexes for similarity search

It usually provides operations such as:

- insert vectors
- update vectors
- delete vectors
- search by vector similarity
- filter by metadata
- return top k results

### 10.1 What a vector database adds

Compared with a bare ANN library, a vector database often adds system features such as:

- persistence
- APIs
- metadata filtering
- sharding or replication
- operational management

So the main difference is not the mathematical idea.
The main difference is system packaging and operational support.

### 10.2 What a vector database does not do

A vector database does not solve embedding quality by itself.

It cannot fix:

- a poor embedding model
- bad chunking
- the wrong similarity metric
- missing domain coverage

If the vectors do not encode useful meaning for the task, a better database will not make retrieval good.

This is an important practical point.

A retrieval system is not just:

- choose a vector database

It is the combination of:

- representation
- indexing
- search
- evaluation

### 10.3 Metadata matters

Real retrieval systems usually need more than pure similarity.

Example:
a support search system may require:

- only documents in English
- only items from the current product version
- only content visible to the current user

So vector retrieval often combines:

- semantic similarity
- metadata filtering

This is one reason vector databases are useful in production systems.

---

## 11. The Retrieval Pipeline

A retrieval system is usually a pipeline, not a single operation.

A simple practical pipeline looks like this.

### 11.1 Step 1: Prepare the collection

First we decide what units to retrieve.

These might be:

- full documents
- paragraphs
- chunks
- question-answer pairs

Then we:

- compute an embedding for each item
- store the vector
- store the item text or a reference to it
- store useful metadata
- build an index

This is often called indexing or ingestion.

#### Why this step matters more than it first appears

At first glance, this may look like a simple preprocessing step.
In practice, it is one of the most important design choices in the whole system.

Why?

Because retrieval quality depends not only on the embedding model, but also on what exactly gets stored.

If the stored item loses too much structure, then later search becomes weaker.

Examples:

- a policy paragraph without its section heading may become ambiguous
- a table row without its table title may lose its meaning
- a code block without the surrounding explanation may be hard to retrieve correctly

So preparing the collection is not only about computing vectors.
It is about preserving enough context that the stored units still make sense when retrieved later.

#### Minimal metadata schema

Real retrieval systems usually store more than raw text and a vector.

A practical metadata record often includes fields such as:

- document ID
- chunk ID
- source path or URL
- document title
- parent heading or section title
- document type
- language
- version or effective date
- creation or update time
- tenant or business unit
- access-control tags, ACL IDs, or visibility labels

Not every system needs all of these fields.
But the principle is important:

- metadata helps search return the right evidence
- metadata can also help ranking or reranking if the system uses it as an input
- metadata helps debugging and traceability later

### 11.2 Step 2: Embed the query

When a user sends a query, we convert it into a vector using the same embedding model, or at least a compatible one.

This is critical.

If document vectors and query vectors come from incompatible models, similarity scores may become meaningless.
Some systems intentionally use different query and document encoders, but they must be trained to produce compatible vectors in the same retrieval space.

### 11.3 Step 3: Apply preprocessing rules

Depending on the system, we may also:

- normalize the query vector
- apply metadata filters
- use the similarity metric chosen by the model and index design
- select index parameters

These choices affect retrieval behavior directly.

### 11.4 Step 4: Search the index

Now the query vector is used to search the vector index.

The system returns the top k candidate items.

These are not always the final answers.
They are often just the first candidate set.

### 11.5 Step 5: Return or refine

A simple system may return those top k items directly.

A more advanced system may then:

- rerank the candidates
- remove duplicates
- merge with keyword search
- apply business rules

This is the bridge to the next chapter.

Retrieval usually focuses on finding a strong candidate set quickly.
Ranking focuses on ordering that set more precisely.

### 11.6 Example pipeline

Consider a documentation search system.

Offline:
- split documents into chunks
- embed each chunk
- store vectors and metadata
- build an ANN index

Online:
- receive query: "how to rotate API keys"
- embed the query
- filter to current product version
- search the index
- return top 20 chunks
- optionally rerank the top 20

This is a standard modern retrieval pattern.

---

## 12. Choosing the Retrieval Unit

One design choice affects retrieval quality strongly:

**What exactly are we embedding and retrieving?**

Possible units include:

- document
- section
- paragraph
- chunk
- sentence

This choice matters because retrieval quality depends on granularity.

### 12.1 Larger units

If we embed entire documents, each vector covers more context.

This helps when the full document is the important unit.

But large units also mix many ideas together.

One vector may blur:

- main topic
- side topics
- details
- repeated boilerplate

### 12.2 Smaller units

If we embed smaller chunks, retrieval becomes more precise.

A query about "password expiration policy" may retrieve exactly the relevant paragraph rather than an entire handbook.

But smaller chunks can lose broader context.

A single sentence may be too short to stand alone.

### 12.3 Practical trade-off

This creates a familiar trade-off:

- large units preserve context but reduce precision
- small units improve precision but may lose context

There is no universal best choice.
It depends on the application.

This point will become even more important in later chapters on ranking and RAG.

### 12.4 Common retrieval-unit patterns

The abstract trade-off becomes easier to understand if we look at common patterns.

**Sentence retrieval**

Strengths:
- very precise
- useful when the answer is one short factual statement

Weaknesses:
- often loses surrounding context
- can separate a rule from its condition or exception

**Paragraph retrieval**

Strengths:
- often a strong practical baseline
- usually keeps one local idea together

Weaknesses:
- may still miss section-level context
- may be too small for procedures spread across several paragraphs

**Section retrieval**

Strengths:
- works well for manuals, policies, and structured documents
- preserves heading-plus-body meaning better

Weaknesses:
- may mix several subtopics
- can become too large for narrow questions

**Full-document retrieval**

Strengths:
- preserves the broadest context
- useful when the document itself is the important unit

Weaknesses:
- often too coarse for question answering
- weak for locating one specific fact inside a long file

This is why many organizational search systems do not retrieve only one unit type.
They often combine levels.

### 12.5 Parent-child retrieval

One useful pattern is **parent-child retrieval**.

The basic idea is:

- store smaller child chunks for precise matching
- keep a link to a larger parent unit such as the full section or source document

At retrieval time, the system may:

1. retrieve a small child chunk because it matches the query well
2. return or expand to the larger parent section for more context

This helps balance:

- precision from small units
- context preservation from larger units

Example:

- child chunk: one paragraph about password expiration
- parent unit: the full account security section

The child chunk helps search find the right place.
The parent unit helps the downstream system preserve the larger meaning.

### 12.6 Why structure preservation matters

Retrieval units should not be treated like flat text whenever the original document has meaningful structure.

Useful structural signals include:

- document title
- section heading
- subsection heading
- list structure
- table title
- code block boundaries
- nearby explanatory text

If these are stripped away during ingestion, a chunk may remain grammatically readable but semantically incomplete.

Example:

A chunk that says:

- "must be approved by finance within 30 days"

is much clearer if it keeps nearby structure such as:

- document title: "Travel Reimbursement Policy"
- section heading: "Manager approval requirements"

Without that structure, retrieval may still find the chunk, but ranking and downstream interpretation become harder.

More chunking patterns are collected in the chunking patterns appendix.

---

## 13. Retrieval Quality Is More Than Search Speed

A fast index is useful, but retrieval quality depends on more than the ANN algorithm.

At least four things shape the results:

- the embedding model
- the similarity metric
- the retrieval unit
- the index settings

Example:

If a system retrieves poor results, the problem might be:

- the embeddings do not capture the domain well
- the chunks are too large
- cosine should have been used instead of raw dot product
- the ANN index is too aggressive and misses good candidates

So debugging retrieval requires checking the whole pipeline, not just the database or index.

This is why retrieval engineering is a system problem.

---

## 14. Limitations of Embedding Retrieval

Embedding retrieval is powerful, but it has clear limits.

### 14.1 Similarity is not the same as correctness

A retrieved document can be semantically related and still not answer the query.

Example:

Query:
- "how do I cancel my subscription"

Retrieved item:
- "how billing works for yearly plans"

These may be close in topic, but the retrieved item may still be the wrong answer.

So high similarity does not guarantee task relevance.

### 14.2 Embeddings inherit model limitations

If the embedding model confuses concepts, retrieval will also confuse them.

Problems may come from:

- ambiguous language
- missing domain knowledge
- corpus bias
- weak handling of rare terms

The index does not remove these problems.
It only searches the space it is given.

### 14.3 ANN can miss true neighbors

Approximate search is fast because it does not examine everything.

That means it can miss the exact best item.

This is not a bug.
It is part of the design trade-off.

The important question is whether the quality loss is acceptable for the application.

### 14.4 Retrieval can be too coarse

If one vector represents too much text, important details may disappear.

A query may match a small but important sentence inside a long document, yet the full-document embedding may not rank that document highly enough.

This is a representation problem, not only a search problem.

### 14.5 Retrieval does not understand intent perfectly

Two queries may use similar language but require different behavior.

Example:

- "reset password"
- "password reset email not received"

These are related, but not identical.
A system may retrieve overlapping items while missing the specific user need.

So retrieval based on similarity is useful, but not a full replacement for task-aware ranking or reasoning.

### 14.6 Hybrid retrieval is often needed

Dense retrieval is strong for semantic matching, but it can miss exact identifiers, rare terms, code symbols, and fresh jargon.

That is why many practical systems combine:

- vector retrieval
- keyword or lexical retrieval

This is often called hybrid retrieval.

### 14.7 Operational issues remain

Real systems also face engineering limits such as:

- stale indexes after document updates
- slow reindexing
- memory costs
- filter interactions
- multi-tenant access control

These are not part of the embedding math, but they strongly affect production quality.

---

## 15. Practical Comparison with Earlier Chapters

This chapter connects directly to earlier ideas.

From Chapter 4:
- we learned how to compare vectors with cosine similarity and dot product

From Chapters 5 and 6:
- we learned how to create vector representations for larger text units

This chapter combines those ideas into a system:

- represent text as vectors
- compare vectors with a similarity metric
- search a large collection efficiently
- return the nearest candidates

So the main shift is this:

- earlier chapters focused on representation
- this chapter focuses on search over representations

That is the step from embeddings as objects to embeddings as infrastructure.

---

## 16. Summary

Retrieval with embeddings is the problem of finding the nearest stored vectors to a query vector. The core operation is nearest-neighbor search, usually based on cosine similarity or dot product. Cosine focuses on vector direction, while dot product mixes direction and magnitude; if vectors are normalized, they become equivalent for ranking. Brute-force search is exact and simple, but it scales poorly because every query must compare against every stored vector. Approximate nearest-neighbor methods solve this by using indexes that search only promising parts of the space, trading a small amount of accuracy for much better speed. Vector databases package these ideas into usable systems that store vectors, metadata, and indexes. In practice, retrieval is a pipeline: prepare items, embed them, index them, embed the query, search, and return a candidate set. The method is powerful, but its quality still depends on the embeddings, the metric, the indexing strategy, and the retrieval unit.

---

## 17. What Comes Next

This chapter explained how to retrieve a candidate set efficiently.

But retrieval alone is often not enough.

The top retrieved items may be:

- relevant but not in the best order
- close in topic but weak as final answers
- good candidates that need more precise comparison

The next chapter studies ranking and re-ranking.

We will see why many systems use a two-stage design:

- fast retrieval to gather candidates
- slower, more accurate ranking to order them well

That is the next step from finding similar items to building a high-quality search system.

---

## 18. Output of Chapter

Reader understands:

- how retrieval is framed as nearest-neighbor search
- why cosine similarity and dot product behave differently
- how brute-force search works and why it does not scale
- what ANN means and why approximation is useful
- what vector indexes and vector databases do conceptually
- how a practical retrieval pipeline is organized
- what limitations remain in embedding-based retrieval
