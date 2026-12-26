# Business Model: Campus Shuttle Tracking Platform

## Overview

This document outlines a sustainable open-source business model for the campus shuttle tracking platform across Nigerian universities (starting with FUTMINNA). The goal is to keep core student-facing tracking free and transparent while funding hosting, maintenance, and campus support.

## Monetization Comparison

| Model | How It Works | Pros for Nigerian Universities | Cons / Risks |
| :--- | :--- | :--- | :--- |
| **Open-Core** | Core GPS tracking and map UI stay open source; paid add-ons cover fleet analytics, ERP sync, or multi-campus dispatch. | Lets universities inspect code and self-host; creates a clear commercial upgrade path. | Risk of resentment if essential features are paywalled; extra effort to maintain two editions. |
| **Managed SaaS / Hosting & Support** | Code stays open source; universities pay annual/semester fees for managed cloud hosting, SLAs, driver onboarding, and support. | Lowers burden on understaffed ICT units; aligns with institutional procurement and grants. | Recurring hosting costs (USD/FX exposure and data/power overhead) can strain tight budgets. |

## Recommended Approach

Use a **hybrid Managed Hosting + Support** model backed by an open-source core:
- **Public universities / pilot campuses:** Open-source self-hosting option with community docs, plus optional grant- or alumni-funded hosting credits.
- **Institutional deployments:** Paid hosting, uptime monitoring, offline/SMS fallback support, and staff training billed per semester or academic year.

## Campus Realities & Constraints

- **Budget cycles:** University funds often arrive around semesters or grants; offer semesterly invoicing and clear TCO estimates rather than monthly card billing.
- **Connectivity & power:** Support low-bandwidth sync, cached routes, and local/edge hosting options so intermittent mobile data does not break dispatch.
- **ICT capacity:** Provide turnkey deployment scripts so small campus teams are not forced into paid support just to run a demo.

## IP Protection & Community Trust

- **Keep the core open:** License the core tracker and student client under a clear OSI-approved license so students and researchers can audit, learn, and fork safely.
- **Separate proprietary assets:** Keep trademarked names/logos, university data-processing agreements, and custom enterprise connectors separate from the core codebase.
- **Protect contributor trust:** Never retroactively relicense past student PRs behind a paywall; publish a clear roadmap showing what stays free forever.
