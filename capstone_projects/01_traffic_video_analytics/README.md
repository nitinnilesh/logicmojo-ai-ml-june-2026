# Capstone 1: Traffic Video Analytics

**Duration:** 14 days  
**Team size:** 2-3 participants  
**Outcome:** A working pilot that detects, localizes, and tracks vehicles in fixed-camera road video, then counts each vehicle once when it crosses a configured line.

## The assignment

A traffic operations team has roadside footage but no reliable vehicle counts. Build a system that accepts an unseen video and counting line, then produces an annotated video (boxes, IDs, line, running counts), one CSV event per crossing, a count report by direction and class, and a short failure review. A web interface or HTTP API must run on a **new fixed-camera clip** without code edits; a command-line runner may supplement it. GPU training is allowed, but demonstrate inference in your pilot environment.

## Scope and definitions

- Use a **stationary camera** and define both crossing directions. Count each physical vehicle at most once per direction per clip, even if its track ID changes.
- Distinguish **light vehicles** (cars/vans) from **heavy vehicles** (buses/trucks), or justify a narrower taxonomy. State whether motorcycles and bicycles count.
- Document stopped, reversing, occluded, and already-past-line cases. Cross-camera identity and speed are optional, not required.

## Data you must use

### Existing labeled data

Start with the [39.5 MB direct ZIP](https://zenodo.org/api/records/18195750/files/Vehicle_Tracking.zip/content) from this [Zenodo dataset record](https://zenodo.org/records/18195750), under CC BY 4.0. Its `AICC22-Custom` folder contains a 20-second, 10-FPS fixed-camera road video and frame/track/box labels. Use that sequence for a first detection/tracking check; it does **not** supply ready-made line-crossing events or a complete vehicle-class taxonomy. Label crossings and any class labels needed for your public-clip evaluation yourself. The `VNTraffic` folder is optional and has a different class mix.

The 20-second clip is a **pipeline smoke test**, not a detector-training set or a credible estimate of performance across cameras. Use a pretrained detector/tracker for the baseline. If you fine-tune, gather substantially more labeled footage from independent scenes and compare against the frozen pretrained baseline; extracting more adjacent frames from this clip does not create independent training examples. Treat the team-labeled clips below as a small pilot evaluation, not a production benchmark.

The larger [AI City Challenge 2021 Track 1](https://www.aicitychallenge.org/2021-track1-download/) and [UA-DETRAC](https://sites.google.com/view/daweidu/projects/ua-detrac) datasets are optional extensions, **not prerequisites**. Their linked downloads use Google Drive; do not spend the first sprint days waiting for them. You may use pretrained weights. Record source, sequence, weights, version, license, filtering, and class mapping in a manifest. If the Zenodo file becomes unavailable, document that and select another legally usable public vehicle-video source.

### Newly labeled data

Label permitted footage from a safe, stationary viewpoint: **at least 8 clips** of roughly 30-90 seconds, **2 distinct scenes or camera positions**, **50 real crossing events** in total, and some difficult non-crossings. Collect more footage if traffic is sparse. Divide it as follows:

- **Development/adaptation:** Up to 4 clips. Label 50-100 selected frames with vehicle boxes to diagnose localization; that alone is not a detector fine-tuning set. Label crossing events for counting-rule development.
- **Final holdout:** At least 4 entire clips, including a different scene or camera position where feasible. Plan for at least **15 true crossings** across these clips and include a zero-crossing clip to test false counts. Label **all countable crossing events**. If the reserved clips do not contain enough events, collect more before scoring rather than moving clips based on model predictions. Do not inspect model predictions on these clips while tuning thresholds, model settings, or line rules.

Keep repeated recordings of a scene and near-duplicate frames in one split; never randomly split adjacent frames.

### Annotation protocol

Write an annotation guide defining classes, ambiguous labels, line placement, the vehicle anchor point (for example, box bottom-center), direction, event time, and treatment of stopping, reversing, occlusion, and near-crossings.

Your event labels should contain at least `clip_id`, `vehicle_id_within_clip`, `crossing_time_seconds`, `direction`, `vehicle_class`, and `annotation_notes`. Save the counting-line coordinates for each clip separately. For selected detection frames, record `clip_id`, `frame_number`, `vehicle_id_within_clip`, `class`, and bounding-box coordinates.

Two members must independently label **one clip**, reconcile event disagreements, and update the guide.

Do not publish identifiable people, faces, or plates without permission. If videos cannot be shared, provide labels and a collection manifest plus a separate permitted demo clip.

## System pipeline

Design and implement the complete path:

```text
video input -> input validation -> frame decoding -> vehicle detection
            -> localization -> tracking -> crossing-event logic
            -> annotated video + event CSV + count report
```

Validate file type, length, frame rate, and line coordinates; handle empty roads and zero crossings. Keep model and counting settings in configuration.

Start with a detector, tracker, and deterministic line rule. Then test **at least two measured improvements**, such as camera adaptation, track confirmation, short-track filtering, stable class labels, or a better crossing rule. Explain their validation effect and record weights/configuration versions.

## Evaluation

Report public-clip tracking/box results and newly labeled final-holdout results **separately**. Report public-clip count and class metrics only for events and classes your team actually annotated. Freeze model and thresholds before the final holdout run.

### Primary: counting quality

For each clip, direction, and class, report the ground-truth and predicted counts. Calculate:

```text
count MAE = mean over clip/direction/class groups of |predicted count - true count|
```

Also report total overcount and undercount.

### Event quality

Match predicted and true crossings **one-to-one** within the same clip, class, and direction, using a stated time tolerance (for example, 1 second). Inspect simultaneous crossings. Unmatched or duplicate predictions are false positives; missed truths are false negatives. Report event precision, recall, and F1.

### Diagnostic measures

- Show boxes/tracks and, if enough box labels exist, an IoU-based detection measure. Inspect ID switches on two clips and their effect on counts.
- Report processing time and effective FPS, including decoding and output writing, with clip, resolution, and hardware specified.
- Compare two conditions, such as camera views, lighting, density, or occlusion.

Include **five timestamped failures** and identify whether detection, tracking, class mapping, or event logic caused each.

## Deployment and fresh-input test

Provide a local or hosted web app or HTTP API that accepts a video and configurable line and returns the annotated video, event CSV, and count report. A command-line runner alone is insufficient. Supply setup instructions and a permitted demo clip.

Smoke-test the frozen system on **one fresh clip** outside training, validation, and holdout. Record counts, runtime, and visible failures; do not retune.

Describe video intake, output/model storage, operator review, monitoring, and update triggers in a short operational design.

## Submission

Submit setup and data-access instructions, a one-command demo, data/label/split manifests, source code, baseline/improvement table, evaluation report, system and operations diagram, and a 5-8 minute walkthrough on a new clip. Name dependencies and hardware. Do not commit large archives, private footage, or credentials; provide access instructions for separately hosted permitted assets and state redistribution terms.

## Suggested 14-day schedule

| Days | Milestone |
| --- | --- |
| 1-2 | Download the small Zenodo archive, inspect its labels, choose classes and crossing rule, and run a sample. |
| 3-4 | Collect clips, write the annotation guide, label development data, and reserve the holdout by clip/scene. |
| 5-6 | Build the baseline end to end and produce the first annotated video and event CSV. |
| 7-9 | Analyze errors, implement two improvements, and tune using development/validation data. |
| 10-11 | Freeze settings; evaluate the untouched holdout and document failures. |
| 12-13 | Package the demo, run the fresh-input smoke test, and finish the system diagram/report. |
| 14 | Rehearse the presentation and verify setup from a clean environment. |

Plan for **40-60 team-hours**, including roughly **5-8 hours** of new-data collection and labeling. Narrow classes before compromising the holdout.

## Review criteria (100 points)

| Area | Points | What reviewers will look for |
| --- | ---: | --- |
| Problem definition and data | 20 | Clear count rule, source provenance, new labels, annotation consistency, correct splits. |
| Working pipeline | 25 | Reliable input-to-output behavior, vehicle localization and tracking, one count per crossing, readable outputs. |
| Evaluation and iteration | 25 | Baseline, justified improvements, event/count metrics, untouched holdout, honest failure analysis. |
| Deployment readiness | 20 | Runnable demo, configuration, runtime measurement, fresh-input test, monitoring and review path. |
| Communication and reproducibility | 10 | Clear report, setup instructions, system diagram, and live walkthrough. |

No universal accuracy threshold applies across camera angles and traffic density. Reviewers expect a reproducible system, credible new-data evaluation, and clear limits.
