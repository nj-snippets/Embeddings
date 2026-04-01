# Running Summary

Purpose:
- Keep a compressed 10-15 line summary after each completed chapter.
- Reuse these summaries in future chapter prompts.

## Chapter 1 - Language Modeling
- Language modeling estimates the probability of token sequences.
- Core objective: assign higher probability to plausible text.
- Chain rule decomposes sequence probability into conditional factors.
- Direct full-context modeling is expensive and sparse.
- Markov assumptions approximate context with limited history.
- N-gram models use counts of contiguous token windows.
- Maximum likelihood from counts works with enough data.
- Data sparsity causes many valid sequences to get zero probability.
- Smoothing redistributes probability mass to unseen events.
- Backoff/interpolation mix higher-order and lower-order estimates.
- Trigram models improve local fluency but still miss long-range meaning.
- Vocabulary size and context explosion limit count-based methods.
- These limits motivate distributed representations and embeddings.

## Chapter 2 - From Counting to Meaning
- N-gram models depend on exact observed counts and cannot cover language diversity.
- Data sparsity causes unseen but valid word combinations to receive zero probability.
- Count-based models do not generalize across similar words.
- Words are treated as unrelated discrete symbols instead of related concepts.
- Fixed n-gram windows ignore important long-range context.
- Increasing n increases combinatorial complexity and data requirements.
- One-hot vectors convert symbols to numbers but preserve no semantic similarity.
- In one-hot space, all distinct words are equally distant.
- Embeddings introduce dense learned vectors with shared statistical structure.
- Distributional idea: words in similar contexts should have similar vectors.
- Learned similarity supports better estimates for unseen combinations.
- Embeddings enable compact representations and stronger context modeling.
- This conceptual shift leads from counting models to neural language models.

## Chapter 3 - Learning Word Embeddings
- Word2Vec learns embeddings from local prediction tasks rather than manual design.
- Context windows define which nearby words count as training context.
- CBOW predicts a center word from nearby context words.
- Skip-gram predicts nearby context words from a center word.
- Training starts from random vectors and adjusts them to improve context prediction.
- Similar contexts produce similar update patterns, which often makes vectors similar.
- Full softmax over the whole vocabulary is expensive at scale.
- Negative sampling uses positive and sampled negative pairs as a cheaper training objective.
- Learned embeddings capture distributional regularities, not dictionary-style meaning.
- Nearby words may reflect similar meaning, topic, or syntactic role.
- Corpus choice strongly shapes the learned embedding space.
- Word2Vec is useful but limited by one-vector-per-word behavior and local context.
- These limits motivate studying geometry and later contextual models.

## Chapter 4 - Geometry of Embeddings
- Embeddings can be treated as points in a high-dimensional vector space.
- Distance and similarity are related but not identical concepts.
- Dot product mixes directional alignment with vector magnitude.
- Cosine similarity normalizes for length and focuses on directional alignment.
- For normalized vectors, cosine and dot product produce the same ranking.
- Cosine is often a strong default for static embedding comparison.
- Nearest neighbors reveal local structure in the embedding space.
- Neighbors often reflect relatedness, usage, topic, or syntactic role rather than strict synonymy.
- Embeddings often show cluster-like local neighborhoods rather than clean categories.
- Some simple relations can appear as approximate directions in the space.
- Analogy behavior is interesting but limited and should not be exaggerated.
- Failure modes include ambiguity, frequency effects, corpus bias, hubness, and high-dimensional effects.
- Geometry is useful, but it does not provide full context-sensitive meaning.

## Chapter 5 - Sentence and Document Embeddings
- Many NLP tasks require one vector for a sentence, query, paragraph, or document.
- Simple averaging combines word vectors into a text vector with no extra training.
- Averaging works surprisingly well for short text and coarse semantic matching.
- Plain averaging ignores word order, negation, syntax, and unequal word importance.
- Weighted averaging improves baselines by emphasizing informative words.
- Learned sentence embeddings train directly for sentence-level similarity or matching.
- Modern sentence embeddings often rely on contextual token representations plus pooling.
- Context matters more at the sentence level because token meaning depends on neighbors.
- Short texts may work well with simple methods when wording is clear and focused.
- Long texts are harder because one vector can blur multiple topics and details.
- Document structure often carries meaning through titles, headings, lists, tables, and section boundaries.
- For long organizational text, preserving and using structure matters as much as embedding the raw text.
- Strong document systems often use multiple representation levels such as document, section, and paragraph.
- Better sentence embeddings improve retrieval and ranking, but remain lossy and task-dependent.
- This leads naturally to transformer-based contextual embeddings.

## Chapter 6 - Transformer Embeddings
- Static embeddings fail because one word type may have multiple meanings across contexts.
- Contextual embeddings represent token occurrences, not only word types.
- Transformers start from token embeddings plus positional information.
- Positional signals let the model distinguish order and relative arrangement.
- Transformer layers repeatedly mix information from other visible tokens in context.
- This produces context-sensitive token representations that change by sentence.
- Pooled transformer outputs can produce stronger sentence embeddings than static averages.
- Word2Vec learns one vector per word type; transformers produce one vector per token occurrence.
- Transformer embeddings usually handle ambiguity and composition better than static embeddings.
- Better semantic retrieval often comes from transformer-based embedding models adapted for retrieval.
- Contextual models only use the context inside the chosen chunk or window.
- Good transformer embeddings still depend on chunk boundaries, preserved headings, and token limits.
- Transformers still have limits: cost, finite context windows, tokenization issues, and domain dependence.
- Context improves representation quality, but does not guarantee reasoning or factuality.
- These embeddings become the basis for modern retrieval systems.

## Chapter 7 - Similarity Search and Retrieval
- Retrieval with embeddings is nearest-neighbor search over query and document vectors.
- Dense retrieval searches by vector similarity rather than exact keyword overlap alone.
- Cosine similarity emphasizes direction; dot product mixes direction and magnitude.
- If vectors are normalized, cosine and dot product become equivalent for ranking.
- Exact brute-force search is simple and useful as a strong baseline.
- At scale, brute-force search becomes expensive in latency and compute.
- ANN methods trade exactness for faster search over large collections.
- Common ANN families include coarse partitioning, graph search, and vector compression.
- Indexes reduce the search space before finer scoring.
- Vector databases add storage, metadata, APIs, filtering, and operational support around indexes.
- Retrieval quality depends strongly on what unit is stored: document, section, paragraph, chunk, or sentence.
- Metadata such as titles, headings, version, source, and visibility labels helps preserve meaning and operational correctness.
- Parent-child retrieval helps combine precise matching with larger contextual expansion.
- Retrieval quality depends on the full pipeline: embeddings, metric, chunking, and index settings.
- Retrieval returns a candidate set; later stages improve the ordering.

## Chapter 8 - Ranking and Reranking
- Retrieval and ranking solve different problems in a search pipeline.
- First-stage retrieval is usually tuned for candidate-set recall.
- Ranking improves quality near the top of the result list.
- Precision@k and recall@k describe different evaluation goals.
- Bi-encoders encode query and document separately and support efficient large-scale retrieval.
- Cross-encoders score query-document pairs jointly and usually rank more accurately.
- The common pipeline is: retrieve broadly, then rerank carefully.
- A reranker can only reorder candidates that retrieval already found.
- Larger candidate sets can improve recall but increase latency and cost.
- Strong ranking often needs more than raw semantic similarity.
- Useful ranking signals include headings, document titles, version, document type, and other metadata when the system uses them.
- Semantically related but structurally wrong chunks often outrank exact answers if ranking ignores context and metadata.
- Ranking still needs metadata constraints, exact matching, and domain-aware tuning.
- Reranking improves quality, but does not eliminate ambiguity or missing-evidence problems.
- These stages lead directly into RAG, where retrieved passages guide generation.

## Chapter 9 - Retrieval-Augmented Generation
- RAG combines retrieval with language-model generation.
- The pipeline is: query, retrieval, context building, prompt construction, generation.
- RAG helps because model memory is not the same as a reliable external database.
- Retrieval usually works over chunks rather than full long documents in many practical QA systems.
- Chunking strategy strongly affects what can be found and how well it fits into context.
- Good chunks preserve more than raw text: headings, source structure, and nearby scope often matter.
- Tables, lists, code, and procedures need structure-aware chunking rather than flat text slicing.
- Parent-child and hierarchical retrieval help combine exact matching with larger contextual recovery.
- Many systems use reranking and filtering before final context selection.
- Context building chooses which evidence enters the prompt and in what order.
- The best retrieval unit is not always the best generation unit; context often has to be reconstructed after retrieval.
- Good context assembly preserves scope, version, exceptions, and nearby definitions, not only topical similarity.
- Deduplication and diversity matter because repeated chunks waste prompt budget and reduce evidence coverage.
- Common failure modes include wrong retrieval, missing context, hallucination, and context overload.
- RAG reduces hallucination risk, but grounded behavior is a system property, not a single trick.

## Chapter 10 - Debugging and Optimization
- A working retrieval or RAG pipeline can still fail badly in practice.
- Debugging starts by locating which stage failed: data, retrieval, ranking, context, or generation.
- Retrieval can fail because data is missing, embeddings mismatch the task, or ranking is too weak.
- ANN recall loss and small candidate cutoffs are different failure sources.
- Domain mismatch and task mismatch often show up as topically related but weak results.
- Chunk size and chunk boundaries strongly affect whether evidence can be retrieved.
- Many failures begin during ingestion, before the embedding model sees the text.
- Lost headings, damaged tables, broken lists, OCR errors, and stale duplicates can all appear later as retrieval problems.
- Debugging should inspect what was stored, not only what was retrieved.
- Query rewriting can help retrieval, but bad rewriting can remove critical constraints.
- Rankers fail when they ignore exact constraints or when retrieval missed the right candidate.
- Offline metrics such as recall@k, precision@k, MRR, and nDCG support systematic evaluation.
- Manual inspection is needed to understand why results fail.
- Good optimization is iterative, controlled, and careful not to overfit one eval set.
- Offline and online metrics can disagree, so both matter.

## Chapter 11 - Production Considerations
- Production systems optimize the whole pipeline, not only one model.
- Latency, throughput, cost, freshness, and monitoring shape deployment choices.
- Better accuracy often costs more time through deeper pipelines and stronger models.
- Total latency follows a critical path that may include queueing, batching, and retries.
- Exact indexes are simple baselines; ANN indexes trade exactness for speed, and memory effects depend on index type.
- Metadata filtering and access control are correctness requirements, not only efficiency features.
- Hybrid retrieval often combines dense and lexical signals, usually with fusion or reranking.
- Caching can reduce cost and latency, but invalidation and staleness are hard.
- Scaling involves sharding, replication, tiering, and multi-stage computation.
- Production cost comes from inference, storage, retrieval infrastructure, and maintenance.
- Production systems also need strong knowledge-base operations, not just fast query serving.
- Ingestion pipeline design, deduplication, versioning, deletes, reindexing, and source-of-truth sync directly affect retrieval quality.
- Trustworthy retrieval depends on freshness, synchronization, and operational discipline across the whole knowledge lifecycle.
- Monitoring must cover system health, quality drift, index freshness, and cost.
- Strong organizational knowledge systems come from representation, structure preservation, metadata, retrieval, ranking, evaluation, and operations working together.
