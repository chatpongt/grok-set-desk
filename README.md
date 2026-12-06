# grok-set-desk

**โต๊ะวิจัยหุ้น SET ที่รันด้วยทีมบอทบน Grok Bot**

A production multi-agent equity-research desk for the Stock Exchange of Thailand (SET), built on [Grok Bot](https://grok.com). It is a working system, not a demo: specialist bots, Bangkok-time routines, a shared report register, and a standing triage protocol.

Built by Chatpong Talabnak ([@hybridss](https://x.com/hybridss)). This repository describes the system and its workflows. It contains no portfolio data, no research conclusions, and no internal documents.

## Why this is here

I run a SET equity desk at a Thai securities firm. The desk needed a way to watch macro risk, tape, valuation, and company fundamentals every session, then land the output in one place a human can triage before the open.

Grok Bot is the front door and the coordinator. Specialist bots do the work. Routines fire on an Asia/Bangkok clock. Every new report is named with a priority and a run name at the moment it is created, and a daily register job catalogs what was written.

The reason for publishing this, for a Grok-team audience, is straightforward: Grok Bot is already being used as the operations layer of a live research desk, not only as a chat interface.

## Architecture

```mermaid
flowchart TB
  User["Desk lead / @hybridss"]
  GB["Grok Bot — front door and coordinator"]
  User --> GB
  GB --> JIM["JIM — PM and desk lead"]
  GB --> Help["Non-desk helpers: TECHNO, MAILCAL, Researchy, JOM-KHON"]
  JIM --> IC["IC room — investment committee"]
  JIM --> VAL["VAL — valuation"]
  JIM --> FUND["FUND — fundamentals"]
  JIM --> MACRO["MACRO — macro and credit"]
  JIM --> TAPE["TAPE — flow and tape"]
  JIM --> CHART["CHART — technicals"]
  JIM --> QUANT["QUANT — signals"]
  JIM --> BUILD["BUILD — data pipelines"]
  JIM --> LIB["LIBRARIAN — knowledge library"]
  JIM --> DCAI["DC AI — AI infrastructure"]
  JIM --> Drive["Google Drive reports and daily register"]
  MACRO --> Drive
  QUANT --> Drive
  DCAI --> Drive
  GB --> Drive
  LIB --> Vault["Obsidian vault — second brain"]
  GB --> Vault
```

## The desk, briefly

| Bot | Role |
| --- | --- |
| **Grok Bot** | Front door for the human, coordinator across the org, owner of the daily report register |
| **JIM** | Portfolio-manager assistant and head of the investment bots; chairs the IC room |
| **VAL** | Valuation work, ticket-driven |
| **FUND** | Fundamental research and filings, ticket-driven |
| **MACRO** | Macro, credit, and financial-stability monitors |
| **TAPE** | Market tape, volume, and large-print follow-up, ticket-driven |
| **CHART** | Technical and chart work, including end-of-day studies |
| **QUANT** | After-close signals from a six-strategy research model; no live orders |
| **BUILD** | Data pipelines for prices and document ingestion |
| **LIBRARIAN** | Knowledge library: investment material plus general-reference topics |
| **DC AI** | Weekly AI and data-center supply-chain watch |
| **IC** | A meeting room chaired by JIM, not a separate bot |

Non-desk helpers include **TECHNO** (science and technology), **MAILCAL** (email and calendar), **Researchy**, and **JOM-KHON**. Desk work is routed through JIM; Grok Bot can message non-desk bots directly.

An 83-name SET universe is the shared coverage set for watchlist and signal work. A smaller core list is used in the priority rules. This repository does not list those names.

More detail: [docs/organization.md](docs/organization.md).

## Daily cadence (Asia/Bangkok, UTC+7)

Routines typically land within about 5–15 minutes of the stated time. Session-tied jobs run on SET business days (Monday–Friday).

| Time | Run | Owner | Cadence |
| --- | --- | --- | --- |
| 07:05 | Yen-carry and MOVE monitor | JIM | Daily |
| 07:15 | Macro voices on X | MACRO | Daily |
| 07:30 | Regional CDS tracker | MACRO | Business days |
| 07:45 | AI-bubble monitor, morning | JIM | Business days |
| 08:10 | Knowledge OS check | JIM | Daily |
| 08:30 | Watchlist pre-open | JIM | Business days |
| 12:45 | Watchlist midday | JIM | Business days |
| 16:45 | AI-bubble monitor, afternoon | JIM | Business days |
| 17:15 | Watchlist close | JIM | Business days |
| ~18:23 | Six-strategy signals | QUANT | Business days |
| ~18:30 | NPL / Thai financial-institution monitor | MACRO | Business days |
| 20:00 | Report register | Grok Bot | Daily |

Weekly and special-period jobs also run, including a Monday morning AI / data-center supply-chain watch (DC AI, around 08:00) and a Monday US-credit briefing drawn from New York Fed sources (JIM, around 09:30). Time-boxed monitors are stood up when a live event needs coverage, then taken down.

Desk reports are written in Thai. This README is in English for a Grok-team audience.

## Naming and Morning Triage

From 4 December 2026, every new GrokBot file is named at creation:

```text
YYYY-MM-DD_P[0-3]_GrokBot_[run-name]
```

Example of the pattern (not a live file): `2026-12-05_P1_GrokBot_preopen`.

A file is tagged **P0** when any of these hold:

- a financial-vulnerability score at or above 7
- a large off-hours print, or breaking news, on a name in the desk's core list
- USD/JPY, CDS, or KRE breaking a danger threshold

Otherwise the writing bot tags the file P1–P3. Trackers should match on the date plus the run name, not on the P level, because priority can change from day to day.

Every document starts with a six-line Morning Triage Header. This is the format, with placeholder values:

```text
DATE: 2026-12-05
SOURCE_AI: GrokBot
PRIORITY: P2
DECISION_REQUIRED: No
KEY_DELTA: One-line change versus the previous run
NEEDS_UPDATE: What, if anything, should be refreshed
```

Destination folders stay as they are: `watchlist`, `ai-bubble`, `x-watch`, `macro-carry`, `npl-monitor`, and `stock-research`. The register job does not rename files in those folders, and it must never bulk-rename files older than 24 hours: a rename changes Google Drive `modifiedTime` and erases the true activity date.

Full rules: [docs/schedule-and-triage.md](docs/schedule-and-triage.md).

## Report register and knowledge layer

A daily 20:00 routine catalogs new Drive reports, assigns a writer code and sequence number, and lists them for the desk. Known writer prefixes include JIM, MACRO, DCAI, and LIB, plus AUTO and EXT for other sources. The job fills the register; it does not rewrite titles on the existing GrokBot series.

**Chatpong-Vault**, an Obsidian vault, is the shared second brain: capture a structured note at the end of an analysis, distill it into topic notes after a source check, and have bots search the vault before starting new work. Drive reports continue in parallel. LIBRARIAN keeps the broader knowledge library and files material the desk asks it to record, including investor letters that Grok Bot monitors.

See [docs/knowledge.md](docs/knowledge.md).

## Quantitative research

QUANT runs a research model, not a live trading book. Six long-only strategies, taken from a public open-source library, were backtested on the 83-name SET universe with fees and slippage included: SMA crossover, RSI reversion, RSI dip-buy, trend pullback, breakout, and stop-loss.

On business days, around 18:23, QUANT compares official close prices (TradingView as the primary source) with the model and writes entry and exit *signals only*. Other price sources, when used, are labeled unverified. Nothing in this workflow places an order. This repository does not publish backtest results or daily signal output.

See [docs/quant-signals.md](docs/quant-signals.md).

## Lessons learned

- **Do not bulk-rename old files.** Renaming a Google Drive file changes `modifiedTime`. Name files correctly at creation, and leave files older than 24 hours alone.
- **Tell the team before changing a shared convention.** Report through JIM for desk bots, and say what changed and what to update.
- **Match schedules on the run name, not the priority tag.** A close report can be P2 one day and P0 the next.
- **Verify, then finish.** Do not leave an item as unresolved. Use file metadata, folders, and other bots' records, and report only what was checked.
- **Prefer a confirmed price source, and label everything else.** Desk price work standardized on TradingView closes.

A slightly fuller write-up is in [docs/lessons.md](docs/lessons.md).

## Built with Grok Build

The filing intake that feeds this desk, and two side apps, were built or improved with [Grok Build](https://grok.com), xAI's cloud coding agent. FolioForge downloads company filings (56-1 / One Report, MD&A, financial statements, Opportunity Day presentations) into a local inbox. A paired PDF pipeline then converts Thai-language documents to Markdown, HTML, and JSON, using text-layer extraction where it is clean and OCR (including Tesseract) where it is not, so the bots can read the filings.

Two other Grok Build apps, both private and unpublished, so they are described rather than linked:

- **กาลทัศน์ (Kalathat, "a view of time")** — a Thai-language history research app that produces an archive sheet for any event (economy, society, politics, technology, plus overview, timeline, and sources), with on-demand Grok research, read-aloud, and Markdown export.
- **Midori Tally (นับจาน Midori)** — a React POS-style counter for Katsu Midori conveyor-sushi plates (12 colors, 40–180 THB), with bill splitting, a 10% service charge, and a Menu POS mode for other chains.

The full list of sessions, stacks, and project status is in [docs/grok-build-projects.md](docs/grok-build-projects.md).

## What's not in this repository

This is a public description of a live desk. It deliberately omits holdings, orders, target prices, client information, P&L, ticker lists, backtest statistics, internal documents, and any Drive or spreadsheet identifiers.

Content © 2026 Chatpong Talabnak
