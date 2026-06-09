# project-second-soil

A turn-based strategy game about building a sustainable economic engine on a distant exoplanet. You are a pioneer, not a conqueror. You had one chance to pack your wagon. Now make it work.

Spiritual ancestors: **M.U.L.E.**, **Oregon Trail**.

---

## Status

Early design phase. Core loop in development.

## Tech

- **Engine:** Godot
- **Language:** GDScript

## Project Structure Conventions

Scenes and scripts are co-located by feature, not separated by type.

```
scenes/
  main/
    main.tscn
    main.gd
  market/
    market.tscn
    market.gd
  win/
    win.tscn
    win.gd
```

## Docs

Design documentation lives in [`docs/`](docs/):

- [`CURRENT-MILESTONE.md`](docs/CURRENT-MILESTONE.md) — Current medium-term milestone: scope, definition of done, and implementation spec
- [`GDD.md`](docs/GDD.md) — Game Design Document
- [`CONSTRAINTS.md`](docs/CONSTRAINTS.md) — Immutable decisions
- [`DECISIONS.md`](docs/DECISIONS.md) — Decision log (ADR-style)
- [`GLOSSARY.md`](docs/GLOSSARY.md) — Shared vocabulary for design discussions
- [`SYSTEMS.md`](docs/SYSTEMS.md) — Systems specifications (how mechanics work)
- [`BACKLOG.md`](docs/BACKLOG.md) — Sequenced build backlog (NOW / NEXT / LATER / DONE)
- [`DESIGN-BACKLOG.md`](docs/DESIGN-BACKLOG.md) — Holding area for design topics not yet sequenced into the build order. Once sequenced, a topic moves to BACKLOG.md as an explicit `[Design]` step. `second-soil-inbox` routes candidates here; `second-soil-design` pulls from here.
- [`PLAYTEST_LOG.md`](docs/PLAYTEST_LOG.md) — Playtest session notes
- [`milestones/`](docs/milestones/) — Completed milestones, archived by name (e.g., `MILESTONE-ALPHA.md`)

## Document Conventions

- **GDD tracks design intent, not project state.** What's deferred, what's next, and what's currently out of scope belong in BACKLOG.md and DECISIONS.md. Do not add project-state commentary to GDD.md.
- **Always check GLOSSARY.md before using domain terms** in any project document. If a term is used inconsistently, flag it and defer to the glossary definition.

## Milestone Convention

- `docs/CURRENT-MILESTONE.md` always describes the active milestone. It is the authoritative scope and spec for what is being built right now.
- When a milestone ships: copy `CURRENT-MILESTONE.md` to `docs/milestones/MILESTONE-<NAME>.md` (e.g., `MILESTONE-ALPHA.md`), then replace `CURRENT-MILESTONE.md` with the next milestone definition.
- Update `docs/milestones/README.md` to list the newly archived milestone.
- The `second-soil-kickoff` skill surfaces the current milestone at session start.

## Capture

- [`_inbox.md`](_inbox.md) — Scratch capture. Process with `second-soil-inbox` skill.
