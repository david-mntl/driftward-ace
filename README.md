<p align="center">
  <img src="docs/media/banner.jpg" alt="Driftward Ace: a small ship drifting toward a black hole" width="100%">
</p>

<p align="center">
  <b>I designed the game. A crew of eleven AI agents built it with me.</b><br>
  Python · pygame-ce · WebAssembly (pygbag) · Claude Code · Linear · Playwright · GitHub Actions
</p>

<p align="center">
  <a href="https://david-mntl.itch.io/driftward-ace"><img src="https://img.shields.io/badge/Play_on-itch.io-fa5c5c?style=for-the-badge&logo=itchdotio&logoColor=white" alt="Play on itch.io"></a>
  &nbsp;
  <a href="https://david-mntl.github.io/driftward-ace/"><img src="https://img.shields.io/badge/Play_on-GitHub_Pages-6e40c9?style=for-the-badge&logo=github&logoColor=white" alt="Play on GitHub Pages"></a>
</p>

<p align="center">
  The game is published on <a href="https://david-mntl.itch.io/driftward-ace">itch.io</a> and also runs on <a href="https://david-mntl.github.io/driftward-ace/">GitHub Pages</a>. Both play in any desktop browser, with no install.
</p>

<h2 align="center">See how the agents and I built the game</h2>

<p align="center">
  <a href="https://david-mntl.github.io/driftward-ace/pipeline.html">
    <img src="docs/media/pipeline-preview.jpg" alt="The interactive pipeline page: eight steps from an idea to a playable build" width="88%">
  </a>
</p>

<p align="center">
  <a href="https://david-mntl.github.io/driftward-ace/pipeline.html"><b>Open the interactive pipeline →</b></a><br>
  <sub>Eight steps from an idea to a playable build, the eleven agents behind them.</sub>
</p>

---

## The game

Driftward Ace is an endless dodger for the desktop browser. Gravity always pulls the ship down. The arrow keys push back, and the ship keeps drifting after you let go. There are no weapons. You survive by mastering momentum, and you score by flying close to danger.

## Why this repo exists

This project was made for the course **Multi-Agent AI for Game Development**.

My role was the Director. I wrote the vision, owned the design and made every final call. The agents wrote the specs, the code, the tests and the art scripts. Each agent has one job, follows the contracts, and hands its work on through a written report.

## How it was built

```mermaid
flowchart LR
    D(["Me<br/>(Director)"]) -->|idea| SG{"Scope Guardian<br/>checks it against the GDD"}
    SG -->|approved| AR["Architect<br/>contracts + tasks"]
    AR --> B["Builders<br/>gameplay · UI · art"]
    B --> IR["Reviewer"]
    IR -->|fixes, max 2 rounds| B
    IR --> QA{"QA<br/>tests + edge cases"}
    QA -->|bug| B
    QA -->|pass| IE{"Integration<br/>real browser"}
    IE --> CO(["Me<br/>close-out"])

    GDD[("GDD<br/>source of truth")] -.-> SG & AR & B & QA
```

- The GDD (Game Design Document) is the source of truth. Agents read it before they act, and when a value is missing they ask me before inventing one.
- The agents talk through reports. Each one reads the reports that came before, does its one job and writes its own.
- Every step gets checked. The reviewer reads the code against the contract, QA runs the tests and hunts for edge cases, and the Integration Engineer plays the build in a real browser.
- One command runs a feature from its tasks to a playable build and stops at the first real problem.
- Before release, ten bots play the game and a checker watches every frame for anything the GDD says can't happen.
- The bigger features went through this full pipeline. Small changes, polish and tuning I made directly with Claude Code.

## In numbers

| | |
|---|---|
| Time | ~6 weeks, Oct to Nov 2026 |
| Agents | 11, each defined in one Markdown file |
| Paper trail | 85 code reviews, 138 QA reports, 164 logged design decisions |

## Repository map

```
.claude/
  agents/          the 11 agent definitions (role, trigger, what each may touch)
  skills/          /implement (feature pipeline) and /ui-art-loop (make, judge, refine)
docs/
  design/gdd/      the Game Design Document, the single source of truth
  crew/roster.md   who owns what, and how work moves between agents
  contracts/       technical specs and task files, written by the Architect
  reports/         one report per step: scope, implementation, review, QA, integration
  pipeline.html    the interactive pipeline page
game/
  core/            game rules: physics, hits, lives, score, hazards (pure and deterministic)
  ui/              HUD, screens and animations
  app/             main loop, loading, audio, saves
  waves/           hand-made hazard waves (JSON)
  tuning/          every gameplay value, editable without code changes
  tests/           pytest suite and check.sh
tools/
  wave_check/      plays every wave with real physics and fails unfair ones
  wave_editor/     desktop editor to play, scrub and tune waves
  adversary/       bug-hunting bots and the browser performance probe
  art/             scripts that draw the sprites
scripts/           close-out and contract tools
.github/           CI: lint, types, tests, wave bot, contract check, web build, Pages deploy
```

## Run it locally

To play online, use the itch.io or GitHub Pages links at the top. To run the game on your own machine, open the repo in the dev container and press **F5**. It builds the game, starts a local server and opens the game in your browser. Debug mode, single-wave runs and versioning are in [docs/development.md](docs/development.md).

## Credits

Music, sound, font and art credits are in [game/assets/CREDITS.md](game/assets/CREDITS.md) and on the game's Credits screen.
