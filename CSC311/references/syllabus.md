---
type: Reference
title: CSC311 Course Syllabus, Fall 2026
description: Pasted content of the CSC311 syllabus, supplied in chat rather than as a file on disk; the chat message was truncated (50,000-character limit) partway through "Seeking Help > TA Office Hours."
status: draft
generated: { by: claude/sonnet-5, at: 2026-11-02T23:52:17Z }
---

# CSC311 Course Syllabus — Fall 2026

*Pasted into chat by the student on 2026-11-02. The message hit a 50,000-character truncation limit mid-sentence under "Seeking Help > TA Office Hours"; anything after "The TAs will hold weekly in-pe…" is not captured.*

## Course outcomes

By the end of the course, students apply supervised and unsupervised learning models (nearest neighbours, decision trees, linear regression, logistic regression, neural networks, naive Bayes, Gaussian discriminant analysis, k-means clustering, mixture models, PCA) to solve ML problems. Specifically:

- Understand and apply the math behind ML models, especially turning a learning problem into an optimization problem and solving it (gradient descent, etc.)
- Use numerical computing libraries (e.g. NumPy) to build/analyze models; prepare data for modelling
- Apply hyperparameter tuning and choose models considering the bias-variance tradeoff
- Evaluate model results on real data; communicate performance and limitations
- Understand and communicate ethical considerations in deploying a model, including algorithmic fairness

## Textbook

No required textbook. Recommended: *The Elements of Statistical Learning* (2nd ed.), Hastie, Tibshirani, Friedman.

## Course schedule (selected)

- Classes start Sept 8, 2026
- Week 1 (Wed Sept 9): ML Fundamentals and Nearest Neighbours; In-Class Exercise 1 due; no tutorial Sept 11
- Week 2 (Wed Sept 16): Decision Trees; In-Class Exercise 2 due; no tutorial Sept 18 — Procrastination Workshop Part 1, ES B149
- Week 3 (Wed Sept 23): Linear Regression, Gradient Descent, Feature Mapping, Regularization; In-Class Exercise 3 due; Thu Sept 24 Project Data Collection due 1pm; no tutorial Sept 25 — Procrastination Workshop Part 2, ES B149
- Week 4 (Wed Sept 30): Logistic Regression, Stochastic Gradient Descent, Softmax Regression; In-Class Exercise 4 due; Tutorial 4 on Fri Oct 2
- Week 5 (Wed Oct 7): Limitations of Linear Models, Multi-layer Perceptrons; In-Class Exercise 5 due; Thu Oct 8 Project Team due 1pm; **Test 1** (weeks 1–4) Thu Oct 8 7–10pm EX200 and Fri Oct 9 7–10pm EX200/HS106; no tutorial Oct 9
- Week 6 (Wed Oct 14): Back-propagation; In-Class Exercise 6 due; Tutorial 6 on Fri Oct 16
- Week 7 (Wed Oct 21): Bias-Variance Decomposition, Bagging, Maximum Likelihood, MAP; In-Class Exercise 7 due; Thu Oct 22 Project Proposal due 1pm; no tutorial Oct 23
- Reading week: Oct 26–30
- Week 8 (Wed Nov 4): Naive Bayes; In-Class Exercise 8 due; no tutorial Nov 6
- Week 9 (Wed Nov 11): Gaussian Discriminant Analysis; In-Class Exercise 9 due; Tutorial 9 on Fri Nov 13
- Week 10 (Wed Nov 18): Ethics Module; **Test 2** (weeks 5–9) Fri Nov 20 3:30–6pm EX200; no tutorial Nov 20; Tue Nov 24 Ethics Written Reflection due 1pm
- Week 11 (Wed Nov 25): Clustering, K-Means, Gaussian Mixture Model; In-Class Exercise 11 due; Thu Nov 26 Project Prediction Script and Report due 1pm; Tutorial 11 on Fri Nov 27
- Week 12 (Wed Dec 2): Principal Component Analysis, AI Alignment; In-Class Exercise 12 due; no tutorial Dec 4

## Grading scheme

| Component | Weight |
|---|---|
| Lecture Prep Quizzes | 6% |
| In-Class Exercises | 6% |
| Test 1 | 15% |
| Test 2 | 15% |
| Final Exam | 41.5% |
| Project | 15% |
| Ethics Module | 1% |
| Relative Self-Efficacy Survey | 0.5% |
| Procrastination Pre-Survey | 0.5% bonus |
| Procrastination Post-Survey | 0.5% bonus |

Minimum 40% on the final exam required to pass; if final exam grade < 40%, maximum course grade is capped at 47%.

## Lectures

2 hours/week, both sections together, Wednesdays 11am–1pm, Myhal 150. Semi-flipped format: readings from the CSC311 course notes before class, most class time spent problem-solving individually/in small groups; some concepts still explained/discussed in class.

## Lecture recordings

Not recorded this term (most class time is problem-solving). Winter 2026 recordings of Prof. Alice Gao's lectures are provided as a supplementary resource (not a substitute). Course videos/materials belong to the instructor/University, protected by copyright — personal academic use only, no redistribution.

## Lecture Prepare Quizzes

11 quizzes (one per lecture except week 10, ethics module), due 11am Wednesdays on Quercus, right before lecture. Unlimited attempts, highest score counts. Final quiz grade drops the 3 lowest, remaining weighed equally.

## In-Class Exercises

11 exercises (one per week except week 10), handed in on paper at end of class, graded for good-faith effort via CrowdMark. Drop the 3 lowest, remaining weighed equally.

## Ethics Module

Week 10: short written reflection based on lecture content, worth 1%, due on MarkUs, graded for good-faith effort.

## Practice problems

Replace the graded written assignments used in past offerings. Not graded; posted on Quercus with slides. Solutions provided for only a small, chosen set of problems (to show expected detail/notation/structure); help available via office hours/Piazza.

## Tutorials

Fridays 11am–12pm.

| Section | Location |
|---|---|
| 101 | MP 137 |
| 102 | UC 161 |
| 103 | SS 1085 |
| 104 | ES B149 |

Only 4 of 12 weekly slots run (dated above); remaining slots may become TA office hours. Each tutorial: TA presents a few practice problems, students attempt and discuss, then TA presents sample solutions and answers questions. Not worth any marks; optional but highly recommended.

## Term tests (two-stage)

Two tests, ~2 hours each; one handwritten/typed two-sided 8.5"×11" aid sheet allowed. Graded and returned via Crowdmark.

- **Stage 1** (individual, 80 min): each student completes and submits alone.
- **Stage 2** (group, 40 min): random groups of up to 4, one group submission; the group version may have different questions.

Individual stage = 85% of test grade, group stage = 15%; the group stage can never lower your grade (if group < individual, individual counts 100%). Theoretical questions only (no programming): conceptual questions and execution questions (demonstrating the steps of learning/inference).

## Final exam

3 hours, covers the whole course with slight emphasis on material not covered in the two tests. One two-sided 8.5"×11" aid sheet (handwritten or typed) allowed. Schedule published on the A&S page.

## Project

Teams of 3–4 build a classifier predicting a categorical target variable (TBD), trained on student-response data, evaluated on an unseen TA/instructor-compiled test set. Deliverables and deadlines: data collection survey (Quercus Quiz), team formation, proposal, prediction script, and final report (the latter four due 1pm Thursdays on MarkUs) — see course schedule above for exact dates.

## Programming labs

8 exercises available on MarkUs; not graded in this iteration. Recommended for hands-on ML implementation experience and project-relevant tips; no solutions released, but discussion with instructors/TAs welcome (Piazza, office hours).

## Math Prepare Quizzes

Optional, ungraded quizzes (2–4 multiple-choice questions each) reviewing prerequisite math, with short video explanations. Unlimited attempts; recommended before each week's first lecture.

## Relative Self-Efficacy Survey

0.5% of the grade for completing a survey (Profs. Jennifer Campbell and Marina Tawfik's research study), circulated via Quercus announcement at the end of September.

## Procrastination workshop pre/post surveys

Up to 1% bonus for completing two surveys tied to a two-hour workshop on academic procrastination (one of Prof. Alice Gao's research interests). Pre-survey before the workshop; post-survey ~1 week after and again near term end; 0.5% each, max 1% total, regardless of workshop attendance or research-participation consent. Workshop delivered over two tutorial slots (Fri Sept 18 and Fri Sept 25, 11am–12pm), capped at 90 students due to room/facilitator capacity. Research participation (survey-response use) is separate from bonus credit/workshop attendance.

## Seeking help

### Instructor office hours

| Instructor | Day | Time | Location |
|---|---|---|---|
| Alice Gao | Thursday | 2:00pm–4:00pm | BA 4290 BA 4240 *(room given inconsistently in the source — confirm)* |
| Marina Tawfik | Tuesday | 1:00pm–2:30pm | BA 5287 |

### TA office hours

*(not captured — the chat message was cut off here: "The TAs will hold weekly in-pe…")*
