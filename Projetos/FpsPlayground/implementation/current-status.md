# FpsPlayground - Current Status

## Metadata

- status: `paused`
- authority: `local_state`
- last_verified: `2026-10-05`
- review_when: `baseline, human gate, validation or next technical step changes`
- supersedes: `implementation/current-status.md before Governance v2`
- superseded_by: `none`

## Preservação vigente

Projeto em pausa. A [autoridade de portfólio](../../../08_Coordenacao_Agentes/Prioridades_Estudio.md) registra o encerramento dos lotes de preservação e as condições de retomada. As evidências e avaliações abaixo pertencem às revisões indicadas.

## Local Truth

- Portfolio classification: `PAUSADO_INDEFINIDO`; allowed work is defined only by `../../../08_Coordenacao_Agentes/Prioridades_Estudio.md`.
- Technical marker: `FPS_PLAYGROUND_TRACK14I_HUMAN_APPROVED`.
- Baseline: Track 14I debugger cleanup approved on `2026-06-25`; Track 14H gameplay and the pre-Track-08 player movement feel remain preserved.
- Surface: PC Windows editor-first local FPS arena laboratory.
- Next product step: none; former recommendations remain in the preserved source.

## Implemented Baseline

- Three selectable 1x1 arenas: `Duel Pit V2`, `Relay Foundry V1` and `Crossfire Crucible V1`.
- Rifle hitscan, Plasma Bolt/Blast, overcharge, health pickups, jump pads, knockback and first-to-3 duel flow.
- Route-first, item-aware bot with combat overlay and committed jump-pad navigation.
- Local JSONL telemetry, summary and readout for rounds, combat, pickups, bot state, movement and landings.
- No football/TPS, export, Web/mobile, multiplayer/backend or progression scope.

## Preserved Gates

- Movement/weapon feel, bot fairness, maps and tuning require human decision; this documentation migration has no pending gate and `08_Coordenacao/TRIAGE.md` is empty.
- Do not tune from one arena, add aim advantage or alter jump-pad force without a dedicated evidence-backed track.

## Risk And Integrity

- Prospective debt controls and exact hotspot counts: `technical-debt-baseline.md`.
- Curated track lineage, including the discarded Track 08 experiment and exact source references: `history.md`.
- Generated scenes remain deterministic; validators must not alter tracked state.

## Validation Baseline

- Godot `4.6.2-stable`, GUT `9.6.0`; full validator: `67/67` tests and `599` asserts.
- Manual journeys: `../docs/validation.md`; typed runners and coverage: `../qa/QA_INDEX.md`.

## Conditional Reading

- Orientation: ../AGENTS.md and ../08_Coordenacao/README.md; historical planning/QA: ../docs/work-plan.md and ../qa/QA_INDEX.md.
