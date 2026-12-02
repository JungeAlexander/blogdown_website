---
title: 'Book review. Messy Jobs by Luis Garicano, Jin Li, and Yanhui Wu'
author: 'Alexander Junge'
date: '2026-12-02'
slug: book-review-messy-jobs
categories:
  - books
  - AI
tags:
  - bioinformatics
  - biotech
  - career
draft: false
---

[![Messy Jobs: The Work That AI Cannot Reach](/posts/2026-12-02/messy-jobs-cover.jpg)](https://messyjobs.ai/)

**TL;DR:** [*Messy Jobs: The Work That AI Cannot Reach*](https://messyjobs.ai/) by Luis Garicano, Jin Li, and Yanhui Wu argues that AI automates isolated tasks, not messy bundles of interdependent work.
I tried to relate this to my own experience in bioinformatics and observations in biotech and think that:
In **bioinformatics**, durable value shifts from running standard pipelines to the boundary between computation, biology, and high-stakes interpretation as well as communication across interdisciplinary teams.
In **biotech**, it sits in target and portfolio calls, physical and regulatory execution, and navigating organizational friction - all the messy stuff.

I recently finished reading [*Messy Jobs: The Work That AI Cannot Reach*](https://messyjobs.ai/) by Luis Garicano, Jin Li, and Yanhui Wu (Upriver Press, 2026) - it's a good read and you can finish it over a weekend.
It offers a grounded economic framework for how AI reshapes knowledge work, avoiding both "singularity next month" hype and "nothing changes" dismissal. (One fair caveat: it assumes the economy keeps working broadly as before, leaving sudden recursive self-improvement or alignment shocks aside.)

Below are three terms from the book I found most useful, followed by where I think the messy jobs live in **bioinformatics** and **biotech**. I am starting with bioinformatics, where I have spent most of my career across academia, pharma R&D, and now building AI for life sciences. Biotech comes second—with the caveat that I know broader drug development mostly from observing colleagues and teams rather than doing wet-lab or clinical work myself.

## Three key terms

- **Autonomy threshold:** The point where AI switches from assisting a human to replacing them on a task—when output quality and cost make paying a human to check or own it no longer worth it. Importantly, it applies to *tasks*, not whole jobs. This is BTW what Geoffrey Hinton got wrong about AI replacing radiologists: analyzing scans is not the whole job, just an individual task within it.
- **Production spillovers (and strong bundles):** When doing one task builds context or instinct that makes you better at another. Strong spillovers keep tasks glued together in a *strong bundle* that degrades if split apart.
- **Commodity vs. star tasks:** AI gets you to ~90% quality fast. For *commodity tasks* (routine updates, formatting, boilerplate), 90% is enough. For *star tasks* (high-stakes analyses or decisions), success depends on the hard last 10%.

> Every job sits at a different point on the messiness spectrum, depending on the autonomy thresholds of its component tasks and the cost of separating them.

## Messy jobs in bioinformatics

Single-task bioinformatics is rapidly crossing the autonomy threshold: standard pipeline glue code, routine QC or differential expression runs, data reformatting, and literature summaries are increasingly commodity tasks.

Where do the strong bundles sit instead?

> Scarcity lives at those intersections. Scarcity does not live at the peak of a single discipline.

1. **The wet-lab / computational boundary.** Like the authors' example of a radiologist who reads a scan better after speaking with the patient, a bioinformatician who understands the assay, experimental design, and lab quirks catches issues no isolated pipeline will. Those spillovers keep experimental design, analysis, and interpretation tightly bundled. Bioinformatics is inherently cross-disciplinary, and the messy work lives at the interface between computation and wet-lab reality.
2. **Owning the last 10% on star tasks.** AI makes it trivial to produce a slick report—and easy to ship "workslop." Spotting batch effects, data leakage, or biological artifacts, and understanding the biology well enough to stand behind a target or biomarker, is where human judgment concentrates.
3. **Scarcity intersections.** Being the top specialist in one narrow method matters less as AI raises the floor. Being credible across modern tooling broadly plus deep domain knowledge in a disease area, modality, or clinical data—and able to explain trade-offs to skeptical biologists—is much harder to replace.

## Messy jobs in biotech

Again, I have only observed broader biotech from the outside. Still, drug discovery and development looks like the textbook case of messy work: uncertain biology, physical constraints, long feedback loops, and cross-functional conflict.

> AI accelerates the generation of ideas, but evaluating and implementing these ideas remains a human endeavor.

From the sidelines, the strongest bundles cluster around:

1. **Target, modality, and portfolio calls.** Deciding what to pursue and what to stop involves biology, chemistry, translational medicine, and commercial reality. When every sub-team can use AI to build a stronger case for its own hypothesis, organizations need *more*, not less, judgment to make binding calls when specialists disagree.
2. **Physical, clinical, and regulatory orchestration.** Wet-lab work, clinical trials, and regulatory paths involve physical reality, accountability, and institutional friction that computation alone cannot optimize away.
3. **Implementing AI in R&D organizations.** The AI/ML model is rarely the bottleneck. Rewiring interdependent R&D workflows—while earning scientists' trust and navigating internal politics—is deeply messy work.

## Verdict

👍 - Recommended read for a clear, practical vocabulary on AI and careers. Tasks vs. jobs, strong bundles, and commodity vs. star tasks are immediately useful both for career choices and for hiring and structuring teams.

🤔 - Not the book if you want a deep dive into frontier AI capabilities or extreme AGI scenarios. Its value lies in focusing on the human and organizational constraints that matter right now.
