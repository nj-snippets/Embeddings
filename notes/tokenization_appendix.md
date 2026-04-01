# Tokenization Appendix

This appendix explains how raw text becomes tokens.

This matters because NLP models do not read raw strings directly.
They read token IDs.

Tokenization affects:

- what the model treats as one unit
- how many tokens a sentence uses
- embedding quality for rare words and domain terms
- retrieval cost, latency, and context limits

The goal here is practical understanding, not implementation detail for its own sake.

---

## 1. What a Token Is

A token is a unit of text chosen by the tokenizer.

Depending on the tokenizer, a token might be:

- a whole word
- part of a word
- a punctuation mark
- a special symbol

Example sentence:

- "I want to reset my password."

One tokenizer might split it as:

- ["I", "want", "to", "reset", "my", "password", "."]

Another tokenizer might split one word into pieces:

- ["I", "want", "to", "re", "set", "my", "pass", "word", "."]

Both are valid tokenizations.

After tokenization, each token is mapped to an integer ID.

So the model sees something like:

- [51, 820, 17, 4912, 88, 13027, 9]

not the original text itself.

---

## 2. Why Tokenization Matters in Practice

Tokenization is not a minor preprocessing detail.
It changes how the model experiences the text.

### 2.1 It affects cost

If one tokenizer turns a sentence into 12 tokens and another turns the same sentence into 20 tokens, then:

- the second system uses more context
- the second system often costs more to run
- the second system may be slower

### 2.2 It affects context limits

In RAG, the model input window is limited.

So tokenization affects how much retrieved evidence can fit into the prompt.

### 2.3 It affects rare words and domain terms

Specialized terms such as:

- "Kubernetes"
- "PostgreSQL"
- "OAuth2"
- "segfault"

may be tokenized cleanly or may be split into awkward pieces.

That can affect embedding quality and retrieval behavior.

### 2.4 It affects chunking and retrieval

Chunk sizes in production systems are usually measured in tokens, not characters.

So to reason about chunking well, you need a basic understanding of tokenization.

---

## 3. Simple Tokenization Strategies

Before subword tokenization, it helps to understand the simpler alternatives.

### 3.1 Word-level tokenization

The simplest idea is:

- split text into words

Example:

- "I want pizza" -> ["I", "want", "pizza"]

Advantages:

- easy to understand
- each token is often meaningful to a human reader

Problems:

- vocabulary grows very large
- rare words are hard to handle
- spelling variants and inflections all become separate tokens

For example:

- "run"
- "runs"
- "running"
- "runner"

would all be different tokens.

### 3.2 Character-level tokenization

At the other extreme, we can tokenize by character.

Example:

- "run" -> ["r", "u", "n"]

Advantages:

- tiny vocabulary
- any string can be represented

Problems:

- sequences become much longer
- individual tokens carry very little meaning
- the model must learn words from many tiny pieces

So pure character-level tokenization is flexible, but often inefficient.

---

## 4. Why Modern Systems Use Subword Tokenization

Subword tokenization sits between word-level and character-level approaches.

The idea is:

- common words can stay whole
- rare words can be broken into reusable pieces

This gives a practical balance.

Example:

- "password" might stay as one token
- "passwordless" might split into ["password", "less"]

This is useful because the tokenizer can reuse known pieces to represent new or rare words.

That is why subword tokenization is now the standard choice in most transformer systems.

---

## 5. Byte Pair Encoding (BPE)

### 5.1 The intuition

BPE starts from small units and repeatedly merges frequent pairs.

The result is a vocabulary that keeps common pieces together.

### 5.2 A simple toy example

Suppose the training text contains these words many times:

- low
- lower
- lowest
- newer

The tokenizer might notice that:

- "l" and "o" often appear together
- then "lo" and "w" often appear together
- then "low" and "er" often appear together

So frequent pairs get merged step by step.

Over time, the tokenizer may learn pieces such as:

- "low"
- "er"
- "est"
- "new"

Then words can be represented as combinations of those pieces.

### 5.3 Why BPE is useful

BPE helps because it:

- keeps common words or subwords intact
- avoids a huge full-word vocabulary
- handles rare words better than pure word-level tokenization

In practice, many modern systems use BPE or byte-level BPE variants.

---

## 6. WordPiece

WordPiece is similar in spirit to BPE.

It also builds a subword vocabulary, but the scoring criterion for merges is different.

The high-level idea is still the same:

- build useful subword pieces from training data
- represent rare words as combinations of known pieces

WordPiece became well known through BERT and related models.

For this book, the most important point is not the exact training objective.
It is this:

- WordPiece is another practical subword method that avoids the limitations of pure word-level tokenization.

---

## 7. SentencePiece

SentencePiece is best understood as a tokenizer framework rather than one single tokenization rule.

It can train subword tokenizers directly from raw text, often without assuming that spaces already define words cleanly.

Common SentencePiece modes include:

- BPE-style tokenization
- unigram language model tokenization

Why this matters:

- it works well across many languages
- it does not require hand-written pre-tokenization rules in the same way some older pipelines did
- it is widely used in transformer systems

So when you hear that a model "uses SentencePiece," that usually means:

- the tokenizer was trained with the SentencePiece toolkit

not that it uses a completely different basic idea from all subword methods.

---

## 8. Special Tokens

Most modern models also use special tokens such as:

- start-of-sequence tokens
- end-of-sequence tokens
- separator tokens
- padding tokens
- mask tokens in masked language models

These are not ordinary words.
They are control symbols used by the model.

Some tokenizers also use an unknown token such as [UNK], but many modern byte-level tokenizers do not rely on one in the same way.

Examples of their roles:

- separate two sentences
- mark where generation should stop
- align batch inputs to the same length
- indicate a masked position during training

These tokens matter for practical model behavior, especially in transformers.

---

## 9. Out-of-Vocabulary Behavior

Older word-level systems had a serious problem:

- if a word was not in the vocabulary, it might become one unknown token such as [UNK]

That loses a lot of information.

Subword tokenization improves this.

Even if the full word is unknown, the tokenizer can often split it into known parts.

Example:

- "microservices" might become ["micro", "services"]

or a more fragmented version such as:

- ["micro", "service", "s"]

This is one reason subword tokenization is so effective.

It reduces the out-of-vocabulary problem without requiring an impossibly large vocabulary.
The exact behavior still depends on the tokenizer: some tokenizers retain an unknown token, while byte-level tokenizers can often avoid out-of-vocabulary failures entirely.

---

## 10. Tokenization and Embeddings

Tokenization directly affects embeddings because embeddings are attached to tokens.

### 10.1 Static embeddings

In older word-level systems such as Word2Vec, the vocabulary item was often close to a whole word.

That means:

- one word type -> one vector representation

This is simple, but weak for rare words and morphology.

### 10.2 Transformer embeddings

In transformer systems, embeddings are usually attached to tokens or subword pieces.

So a word may be represented by:

- one token
- several subword tokens

Then the contextual model processes those token embeddings and updates them using surrounding context.

This is why Chapter 6 used the word "token" rather than always saying "word."

That wording is important and technically correct.

---

## 11. Tokenization and Retrieval Systems

Tokenization also matters for retrieval and RAG systems.

### 11.1 Chunk size is usually measured in tokens

When a system says:

- chunk to 256 tokens

that depends completely on the tokenizer.

The same paragraph may be:

- 180 tokens for one model
- 260 tokens for another

So chunking policies are model-dependent.

### 11.2 Token count affects cost and latency

If a tokenizer splits aggressively, then:

- prompts become longer
- embedding requests become larger
- retrieval and generation become more expensive

This is especially important in production systems.

### 11.3 Exact identifiers can be tricky

Strings such as:

- error codes
- product IDs
- version numbers
- code identifiers

may be split in ways that are not ideal for semantic retrieval.

That is one reason hybrid retrieval often helps.

Dense embeddings are useful for meaning.
Lexical search is often useful for exact strings.

---

## 12. Domain and Language Effects

A tokenizer trained on general web text may behave poorly on:

- source code
- medical text
- legal text
- chemical names
- internal company jargon

This does not always make the model unusable.
But it can increase token count and weaken how cleanly important terms are represented.

Likewise, different languages create different challenges.

Some languages have:

- richer morphology
- fewer whitespace boundaries
- longer compound words

So tokenizer design is partly shaped by language structure.

---

## 13. Practical Lessons

If you are building embedding, retrieval, or RAG systems, keep these rules in mind.

### 13.1 Always think in tokens, not only in characters or words

Production limits are usually token-based.

### 13.2 The tokenizer is part of the model

Changing the tokenizer can change:

- cost
- chunking behavior
- context usage
- model performance

So the tokenizer is not a replaceable afterthought.

### 13.3 Domain terms deserve inspection

If your system depends on:

- code
- IDs
- abbreviations
- product names

you should inspect how they tokenize.

### 13.4 More tokens is not automatically better

Finer splitting gives flexibility, but it also increases sequence length and cost.

### 13.5 Tokenization interacts with retrieval design

Chunk sizes, reranking limits, and prompt budgets all depend on token count.

So tokenization should be considered part of system design, not just preprocessing.

---

## 14. What to Remember

- Models operate on tokens, not raw text.
- Tokens may be full words, subwords, punctuation, or special symbols.
- Subword tokenization is the standard compromise between whole-word and character-level methods.
- BPE, WordPiece, and SentencePiece are practical ways to build subword vocabularies.
- Tokenization affects cost, context limits, chunking, and retrieval behavior.
- For embedding systems, tokenization is part of the representation pipeline.

If someone understands embeddings but ignores tokenization, they are missing part of how the system actually sees language.
