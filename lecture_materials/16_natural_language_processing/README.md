# Natural Language Processing

Live teaching materials from the NLP classes taught on 28-29 November, 5-6 December, 12-13 December, 19-20 December, and 27 December 2026.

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

### Lecture 32 - RNN Story Question Answering - 12 December 2026

- `notebooks/32_rnn_story_qa_live.ipynb`
- Builds a controlled story-question answering task in which an RNN must track people, objects, and locations through ordered events.
- Compares an orderless mean-embedding baseline with a vanilla RNN and tests exact counterfactual stories containing the same words in different orders.
- Inspects state updates, memory across increasing distractor distances, a failed prediction trace, and one-hop versus two-hop reasoning.

### Lecture 33 - LSTM and GRU - 13 December 2026

- `notebooks/33_lstm_gru_live.ipynb`
- `notes/33_lstm_gru_live_notes.pdf`
- Motivates gated recurrence through long-term dependencies and vanishing gradients, then introduces learned gates, LSTM memory, and the GRU alternative.
- Calculates an LSTM forward step from its input, previous hidden state, previous cell state, weights, and biases.
- Separates input, forget, candidate, and output computations, then verifies the handwritten LSTM result against PyTorch using copied parameters.

### Lecture 34 - Encoder-Decoder Architecture with Attention - 19 December 2026

- `notebooks/34_seq2seq_encoder_decoder_attention_live.ipynb`
- `notes/34_seq2seq_encoder_decoder_attention_live_notes.pdf`
- Builds an LSTM encoder-decoder system for translating structured Hinglish workplace requests into English.
- Compares a fixed-context sequence-to-sequence baseline with additive attention under the same training setup.
- Covers tokenization, vocabularies, padding, packed sequences, teacher forcing, greedy decoding, attention masking, and attention heatmaps.

### Lecture 35 - Transformer Architecture: Introduction - 20 December 2026

- `notebooks/35_transformer_architecture_intro_live.ipynb`
- `notes/35_transformer_architecture_intro_live_notes.pdf`
- Introduces Transformer sequence modelling through the Hinglish-to-English task used during the live class.
- Builds self-attention from queries, keys, values, scaled dot-product scores, softmax weights, and context vectors.
- Covers causal masking, positional encoding, the encoder-decoder Transformer, training, greedy decoding, and the importance of positional information.

### Lecture 36 - Transformer Coding with Samanantar - 27 December 2026

- `notebooks/36_transformer_samanantar_live.ipynb`
- Builds an end-to-end multilingual Transformer translation pipeline using English-to-Hindi and English-to-Marathi examples from Samanantar.
- Covers language tags, SentencePiece subword tokenization, padding and causal masks, positional encoding, encoder self-attention, decoder masked self-attention, and cross-attention.
- Implements the complete model with PyTorch `nn.Transformer`, trains it with shifted decoder targets, and evaluates translations using BLEU and chrF.
- Inspects generated translations and cross-attention alignments to connect the model's computations with its predictions.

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
- Story question answering, order sensitivity, distractor stress tests, and recurrent-state diagnostics.
- One-hop and two-hop sequence reasoning with controlled synthetic stories.
- Learned gates, LSTM cell memory, additive updates, and the GRU architecture.
- Handwritten LSTM forward computation and agreement with PyTorch recurrent layers.
- Sequence-to-sequence learning with LSTM encoders and decoders, teacher forcing, and greedy decoding.
- Additive attention, padding masks, alignment heatmaps, and comparison with a fixed-context bottleneck.
- Transformer queries, keys, values, scaled dot-product attention, causal masks, and positional encoding.
- Encoder-decoder Transformers for introductory Hinglish-to-English sequence transduction.
- Multilingual Transformer training with Samanantar, language tags, and SentencePiece subword units.
- BLEU and chrF evaluation, greedy translation, and cross-attention visualization.
