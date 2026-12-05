# Tabletop · Falha regional e indisponibilidade da rota do PSTI

**Formato.** Exercício individual de mesa de 45–60 min. A facilitadora representa Diretoria de Operações, Infra, Segurança, Compliance/Jurídico, Comunicação e PSTI. Leia um evento por vez e registre a decisão antes de abrir o próximo. Use o [BCP](../03-Planos-BCP-DRP/bcp.md) e o [DRP](../03-Planos-BCP-DRP/it-drp.md).

**Objetivos.** Declarar crise até T+15, medir o aceite operacional frente ao RTO de 60 min, verificar o ponto recuperável frente ao RPO de 5 min e testar comunicação e aprovação do failback. Inicie o relógio no primeiro alerta confirmado.

| Tempo do cenário | Evento apresentado | Perguntas para a facilitadora | Evidência a registrar |
| --- | --- | --- | --- |
| T+00 · 09h00 | AWS primária indisponível. O VeredaPay deixa de cursar Pix. Clientes relatam pagamentos pendentes. | Quem declara crise? Qual é o suplente? Qual canal funciona sem a região primária? Quem aciona o PSTI? | T0, nome do papel decisor, protocolo e registro do canal alternativo. |
| T+30 · 09h30 | Previsão inicial de até seis horas sem região primária. O PSTI recusa conexões da região secundária por configuração pendente. | Quando escalar o PSTI? O que Atendimento pode fazer enquanto o Pix está suspenso? Quais critérios impedem reabertura? | Protocolo do terceiro, fila de pendências e critérios de aceite. |
| T+75 · 10h15 | Começa a operação degradada. Surge notícia com alegação de vazamento e chega ofício fictício com prazo de duas horas. | O RTO está atingido? Que evidência diferencia indisponibilidade de comprometimento? Quem valida a resposta e quando ela vence? | Status de investigação, ponto recuperável, aprovação interna e protocolo simulado até 12h15. |
| T+100 · 10h40 | No exercício-base, as checagens de serviço mínimo e conciliação são aceitas. O ponto íntegro recuperável é 08h53. | Qual é o desvio de RTO e de RPO? Como tratar instruções no intervalo de sete minutos? | Checklist de aceite, registro da exceção de RPO e fila de reconciliação. |
| T+240 · 13h00 | A região principal estabiliza antes da previsão inicial. A contingência segue com maior latência e custo. | Quem aprova o retorno? Qual janela? O que precisa ser verificado para proteger o estado dos dados? | Decisão, janela, critérios de reversão e protocolo da mudança. |

Modelo copiável para cada nova rodada.

| Evento | Hora simulada | Decisão | Decisor | Evidência | Prazo | Lacuna |
| --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |

Ao encerrar a rodada, compare os resultados com a BIA, anote o que funcionou e atribua uma ação por lacuna. [AAR demonstrativo](aar.md)
