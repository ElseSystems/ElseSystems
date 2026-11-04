# Samuel Else

Full-stack developer in Brasília, Brazil. I build software that a business actually runs on: multi-tenant scheduling, finance, production systems, and desktop tools that take repetitive work off someone's afternoon.

Six years across TypeScript, Python, and SQL — from Angular and React front ends to microservices on AWS and payment integrations in production. Open to **remote** roles, any time zone.

[elsesystems.com](https://elsesystems.com) · [LinkedIn](https://www.linkedin.com/in/samuel-else-b10657367) · [contato@elsesystems.com](mailto:contato@elsesystems.com)

## Stack

[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=111)](https://developer.mozilla.org/docs/Web/JavaScript)
[![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![React](https://img.shields.io/badge/React-149ECA?logo=react&logoColor=111)](https://react.dev/)
[![Next.js](https://img.shields.io/badge/Next.js-111?logo=next.js&logoColor=white)](https://nextjs.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Node.js](https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?logo=microsoftsqlserver&logoColor=white)](https://www.microsoft.com/sql-server)
[![Angular](https://img.shields.io/badge/Angular-DD0031?logo=angular&logoColor=white)](https://angular.dev/)
[![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonwebservices&logoColor=white)](https://aws.amazon.com/)
[![Microservices](https://img.shields.io/badge/Microservices-5A29E4?logo=apachekafka&logoColor=white)](#what-i-build)
[![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)](https://redis.io/)
[![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=111)](https://supabase.com/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)

## What I build

- **Microservices & APIs** — FastAPI and Node.js services, multi-tenant data isolation (schema-per-tenant on PostgreSQL, row-level security on Supabase), queues with Redis/Bull, real-time with Socket.IO.
- **Cloud (AWS)** — deploying and running production workloads on AWS, containerized with Docker.
- **Front ends** — Angular, React, and Next.js apps for operators who use them all day.
- **Payment gateways** — Asaas (Pix, Pix Automático, card, subscriptions) and Mercado Pago (subscriptions and payments), with webhooks and plan limits.
- **Integrations** — WhatsApp (Evolution API, Baileys), Google Drive OAuth, OpenAI and Typebot automations.

## Featured projects

### [Else Barber](https://github.com/ElseSystems/Else_Barber)

Multi-tenant scheduling and shop management for barbershops (**ElseBarber**) and salons (**ElseStudio**). One FastAPI application serves every house; each house gets its own PostgreSQL schema. The web app is Next.js 16, React 19, and Tailwind CSS.

A client books from the shop's own link, including after closing. WhatsApp reminders go out through the Evolution API. Commissions split service and product per professional. The owner closes the day from receivables, stock, and operating costs instead of a spreadsheet. Clients can hold a subscription and pay with card, Pix, or Pix Automático via Asaas. The same codebase covers contracts, plan limits, and an optional AI receptionist.

Proprietary. Version 1.2.1. Built for portfolio review, not as an open-source grant.

### Ocean Production Hub

ERP for production operations. The API is FastAPI, the client is React on Vite, and the database is SQL Server. Private repository; ask me for a walkthrough.

### [Else Finance](https://github.com/ElseSystems/Else_Finance)

Multi-tenant finance console. React 18, TypeScript, Vite, Tailwind, and Supabase (PostgreSQL, Auth, row-level security). Each company is a tenant. The dashboard compares income and expenses, and the books cover transactions, cost centers, and a hierarchical chart of accounts. Entries can be spoken in Portuguese through the Web Speech API. Admins manage users, plans, and subscriptions.

### [Else Chat](https://github.com/ElseSystems/Else_chat)

WhatsApp service desk used as a white-label base. The tree vendors [AtendeChat](https://github.com/atendechat-org): Express and Sequelize on PostgreSQL, Redis and Bull, Baileys for the WhatsApp session, Socket.IO, and a React 17 client. The source includes tickets and queues, campaigns, a visual flow builder, OpenAI prompts, Typebot, schedules, and per-company plans. Local run is Docker Compose.

### [Else Cloud](https://github.com/ElseSystems/Else_Cloud)

Desktop uploader for Google Drive. Python, PyQt5, and an installed-app OAuth client. Point it at a folder; it uploads each file with a resumable upload and writes `link{folder}.txt` with the file name and Drive `webViewLink`. MIT.

## What I like to ship

I stay on the problem until the person using it can stop babysitting it.

- A shop runs from one link: the client books, WhatsApp reminds them, and the professional sees their own commission.
- A new finance tenant starts isolated, with a chart of accounts, cost centers, and a subscription state, because row-level security is part of the data model.
- A just-formatted Windows PC loads a software catalog from a USB stick. [Else Automate Instalation](https://github.com/ElseSystems/Else_Automate_instalation) is that tool: express or picked installs, silent switches, portable, no installer for the installer. Python and CustomTkinter. MIT.

## GitHub

<a href="https://github.com/ElseSystems"><img alt="GitHub stats for ElseSystems" width="480" src="https://github-stats-extended.vercel.app/api?username=ElseSystems&amp;show_icons=true&amp;hide_border=true&amp;include_all_commits=true" /></a>

<a href="https://github.com/ElseSystems"><img alt="Top languages for ElseSystems" width="480" src="https://github-stats-extended.vercel.app/api/top-langs/?username=ElseSystems&amp;layout=compact&amp;hide_border=true&amp;langs_count=8" /></a>

<img alt="Contribution streak for ElseSystems" width="480" src="https://streak-stats.demolab.com?user=ElseSystems&amp;hide_border=true" />

## Contact

| | |
| --- | --- |
| Website | [elsesystems.com](https://elsesystems.com) |
| Email | [contato@elsesystems.com](mailto:contato@elsesystems.com) |
| LinkedIn | [samuel-else](https://www.linkedin.com/in/samuel-else-b10657367) |
| Based in | Brasília, Brazil |
| Work | Remote, any time zone |
