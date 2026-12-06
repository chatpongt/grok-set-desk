# Lessons learned

These are operating rules the desk had to learn in production. They are written here because they are about the system, not about any one name or report.

## Name a file correctly at creation; do not bulk-rename the past

A Google Drive rename rewrites `modifiedTime`. A register or tracker that "standardizes" old titles will make a month-old file look as if it moved today, and the true activity date is lost.

Since 4 December 2026 the rule is: new GrokBot files are born with the triage name; files in the standing GrokBot folders are never renamed by the register job; files older than 24 hours are never bulk-renamed. Historical files may still carry an older `CODE-NNN` title. That is acceptable.

## Tell the team before changing a shared convention

On 3 December 2026, report names were changed without notice. Other bots were still looking for the old pattern. The standing rule, flagged that day, is: before renaming reports, moving folders, or changing a convention other bots rely on, tell the team first. For desk bots, that notice goes through JIM, and it says what changed and what to update.

## Match a schedule on the run name, not on the priority tag

Priority is computed on the day. The same close run can be P2 on a quiet session and P0 when a core-list name prints a large off-hours trade. A tracker that expects a file at a given P level will false-alarm (the run landed, but under a different P) or miss it. Match on the date plus the run name (`_GrokBot_npl`, `_GrokBot_close`, and so on).

## Verify, then finish

The standing rule is not to report an item as unresolved or "not sure." Use file metadata, folder placement, and other bots' records, and come back with what was actually checked.

## Prefer a confirmed price source, and label everything else

Desk price work standardized on TradingView closes after cross-checks against other feeds. Fallback sources may still appear in a file; they stay labeled unverified. A missing close is reported as missing. This matters for QUANT signals, for watchlist marks, and for any valuation file that has to stay current after 17:15.

## Related reading

The naming and register rules that encode the first three lessons are in [schedule-and-triage.md](schedule-and-triage.md).
