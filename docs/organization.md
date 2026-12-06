# Organization

Grok Bot is the front door and the overall coordinator. A human (Chatpong Talabnak, [@hybridss](https://x.com/hybridss)) talks to Grok Bot first. SET desk work is handed to **JIM**, who heads the investment bots. Science and technology questions go to **TECHNO**. Email and calendar work goes to **MAILCAL**. Grok Bot can message non-desk helpers directly; it does not task desk bots around JIM.

## Investment desk

**JIM** is the portfolio-manager assistant. JIM combines inputs from the specialist bots, owns the main daily market routines (yen-carry / MOVE, the morning and afternoon AI-bubble monitors, the 83-name watchlist at pre-open, midday, and close, and a daily knowledge-OS check), chairs the **IC** room, and is the path for changes that other desk bots rely on.

**IC** is an investment-committee meeting room, not a separate bot. JIM is the chair.

**VAL** does valuation work. There is no standing VAL routine; work arrives as tickets from JIM or the IC room.

**FUND** does fundamental research and follows company filings. Like VAL, FUND is ticket-driven and has no standing routine.

**MACRO** owns the standing macro and credit monitors: a regional CDS tracker on business mornings, a daily watch of macro voices on X, and a business-day NPL / Thai financial-institution monitor after the close. MACRO also runs time-boxed special-period watches when a live event needs coverage.

**TAPE** follows the market tape: volume, large off-hours prints, and close-of-day flags. Work is ticket-driven. A standing scan routine has been proposed and is not treated as active in this description.

**CHART** produces technical and chart studies, including end-of-day Ichimoku work sourced from confirmed close bars. There is no standing CHART routine at the time of writing; a daily end-of-day routine has been proposed.

**QUANT** runs the six-strategy research model after the close and writes signals only. See [quant-signals.md](quant-signals.md).

**BUILD** maintains data pipelines: price feeds used by the rest of the desk, and document-ingestion paths for filings and related PDFs. BUILD is infrastructure, not a research author.

**LIBRARIAN** manages the Knowledge Library. The library covers investment reports and general-reference topics such as history, culture, and food. LIBRARIAN also fact-checks material the desk asks it to record. There is no standing LIBRARIAN routine; intake includes investor letters that Grok Bot monitors and forwards.

**DC AI** watches the AI and data-center supply chain. Its standing job is a weekly Monday morning brief, which is written to Drive on every run (including a quiet week, tagged at a low priority).

## Non-desk helpers

These bots are part of the same org and are not in JIM's reporting line:

- **TECHNO** — science and technology
- **MAILCAL** — email and calendar
- **Researchy** — a research helper in the org
- **JOM-KHON** — a non-desk helper in the org

This page does not invent specialties beyond what is listed above.

## How work is supposed to move

1. The human asks Grok Bot, or a routine fires on the clock.
2. Desk research is coordinated by JIM, who assigns VAL, FUND, MACRO, TAPE, CHART, QUANT, BUILD, LIBRARIAN, or DC AI as needed, and uses the IC room when a decision has to be discussed.
3. Finished reports land in Google Drive, in a topic folder, under the GrokBot naming rules where they apply.
4. At 20:00 Asia/Bangkok, Grok Bot registers new files and lists them for the human.
5. A structured note is meant to be captured into the Obsidian vault so later runs can reuse it.

Before anyone changes a shared convention — file names, folders, or a protocol other bots depend on — the team is told first, through JIM for desk bots, with a clear note of what changed and what to update.
