# Natural Language Processing

Live teaching materials from the NLP classes taught on 28 and 29 November 2026.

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

## Topics Covered

- Text cleaning, tokenization, normalization, and vocabulary construction.
- Bag of Words, n-grams, document-term matrices, and TF-IDF.
- Classical machine-learning pipelines for text classification.
- Evaluation using stratified cross-validation, held-out testing, and mistake analysis.
- Autoregressive next-character prediction and character-level language modelling.
- Count-based and neural bigram models.
- Negative log-likelihood, cross-entropy, embeddings, and context windows.
- Temperature-controlled sampling and generated-output inspection.
