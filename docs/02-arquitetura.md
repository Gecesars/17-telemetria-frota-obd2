# Arquitetura do sistema

## Contexto

Combinar diagnóstico veicular, posição e eventos de condução em uma plataforma de gestão com regras transparentes e privacidade contratual.

## Fluxo funcional

```text
fontes/sensores → proteção e aquisição → processamento local
        → armazenamento/buffer → comunicação → aplicação/operador
        ← configuração autorizada, versionada e auditável
```

O sentido de retorno representa configuração; comandos que possam produzir
efeito físico só serão habilitados quando estiverem explicitamente no escopo e
possuírem intertravamentos.

## Blocos de hardware

- base do Projeto 5
- GNSS
- modem 4G
- IMU/acelerômetro
- fonte automotiva
- antenas e SIM

## Blocos de software

- firmware de baixo consumo
- fila/reenvio
- ingestão escalável
- mapa e relatórios
- regras de evento
- gestão de dispositivos

## Interfaces de fronteira

- OBD-II/CAN
- GNSS
- 4G
- MQTT/HTTPS
- API/CSV

## Princípios

- aquisição e função segura continuam operando sem backend;
- transporte não altera unidade, qualidade ou significado do dado;
- drivers, domínio e apresentação permanecem desacoplados;
- hardware específico fica atrás de uma HAL ou adaptador testável;
- estados de boot, reset, brownout, sensor inválido e link ausente são definidos;
- relógio, identidade, configuração e calibração têm origem conhecida.

## Distribuição prevista

- bancada OBD
- piloto de frota
- comparação com abastecimentos
- suporte e troca de unidade

Diagramas elétricos, de implantação, sequência e estados serão adicionados às
fontes editáveis antes do gate de protótipo.
