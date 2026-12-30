# Capstone 2: Restricted-Zone Safety Alerts

**Duration:** 14 days  
**Team size:** 2-3 participants  
**Outcome:** A fixed-camera pilot that detects a person entering a marked zone, raises one reviewable alert per entry, and shows why the alert fired.

## The assignment

A site operator wants to review entries into a marked area. Build a system that accepts an unseen fixed-camera clip and a polygon drawn in image coordinates. It should display tracked people and the zone, produce an annotated video, and export an alert log with the entry time, track ID, zone ID, and a short evidence clip or frame. A local web app or HTTP API must let a reviewer upload a clip and configure the polygon without editing code.

This is a **zone-entry detector**, not a claim that a person is unsafe or unauthorized. A camera alone cannot know permissions, intent, or whether the scene is a real workplace. Use only staged, consented footage for the team-recorded portion. Do not generate a public alarm or contact emergency services.

## Define the event before modeling

Count one entry when the chosen anchor point of a tracked person moves from outside to inside a polygon and remains inside for a stated duration, such as 0.5 seconds. Record the entry time at the first crossing; raise the alert after confirmation. A person already inside at the start of a clip is not a new entry. Remaining inside must not produce repeated alerts. Leaving and later re-entering may produce a second event. Choose and document how boundary touches, occlusion, ID switches, and overlapping zones work. Express durations and event times in seconds so the rule is comparable across frame rates.

Start with one polygon per clip; multiple zones and dwell-time alerts are optional extensions. A ground-truth row should have `clip_id`, `zone_id`, `person_id_within_clip`, `entry_time_seconds`, and `notes`.

## Data and labeling

### Public data

Use **two small official MOT17 training videos**, [MOT17-02](https://motchallenge.net/sequenceVideos/MOT17-02-DPM-raw.mp4) and [MOT17-09](https://motchallenge.net/sequenceVideos/MOT17-09-DPM-raw.mp4), about 15 MB each, plus the [10 MB labels archive](https://motchallenge.net/data/MOT17Labels.zip). These direct video files may not appear in search results; find them through the **Video: sequence** links in the [official MOT17 Training Set table](https://motchallenge.net/data/MOT17/) if needed. All three direct links returned HTTP 200 on 30 December 2026. The corresponding `train/MOT17-02-DPM/gt/gt.txt` and `train/MOT17-09-DPM/gt/gt.txt` files provide pedestrian tracks; `det/det.txt` holds benchmark detections, and `seqinfo.ini` gives each sequence's FPS and length. A checked MOT17-02 video has 600 frames at 30 FPS, matching its label metadata. Decode videos into frames only as needed. The full 5.5 GB MOT17 archive is **optional**, not a prerequisite. Public test ground truth is unavailable for ordinary local scoring. Different detector versions of the same MOT17 scene are not independent views; keep them in one split. MOT17 is non-commercial, share-alike licensed and some scenes may have additional source terms; document exact sequence IDs and dataset/model terms.

For at least two selected public training sequences, draw a plausible virtual zone and label entry events yourself. MOT17 supplies tracks, not ready-made restricted-zone event labels. Its pedestrian-street scenes are a tracking test, **not** evidence of performance in a workplace. Record dataset/model terms and the public sequence/zone manifest.

These two videos are enough to exercise the workflow, not to train a robust person detector or establish transfer to new workplaces. Start from pretrained detection; if model adaptation is needed, add independent labeled scenes rather than more near-duplicate frames. The staged holdout below tests a pilot only, so report event counts alongside rates and describe where the result may fail.

### Newly labeled data

Record **at least 10 short clips** (roughly 20-60 seconds) from **at least two fixed viewpoints**, with permission from everyone visible. Use a classroom, corridor, or other safe staged setting. Label **at least 40 genuine zone-entry events** across the clips plus non-entry negatives: walking near the line, starting inside, stopping at the boundary, exits, and occlusions. If you cannot obtain 40 real entries, record more clips rather than duplicating the same event.

Reserve at least **four entire clips**, including a viewpoint not used for threshold tuning where feasible, as a final holdout. Plan for at least **10 true entries** across these clips plus a zero-entry clip to test false alarms. If the reserved clips lack entries, collect more before scoring rather than selecting clips by model output. Keep repeated takes of the same movement together. Label all entry events in these clips. Let two team members independently annotate one clip and reconcile discrepancies before finalizing the annotation guide. The rest may be used for development. Record consent, retention, and deletion dates; do not publish identifiable raw footage without specific permission. A staged public demo clip may be shared only with consent.

## Build the complete system

```text
video + zone polygon -> input checks -> frames -> person detection
                     -> tracking -> inside/outside state per track
                     -> confirmed entry event -> reviewable alert + annotated video
```

Use a pretrained person detector and a simple tracker as the baseline. Implement the zone rule separately from detection and tracking so you can test it on hand-written track paths. Then make at least **two measured improvements** based on validation errors, for example entry confirmation, minimum track age, confidence filtering, short occlusion recovery, or a better tracking association method. Keep settings in a configuration file. Include empty-scene and invalid-polygon cases.

## Evaluate fairly

Freeze the system before the final holdout. Match a predicted entry to a ground-truth entry **one-to-one** within the same clip and zone using a stated time tolerance, such as 1 second; inspect simultaneous entries manually. An unmatched alert is a false positive; a missed entry is a false negative. Report **event precision, recall, and F1**, per-clip event counts, **false alerts per hour of evaluated video**, and delay from true entry to alert. State how zero-event clips enter each calculation. Show public-sequence and team-recorded holdout results separately; their domains differ.

Report processing speed on named hardware and at least five timestamped failures. Compare near-boundary, occluded, and different-viewpoint cases. If face detection or biometric identification is added, explain why it is necessary; it is not required here.

## Pilot, submission, and schedule

The demo must accept an unseen clip and polygon, return the annotated clip and event CSV, and let a reviewer inspect an alert frame or clip. Run one additional fresh clip after freezing the system; record whether it processed correctly, runtime, and any visible false or missed alerts. Describe storage, retention/deletion, who reviews alerts, and what drift or false-alert trend would trigger retraining.

Submit setup instructions, data and consent manifest, annotation guide, split manifest, code, baseline/improvement table, evaluation report, five failure cases, system diagram, and a 5-8 minute walkthrough. Do not upload private footage to a public repository.

| Days | Milestone |
| --- | --- |
| 1-2 | Download two small MOT17 videos and labels, agree on zone rule and permissions, reserve viewpoints. |
| 3-4 | Stage and label clips; create public-sequence zone labels; seal the holdout. |
| 5-6 | Build the detector/tracker/event baseline and first full video output. |
| 7-9 | Analyze errors and test two improvements on development data. |
| 10-11 | Freeze settings; evaluate public sequences and untouched self-labeled holdout. |
| 12-13 | Package the pilot and run the fresh-clip smoke test. |
| 14 | Verify setup from a clean environment and rehearse the walkthrough. |

## Review criteria (100 points)

| Area | Points | What reviewers will look for |
| --- | ---: | --- |
| Problem definition and data | 20 | Consistent entry rule, consent, public/staged provenance, event labels, correct splits. |
| Working pipeline | 25 | Detection, tracking, non-duplicated alerts, evidence clips, usable outputs. |
| Evaluation and iteration | 25 | Baseline, two measured improvements, one-to-one event metrics, untouched holdout, failures. |
| Deployment readiness | 20 | Runnable pilot, fresh-clip test, speed, retention/deletion, human review path. |
| Communication and reproducibility | 10 | Setup, manifest, report, system diagram, walkthrough. |

No fixed event-F1 threshold applies across different zone layouts and camera views. An alert requires human review, not an automatic judgment of safety or authorization.
