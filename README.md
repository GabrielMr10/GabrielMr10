# Gabriel Meira

**Software engineer (B.Eng. in Software Engineering)** building AI voice agents, automations and Python backends for small businesses and SaaS teams. Founder of Vesper, based in Londrina, Brazil, working US business hours.

## What I build

- **AI voice agents for phone calls**: a natural-sounding voice that answers, qualifies callers and books appointments (Retell AI, FastAPI, ElevenLabs)
- **Lead response and follow-up** over SMS, email and WhatsApp
- **GoHighLevel automation**, extended through its API and webhooks
- **Payments and billing**: payment reminders and follow-up on overdue invoices
- **Integrations** between CRMs, forms, payment platforms and internal tools, including systems with no public API
- **Backends and APIs** in Python/FastAPI with PostgreSQL and Redis, with Vue.js frontends when a UI is needed
- **n8n workflows** built to be maintained, not just demoed

## Selected work

- **AI receptionist for a barbershop**: text and voice replies, routes each client to the right barber and books into scheduling software that has no public API. Started in n8n, rebuilt in Python/FastAPI.
- **AI SDR for a solar energy company**: qualifies incoming leads and runs follow-ups with specialized sub-agents.
- **Voice AI agent** for appointment scheduling over the phone (Retell AI + FastAPI).
- **[vesper-cobranca](https://github.com/GabrielMr10/vesper-cobranca)**: payment reminder system for Asaas charges, built for my own company. Asaas API, PostgreSQL and Docker, with automated tests, mutation-testing proofs and secret scanning in CI. Paused before production; message sending is simulated.
- **[CRM-AI](https://github.com/GabrielMr10/CRM-AI) + [crm_frontend](https://github.com/GabrielMr10/crm_frontend)**: public multi-tenant CRM. FastAPI, SQLAlchemy, Alembic and PostgreSQL on the backend; Vue 3, TypeScript, Pinia and Tailwind CSS on the frontend.
- **Security**: background in bug bounty research (nuclei, subfinder, Burp Suite). [Reported](https://github.com/valdeirsapara/asaas-sdk/issues/1) debug logging that wrote card data and tax IDs to logs in an open-source Asaas SDK.

## Stack

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?logo=n8n&logoColor=white)
![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?logo=vuedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![Claude](https://img.shields.io/badge/Claude_API-D97757?logo=anthropic&logoColor=white)

## How I work

Production first: error handling, idempotency, structured logging and token cost control are there from day one, because they decide whether an automation survives its first month. I deliver in short milestones with a working demo at each step.

**[Hire me on Upwork](https://www.upwork.com/freelancers/~01f2a7aa30092751b0)**
