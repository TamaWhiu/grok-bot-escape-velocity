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
    DESKS["Money brief, my daily brief, KOL (QNT on demand)"]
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

**The shadow run.** It started on 4 December 2026 and writes files only, with no database and no Notion yet. It started with 39 X handles and 4 RSS feeds; a 40th handle was added mid-run on 5 December. Final 4–7 Dec shadow run: 40 X handles, 4 RSS feeds, and 235 items kept (~59 a day; 100 on 4 December, 58 on 5 December, 39 on 6 December, 38 on 7 December). Results from 4 December 15:26 SGT through 7 December 19:18 SGT:

| | 4 Dec | 5 Dec | 6 Dec | 7 Dec | Total |
|---|---|---|---|---|---|
| X calls | 17 | 24 | 23 | 14 | 78 |
| Posts returned | 335 | 105 | 60 | 44 | 544 |
| Kept | 100 | 58 | 39 | 38 | 235 |
| Dropped as noise | 41 | 49 | 21 | 23 | 134 |
| Errors | 0 | 0 | 0 | 0 | 0 |

Drops by reason: 75 low-engagement, 41 short, 16 dupe, 2 handle-cap. Peak X calls in a day were 24 on 5 December; peak posts read were 335 on 4 December, 33.5% of the 1,000/day X-read cap. At about 586 bytes per excerpt-only row, 235 items over 4 days projects to about 3.10 MB for 90 days (no full text). 12 handles returned zero posts. The Collector went live on 7 December; desks are switching over one at a time, starting with QNT. The shadow run continues only as a backstop.

## 2. Tuhipa

Tuhipa is a family-connection app I've been trying to build for years, aimed first at Māori families ("Connecting family on their cultural journey"). It is planned after Family Hub, and the repos go back to 2017.

The early Tuhipa app took forever and only ever ran locally with Expo, while Family Hub had its first iPhone build on TestFlight 13 days after its first commit. There's a video of that early version on [tuhipa.com](https://www.tuhipa.com).

![An early Tuhipa app screen. Faces and names are blurred.](images/tuhipa-before.svg)

The original was built on React, Cosmos and Kubernetes with Azure DevOps pipelines.

**What Family Hub taught me for Tuhipa.** Family Hub is where I learnt how to build with bots, and the new Tuhipa is being shaped by it. I'll write the decisions down before any code, so every pull request has to show proof and not just a diff. I'll ship over the air first and need a native build only when something native changes. I'll lock protected behaviours early so the bots can't break what already works. I'll give each kind of data one writer, with security enforced on the server. And I'll keep it free to run until it has to scale.

The rebuild is docs-first: a dedicated repo of feature packs and architecture decision records, which agents then implement from. A two-pass review of the old 2022 app came first, a UI checklist and then an agent scoring each feature Found, Partial or Missing.
