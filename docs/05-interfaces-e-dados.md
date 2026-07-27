# Interfaces e modelo de dados

## Interfaces

| ID | Interface | Contrato a documentar |
|---|---|---|
| IF-17-01 | OBD-II/CAN | direção, níveis, conector/protocolo e falhas a definir |
| IF-17-02 | GNSS | direção, níveis, conector/protocolo e falhas a definir |
| IF-17-03 | 4G | direção, níveis, conector/protocolo e falhas a definir |
| IF-17-04 | MQTT/HTTPS | direção, níveis, conector/protocolo e falhas a definir |
| IF-17-05 | API/CSV | direção, níveis, conector/protocolo e falhas a definir |

Para cada interface elétrica serão registrados pinos, níveis absolutos,
referência de terra, isolação, proteção, direção, estado em reset e chicote. Para
cada protocolo serão registrados framing, versão, autenticação, timeout,
repetição, idempotência e compatibilidade.

## Entidades e grandezas

| ID | Dado | Metadados obrigatórios |
|---|---|---|
| D-17-01 | veículo/dispositivo | unidade, faixa, qualidade e retenção a definir |
| D-17-02 | posição/tempo | unidade, faixa, qualidade e retenção a definir |
| D-17-03 | PID/DTC | unidade, faixa, qualidade e retenção a definir |
| D-17-04 | evento e regra | unidade, faixa, qualidade e retenção a definir |
| D-17-05 | qualidade/compatibilidade | unidade, faixa, qualidade e retenção a definir |
| D-17-06 | motorista quando autorizado | unidade, faixa, qualidade e retenção a definir |

## Regras de dados

- valor inválido não é zero;
- unidade e escala pertencem ao contrato;
- dado atrasado ou reconstruído deve ser identificável;
- identidade de dispositivo e calibração não podem ser inferidas pelo endereço;
- alterações de schema exigem migração e teste de compatibilidade;
- retenção e acesso devem respeitar a finalidade declarada.
