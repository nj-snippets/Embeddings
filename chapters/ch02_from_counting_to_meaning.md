# Chapter 2: From Counting to Meaning - Why We Need Embeddings

**1. Introduction** In the previous chapter, we built language models using **n-grams**. Those models estimate probabilities by counting how often word sequences appear. We also saw their main weakness: valid sentences can fail simply because an exact word sequence was rare or unseen. Smoothing helps with that problem, but only partially.

Suppose a model has seen:

- "eat pizza"
- "eat pasta"

but has not seen:

- "eat sushi"

We do not want the model to behave as if "sushi" were just another arbitrary unseen token. We want it to have some way to reflect that pizza, pasta, and sushi are related kinds of words. That points to a deeper issue. The problem is not only missing counts. The problem is also how words are represented.

This chapter answers the next natural question:

**What kind of representation lets us move beyond pure counting?**

The key idea is:

**Words should be represented as vectors (embeddings).**

That shift matters not only for general NLP. It is the foundation of later systems that store and search large collections of organizational knowledge.

**2. The Real Limitation of Counting** n-gram models store knowledge as counts over exact symbols and exact sequences. That means most knowledge stays trapped inside the exact words and exact combinations seen in training.

If the model learns something about:

- "pizza"

that does not automatically help it with:

- "pasta"
- "sushi"

If it learns that:

- "eat pizza"

is common, that does not automatically help it reason about:

- "eat pasta"
- "eat sushi"

Smoothing avoids some zero probabilities, but it does not create meaningful relationships between words. It only adjusts counts. So the deeper issue is this:

**Words are treated as isolated IDs rather than as objects with internal structure.**

**3. First Attempt: Turn Words into Numbers** Once we realize isolated symbols are the problem, a natural next step is to represent words numerically. After all, machine learning systems work with numbers, not raw text labels.

The simplest such representation is **one-hot encoding**.

**3.1 How One-Hot Encoding Works** Assume the vocabulary is:

- pizza
- pasta
- sushi
- car

Each word gets a vector of length 4:

pizza -> [1, 0, 0, 0]

pasta -> [0, 1, 0, 0]

sushi -> [0, 0, 1, 0]

car   -> [0, 0, 0, 1]

This has one immediate advantage: every word is now represented as numbers.

**3.2 Why One-Hot Is Still Not Enough** One-hot encoding changes the format, but it does not solve the conceptual problem. Each word still gets its own separate slot, with no built-in relationship to any other word.

So in this representation:

- "pizza" and "pasta" are just as separate as "pizza" and "car"

That is a poor fit for language. Pizza and pasta are related in a way that pizza and car are not, but one-hot encoding cannot express that. It tells us which word we have, but nothing about how that word relates to others.

So simply turning words into numbers is not enough. We need a representation that does more than identify the token.

**4. What a Better Representation Should Do** A better representation should let a model capture some useful structure about a word, not just its identity.

At minimum, we want three things:

- different words should still be distinguishable
- related words should not be forced to behave as completely unrelated symbols
- later models should be able to generalize beyond exact word matches

One useful intuition is:

> Words that appear in similar contexts should have similar representations.

For example:

- "eat pizza"
- "eat pasta"
- "eat sushi"

These expressions are not identical, but the final words often play related roles in language. A useful representation should make it possible to reflect that relationship.

**5. Embeddings** An **embedding** is a dense vector representation of a word.

Example:

pizza -> [0.21, -0.08, 0.73, 0.31]

pasta -> [0.25, -0.05, 0.69, 0.28]

Unlike a one-hot vector, an embedding is not just a position marker. It is a compact representation that can, in principle, carry useful structure about the word.

In practice, embeddings are usually:

- much lower-dimensional than one-hot vectors
- dense rather than mostly zero
- expressive enough to support relationships that one-hot encoding cannot express

At this stage, the important idea is conceptual, not procedural. We are not yet asking how these vectors are learned or how they are compared. We are only identifying the kind of representation we need.

**6. Why Embeddings Change the Situation** Once words have richer internal representations, the model is no longer forced to treat every word as a bare symbol ID.

This changes the situation in several ways.

**6.1 Unseen Combinations Are No Longer Just Missing Table Entries** If a word carries more information than its identity alone, a later model has more to work with than an exact count table. That does not magically solve the problem by itself, but it opens the door to treating unseen phrases more intelligently than a pure count-based model can.

**6.2 Information Need Not Stay Trapped in Exact Matches** With isolated symbols, what the model knows about one word stays trapped inside that exact symbol. With richer representations, later models can potentially use what they learn about one kind of word to help with related words.

**6.3 The Representation Becomes More Compact and Reusable** Count-based methods depend heavily on storing many separate statistics for many separate combinations. Embeddings point toward a different idea: use a smaller shared representation of words instead of relying only on large tables of exact counts.

**7. The Conceptual Shift** The difference can be summarized this way.

An n-gram model:

- treats words as isolated symbols
- depends on exact observed sequences

An embedding-based approach:

- gives words richer internal representations
- makes it possible for later models to generalize beyond exact matches

This is the key conceptual shift from counting to representation.

**8. Transition to the Next Chapter** Chapter 2 does not yet explain how embeddings are produced. It only establishes why a new representation is necessary.

That leads directly to the next question:

**Where do these vectors come from?**

In the next chapter, we will study:

- Word2Vec
- Skip-gram and CBOW
- how embeddings are learned from data

**9. Summary** Chapter 1 showed that pure counting methods have serious limits. Chapter 2 identifies the deeper reason: words are represented as isolated symbols. One-hot encoding shows that merely converting words into numbers is not enough, because it still keeps words separate. Embeddings introduce a richer kind of representation: dense vectors that can carry more structure than a discrete ID. That is why embeddings are the next step beyond n-grams.

**10. Output of Chapter** Reader understands:

- why count-based models need a better word representation
- why one-hot encoding is insufficient
- why embeddings are the next conceptual step
