# NEXA

A mobile-first student assistant platform for academic life, powered by NIA (Nexa Intelligent Assistance).

> Less remembering. Less searching. Less switching. More doing.

**Live site:** https://nexa-liard-seven.vercel.app

**Current release:** v1.2.0 (build 2026.10) · Android 9.0+ · Free for students · Zero ad tech

## Table of Contents

- [Overview](#overview)
- [NEXA and NIA](#nexa-and-nia)
- [Features](#features)
- [The Landing Page](#the-landing-page)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Deployment](#deployment)
- [Team](#team)
- [Contributing](#contributing)
- [License](#license)

## Overview

University students manage academic information across many places: group chats, university portal notices, schedule screenshots, drive folders, and note apps. Deadlines get missed, attendance slips, and group finances create unnecessary friction.

NEXA brings schedules, syllabi, finances, and institutional notices into one student-facing platform. The goal is simple: spend less time remembering, searching, and switching between tools, and more time doing the work that matters.

## NEXA and NIA

NEXA and NIA are two parts of the same product:

- **NIA (Nexa Intelligent Assistance)** is the intelligence layer. It reads syllabi and notices, distils long circulars into clear actions, tracks attendance and tasks, and suggests schedule adjustments.
- **NEXA** is the platform and interface where NIA lives: a mobile-first interface with a calendar, finance tools, and a cockpit-style overview of academic life.

### Two modes

NIA is designed to work in two modes, depending on connectivity:

- **Connected mode:** cloud-based reasoning and document extraction when a network connection is available, including multimodal reasoning, OCR for timetables and syllabi, and structured action tools.
- **On-device mode:** local timetable lookups, schedule queries, and an offline action queue when connectivity is limited, so core academic information remains available without internet access.

Performance figures such as sub-10 ms local execution are design goals for the on-device mode, not independently verified measurements.

## Features

NEXA covers 14 areas of student life in one platform:

1. **University email and notice summaries** — long administrative circulars distilled into short, actionable points.
2. **Timetable and schedule tracking** — class schedules with room numbers, professor details, and next-class countdowns.
3. **Attendance tracking** — live attendance percentages, including calculations for remaining safe absences under a 75% rule.
4. **Task management and deadlines** — priority-ranked tasks with study planning around free periods.
5. **Exam countdown and hall ticket information** — exam dates, guidelines, and seat allocation details in one place.
6. **Assignment and lab report tracking** — multi-course assignments with deadline countdowns and submission reminders.
7. **Academic calendar sync** — semester breaks, holidays, and assessment dates.
8. **Campus spend logging** — natural-language expense logging with automatic categorisation.
9. **Monthly budget pacing** — a visual view of spending against a daily allowance.
10. **Borrow and lend ledger** — a clear record of who owes what, to avoid awkward conversations about money.
11. **Shared bill splitting** — group dining and room expenses split per person, with UPI settlement.
12. **Document and notes storage** — central storage for ID cards, hall tickets, and syllabus PDFs.
13. **Search across emails, notes, tasks, and timetables** — one search across the whole platform.
14. **Proactive notifications** — timely, non-intrusive alerts, such as a class starting in ten minutes.

## The Landing Page

The live site at https://nexa-liard-seven.vercel.app presents NEXA and NIA, including:

- **11 NIA abilities** with interactive phone previews — ask NIA anything, notice distillation, attendance intelligence, and more.
- **An 8-minute app demo video** walking through the real NEXA app.
- **Four "What NEXA Handles" scenarios** — attendance margin, circular distillation, bill splitting, and finding a study window.
- **Pricing** — free for every student, on-device and with NIA Cloud (student pilot).
- **Team, testimonials, and FAQ** sections.

## Tech Stack

The site is a single static page — no framework, no build step, and no `package.json`:

| Category | Technology |
| --- | --- |
| Markup | Single self-contained `index.html` (styles and scripts inline) |
| Media | WebP images and an MP4 demo video in `assets/` |
| Hosting | Vercel (static) |

The previous React and Vite version of the site is preserved on the `backup/react-site` branch.

## Project Structure

```text
NEXA/
├── index.html
├── assets/
│   ├── logo.webp
│   ├── logo-mark.webp
│   ├── value-students.webp
│   ├── value-cloud.webp
│   ├── value-privacy.webp
│   ├── case-attendance.webp
│   ├── case-circular.webp
│   ├── case-dinner-split.webp
│   ├── case-study-window.webp
│   ├── demo-video.mp4
│   ├── demo-poster.jpg
│   ├── hero-blob.jpg
│   ├── favicon.png
│   └── apple-touch-icon.png
├── README.md
└── .gitignore
```

## Getting Started

There is nothing to install and no build step. To view the site locally:

```bash
git clone https://github.com/Kshaurya-07/NEXA.git
cd NEXA
```

Then open `index.html` in a browser, or serve the folder with any static file server, for example:

```bash
python3 -m http.server
```

## Deployment

The site deploys as a static site on Vercel only, straight from the `main` branch. There is no build command and no publish directory to configure — the repository root is served as-is.

Render is no longer used for this site.

## Team

NEXA was created and designed by **Team Glitchers** — https://github.com/kunal4060/GLITCHERS

- **Kunal Ugale** — Founder & Lead Creator
- **Harsh Vardhan** — Co-Founder & Co-Creator (on-device runtime)
- **Kumar Shaurya** — Co-Founder & UI/UX Designer, webpage designer — https://github.com/Kshaurya-07

## Contributing

Issues and pull requests are welcome. Please keep changes focused, and avoid adding unverified claims about performance, accuracy, or third-party integrations.

## License

This project is released under the MIT License.
