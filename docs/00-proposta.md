### Projeto 17 — Telemetria de Frota via OBD-II

**Descrição:** Evolução comercial do scanner (Projeto 5): dongle instalado na frota + plataforma de gestão com consumo, estilo de condução, DTCs e localização.

**Funcionamento detalhado:** o dispositivo combina dados padronizados do veículo,
posição e aceleração, armazena eventos quando não há cobertura e transmite em
lotes. O backend separa informação bruta de indicadores derivados e conserva a
regra usada em cada cálculo. Gestores veem exceções operacionais; motoristas e
veículos não são comparados quando os dados disponíveis não são equivalentes.

**MVP verificável:** dez a vinte veículos de uma frota, localização, ignição,
quilometragem estimada, tensão, DTC e eventos de condução configuráveis.
Consumo calculado e ranking só entram quando comparados com abastecimentos e
contexto operacional.

**Critérios de aceite principais:**
- partida do veículo nunca é prejudicada e consumo estacionado fica dentro do
  limite medido;
- armazenamento offline e reenvio não duplicam nem reordenam eventos;
- posição e evento veicular têm tempo coerente;
- acesso, retenção, exportação e exclusão seguem contrato e política de dados;
- matriz de compatibilidade identifica claramente PIDs ausentes ou não
  confiáveis.

**Dependências e riscos:** privacidade e monitoramento do trabalhador,
certificação do modem, custo de dados, diversidade de veículos, qualidade de
instalação e segurança do barramento.

**Especificação técnica:**
- Dongle: ESP32 + CAN + GNSS + 4G (SIM7600); acelerômetro para eventos de condução (freada brusca, curva)
- Plataforma: mapa ao vivo, ranking de motoristas, alerta de DTC, custo por km, cerca eletrônica
- Privacidade: dados da frota pertencem ao contratante; política clara no contrato
- Mensalidade por veículo: R$ 30–60

**Etapas de desenvolvimento:**
1. Adicionar GNSS+4G ao hardware do Projeto 5; otimizar consumo com veículo desligado (sleep < 3 mA)
2. Backend de ingestão de posição/telemetria em escala (fila + banco de séries temporais)
3. Painel de gestão de frota com relatórios exportáveis
4. Algoritmo de consumo real por PID (MAF/fuel rate) validado contra abastecimento
5. Piloto com frota local de 10–20 veículos; iterar com o gestor da frota

**Documentação a produzir:** manual de instalação (2 min por veículo), API da plataforma, termo de privacidade de dados, material comercial com estudo de caso do piloto.

**Mercado:** transportadoras regionais, ISPs com frota técnica, distribuidoras — mercado mal atendido no interior.

---
