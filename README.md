# CasaFresh Job Scheduler

Internal job scheduling tool for CasaFresh — manages cleaning and AC maintenance appointments across client properties.

## What It Does

Helps CasaFresh schedule, track, and manage service jobs for vacation home clients.

## Features

- Create and manage cleaning jobs tied to properties
- AC maintenance job tracking
- Job status workflow (scheduled → in progress → completed)
- Data persistence via local JSON store
- Simple, mobile-friendly interface

## Tech Stack

- Vanilla JavaScript / HTML
- Local JSON data store
- Lightweight — runs without a build step

## Getting Started

Open `src/index.html` directly in a browser, or serve with:

```bash
npx serve src
```

## Business Context

CasaFresh serves Airbnb/VRBO vacation home owners in Florida. This tool helps coordinate cleaning turnovers between guest checkouts and check-ins, and tracks AC maintenance schedules.