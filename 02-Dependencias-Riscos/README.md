# Dependências e riscos de continuidade

```mermaid
flowchart TD
    Pix["P01 · Operação Pix"] --> App["APIs VeredaPay · AWS"]
    App --> DB["Banco transacional e réplica"]
    App --> Base["Identidade, chaves e observabilidade"]
    App --> PSTI["PSTI · conexão terceirizada"]
    PSTI --> SPB["Pix / SPB"]
    Pix --> Ops["Operações · conciliação"]
    Ops --> DB
    Ops --> PSTI
```

As setas indicam dependência. Core banking SaaS consta na descrição do banco. A equipe deve confirmar a dependência de contabilização e a janela de conciliação dessa interface no walkthrough. A plataforma SaaS permanece fora do escopo de teste técnico.

| Processo | Pessoas e responsabilidades | Sistemas e dados | Infraestrutura e terceiros |
| --- | --- | --- | --- |
| P01 | Operações Pix, Infra, Segurança e plantão do PSTI | APIs VeredaPay, banco transacional, registros de auditoria e conciliação | AWS, conectividade PSTI, certificados, DNS, chaves e observabilidade |
| P02 | Operações cadastrais e Compliance | Portal, fila cadastral e evidências de identidade | AWS e serviço de verificação cadastral, premissa do estudo |
| P03 | Atendimento e Operações | CRM, telefonia e protocolos | SaaS de atendimento e canal alternativo, premissas do estudo |
| P04 | Comunicação | CMS, arquivos e calendário | Hospedagem e CDN, premissas do estudo |

## Registro de riscos e lacunas de SLA

As classificações combinam impacto sobre as metas do negócio e exposição presumida no cenário. O registro permanece aberto até revisão das evidências pela segunda linha.

| ID | Lacuna e consequência | Prioridade | Tratamento e responsável | Evidência do tratamento |
| --- | --- | --- | --- | --- |
| R01 | PSTI único. SLA fictício de restabelecimento de 240 min frente a RTO de 60 min. O orçamento do DRP reserva até 20 min para normalizar a conexão, a partir do acionamento do PSTI. | Crítica | Gestão de Terceiros negocia escalonamento 24/7, prazo compatível e teste conjunto de contingência. | Aditivo com relógio e escopo do SLA definidos e teste cronometrado. |
| R02 | Backup diário no RS-01. Uma estratégia baseada apenas nesse backup pode deixar um ponto com até 24h de defasagem frente ao RPO de 5 min, mesmo antes de considerar falhas no backup. | Crítica | Tecnologia adiciona replicação contínua, monitoramento e cópias isoladas. | Evidência do ponto recuperável, integridade e defasagem em exercício técnico. |
| R03 | Conexão secundária do PSTI depende de liberação prévia. O ambiente alternativo pode subir sem conseguir trafegar Pix. | Crítica | Infra e PSTI validam endereços autorizados e certificados do contingente sob mudança controlada. | Teste de conexão e transação sintética em ambiente aprovado. |
| R04 | Plantão concentrado e dependências compartilhadas entre os ambientes. Crise pode atrasar decisões ou torná-las dependentes da região primária. | Alta | Diretoria de TI define suplentes e valida identidade, chaves e telemetria no secundário. | Exercício sem apoio da região primária e registro de acionamento do suplente. |
| R05 | Conciliação e aprovação de comunicados sem fluxo ensaiado. Risco de duplicidade e de informação incorreta ao cliente. | Alta | Operações e Compliance ensaiam pendências e comunicação com dupla revisão. | Registro de decisões, trilhas de conciliação e minutas aprovadas. |

[Metas de recuperação](../01-BIA/README.md) · [Ações corretivas](../04-Relatorio-Tabletop/plano-5w2h.md)
