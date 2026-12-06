# What's next

## 1. News Pipeline

**The problem.** I follow a lot of sources: X accounts, YouTube channels, changelogs and websites. The goal is to collect each one once, and let every desk take only its own slice.

**The design** (locked on 4 December 2026):

1. **Collector.** One collector for all sources. It does housekeeping only: drop posts under 40 characters, dedupe by URL, keep at most 15 posts per handle per day, and add basic tags.
2. **Staged.** Raw items are stored as excerpts only, in Supabase, and purged weekly if nobody picked them up.
3. **Rules.** A separate step reads the staged rows and picks each desk's slice according to its contract. Rules can be re-run without collecting again.
4. **Output.** One daily output in Notion. A new desk opts in with a new contract row, not new code.
5. **Feedback loop.** Useful or noise, fed back to tune the filters.

![News Pipeline design](images/news-pipeline.svg)

```mermaid
flowchart TD
    SRC["Sources: X handles, RSS, X queries, websites, APIs, YouTube"]
    COL["Collector: housekeeping"]
    SB["Supabase: staged excerpts"]
    NS["Notion: News Sources and Contracts"]
    RUL["Rules engine"]
    DESKS["Money brief, Tama Daily, KOL (QNT on demand)"]
    OUT["Daily Notion output"]
    FB["Feedback: useful or noise"]
    SRC --> COL
    NS --> COL
    COL --> SB
    SB --> RUL
    NS --> RUL
    RUL --> DESKS
    RUL --> OUT
    DESKS --> FB
```

**Limits it was designed around.**

- X reads: 1,000 a day and 30 a minute, shared, so collection is grouped into about 4 queries of 10 to 12 handles each.
- Database size: the planned usage is about 39 MB in the middle case and 114 MB in the high case, against 425 MB free on 4 December.
- Sources: 137 registered, 130 of them active, on 4 December.

**The shadow run.** It started on 4 December 2026 and writes files only, with no database and no Notion yet. It started with 39 X handles and 4 RSS feeds; a 40th handle was added mid-run on 5 December. The interim day-1 report at 15:22 SGT on 5 December (Singapore time): 40 X handles, 4 RSS feeds, and 152 items kept (100 on 4 December, 52 so far on 5 December). Results from the first two runs on 4 December (15:26 and 19:18 Singapore time):

| | Run 1 | Run 2 | Total |
|---|---|---|---|
| X calls | 11 | 6 | 17 |
| Posts returned | 248 | 87 | 335 |
| Kept | 92 | 8 | 100 |
| Dropped as noise | 37 | 4 | 41 |
| Errors | 0 | 0 | 0 |

The trial was shortened to 1 to 3 days on 4 December, with a report after day 1.

## 2. Tuhipa

Tuhipa is a family-connection app I've been trying to build for years, aimed first at Māori families ("Connecting family on their cultural journey"). It is planned after FamilyHub, and the repos go back to 2017.

The rebuild is docs-first: a dedicated repo of feature packs and architecture decision records, which agents then implement from. A two-pass archaeology of the 2022 app came first — a UI checklist, then an agent scoring each feature Found, Partial or Missing. Cosmos and GetStream were named in earlier archives, but that pass did not establish them as live in the 2022 app.
