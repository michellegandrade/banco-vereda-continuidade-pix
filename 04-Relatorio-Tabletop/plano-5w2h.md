# Plano de ação corretiva (5W2H)

Prazos ilustrativos contados da aprovação do plano. As ações permanecem abertas no estudo. A verificação de eficácia ocorre após a correção, antes de encerrar o risco.

| O quê | Por quê | Onde | Quando | Quem | Como e evidência de conclusão | Quanto |
| --- | --- | --- | --- | --- | --- | --- |
| A01 · Regularizar contingência do PSTI | R01/R03, desvio de RTO | Região secundária e contrato PSTI | D+15, prioridade crítica | Gestão de Terceiros e Infra | Aditivo com escalonamento e teste integrado. Evidência de conexão em até 20 min do acionamento e aceite P01 em até 60 min de T0. | 16h internas estimadas, alteração contratual a cotar |
| A02 · Validar RPO e proteção contra corrupção | R02, desvio de RPO | Banco transacional e cópias isoladas | D+30, prioridade crítica | Infra e Segurança | Medir defasagem, alertar antes do limite e testar restauração. Guardar logs do ponto ≤5 min, evidência de integridade e lista de pendências conciliadas. | 24h internas estimadas, consumo AWS a medir |
| A03 · Aprovar roteiros de suporte e comunicação | R05, risco de duplicidade e atraso | Operações, Comunicação e Compliance | D+10, prioridade alta | Operações Pix e Compliance | Criar minutas e fila de pendências com dupla revisão. Evidenciar resposta à imprensa e ao regulador fictício, sem expor dados de clientes, e conciliação sem reenvio duplicado. | 8h internas estimadas |
| A04 · Ensaiar suplência e failback | R04, dependência do primário | Comitê de crise e ambientes AWS | D+45, prioridade alta | Diretoria de TI | Testar canal alternativo, restore, região secundária e retorno com um único ambiente de escrita. Evidenciar autorização, aceites, reversão e cobertura do suplente. | 16h internas estimadas, consumo AWS a medir |

**Fechamento.** Riscos confirma os critérios de eficácia e recomenda encerramento ou reabertura. A primeira linha atualiza BIA, BCP e DRP com as evidências aceitas. O Comitê registra a decisão e acompanha os prazos remanescentes.
