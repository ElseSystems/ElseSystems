# Samuel Else

🇺🇸 [English](README.md) · 🇧🇷 **Português**

Desenvolvedor full stack em Brasília. Construo software que roda o negócio de verdade: agendamento multi-tenant, financeiro, sistemas de produção e ferramentas desktop que tiram trabalho repetitivo da rotina das pessoas.

Seis anos com TypeScript, Python e SQL — de front-ends em Angular e React a microsserviços na AWS e integrações de pagamento em produção. Aberto a vagas **remotas**, no Brasil e no exterior, em qualquer fuso.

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
[![Microservices](https://img.shields.io/badge/Microservices-5A29E4?logo=apachekafka&logoColor=white)](#o-que-eu-construo)
[![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)](https://redis.io/)
[![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=111)](https://supabase.com/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)

## O que eu construo

- **Microsserviços e APIs** — serviços em FastAPI e Node.js, isolamento de dados multi-tenant (schema por cliente no PostgreSQL, row-level security no Supabase), filas com Redis/Bull e tempo real com Socket.IO.
- **Cloud (AWS)** — deploy e operação de cargas em produção na AWS, com Docker.
- **Front-ends** — aplicações em Angular, React e Next.js para quem usa o sistema o dia inteiro.
- **Gateways de pagamento** — Asaas (Pix, Pix Automático, cartão e assinaturas) e Mercado Pago (assinaturas e pagamentos), com webhooks e limites por plano.
- **Integrações** — WhatsApp (Evolution API, Baileys), OAuth do Google Drive, automações com OpenAI e Typebot.

## Projetos em destaque

### [Else Barber](https://github.com/ElseSystems/Else_Barber)

Gestão e agendamento multi-tenant para barbearias (**ElseBarber**) e salões (**ElseStudio**). Uma única aplicação FastAPI atende todas as casas, e cada casa tem seu próprio schema no PostgreSQL. O app web é Next.js 16, React 19 e Tailwind CSS.

O cliente agenda pelo link da própria barbearia, inclusive fora do horário. Lembretes saem pelo WhatsApp via Evolution API. As comissões separam serviço e produto por profissional. O dono fecha o dia com recebíveis, estoque e custos operacionais, sem planilha. Clientes podem ter assinatura e pagar com cartão, Pix ou Pix Automático via Asaas. A mesma base cobre contratos, limites de plano e uma recepcionista com IA opcional.

Proprietário. Versão 1.2.1. Publicado para avaliação de portfólio, não como código aberto.

### Else_ERP

ERP para operações de produção. API em FastAPI, cliente em React com Vite e banco SQL Server. Repositório privado; peça uma demonstração.

### [Else Finance](https://github.com/ElseSystems/Else_Finance)

Console financeiro multi-tenant. React 18, TypeScript, Vite, Tailwind e Supabase (PostgreSQL, Auth, row-level security). Cada empresa é um tenant. O dashboard compara receitas e despesas, e a contabilidade cobre lançamentos, centros de custo e plano de contas hierárquico. Lançamentos podem ser ditados em português pela Web Speech API. Admins gerenciam usuários, planos e assinaturas.

### [Else Chat](https://github.com/ElseSystems/Else_chat)

Central de atendimento multiempresa no WhatsApp, da ElseSystems. Express e Sequelize com PostgreSQL, Redis e Bull, Baileys para a sessão do WhatsApp, Socket.IO e cliente em React 17. Inclui tickets e filas, campanhas, construtor visual de fluxos, prompts com OpenAI, Typebot, agendamentos e planos por empresa. Roda localmente com Docker Compose.

### [Else Cloud](https://github.com/ElseSystems/Else_Cloud)

Uploader desktop para o Google Drive. Python, PyQt5 e OAuth de app instalado. Você aponta uma pasta, ele envia cada arquivo com upload retomável e gera `link{pasta}.txt` com o nome e o `webViewLink` de cada arquivo. MIT.

## O que eu gosto de entregar

Fico no problema até a pessoa que usa o sistema não precisar mais ficar vigiando ele.

- Uma barbearia roda a partir de um link: o cliente agenda, o WhatsApp lembra e o profissional vê a própria comissão.
- Um novo tenant financeiro já nasce isolado, com plano de contas, centros de custo e estado de assinatura, porque a row-level security faz parte do modelo de dados.
- Um PC Windows recém-formatado instala um catálogo de programas a partir de um pendrive. O [Else Automate Instalation](https://github.com/ElseSystems/Else_Automate_instalation) faz isso: instalação expressa ou escolhida, silenciosa e portátil. Python e CustomTkinter. MIT.

## Publicações

- [Integrações bancárias em um ERP: boleto, PIX, PIX Automático e TED](publicacoes/integracoes-bancarias/README.md) — visão sênior de desenho sobre emitir cobranças e confirmar o recebimento sem tratar o webhook do banco como prova de pagamento.

## Contato

| | |
| --- | --- |
| Site | [elsesystems.com](https://elsesystems.com) |
| E-mail | [contato@elsesystems.com](mailto:contato@elsesystems.com) |
| LinkedIn | [samuel-else](https://www.linkedin.com/in/samuel-else-b10657367) |
| Local | Brasília, Brasil |
| Trabalho | Remoto, qualquer fuso |
