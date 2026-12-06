# Draft Advisor

**A Windows desktop app that recommends the best hero pick for your role in Dota 2 and builds the items for that exact draft.**

> The source code is private. This repository is a public overview of the product.

![Draft screen: counter-picks for the carry role and the item build for this draft](screenshots/draft.png)

## What it does

- **Draft from a screenshot.** Pick your role (carry, mid, offlane, support 4 or 5), take a screenshot of the draft and paste it with Ctrl+V. The app recognises every hero on the screen and ranks the best picks for your role, with the win chance and the reasons: who you counter, who you work with, how many games the number is based on.
- **Build for this draft.** For the chosen hero it lays out the starting items, early game, core and late game, and lifts the items that answer the enemy lineup.
- **Smart in-game buying.** Mark what you bought (button, search or a screenshot of your inventory) and it tells you what to get next and how your timings compare with players of your rank.
- **Safe by design.** It never reads game memory or hooks into the client: only a picture from the clipboard and public match data.

### In-game buying

![Buying screen: next item with its usual timing and win rate, plus your own timings](screenshots/buying.png)

<p align="center"><img src="screenshots/build.png" width="420" alt="Counter items for the enemy draft and the full build plan"></p>

## How the recommendations work

```mermaid
flowchart LR
    A[OpenDota and STRATZ APIs] --> B[Collector]
    B --> C[(SQLite: heroes, items,<br/>millions of matches)]
    D[Draft screenshot] --> E[Hero recognition<br/>template matching]
    C --> F[Scoring model]
    E --> F
    F --> G[Ranked picks<br/>and item build]
```

- Hero strength is a win rate on the logit scale for the selected rank bracket.
- Counters and synergies are measured as the deviation from the expected result of a pair, with Bayesian smoothing so rare pairs do not jump to the top.
- Weights are fitted by backtesting on matches the model has not seen, and every change to the model is checked against that test.
- Counter and synergy data covers about 7.3 million Herald to Guardian matches.

## Built with

| Part | Technology |
|---|---|
| App shell | Rust, Tauri 2, Windows installer (NSIS) |
| Interface | React, TypeScript, Tailwind |
| Core | Rust: draft maths, item builds, screenshot recognition without OpenCV |
| Data | Rust collector for the OpenDota and STRATZ APIs, SQLite |

## How the project was run

- Planned in two versions with hour-level estimates, and a week-one go/no-go milestone on the riskiest part (screenshot recognition) before building the rest.
- Decisions, maths and UX are written down in the project docs; each release went through review and QA.

## Author

**Nazar Kutsenko**, product owner and developer · [github.com/4evnq](https://github.com/4evnq)

Data: [OpenDota](https://www.opendota.com) and [STRATZ](https://stratz.com). Dota 2 is a trademark of Valve Corporation. This project is not affiliated with Valve.
