<h1 align="center">query-skyline</h1>

<p align="center">An explorable 3D city that shows how Postgres actually works.</p>

<p align="center">
  <a href="https://github.com/Kosar-Raimptech/query-skyline"><img src="https://img.shields.io/github/stars/Kosar-Raimptech/query-skyline?style=social" alt="GitHub stars"></a>
  <a href="https://github.com/Kosar-Raimptech/query-skyline/commits"><img src="https://img.shields.io/github/last-commit/Kosar-Raimptech/query-skyline" alt="Last commit"></a>
  <a href="https://github.com/Kosar-Raimptech/query-skyline/issues"><img src="https://img.shields.io/github/issues/Kosar-Raimptech/query-skyline" alt="Open issues"></a>
  <img src="https://img.shields.io/badge/language-TypeScript-3178C6" alt="Language: TypeScript">
</p>

query-skyline is a browser-based, 3D visualization of PostgreSQL internals. Buildings represent parts of the engine, and motion shows how they interact. You can follow a query, investigate a growing table, or watch what happens when memory, checkpoints and replication become bottlenecks. The project is a mirror of PGSimCity, and its code, documentation and scenarios are described below.

## Table of contents

- [What it does](#what-it-does)
- [Features](#features)
- [Quick start](#quick-start)
- [Usage](#usage)
- [How much to trust this](#how-much-to-trust-this)
- [Project structure](#project-structure)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

## What it does

The scene is an educational model of PostgreSQL. Each district maps to a part of the server:

| District | What it represents |
|---|---|
| Client sky | Connections arriving from the application tier |
| Postmaster | The supervisor process that forks one backend per connection |
| Backend row | Backend processes; their lighting shows their state, including `idle in transaction` |
| Buffer pool | `shared_buffers` frames, beside `wal_buffers`, the ProcArray, lock table, CLOG and buffer mapping table |
| The excavation | The data directory, where memory ends and storage begins |
| Storage | Heap files as 8 KiB pages, B-trees, TOAST, the FSM and visibility map, the OS page cache and disks |
| WAL district | Backends and the walwriter write WAL; the archiver and walsenders handle shipping |
| Maintenance yard | Checkpointer, background writer, autovacuum launcher and workers |
| Standbys | Walreceivers, startup processes replaying WAL, and lag on each stream |
| Continuity quarter | WAL archive, base backups, point-in-time recovery, delayed replay and leader lease |
| Query lab | Select a backend and watch its statement go through parse, rewrite, plan and execute |

Colour is semantic. WAL is amber, dirty pages are red, clean pages are blue, vacuum is violet, checkpoints are pink, the background writer is teal, replication is orange, storage is green, indexes are aqua and locks are red.

> **Model, not a server.** The city is an educational model. Its numbers and timing are scaled so internals are observable. It is not a running PostgreSQL server and not a production monitor.

## Features

- **Three views:** City (spatial exploration and guided tour), Diagnose (a 2D diagnostic interface that follows a query's path), and Machine (real SQL run through opt-in PGlite beside a 2D architecture board).
- **Guided tour:** Press `T` for a 14-chapter tour that follows one connection from the client through planning, caching, WAL, checkpoints, vacuum and replication.
- **Query tracing:** Press `Enter` to trace one statement. Choosing **Non-HOT UPDATE** shows where it enters the buffer pool, creates WAL and waits to commit.
- **Guided incident:** A vacuum-blockade case asks why a table keeps growing while autovacuum runs. Evidence is recorded per attempt and is not kept across a reload.
- **Cache thrash scenario:** A scenario available from the scenario controls.
- **Accessibility routes:** Lessons include keyboard and text-first routes. The 3D scene and first-person walk have no nonvisual equivalent, as documented in the accessibility notes.
- **No installation for visitors:** Runs in a browser with WebGL2.

## Quick start

Visitors need only a browser with WebGL2 support. To work on a local copy, clone the repository and install the locked dependencies:

```bash
git clone https://github.com/Kosar-Raimptech/query-skyline.git
cd query-skyline
npm ci
```

The project is written in TypeScript and managed with npm (`package.json` and `package-lock.json` are tracked). The available script names are defined in `package.json`; check that file for the commands to start or build the app.

## Usage

The repository contains three HTML entry points. Use the one that matches the view you want:

| Entry point | View |
|---|---|
| [index.html](index.html) | City: the 3D scene, guided tour and vacuum incident |
| [observability/index.html](observability/index.html) | Diagnose: the 2D query-path and diagnostic interface |
| [machine/index.html](machine/index.html) | Machine: real SQL through opt-in PGlite beside the architecture board |

Suggested first steps in the City view:

1. Open the vacuum-blockade case with **Investigate**. Record the table, worker, snapshot and application-owner evidence before choosing an intervention.
2. End the transaction the case establishes as abandoned, then check whether vacuum reclaims row versions. Releasing a snapshot alone is not cleanup.
3. Open **Inspect a page and its row versions** to connect the case to page layout, tuple headers and snapshot diagrams.
4. Press `T` for the guided tour, or `Enter` to trace a single statement.

Pause at any point to read. Challenge mode offers less guidance once you have finished the case.

## How much to trust this

The model's numbers are scaled, and its behaviour is tested against PostgreSQL where the documentation says so. The project is an evolving 0.x prototype with known simplifications.

- The reference is the PostgreSQL 18 major line, with 18.6 as the reviewed reference version. The source branch is `REL_18_STABLE`.
- Known simplifications are listed in [docs/MODEL-ACCURACY.md](docs/MODEL-ACCURACY.md), which also covers formulas and review history.
- Four review rounds are documented. They do not establish complete coverage or make the model an emulator.
- The animation uses a fixed 32-frame ring for bulk reads. This is a historical simplification, not PostgreSQL 18's sizing rule.
- To report a mismatch with PostgreSQL behaviour, use the [PostgreSQL mismatch issue form](https://github.com/Kosar-Raimptech/query-skyline/issues/new?template=postgresql-mismatch.md).

Accessibility details are in [blueprints/ACCESSIBILITY.md](blueprints/ACCESSIBILITY.md). Touch behaviour has been verified with browser emulation, not physical devices.

## Project structure

```text
.
├── index.html                 # City view entry point
├── observability/             # Diagnose view (2D interface)
├── machine/                   # Machine view (PGlite + architecture board)
├── src/
│   ├── core/                  # Shared types, catalog, routes, timebase, themes
│   ├── engine/                # 3D rendering, camera, walk, water, labels, picking
│   ├── sim/                   # Simulation model, MVCC, scenarios, replay, tests
│   ├── observability/         # Diagnose view logic and real-PostgreSQL runtime
│   ├── spine/                 # Architecture, comparison and PostgreSQL oracle data
│   ├── styles/                # CSS for HUD, panels, tour, labels and more
│   ├── ui/                    # UI controls, tour, help, vacuum lesson, search
│   └── world/                 # World access layer
├── machine/                   # Machine view scripts and tests
├── blueprints/                # Audit and roadmap notes (accessibility, knobs, oracle)
├── docs/                      # Model accuracy notes, badges, screenshot
├── evidence/                  # Captured screenshots by feature area
├── public/                    # Favicons and social preview image
└── .github/workflows/         # CI, mutation, oracle and Pages workflows
```

## Development

The source is TypeScript under `src/`, with tests alongside the modules they cover (for example `src/sim/*.test.ts` and `machine/*.test.js`). Several GitHub Actions workflows are defined in `.github/workflows/`:

| Workflow | File |
|---|---|
| CI | [.github/workflows/ci.yml](.github/workflows/ci.yml) |
| Mutation testing | [.github/workflows/mutation.yml](.github/workflows/mutation.yml) |
| Oracle comparison | [.github/workflows/oracle.yml](.github/workflows/oracle.yml) |
| GitHub Pages | [.github/workflows/pages.yml](.github/workflows/pages.yml) |

To work on the code locally:

```bash
npm ci
# then run the scripts defined in package.json, such as the test and build scripts
```

Documentation for the audits lives in `blueprints/`. Model claims should be checked against [docs/MODEL-ACCURACY.md](docs/MODEL-ACCURACY.md) before they are changed.

## Contributing

Contributions are welcome. A typical flow is:

```bash
git clone https://github.com/Kosar-Raimptech/query-skyline.git
cd query-skyline
git checkout -b my-change
npm ci
# make your change and run the test scripts listed in package.json
git commit -am "Describe your change"
git push origin my-change
```

Then open a pull request on GitHub. If your change concerns PostgreSQL behaviour, cite the relevant PostgreSQL documentation or source and say which version you checked. Bug reports and feature requests go in the [issues tab](https://github.com/Kosar-Raimptech/query-skyline/issues).

## License

This project is licensed under the Apache License 2.0, as stated in the upstream [LICENSE](LICENSE) file. See that file for the full terms. The [NOTICE](NOTICE) file is also included in the repository.

## Provenance and credits

query-skyline is a mirror of **PGSimCity** by Nikolay Samokhvalov (NikolayS). The upstream project provides the city model, the three views, the simulation and the documentation that this repository contains.

The git history in this repository has been re-authored to this owner (Kosar-Raimptech). Commits here do not reproduce the upstream author history. For the original project, its development history and its community discussion, refer to the upstream PGSimCity repository

<!-- opensourceads:start -->
<a href="https://opensourceads.com/go/Kosar-Raimptech/query-skyline"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/Kosar-Raimptech/query-skyline/card.svg?theme=light&part=stats&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/Kosar-Raimptech/query-skyline/card.svg?theme=light&part=stats&layout=wide&strip=1" width="100%"><img align="top" width="70.93%" alt="Kosar-Raimptech/query-skyline star, fork and clone history" src="https://opensourceads.com/api/widget/Kosar-Raimptech/query-skyline/card.svg?theme=light&part=stats&layout=side&strip=1"></picture></a><a href="https://opensourceads.com/go/Kosar-Raimptech/query-skyline"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/Kosar-Raimptech/query-skyline/card.svg?theme=light&part=ad&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/Kosar-Raimptech/query-skyline/card.svg?theme=light&part=ad&layout=wide&strip=1" width="100%"><img align="top" width="29.06%" alt="Kosar-Raimptech/query-skyline sponsor" src="https://opensourceads.com/api/widget/Kosar-Raimptech/query-skyline/card.svg?theme=light&part=ad&layout=side&strip=1"></picture></a><a href="https://opensourceads.com"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/Kosar-Raimptech/query-skyline/card.svg?theme=light&part=footer&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/Kosar-Raimptech/query-skyline/card.svg?theme=light&part=footer&layout=wide&strip=1" width="100%"><img align="top" width="100%" alt="Powered by OpenSourceAds" src="https://opensourceads.com/api/widget/Kosar-Raimptech/query-skyline/card.svg?theme=light&part=footer&layout=side&strip=1"></picture></a>
<!-- opensourceads:end -->
