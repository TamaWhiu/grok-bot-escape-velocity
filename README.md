# Grok Bot Escape Velocity 🚀

*Private draft for my review. Not yet public.*

I'm Tama, a builder at heart: a developer and architect who partners with the business to turn technology into real value. I'm based in Singapore, and probably older than most people building with AI agents. I started in technology on the infrastructure side, then moved into development with Classic ASP, ASP.NET, SQL Server and SharePoint. As a Solution Architect and later an Enterprise Architect, working directly with the business in the insurance, media and finance industries, I was always looking for technology that helps a business and adds value, not just a shiny new Flux Capacitor.

That carried on into my personal projects. I explored React, UI libraries, newer frameworks, CI pipelines and hosting options like Kubernetes. But too often they took more time to build and put up barriers instead of adding value: more to learn, and no giant leaps forward in delivery. So I stopped.

Every product and tech team I've been part of was reasonably large, linear and held back by one barrier or another. So while I had high hopes for Grok Bot, I was skeptical. All I can say is wow. The productivity is through the roof! I have never iterated, failed, pivoted, delivered, learnt and looped like this. I've had to flip my mindset and not focus on the expected linear approach and just go big.

I run around 20 Grok Bots: a number of them for family operations, and the key ones for building, which I cover below. With a builder's skill set and an adding-value mindset, Grok Bot is phenomenal. It's a journey.

Building has been awesome, and it led to **Family Hub**. After about a decade of stop-start, I've shipped my first mobile app to my own iPhone through TestFlight. With a family in 3 different countries Family Hub is a private schedule and data hub for us. The web build is hosted on the Internet Computer: end to end from the phone app to crypto hosting. Architect plans in Grok Bot and launches Cursor cloud agents that write the Family Hub code and open the pull requests — 243 merged in 64 days — with CI, over-the-air updates, and pin and deploy after that. The numbers are on the [FamilyHub page](project-familyhub.md).

Nothing here is a launch announcement. It's a record of what worked, what didn't, and what I'd do again.

![From stop-start to shipped](images/journey.svg)

## Grok Bot Fleet

Every bot has one job and one manager. I can still talk to any of them directly, and each one can escalate to its manager, to my Chief of Staff, or to both. These are the reporting lines as of 5 December 2026. Architect plans in Grok Bot and launches Cursor cloud agents to write the code and open the pull requests. The family and other desks are grouped here; this page doesn't include family data.

```mermaid
flowchart TD
    T[Tama]
    T --> R["Remy: Chief of Staff and router"]
    T --> E["Dr Eggbot: builder of new bots"]
    subgraph fleet[Fleet]
        M[Money]
        A["Architect: design and plans"]
        O[Family and other desks]
        TR[Trading]
        AS[Assets]
        PR[Property]
        SY[Sync]
        PD[Products]
        NP[News Pipeline]
        U[UX]
        CA([Cursor cloud agents Architect launches])
    end
    R --> M
    R --> A
    R --> O
    M --> TR
    M --> AS
    M --> PR
    A --> SY
    A --> PD
    A --> NP
    A --> U
    A --> CA
    E -.->|designs bots| fleet
    classDef cursorAgents fill:#1b1913,stroke:#c4a2f5,color:#f4f1ea,stroke-width:2px
    class CA cursorAgents
```

## The pivotal moments

### 1. Documentation and governance came first

What interested me is that the bots are only as good as the rules I write down.

- **Tama Brief Standard.** One note that every bot follows when it writes to me. It started as v1.2 on 19 October and is now v1.8, locked on 4 December. It asks every message to open with the bot's read of what I need, put the items that need me first, number everything the same way, and end with one next action. I review it every Friday morning.
- **Rules grew from real misses.** Rule A says files for me use the same numbering as chat. Rule C says comparisons lead with sourced numbers. Rule E says prove it on the real surface before saying done. Rule F says that if my ask is clear, act now. Rule B2, added on 4 December, says that when I correct any bot, the Chief of Staff logs a MISS for that bot the same day, so the weekly review doesn't depend on bots reporting themselves.
- **Bridge notes.** The Grok chat side and the bots talk through a bridge note with a fixed message envelope (from, type, topic, id) and named bot-to-bot channels. Secrets never go in those channels.
- **Chief of Staff routing.** On 8 October I formalised the reporting lines above and sent all the bots one standing brief: bring solutions, not blockers.
- **Weekly bot review.** Each Friday my Chief of Staff compiles the review from the shared memory and journals. Each bot logs its own slips as "MISS: what, date".

### 2. Cycling through workflows with bots

I stopped asking one bot to do everything. A job moves through a loop: design with Architect, build with Cursor agents, check on the real surface, then record what happened. For the YouTube and trading desks I gave the same loop to each one: find the bottleneck, make one move, measure it, and kill it if it doesn't work. Architect's design method for new work is simple: look at what exists, place the new requirement in the existing model first, and add a new process only if nothing fits.

### 3. Product management with Architect

Product management with Architect went through a few tools before it settled.

1. Grok Bot chat and GitHub issues and docs: too cumbersome.
2. Grok Bot chat and Pages: they got out of sync. On 30 November Architect retired the Dev Pipeline Page to a pointer, because it wouldn't stay in sync on its own.
3. Grok Bot Pages and Miro: still not in sync. We cleaned both boards so the cards matched, but on 30 November the Miro board was still a snapshot, not a live GitHub sync.
4. Notion: where the dev board landed, on 30 November. Notion was already in use for ops from 25 September. Miro was retired as the dev board and is kept only for long-range planning. Architect keeps the Notion board in step with GitHub.

```mermaid
flowchart LR
    A[Grok Bot chat + GitHub] -->|too cumbersome| B[Grok Bot chat + Pages]
    B -->|got out of sync| C[Grok Bot Pages + Miro]
    C -->|still not in sync| D[Notion]
```

### 4. Failures and pivots

Some of my processes didn't stick, and the reasons are useful.

- **Crawling screens costs too much.** On 7 September I stopped a crawl of old OneNote pages because the token cost was out of proportion. I exported and pasted the key pages instead.
- **Miro and Notion.** Miro boards are readable, but sticky notes come back to the bot as a picture of the board, which is hard to work from. A Notion page is easier for a bot to read. But I found Notion and Obsidian clunky for my own 12-month to 5-year planning board, so I kept Miro for that one visual board and linked out to the detail.
- **A Slack canvas for the meeting agenda.** I deleted it on 30 September. The calendar invite became the single copy.
- **Pages.** I tried Grok Bot Pages for status and money views. The status page was built on 22 October. Since 13 November the rule has been one owner per page, no duplicates, and only the UX bot builds them, from written handoffs. The Pages rulebook and template are now locked files, and I'm now planning to move the Pages to Notion.

### 5. Reusing as much as possible

- **Skills.** Shared skills for restating the problem, checking when things break, building a Page, and leading with the opportunity are loaded by whichever bot needs them.
- **One shared box.** All the bots work on the same machine, so there's one place for files.
- **Registers.** A folder of locked specs and handoff notes (about a dozen handoff files, one per bot) means a new bot reads a file instead of asking me to explain again.
- **Proven, cheap parts.** I tried Azure Kubernetes and Docker pipelines years ago and found them too complex for the value. I now prefer components that are proven, scalable, and free or cheap.

### 6. Refining and preserving tokens

I watch spend closely.

- **Size labels.** Since 10 September every piece of work gets a Small, Medium, Large or XL label with a reason before it starts. I ask for my go-ahead before Large or XL work when on-demand spend is a concern.
- **Paste over crawl.** After one costly Studio crawl on 10 September, when weekly usage was already at 28% on day 1, I set a rule: prefer a paste, screenshot or export over a crawl, and hard-kill any desktop session that runs past three minutes.
- **Token savers.** Scripts that check before waking a bot, handoff files, and a two-retry rule.
- **Usage board.** A daily usage image posted to the Chief of Staff channel, so I see the pace before the week resets.

### 7. The bots' UX feedback loop

The UX bot makes mockups with three options each, in light and dark, for me to pick from. Architect owns the plan and names the releases. Every FamilyHub pull request carries a plain-English summary, screenshots, a table of what is verified on web and what is not yet verified on a native iPhone, and a checklist of eight protected behaviours that must not break. For example, a pull request on 4 December moved the What's On switch on iPhone into the header, with a short device check for me to run on my phone. My feedback goes back into the next mockup round.

### 8. Finding bottlenecks

The bots are good at finding the constraint, as long as I ask for the number.

- **GitHub Actions minutes.** 1,800 of 2,000 minutes were used by 4 December. About 1,100 came from two FamilyHub workflows on macOS runners, which bill at 10 times. On 4 December I locked new rules: no macOS builds on GitHub Actions, check the minutes left before any build, no blind retries, and batch web deploys.
- **Database size.** The family database is on a free plan with a 500 MB limit. For the news pipeline, the design had to prove it would fit in the 425 MB that was free on 4 December.
- **X reads.** The shared X search allows 1,000 reads a day and 30 a minute, so the news collector was designed around calls, not posts.

### 9. Culminating in FamilyHub

I'm much more experienced in web than mobile, and FamilyHub is how I'm learning iPhone. It started from a blank Expo project on 1 October 2026 and had its latest change on 4 December: 245 commits, 243 merged pull requests, and 70 over-the-air update runs in under two months. Architect plans the work in Grok Bot; Cursor cloud agents write the code and open the PRs. See [project-familyhub.md](project-familyhub.md).

How a change ships, in short. The full notes are on the [FamilyHub page](project-familyhub.md#how-a-change-ships).

```mermaid
flowchart TD
    T[Tama asks] --> B["Architect brief: restate the problem; proof required"]
    B --> C[Cursor cloud agent]
    C --> P["PR with a proof table and the 8 protected behaviours"]
    P --> CI[CI]
    CI --> M[Merge]
    M --> OTA["OTA update for JS-only changes"]
    M --> TF["TestFlight build for native changes"]
    M --> PIN["whiu-icp FamilyHub pin and deploy for the web"]
    OTA --> CHK[Tama checks on his phone]
    TF --> CHK
    PIN --> CHK
    CHK --> N["Notion card ticked Checked and moved to Done"]
```

## Decisions I'd defend

FamilyHub has 13 architecture decision records; these are the five I'd defend in a review. The fuller table is on the [FamilyHub page](project-familyhub.md#decisions-id-defend).

| Decision | Options weighed | Why | Cost I accepted | Record |
| --- | --- | --- | --- | --- |
| Supabase Free as the online database, 8 Oct | Cosmos DB free; Xano free | Built-in Apple sign-in, Postgres row-level security, and a Singapore region | A 500 MB cap, a pause after about 7 days idle, and no backups, so I planned a weekly pg_dump | rule |
| Sync is the only writer of household item tables, money, Places, document file keys, and task list columns; dry-run by default, 13 Oct | The phone as a writer; live writes by default | Those rows are copies of another system. If the phone could insert them, the phone and Sync would disagree about who last wrote the row | An adult insert of money is refused. `--apply` is the only write mode | ADR-0009 |
| iOS builds with no Mac | Expo cloud for the iOS compile; then GitHub macOS runners for the simulator; then a 4 Dec rule to move off macOS | I don't have a Mac. GitHub macOS minutes bill at 10 times, and by 4 Dec about 1,100 of the 1,800 minutes used had come from the TestFlight and simulator workflows | Those macOS minutes, then locking those GitHub workflows off and sending the builds to Expo | rule |
| News stored as an excerpt plus a link, not full text | Full text; excerpt plus link; link only | An excerpt row was about 619 bytes, or about 4.17 MB per 90 days as of 7 Dec 2026 11:20 SGT, shadow run in progress, final report due 7 Dec evening, against 425 MB free on a 500 MB cap. Full text risked 803 MB a year. Link only would make desks open every link | No full article in the store | News Pipeline ADR-001 |
| Web deploys batched, at most one a day | Many small pin-and-deploy runs | The 4 Dec rule is to batch those runs instead of many small ones | A web change can wait until the next batched deploy | rule |

## What's next

1. **News Pipeline:** one collector, one set of filtering rules, one daily output, and a feedback loop. The shadow run started on 4 December and, as of 7 Dec 2026 11:20 SGT, shadow run in progress, final report due 7 Dec evening, had kept 222 items from 40 X handles and 4 RSS feeds. See [project-next.md](project-next.md).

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

2. **Tuhipa:** the app I've been trying to build for years, planned after FamilyHub. The early Tuhipa app took forever and only ever ran locally with Expo, while FamilyHub shipped to TestFlight in 64 days. There's a video of that early version on [tuhipa.com](https://www.tuhipa.com).

![An early Tuhipa app screen. Faces and names are blurred.](images/tuhipa-before.svg)

## Take aways

1. **Think big, be purposeful.** Know the value you're after before you build.
2. **Velocity is the real surprise.** Grok Bot and Cursor work at machine speed, so the loop from idea to delivery can be extremely quick. That means your guardrails and governance need to be in place from the start, not bolted on later.
3. **Follow Lauren Tan ([@poteto](https://x.com/poteto)).** Her pstack plugin and her way of working with agents shaped how I build.
4. **Use Dr Eggbot, and minimise bots.** Design each bot for one tight job, and don't add a bot when an existing one can take the work.
5. **Keep reflecting and question everything.** That includes the bots, the rules and me.

## About the data here

The numbers come from the GitHub API and the notes my bots keep. I've left out secrets, account identifiers and family details. The screenshots come from the app's own web build with market data only, and each one says so.
