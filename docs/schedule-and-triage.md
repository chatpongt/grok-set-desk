# Schedule, naming, and triage

All times below are Asia/Bangkok (ICT, UTC+7). A routine may land about 5–15 minutes after the stated time. Session-tied jobs run on SET business days, Monday through Friday.

## Daily clock

| Time | Run name | What it is | Owner | Cadence |
| --- | --- | --- | --- | --- |
| 07:05 | `yencarry` | Yen-carry and MOVE monitor | JIM | Daily |
| 07:15 | `xwatch` | Macro voices on X | MACRO | Daily |
| 07:30 | — | Regional CDS tracker | MACRO | Business days |
| 07:45 | `aibubble-0745` | AI-bubble monitor, morning pass | JIM | Business days |
| 08:10 | — | Knowledge OS check | JIM | Daily |
| 08:30 | `preopen` | 83-name watchlist, pre-open | JIM | Business days |
| 12:45 | `midday` | Watchlist, midday | JIM | Business days |
| 16:45 | `aibubble-1645` | AI-bubble monitor, afternoon pass | JIM | Business days |
| 17:15 | `close` | Watchlist, close | JIM | Business days |
| ~18:23 | — | Six-strategy signals after the close | QUANT | Business days |
| ~18:30 | `npl` | NPL / Thai financial-institution monitor | MACRO | Business days |
| 20:00 | — | Report register (catalog only) | Grok Bot | Daily |

JIM also has a mid-morning name-by-name review slot when a review queue is open. That slot is not treated as a standing Drive series in the table above.

## Weekly and special-period jobs

- **Monday, around 08:00** — DC AI, AI / data-center supply-chain watch (`dcai-watch`). The brief is written every run. A quiet week is still filed, at a low priority.
- **Monday, around 09:30** — JIM, US-credit briefing from New York Fed sources (`uscredit`).
- **Time-boxed monitors** — stood up for a defined window when a live event needs coverage, then retired. These use the same naming and header rules.

## File naming

From 4 December 2026, new GrokBot files are named at creation, and that name is permanent:

```text
YYYY-MM-DD_P[0-3]_GrokBot_[run-name]
```

Examples of the pattern (not live files):

```text
2026-12-05_P1_GrokBot_preopen
2026-12-05_P2_GrokBot_xwatch
2026-12-05_P0_GrokBot_close
```

Files stay in the existing topic folders: `watchlist`, `ai-bubble`, `x-watch`, `macro-carry`, `npl-monitor`, and `stock-research`, plus topic folders for weekly or special-period series. Older files are left under whatever name they already have.

An earlier register scheme used a `CODE-NNN YYYY-MM-DD title` pattern and still appears on historical files. The daily register may still assign a writer code in the sheet. It does not bulk-rename those files to the new pattern.

## Priority (P0–P3)

A file is tagged **P0** when any of these hold:

- a financial-vulnerability score at or above 7
- a large off-hours print, or breaking news, on a name in the desk's core list
- USD/JPY, CDS, or KRE breaking a danger threshold

P1–P3 are assigned by the writing bot for everything else. Priority is a property of that day's file, not of the series. A tracker that keys on `P0` will false-alarm or miss a run. Match on the date plus the run name (`_GrokBot_npl`, `_GrokBot_preopen`, and so on).

## Morning Triage Header

Every GrokBot document starts with these six lines, in this order:

```text
DATE: YYYY-MM-DD
SOURCE_AI: GrokBot
PRIORITY: P0 | P1 | P2 | P3
DECISION_REQUIRED: Yes | No, plus a short cue if Yes
KEY_DELTA: One-line change versus the previous run
NEEDS_UPDATE: What, if anything, should be refreshed
```

Sample only — not a live report:

```text
DATE: 2026-12-05
SOURCE_AI: GrokBot
PRIORITY: P2
DECISION_REQUIRED: No
KEY_DELTA: One-line change versus the previous run
NEEDS_UPDATE: What, if anything, should be refreshed
```

The body of the report follows the header, in Thai.

## Report register

At 20:00 Asia/Bangkok, Grok Bot walks the report folders and catalogs new files in a Google Sheet register. The job:

- lists new files for the human, with P0 first
- assigns a writer code and sequence number (known prefixes include JIM, MACRO, DCAI, and LIB; AUTO and EXT cover other sources)
- fills the code column for files already in the GrokBot topic folders, and leaves those file names untouched
- may rename a *new* file elsewhere only if that file's `createdTime` is under 24 hours and the name is not already in triage format
- must never bulk-rename files older than 24 hours, because a Drive rename rewrites `modifiedTime`

The register is a catalog, not a second copy of the research.
