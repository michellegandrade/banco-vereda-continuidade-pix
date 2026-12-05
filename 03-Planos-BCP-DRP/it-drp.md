# Plano de Recuperação de Desastres de TI (IT DRP)

**Dono.** Diretoria de TI. Infra executa, Segurança avalia integridade e Operações aceita a capacidade mínima. O relógio de recuperação começa no T0 do BCP. A ordem abaixo representa o cenário-alvo do *warm standby*.

| Marco a partir de T0 | Ação | Condição para avançar |
| --- | --- | --- |
| Até 10 min | Confirmar abrangência, acionar o PSTI e preservar evidências. | T0 e protocolo registrados. |
| Até 20 min | Validar identidade, chaves, certificados, logs e isolamento contra dupla escrita. Avaliar o ponto íntegro da réplica. | Segurança e Infra aprovam o ponto escolhido. Suspeita de corrupção aciona avaliação de cópia isolada. |
| Até 35 min | Promover banco, validar serviços básicos e subir as APIs. Em paralelo, normalizar a sessão com o PSTI até T+30, 20 min após o acionamento planejado. | Um único ambiente com escrita ativa. Telemetria e rota do PSTI verificadas. |
| Até 50 min | Rodar transações sintéticas em ambiente aprovado. Conferir envio, recebimento, estados, extrato e trilha de auditoria. Conciliar identificadores em trânsito com o PSTI. | Pendências isoladas, duplicidades investigadas e evidências registradas. |
| Até 60 min | Liberar tráfego progressivamente após aceite de Operações e Segurança. | Capacidade mínima da BIA sustentada, sem divergências não isoladas e com monitoramento ativo. |

Se o ponto recuperável exceder 5 min, registre a exceção, quantifique a janela e faça conciliação antes do aceite. Se houver risco de duplicidade, conectividade incompleta ou lacuna de observabilidade, mantenha o tráfego afetado suspenso. Se uma implantação falhar, bloqueie entrada nova na rota afetada, retorne ao último estado seguro e registre a decisão com o Comitê.

## Retorno ao ambiente principal

Infra confirma estabilidade da região, sincroniza o estado do ambiente contingente para o principal e valida consistência, conectividade do PSTI, chaves, certificados e telemetria. Operações e Segurança aprovam a reconciliação. A Diretoria autoriza janela de menor tráfego com plano de reversão e registro de mudança. A equipe drena novas instruções, verifica que há uma única origem de escrita e reabre em lotes. Se a latência, a taxa de erro ou a conciliação saírem dos limites acordados na mudança, a equipe suspende a retomada e reverte de forma controlada após revalidar a integridade.

**Evidências para aceite.** Timestamps de detecção, promoção e aceite, ponto recuperável, consultas de conciliação, confirmação do PSTI, aceite de Operações e registro da mudança. Guarde identificadores sintéticos ou anonimizados no portfólio.
