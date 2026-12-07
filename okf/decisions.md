---
type: Reference
description: Design decisions evident in the code and AGENTS.md.
tags: [userscript, decisions]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- Episode parsing lives only in core `Ytk.parseEpisode`. No second regex table here.
- Unparseable titles are skipped and counted, never guessed.
- Range is observed (min to max present), so a series starting at 2 does not report 1 missing.
- Grouping by season avoids a season restart looking like many duplicates. Titles without a season go to "Season unknown".
- Duplicates list their titles, capped at 12. Unnumbered titles list is capped at 20.
- Only loaded rows are read. The panel warns to scroll first.
- `GM_xmlhttpRequest` and `@connect *` stay because the shared settings popup has an AI section.
- `onSave` re-merges script keys because core `openSettings` drops unknown keys.
- No `innerHTML`; one menu entry; shared toolbar and panel only.
