# FamilyHub

*My first mobile app, and the end of a long stop-start.*

FamilyHub is a private family schedule and data hub for my household, built with Expo and React Native for iPhone and iPad, with a web build too. The backend is Supabase. Updates ship over the air for JavaScript-only changes, and a new native build is needed only when a native module, permission or plugin changes. The web build is published to an Internet Computer asset canister by the FamilyHub pin and deploy workflow in whiu-icp, so the stack runs end to end from the phone app to crypto hosting. Architect plans the work in Grok Bot and launches Cursor cloud agents that write the code and open the pull requests. The repo is private. These numbers come from the GitHub API, read on 5 December 2026.

![FamilyHub screens (details softened)](images/familyhub-collage.svg)

## The numbers

| | FamilyHub app | whiu-icp (website, deploy and pin) |
|---|---|---|
| First commit | 1 Oct 2026 (a blank Expo template) | 25 Aug 2024 |
| Latest activity | 4 Dec 2026 | 4 Dec 2026 |
| Commits | 245 | 106 |
| Merged pull requests | 243 | 53 |
| GitHub releases and tags | 0 and 0 | 0 and 0 |

- **Span:** 64 days from the first FamilyHub commit to the latest one on 4 December.
- **Releases.** I don't use GitHub releases or tags. Each release is written up in `docs/releases` in the app repo, 22 notes from 1.3.1 to 1.4.6.
- **Over-the-air updates** (`ota.yml`): 70 runs, 68 succeeded (97%), from 15 Oct to 4 Dec.
- **FamilyHub pin and deploy** (a workflow in whiu-icp that publishes the web build to an Internet Computer asset canister): 36 runs, 33 succeeded (92%), from 13 Nov to 4 Dec.
- **TestFlight builds** (`testflight.yml`): 13 runs, 4 succeeded, from 14 Oct to 4 Dec. First iPhone build 14 Oct, 13 days after the first commit on 1 Oct. This was the hard part. They ran on GitHub macOS runners; on 4 Dec I locked a rule to move them to Expo.
- **Workflows in the app repo:** 8, covering over-the-air updates, TestFlight, previews, a simulator proof, a docs guard, a protected-behaviours check and a market-data load.

### How a change ships

Tama asks, Architect writes a brief that restates the problem and says what proof is required, a Cursor cloud agent opens a pull request with a proof table and the eight protected behaviours, then CI, then merge. After merge, the change takes one of three routes: an over-the-air update for JavaScript-only changes, a TestFlight build for native changes, or the whiu-icp FamilyHub pin and deploy workflow for the web. All three end with Tama checking on his phone, after which the Notion card is ticked Checked and moved to Done.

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

- **Pin:** a manual workflow that takes a full commit SHA, checks the commit is on master, records it, then deploys that exact build to the ICP canister.
- **OTA vs native:** decided by a runtime fingerprint check (see FamilyHub PRs #249 and #250).
- **Proof table:** [PR #250](https://github.com/TamaWhiu/FamilyHub/pull/250) is an example: its verdict table marked iPhone and iPad NOT VERIFIED until a human checked on a device.

## Key decisions and drivers

FamilyHub has 13 architecture decision records; these are five of the key ones and what drove them.

| Decision | Options weighed | Why | Cost I accepted | Record |
| --- | --- | --- | --- | --- |
| Supabase Free as the online database, locked 8 Oct. The store is an online database, not the ICP canister. The canister hosts the web export only. | Cosmos DB free, which needs a Functions API and Entra External ID, has no row-level security, and whose storage account is not free; Xano free, which allows 10 requests per 20 seconds and is a testing-only plan | Built-in Apple sign-in, Postgres row-level security for the roles on the server, and a Singapore region | A 500 MB cap, a pause after about 7 days idle (daily bot writes keep it active), and no backups on the free plan, so I planned a weekly pg_dump | rule |
| Sync is the only writer of the household item tables, money, Places, document file keys, and task list columns. The phone selects. The writer's default is a dry run. `--apply` is the only write mode. Locked 13 Oct. | The phone as a writer of those rows; live writes by default | Those rows are copies of another system. If the phone could insert them, the phone and Sync would disagree about who last wrote the row | An adult insert of money is refused. Writes wait for an explicit `--apply`. Later, calendar-sync became the only writer of one To Do source (ADR-0012, 29 Oct), and a narrow official-macro exception was approved on 27 Nov. The phone is still not a writer of those tables | ADR-0009 |
| iOS builds with no Mac | Expo cloud (EAS Build and EAS Submit, which GitHub Actions has called since the first TestFlight run on 14 Oct); then GitHub macOS runners for the simulator job; then a 4 Dec rule that TestFlight and simulator builds go to Expo and the GitHub macOS workflows stay disabled | I don't have a Mac. GitHub macOS minutes bill at 10 times. By 4 Dec, 1,800 of 2,000 minutes were used, and about 1,100 of those came from the TestFlight and simulator-proof workflows on macOS | Those billed macOS minutes, then locking the GitHub macOS workflows off and moving the builds to Expo | rule |
| News stored as an excerpt plus a link, not full text. Locked 5 Dec. | Full text; excerpt plus link; link only | An excerpt-only row averaged about 619 bytes. At the shadow-run rate as of 7 Dec 2026 11:20 SGT, shadow run in progress, final report due 7 Dec evening, that is about 4.17 MB per 90 days, which fits against 425 MB free on a 500 MB cap. Keeping full article text was the real risk to the cap (803 MB a year in the high case). Link only would be smaller, but desks would have to open every link to judge an item | No full article in the store. Desks get enough to read, plus the link to go further | News Pipeline ADR-001 |
| Web deploys batched, at most one a day | Many small pin-and-deploy runs | On 4 Dec I locked a rule to batch pin-and-deploy runs instead of many small ones. The capacity watch treats more than one FamilyHub web deploy on the same day as a miss | A web change can wait until the next batched deploy | rule |

## What it does

- A What's On list and Planner for the household's schedule.
- Tabs for What's On, Family and Places, plus a profile. Documents, Portfolio and Macro sit under Family; Trips and Property sit under Places.
- A plain-English Market and Macro view (the screenshots below are from an October web build; the tab layout has changed since).
- Sign in with Apple, with the Supabase backend behind it.

## Screenshots

These come from the app's web build (a web approximation, not native iOS) and show market data only. No family data is in them.

![Market tab, signals in plain English](images/market-signals.svg)

![Macro tab](images/macro.svg)

![The in-app explainer for chart signals](images/chart-signals-explainer.svg)

## What I learned

1. A pull request needs proof, not just a diff. Each one carries screenshots and a table of what is verified.
2. Over-the-air first. Most changes are JavaScript only, so they ship without a new build.
3. Write the rules down, then let the bots follow them. Eight protected behaviours and a docs guard catch regressions before I do.
