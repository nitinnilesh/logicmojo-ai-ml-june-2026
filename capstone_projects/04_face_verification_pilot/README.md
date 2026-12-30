# Capstone 4: Face Verification Pilot for a Demo Vault

**Duration:** 14 days  
**Team size:** 2-3 participants  
**Outcome:** A consent-based **1:1 face verification** pilot that decides whether a live claimant matches an enrolled demo account, then opens a harmless demo vault.

## The assignment

Build a phone-friendly web app or mobile test app with enrollment, verification, denial, and account deletion. A user first claims an account; the system compares the new capture **only with that account's template**. Do not build a 1:N identification or surveillance system. This is a classroom pilot, **not an operating-system unlock or production authentication mechanism**. Never connect it to a real account or sensitive files.

Show the capture, face-quality check, crop, embedding, similarity score, threshold decision, and a clear "try again" outcome. A similarity score is not a calibrated probability of identity. Define whether multiple enrollment captures are averaged or compared individually, and record the model/threshold version.

## Data and consent

### Public verification data

Use scikit-learn's documented [LFW pairs loader](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.fetch_lfw_pairs.html) for a public sanity check. It downloads Labeled Faces in the Wild if necessary and offers `train`, `test`, and `10_folds` subsets. Keep the official pair subsets separate. Its default output is a small grayscale face crop; for a pretrained face encoder, inspect its input requirements and use suitable loader settings (for example `color=True`, `resize=1.0`, `slice_=None`) rather than silently feeding incompatible images. LFW pairs can assess genuine-versus-impostor scoring; they are **not** a mobile liveness or spoof benchmark. Follow LFW usage terms and do not publish its face images in your repo.

### Consenting pilot data

Recruit **at least 5 willing adults**. Obtain explicit consent for capture, classroom demonstration, retention period, and deletion. Aim for **10-15 enrollment captures per person** across lighting and pose. After enrollment, collect a separate development set of at least **20 genuine and 20 impostor attempts** for threshold tuning and improvement comparisons. Use a **later, different capture session** for at least **30 genuine final attempts**, **30 impostor final attempts** (a different volunteer claims an enrolled account), and **10 safe presentation-attack attempts** using a printed or screen-displayed face image where the owner explicitly permits it. Do not tune on enrollment images or final attempts. If volunteers or consent are unavailable, stop the personal-data portion and use only public data; report that the deployment pilot requirement could not be met rather than quietly fabricating identities.

Keep identities and raw images private. Store only what the pilot needs, restrict access, and implement deletion of images and embeddings. Do not upload face images to an external service without explicit consent and a documented privacy review. Keep trial metadata (claimant code, asserted account code, capture session, genuine/impostor/attack type, quality outcome) separate from images. Ask two team members to audit the trial labels and make a split manifest.

## Build the complete system

```text
claimed account + camera capture -> quality/face checks -> face crop
                                 -> embedding -> account-template similarity
                                 -> threshold decision -> demo-vault result + audit record
```

Use a documented pretrained face embedding model and a simple similarity threshold as the baseline. Training a face network from scratch is not expected. Tune the threshold on **development attempts only**, selecting an operating point that reflects the cost of false unlocks. Try two measured improvements, such as multi-image enrollment, quality rejection, alignment, or a simple presentation-attack gate. An attack gate is an experiment, not proof of liveness or security. Explain how the app handles no face, multiple faces, poor light, a missing enrollment, and account deletion.

## Evaluate without security overclaim

Freeze the model and threshold before final-session trials. Report a confusion matrix for genuine/impostor attempts and compute:

```text
FAR = false accepts / impostor attempts
FRR = false rejects / genuine attempts
```

Report counts alongside rates, the operating threshold, score distributions, ROC or DET curve on development data, final-attempt latency on target phone/CPU, and results by lighting or pose. Keep public LFW and team pilot results separate. For presentation attacks, report **number accepted / number attempted** separately; do not mix them into ordinary impostor FAR. With a small pilot, even zero false accepts does **not** establish a low real-world FAR. Discuss uncertainty and untested attacks explicitly.

Run one additional fresh consented attempt after freezing and log the result. A production design must cover secure template storage, revocation, rate limiting, fallback authentication, device compromise, bias testing, and stronger liveness testing; these are **limitations/design requirements**, not features you should claim to have solved in two weeks.

## Submission and schedule

Submit a runnable app, setup instructions, public-data/model provenance, consent and deletion protocol, private-data manifest without images, split manifest, baseline/improvement table, metrics with counts, failure analysis, system diagram, and a 5-8 minute demo using only consenting volunteers. Never publish raw pilot faces, embeddings, or credentials. A presentation video should avoid exposing biometric data beyond what participants approved.

| Days | Milestone |
| --- | --- |
| 1-2 | Verify LFW loader and model terms; write consent, deletion, and threat-model notes. |
| 3-4 | Enroll volunteers, record development captures, reserve later sessions for final attempts. |
| 5-6 | Build the baseline capture-to-decision app. |
| 7-9 | Tune on development attempts and test two measured improvements. |
| 10-11 | Freeze threshold; run and score final genuine, impostor, and attack attempts. |
| 12-13 | Test deletion and a fresh attempt; package app and limitations. |
| 14 | Verify clean setup and rehearse consent-safe demo. |

## Review criteria (100 points)

| Area | Points | What reviewers will look for |
| --- | ---: | --- |
| Problem definition and data | 20 | 1:1 task, consent, private-data handling, separate sessions, honest LFW use. |
| Working pipeline | 25 | Enrollment, quality checks, account-template comparison, denial, deletion. |
| Evaluation and iteration | 25 | Baseline, two measured improvements, correct FAR/FRR counts, separate attack results. |
| Deployment readiness | 20 | Runnable demo vault, fresh attempt, latency, revocation and threat-model plan. |
| Communication and reproducibility | 10 | Setup, manifests without faces, report, diagram, consent-safe walkthrough. |

The small pilot does not establish security-grade FAR or a production mobile-unlock claim.
