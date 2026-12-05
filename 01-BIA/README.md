# Análise de impacto nos negócios

A BIA compara os efeitos de uma interrupção em intervalos de 1h, 4h, 24h e 72h. A [planilha editável](bia-banco-vereda.xlsx) calcula a maior nota financeira, regulatória/contratual ou de clientes em cada janela. A criticidade usa o maior impacto até 24h. Os valores e as notas são premissas do estudo e devem ser revistos pelos donos dos processos.

| ID | Processo | 1h | 4h | 24h | 72h | Criticidade | MTPD | RTO | RPO |
| --- | --- | ---: | ---: | ---: | ---: | --- | ---: | ---: | ---: |
| P01 | Processamento e conciliação Pix | 3 | 4 | 4 | 4 | Crítico | 2h | 1h | 5 min |
| P02 | Abertura de conta e KYC | 1 | 2 | 3 | 4 | Alto | 24h | 8h | 1h |
| P03 | Atendimento e registro de ocorrências | 2 | 2 | 3 | 3 | Alto | 24h | 12h | 4h |
| P04 | Publicação institucional programada | 1 | 1 | 1 | 2 | Baixo | 7 dias | 72h | 24h |

**MTPD** é o limite de interrupção tolerável. **RTO** é o prazo-alvo para restabelecer a capacidade mínima do processo. **RPO** mede quanto o ponto íntegro de recuperação pode preceder a interrupção. A rotina de conciliação apura o efeito sobre transações individuais antes de reprocessar qualquer instrução.

| ID | Justificativa das metas | Capacidade mínima |
| --- | --- | --- |
| P01 | Clientes e empresas podem perder a capacidade de pagar ou receber. Acúmulo de instruções com status incerto amplia a janela de conciliação. | Confirmar tráfego de envio e recebimento pelo PSTI, validar extrato e estado das transações e garantir tratamento de pendências sem duplicidade. |
| P02 | O banco pode adiar novas ativações por algumas horas. A fila cresce e atrasos afetam a aquisição de contas. | Retomar a fila com trilha íntegra e concluir verificações de identidade antes de ativar contas. |
| P03 | A demanda por suporte cresce cedo, sobretudo quando o Pix está indisponível. | Abrir atendimento de urgência pelo canal alternativo e manter registro de protocolos. |
| P04 | Publicações de rotina podem ser reagendadas. O canal de crise integra o BCP e tem dependências próprias. | Restaurar o calendário e os arquivos editoriais com perda de até um dia de alterações. |

| Nota | Financeiro, perda diária equivalente ilustrativa | Regulatório ou contratual | Clientes e reputação |
| --- | --- | --- | --- |
| 1 · Baixo | Até R$ 5 mil | Sem consequência identificada no cenário | Sem impacto externo perceptível |
| 2 · Moderado | Acima de R$ 5 mil até R$ 30 mil | Desvio contratual administrável | Reclamações pontuais |
| 3 · Alto | Acima de R$ 30 mil até R$ 150 mil | Avaliação urgente de obrigação ou penalidade material | Impacto em grupos de clientes e aumento de reclamações |
| 4 · Crítico | Acima de R$ 150 mil | Risco material à continuidade ou obrigação relevante | Indisponibilidade ampla ou perda grave de confiança |

O financeiro usa a perda diária equivalente para calibrar a nota em cada janela e evitar tratar valores ilustrativos como perdas apuradas. Os limites de tolerância são decisões do cenário e podem ocorrer entre duas janelas de avaliação. A primeira linha propõe as metas, Riscos revisa as premissas e o Comitê aprova a tolerância e as exceções. A ordem de recuperação considera o impacto e a [cadeia de dependências](../02-Dependencias-Riscos/README.md).
