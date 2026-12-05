# Estado tecnico atual - Draxos Roguelike Cardgame

## Metadata

- status: living
- authority: local_state
- last_verified: `2026-10-05`
- review_when: baseline, gate, risco, validacao ou trabalho permitido mudar
- supersedes: current-status.md before Governance v2
- superseded_by: none

## Preservação vigente

Projeto em pausa. A [autoridade de portfólio](../../../08_Coordenacao_Agentes/Prioridades_Estudio.md) registra o encerramento dos lotes de preservação e as condições de retomada. As evidências e avaliações abaixo pertencem às revisões indicadas.

## Portifolio

- estado autorizado: `PAUSADO_INDEFINIDO`;
- trabalho permitido: consultar a [decisão de portfólio](../../../08_Coordenacao_Agentes/Prioridades_Estudio.md);
- track preservada: `Track 02 - Complete Run Evolution`, marco `T02-P09_COMPLETE`;
- nova track: nenhuma enquanto a pausa nao for encerrada por Fabio.

## Baseline preservada

- Godot 4.6.2, rota fixa de 29 mapas e save/snapshot v5;
- classes Arcano, Invocador e Necromante;
- recompensas, reliquias, Souls shop, keywords, AI/intent, encontros, field effects e boss hooks da Track 02;
- Design Lab Content Wave 01 permanece lab-only; nenhum candidato foi promovido por esta migracao;
- Card Impact V4.2/V5 e Run Lab smoke/quick permanecem os guardrails oficiais.

## Gates humanos pendentes

- escolher candidatos Wave 01 para promocao manual;
- avaliar balanceamento e pacing;
- validar sensacao da run completa em playtest humano.

Os cards vivem em `../08_Coordenacao/Kanban/Review/`. Automacao verde nao resolve esses gates.

## Validacao e riscos

- baseline integral: `226/226` testes GUT e `1.975` asserts;
- rota automatizada: `29/29`; tres classes, save e labs preservados;
- warnings opcionais de arte, recursos GUT e alpha da nave continuam nao fatais;
- divida grande registrada em `engineering-health-baseline.md`; nao ampliar responsabilidades ao tocar esses arquivos.

## Leitura

- QA: `../qa/QA_INDEX.md`
- historia consolidada: `history.md`
- fontes pre-cutover: `tracks/` (consulta explicita ate cleanup aprovado)
