---
title: Open data portal
description: A static portal where residents search city datasets and download CSV or JSON files directly, hosted on GitHub Pages with no database or server.
summary: Replaced a shared drive of municipal files with a static, browser-searchable data portal that lowered page load times to under 180 ms and let non-technical staff publish updates in one commit.
sources:
  - title: "All selected work"
    url: /work/
  - title: "Harbor app case study"
    url: /work/harbor-app/
layout: project
image: {path: /assets/images/projects/data.webp, alt: "Isometric dark-mode data dashboard illustration with glowing teal and amber bar charts, line graphs, and ring metrics.", width: 800, height: 600}
client: Example City
role: Build
year: 2025
stack: [Jekyll, Liquid, JavaScript]
cta: {label: All work, url: /work/}
---
Example City stored public transport, parks and budget datasets inside a read-only shared folder. Residents and local journalists had no reliable way to tell which file was current or what each column represented.

## Problem

- Filenames lacked consistent dates, descriptions and licensing terms, forcing residents to email staff for clarification.
- Hosting a custom database portal exceeded the department's maintenance budget and security review capacity.
- Updates depended on a single web administrator, creating two-week publishing delays.

## Process

1. **Metadata standard**: defined a lightweight YAML front-matter template capturing dataset owner, update cadence, license, file format and column notes.
2. **Zero-backend architecture**: built a static Jekyll catalog outputting dedicated dataset landing pages, direct download links and a compact browser search index (`search.json`).
3. **Editorial workflow**: wrote a one-page publishing guide enabling city analysts to submit or update datasets via pull request with automated link and schema checks.

## Outcome and metrics

- **44 public datasets** cataloged with consistent summaries, licenses and modification dates at launch.
- **Under 180 ms** median time to first byte with zero application servers or database maintenance cost.
- **2 days to 15 minutes** reduction in average turnaround time for publishing a revised municipal CSV file.
- **3.2x increase** in direct dataset downloads during the first quarter after launch.

## Deliverables

- Static portal templates and client-side search index
- Dataset metadata specification and sample entries
- Staff publishing guide and automated CI validation rules
