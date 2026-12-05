# Projetos

## Metadata

- status: `active`
- authority: `router`
- last_verified: `2026-10-05`
- review_when: `official project registry changes`
- supersedes: `Projetos/README.md before Governance v2`
- superseded_by: `none`

Stable registry of official projects and entrypoints. Portfolio status and allowed work live only in `../08_Coordenacao_Agentes/Prioridades_Estudio.md`; technical baselines live in each `implementation/current-status.md`.

## Registry

- `JogoDaCopa/`: PC Windows editor-first third-person football/minigames project. Entry: `AGENTS.md`; state: `implementation/current-status.md`; QA: `qa/QA_INDEX.md`; universe: `STUDIO_CORE.md` = `none`.
- `FpsPlayground/`: PC editor-first FPS laboratory. Entry: `AGENTS.md`; state: `implementation/current-status.md`; QA: `qa/QA_INDEX.md`; universe: `STUDIO_CORE.md` = `none`.
- `draxos-roguelike-cardgame/`: Steam/PC menu-first roguelike cardgame with ship hub, run map, Souls, relics and lane battles.
  Entry: `AGENTS.md`; state: `implementation/current-status.md`; QA: `qa/QA_INDEX.md`; universe: `STUDIO_CORE.md` = `shared`.
- `draxos-mobile/`: Android/PC/browser PVE Arena-first autobattler with Refugio/Base and server-authoritative backend.
  Entry: `AGENTS.md`; state: `implementation/current-status.md`; QA: `qa/QA_INDEX.md`; universe: `STUDIO_CORE.md` = `shared`.
- `rpg-isometrico/`: campaign-first isometric action RPG. Product canon: `docs/canon/`; state: `implementation/current-status.md`; QA: `qa/QA_INDEX.md`; universe: `STUDIO_CORE.md` = `shared`.
- `rpg-turnos/`: turn-based exploration RPG-cardgame with independent mechanics. State: `implementation/current-status.md`; QA: `qa/QA_INDEX.md`; universe: `STUDIO_CORE.md` = `shared`.
- `_conceitos/mobile-universe/`: read-only design archive already promoted into DraxosMobile; never implement here.

## Routing

| Assunto | Entrada do projeto | Estado técnico local |
| --- | --- | --- |
| Super Campeao, futebol, bola e gols | [JogoDaCopa](JogoDaCopa/README.md) | [Consultar a baseline](JogoDaCopa/implementation/current-status.md#baseline) |
| Arena FPS, hitscan e jump pads | [FpsPlayground](FpsPlayground/README.md) | [Consultar a baseline](FpsPlayground/implementation/current-status.md#implemented-baseline) |
| Ship Hub, mapa de run, Souls, relíquias e lanes | [draxos-roguelike-cardgame](draxos-roguelike-cardgame/README.md) | [Consultar a baseline](draxos-roguelike-cardgame/implementation/current-status.md#baseline-preservada) |
| Arena PvE, Refúgio, browser e Supabase | [draxos-mobile](draxos-mobile/README.md) | [Consultar a baseline](draxos-mobile/implementation/current-status.md#technical-baseline) |
| Campanha isométrica de ação | [rpg-isometrico](rpg-isometrico/docs/README.md) | [Consultar a baseline](rpg-isometrico/implementation/current-status.md#baseline-preservada) |
| Exploração por turnos, tabuleiro e cartas | [rpg-turnos](rpg-turnos/README.md) | [Consultar a baseline](rpg-turnos/implementation/current-status.md#preserved-baseline) |

`Draxos` alone does not select a project. Confirm allowed work before opening deep documentation.

## Local-First Rule

Project work uses the target `08_Coordenacao/` for cards, triage and real handoffs.
Global coordination is reserved for portfolio sync, cross-project work and global governance.

## Conditional recovery

Use implementation/history.md and local ledgers for a named historical
question. _conceitos/ is preserved reference outside normal search.
Shared lore routes through STUDIO_CORE.md; RPG Comando is independent of
this registry and of Studio Core.
Compact pre-cutover history is routed through History/ledgers and Documentation Lite receipts.
