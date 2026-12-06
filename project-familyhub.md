# FamilyHub

*My first mobile app, and the end of a long stop-start.*

FamilyHub is a private family schedule and data hub for my household, built with Expo and React Native for iPhone and iPad, with a web build too. The backend is Supabase. Updates ship over the air for JavaScript-only changes, and a new native build is needed only when a native module, permission or plugin changes. The web build is published to an Internet Computer asset canister by the FamilyHub pin and deploy workflow in whiu-icp, so the stack runs end to end from the phone app to crypto hosting. Architect plans the work in Grok Bot and launches Cursor cloud agents that write the code and open the pull requests. The repo is private. These numbers come from the GitHub API, read on 5 December 2026.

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
