---
title: Harbor app
description: An offline-first timetable app for a regional ferry company showing the next departure, service delays and fares without needing a connection at sea.
summary: Redesigned a seasonal paper ferry timetable into an offline-first iOS and Android app, cutting passenger support calls by 38% and launching across both stores in ten weeks.
sources:
  - title: "All selected work"
    url: /work/
  - title: "Resume and experience"
    url: /resume/
layout: project
image: {path: /assets/images/projects/app.webp, alt: "Four mobile app screen mockups showing charts, lists, and navigation floating over a mint-to-periwinkle gradient.", width: 800, height: 600}
client: Example Ferries
role: Design and build
year: 2026
stack: [Swift, Kotlin, Figma]
cta: {label: All work, url: /work/}
---
Example Ferries previously distributed seasonal timetables on folded paper flyers and PDF scans. Riders struggled to read return times in glare on open decks, and cell coverage dropped roughly ten minutes offshore.

## Problem

- Riders could not confirm the next departure or delay reason once outside harbor signal range.
- Fare zones were printed on a separate chart from schedules, causing ticket-counter bottlenecks before boarding.
- Operations staff spent hours each week answering repetitive phone calls during weather adjustments.

## Process

1. **Field observation**: rode six morning and evening crossings to map how commuters check departures, connections and fares one-handed.
2. **Offline data contract**: modeled the seasonal schedule as a compact JSON bundle (under 42 KB compressed) cached locally on first launch and refreshed opportunistically when back on shore.
3. **High-contrast interface**: designed a single home screen anchored on the next outbound departure, plain-language service alerts and inline fare pills verified for outdoor sunlight contrast.
4. **Cross-platform release**: built native Swift and Kotlin views sharing identical copy, icon tokens and accessibility labels, then piloted with 140 regular commuters prior to public launch.

## Outcome and metrics

- **38% fewer** schedule-inquiry phone calls to the pier desk during the first operating season.
- **100% offline schedule availability** after initial sync, with cold launch under 400 ms on mid-range Android devices.
- **10 weeks** from first wireframes to approved iOS App Store and Google Play releases.
- **4.8 / 5** average rating across early commuter feedback surveys.

## Deliverables

- Native iOS (Swift) and Android (Kotlin) applications
- Shared schedule JSON schema and operations publishing checklist
- Component library and accessibility token sheet in Figma
