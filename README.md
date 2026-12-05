# Banco Vereda | Continuidade operacional do Pix

Estudo de caso de **Michelle G. Andrade** em governança, riscos e continuidade de negócios. O Banco Vereda S.A. é um banco digital fictício de pequeno porte (S4), sediado em Curitiba, com cerca de 180 mil contas e 2,5 milhões de transações Pix por mês no cenário de referência. O VeredaPay processa o Pix em infraestrutura AWS e depende de um provedor terceirizado de serviços de TI (PSTI) para alcançar o Pix/SPB.

## Decisão para o Comitê

A meta do VeredaPay é restabelecer o nível mínimo de serviço em **60 minutos**, com um ponto de recuperação de dados de **5 minutos**. No exercício de mesa, a primeira operação degradada surgiu aos **75 minutos** e o serviço mínimo só foi aceito aos **100 minutos**, ultrapassando o RTO em **40 minutos**. A janela simulada entre a interrupção e o último ponto íntegro recuperável foi de **7 minutos**, acima da meta em **2 minutos**.

O cenário prioriza três decisões. Pré-validar a conexão do PSTI no ambiente de contingência, medir o atraso da replicação e treinar a conciliação de transações pendentes antes de reabrir o Pix.

## Entregáveis

| Fase | Entregável | Pergunta de governança |
| --- | --- | --- |
| 01 | [Relatório de BIA](01-BIA/README.md) e [planilha editável](01-BIA/bia-banco-vereda.xlsx) | Quanto tempo cada processo pode ficar indisponível e que dados precisam ser recuperados? |
| 02 | [Mapa de dependências e registro de riscos](02-Dependencias-Riscos/README.md) | Onde o prazo de um terceiro ou uma dependência compartilhada compromete a meta do Pix? |
| 03 | [Estratégia de recuperação](03-Planos-BCP-DRP/README.md), [BCP](03-Planos-BCP-DRP/bcp.md) e [IT DRP](03-Planos-BCP-DRP/it-drp.md) | Quem decide quando suspender, recuperar e retomar a operação? |
| 04 | [Roteiro do tabletop](04-Relatorio-Tabletop/roteiro.md), [registro de decisões e AAR](04-Relatorio-Tabletop/aar.md) e [plano 5W2H](04-Relatorio-Tabletop/plano-5w2h.md) | Quais lacunas apareceram e o que comprovará a correção? |

## Método e escopo

A proposta de Auditoria Interna de TI do Banco Vereda fundamenta o perfil do banco, a arquitetura geral e o controle de resiliência **RS-01**, descrito na proposta como backup diário e teste semestral de restauração. O portfólio aprofunda continuidade e recuperação do VeredaPay. As metas, os contratos, os custos de recuperação e a linha do tempo são premissas ilustrativas. O exercício foi analisado em mesa com decisões e evidências sintéticas. A validação da capacidade técnica em ambiente isolado integra o plano corretivo.

| Papel | Responsabilidade |
| --- | --- |
| 1ª linha · Tecnologia e Produtos | Opera os controles, executa a recuperação e produz evidências. Operações aceita o serviço restaurado. |
| 2ª linha · Riscos e Compliance | Questiona as premissas, acompanha exceções e avalia obrigações de comunicação com o Jurídico e o encarregado de dados. |
| 3ª linha · Auditoria Interna | Revisa o desenho e as evidências de forma independente e reporta ao Comitê de Auditoria. |

Referências metodológicas. [ISO 22301:2019](https://www.iso.org/standard/75106.html), [ISO/TS 22317:2021](https://www.iso.org/standard/79000.html), [NIST SP 800-34 Rev. 1](https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final) e [CISA Tabletop Exercise Packages](https://www.cisa.gov/cisa-tabletop-exercise-packages).

[Michelle G. Andrade no LinkedIn](https://www.linkedin.com/in/michellegandrade/)
