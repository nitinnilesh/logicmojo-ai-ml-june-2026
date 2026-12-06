# Natural Language Processing

Live teaching materials from the NLP classes taught on 28-29 November and 5-6 December 2026.

## Lecture Materials

### Lecture 28 - NLP Basics - 28 November 2026

- `notebooks/28_nlp_basics_live.ipynb`
- `notes/28_nlp_basics_live_notes.pdf`
- Introduces text as machine-learning data through tokenization, normalization, vocabulary construction, count vectors, and document-term matrices.
- Covers unigrams, bigrams, trigrams, Bag of Words, TF-IDF, sparse representations, text-classification pipelines, stratified cross-validation, and error analysis.
- Compares Multinomial Naive Bayes, logistic regression, and linear SVM text classifiers.

### Lecture 29 - Character-Level Language Modelling - 29 November 2026

- `notebooks/29_character_level_language_modelling_live.ipynb`
- Builds a character-level language model from scratch using a large collection of Indian names.
- Covers character vocabularies, boundary tokens, count-based bigrams, smoothing, sampling, negative log-likelihood, and the uniform baseline.
- Reimplements the bigram model as a neural network using one-hot inputs, logits, cross-entropy, and gradient descent.
- Extends the model using character embeddings and a context-window MLP, then explores temperature-controlled generation, test loss, uniqueness, and novelty.

### Lecture 30 - Word Embeddings - 5 December 2026

- `notebooks/30_word_embeddings_live.ipynb`
- `notes/30_word_embeddings_live_notes.pdf`
- Builds distributional word representations from a small, interpretable corpus.
- Covers context windows, Skip-Gram training pairs, co-occurrence matrices, cosine similarity, and trainable embedding lookup tables.
- Implements a full-softmax Skip-Gram model in PyTorch, inspects gradients and nearest neighbors, and visualizes learned embeddings using PCA.

### Lecture 31 - Sequence Models and Vanilla RNNs - 6 December 2026

- `notebooks/31_sequence_models_rnn_live.ipynb`
- `notes/31_sequence_models_rnn_live_notes.pdf`
- Builds one vanilla-RNN state update directly from its input, recurrent weights, bias, and `tanh` activation.
- Reuses the same cell across an ordered sequence and demonstrates that reversing the inputs changes the final hidden state.
- Reproduces the scratch recurrence with `torch.nn.RNN` using copied weights and inspects gradients through intermediate hidden states.

## Topics Covered

- Text cleaning, tokenization, normalization, and vocabulary construction.
- Bag of Words, n-grams, document-term matrices, and TF-IDF.
- Classical machine-learning pipelines for text classification.
- Evaluation using stratified cross-validation, held-out testing, and mistake analysis.
- Autoregressive next-character prediction and character-level language modelling.
- Count-based and neural bigram models.
- Negative log-likelihood, cross-entropy, embeddings, and context windows.
- Temperature-controlled sampling and generated-output inspection.
- Distributional word representations, context windows, and co-occurrence statistics.
- Skip-Gram with full softmax, trainable embeddings, cosine similarity, and PCA visualization.
- Sequence order, hidden states, recurrent parameter sharing, and vanilla-RNN forward computation.
- PyTorch RNN outputs and gradient flow through recurrent state updates.
