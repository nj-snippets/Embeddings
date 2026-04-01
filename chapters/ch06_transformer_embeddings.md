# Chapter 6: Transformer Embeddings

---

## 1. Introduction: From Static Vectors to Contextual Representations

In the previous chapters, we studied word embeddings, embedding geometry, and sentence embeddings.

A central idea kept appearing:

- vectors are useful because they let models represent meaning numerically
- similarity in vector space often reflects similarity in language use

But the methods we have seen so far still have an important weakness.

In standard word embedding methods such as Word2Vec:

- one word type gets one vector
- that vector is reused everywhere

This is called a **static embedding**.

For many words, that is not enough.

Example:

- "I deposited cash at the bank"
- "we had lunch by the bank of the river"

The word:

- "bank"

does not mean the same thing in both sentences.

A static embedding gives it one vector anyway.

That is the problem this chapter addresses.

Modern NLP systems usually use **transformer-based contextual embeddings**.
These representations change with the sentence.
The vector for a token is not fixed in advance.
It depends on the words around it.

This chapter explains that shift at a practical, intuitive level.

---

## 2. Why Static Embeddings Fail

Static embeddings were a major step forward from count-based models.
They allow generalization, similarity, and compact vector representations.

But they still compress too much.

### 2.1 One word, one vector

In Word2Vec-style models, each vocabulary item has one learned representation.

Example:

- bank -> one vector
- apple -> one vector
- python -> one vector

This causes a problem for words with multiple meanings.

Examples:

- "bank" = financial institution
- "bank" = river edge

- "bat" = flying animal
- "bat" = sports equipment

- "crane" = bird
- "crane" = construction machine

A single vector blends these usages together.

---

### 2.2 Context changes meaning

Meaning is often determined by surrounding words.

Compare:

- "the mouse ate cheese"
- "click the mouse twice"

The word:

- "mouse"

refers to different things.

A static embedding cannot adapt.
It gives the same vector in both cases.

---

### 2.3 Sentence construction matters

Earlier chapters showed that averaging word vectors can produce a rough sentence representation.
But rough is not always enough.

Compare:

- "the server accepted the request"
- "the server rejected the request"

These sentences differ by one key word.

Compare:

- "this is safe"
- "this is not safe"

Again, a small local change produces a major meaning change.

If token representations do not react strongly to nearby context, sentence embeddings will also be limited.

---

### 2.4 Local windows are not enough

Word2Vec learns from nearby words in a relatively small window.

That helps, but it does not create a full context-dependent representation for each occurrence of a word.

In many sentences, the important clue may be farther away.

Example:

- "After reviewing the contract, the lawyer said the charge was invalid"

To interpret:

- "charge"

we may need more than the nearest one or two words.

So the real issue is broader than ambiguity.
We need models that build token representations from the whole surrounding sequence.

---

## 3. The Core Idea of Contextual Meaning

A **contextual embedding** is a vector for a token occurrence, not just for a word type.

That distinction is crucial.

Word type:
- the dictionary entry, such as "bank"

Token occurrence:
- one specific appearance of "bank" in one sentence

With contextual embeddings:

- "bank" in a finance sentence gets one vector
- "bank" in a river sentence gets another vector

So instead of:

- one word -> one vector

we move to:

- one token in context -> one vector

This is much closer to how language actually works.

A careful way to say it is:

**The model represents a token using both the token itself and the surrounding sequence.**

That means meaning is no longer treated as fixed.
It is constructed from context.

---

## 4. High-Level Transformer Idea

The transformer is the architecture that made this practical at scale.

At a high level, a transformer does the following:

1. turns each input token into an initial vector
2. adds information about token position
3. repeatedly updates each token vector using information from other visible tokens in its context window
4. produces output vectors that are context-sensitive

This is the central pattern.

At the start, the model knows:

- which token it is
- where it appears

After processing, the model also knows:

- what other tokens surround it
- which parts of the sentence are relevant to it
- how its role changes in this specific context

So the transformer is not just storing word meanings.
It is building **context-aware token representations**.

This is why transformers are so important for embeddings.

---

## 5. Token Embeddings: The Starting Point

A transformer still begins with a familiar idea:
tokens must be converted into vectors.

### 5.1 Tokens, not always full words

In practice, transformer models usually work with **tokens**, which may be:

- full words
- parts of words
- punctuation marks
- special symbols

Examples:

- "playing" might be one token in one tokenizer
- or it might be split into smaller pieces

This matters because the model's basic units are token embeddings, not necessarily clean dictionary words.

---

### 5.2 Initial token lookup

Each token starts with a learned vector from an embedding table.

Very roughly:

input_representation = token_embedding + positional_information

At this stage, the token embedding is still mostly static.
The vector for a token ID is looked up from a table.

This is a useful simplification.
Different transformer families inject positional information in different ways.

So if we stop here, we do not yet have contextual meaning.

The contextual part appears later, when the model updates these vectors using the whole sequence.

---

### 5.3 Why this still helps

Even though transformers become contextual, they do not throw away the old idea of learned embeddings.

They keep it as the first layer:

- token identity gives a starting representation
- context transforms that representation into something more specific

So token embeddings are the raw material.
The transformer layers refine them.

---

## 6. Positional Information: Why Order Must Be Added

A token embedding alone does not tell us where a token appears.

That is a problem because order matters.

Compare:

- "dog bites man"
- "man bites dog"

If we only know which tokens are present, the two sentences look too similar.

So the model needs some signal about position.

### 6.1 Intuition

Positional information tells the model things like:

- this token comes early
- this token comes after another token
- this token is near the end
- these two tokens appear in a particular order or relative arrangement

Without that information, the model would see the sentence more like an unordered set than a sequence.

---

### 6.2 What matters for intuition

You do not need the exact positional formulas here.

The important idea is simpler:

- token embeddings tell the model what the token is
- positional information tells the model where the token is

Together, they let the model represent both identity and order.

This is essential because meaning often depends on arrangement, not just membership.

---

## 7. Context Mixing: How Tokens Influence Each Other

Now we reach the most important step.

A transformer repeatedly lets token representations interact.

That means each token vector is updated using information from other tokens in the same sequence.

Example:

- in "the bank approved the loan", nearby words push "bank" toward the finance meaning
- in "the fisherman sat on the bank", nearby words push "bank" toward the river meaning

The same token starts from a similar lookup vector, but ends with a different contextual representation.

---

### 7.1 Intuition without attention math

The standard mechanism behind this is called **attention**.
We do not need the equations here.

At a high level, attention means:

- each token can look at other visible tokens
- the model decides which other tokens matter more
- information from relevant tokens is mixed into the current token representation

Which tokens are visible depends on the model design.
Some models can use both left and right context, while causal language models can only use earlier tokens.

So the representation of a token becomes a summary of:

- the token itself
- the most relevant surrounding tokens
- the relationships learned by the model

That is the core intuition.

---

### 7.2 Why repeated layers matter

This does not happen only once.

A transformer stacks many layers.
After each layer, token vectors become more context-aware.

Early layers may capture simpler patterns such as:

- local word relationships
- nearby syntax
- phrase structure

Later layers may capture more abstract patterns such as:

- semantic role
- entity identity
- broader sentence meaning

You do not need to think of these layers as perfectly separated by function.
The important point is that representation becomes richer over depth.

---

### 7.3 A useful mental model

A practical mental model is:

- start with token identity
- add position
- repeatedly let tokens exchange information
- end with context-sensitive token vectors

This is enough to understand why transformer embeddings work better than static word vectors.

---

## 8. Output Embeddings: What the Model Produces

After several layers of context mixing, the model produces an output vector for each token position.

These output vectors are the main source of transformer embeddings.

### 8.1 Contextual token outputs

For the sentence:

- "the bank approved the loan"

the output vector for:

- "bank"

contains information not just about the token "bank", but also about:

- "approved"
- "loan"
- the structure of the sentence

So this output vector is a contextual token embedding.

It is different from the raw token lookup vector at the input.

---

### 8.2 From token outputs to sentence embeddings

Many practical embedding systems need one vector for the whole sentence, not one vector per token.

There are several common ways to get that:

- use a special summary token representation
- average the final token vectors
- pool token vectors with another learned method

The details vary across models, but the idea is consistent:

- transformer layers create context-aware token outputs
- a pooling step turns them into one vector for the whole text

This connects directly to Chapter 5.

Earlier, we discussed averaging static word embeddings.
Now the sentence vector can be built from token vectors that already know their context.

That is a major improvement.
In practice, retrieval systems usually use pooled text embeddings or specialized transformer-based embedding models rather than raw per-token outputs.

---

### 8.3 Output embeddings in language modeling

In some language models, the final representation at a position can also be used to predict tokens.

Very roughly:

- in causal language models, the hidden state at position i is used to score token i+1
- in masked language models, the representation at a masked position is used to score the masked token

This prediction step often involves an output projection and softmax layer.
In some models, that output matrix is tied to the input embedding table, but not always.

You do not need the implementation details here.
The practical point is that transformers use vector representations both:

- internally, to encode context
- at the output, to score or predict tokens

So embeddings are not just an input trick.
They are part of the whole model.

---

## 9. How Transformer Embeddings Differ from Word2Vec

This comparison is important because Word2Vec introduced many of the ideas we use today.

### 9.1 One vector per word vs one vector per token occurrence

Word2Vec:
- usually one vector for each word type

Transformer:
- one context-dependent output vector for each token occurrence

This is the biggest conceptual difference.

---

### 9.2 Local prediction vs deep contextual encoding

Word2Vec learns from local context windows and simple prediction tasks.

Transformer models build representations by processing the available context through multiple layers of context mixing.

So the transformer does more than say:

- which words often appear nearby?

It also models:

- how words interact in this sentence
- how roles change with context
- which parts of the sequence matter for each token

---

### 9.3 Static lookup vs dynamic update

Word2Vec embedding for "bank":
- same vector everywhere after training

Transformer representation for "bank":
- changes from sentence to sentence

This makes transformer embeddings far more useful for ambiguity and compositional meaning.

---

### 9.4 Better sentence representations

Word2Vec gives good word-level vectors, but sentence vectors often require extra heuristics such as averaging.

Transformers naturally produce contextual token outputs, which can then be pooled into sentence embeddings.

This usually gives better sentence-level behavior because the token representations already encode interactions among words.

---

### 9.5 Cost difference

Word2Vec is much smaller and cheaper.

Transformers are more powerful, but they usually require:

- more parameters
- more compute
- more memory
- more careful deployment choices

So newer does not mean free.
It means better quality at higher cost.

---

## 10. Practical Implications

Transformer embeddings changed practical NLP because they improve both representation quality and downstream usefulness.

### 10.1 Better handling of ambiguity

The same surface word can map to different vectors in different contexts.

Examples:

- "Java" in a travel article
- "Java" in a programming tutorial

This can improve similarity and retrieval, especially for ambiguous terms.

---

### 10.2 Better sentence and document embeddings

Because token vectors are contextual before pooling, transformer-based embedding models often produce stronger sentence embeddings than simple averages of static embeddings.

This improves tasks such as:

- semantic search
- retrieval
- clustering
- classification
- reranking

---

### 10.3 Better transfer to many tasks

A pretrained transformer can often be reused across many applications.

Instead of training everything from scratch, we can often:

- use pretrained embeddings directly
- fine-tune the model
- use a specialized embedding model built from a transformer backbone

This makes development faster and usually more accurate.

---

### 10.4 Word meaning is no longer isolated

Earlier models encouraged the idea that meaning lives inside a word vector.

Transformers shift that view.

A token representation is partly about the token itself, but also about:

- its neighbors
- sentence structure
- learned language patterns

This is closer to real language use.

---

### 10.5 Retrieval becomes more semantic

This point is especially important for the next chapter.

With static methods, similarity often depends heavily on word overlap.

With transformer-based embedding models, two texts can be close even if they use different wording, as long as their contextual meaning is similar.

Example:

- "how do I reset my password"
- "I cannot log in and need to change my account password"

These texts share some words, but the main benefit is deeper semantic matching rather than exact token overlap.

---

## 11. Limitations of Transformer Embeddings

Transformer embeddings are powerful, but they are not magic.

### 11.1 They are more expensive

Compared with Word2Vec or plain averaging, transformer models usually need much more:

- computation
- memory
- latency budget

This matters in production systems.

A better embedding is only useful if the system can afford to generate and store it.

---

### 11.2 They still depend on training data

Transformers learn from corpora, not from objective truth.

So they still inherit:

- domain bias
- social bias
- historical bias
- out-of-domain weakness

If the training data is narrow, the embeddings reflect that narrowness.

---

### 11.3 Context helps, but does not solve everything

A contextual vector is better than a static one, but it is still a compressed representation.

High similarity between two embeddings does not automatically mean:

- same truth value
- same intent in every task
- logical entailment
- factual correctness

Embedding similarity is useful, but it is not full reasoning.

---

### 11.4 Sequence length is limited

Transformers process a finite input window.

If important information lies outside that window, the model may miss it.

This becomes important for long documents, where chunking strategies are often necessary.

---

### 11.5 Chunk boundaries still matter

Transformer embeddings are contextual, but their context is still limited to the text the model actually sees.

This creates an important practical point:

**A transformer can only use or encode context that is inside the chosen chunk or window.**

If a chunk begins after an important heading, or ends before an important exception, the model cannot recover that missing structure from that chunk alone.

Example:

- a paragraph says "approval is required within 30 days"

If the heading "Travel Reimbursement" was left out of the chunk, the contextual model still sees only the smaller fragment.

So transformer embeddings improve local context handling, but they do not remove the need for careful chunk design.

---

### 11.6 Why this matters for retrieval systems

This is especially important in retrieval and RAG pipelines.

A common misunderstanding is:

- "because the model is contextual, chunking matters less"

That is wrong.

Contextual models help inside the visible span.
But they still depend on:

- chunk boundaries
- token limits
- preserved headings
- nearby explanatory text
- whether the right section was included at all

So contextual embeddings reduce some earlier problems, but they do not solve ingestion and chunking mistakes.

---

### 11.7 Tokenization still matters

Because models operate on tokens or subword pieces, behavior depends partly on tokenization choices.

Rare words, code identifiers, domain terms, and spelling variation can all be affected by how text is split.

So even contextual models still depend on preprocessing and vocabulary design.

---

### 11.8 Sentence embeddings are not automatic perfection

Not every transformer hidden state is automatically a good sentence embedding.

In practice, embedding quality depends on:

- model architecture
- training objective
- pooling method
- domain match

This is why models trained specifically for embedding tasks often outperform general language models used without adaptation.

---

## 12. A Practical Comparison with Earlier Chapters

This chapter connects directly to the previous ones.

Chapter 3:
- Word2Vec learns static word vectors from local prediction

Chapter 4:
- geometry helps us compare embeddings

Chapter 5:
- sentence embeddings require a useful way to build one vector for larger text

This chapter adds the missing improvement:

- token representations can be contextual before we compare or pool them

So the progression is:

- count words
- learn static word vectors
- compare them geometrically
- build sentence vectors
- make token and sentence representations context-sensitive with transformers

This is why transformer embeddings became the foundation of modern NLP systems.

---

## 13. Summary

Static embeddings are useful, but they fail when one word has multiple meanings or when sentence interpretation depends strongly on context. Transformer embeddings solve this by producing context-sensitive vectors for token occurrences rather than one fixed vector per word type. A transformer begins with token embeddings, adds positional information, and then repeatedly updates each token representation using information from other tokens in the sequence. The final output vectors therefore encode both token identity and context. Compared with Word2Vec, transformers provide much richer representations and much better sentence-level behavior, but they also require more computation and still inherit limits from training data, tokenization, and finite context windows.

---

## 14. What Comes Next

Now that we have context-sensitive embeddings, we can use them for one of the most important practical NLP tasks:

- retrieving relevant text from a large collection

In the next chapter, we will study:

- retrieval with embeddings
- query and document vectors
- similarity search in practice
- why embedding quality matters for search systems

In practice, retrieval usually works with one pooled embedding per query or document, often produced by a transformer-based embedding model.
Transformer embeddings give us the representation.
The next chapter shows how to use that representation to find useful information.

---

## 15. Output of Chapter

Reader understands:

- why static embeddings are limited
- what contextual meaning means
- how transformers build context-aware token vectors
- why positional information is needed
- how context mixing changes token representations
- how transformer embeddings differ from Word2Vec
- what practical benefits and limitations remain
