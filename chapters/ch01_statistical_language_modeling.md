# Chapter 1: Statistical Language Modeling: From n-grams to Transformers

---

## 1. Introduction: What Does It Mean to Model Language?

When humans read or hear a sentence, they can usually tell whether it "sounds right."
For example:

- "I want to eat pizza" -> natural
- "Pizza want eat I" -> unnatural

A **language model** is a system that tries to do exactly this:
Assign a probability to a sequence of words.

Higher probability -> more natural sentence
Lower probability -> less natural sentence

This is the foundation of many tasks:
- text prediction (autocomplete)
- speech recognition
- machine translation
- chat systems

---

## 2. The Core Idea: Predict the Next Word

Instead of evaluating a full sentence all at once, we break it down.

A sentence:
"I want to eat pizza"

can be viewed as a sequence of predictions:

- predict "I"
- then predict "want" given "I"
- then predict "to" given "I want"
- and so on

Mathematically, this becomes:

P(w1, w2, ..., wn) = P(w1) * P(w2 | w1) * P(w3 | w1, w2) * ... * P(wn | w1, ..., wn-1)

This is called the **chain rule of probability**.

Problem:
To predict each word, we need all previous words.
That quickly becomes complex and hard to compute.

---

## 3. The Markov Assumption (Simplifying the Problem)

To make things practical, we simplify:

Instead of using all previous words, we only use the last n-1 words in an n-gram model.

This is called the **Markov assumption**.

### Why simplification is needed

Without this simplification, we would need reliable statistics for very long histories.
That is hard because most long word histories appear rarely in real data.
The Markov assumption trades exactness for tractability.

---

### Example

Instead of:

P(pizza | I, want, to, eat)

we approximate:

Bigram:
P(pizza | eat)

Trigram:
P(pizza | to, eat)

This drastically reduces complexity.

---

## 4. n-grams: The Building Blocks

An **n-gram** is a sequence of n words.

| Type | Example |
|------|--------|
| Unigram | "pizza" |
| Bigram | "eat pizza" |
| Trigram | "to eat pizza" |

We use these to estimate probabilities from data.

In practice:
- unigram models use no previous words
- bigram models use one previous word
- trigram models use two previous words

---

## 5. Learning from Data (Corpus)

A **corpus** is a collection of text.

Example corpus:
- "I want pizza"
- "I want pasta"
- "You want pizza"

We learn by:
1. Counting word sequences
2. Converting counts into probabilities

---

## 6. Bigram Model (First Practical Model)

A **bigram model** assumes:

The next word depends only on the previous word.

P(w_i | w_{i-1})

---

### Step 1: Count occurrences

From the corpus:

- (I -> want) = 2
- (You -> want) = 1
- (want -> pizza) = 2
- (want -> pasta) = 1

---

### Step 2: Convert to probabilities

P(w2 | w1) = count(w1, w2) / count(w1)

Examples:

- P(want | I) = 2/2 = 1
- P(pizza | want) = 2/3

---

## 7. Computing Sentence Probability

Sentence:
"I want pizza"

P = P(I) * P(want | I) * P(pizza | want)

This gives a numerical score representing how likely the sentence is.

---

## 8. The Zero-Probability Problem

Consider:
"I want sushi"

If "want -> sushi" never appears in training:

P(sushi | want) = 0

Then the whole sentence probability becomes:

0

This is a serious problem because:
- The sentence is valid English
- The model incorrectly rejects it

---

## 9. Smoothing: Fixing Missing Data

To fix this, we use smoothing.
Laplace smoothing is a simple teaching example.
In practice, n-gram language models usually use better smoothing methods such as interpolation, backoff, or Kneser-Ney variants.

### Laplace (Add-One) Smoothing

We add 1 to every count:

P(w2 | w1) = (count(w1, w2) + 1) / (count(w1) + V)

Where:
V = vocabulary size

---

### Example

Original:
- pizza = 2
- pasta = 1
- sushi = 0

After smoothing:
- pizza = 3
- pasta = 2
- sushi = 1

Now:
- unseen words get small probability
- no probability is zero

---

## 10. Trigram Model (More Context)

A **trigram model** uses two previous words:

P(w_i | w_{i-2}, w_{i-1})

---

### Why this helps

Compare:

- Bigram: "eat -> ?"
- Trigram: "to eat -> ?"

More context -> better predictions.

---

### Example

Corpus:
- "I want to eat pizza"
- "I want to eat pasta"
- "You want to eat pizza"

Counts:

- (want, to -> eat) = 3
- (to, eat -> pizza) = 2
- (to, eat -> pasta) = 1

Probabilities:

- P(eat | want, to) = 1
- P(pizza | to, eat) = 2/3

---

## 11. Sentence Probability with Trigrams

We use special start tokens <s>:

P(I want to eat pizza)
= P(I | <s>, <s>) * P(want | <s>, I) * P(to | I, want) * P(eat | want, to) * P(pizza | to, eat)

Each word depends on the previous two.

---

## 12. Limitations of n-gram Models

### 1. Data Sparsity

Longer sequences are rare.

Even large datasets may not contain:
"to eat sushi tonight"

-> probability becomes zero without smoothing

---

### 2. Limited Memory

A trigram model only looks at 2 words.

Example:

"The book that I bought yesterday is interesting"

To predict "is", we need "book", which is far away.

fixed-order n-gram models with small n cannot capture this long-range dependency unless n is made large enough.

---

### 3. Combinatorial Explosion

As n increases:
- number of possible n-grams grows rapidly
- requires huge data

---

## 13. Summary So Far

n-gram models:
- learn from counts
- use limited context
- require smoothing
- struggle with long-range dependencies

---

## 14. Transition: Why We Need Better Models

We want a model that:
- uses more context
- handles unseen phrases better
- generalizes beyond exact counts

The next step is not to jump directly to the most modern architecture.
First, we need a better representation of words.
That is the role of embeddings.

---

## 15. High-Level Preview of Later Models

Later neural models still try to estimate:

P(w_i | previous words)

But they do not rely on explicit count tables in the way n-gram models do.

Instead, they learn numerical representations and prediction rules from data.

At a high level:

- n-gram models -> count short word patterns
- later neural models -> learn vector representations and prediction behavior

One important family of later models is the transformer.
We will study transformers much later in the book.

For now, the important point is simpler:

- counting alone is not enough
- we need models that can generalize beyond exact observed sequences

---

## 16. Final Summary

Language modeling assigns probabilities to word sequences. The chain rule gives a correct decomposition of sentence probability, but using the full history is impractical. The Markov assumption leads to n-gram models, which estimate probabilities from counts over short contexts such as unigrams, bigrams, and trigrams. Smoothing helps with unseen events, but n-gram models still suffer from data sparsity, fixed context size, and combinatorial explosion. These limitations motivate the move away from pure counting methods toward learned representations.

---

## 17. What Comes Next

In the next chapter, we will study the key conceptual shift that makes later NLP models possible:

- words should not be treated only as discrete symbols
- words should be represented as vectors

That is the starting point of embeddings.

---

## 18. Output of Chapter

Reader understands:
- probability modeling for language
- why n-gram models are limited
