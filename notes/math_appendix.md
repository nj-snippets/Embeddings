# Math Appendix

This appendix explains the math that supports the main chapters.

The goal is not to turn the book into a proof-heavy text.
The goal is to make the math clear enough that a programmer with basic math can understand what the formulas mean, why they are used, and how they connect to real NLP systems.

This appendix follows the same rule as the main chapters:

1. intuition first
2. small example
3. formula
4. interpretation

All equations are written in plain text.

---

## Appendix A: Probability of a Sequence and the Chain Rule

### A.1 The problem

Language modeling asks a basic question:

- what is the probability of a sequence of words?

Example:

- "I want pizza"

We want a model to assign this sentence a probability.

At first, this sounds simple.
But a sentence is not one object. It is a sequence of several words.

So we need a way to break one big probability into smaller parts.

---

### A.2 The intuition

Instead of asking for the whole sentence probability all at once, we can think of the sentence as a sequence of decisions.

For:

- "I want pizza"

we can think of it as:

1. probability that the sentence starts with "I"
2. probability of "want" given that we already saw "I"
3. probability of "pizza" given that we already saw "I want"

This turns one hard problem into several smaller conditional probabilities.

---

### A.3 The formula

For a sequence w1, w2, ..., wn:

P(w1, w2, ..., wn) = P(w1) * P(w2 | w1) * P(w3 | w1, w2) * ... * P(wn | w1, ..., wn-1)

This is the **chain rule of probability**.

---

### A.4 Small example

For three words:

P(I, want, pizza) = P(I) * P(want | I) * P(pizza | I, want)

Suppose:

- P(I) = 0.1
- P(want | I) = 0.5
- P(pizza | I, want) = 0.2

Then:

P(I, want, pizza) = 0.1 * 0.5 * 0.2 = 0.01

So the probability of the full sequence is 0.01.

---

### A.5 Why this matters

The chain rule is mathematically correct and very general.

But it creates a practical problem:

- to predict the next word exactly, we need all previous words

That becomes hard very quickly.

This is why later chapters introduce approximations such as the Markov assumption and n-grams.

---

## Appendix B: Conditional Probability

### B.1 The intuition

Conditional probability means:

- probability of something, given that we already know something else

In NLP, this appears everywhere.

Example:

- P(pizza | I want)

This means:

- probability of the word "pizza" given that the previous words are "I want"

So conditional probability is how language models express context.

---

### B.2 Basic formula

For events A and B:

P(A | B) = P(A and B) / P(B)

as long as P(B) is not zero.

---

### B.3 NLP example

Suppose in a tiny dataset, the context "I want" appears 10 times.

Out of those 10 times:

- 4 are followed by "pizza"
- 3 are followed by "tea"
- 3 are followed by "help"

Then:

P(pizza | I want) = 4 / 10 = 0.4

The important idea is simple:

- conditional probability measures what tends to happen inside a specific context

---

## Appendix C: Maximum-Likelihood Estimation for n-grams

### C.1 The problem

Once we choose a model such as a bigram or trigram model, we need to estimate its probabilities from data.

The simplest method is:

- count what happened in the corpus
- turn counts into probabilities

This is called **maximum-likelihood estimation** in this setting.

---

### C.2 Bigram estimation

For a bigram model, we estimate:

P(w2 | w1) = count(w1, w2) / count(w1)

Interpretation:

- numerator = how often w1 is followed by w2
- denominator = how often w1 appears as a previous word in that position

So we are measuring:

- among all times w1 occurred, how often did w2 come next?

---

### C.3 Bigram example

Suppose the corpus contains:

- "I want pizza"
- "I want pasta"
- "You want pizza"

Relevant counts:

- count(I, want) = 2
- count(I) = 2
- count(want, pizza) = 2
- count(want) = 3

Then:

P(want | I) = count(I, want) / count(I) = 2 / 2 = 1

P(pizza | want) = count(want, pizza) / count(want) = 2 / 3

---

### C.4 Trigram estimation

For a trigram model, we estimate:

P(w3 | w1, w2) = count(w1, w2, w3) / count(w1, w2)

Interpretation:

- numerator = how often the three-word sequence occurred
- denominator = how often the two-word context occurred

So we are measuring:

- among all times we saw the context (w1, w2), how often was it followed by w3?

---

### C.5 Trigram example

Suppose the corpus contains:

- "I want to eat pizza"
- "I want to eat pasta"
- "You want to eat pizza"

Relevant counts:

- count(want, to, eat) = 3
- count(want, to) = 3
- count(to, eat, pizza) = 2
- count(to, eat) = 3

Then:

P(eat | want, to) = 3 / 3 = 1

P(pizza | to, eat) = 2 / 3

---

### C.6 Why this method breaks down

Maximum-likelihood estimates are simple and intuitive.

But they have an important weakness:

- if a sequence never appears, the estimated probability becomes zero

That is why smoothing is needed.

---

## Appendix D: Laplace Smoothing

### D.1 The problem

In a plain count-based model, an unseen event gets zero probability.

Example:

Suppose after the word "want" the corpus contains:

- pizza: 2
- pasta: 1
- sushi: 0

Then the unsmoothed model says:

P(sushi | want) = 0

That is usually too harsh.

---

### D.2 The intuition

Laplace smoothing says:

- pretend every possible next word was seen one extra time

This is a very simple way to avoid zero probability.

It is not the best practical smoothing method, but it is a useful first example.

---

### D.3 The formula

For vocabulary size V:

P(w2 | w1) = (count(w1, w2) + 1) / (count(w1) + V)

Why do we add V in the denominator?

Because if we add 1 count to every word in the vocabulary, then the total count increases by V.

---

### D.4 Example

Suppose after "want" we have:

- pizza: 2
- pasta: 1
- sushi: 0

Vocabulary size:

- V = 3

Original total count:

- count(want) = 3

After add-one smoothing:

- pizza becomes 3
- pasta becomes 2
- sushi becomes 1

New denominator:

- count(want) + V = 3 + 3 = 6

So:

P(pizza | want) = 3 / 6 = 0.5

P(pasta | want) = 2 / 6 = 0.333...

P(sushi | want) = 1 / 6 = 0.166...

Now every word has nonzero probability.

---

### D.5 Important limitation

Laplace smoothing is mainly a teaching tool.

It often redistributes too much probability mass to unseen events.

In more serious n-gram language modeling, methods such as interpolation, backoff, and Kneser-Ney-style smoothing are usually better.

The important lesson here is not that Laplace smoothing is the final answer.
The lesson is:

- zero probabilities are a problem
- smoothing reallocates probability mass to handle unseen cases

---

## Appendix E: Averages and Weighted Averages for Embeddings

### E.1 Why averaging appears

If we already have a vector representation for each word, one simple way to represent a sentence is:

- combine the word vectors into one vector

The simplest combination is the average.

---

### E.2 Plain average

If a sentence has word vectors v1, v2, ..., vn, then:

sentence_vector = (v1 + v2 + ... + vn) / n

This means:

1. add the vectors component by component
2. divide each component by the number of words

---

### E.3 Small example

Suppose we have two-dimensional vectors just for illustration:

- "reset" -> [2, 4]
- "password" -> [4, 2]

Then the average sentence vector for:

- "reset password"

is:

([2, 4] + [4, 2]) / 2 = [6, 6] / 2 = [3, 3]

This does not capture full sentence meaning, but it gives a rough combined representation.

---

### E.4 Weighted average

Sometimes some words matter more than others.

Then we can assign weights a1, a2, ..., an and compute:

sentence_vector = (a1*v1 + a2*v2 + ... + an*vn) / (a1 + a2 + ... + an)

The denominator is important.
It keeps the result scaled like an average rather than an unrestricted sum.

---

### E.5 Weighted example

Suppose:

- "reset" -> [2, 4]
- "my" -> [1, 1]
- "password" -> [4, 2]

And we want to give more weight to informative words:

- a_reset = 2
- a_my = 1
- a_password = 2

Then:

sentence_vector = (2*[2, 4] + 1*[1, 1] + 2*[4, 2]) / (2 + 1 + 2)

First compute the weighted sum:

- 2*[2, 4] = [4, 8]
- 1*[1, 1] = [1, 1]
- 2*[4, 2] = [8, 4]

Add them:

[4, 8] + [1, 1] + [8, 4] = [13, 13]

Now divide by 5:

sentence_vector = [13/5, 13/5] = [2.6, 2.6]

This gives more influence to "reset" and "password" than to "my".

---

### E.6 Why this matters

Averaging is mathematically simple, but the main concept is practical:

- adding vectors combines signals
- dividing by total weight keeps the scale under control

This is why averaging is a useful baseline for sentence embeddings.

---

## Appendix F: Vector Length, Dot Product, and Cosine Similarity

### F.1 Vector length

Before comparing vectors, we need one basic quantity: vector length.

For a vector a = [a1, a2, ..., an], its length is:

||a|| = sqrt(a1^2 + a2^2 + ... + an^2)

Example:

If a = [3, 4], then:

||a|| = sqrt(3^2 + 4^2) = sqrt(9 + 16) = sqrt(25) = 5

So vector length works like ordinary geometric distance from the origin.

---

### F.2 Dot product

For two vectors a and b:

dot(a, b) = sum_i a_i * b_i

In expanded form:

dot(a, b) = a1*b1 + a2*b2 + ... + an*bn

---

### F.3 Dot product example

Suppose:

- a = [2, 3]
- b = [4, 5]

Then:

dot(a, b) = 2*4 + 3*5 = 8 + 15 = 23

This number grows when:

- the vectors are aligned
- the component values are large

So dot product combines direction and magnitude.

---

### F.4 Cosine similarity

Cosine similarity normalizes the dot product by vector length:

cosine(a, b) = dot(a, b) / (||a|| * ||b||)

This makes it mostly about direction rather than raw magnitude.

---

### F.5 Cosine example

Let:

- a = [1, 1]
- b = [10, 10]

First compute the dot product:

dot(a, b) = 1*10 + 1*10 = 20

Now the lengths:

||a|| = sqrt(1^2 + 1^2) = sqrt(2)

||b|| = sqrt(10^2 + 10^2) = sqrt(200) = 10*sqrt(2)

So:

cosine(a, b) = 20 / (sqrt(2) * 10*sqrt(2)) = 20 / 20 = 1

This makes sense because the vectors point in exactly the same direction.

---

### F.6 Interpretation of cosine similarity

For nonzero vectors, cosine similarity is always between -1 and 1.

Interpretation:

- 1 means same direction
- 0 means no directional alignment
- -1 means opposite direction

In embedding work, values are often positive, but negative values are still possible.

---

### F.7 Why cosine is often preferred for embeddings

Suppose:

- a = [1, 1]
- b = [2, 2]
- c = [100, 100]

All three vectors point in the same direction.

Dot products with a:

- dot(a, b) = 4
- dot(a, c) = 200

The larger vector gets a much larger score.

But directionally, both b and c are equally similar to a.

Cosine fixes that:

- cosine(a, b) = 1
- cosine(a, c) = 1

That is why cosine is often more useful when we care about similarity of orientation rather than vector size.

---

### F.8 Relationship between dot product and cosine

The two are connected by:

dot(a, b) = ||a|| * ||b|| * cosine(a, b)

This formula shows exactly what dot product contains:

- vector length of a
- vector length of b
- cosine alignment between them

So if vector lengths vary a lot, dot product and cosine can rank pairs differently.

---

### F.9 Unit normalization

If we normalize every vector to length 1, then:

||a|| = 1
||b|| = 1

So:

cosine(a, b) = dot(a, b)

This is why normalized embeddings often allow cosine search to be implemented as dot-product search.

---

## Appendix G: Euclidean Distance and Its Relation to Cosine

### G.1 Euclidean distance

Euclidean distance between vectors a and b is:

distance(a, b) = sqrt(sum_i (a_i - b_i)^2)

This is ordinary straight-line distance.

---

### G.2 Example

If:

- a = [1, 2]
- b = [4, 6]

then:

distance(a, b) = sqrt((1 - 4)^2 + (2 - 6)^2)
               = sqrt(9 + 16)
               = sqrt(25)
               = 5

---

### G.3 Relation to cosine for normalized vectors

If vectors are normalized to unit length, Euclidean distance and cosine similarity are closely related:

||a - b||^2 = 2 - 2 * cosine(a, b)

This means:

- larger cosine similarity <-> smaller Euclidean distance

So for normalized vectors, they produce the same nearest-neighbor ranking.

This is an important practical fact in retrieval systems.

---

## Appendix H: Precision, Recall, and Ranking Metrics

### H.1 Precision

Precision asks:

- of the items we returned, how many were relevant?

Formula:

precision = relevant retrieved / total retrieved

Example:

If we return 10 documents and 7 are relevant:

precision = 7 / 10 = 0.7

---

### H.2 Recall

Recall asks:

- of all relevant items that exist, how many did we find?

Formula:

recall = relevant retrieved / total relevant items

Example:

If there are 20 relevant documents in total and we retrieved 7:

recall = 7 / 20 = 0.35

---

### H.3 Precision@k and Recall@k

In search systems, users usually care most about the top part of the list.

So we often measure at cutoff k.

precision@k = relevant items in top k / k

recall@k = relevant items in top k / total relevant items

Example:

If top 5 results contain 3 relevant documents, then:

precision@5 = 3 / 5 = 0.6

If there are 12 relevant documents in the whole corpus, then:

recall@5 = 3 / 12 = 0.25

---

### H.4 Why precision and recall trade off

If you return only a few highly confident results, precision may rise but recall may fall.

If you return many results, recall may improve but precision may fall.

This is why retrieval and ranking systems often balance the two differently.

---

### H.5 Hit rate@k

Hit rate@k asks:

- did at least one relevant result appear in the top k?

It is useful when one correct hit is already valuable.

This is related to recall@k, but it is not the same when a query has many relevant documents.

---

### H.6 Reciprocal rank and MRR

If the first relevant result for one query appears at rank r, then:

reciprocal_rank = 1 / r

Examples:

- rank 1 -> reciprocal rank = 1
- rank 2 -> reciprocal rank = 0.5
- rank 5 -> reciprocal rank = 0.2

MRR, or mean reciprocal rank, is the average reciprocal rank across many queries.

This metric rewards systems that place at least one relevant result very early.

---

### H.7 nDCG intuition

nDCG is more complex, but the core idea is simple:

- reward relevant items near the top
- reward highly relevant items more than weakly relevant ones

This makes it useful when relevance is graded rather than just yes/no.

You do not need the full derivation to use the intuition correctly.

---

## Appendix I: Token Budgets in RAG

### I.1 The problem

In a RAG system, the model input is limited.

So the prompt must fit:

- instructions
- conversation history
- retrieved evidence
- the user question
- space for the answer

This means not all retrieved text can necessarily be included.

---

### I.2 Rough budgeting equation

A rough planning equation is:

available_context = model_limit - instructions - history - question - answer_budget

This is not a law of nature.
It is a practical planning tool.

Different APIs enforce limits differently:

- some separate input and output budgets
- some enforce a combined total

But the main engineering lesson is the same:

- retrieved evidence must compete with everything else in the prompt

---

### I.3 Example

Suppose a model allows 8000 tokens.

And suppose we reserve:

- 500 for system instructions
- 1000 for conversation history
- 200 for the current question
- 800 for the answer

Then the remaining context budget is:

available_context = 8000 - 500 - 1000 - 200 - 800 = 5500

So the retrieved chunks together must fit into about 5500 tokens.

---

### I.4 Why this matters

This explains why context selection is necessary.

Even if the retriever returns 20 useful chunks, the generator may only be able to read 5 or 6 of them in full.

So token budgeting is not only a formatting issue.
It directly affects answer quality.

---

## Appendix J: What to Remember from the Math

If the formulas in this appendix feel like many separate pieces, here is the unifying idea.

### For language modeling

- chain rule breaks sequence probability into conditional steps
- n-gram estimation turns counts into probabilities
- smoothing handles unseen events

### For embeddings

- averaging combines multiple word vectors into one text vector
- dot product measures alignment plus magnitude
- cosine similarity focuses more on direction
- normalization changes how similarity behaves

### For retrieval and ranking

- precision measures how clean the returned set is
- recall measures how many relevant items were found
- ranking metrics reward putting useful results early

### For RAG

- token budgets limit how much evidence the generator can read
- retrieval quality and context selection directly shape grounded answer quality

The formulas matter because they make these engineering ideas precise.
The engineering ideas matter because they determine how real NLP systems behave.
