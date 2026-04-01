# Chapter 5: Sentence and Document Embeddings

---

## 1. Introduction: From Word Vectors to Text Vectors

In Chapters 3 and 4, we learned two core ideas:

- word embeddings can be learned from context
- once we have them, we can compare them geometrically using measures such as cosine similarity

That gives us a useful representation for individual words.

But many real NLP tasks do not ask about a single word.
They ask about larger units such as:

- a sentence
- a paragraph
- a query
- a product description
- a full document

Examples:

- Are these two sentences similar?
- Which document best matches this query?
- Does this paragraph discuss billing, security, or deployment?
- Which support ticket is closest to a known issue?

A word embedding alone is not enough for this.
We need a way to represent an entire piece of text as one vector.

This chapter explains how we move from word-level embeddings to sentence and document embeddings.

---

## 2. The Core Problem

A word embedding gives us:

- one vector for one word

But a sentence contains many words.

Example:

- "the server returned an error"
- "the server returned a response"

Both sentences contain many overlapping words.
They are similar, but not identical.
If we want to compare them directly, we need a single vector for each sentence.

So the practical problem is:

**How do we combine multiple word vectors into one text vector?**

This is the main step from word embeddings to sentence embeddings.

A document creates the same problem at a larger scale.
A document may contain:

- multiple topics
- repeated information
- irrelevant filler
- long-range dependencies

So the sentence case is the first useful building block, and the document case extends it.

---

## 3. Why This Is Harder Than Word Embeddings

At first, the problem sounds simple.
If a sentence is made of words, why not just combine the word vectors?

The difficulty is that sentence meaning depends on more than word presence.

Compare:

- "dog bites man"
- "man bites dog"

These sentences use the same words.
But they do not mean the same thing.

Compare:

- "the movie was good"
- "the movie was not good"

Again, most words overlap.
But the meaning changes sharply.

This shows an important difference from Chapter 4.

In Chapter 4, we compared vectors that were already given.
Here, we must first decide how to build the vector.
That construction step affects everything that comes later, including cosine similarity and nearest-neighbor search.

---

## 4. The Simplest Baseline: Averaging Word Embeddings

The most common first method is **averaging**.

Suppose a sentence contains word vectors:

- v1
- v2
- ...
- vn

Then the sentence vector is:

sentence_vector = (v1 + v2 + ... + vn) / n

This is just the component-wise average.

Example:

Sentence:
- "eat pizza tonight"

If the word vectors are:

- eat -> veat
- pizza -> vpizza
- tonight -> vtonight

then:

sentence_vector = (veat + vpizza + vtonight) / 3

This method is simple, fast, and surprisingly useful.

### 4.1 Why averaging is a reasonable first idea

Word embeddings already place similar words near each other.
If a sentence contains several related words, averaging can preserve a rough semantic signal.

Example:

- "machine learning model"
- "neural network system"

The individual words in each phrase may occupy related regions of the embedding space.
Their averages may also end up in nearby regions.

So averaging often works as a rough representation of overall topic or meaning.

### 4.2 Why averaging is popular

Averaging has several practical advantages:

- easy to implement
- no extra training required
- cheap to compute
- works well as a baseline
- useful when labeled data is limited

For programmers, this is important.
A strong baseline is often better than a complicated method used badly.

---

## 5. What Averaging Captures Well

Averaging works best when we mainly care about overall semantic content rather than exact structure.

It often performs reasonably on tasks such as:

- rough similarity search
- clustering short texts by topic
- basic retrieval
- simple classification pipelines

Example:

- "reset my password"
- "change account password"

Even if the wording differs, the average vectors may still be close because important words such as "reset", "change", "account", and "password" are semantically related.

This works especially well when:

- the text is short
- the important words are clear
- word order is not critical
- the task is coarse semantic matching

So averaging is not just a toy method.
It is a real engineering baseline.

---

## 6. The Main Limitations of Averaging

Averaging is useful, but it throws away important information.

### 6.1 It ignores word order

Average embeddings treat the sentence like a bag of vectors.

So:

- "dog bites man"
- "man bites dog"

can become very similar.

That is a serious limitation when syntax matters.

### 6.2 It weakens the effect of negation and modifiers

Consider:

- "good"
- "not good"

A simple average may not represent the effect of "not" strongly enough.

Similarly:

- "very useful"
- "slightly useful"

may end up too close if the model does not treat modifiers carefully.

### 6.3 It mixes all words equally

In plain averaging, every word contributes the same amount.

But not all words are equally informative.

Example:

- "the"
- "is"
- "of"

usually carry less semantic content than:

- "database"
- "refund"
- "encryption"

Equal treatment is often a poor assumption.

### 6.4 It cannot resolve word meaning well

From earlier chapters, standard word embeddings usually assign one vector per word type.

So the word:

- "bank"

has one vector, even though it may mean:

- financial institution
- river edge

If we average static word vectors, that ambiguity remains.
The sentence vector inherits the problem.

### 6.5 It struggles with long text

A long document may discuss many subtopics.

If we average everything into one vector, we may blur:

- main idea
- secondary topics
- important details
- rare but critical terms

The longer the text, the greater this risk.

---

## 7. Weighted Averaging

A natural improvement is **weighted averaging**.

Instead of giving every word the same importance, we assign each word a weight.

If the weights are:

- a1
- a2
- ...
- an

then:

sentence_vector = (a1*v1 + a2*v2 + ... + an*vn) / (a1 + a2 + ... + an)

This is still simple, but it is more flexible.

### 7.1 Why weighting helps

The idea is straightforward:

- important words should contribute more
- common uninformative words should contribute less

Example:

Sentence:
- "how do I reset my account password"

We may want larger weight for:

- reset
- account
- password

and smaller weight for:

- how
- do
- I
- my

That often produces a vector that better reflects the sentence purpose.

### 7.2 Common weighting ideas

Practical weighting schemes often use signals such as:

- term frequency-inverse document frequency (TF-IDF)
- stopword downweighting
- position-based heuristics in some systems

The exact method matters less than the principle:

**not every token should count equally**

### 7.3 What weighted averaging fixes

Weighted averaging can improve:

- topic matching
- keyword-sensitive search
- document classification
- robustness to filler words

Compared with plain averaging, it often produces cleaner sentence or document vectors.

### 7.4 What weighted averaging does not fix

Weighting still does not solve the main structural issues.

It still mostly ignores:

- word order
- syntax
- compositional meaning
- long-range dependencies

So weighted averaging is a better baseline, not a full solution.

---

## 8. Learned Sentence Embeddings

Instead of building sentence vectors by hand from word vectors, we can train a model to produce them directly.

This gives us **learned sentence embeddings**.

The basic idea is:

- process a full sentence
- produce one vector for the sentence
- train the model so useful sentences end up near each other

This is a major shift.

With averaging, the sentence vector is a fixed formula over word vectors.
With learned sentence embeddings, the model can use training data to decide what matters.
In many practical systems, the model first builds contextual token representations and then pools them into one sentence vector.

### 8.1 Training objective

A learned sentence embedding model is usually trained so that:

- similar sentences get similar vectors
- dissimilar sentences get different vectors

What counts as "similar" depends on the task or dataset.

Examples:

- paraphrases should be close
- matching query-document pairs should be close
- sentences with different meanings should be farther apart

### 8.2 Why this helps

A learned model can capture patterns that averaging cannot.

It can learn that:

- word order matters
- negation matters
- context matters
- some words should dominate others
- sentence meaning is not just the sum of word meanings

This often produces better embeddings, especially for semantic search and retrieval.

### 8.3 Sentence-level training vs word-level training

This is a useful comparison with Chapter 3.

Word2Vec learns a word vector by predicting nearby words.

A sentence embedding model often learns a sentence vector by optimizing sentence-level similarity or matching.

So the training target changes:

- word embeddings -> local word context
- sentence embeddings -> whole-text meaning or usefulness for a task

That is one reason sentence embeddings often work better than averaged word vectors for sentence-level problems.

---

## 9. Why Context Matters More at the Sentence Level

At the word level, context helps define meaning.
At the sentence level, context becomes even more important.

Consider the word:

- "bank"

Sentence 1:
- "I deposited money at the bank"

Sentence 2:
- "we sat by the bank of the river"

A sentence embedding should place these sentences in different semantic regions.

Averaging static word embeddings may only partly succeed.
A learned context-sensitive model can do better because it interprets "bank" using surrounding words.
In such models, the representation of a token can change from one sentence to another.

This is the key idea:

**sentence meaning depends on interactions between words, not just the words individually**

Compare:

- "apple released a new laptop"
- "I ate an apple after lunch"

The token "apple" appears in both.
But the sentence-level meanings are different because context changes the interpretation.

This is also where Chapter 4 reaches a limit.
Chapter 4 showed how to compare vectors geometrically.
But geometry alone does not create context sensitivity.
The representation itself must encode the context.

---

## 10. Short Text vs Long Text

Sentence and document embeddings behave differently depending on text length.

### 10.1 Short text

Short texts often work well with simple methods, especially when the few words are already informative and unambiguous.

Examples:

- search queries
- short support requests
- titles
- single-sentence summaries

Why?

Because short texts usually contain:

- fewer competing topics
- less irrelevant material
- a clearer central meaning

In these cases, averaging or weighted averaging can be surprisingly effective.

Example:

- "refund not received"
- "missing refund payment"

A simple embedding method may already capture useful similarity.

### 10.2 Long text

Long text is harder.

Examples:

- articles
- reports
- product manuals
- multi-page documents

Long documents often contain:

- several topics
- topic shifts
- repeated background information
- local details that matter a lot

If we compress everything into one vector, we may lose important distinctions.

Example:

A long troubleshooting document may mention:

- installation
- networking
- billing
- security
- logging

One average vector may blur all of that together.

### 10.3 Practical consequence

For long text, a single embedding is often too coarse.

Common practical strategies include:

- embedding each paragraph separately
- embedding each chunk separately
- embedding each sentence and combining later
- retrieving at chunk level instead of whole-document level

This point becomes important in retrieval systems.
The trade-off is that smaller chunks improve retrieval granularity but can lose cross-chunk context.
Many systems use overlapping chunks to reduce that loss.

---

### 10.4 Document structure is a signal, not just formatting

When we move from sentences to documents, structure becomes part of meaning.

A document is not only a long sequence of words.
It often contains:

- a title
- headings and subheadings
- lists
- tables
- captions
- code blocks
- section boundaries

These are often more than visual formatting choices.
They can signal how the information is organized.

Example:

- a heading may define the topic of the next five paragraphs
- a table title may explain what the rows mean
- a subsection may contain an exception to the main rule

If we ignore this structure and compress everything into one flat vector, we may lose part of the document's real meaning.

### 10.5 Why this matters for document embeddings

Suppose a policy document contains these sections:

- Eligibility
- Approval Process
- Exceptions
- Appeals

If we produce one single document vector, those distinct roles may be blurred together.

But if we preserve structure, we can represent the document at several useful levels:

- document-level meaning
- section-level meaning
- paragraph-level meaning

This is often much more useful for retrieval systems.

So a practical lesson is:

**For long organizational text, the question is not only how to embed the text. The question is also how to preserve and use its structure.**

### 10.6 Better document representation often means multiple representations

For long documents, one vector is often too coarse.

Instead, systems often store:

- one vector for the full document
- additional vectors for sections
- sometimes vectors for paragraphs or chunks

This creates a multi-level representation.

That helps because different tasks need different granularity.

Examples:

- document-level vectors help broad topical search
- section-level vectors help find the right policy area
- paragraph-level vectors help find the exact supporting evidence

This idea becomes important in later chapters on retrieval and RAG.

---

## 11. Trade-offs Between Simple and Learned Methods

There is no single best method for every situation.
The right choice depends on cost, data, and task requirements.

### 11.1 Averaging embeddings

Strengths:

- simplest approach
- no training needed
- fast at inference
- easy to debug
- good baseline

Weaknesses:

- ignores structure
- weak handling of context
- poor for subtle semantic differences
- degrades on long text

### 11.2 Weighted averaging

Strengths:

- still simple
- often better than plain averaging
- reduces effect of uninformative words
- works well for keyword-heavy tasks

Weaknesses:

- still mostly bag-of-words
- weights can be heuristic
- still limited for syntax and composition

### 11.3 Learned sentence embeddings

Strengths:

- better semantic matching
- can encode context
- usually better for retrieval and first-stage semantic matching than averaged word vectors
- handles paraphrases more effectively

Weaknesses:

- requires more computation
- often requires training data or pretrained models
- can be domain-sensitive
- harder to interpret

So the trade-off is usually:

- simple methods -> cheap, robust baselines
- learned methods -> higher quality, higher complexity

---

## 12. Limitations of Sentence and Document Embeddings

Even strong sentence embeddings have important limits.
High embedding similarity reflects relatedness inside the learned representation space, not logical entailment, truth, or exact task relevance.

### 12.1 One vector can be too compressed

A sentence or document may contain multiple ideas.
A single vector forces all of them into one representation.

That compression is useful, but it is lossy.

### 12.2 Similarity is task-dependent

Two texts can be similar in different ways:

- same topic
- same intent
- same sentiment
- same answer
- same wording

A single embedding model may capture some of these better than others.

So "similarity" is never completely universal.

### 12.3 Domain matters

An embedding trained on general web text may not work well for:

- legal documents
- medical notes
- source code
- financial reports

As in previous chapters, the training data shapes the space.

### 12.4 Bias and corpus effects remain

Sentence embeddings inherit the same general risks as word embeddings:

- social bias
- domain imbalance
- historical bias
- poor out-of-domain behavior

The representation is learned from data, not from objective truth.

### 12.5 Better embeddings do not guarantee reasoning

A good sentence embedding can help retrieve relevant text.
It does not guarantee full understanding, logical consistency, or factual correctness.

This distinction matters in real systems.

---

## 13. Practical Comparison with Chapter 4

Chapter 4 focused on comparing word vectors in space.

That still matters here.

Once we build sentence or document vectors, we usually compare them with the same kinds of tools:

- cosine similarity
- nearest-neighbor search
- clustering
- ranking

So the geometry from Chapter 4 still applies.

The new challenge is different:

- Chapter 4: how do we compare vectors?
- this chapter: how do we construct a useful vector for larger text?

This is why sentence embeddings are a natural continuation of word embeddings.
We keep the same vector-space idea, but we change the unit of representation.

---

## 14. Summary

Word embeddings give us vectors for individual words, but many NLP tasks need vectors for sentences, paragraphs, queries, and documents. The simplest way to build these is to average word embeddings, which is fast and often useful for short text and rough semantic matching. Weighted averaging improves this by giving more importance to informative words and less to common filler words. However, both methods largely ignore word order, syntax, negation, and richer context. Learned sentence embeddings address these problems by training models to produce vectors directly for whole texts, usually giving better semantic behavior. Short texts are often handled reasonably well by simple methods, while long documents are much harder because one vector can blur multiple topics. In practice, sentence and document embeddings are powerful but imperfect compressed representations, and their usefulness depends on the method, the training data, and the task.

---

## 15. What Comes Next

This chapter introduced the need for context-sensitive text representations.

Simple averaging methods treat a sentence mostly as a collection of words.
But modern systems usually go further:
they build embeddings using models that understand how words interact in context.

In the next chapter, we will study:

- transformer-based embeddings
- contextual representations
- why the same word can receive different vectors in different sentences
- how modern embedding models improve on static and averaged representations

---

## 16. Output of Chapter

Reader understands:

- why word embeddings are not enough for sentence and document tasks
- how averaging and weighted averaging build text vectors
- why simple averaging has important limitations
- how learned sentence embeddings improve context handling
- why short and long texts behave differently
- what trade-offs and limitations remain
