# Software e firmware

## Componentes previstos

| ID | Componente | Estado |
|---|---|---|
| SW-17-01 | firmware de baixo consumo | planejado |
| SW-17-02 | fila/reenvio | planejado |
| SW-17-03 | ingestão escalável | planejado |
| SW-17-04 | mapa e relatórios | planejado |
| SW-17-05 | regras de evento | planejado |
| SW-17-06 | gestão de dispositivos | planejado |

## Organização proposta

- `firmware/`: HAL, drivers, serviços de domínio e testes embarcados;
- `software/backend/`: ingestão, regras, persistência e APIs;
- `software/frontend/`: interface de usuário;
- `software/tools/`: calibração, provisionamento, exportação e diagnóstico;
- configurações e protocolos terão schema e número de versão.

## Requisitos de qualidade

- build reproduzível e dependências fixadas;
- análise estática, formatação e testes executáveis em CI;
- testes unitários do domínio sem exigir hardware;
- simuladores/fakes para sensores e protocolos;
- watchdog, métricas de saúde e logs sem segredos;
- atualização com verificação, migração de configuração e recuperação;
- limites de fila, timeout, repetição e descarte explicitamente definidos.

## Dados fundamentais

- veículo/dispositivo
- posição/tempo
- PID/DTC
- evento e regra
- qualidade/compatibilidade
- motorista quando autorizado

## Estado atual

Não há implementação nesta baseline. O primeiro commit de código deverá incluir
instruções de build/teste e um teste mínimo automatizado.
