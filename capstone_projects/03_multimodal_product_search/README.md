# Capstone 3: Multimodal Product Search

**Duration:** 14 days  
**Team size:** 2-3 participants  
**Outcome:** A small catalog search pilot where a user supplies a product photo and a text refinement, then receives relevant ranked products.

## The assignment

A shopper sees an object and wants "something like this, but black" or "same type, smaller." Build a searchable catalog and a web interface or HTTP API accepting an image plus optional text. Return ranked product images, names, relevant attributes, and scores. Do not pretend a missing attribute is known. The pilot must work on an unseen query without editing a notebook.

Choose **one coherent product category** for the 14-day scope. Define what a relevant result means: same product type, visually similar enough, and satisfying any *verifiable* text constraint. "Same item" and "similar item" are different tasks. A color modifier is valid only when the color is visible or reliable catalog metadata exists. Do not claim support for price, availability, or size if your catalog lacks them.

## Data and labeling

### Public catalog

Use the [official Amazon Berkeley Objects (ABO) dataset](https://amazon-berkeley-objects.s3.us-east-1.amazonaws.com/index.html), licensed CC BY 4.0. For a fast start, download only [one 5.4 MB listings shard](https://amazon-berkeley-objects.s3.us-east-1.amazonaws.com/listings/metadata/listings_0.json.gz) and the [6.4 MB image-path table](https://amazon-berkeley-objects.s3.us-east-1.amazonaws.com/images/metadata/images.csv.gz). The checked shard has more than 600 `SHOES` listings with a main image, title, and color. Select **500-2,000 products** in one category; for this shard, a roughly 500-product shoe catalog is feasible. Join each listing's `main_image_id` to the CSV's `image_id`, then fetch only selected thumbnails from `https://amazon-berkeley-objects.s3.us-east-1.amazonaws.com/images/small/<path>`, where `<path>` is the CSV value. A resolved shoe image URL was checked. Cache the images locally and log failed downloads. **Do not download the 3 GB image archive** unless individual image URLs stop working; the official [image README](https://amazon-berkeley-objects.s3.us-east-1.amazonaws.com/images/README.md) notes that individual URLs may change. Attribute ABO and record any modifications.

Keep an item manifest containing the product ID, image path, chosen text fields, missing-field flags, and any near-duplicate/variant family. No customer data is required.

### Team-created query set

Make **at least 40 query images** photographed by the team from real, permitted objects or newly staged images that are *not exact copies of catalog images*. Aim for at least **10 distinct query objects** rather than many near-duplicate photos of one item. Write a natural-language refinement for at least half. For each query, pool top candidates from a simple image-only and text-only search plus a few random/hard negatives. Judge **at least 8 candidates per query** (at least 320 judgments overall) as `relevant`, `partly relevant`, or `not relevant`; add notes for disputed cases. Have two members independently judge at least 30 pairs and reconcile the guide.

Create a development query set and an untouched final query set of **at least 15 queries**, spanning several distinct objects. Keep all photos of the same object in one split. The searchable catalog remains fixed for both sets; this is a **query generalization** test, not a claim that candidate products were unseen during index construction. Do not tune on final query judgments. Document when a desired variant is absent from the catalog; an honest "no exact match" result is preferable to a fabricated one.

The 500-product catalog is an **index**, not 500 labeled training examples. Forty queries and a few hundred judgments support a teaching pilot, not training an image-text encoder from scratch or a precise estimate of search quality. Use a pretrained representation and simple ranking rules; report per-query outcomes and the final-query count so a high average score is not mistaken for broad generalization. Expand the query set across more objects and conditions if claiming an improvement beyond this pilot.

## Build the complete system

```text
catalog ingestion -> metadata cleanup -> image/text representations -> index
query photo + text -> validation -> retrieval -> constraint-aware ranking
                   -> product results + evidence of matched/missing attributes
```

Build an image-only baseline and a text-only baseline. The text-only baseline should use query text plus a short manually entered category description of the photo, because text alone cannot inspect the photo. Then build a fused image-plus-text ranking method. A pretrained multimodal embedding model is allowed; training one from scratch is not required. Add one further improvement or ablation such as metadata filters, a reranker, or explicit missing-attribute handling. Measure the effect rather than assuming fusion helps every query.

## Evaluation

Use the **same catalog** for every compared method, and rerank the same fully judged candidate pool per query when calculating metrics. Freeze the index, model, weights, and filtering rules before final evaluation. Map judgments to nDCG@5 **linear gains** as `relevant = 2`, `partly relevant = 1`, and `not relevant = 0`; calculate `DCG@5 = sum(gain_i / log2(i + 1))` for ranks `i = 1,...,5`, then divide by the ideal DCG for that pool. For binary Recall@5, count only `relevant` items as relevant; the denominator is the number of **known judged relevant items in that query's pool**, not all relevant products in the catalog. Average nDCG only over queries with a nonzero ideal DCG, and Recall only over queries with at least one `relevant` judgment; report those query counts and the zero-positive cases separately. Also report top-1/top-5 examples from the full-catalog search, text-constraint satisfaction on queries with a checkable constraint, and query latency on stated hardware. Explain the incompleteness of pooled judgments; do not score unjudged full-catalog results as irrelevant. If you use an exact-item metric, report it separately from similar-item relevance.

Break out results by image-only query, image-plus-color refinement, ambiguous objects, and missing metadata. Show at least five concrete retrieval failures and note whether the cause is representation, metadata, the catalog, or the ranking rule. Compare all baselines on the same final queries and labels.

## Pilot, submission, and schedule

The interface must accept a new photo and text refinement and return ranked catalog products with a clear no-result or uncertain state. Run a fresh team-supplied query after freezing the system and record results and latency. Describe catalog refresh, indexing time, model versioning, feedback collection, and how you would monitor relevance drift or missing-attribute errors.

Submit setup and data-access instructions, catalog/query manifests, annotation guide, split manifest, retrieval code, comparison table, evaluation and failure report, system diagram, license attribution, and a 5-8 minute live walkthrough. Do not commit bulk dataset archives or photos you lack permission to share.

| Days | Milestone |
| --- | --- |
| 1-2 | Fetch the small ABO metadata files and selected thumbnails; choose a category and relevance definition. |
| 3-4 | Build a filtered catalog, collect team photos, and label query results; seal final queries. |
| 5-6 | Implement image-only and text-only baselines. |
| 7-9 | Add multimodal ranking and one measured improvement; analyze errors. |
| 10-11 | Freeze configuration and evaluate untouched queries. |
| 12-13 | Package search pilot and run a fresh-query smoke test. |
| 14 | Verify clean setup and rehearse the walkthrough. |

## Review criteria (100 points)

| Area | Points | What reviewers will look for |
| --- | ---: | --- |
| Problem definition and data | 20 | Catalog provenance, query photos, complete judged pools, relevance guide, correct splits. |
| Working pipeline | 25 | Image-plus-text input, ranking, attribute handling, useful search results. |
| Evaluation and iteration | 25 | Fair baselines, stated metric mapping, measured improvement, untouched queries, failures. |
| Deployment readiness | 20 | Runnable search pilot, fresh-query test, latency, catalog/index refresh plan. |
| Communication and reproducibility | 10 | Setup, manifests, report, system diagram, walkthrough. |

No universal nDCG target applies across different categories and query sets. Keep similar-product relevance distinct from exact-item matching.
