# Estratégia de continuidade e recuperação

Premissas ilustrativas para o VeredaPay. Tempos e custos são estimativas de planejamento, sem cotação ou medição em AWS. O custo é um índice relativo mensal do ambiente de contingência com *cold site* como base. O custo durante um incidente é uma variável distinta.

| Estratégia | RTO estimado | RPO estimado | Custo relativo | Decisão |
| --- | ---: | ---: | ---: | --- |
| Cold site com restauração por backup diário | 8h | Até 24h | 1× | Incompatível com as duas metas de P01. |
| Warm standby em outra região, com replicação contínua | 45–60 min | 1–5 min | 2,5× | Estratégia proposta, condicionada a testes e ao acordo com o PSTI. |
| Hot standby em outra região, capacidade pronta e promoção controlada | 15–30 min | 0–5 min | 5× | Opção para revisão se os testes do warm standby falharem de forma recorrente. Conserva a dependência do PSTI. |

A estimativa técnica do warm standby pressupõe identidade e chaves acessíveis na região alternativa, comunicação validada com o PSTI e tempo reservado para conciliar as transações. A recomendação é aprovar a estratégia sob condição. A segunda linha acompanha o risco residual até o teste integrado, o acordo de suporte e a evidência de atendimento às duas metas. Em cenário de suspeita de corrupção, a equipe deve avaliar a integridade antes de promover a réplica e usar a cópia isolada quando necessário.

| ISO 22301:2019 | Aplicação no caso |
| --- | --- |
| 8.2 · BIA e avaliação de riscos | Metas do VeredaPay e dependências com lacunas de prazo. |
| 8.3 · Estratégias e soluções | Comparação de alternativas, condicionantes e aceitação de risco. |
| 8.4 · Planos e procedimentos | BCP, DRP e trilha de decisão de crise. |
| 8.5 e 8.6 · Exercícios e avaliação | Tabletop e critérios para o teste técnico de seguimento. |
| 10 · Melhoria | AAR, ações corretivas e verificação de eficácia. |

[BCP](bcp.md) · [IT DRP](it-drp.md)
