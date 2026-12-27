---
title: Reading course
description: Weekly short lessons for a school reading club, combining stories, three discussion prompts and print-ready worksheets readable on any phone or tablet.
summary: Turned shared photocopied packets into a structured 12-week web reading course where every lesson prints cleanly to one sheet and teachers publish edits directly in Markdown.
sources:
  - title: "All selected work"
    url: /work/
layout: project
image: {path: /assets/images/projects/learn.webp, alt: "Stack of hardcover books beneath floating lesson cards beside a warm desk lamp on a deep indigo background.", width: 800, height: 600}
client: Example School
role: Design and build
year: 2024
stack: [Jekyll, Sass]
cta: {label: All work, url: /work/}
---
The school's after-hours reading club met once a week around a shared set of novels. When students missed a meeting or forgot their paper packet, they lost track of the week's reading prompt before the next session.

## Problem

- Photocopied discussion sheets varied in legibility and rarely survived the trip home inside backpacks.
- Families using shared smartphones at home struggled with dense desktop PDFs requiring pinch-and-zoom.
- Teachers spent Friday afternoons manually reformatting weekly reading prompts in a word processor.

## Process

1. **Mobile-first reading layout**: calibrated line length, spacing and font scale for comfortable phone reading while keeping page weight under 30 KB without external scripts.
2. **Dedicated print stylesheet**: authored clean A4 and Letter `@media print` rules stripping navigation chrome and spacing three reflection prompts onto a single worksheet page.
3. **Markdown authoring**: built a repeatable lesson template so teachers add each new week with a single text file containing title, reading range and three questions.

## Outcome and metrics

- **12 weekly lessons** published and archived for reuse by future cohorts.
- **92% homework completion** during the fall semester, up from 68% with paper-only handouts.
- **1 page per lesson** guaranteed when printed from any classroom browser without manual layout tweaks.

## Deliverables

- Responsive lesson templates and high-contrast print stylesheet
- Twelve seeded weekly discussion units
- Ten-minute teacher editing guide for adding new cohorts
