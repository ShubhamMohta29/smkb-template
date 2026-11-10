---
type: Reference
title: AST 325/326 (Introduction to) Practical Astronomy, Syllabus Fall 2026
description: Extracted content of the AST325/326 syllabus PDF, supplied as a chat attachment rather than a file on disk.
status: draft
generated: { by: claude/sonnet-5, at: 2026-11-02T23:52:17Z }
---

# AST 325/326 (Introduction to) Practical Astronomy — Syllabus Fall 2026

*Extracted from `AST325-326_2026_Fall_Syllabus.pdf`, dated Sept 6, 2026, 10 pages. Transcribed by the agent from the chat attachment; the original PDF is not stored in this repository.*

## Class and lab instruction

Tuesday 5:00–7:00pm, SS 1069 · Thursday 5:00–7:00pm, SS 1072. Additional tutorial times scheduled at the start of term (see Quercus).

## Course webpage & email

Quercus for new material and class updates. Class email astrolab@astro.utoronto.ca reaches TAs and profs.

## Instructors

- Professor Keith Vanderlinde, keith.vanderlinde@utoronto.ca (AB126)
- Professor Ting Li, ting.li@astro.utoronto.ca (AB204)

Regular office hours: day/time TBC, in AB126 (KV) and AB204 (TL). Individual appointments by email.

## Teaching assistants

Ariel Broderick, Sophia Da Costa, Arieh Irving-Hughes, Mattias Lazda, Bruno Pollarolo, Christian Thompson. TA office hours: time & location TBC.

## Equipment and telescope manager

Michael Williams, willams@astro.utoronto.ca (AB214)

## 1. Overview

Learn to analyze and address research challenges integrating core astronomy curriculum with state-of-the-art technical coursework. Modern astronomical techniques in an advanced learning environment; serves students headed to astronomy/astrophysics grad school and those applying astronomy knowledge more broadly (e.g. remote sensing, medical imaging).

## 2. Learning objectives

Assumes strong freshman physics (classical mechanics, E&M, simple circuits, elementary quantum mechanics), math (linear algebra, multivariate calculus), and rudimentary astronomical phenomenology.

Astronomical learning objectives:
1. Basic observational methods and instruments — detection of light and measurement limits (photoelectric effect, detector noise/dark current/gain, EM wave propagation/interference, thermal noise); stellar photometry and astrometry (quantitative image analysis); spectroscopy (dispersive and coherent spectrometers, heterodyne receivers, line/continuum sources, wavelength calibration, spectra of astronomical sources); telescopes and astronomical imaging (imaging properties, coordinate transformations/systems).

Underlying technical topics:
2. Statistical properties of data — random processes/probability; probability functions (binomial, Poisson, Gaussian); descriptive statistics (histograms, cumulative distributions, moments/expectation values, confidence intervals); error (standard error, weighted mean); maximum likelihood and least squares (linear problems); signals and noise (band-limited signals, resampling/interpolation, linear systems/transfer functions/Fourier transforms/convolution, signal detection in noise).
3. Systematic errors — accuracy vs. precision; identification/measurement/correction of systematic effects.
4. Display of quantitative information — exploration tools; 1D/2D data presentation; comparing data and model predictions.
5. Scientific writing and communication — professional writing (planning/outlining, style, proofreading/revision); combining text and graphics; effective oral presentations.
6. Acquisition and manipulation of large data sets — computer-aided data acquisition (counting, A/D conversion); data storage and structure.

## 3. Sequence of labs, schedule, & logistics

Three sequential labs, each building on the last: 1) photon detection statistics; 2) intro to spectroscopy; 3) EM wave detection statistics.

- **Lab 1 — Basic Photon Statistics:** basic statistics for photon data; 1D → 2D sample data; rigorous error analysis; time permitting, photoelectric-effect detection via CCD.
- **Lab 2 — Introduction to Dispersive Spectroscopy:** build a simple optical grating spectrometer with a CCD array; observe continuum (tungsten lamp) and line (Ne, Hg discharge lamps) sources; establish wavelength calibration and CCD noise properties via error propagation and elementary linear least-squares; first astronomical observations (spectra of several spectral-type stars).
- **Lab 3 — Introduction to Radio Detectors:** radio astronomy and coherent detection concepts, relating measured voltages to spectra and incident power; small heterodyne detectors probing parts of the radio spectrum; system/source noise in the wave limit; derive the canonical radiometer equation.

### 3.1 Tentative course and lab schedule

**Lab 1: Basic Photon Statistics**
- Sept 8, 2026 — Logistics and intro lecture for Lab 1
- Sept 15, 2026 — Mini-lecture and Lab 1; group choices due
- Sept 22, 2026 — Group-led discussion and mini-lecture
- Sept 29, 2026 — Group-led discussion and mini-lecture
- **Monday, Oct 5, 2026 — Lab 1 due electronically by 11:59pm**

**Lab 2: Introduction to Dispersive Spectroscopy**
- Oct 6, 2026 — Overview of Lab 2
- Oct 13, 2026 — Group-led discussion and mini-lecture
- Oct 20, 2026 — Group-led discussion and mini-lecture
- (Oct 27, 2026 — No class, Reading Week)
- Nov 3, 2026 — Group-led discussion and mini-lecture
- **Monday, Nov 9, 2026 — Lab 2 due electronically by 11:59pm**

**Lab 3: Introduction to Radio Detectors**
- Nov 10, 2026 — Overview of Lab 3
- Nov 17, 2026 — Group-led discussion and mini-lecture
- Nov 24, 2026 — Group-led discussion and mini-lecture
- Dec 1, 2026 — Group-led discussion and mini-lecture
- **Monday, Dec 7, 2026 — Lab 3 due electronically by 11:59pm**

### 3.2 Drop-in consulting & office hours

TAs (Ariel Broderick, Sophia Da Costa, Arieh Irving-Hughes, Mattias Lazda, Bruno Pollarolo, Christian Thompson) plan scheduled weekly drop-in times for lab-execution consultation.

## 4. Organization

### 4.1 Instruction

At the start of each lab, instructors use lectures and handouts for an overview and background review, plus hands-on demos and online tutorials for Linux, Python, and LaTeX.

### 4.2 Lab groups

Labs are executed by teams, not individuals — real science is a team endeavor and the labs are ambitious. Each member takes primary responsibility for an aspect (Python code, data acquisition, math), but must understand the whole; mutual trust via explaining your work to partners. Measurements/analysis are a team effort, but **the final written report must be yours alone.**

Groups of 3 for Fall 2026 (2 or 4 possible with instructor permission); prefer uniform team size where possible. **Groups must be finalized by Sept 17.** Not immutable, but changing composition needs instructor permission; instructor may reconstitute groups at their discretion.

### 4.3 Group-led discussions

On intermediate dates, class may open with a presentation/discussion led by a different lab group each week. The leading group meets beforehand to pick discussion topics (sticking points, error sources, avenues beyond the handout); each member presents a different topic. Graded on topic quality, unique insight, presentation style, and how much class participation is stimulated.

## 5. Evaluation

Written lab reports are the principal means of evaluation — accurate, complete, clear presentation of results/conclusions with convincing evidence/reasoning. Group-Led Discussions evaluated per §4.3.

### 5.1 Deadlines

Submit before the §3.1 deadlines; early submission welcome. **Late lab reports are not graded.** Extension requests (with explanation) must be submitted at least 48 hours before the deadline. No retroactive extensions except documented medical emergencies.

### 5.2 Final exam

None.

### 5.3 Credit assignment

- Lab report #1: 30%
- Lab report #2: 30%
- Lab report #3: 30%
- Group-Led Discussions: 10%

**AST326 note:** final year grade = 50% Fall + 50% Winter performance; a new syllabus with Winter credit assignments is issued in Spring semester.

### 5.4 Plagiarism and academic behaviour

Lab course; grading based on originality of your own work and documentation in individual lab reports. Governed by U of T's Code of Behaviour on Academic Matters (governingcouncil.utoronto.ca/policies/behaveac.htm) and academic integrity resources (academicintegrity.utoronto.ca).

### 5.5 Policy on use of AI

AI is a powerful new tool in the astronomer's toolbox — and equally a hazard to your own learning process. Welcome **as a tool**, never as a substitute for understanding: nice plots, Python help, critical writing review, debating the material — all fine.

But if you have it make a plot, be prepared to defend it — explain the axes, data, interpretation, or receive zero marks. If you have it write a report section, be prepared to defend that section — explain it or reproduce the reasoning, or zero. Goal: support studies/experiments/questioning, not undermine them.

### 5.6 Lab report rubric

All lab reports must be written individually — measurements/analysis may be shared within the team, but content and presentation must be unique per member. Each lab is worth 75 points:

- **Overall Lab Quality & Participation [25 pts]:** Overall structure & style (10), Attendance & participation (10), Format (5)
- **Lab report sections [50 pts]:** Abstract (5), Introduction (10), Observations & Data (5), Data reduction & Methods (5), Data analysis & Modeling (10), Discussion (10), Appendix — code/detailed analysis (5)

Each criterion is graded on a descending point scale (e.g. Attendance & Participation: 10 = well attended with active participation, down to 2 = many classes missed and/or little-to-no participation; Overall Structure & Style: 10 = clear narrative, logical at every scale, down to 2 = no organization, unclear purpose, incomplete; similarly scaled rubrics exist for Abstract, Introduction, Observations & Data, Data Reduction & Methods, Data Analysis & Modeling, Discussion, and Appendix). Format [5 pts, one point each]: title/date/name/contact/lab group/division of labor present; ≤10 pages including tables/figures; minimum 10-point font; correct spelling; correct grammar. Full descriptive text for every point level is in the original PDF, not reproduced here in full.
