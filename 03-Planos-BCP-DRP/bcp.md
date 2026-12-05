# Plano de Continuidade de Negócios (BCP)

**Dono do processo.** Diretoria de Operações, com Gerência de Operações Pix como suplente. **Cobertura.** P01 e interfaces com atendimento, comunicação e PSTI. **Marcos.** RTO 60 min, RPO 5 min, MTPD 120 min a partir da primeira interrupção confirmada de P01.

| Quando | Responsável | Ação e evidência |
| --- | --- | --- |
| T+0 a T+10 | Plantão de TI e Operações | Confirmar indisponibilidade, fixar T0, abrir registro e acionar PSTI e Segurança. Evidência em alertas e protocolo. |
| Até T+15 | Diretoria de Operações ou suplente | Declarar crise para indisponibilidade regional, risco de perda de dados ou previsão de recuperação além do RTO. Reunir comitê no canal alternativo aprovado e acionar o DRP. Registrar decisão e responsáveis. |
| Durante a interrupção | Atendimento e Operações | Ativar mensagem de status, orientar clientes a verificar a situação antes de reenviar, e abrir fila de acompanhamento com identificador, status, horário e responsável. Registrar exceções com dupla revisão. A equipe mantém pagamentos represados até a reconciliação e liberação controlada. |
| Em ciclos de 30 min | Operações, Segurança e Comunicação | Atualizar impacto, tempo estimado, status da conciliação e próxima atualização. Comunicação prepara o texto. Jurídico/Compliance valida e Operações aprova. |
| Diante de ofício ou indício de incidente | Compliance, Jurídico e encarregado de dados | Verificar fatos, obrigação, destinatário, prazo e protocolo aplicáveis ao evento. Preservar registros e submeter a resposta à Diretoria. Registrar as lacunas de apuração e o próximo horário de atualização. |
| Se houver previsão de exceder 60 min ou aproximação de 120 min | Diretoria de Operações | Escalar ao executivo de plantão, revisar medidas para clientes e registrar risco residual, previsão, decisão e prazo de reavaliação. |
| Após aceite técnico e operacional | Diretoria de Operações | Autorizar retomada escalonada, comunicar o status, acompanhar pendências e abrir a revisão pós-incidente. |

A contingência manual mantém atendimento, priorização e rastreabilidade. Operações registra o identificador ponta a ponta quando disponível e consulta os registros do VeredaPay e do PSTI antes de liberar cada pendência com status incerto. Transações confirmadas ficam fora da fila de reenvio. A fila usa acesso restrito e coleta o mínimo de dados.

**Mensagem inicial de exercício.** “Identificamos indisponibilidade no Pix e acionamos o plano de continuidade. Antes de tentar novamente, confira o status da transação pelos canais oficiais. Faremos uma nova atualização em 30 minutos.”

[DRP e requisitos de aceite](it-drp.md)
