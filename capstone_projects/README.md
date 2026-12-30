# LogicMojo Capstone Projects

Five team projects designed for a 14-day sprint. Each requires public data, newly labeled data, an end-to-end ML pipeline, evaluation on untouched data, and a runnable pilot. Teams may use pretrained models and Colab/Kaggle GPUs. They must record model/data licenses and avoid publishing private recordings or personal data.

| Project | Core problem | Final pilot |
| --- | --- | --- |
| [1. Traffic video analytics](01_traffic_video_analytics/README.md) | Detect, track, and count vehicles crossing a line | Annotated video, event log, count report |
| [2. Restricted-zone safety alerts](02_restricted_zone_safety/README.md) | Detect and track people entering a marked zone | Zone-entry alerts and reviewable event log |
| [3. Multimodal product search](03_multimodal_product_search/README.md) | Retrieve products from an image plus text refinement | Search interface with ranked results |
| [4. Face verification pilot](04_face_verification_pilot/README.md) | Verify a consenting enrolled user, not identify everyone | Demo-vault unlock with audit and deletion controls |
| [5. Research paper to working explainer](05_paper_to_product_explainer/README.md) | Reproduce one narrow paper idea and explain it honestly | Published article plus interactive demo |

## Day-one data budget

| Project | Small starting download |
| --- | --- |
| 1. Traffic | One direct 39.5 MB vehicle-video-and-label ZIP. |
| 2. Safety | Two roughly 15 MB MOT17 videos plus a 10 MB labels ZIP. |
| 3. Product search | 5.4 MB listings shard, 6.4 MB image-path table, then only selected thumbnails. |
| 4. Face verification | LFW via the documented loader (roughly 200 MB image archive), then consented pilot captures. |
| 5. Paper explainer | Depends on the selected paper; the SORT and CLIP routes reuse the small paths above. |

These downloads are **bootstrap data**, not sufficient training corpora or proof of generalization. Start with pretrained models and use the small public subsets to verify the pipeline. Evaluate on independent clips, scenes, capture sessions, or queries as each brief specifies; adjacent frames and near-duplicates are not independent examples. If a team fine-tunes a model, it must first collect substantially more diverse training data and keep the final holdout untouched. Report the sample counts and limits of any small pilot; do not claim production readiness from its score.

## Common rules

- Work in teams of 2-3. Budget approximately 40-60 team-hours across 14 days.
- You are encouraged to use AI tools and assisted coding throughout the project. Your team remains fully responsible for the code, data handling, experiments, and claims it submits. Understand and verify everything you use: during the presentation, every team member should be able to explain the system's key decisions, demonstrate how it works, and answer questions about the implementation and results.
- Freeze model choices and thresholds before inspecting the final holdout results. Do not report validation scores as test scores.
- A baseline, at least two measured improvements or ablations, error analysis, and a fresh-input smoke test are required. Project 5 specifies a paper-appropriate comparison instead.
- Show the complete path from input validation and data provenance to inference, evaluation, user-facing output, and operational monitoring.
- Use only data you have the right to collect and process. Do not commit private raw footage, biometric images, credentials, or large dataset archives.
- Use the small official-data path in each brief first. Teams do **not** need ABO's 3 GB image archive, MOT17's 5.5 GB frame archive, or the AI City/UA-DETRAC Google Drive files to begin. Larger downloads are optional extensions.
- Access checked on 30 December 2026: the 39.5 MB Zenodo vehicle archive was downloaded and its fixed-camera clip and tracking labels inspected; two MOT17 sequence-video links responded and one downloaded video matched the official labels' frame count; ABO metadata shards and a resolved individual product image responded. LFW image and pair-label endpoints passed small byte-range download checks. Teams should still verify the links when their sprint starts and record source licenses.

These are participant briefs, not starter notebooks. Each README states its own targets, split rules, metrics, deliverables, and schedule. No brief promises a particular accuracy score because the team-labeled holdout and operating conditions vary.
