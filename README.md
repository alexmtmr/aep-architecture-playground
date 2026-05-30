# AEP Architecture Playground

An interactive walkthrough of how Adobe Experience Platform fits together, built for enterprise IT and solution architects.

## What it is

A single-page, self-contained HTML artifact used in pre-sales and solution architecture conversations. It explains the platform from data sources all the way to delivered experiences — and the design rationale behind each component — without requiring a slide deck or a live AEP environment.

The diagram is organised into four zones:

1. **System onboarding** — Web SDK, Mobile SDK, batch and streaming sources.
2. **Profile and data management** — the AEP Hub and the AEP Edge, including profile, data lake, identity, and governance.
3. **Platform applications** — Real-Time CDP, Journey Optimizer, Customer Journey Analytics, and the apps layered on top of the platform.
4. **Engagement channels** — the downstream destinations and channels that deliver experiences.

Two audience models are available via a toggle:

- **B2C** — individual profiles, real-time personalization, marketing-led use cases.
- **B2B** — accounts and buying groups, opportunity-aware experiences.

## How to view it

No build step, no server, no dependencies to install:

```
open AEP_Architecture_Playground.html
```

Or just double-click the file. Any modern desktop browser works (Chrome, Safari, Firefox, Edge). An internet connection is needed once on first load so Google Fonts can fetch Fraunces, Geist, and JetBrains Mono.

## Features

- **Clickable zones and blocks** — every component opens a right-side detail panel with its purpose, design rationale, and relevant guardrails.
- **Guided architecture tour** — a step-through scenario that animates through the diagram and narrates how data flows end to end.
- **B2C / B2B toggle** — re-frames the same architecture for the two audience models.
- **Guardrail callouts** — hard limits, soft limits, and informational notes attached to the relevant components.
- **Dataflow semantics** — real-time vs. batch paths are visually distinguished.

## Project structure

```
.
├── AEP_Architecture_Playground.html   # The entire artifact: HTML, inlined CSS, inlined JS, inlined SVG
├── README.md
└── .gitignore
```

Everything lives in the one HTML file by design — it travels well over email, SharePoint, or a USB stick, and renders identically wherever it lands.

## Tech notes

- Plain HTML, CSS, and JavaScript. No framework, no bundler, no build step.
- The diagram is a hand-authored SVG with declarative `data-id` hooks; the script layer wires up the detail panel, the tour, and the audience toggle.
- Fonts: **Fraunces** (display), **Geist** (UI), **JetBrains Mono** (code), loaded from Google Fonts.
- Designed for desktop viewing — the canvas is `1320 x 1010` and not optimised for narrow mobile widths.

## Status

Working artifact. Used in pre-sales conversations as a live alternative to static architecture slides. Edits are made directly to the HTML file.
