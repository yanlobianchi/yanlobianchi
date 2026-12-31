# Yan Lo Bianco

English | [Português](https://github.com/yanlobianchi/yanlobianchi/blob/main/README.pt-BR.md)

**Senior back-end engineer: Java, distributed systems, and engineering with AI agents.**

Goiânia, Brazil (UTC−3). Open to remote roles. [LinkedIn](https://www.linkedin.com/in/yanlobianchi/) | [Portfolio](https://yan-lobianco.netlify.app/en/)

## Open code

<a href="https://github.com/yanlobianchi/agentic-dev-pipeline"><picture><source media="(prefers-color-scheme: dark)" srcset="images/pipeline-dark.svg"><img src="images/pipeline-light.svg" width="500" alt="agentic-dev-pipeline, built with the process it ships. A loop: issue, spec, pull request, lessons, better pipeline, and back to the next issue. A person approves the spec, the pull request and each change to the pipeline."></picture></a>
<a href="https://github.com/yanlobianchi/cdc-consistency-lab"><picture><source media="(prefers-color-scheme: dark)" srcset="images/cdc-lab-dark.svg"><img src="images/cdc-lab-light.svg" width="320" alt="cdc-consistency-lab. Events 1 and 2 arrive late, twice or not at all, and the target still ends with 1 and 2 in every case."></picture></a>

**[agentic-dev-pipeline](https://github.com/yanlobianchi/agentic-dev-pipeline)** takes a ticket from spec to release with coding agents: one skill per stage, tested scripts for the gates, and a person on the decisions.

It is developed with its own process, in public. Follow one ticket: [issue #39](https://github.com/yanlobianchi/agentic-dev-pipeline/issues/39), its [spec](https://github.com/yanlobianchi/agentic-dev-pipeline/blob/main/docs/specs/39.md), [pull request](https://github.com/yanlobianchi/agentic-dev-pipeline/pull/42) and [lessons](https://github.com/yanlobianchi/agentic-dev-pipeline/blob/main/docs/lessons/39.md), and the [pipeline fix](https://github.com/yanlobianchi/agentic-dev-pipeline/pull/46) that came from them. On 30 December 2026 the repo had 23 merged pull requests, 15 specs and lessons from 8 tickets.

<!-- Demo: when agentic-dev-pipeline#49 is done, put the GIF here:
<img src="images/demo.gif" width="830" alt="A ticket going through the pipeline, from issue to merged pull request">
-->

**[cdc-consistency-lab](https://github.com/yanlobianchi/cdc-consistency-lab)** keeps a multi-tenant database correct when change events arrive late, twice or never. It runs on Java 21, Kafka Streams, Debezium and PostgreSQL, with a one-command demo and tests against a real database, including 50 concurrent races.

## Eight years at ZG Soluções

I was a developer at this Brazilian health-tech company from August 2018 to November 2026, starting as a software development intern and working as a senior engineer from July 2022. The code belongs to the company, so I can describe this work but not link to it.

- **Monolith to event-driven platform.** I helped migrate the most critical module to a multi-tenant platform with Kafka and Debezium, while the old system kept running.
- **AI development toolkit.** I built the internal toolkit that about 50 developers adopted, and a QA agent that tests tickets in isolated Kubernetes jobs.
- **Production support.** I moved an approval step out of the HTTP request and into Kafka, which cut the endpoint's p95 from 26 s to 3 s. I also put 88 SigNoz alerts under version control.
- **Hospital analytics.** I was the lead developer of a platform used by more than 100 hospitals, fed by many PostgreSQL databases into Elasticsearch.

## Tools and education

I work mostly with Java, Groovy, Spring Boot, Micronaut, Kafka, PostgreSQL, Redis, Kubernetes, Angular and Claude Code. I am studying Kotlin.

I have a degree in Computer Engineering from PUC Goiás. Four projects from that time: a [compiler](https://github.com/yanlobianchi/Compiler), a [calculator interpreter in Bison](https://github.com/yanlobianchi/interpreter-bison-calc), and distributed systems with [sockets](https://github.com/yanlobianchi/sistemas-distribuidos.vacina-socket) and [REST](https://github.com/yanlobianchi/sistemasdistribuidos.restapi).
