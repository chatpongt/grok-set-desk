# Knowledge layer

The desk keeps two complementary stores: Google Drive for the reports a human reads each day, and an Obsidian vault that is meant to become reusable memory for every bot.

## Google Drive reports

Finished work is saved in Google Drive, in a topic subfolder per subject. The standing GrokBot series use these folders:

- `watchlist` — pre-open, midday, and close
- `ai-bubble` — the morning and afternoon AI-bubble monitors, and related special runs
- `x-watch` — macro voices on X
- `macro-carry` — yen-carry and MOVE
- `npl-monitor` — the NPL / Thai financial-institution monitor
- `stock-research` — name-level research, including IC work

Weekly and special-period series have their own topic folders. This repository does not publish folder identifiers or document links.

A daily 20:00 register job catalogs what was written that day. See [schedule-and-triage.md](schedule-and-triage.md).

## Chatpong-Vault

**Chatpong-Vault** is an Obsidian vault used as a shared second brain. Work on it started on 26–27 November 2026. The intended loop has three steps:

1. **Capture.** Every finished analysis ends with a structured summary note in `00-Inbox`.
2. **Distill.** Inbox notes are checked against numbers and sources, then filed into topic notes. Typical top-level folders are `01-Daily`, `02-Investment`, `03-Knowledge`, and `99-Templates`. Failed checks are flagged for review rather than filed as fact.
3. **Reuse.** Every bot is supposed to search the vault before starting a new analysis, so the desk does not redo work it already did. Drive reports continue as before; the vault is a memory layer, not a replacement for the report series.

The vault is still being built out. The design above is the operating goal.

## Knowledge Library

**LIBRARIAN**, created on 7 November 2026, manages a Knowledge Library that sits alongside the vault. It covers investment reports and broader reference topics such as history, culture, and food. When the desk asks for a fact-check or a reading of a source, LIBRARIAN records the result in the library.

One standing intake path: Grok Bot monitors a public investor-letter series and, when a new letter appears, sends a short Thai summary to the human and forwards the letter to LIBRARIAN for a closer reading and a library record.

## What is not described here

Paths on a personal machine, account names, spreadsheet or document IDs, and the contents of actual notes or reports are omitted on purpose.
