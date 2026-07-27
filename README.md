# Projeto 17 — Telemetria de Frota via OBD-II

**Categoria:** Automotivo/SaaS
**Estado:** concepção documentada; implementação ainda não iniciada
**Baseline documental:** 2026-07-26

## Objetivo

Combinar diagnóstico veicular, posição e eventos de condução em uma plataforma de gestão com regras transparentes e privacidade contratual.

## Usuários

- frotas regionais
- ISPs
- transportadoras
- distribuidoras

## MVP

Dez a vinte veículos com localização, ignição, tensão, DTC, quilometragem estimada e eventos configuráveis; consumo/ranking somente após validação.

## Estrutura

- `docs/`: especificação técnica e operacional.
- `project-management/`: andamento, backlog, riscos, decisões e atas.
- `hardware/`: fontes eletrônicas e BOM quando o desenvolvimento começar.
- `firmware/`: software embarcado e testes.
- `software/`: backend, frontend, aplicativos e ferramentas.
- `mechanical/`: gabinetes, suportes e desenhos.
- `simulation/`: modelos e estudos.
- `tests/`: planos, fixtures, dados e evidências.
- `manufacturing/`: fabricação, montagem e implantação.
- `tools/`: automação reproduzível.

## Regras de estado

Uma caixa marcada representa evidência existente, não intenção. O projeto não
deve ser apresentado como protótipo, validado ou comercial até que os gates
correspondentes em `project-management/ROADMAP.md` estejam concluídos.

Comece por [`docs/README.md`](docs/README.md) e
[`project-management/STATUS.md`](project-management/STATUS.md).
