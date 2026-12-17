# Olá, eu sou o Thiago

Sou **Analista de Dados Jr.**, formado em **Engenharia da Computação** pela Universidade Federal de Ciência e Inovação de Minas Gerais. Uso dados para responder perguntas de negócio e tenho interesse especial em **engenharia de dados**. Em abril de 2027, começo uma **pós-graduação em Engenharia de Dados na PUC Minas**.

Este é o meu portfólio pessoal. Os projetos daqui são casos reais que conduzi, recriados com dados fictícios quando os números originais são sigilosos.

## O que eu faço

| Área | Atuação |
|---|---|
| **Análise de produto** | Avaliação de resultados, testes de preço, análises pré e pós e acompanhamento de indicadores. |
| **Business Intelligence** | Dashboards no Power BI, Metabase, Grafana e Amazon QuickSight para diferentes áreas da empresa. |
| **Engenharia de dados** | Pipelines com Apache Airflow, ETL/ELT, modelagem estrela (fatos e dimensões), arquitetura medallion (bronze, silver e gold), linhagem de dados e consultas no Athena/Trino. |
| **Automação e governança** | Rotinas que eliminam processos manuais, monitoramento de falhas em dados, limpeza automática do ambiente de BI e mapeamento de dados sensíveis para a LGPD. |

## Projetos

| Projeto | O que mostra |
|---|---|
| [Holt](https://github.com/thiago-bertolino/holt) | Agente de investigação de falhas em dados, ideia minha, da proposta ao protótipo. Monitora o caminho do dado, do banco de origem até o Power BI, e encontra tanto as atualizações que quebram quanto as falhas silenciosas, como DAG que não rodou ou tabela com dado velho. Aponta a tabela onde o problema começa e o PR suspeito, abre card no Jira e atende pelo Slack: o usuário recebe o status sem gastar créditos de IA, e o analista pede a análise de causa raiz com sugestão de correção a um agente no Claude Code. |
| [Self-service de dados com MCP](https://github.com/thiago-bertolino/agencia-self-service-mcp) | Servidor MCP em Python que deixa o Claude responder perguntas de negócio de uma agência de viagens fictícia, sem ninguém escrever SQL. A base é um modelo estrela em DuckDB, documentado coluna por coluna, e as métricas oficiais ficam no servidor, não na IA. Dados pessoais nem chegam ao modelo. Testei com três rodadas de perguntas de quem conhece o negócio mas não a base e corrigi cada erro na documentação ou no servidor. |
| [Análise de preço do seguro viagem](https://github.com/thiago-bertolino/analise-preco-seguro-viagem) | Análise pré e pós de um aumento de preço, feita em SQL, DAX e Power BI. Mesmo com 12,8% menos pedidos, a receita do seguro subiu 15,7%, e o novo preço foi mantido. |
| [Teste A/B do Crédito Garantido](https://github.com/thiago-bertolino/teste-ab-credito-garantido) | Teste A/B no checkout, com métricas, SQL e Power BI. O produto marcado por padrão teve adoção 2,3 vezes maior, mas a conversão caiu 6,0% e a receita total não teve ganho significativo. O teste evitou a mudança, e o produto continuou desmarcado. |
| [Padronização do cadastro de hotéis](https://github.com/thiago-bertolino/padronizacao-cadastro-hoteis) | Rotina em Python que padroniza a planilha de novos hotéis antes do insert no banco: cidades conferidas no IBGE, países e cidades do exterior em português e relatório de cada correção. Substituiu cerca de 2 horas semanais de conferência manual. |
| [Governança do Metabase](https://github.com/thiago-bertolino/governanca-metabase) | DAGs no Airflow que rodam todo mês direto no banco do Metabase, com SQL. Arquivam questions e dashboards sem uso, de teste ou com poucos cards e desativam usuários sem login, para que ninguém consulte números que já não correspondem à realidade. |

## Ferramentas

| Área | Ferramentas |
|---|---|
| **Dados** | SQL (Athena/Trino, PostgreSQL, MySQL), Python, Excel |
| **BI** | Power BI (DAX, Power Query), Metabase, Grafana, Amazon QuickSight |
| **Engenharia** | Apache Airflow, ETL/ELT, modelagem estrela, arquitetura medallion, Delta Lake |
| **IA aplicada a dados** | Claude, Claude Code, agentes, subagentes e skills |
| **Integrações** | APIs do Power BI, Airflow, GitHub, Jira e Slack |
| **Métodos** | Scrum e Kanban |

## Contato

[LinkedIn](https://www.linkedin.com/in/thiago-bertolino-b7b47925a/) · Belo Horizonte, MG
