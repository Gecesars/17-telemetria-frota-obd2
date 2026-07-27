# Requisitos

## Objetivo do sistema

Combinar diagnóstico veicular, posição e eventos de condução em uma plataforma de gestão com regras transparentes e privacidade contratual.

## Requisitos funcionais iniciais

| ID | Requisito | Verificação prevista |
|---|---|---|
| F-17-01 | CAN/OBD | teste, inspeção ou demonstração documentada |
| F-17-02 | GNSS | teste, inspeção ou demonstração documentada |
| F-17-03 | 4G | teste, inspeção ou demonstração documentada |
| F-17-04 | buffer offline | teste, inspeção ou demonstração documentada |
| F-17-05 | mapa | teste, inspeção ou demonstração documentada |
| F-17-06 | DTC | teste, inspeção ou demonstração documentada |
| F-17-07 | eventos de condução | teste, inspeção ou demonstração documentada |

## Requisitos de aceite do MVP

| ID | Critério | Evidência requerida |
|---|---|---|
| A-17-01 | sem prejudicar partida | evidência anexada ao relatório de validação |
| A-17-02 | sleep dentro da meta | evidência anexada ao relatório de validação |
| A-17-03 | reenvio sem duplicar | evidência anexada ao relatório de validação |
| A-17-04 | tempo GNSS/veículo coerente | evidência anexada ao relatório de validação |
| A-17-05 | política de acesso/retensão testada | evidência anexada ao relatório de validação |

## Requisitos não funcionais comuns

- estado de falha deve ser explícito e registrável;
- configurações e formatos de dados devem possuir versão;
- atualização não pode apagar calibração ou identidade sem confirmação;
- logs precisam distinguir tempo de aquisição e de recepção quando aplicável;
- montagem, teste e recuperação devem ser reproduzíveis por outra pessoa;
- nenhuma meta de desempenho será convertida em alegação comercial sem ensaio.

## Dentro do escopo

- CAN/OBD
- GNSS
- 4G
- buffer offline
- mapa
- DTC
- eventos de condução

## Fora do escopo da primeira versão

- bloqueio remoto de veículo
- ranking sem contexto
- PIDs proprietários não validados
- uso de dados fora do contrato

## Dependências

- Projeto 5
- frota piloto
- SIM/provedor
- política jurídica de dados

Mudanças de requisito serão registradas no changelog e, quando alterarem uma
decisão estrutural, em `project-management/DECISIONS.md`.
