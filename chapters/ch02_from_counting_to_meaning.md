# Chapter 2: From Counting to Meaning - Why We Need Embeddings

---

## 1. Introduction

In the previous chapter, we built language models using **n-grams**.
These models estimate probabilities by counting how often word sequences appear.

This approach works, but it has serious limitations.

This chapter answers a critical question:

**Why is counting not enough?**

And introduces the key idea that replaces it:

**Words should be represented as vectors (embeddings).**

That shift matters not only for general NLP.
It is the foundation of later systems that store and search large collections of organizational knowledge.

---

## 2. Where n-gram Models Break

n-gram models rely entirely on observed data.

In unsmoothed count-based maximum-likelihood models, they assume:
- if something appears often -> it is likely
- if something never appears -> it is impossible

This leads to multiple problems.

Chapter 1 already introduced these limitations.
Here we revisit them briefly because they motivate a new representation of words.

---

### 2.1 Data Sparsity

Language is extremely diverse.

Even large datasets cannot cover all possible sentences.

Example:

Training data:
- "I want to eat pizza"
- "I want to eat pasta"

Test sentence:
- "I want to eat sushi"

The sequence:
- (eat -> sushi)

may never appear.

So:

P(sushi | eat) = 0

This makes the entire sentence probability:

P(I want to eat sushi) = 0

This is clearly incorrect.

---

### 2.2 No Generalization

n-gram models treat words as completely independent symbols.

They do not understand similarity.

Example:

- "pizza" and "pasta" are similar foods
- but the model does not know that

So:

- "eat pizza" -> high probability
- "eat pasta" -> medium probability
- "eat sushi" -> zero probability

Even though all three are valid.

There is no mechanism for sharing information between similar words.

---

### 2.3 Fixed Context Size

n-gram models only look at a fixed number of previous words.

Example (trigram):

P(w_i | w_{i-2}, w_{i-1})

This means:
- only the last two words are considered
- everything earlier is ignored

Example sentence:

"The book that I bought yesterday is interesting"

To predict "is", the important word is "book".

But it is too far back.

The model cannot use it.

---

### 2.4 Explosion of Possible Combinations

As we increase n:

- number of possible n-grams grows rapidly
- the number of possible n-grams grows exponentially with n for a fixed vocabulary, so data requirements grow very rapidly

This makes large n impractical.

---

## 3. The Core Problem

All these issues come from one assumption:

**Words are treated as discrete symbols with no internal meaning.**

The model only sees:

- "pizza"
- "pasta"
- "sushi"

as completely unrelated labels.

---

## 4. A New Direction: Represent Words as Numbers

To fix this, we change the representation.

Instead of treating words as symbols, we represent them as vectors.

Example:

pizza -> [0.2, -0.1, 0.7, 0.3]
pasta -> [0.25, -0.05, 0.65, 0.35]
car   -> [-0.4, 0.9, -0.2, 0.1]

Now:

- similar words have similar vectors
- different words have different vectors

This allows the model to generalize.

---

## 5. First Attempt: One-Hot Encoding

Before embeddings, the simplest vector representation is **one-hot encoding**.

---

### 5.1 How It Works

Assume vocabulary:

["pizza", "pasta", "sushi", "car"]

Each word is a vector of length 4.

pizza -> [1, 0, 0, 0]
pasta -> [0, 1, 0, 0]
sushi -> [0, 0, 1, 0]
car   -> [0, 0, 0, 1]

---

### 5.2 Properties

- exactly one position = 1
- all others = 0
- vectors are sparse
- size = vocabulary size

---

### 5.3 Problem with One-Hot Encoding

All words are equally distant.

Distance example:

distance(pizza, pasta) = distance(pizza, car)

This means:
- "pizza" is as different from "pasta" as it is from "car"

This is incorrect.

So one-hot encoding does not solve the problem.

---

## 6. Key Idea: Learn Representations

Instead of assigning vectors manually, we **learn them from data**.

Goal:

> Words that appear in similar contexts should have similar representations.

Example:

- "eat pizza"
- "eat pasta"
- "eat sushi"

The model should learn:

pizza ~ pasta ~ sushi

---

## 7. What Is an Embedding?

An **embedding** is:

> A dense vector representation of a word learned from data.

Example:

pizza -> [0.21, -0.08, 0.73, 0.31]
pasta -> [0.25, -0.05, 0.69, 0.28]

These vectors are:

- typically much lower-dimensional than one-hot
- dense (few or no zeros)
- useful because they capture distributional patterns and similarity structure from data

---

## 8. Why Embeddings Solve n-gram Problems

---

### 8.1 Handle Unseen Combinations

Even if "eat sushi" was never seen:

- if "sushi" appears in similar contexts elsewhere, its vector may be close to pizza and pasta
- that can help the model assign a more reasonable score or probability

---

### 8.2 Generalization

Knowledge is shared across similar words.

Learning:

- "eat pizza"

can help generalization to:

- "eat pasta"
- "eat sushi"

---

### 8.3 Compact Representation

Instead of storing separate counts for huge numbers of n-grams, embedding-based models learn shared dense parameters such as embedding tables and model weights.

---

### 8.4 Flexible Context Modeling

Embeddings allow models to:

- share information across related words
- serve as inputs to more flexible models later in the book

---

## 9. Transition to Neural Language Models

To use embeddings, we need a new type of model.

Instead of only counting exact sequences:

- we train models that learn from prediction tasks

Input:
- words or nearby context

Output:
- a prediction target such as a nearby word or the next word

Internally:
- words -> embeddings
- embeddings -> processed by model
- output -> probabilities

---

## 10. Key Concept Shift

n-gram model:
- counts occurrences
- relies on exact matches

embedding-based model:
- learns patterns
- generalizes across similar words

---

## 11. Summary

n-gram models fail because they treat words as isolated symbols and rely entirely on observed counts. This leads to data sparsity, lack of generalization, and limited context usage. By representing words as vectors, embeddings allow models to capture useful distributional structure, generalize to unseen combinations, and move beyond fixed counting methods. This shift enables prediction-based neural methods for learning better representations.

---

## 12. What Comes Next

Now that we understand why embeddings are needed, the next step is:

**How are embeddings actually learned?**

In the next chapter, we will study:

- Word2Vec
- Skip-gram and CBOW models
- how training works
- how embeddings capture meaning

---

## 13. Output of Chapter

Reader understands:

- why embeddings are necessary
- the intuition behind vector representations
