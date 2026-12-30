# Capstone 5: Research Paper to Working Explainer

**Duration:** 14 days  
**Team size:** 2-3 participants  
**Outcome:** A published, accessible article that explains one ML paper accurately, paired with a small interactive demonstration and a measured reproduction of **one central claim**.

## The assignment

An engineering team must decide whether a research idea is useful for a real problem. Choose **one** paper, study its method and figures, implement or adapt one bounded part, and publish an explanation a practitioner can follow. The final artifact is more than a summary: readers must be able to run a demo, inspect the data, see measured evidence, and understand where your reproduction differs from the paper. Do **not** claim to reproduce a paper's headline result unless you actually matched its dataset, protocol, and compute.

Choose from these verified paper-and-data routes, or propose a comparably scoped open paper and dataset by day 2:

| Route | Paper | Public data | Bounded claim to test |
| --- | --- | --- | --- |
| A: Tracking | [SORT](https://arxiv.org/abs/1602.00763) | [Two small MOT17 videos, detections, and labels](../02_restricted_zone_safety/README.md) | SORT association improves identity continuity over a simple greedy frame-to-frame IoU tracker on selected scenes. |
| B: Image-text | [CLIP](https://arxiv.org/abs/2103.00020) | [Selective ABO product catalog](../03_multimodal_product_search/README.md) | A pretrained joint image-text representation retrieves relevant products better than a simple text-only or image-only baseline for chosen queries. |
| C: Faces | [FaceNet](https://arxiv.org/abs/1503.03832) | [LFW pairs via scikit-learn](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.fetch_lfw_pairs.html) | Pretrained face embeddings separate genuine and impostor pairs better than a simple pixel-distance baseline. |

These routes use pretrained models or published algorithms and **small subsets**, not full-scale training. The SORT route needs only two roughly 15 MB MOT17 training videos and a 10 MB labels ZIP; use the same `det/det.txt` detections for the greedy baseline and SORT, and compare ID switches/fragmentation against `gt/gt.txt`. Do not split detector versions of one scene across train/test. The CLIP route can use one 5.4 MB ABO metadata shard, a 6.4 MB image table, and selected individual thumbnails. Neither the 5.5 GB MOT17 nor 3 GB ABO archive is required. LFW pairs are not a liveness dataset. Record access, licenses, selected subsets, weights, and version hashes in a data manifest.

## Required full pipeline

1. State a practical decision question and the exact claim you will test. Identify which claim is from the paper and which is your own hypothesis.
2. Acquire and clean the public data. Make a split by **independent unit**: scene for tracking, query object for product search, or official pair subset/capture identity for faces. Never tune on your final holdout.
3. Add a small team-annotated **stress set** that targets likely failures: at least **30 examples** with a written labeling guide. For SORT, label occluded crossings or short track fragments; for CLIP, label query-product relevance including attribute mismatches; for FaceNet, use only consented or otherwise legally usable face pairs and annotate failure conditions such as pose and lighting in addition to genuine/impostor status. Two team members independently check at least 10 annotations. If personal face data cannot be collected ethically, annotate a stress subset from public LFW pairs and clearly mark it as *curated public data*, not newly collected personal data. Keep stress examples separate from model tuning.
4. Build a simple baseline, then reproduce one central method component and at least one controlled ablation. Freeze settings before public and stress-set final scoring.
5. Evaluate with a metric matched to the claim: ID continuity/association errors for tracking; nDCG@5 or judged-pair ranking for retrieval; ROC/AUC and FAR/FRR counts for verification. Report public and stress-set results separately and show at least five concrete failures. Never infer production safety from a small study.
6. Deploy the explanation as a public web article with an interactive demo or runnable example. The demo can use precomputed, non-sensitive examples if live inference is too costly. Test one fresh example and record its outcome and latency.

## What the article must contain

- A one-paragraph problem statement and a plain-language description of the paper's central idea.
- A source link, citation, paper version, and a "what we reproduced / did not reproduce" box.
- Original, clearly labeled redraws of the key method diagram and at least one important figure or result. Explain the axes, denominators, and what the figure supports. Credit the paper; do not paste its figures or long text without permission.
- A small worked example or calculation, an architecture/data-flow figure, a baseline comparison, one ablation, and an honest limitations section.
- Dataset/model provenance, split and evaluation details, reproducibility instructions, and an interactive example that works for a reader.

Avoid cherry-picking only successful outputs. The article should make an engineer more capable of deciding **when not to use** the method.

## Submission and schedule

Submit the article URL, code repository, one-command demo, data/label manifests, experiment table, evaluation report, five failure examples, system diagram, deployment and monitoring notes, and a 5-8 minute presentation. Provide a short bibliography and credit for any licensed media. Do not publish private face data or large dataset archives.

| Days | Milestone |
| --- | --- |
| 1-2 | Select paper, claim, data, license, metric, and feasibility; verify a sample download. |
| 3-4 | Read and outline the paper; curate and annotate the stress set; lock the split. |
| 5-6 | Build baseline and first end-to-end demo. |
| 7-9 | Reproduce bounded method, run one ablation, analyze failures. |
| 10-11 | Freeze and score final sets; redraw figures and draft article. |
| 12-13 | Publish article/demo and run fresh-example smoke test. |
| 14 | Check citations, clean setup, accessibility, and presentation. |

## Review criteria (100 points)

| Area | Points | What reviewers will look for |
| --- | ---: | --- |
| Problem definition and data | 20 | Precise paper claim, source/data rights, annotated stress set, independent split. |
| Working pipeline | 25 | Faithful bounded reproduction, baseline, runnable demonstration. |
| Evaluation and iteration | 25 | Controlled ablation, suitable metrics, public/stress results, honest failures. |
| Deployment readiness | 20 | Published accessible article/demo, fresh-example test, reproducibility and monitoring. |
| Communication and reproducibility | 10 | Accurate explanations, original credited diagrams, citations, setup, walkthrough. |

The paper's headline benchmark is **not** the minimum score for a classroom-scale reproduction. State clearly what was and was not reproduced.
