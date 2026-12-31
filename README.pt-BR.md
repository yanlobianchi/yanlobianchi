# Yan Lo Bianco

[English](README.md) | Português

**Engenheiro de software sênior, back-end: Java, sistemas distribuídos e engenharia com agentes de IA.**

Goiânia, Brasil (UTC−3). Aberto a vagas remotas. [LinkedIn](https://www.linkedin.com/in/yanlobianchi/) | [Portfólio](https://yan-lobianco.netlify.app/pt/)

## Código aberto

<a href="https://github.com/yanlobianchi/agentic-dev-pipeline/blob/main/README.pt-BR.md"><picture><source media="(prefers-color-scheme: dark)" srcset="images/pipeline-dark.pt-BR.svg"><img src="images/pipeline-light.pt-BR.svg" width="500" alt="agentic-dev-pipeline, uma esteira feita com o próprio processo. Um ciclo: issue, spec, pull request, lições, esteira melhor e de volta à próxima issue. Uma pessoa aprova a spec, o pull request e cada mudança na esteira."></picture></a>
<a href="https://github.com/yanlobianchi/cdc-consistency-lab"><picture><source media="(prefers-color-scheme: dark)" srcset="images/cdc-lab-dark.pt-BR.svg"><img src="images/cdc-lab-light.pt-BR.svg" width="320" alt="cdc-consistency-lab. Os eventos 1 e 2 chegam atrasados, repetidos ou se perdem, e em todos os casos o destino termina com 1 e 2."></picture></a>

**[agentic-dev-pipeline](https://github.com/yanlobianchi/agentic-dev-pipeline/blob/main/README.pt-BR.md)** leva um ticket da spec à release com agentes de código: uma skill por etapa, scripts testados nos gates e uma pessoa nas decisões.

A esteira é desenvolvida com o próprio processo, em público. Acompanhe um ticket: a [issue #39](https://github.com/yanlobianchi/agentic-dev-pipeline/issues/39), a [spec](https://github.com/yanlobianchi/agentic-dev-pipeline/blob/main/docs/specs/39.md), o [pull request](https://github.com/yanlobianchi/agentic-dev-pipeline/pull/42), as [lições](https://github.com/yanlobianchi/agentic-dev-pipeline/blob/main/docs/lessons/39.md) e a [correção na esteira](https://github.com/yanlobianchi/agentic-dev-pipeline/pull/46) que saiu delas. Em 30 de dezembro de 2026, o repositório tinha 23 pull requests mesclados, 15 specs e lições de 8 tickets.

<!-- Demo: quando a agentic-dev-pipeline#49 estiver pronta, coloque o GIF aqui:
<img src="images/demo.gif" width="830" alt="Um ticket passando pela esteira, da issue ao pull request mesclado">
-->

**[cdc-consistency-lab](https://github.com/yanlobianchi/cdc-consistency-lab)** mantém correto um banco multi-tenant quando os eventos de mudança chegam atrasados, repetidos ou nem chegam. Usa Java 21, Kafka Streams, Debezium e PostgreSQL, com uma demo que roda com um só comando e testes contra um banco real, incluindo 50 disputas concorrentes.

## Oito anos na ZG Soluções

Fui desenvolvedor nesta healthtech brasileira de agosto de 2018 a novembro de 2026: comecei como estagiário de desenvolvimento e fui engenheiro sênior a partir de julho de 2022. O código é da empresa, então posso descrever esse trabalho, mas não colocar links para ele.

- **Do monolito à plataforma orientada a eventos.** Participei da migração do módulo mais crítico para uma plataforma multi-tenant com Kafka e Debezium, com o sistema antigo ainda em operação.
- **Toolkit de desenvolvimento com IA.** Criei o toolkit interno que cerca de 50 desenvolvedores adotaram e um agente de QA que testa tickets em jobs isolados no Kubernetes.
- **Sustentação em produção.** Tirei uma etapa de aprovação da requisição HTTP e a passei para o Kafka, o que reduziu o p95 do endpoint de 26 s para 3 s. Também coloquei 88 alertas do SigNoz sob controle de versão.
- **Analytics hospitalar.** Fui o desenvolvedor responsável por uma plataforma usada por mais de 100 hospitais, que levava dados de vários bancos PostgreSQL para o Elasticsearch.

## Ferramentas e formação

Trabalho principalmente com Java, Groovy, Spring Boot, Micronaut, Kafka, PostgreSQL, Redis, Kubernetes, Angular e Claude Code. Estou estudando Kotlin.

Sou formado em Engenharia de Computação pela PUC Goiás. Quatro projetos dessa época: um [compilador](https://github.com/yanlobianchi/Compiler), um [interpretador de calculadora em Bison](https://github.com/yanlobianchi/interpreter-bison-calc) e sistemas distribuídos com [sockets](https://github.com/yanlobianchi/sistemas-distribuidos.vacina-socket) e [REST](https://github.com/yanlobianchi/sistemasdistribuidos.restapi).
