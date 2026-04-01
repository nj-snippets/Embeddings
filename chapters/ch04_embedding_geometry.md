# Chapter 4: Geometry of Embeddings

---

## 1. Introduction: From Learning to Comparing

In Chapter 3, we learned how word embeddings are trained.

The key idea was:
- words that appear in similar contexts receive similar vector representations

That explained where embeddings come from.

But a practical question remains:

**Once we have vectors, how do we compare them?**

This chapter answers that question.

We will study embeddings as points in a vector space and learn how to measure:
- similarity
- closeness
- neighborhood structure

This is important because many NLP systems rely on these comparisons.
For example:
- finding similar words
- retrieving related documents
- grouping items into clusters
- ranking candidates by semantic relevance

Later in the book, these geometric ideas become part of a larger goal: storing and searching organizational knowledge while preserving enough context for the retrieved evidence to remain meaningful.

---

## 2. First Intuition: Embeddings as Points in Space

An embedding is a vector such as:

pizza -> [0.21, -0.08, 0.73, 0.31]

You can think of this vector as the coordinates of a point in space.

In most embedding models, individual dimensions usually do not have a simple human-readable meaning by themselves.

If the vector has:
- 2 dimensions, it is a point on a plane
- 3 dimensions, it is a point in ordinary 3D space
- 100 or 300 dimensions, it is a point in a higher-dimensional space

We cannot directly visualize 300 dimensions, but the basic idea stays the same.

Each word is placed somewhere in this space.

If two words are used in similar contexts, Chapter 3 tells us their vectors are often updated in similar ways during training.
As a result, they often end up near each other in the embedding space.

For example, we might expect:
- pizza, pasta, sushi -> relatively near each other
- Python, Java, JavaScript -> relatively near each other
- pizza and compiler -> usually farther apart

So embedding geometry gives us a practical way to talk about learned relationships.

---

## 3. What "Near" Means

The word "near" sounds simple, but in vector spaces it depends on the comparison rule.

Two vectors can be compared in different ways.
The most common choices are:
- distance
- similarity

These are related, but they are not identical.

A distance measure asks:

**How far apart are two vectors?**

A similarity measure asks:

**How aligned or related are two vectors?**

This distinction matters because different measures emphasize different properties of the vectors.

---

## 4. Distance vs Similarity

Suppose we have two vectors:
- a
- b

A distance measure is small when vectors are close and large when they are far apart.

A similarity measure is large when vectors are similar and smaller when they are less similar.

This sounds like the same idea, but there is an important practical difference.

### 4.1 Distance

A common distance measure is Euclidean distance:

distance(a, b) = sqrt(sum_i (a_i - b_i)^2)

This is the ordinary straight-line distance.

If two points are physically close in space, their Euclidean distance is small.

---

### 4.2 Similarity

A common similarity measure is cosine similarity, which we will study shortly.

Instead of asking:
- how far apart are the points?

it asks:
- how similar are their directions?

This becomes very important for embeddings because vector length is often less informative than vector direction.

---

## 5. Why Raw Distance Can Be Misleading

At first glance, Euclidean distance seems natural.

But embeddings are not hand-designed geometric objects.
They are learned parameters from a model such as Word2Vec.

As Chapter 3 explained, training pushes vectors around so that prediction works well.
That process does not guarantee that raw length will carry the meaning we want.

Two words may point in almost the same direction but have different magnitudes.

Example:

a = [1, 1]
b = [10, 10]

These vectors have:
- different lengths
- exactly the same direction

Euclidean distance says they are far apart.

But from a semantic perspective, they may represent very similar usage patterns because they are aligned in the same direction.

This is one reason raw distance is often not the best first choice for unnormalized embeddings.

There is one important exception.
If vectors are normalized to length 1, Euclidean distance and cosine similarity give the same neighbor ranking.
For unit-length vectors:

||a - b||^2 = 2 - 2 * cosine(a, b)

So in that special case, choosing between them is mostly a matter of presentation rather than behavior.

---

## 6. Dot Product

Before defining cosine similarity, we need one simpler operation: the dot product.

For vectors a and b:

dot(a, b) = sum_i a_i * b_i

Example:

a = [2, 3]
b = [4, 5]

dot(a, b) = 2*4 + 3*5 = 8 + 15 = 23

The dot product becomes larger when:
- corresponding components line up
- the vectors point in similar directions
- the vectors have larger magnitudes

So the dot product mixes together two effects:
- direction
- length

This makes it useful, but also limited.

### 6.1 Intuition

If two vectors point in similar directions, their dot product tends to be positive and larger.

If their directions are less aligned, the dot product tends to be smaller.

If they point in opposite directions, the dot product can become negative.

More precisely:

dot(a, b) = ||a|| * ||b|| * cosine(a, b)

So the dot product always mixes angle and magnitude.

For embeddings, this means the dot product gives a rough compatibility score.

In fact, Chapter 3 already hinted at this idea.
During training, models such as Word2Vec score word pairs numerically, and those scores are closely related to vector interactions such as the dot product.

So the dot product is not just a geometry concept.
It is closely connected to how embedding models are trained.

---

## 7. The Problem with Dot Product Alone

The dot product has an important weakness:

**It grows with vector length.**

Suppose:

a = [1, 1]
b = [1, 1]
c = [100, 100]

Then:
- dot(a, b) = 2
- dot(a, c) = 200

The second score is much larger, but c is not more directionally similar to a than b is.
It is simply much longer.

So if we use dot product alone, large-magnitude vectors can dominate the ranking.

That may be acceptable in some models, but for basic embedding comparison it often gives unstable or misleading results.

---

## 8. Cosine Similarity

Cosine similarity fixes this by normalizing for vector length.

For vectors a and b:

cosine(a, b) = dot(a, b) / (||a|| * ||b||)

where:
- ||a|| is the length of a
- ||b|| is the length of b

Because we divide by both lengths, cosine similarity focuses mostly on direction rather than magnitude.

### 8.1 Range

Cosine similarity is always between:
- -1 and 1

Interpretation:
- 1 -> same direction
- 0 -> orthogonal or no directional alignment
- -1 -> opposite direction

In many embedding applications, values are often positive, but negative values are still possible.

### 8.2 Example

a = [1, 1]
b = [10, 10]

These vectors have different lengths but the same direction.

Their cosine similarity is:

cosine(a, b) = 1

So cosine correctly identifies them as maximally aligned.

That is exactly the behavior we usually want for embeddings.

---

## 9. Why Cosine Similarity Is Usually Preferred

For practical NLP work with static embeddings and basic embedding comparison, cosine similarity is often preferred over raw Euclidean distance or raw dot product.

### 9.1 It reduces the effect of vector magnitude

Embedding length can be influenced by:
- word frequency
- training dynamics
- model details

Those effects may not reflect semantic similarity directly.

Cosine reduces that problem by normalizing the vectors.

---

### 9.2 It matches the main intuition of embeddings

In Chapter 3, embeddings were learned so that words used in similar contexts receive similar updates.

That often makes useful information appear in the direction of the vector, not just its absolute size.

Cosine focuses on that directional information.

---

### 9.3 It gives better nearest-neighbor behavior

If we want to find words similar to "coffee", cosine similarity usually produces more sensible neighbors than raw distance or raw dot product.

Instead of rewarding long vectors, it rewards aligned vectors.

---

### 9.4 It is easy to compute and widely used

Cosine similarity is simple, fast, and standard across many embedding systems.

That consistency makes it a practical default.

This does not mean cosine is always perfect.
It means it is a strong baseline and often the right first choice.

---

## 10. Nearest Neighbors

Once we can compare vectors, we can search for nearest neighbors.

The nearest neighbors of a word are the words with the highest similarity to its embedding.

Example:

Given the query word:
- coffee

we compute cosine similarity between the vector for "coffee" and every other word vector.

The top results might be:
- tea
- espresso
- latte
- cappuccino

This is one of the simplest and most important embedding operations.

### 10.1 Why nearest neighbors matter

Nearest-neighbor search helps us:
- inspect whether embeddings learned useful structure
- build similarity features
- retrieve related items
- detect rough semantic groups

### 10.2 Important caution

Nearest neighbors do not always mean:
- synonym
- same definition
- perfect semantic equivalence

Often they mean:
- similar context
- similar topic
- similar usage
- similar syntactic role

For example, the nearest neighbors of "doctor" might include:
- nurse
- hospital
- patient
- physician

Some are related by meaning.
Some are related by domain.
Some co-occur often.

So nearest neighbors are informative, but they need careful interpretation.
They reflect the training corpus, preprocessing, and tokenization, not an objective semantic truth.

---

## 11. Clustering Behavior

If we look at many embeddings together, we often see clustering behavior.

That means vectors often show cluster-like local neighborhoods in space.

Possible clusters:
- foods
- countries
- programming languages
- weekdays
- verbs of motion

This happens because similar usage patterns create similar vectors.

For example:
- Monday, Tuesday, Wednesday
- Python, Java, C++
- apple, orange, banana

may each occupy nearby regions.

### 11.1 Why clusters appear

Chapter 3 explained that training adjusts vectors based on local prediction tasks.

Words that share many contexts receive similar training signals.

Over time, those words drift toward similar regions of the space.

So clustering is not manually designed.
It emerges from the prediction objective.

### 11.2 Why clusters are imperfect

Clusters in embeddings are rarely clean or sharply separated.

Language categories overlap.

For example:
- "apple" may be near fruits
- but also near technology terms in some corpora

So cluster boundaries are often fuzzy.

This is normal and reflects the fact that language itself is messy.

---

## 12. Semantic Relationships in the Space

Embedding spaces often capture useful semantic structure.

Examples:
- country names near other country names
- city names near other city names
- singular nouns near plural nouns
- verbs with similar usage near each other

This does not mean the model has human-level understanding.
It means the geometry reflects statistical regularities from text.

A useful careful statement is:

**Embedding space can encode patterns that correlate with semantic and syntactic relationships.**

That wording is better than saying embeddings "understand meaning."

### 12.1 Examples of common relationships

Depending on the corpus, embeddings may reflect:
- topical relatedness: server, database, API
- category similarity: dog, cat, rabbit
- role similarity: king, queen, prince
- grammatical similarity: run, walk, jump

Again, these are distributional patterns learned from context.

---

## 13. A Careful Discussion of Analogies

One famous observation about word embeddings is analogy behavior.

Example form:

king - man + woman -> queen

This became popular because some embedding spaces show this pattern approximately.

The idea is that certain relationships can behave like directions in the space.

For example:
- masculine to feminine
- singular to plural
- country to capital

This is interesting, but it should be discussed carefully.

### 13.1 What analogies show

Analogy results suggest that some relationships are represented in a roughly systematic geometric way.

That tells us the space is not random.
It contains structured regularities.

---

### 13.2 What analogies do not show

They do not prove that embeddings contain deep symbolic reasoning.

They also do not prove that every semantic relation is a clean vector offset.

Many analogy examples:
- work only approximately
- depend heavily on training data
- depend on preprocessing and evaluation choices
- break for more complex meanings

So analogies are a useful observation, not a magical property.

A careful conclusion is:

**Some simple relationships can appear as approximately consistent directions in embedding space, but this behavior is limited and should not be exaggerated.**

---

## 14. Failure Cases

Embedding geometry is useful, but it can fail in important ways.

### 14.1 Relatedness vs similarity

Embeddings often place related words near each other even when they are not true synonyms.

Example:
- doctor and hospital
- car and road
- keyboard and computer

These are related, but not interchangeable.

So high cosine similarity does not always mean same meaning.

---

### 14.2 Polysemy and ambiguity

Standard word embeddings usually give one vector per word.

As Chapter 3 discussed, this creates a problem for ambiguous words.

Example:
- bank = financial institution
- bank = river edge

Both meanings are forced into one vector.

That blended vector can produce confusing neighbors.

---

### 14.3 Frequency effects

Very common words may behave oddly because they appear in many contexts.

Even with training tricks, frequency can influence geometry in ways that are not purely semantic.

---

### 14.4 Corpus bias

Embeddings learn from data, not from objective truth.

If the corpus contains:
- domain imbalance
- stereotypes
- historical bias
- narrow vocabulary usage

the geometry will reflect that.

This can affect nearest neighbors, clusters, and similarity judgments.

---

### 14.5 Out-of-domain behavior

An embedding trained on news text may not behave well on:
- medical language
- legal text
- source code
- social media slang

Similarity only makes sense relative to the training distribution.

---

### 14.6 High-dimensional intuition can be misleading

In high dimensions, simple geometric intuitions from 2D drawings do not always transfer cleanly.

Distances can concentrate.
Neighborhoods can behave unexpectedly.
Small metric choices can matter.

So visual intuition is helpful, but it is not enough by itself.

---

### 14.7 Hubness in nearest-neighbor search

In high-dimensional spaces, some vectors can become neighbors of many unrelated items.

This is sometimes called **hubness**.

In practice, this means a few points may appear too often in nearest-neighbor results, even when they are not the best semantic match.

This is one reason nearest-neighbor inspection should be combined with evaluation on real tasks.

---

## 15. Limitations of Embedding Geometry

We should be clear about what geometry can and cannot tell us.

### 15.1 Geometry is a tool, not a full explanation

A high cosine score tells us two vectors are aligned.
It does not fully explain why they are aligned or what exact linguistic property they share.

---

### 15.2 Similarity depends on the representation

Different models produce different spaces.

Results depend on:
- training objective
- corpus
- dimension size
- tokenization
- preprocessing

So there is no single universal geometry of meaning.

---

### 15.3 Word-level geometry is not sentence-level meaning

Standard word embeddings such as Word2Vec give one vector per word type.
Later contextual models can produce token-specific vectors.

It does not automatically solve:
- sentence meaning
- context-dependent interpretation
- discourse understanding

This is an important limit.

If the word is "bank", the embedding alone may be insufficient.
We need context.

That is the bridge to the next stage of NLP systems.

---

## 16. Practical Comparison with Chapter 3

Chapter 3 focused on how embeddings are learned.

This chapter focused on how embeddings are compared.

The connection is:

- Chapter 3: training creates vectors by solving a prediction problem
- Chapter 4: geometry lets us inspect and use those vectors

More specifically:

- Word2Vec training uses context prediction to shape the space
- cosine similarity helps us measure relationships inside that space
- nearest neighbors and clusters are consequences of the training process, not separate manually added rules

So geometry is best understood as the visible result of the learning process from Chapter 3.

---

## 17. Summary

Embeddings place words in a vector space where geometric relationships reflect learned statistical patterns from text. Distance and similarity are not the same: distance measures separation, while similarity measures alignment. The dot product gives a basic compatibility score but is influenced by vector magnitude. Cosine similarity normalizes for length and is therefore usually preferred for comparing embeddings. With cosine similarity, we can find nearest neighbors, observe clustering behavior, and study approximate semantic structure in the space. These patterns are useful, but they are not perfect: embeddings confuse relatedness with similarity, struggle with ambiguous words, inherit corpus bias, and do not provide full context-sensitive meaning.

---

## 18. What Comes Next

So far, we have focused on word embeddings: one vector for one word type.

But many NLP tasks need a vector for:
- a sentence
- a paragraph
- a query
- a document

The next chapter extends the ideas from this chapter from words to larger units of text.

We will study:
- sentence embeddings
- how sentence vectors are built
- why sentence similarity is different from word similarity
- how these representations support retrieval and ranking

---

## 19. Output of Chapter

Reader understands:
- how embeddings behave as vectors in space
- why cosine similarity is commonly used
- how nearest neighbors and clusters emerge
- what semantic structure embeddings can and cannot capture
