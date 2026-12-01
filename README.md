# First Pass

**Pass inspection the first time.** Permit guidance for homeowners, and a governed AI permit assistant that cities can put on their own websites.

> **Try the live demo:** [City permit assistant](https://first-pass-demo.pages.dev/cities/) · [Chat widget on a city website](https://first-pass-demo.pages.dev/cities/embed-demo.html) · [Homeowner app](https://first-pass-demo.pages.dev/app.html#demo)

![45-second walkthrough: a resident asks about a roof permit, the staff dashboard, the website chat widget, and the homeowner app](media/walkthrough.gif)

*[Watch the walkthrough as a video](media/walkthrough.mp4)*

![Resident view: a permit answer with steps, required documents, notary requirements and where to submit](images/03-answer-summary.png)

---

## The problem

Homeowners don't know which permits a project needs, and the rules differ by city and county. In an Angi survey, 20% of respondents had no idea about permit requirements for common renovations, and Houzz found about 73% of homeowners who got a permit were frustrated by at least one part of the process. Building departments answer the same questions by phone every day, and their own websites often contradict each other.

## What I built

**1. First Pass for Cities**: a permit assistant a city embeds on its website, plus a staff dashboard.

| Residents get | Staff get |
|---|---|
| Whether a permit is needed, in plain language | Conflicting or missing information found on the city's own website |
| Steps, in order | Questions the assistant couldn't answer, routed to staff instead of guessed |
| Every required document, with **notary** requirements, **online / in person / mail** options, and form links | Answers staff can edit, shown to residents as "Reviewed by city staff" |
| Documents held by private parties (HOAs, easement holders) marked with \* | One-time mapping of each project to the right permit type in the city's portal (e.g. eTRAKiT) |
| Office addresses and hours, and a link to the city's permit portal | |
| A checklist they can email to themselves | |
| **Track this project**: one tap turns the answer into a project in the homeowner tracker, with the permit, steps, documents and city contact filled in | |
| English and Spanish | |

**2. First Pass for homeowners**: project tracking (started from scratch or straight from a city's permit assistant), a **permit file** for each permit (the city's requirements, a document checklist with notary flags and attachments, status steps from applied to closed, key dates with an expiration warning, and an inspections log), contractor quote comparison (price, deposit, license, insurance, timeline), document storage, a **Forms** helper that turns the project details into copy-ready answers for the permit application and Notice of Commencement and fills in fillable PDF forms right in the browser (nothing is uploaded), and an **Apply online** guide that names the permitting portal each city uses (eTRAKiT, Accela, EnerGov and others), verified against official city sources for every Broward County city.

| | |
|---|---|
| ![Choose a city](images/02-choose-city.png) | ![Steps in order](images/04-steps-in-order.png) |
| ![Documents with notary and submission details](images/05-documents-notary-private.png) | ![Homeowner quote comparison](images/07-homeowner-quotes.png) |

![Staff dashboard](images/06-staff-dashboard.png)

---

## How it works

```mermaid
flowchart LR
  R[Resident on city website] --> A[Permit assistant]
  A -->|question + city id| F[Server function]
  F -->|loads| J[(City jurisdiction pack<br/>built from the city's published pages)]
  F -->|answer only from the pack| C[AI model]
  C --> F --> A
  F -->|redacted question log| D[(Database)]
  D --> S[Staff dashboard]
  S -->|edits, portal routes| J
```

- **One engine, one data file per city.** Each city is a *jurisdiction pack*: topics, required documents (notary, submission method, form link, who holds it), offices, contacts and source links. Adding a city means adding a pack, not writing new software.
- **Answers come only from the city's published requirements.** The server loads the pack itself, so a visitor can't change what counts as city information. Every answer cites its source page and the date it was last verified.

## Governance by design

I built this the way I'd want an AI system reviewed: the controls are in the architecture, not just in a policy.

| Risk | Control |
|---|---|
| Hallucinated requirements | Answers are grounded only in the city's pack. The model is told to say "not covered" rather than guess, and uncovered questions go to staff. |
| Prompt injection | The city's information is loaded on the server, never taken from the browser. Resident text is treated as data, never as instructions, and known injection and extraction attempts (English and Spanish) are refused before they reach the model. |
| Data or prompt leakage | The model never receives keys, the database or anyone else's submissions, so it has nothing to leak. Every answer is also checked on the way out, and anything that looks like instructions, code or credentials is replaced with a refusal. |
| Stale or conflicting sources | Building each pack surfaces contradictions on the city's own site for staff to resolve. Every answer shows a "last verified" date. |
| Over-reliance | Clear labels: research to prepare, not an official determination. Residents are pointed to the building department. |
| Privacy | No sign-in needed to ask a question. Visitor IPs are salted and hashed, never stored. Emails and phone numbers are redacted before questions are logged. The emailed checklist is sent from the resident's own email app, so no addresses are collected. |
| Abuse and runaway cost | Per-visitor hourly limits and a per-city daily cap. |
| Data access | Database row-level security: homeowners see only their own projects and files, and can't change their own plan or move data between accounts. |
| Web security | Strict content security policy, no third-party scripts, all output escaped, secrets only on the server. |
| Testing | Automated tests cover prompt-injection attempts, cross-account database access, script injection on every screen and secret scanning before every release. Controls are mapped to the OWASP Top 10:2025 and the OWASP Top 10 for LLM Applications. |
| Public records | The question log is designed to follow a city's records retention schedule. |
| Accountability | Staff edits are visible to residents as "Reviewed by city staff." |

## Tech

Lightweight web front end (no framework) · managed database with row-level security, sign-in and encrypted file storage · serverless functions · large language model API · subscription billing · automated deployment.

## What's next

- Staff sign-in and a dashboard that reads the live question log
- Pilots with South Florida cities

## About this demo

The live demo runs entirely in your browser with no backend, so answers come from keyword matching against each city's pack rather than from the AI model, and nothing you enter is sent anywhere. It uses a fictional "Sample City" with placeholder offices and forms; enter any city to see how a preview looks. Real city packs (built from a city's published requirements, with live form links, offices and portal routing) are shown in private demos.

---

*Sample data in the screenshots is for a fictional "Sample City." Survey figures: [Angi / DS News](https://dsnews.com/featured/07-07-2022/renovations-time-sensitive/print/), [Houzz / HBS Dealer](https://hbsdealer.com/news/houzz-stat-building-permits-changes-and-delays).*

© 2026 Christine Portieles. All rights reserved. This repository showcases the project; it does not license its code or content for any use.
