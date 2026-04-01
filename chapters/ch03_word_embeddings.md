# Chapter 3: Learning Word Embeddings (Word2Vec)

---

## 1. Introduction: From Representation to Learning

In the previous chapter, we introduced the idea of representing words as vectors.
That solved an important conceptual problem: words should not be treated as unrelated symbols.

But that leaves a practical question:

**Where do these vectors come from?**

We could assign them by hand, but that does not scale and it does not capture real language usage.
Instead, we want to **learn** vector representations from data.

This chapter explains the most important early method for doing that: **Word2Vec**.

Even though later retrieval systems usually use stronger embedding models, Word2Vec teaches the central engineering idea: useful vector representations can be learned from data and later used for search, ranking, and knowledge organization.

---

## 2. The Problem Setup: Predict Context

The central idea is simple:

**A word representation is useful if it helps predict nearby words.**

This idea comes from a common pattern in language:

- words that occur in similar contexts often have related usage patterns

Examples:

- "eat pizza"
- "eat pasta"
- "eat sushi"

If different words appear in similar contexts, the model should often push their vector representations closer together.

So the training task is not:

- "memorize a dictionary definition"

The training task is:

- "use one word to predict nearby words"
- or "use nearby words to predict one word"

That is the foundation of Word2Vec.

---

## 3. Context Window

Before defining the model, we need one more term: **context window**.

Suppose the sentence is:

"the cat sat on the mat"

If the center word is "sat" and the window size is 2, the nearby context words are:

- "the"
- "cat"
- "on"
- "the"

In other words, the context window tells us how many words on the left and right of the center word we treat as relevant context.
The center word itself is not part of its own context.

This matters because Word2Vec learns from these local neighborhoods.

Small window:
- focuses more on local syntax

Larger window:
- captures broader topical similarity

---

## 4. Two Training Views

Word2Vec is usually presented in two forms:

- CBOW
- Skip-gram

They use the same basic idea but reverse the prediction direction.

---

### 4.1 CBOW

CBOW stands for **Continuous Bag of Words**.

Its job is:

- use the surrounding context words
- predict the center word

Example:

Sentence:
"the cat sat on the mat"

If the center word is "sat", CBOW uses nearby words such as:

- "the"
- "cat"
- "on"
- "the"

to predict:

- "sat"

Why it is called "bag of words":

- in the simplest form, the model combines the context words without modeling detailed word order inside the window

CBOW is often efficient because one prediction uses several context words at once.

---

### 4.2 Skip-gram

Skip-gram does the opposite.

Its job is:

- use the center word
- predict the surrounding context words

Using the same example:

Center word:
- "sat"

Targets:
- "the"
- "cat"
- "on"
- "the"

So one center word produces several training pairs.

Skip-gram is often especially useful when we want strong word representations, including for less frequent words.

---

## 5. Comparison with the Previous Chapter

In Chapter 2, we said embeddings help because they allow generalization.

Now we can be more specific.

n-gram model:
- counts exact word sequences
- depends on direct observations
- cannot easily share information across similar words

Word2Vec:
- trains vector representations
- learns from many local prediction tasks
- shares information through model parameters and vector similarity

This is the key shift:

- from counting exact matches
- to learning representations that support prediction

---

## 6. Training Objective (Intuition First)

The model starts with random vectors.

At the beginning:
- "pizza"
- "pasta"
- "database"

all have arbitrary representations.

Then the model repeatedly sees training examples and adjusts vectors so that correct predictions become more likely.

For Skip-gram, an example training pair might be:

- input word: "eat"
- target context word: "pizza"

The model should assign high score to:

- (eat, pizza)

and lower scores to unrelated pairs such as:

- (eat, database)

After many updates:

- words with similar contexts move toward similar vector representations

The objective is not:

- "give each word a human-readable meaning"

The objective is:

- "adjust vectors so context prediction works well"

More explicitly:

- Skip-gram learns to make observed context words likely given a center word
- CBOW learns to make the center word likely given nearby context words

Meaning emerges from that training process.

---

## 7. A Simple Example Walkthrough

Consider this tiny corpus:

- "I drink coffee"
- "I drink tea"
- "I like coffee"
- "I like tea"

Suppose we use Skip-gram with window size 1.

From the sentence "I drink coffee", we generate pairs such as:

- (drink, I)
- (drink, coffee)

From "I drink tea":

- (drink, I)
- (drink, tea)

From "I like coffee":

- (like, I)
- (like, coffee)

Now notice a pattern:

- "coffee" appears near "drink" and "like"
- "tea" also appears near "drink" and "like"

Because their contexts overlap, the model has a reason to make the vector representation of "coffee" similar to the vector representation of "tea".

This is the main mechanism.

The model never needs a hand-written rule saying:

- coffee is similar to tea

It can infer that from repeated context prediction.

---

## 8. What Happens Inside the Model

At a high level, Word2Vec does three things:

1. looks up a vector representation for the input word
2. uses that representation to score candidate output words
3. updates parameters so correct context words score higher

In the original formulation, the model has two sets of learned vectors:

- input vectors
- output vectors

During training, both are adjusted.

After training, we usually keep one set, or combine them, and call the result the word embedding table.

You do not need all implementation details yet.
What matters is the core engineering idea:

- a word embedding is a learned parameter
- training updates it because it helps predict context

---

## 9. Why Softmax Becomes a Problem

To predict a word, the model conceptually compares the correct target against the whole vocabulary.

If the vocabulary has:

- 10,000 words

that is manageable.

If it has:

- 100,000 words
- 1,000,000 words

the cost becomes much larger.

Why?

Because for each training example, the full prediction step tries to produce a probability distribution over all possible words.

That means:

- many scores
- many exponentials and normalizations
- repeated work for every example

This full-vocabulary computation is the **full softmax computational bottleneck** in Word2Vec training.

The issue is not that softmax is mathematically wrong.
The issue is that computing and normalizing scores over the whole vocabulary can be expensive.

---

## 10. Negative Sampling

To reduce that cost, Word2Vec often uses **negative sampling**.

---

### 10.1 Why It Is Needed

We usually do not need to compare one training pair against every word in the vocabulary.

For many practical cases, it is enough to say:

- this observed pair should score high
- a small set of randomly chosen incorrect pairs should score low

That is much cheaper.

---

### 10.2 The Core Intuition

Suppose the observed pair is:

- (eat, pizza)

We treat this as a **positive example**.

Then we sample a few incorrect target words, for example:

- (eat, engine)
- (eat, democracy)
- (eat, keyboard)

These are **negative examples**.

Now the model learns:

- raise the score of the positive pair
- lower the scores of the negative pairs

This avoids computing scores for every vocabulary item.

Negative sampling is therefore a cheaper surrogate training objective that makes training much more efficient.

It is related in spirit to full softmax training, but it is not exactly the same mathematical objective.
It does not mean the model learns perfect truth about language.
It means the model learns useful vector representations from a tractable training procedure.

---

## 11. What the Model Actually Learns

This point is important.

Word2Vec does **not** learn meaning in a human, dictionary-style sense.

It learns patterns such as:

- which words appear in similar local contexts
- which words tend to substitute for each other in nearby positions
- which words are associated with similar topics or functions

So when people say:

- embeddings capture meaning

the careful version is:

- embeddings capture distributional regularities in language, and those regularities often reflect useful semantic and syntactic structure

That is why learned embeddings can support tasks like:

- similarity search
- classification
- retrieval
- ranking

---

## 12. Properties of Learned Embeddings

After training, useful patterns often appear.

### 12.1 Similar Words Become Nearby

Words with overlapping contexts often move closer in vector space.

Examples that may become similar:

- coffee and tea
- dog and cat
- Java and Python

The exact result depends on the corpus.
Nearby words may reflect similar meaning, similar topic, or similar syntactic role.

---

### 12.2 Frequency Matters

Very common words appear in many contexts.

Examples:

- "the"
- "is"
- "of"

These words can dominate training unless the method handles them carefully.

That is one reason practical Word2Vec implementations often use additional tricks such as subsampling frequent words.

---

### 12.3 Corpus Choice Matters

Embeddings learned from medical documents will reflect different relationships than embeddings learned from programming forums.

So embeddings are not universal truth.

They are shaped by:

- training data
- objective
- preprocessing choices
- vocabulary choices

---

## 13. Where Word2Vec Helps

Word2Vec is useful because it gives us:

- dense vector representations
- generalization across related words
- a compact alternative to raw count tables

This makes it a major step forward from n-gram counting methods.

It also introduced a reusable engineering pattern:

- train representations through a prediction task

That idea matters later when we build systems that organize and retrieve large knowledge collections using learned vector representations.

That pattern shows up again in later neural NLP systems.

---

## 14. Limitations of Word Embedding Models

Word2Vec is important, but it is not enough for modern systems by itself.

### 14.1 One Vector per Word

In standard Word2Vec, each word has one learned vector representation.

That causes problems for ambiguous words.

Example:

- "bank" in "river bank"
- "bank" in "bank account"

These meanings are different, but the model stores one vector.

---

### 14.2 Local Context Only

Word2Vec usually learns from relatively small context windows.

That is enough for many useful patterns, but it does not capture full sentence meaning or long-range structure.

---

### 14.3 No Direct Sentence Representation

Word2Vec gives vector representations for individual words.

If we want a vector representation for:

- a sentence
- a paragraph
- a document

we need another method.

---

### 14.4 Training Objective Is Indirect

The model is trained to predict nearby words.

That is useful, but it is not exactly the same as optimizing for retrieval quality, ranking quality, or downstream task accuracy.

So embeddings learned this way are general-purpose, not task-perfect.

---

## 15. Summary

Word2Vec learns embeddings by solving a prediction problem over local context. In CBOW, the model uses nearby words to predict a center word. In Skip-gram, it uses a center word to predict nearby words. Training starts from random vectors and updates them so observed context relationships score higher. Because words with similar contexts receive similar updates, their vector representations often become similar. Negative sampling makes this training practical by using a cheaper surrogate objective based on observed pairs and sampled negative pairs.

---

## 16. What Comes Next

Now that we know how embeddings are learned, the next step is to understand how to compare them.

In the next chapter, we will study:

- vector space intuition
- dot product and cosine similarity
- nearest neighbors
- what similarity means in practice

---

## 17. Output of Chapter

Reader understands:
- how embeddings are trained
- what training is optimizing
