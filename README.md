# Hi, I'm Rafael 👋

**Full stack developer from Salvador, Brazil. I build products end to end, from database to deployment.**

I'm one of two developers building internal products at Singular Pharma: a CRM, an event platform and data pipelines. I'm also studying Computer Science at UNIFACS.

[Portfolio](https://portifolio.rafaelrangelalmeida.com) · [LinkedIn](https://www.linkedin.com/in/rafael-rangel1)

## Things I've built

### [ENEM Simples](https://github.com/Rafael19722/enem-project) · [live](https://enem.rafaelrangelalmeida.com)

Custom practice tests from 15 years of Brazil's national university entrance exam. No sign-up, no ads.

**The hard part:** the source API allows 10 requests every 10 seconds and mislabels the subject of 149 of its 2,749 questions. I mirror the data in PostgreSQL and work out the real subject from each question's position in the exam.

`React` `NestJS` `Prisma` `PostgreSQL` `Docker` `Caddy`

### Alerta Cidadão · [api](https://github.com/copa-origem/alerta-cidadao-api) · [web](https://github.com/copa-origem/alerta-cidadao-web) · [live](https://alerta-cidadao.rafaelrangelalmeida.com)

A collaborative map where residents report urban problems and confirm or dispute each other's reports.

**The hard part:** generating PDF reports without making anyone wait. The API queues the job and replies right away, and the user gets the link once it's ready.

```mermaid
flowchart LR
    U([User]) -->|requests report| A[NestJS API]
    A -->|queues job| Q[[RabbitMQ]]
    Q --> W[Worker]
    W -->|reads data| D[(PostgreSQL)]
    W -->|PDF ready| S[WebSocket]
    S -->|download link| U
```

`NestJS` `Next.js` `PostgreSQL` `RabbitMQ` `Redis` `Docker`

### [mini-erp](https://github.com/Rafael19722/mini-erp) · in progress

A deliberately small orders and inventory domain, built to study concurrency with DDD, CQRS and events. Design decisions are documented as ADRs in the repo.

`TypeScript` `NestJS` `PostgreSQL` `Kysely` `Vitest`

### [Latin transpiler](https://github.com/A3-Transpilador/transpilador-latim) · team project

A programming language written in Latin that compiles to Python, with an LALR grammar, semantic analysis and code generation.

`Python` `Lark`

## What I work with

| | |
|---|---|
| **Languages** | TypeScript, Python, Go |
| **Backend** | NestJS, RabbitMQ, Prisma |
| **Frontend** | React, Next.js |
| **Data** | PostgreSQL, Redis, Airflow |
| **Infrastructure** | Docker, Linux, Nginx, Caddy, GitHub Actions, Azure |
