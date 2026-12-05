# Relatório pós-exercício (AAR)

## Resumo executivo

**Rodada de referência.** 5 de dezembro de 2026, data do estudo. Exercício individual de mesa, com falha regional da AWS e bloqueio no PSTI. Horários e registros designados E01–E05 são insumos sintéticos da narrativa. O teste integrado com infraestrutura é a próxima evidência para medir a capacidade operacional.

| Indicador | Meta | Resultado do cenário | Avaliação |
| --- | --- | --- | --- |
| Declaração de crise | Até 15 min | T+12 | Atendida |
| RTO P01 | Até 60 min | Aceite T+100. Operação parcial T+75 | Excedido em 40 min |
| RPO P01 | Até 5 min | T0 09h00 e ponto íntegro 08h53 | Excedido em 2 min |
| Interrupção tolerável | Até 120 min | T+100 até capacidade mínima | Margem de 20 min |
| Resposta a ofício fictício | Até 12h15, prazo do cenário | Minuta aprovada e resposta simulada às 11h30 | Atendida |

| Evidência simulada | Decisão registrada |
| --- | --- |
| E01 · T+12 | Operações declara crise e ativa o canal alternativo. |
| E02 · T+30 | Gestão de Terceiros escala o PSTI. Atendimento registra pendências e orienta clientes a consultar status antes de reenviar. |
| E03 · T+75 | Operações mantém a retomada condicionada às verificações. Segurança preserva logs, considera a alegação de vazamento em apuração e aciona Compliance. |
| E04 · T+100 | Segurança e Operações aceitam o serviço mínimo após checagens e isolamento das pendências para conciliação. A exceção de RPO é registrada. |
| E05 · T+240 | Comitê programa failback para janela de menor tráfego, condicionado à sincronização, aceites e teste de reversão. |

## Pontos fortes

A autoridade de crise e seu suplente permitiram o acionamento dentro da meta do cenário. O BCP manteve Atendimento ativo e evitou o reenvio automático. Operações tratou o serviço mínimo como critério de aceite e registrou a retomada degradada como marco intermediário.

## Lacunas identificadas

| Achado | Evidência | Consequência |
| --- | --- | --- |
| A01 · R01/R03 | E02/E04. Rota alternativa do PSTI indisponível durante a janela do RTO. | A recuperação ficou dependente de liberação de terceiro. |
| A02 · R02 | E04. Ponto íntegro sete minutos antes do T0. | Janela de conciliação excedeu o RPO. O número de instruções afetadas depende dos registros. |
| A03 · R05 | E03. Aprovação ocorreu, mas a minuta precisou ser elaborada durante o evento. | A comunicação dependeu de trabalho manual em meio à crise. |
| A04 · R04 | E01/E05. A rodada atribuiu suplência e controle de retorno por discussão. | A capacidade de executar esses procedimentos ainda requer evidência técnica. |

## Plano de ação

As quatro lacunas têm dono, prazo, evidência de conclusão e critério de reteste no [plano 5W2H](plano-5w2h.md). Riscos reporta o andamento ao Comitê. Auditoria Interna pode validar as evidências de forma independente.
