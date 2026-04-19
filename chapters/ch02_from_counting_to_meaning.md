# Chapter 2: From Counting to Meaning - Why We Need Embeddings

**1. Introduction** In the previous chapter, we built language models using **n-grams**. These models estimate probabilities by counting how often word sequences appear. This approach works, but it has serious limitations. Chapter 1 already showed those limitations in detail. This chapter answers a different question: **What kind of representation lets us move beyond pure counting?** The key idea is: **Words should be represented as vectors (embeddings).** That shift matters not only for general NLP. It is the foundation of later systems that store and search large collections of organizational knowledge.

**2. The Core Problem** n-gram models treat words as discrete symbols with no internal meaning. To the model, "pizza", "pasta", and "sushi" are just different labels. There is no built-in notion that these words are related, similar, or interchangeable in some contexts. If the model learns that "eat pizza" is common, that knowledge does not automatically transfer to "eat pasta" or "eat sushi". Each word is treated separately, so information cannot be shared across similar words.

**3. A New Direction: Represent Words as Numbers** To fix this, we change the representation. Instead of treating words as symbols, we represent them as vectors. A vector is a list of numbers. For now, the important point is not geometry or training. The important point is that a word can carry internal structure instead of being only a label. Example:

pizza -> [0.2, -0.1, 0.7, 0.3]

pasta -> [0.25, -0.05, 0.65, 0.35]

car   -> [-0.4, 0.9, -0.2, 0.1]

Now:

- related words can receive related representations
- different kinds of words need not all be represented in the same way

The important point is not the specific numbers themselves. The point is that the representation now has room to encode more than identity alone. A later model is no longer forced to treat every word as a completely unrelated token. This creates the possibility of generalization.

**4. First Attempt: One-Hot Encoding** Before embeddings, the simplest vector representation is **one-hot encoding**.

**4.1 How It Works** Assume vocabulary: ["pizza", "pasta", "sushi", "car"] Each word is a vector of length 4.

pizza -> [1, 0, 0, 0]

pasta -> [0, 1, 0, 0]

sushi -> [0, 0, 1, 0]

car   -> [0, 0, 0, 1]

**4.2 Properties**

- exactly one position = 1
- all others = 0
- vectors are sparse
- size = vocabulary size

**4.3 Problem with One-Hot Encoding** In a one-hot representation, each word gets its own separate position and shares no numerical structure with other words. This means:

- "pizza" and "pasta" are represented as just as separate as "pizza" and "car"

This is a poor fit for language. The representation gives the model no way to express that some words are more related than others. So one-hot encoding does not solve the problem.

**5. What We Want From a Better Representation** A better representation should let a model reflect similarities in how words are used, instead of treating every word as an isolated symbol. One useful intuition is:

> Words that appear in similar contexts should have similar representations.

Example:

- "eat pizza"
- "eat pasta"
- "eat sushi"

These words are not identical, but they often play related roles in language. A useful representation should make it possible to reflect that relationship.

**6. What Is an Embedding?** An **embedding** is:

> A dense vector representation of a word.

Example:

pizza -> [0.21, -0.08, 0.73, 0.31]

pasta -> [0.25, -0.05, 0.69, 0.28]

In later chapters, we will study how embeddings are learned. For now, the important point is that an embedding gives a word a compact internal representation rather than a single isolated index. In practice, these vectors are:

- typically much lower-dimensional than one-hot
- dense (few or no zeros)
- capable of carrying information that a one-hot vector cannot express

**7. Why Embeddings Solve n-gram Problems**

**7.1 Handle Unseen Combinations** Even if "eat sushi" was never seen:

- a representation that captures something about the role of "sushi" is more useful than a bare symbol ID
- that gives a later model a chance to treat "eat sushi" as more reasonable than a completely unrelated phrase, instead of failing simply because the exact sequence was unseen

**7.2 Generalization** With isolated symbols, information stays trapped inside exact word matches. With embeddings, the representation can support shared behavior across related words. For example:

- "eat pizza"

need not be treated as completely disconnected from:

- "eat pasta"
- "eat sushi"

**7.3 Compact Representation** Count-based methods rely heavily on storing many separate statistics for many separate word combinations. Embeddings point toward a different idea: use a smaller shared representation of words instead of depending only on large tables of exact counts.

**7.4 Flexible Context Modeling** Once words have richer representations, later models are no longer limited to matching exact short sequences in a table. They can use those representations as inputs and combine context more flexibly. This is what opens the path beyond fixed n-gram modeling.

**8. Transition to Neural Language Models** Once words are represented as vectors, we need models that can use those vectors effectively. That takes us beyond pure count tables. The next step is to see how embeddings are actually learned and used inside predictive models.

**9. Key Concept Shift** The difference can be summarized this way. An n-gram model:

- treats words as isolated symbols
- relies on exact matches

An embedding-based model:

- gives words richer internal representations
- makes generalization across related words possible

**10. Summary** n-gram models fail because they treat words as isolated symbols and rely entirely on observed counts. This leads to data sparsity, lack of generalization, and limited context usage. Embeddings introduce a different idea: words should have internal representations that can carry more structure than discrete IDs. That change makes it possible for later models to go beyond fixed counting methods and use word similarity more effectively.

**11. What Comes Next** Now that we understand why embeddings are needed, the next step is: **How are embeddings actually learned?** In the next chapter, we will study:

- Word2Vec
- Skip-gram and CBOW models
- how training works
- how embeddings capture meaning

**12. Output of Chapter** Reader understands:

- why embeddings are necessary
- the intuition behind vector representations
