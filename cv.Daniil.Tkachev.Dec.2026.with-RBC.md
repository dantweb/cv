# Daniil Tkachev

**Staff / Principal Architect and Backend Engineer — Payments & Commerce Platforms**

Germany

[linkedin.com/in/daniiltkachev](https://www.linkedin.com/in/daniiltkachev/) · [github.com/dantweb](https://github.com/dantweb/) · [dantweb.dev](https://dantweb.dev)

## Profile

Backend engineer and platform architect with 15+ years of experience in e-commerce and e-payments. I design **provider-agnostic payment architectures**, lead payment-module development at OXID eSales, and built my own subscription-billing and marketplace platform, **VBWD**, from zero to 50 plugins and more than 9,000 automated tests.

My strength is the layer above the individual integration: payment state machines, webhook security, event-driven plugin systems, and test and CI discipline that keep a large codebase shippable. Around that I do pre-sales, estimation and risk assessment.

Earlier, at RBC, I grew newly acquired web projects to USD 12–50M revenue each and rose to Vice President, so I combine hands-on engineering with product ownership.

I am looking for a **Staff / Principal Engineer, Payments Architect or Engineering Lead** role in a German product company where payments, platform architecture or commerce infrastructure is core to the business.

## Key Achievements

- **Designed a reusable payment foundation for OXID 7.** OXID Payment Component is an event-driven "smart contract" payment state machine with early order creation, derived from an analysis of 5 providers (Stripe, Unzer, PayPal, Amazon Pay, TeleCash). It targets roughly 95% code reuse across providers.
- **Lead developer of the OXID Stripe module.** PHP 8.2 with 670+ test methods across unit, integration, security, E2E and load tests, plus mutation testing (Infection), PHPStan and PHPMD.
- **Built other payment modules PayPal, Amazon, Unzer, Mollie**.
- **Founded, architected and shipped VBWD,** a self-hosted SaaS billing, commerce and marketplace platform. 10 payment-provider integrations, 50 backend and 60+ frontend plugins, and native iOS clients. It is licensed under BSL 1.1.

## Core Competencies

| **Area** | **Skills** |
|---|---|
| **Payments** | Payment orchestration and state machines, PSP abstraction, webhooks (signature verification, idempotency, replay protection), capture/refund/cancel flows, subscriptions and recurring billing, invoicing and tax, PCI-aware design, non-custodial crypto |
| **PSPs** | Stripe, PayPal (Server SDK v2 / JS SDK v6), Unzer, Amazon Pay, Mollie, TeleCash, Mercado Pago, YooKassa, 2C2P (PromptPay, GCash, Alipay, WeChat Pay …) |
| **Architecture** | Plugin and extension architectures, event-driven systems, hexagonal / DDD, dependency injection, modular monoliths, microservices, multi-repo platform design, API design (REST, MCP) |
| **Languages** | PHP 8 (expert), Python (expert), TypeScript, Go, Swift |
| **Frameworks** | Symfony 4–7, OXID 6/7, Shopware 5/6, TYPO3, Flask, FastAPI, SQLAlchemy, Vue 3, SwiftUI |
| **Quality** | TDD, PHPUnit, Pytest, Vitest, Codeception, Playwright, k6 load tests, mutation testing, PHPStan, mypy, SOLID, Clean Code, PSR |
| **DevOps** | Docker, GitHub Actions, GHCR, Jenkins, GitLab CI, PostgreSQL, Redis, Nginx, Gunicorn, Alembic, Linux VPS operations |
| ## Ai / Llm | LLM-driven pipelines and agents, MCP servers, on-device ML (Whisper, WhisperKit, MLX), AI-assisted engineering workflows |
| **Leadership** | Technical ownership, architecture documentation, estimation and budgeting, pre-sales consulting, risk assessment, sprint planning |

## Professional Experience

**OXID eSales AG — Freiburg, Germany (enterprise e-commerce software)**

**Senior E-Payment Solutions Developer / Payment Architect** · Feb 2024 – Present

- I own the architecture and development of OXID's next-generation payment modules for OXID eShop 7.4+ (PHP 8.2). The modules are used by high-volume enterprise merchants.
- **Payment Component (base layer):** I designed a provider-agnostic, event-driven payment foundation. It includes a contract state machine, early order creation, a unified webhook pipeline, capture/refund handling and headless/MCP checkout. It is documented with layered architecture docs and PlantUML.
- **Stripe module:** lead developer (292 of 350 commits). Scope: wallets and Payment Element, webhooks, refunds, and security hardening. Testing is multi-layer (unit, integration, security, Playwright E2E, k6 load, mutation).
- **PayPal module:** I rebuilt it on the Payment Component using the modern PayPal SDKs and Smart Buttons. It has an idempotent 4-guard webhook chain and matches the Stripe module's security controls.
- **Other providers:** integration and environment work for Unzer, Amazon Pay, Mollie and TeleCash.
- **Pre-sales and delivery:** I produce technical estimates, development budgets and risk assessments for payment projects, and I introduce AI-assisted tooling into development and QA.
- **Stack:** PHP 8.2, Symfony, OXID 7, Python, TypeScript, PHPUnit 11, PHPStan, Infection, Playwright, k6, Docker, GitHub Actions.

**Senior Core Backend Developer** · Feb 2023 – Jan 2024

- I contributed to the OXID eShop CE core, including the upgrade of the test suite from PHPUnit 9 to 10 (OXDEV-7513) and coverage of basket and checkout components.
- I improved automated testing (Codeception, PHPUnit) and CI for the core platform.
- **Stack:** PHP 8, Symfony, Codeception, PHPUnit, Docker, GitHub CI.

**VBWD — Principal Architect (independent product) · Dec 2025 – Present**

*vbwd.cc · self-hosted SaaS billing, commerce and marketplace platform*

- **Architecture and scale:** I designed and built VBWD end to end as a multi-repo platform:
  - a Python/Flask backend with a layered design (routes, services, repositories), dependency injection and an event bus;
  - 3 Vue 3 / TypeScript frontends (a shared core library, the user app, and the admin back-office);
  - an experimental Go backend;
  - an SEO prerender service;
  - native iOS and Android clients.
- **Plugin architecture:** the core stays domain-agnostic, and all features live in plugins (50 backend, 34 user-facing and 33 admin frontend plugins). Plugin state has a single source of truth across all apps. An automated architecture oracle enforces the core/plugin boundary.
- **Payments and billing:**
  - subscriptions and trial-to-paid recurring billing, invoicing with discount/tax reconciliation, and a unified price factory;
  - 10 PSP adapters: Stripe, PayPal, Mercado Pago, YooKassa, Conekta, Toss Payments, TrueMoney, PromptPay, 2C2P with about 10 APAC wallets, and non-custodial crypto;
  - token payments, referrals and withdrawals.
- **Platform features:**
  - a headless CMS with prerendering and SEO;
  - a marketplace, and a licence authority/hub that uses a broker model for verification;
  - an MCP server so AI agents can drive the platform;
  - LLM chat and Telegram bots;
  - metered data-set sales;
  - GitHub-repo access sold by subscription;
  - booking, shop, e-mail and analytics.
- **Engineering discipline:**
  - about 9,300 backend test functions and 839 frontend test suites, all written test-first;
  - per-plugin CI isolation and Alembic migrations;
  - GitHub Actions, then GHCR, then automated SSH deploy to production;
  - 151 documented sprints.
- **Business model:** BSL 1.1 licence with a Bitcoin-denominated Additional Use Grant: free below 6.7 BTC in annual revenue, commercial licence above.
- **Stack:** Python 3.11, Flask, SQLAlchemy 2, PostgreSQL 16, Redis, Vue 3, Pinia, Vite, TypeScript, Go, Swift, Docker, Nginx, GitHub Actions.

**LoopAI — Architect (AI automation platform) · Sep 2024 – Present**

- I built an agent-based automation engine. YAML-defined "loops" chain scraping and RSS, LLM text generation, image generation (Replicate) and multi-channel publishing.
- **Architecture:**
  - multi-repo: a Python core (about 14k lines), a Flask API, and a Vue admin;
  - microservices for inter-agent messaging (agent_post) and an agent token economy (agent_bank);
  - PostgreSQL, Redis and Docker, with images on GHCR and production hosting on Vultr.
- **Production use:** LoopAI powers **RedRobot** ([redrobot.online](https://redrobot.online), plus DE and EU editions). These are fully automated, multilingual news sites covering crypto, e-commerce, medtech and cloud. Data-driven prompt refinement removed repetitive headline patterns (for example, 89% of headlines used a colon before refinement).
- A WordPress-compatible adapter lets LoopAI pipelines publish into the VBWD CMS.

**Netzbewegung GmbH — Germany (digital agency) · Jan 2019 – Jan 2023**

**Backend Developer, E-Commerce Projects**

- I developed and maintained backend systems for consumer brands including **Haribo, Capri Sonne, Bruder Spielwaren and Kimberly-Clark**, using PHP 7/8, Symfony, Shopware 5/6 and TYPO3.
- I built high-load checkout and payment plugins and ERP/CRM integrations, and connected TYPO3, Magento and Shopware systems.
- I ensured performance and security compliance for high-traffic campaign and shop platforms.
- **Stack:** PHP, Symfony, Shopware, TYPO3, JavaScript/TypeScript, Vue.js, Python, GitLab CI, Docker.

**Digital Boutique — Moscow / London (digital agency) · Oct 2010 – Dec 2018**

**E-Commerce Backend Developer → CTO**

- I progressed from developer to CTO, leading the technical team and architecture for digital-retail and pharma-marketing projects.
- I designed and built custom Magento and WooCommerce solutions and back-end systems for clients including **Pfizer, AstraZeneca and Novartis**.

**RBC (RosBusinessConsulting) — Moscow (business media and internet holding) · 2000s**

**Manager of acquired web projects → Vice President**

- Started as manager of freshly acquired blogs and web projects; grew them into major business lines and was promoted to Vice President.
- Revenue growth (2006 USD): autonews.ru to USD 50M, research-rbc.ru to USD 30M, turist.ru to USD 12M.

## Selected Independent Projects (2025–2026)

- **ZakZak:** a native iOS app (Swift 6, SwiftUI, MVVM, modular SPM packages) on the VBWD plugin model. It is a citizen complaint app with chat-style LLM intake, geotagging and an offline draft store. Its backend plugin publishes a redacted open-data stream, with an optional paid metered API.
- **SayAgain / SayAgain+:** an offline iOS app for voice transcription and translation, built on hexagonal architecture. It uses Apple Speech and Translation, plus WhisperKit and an MLX on-device LLM in the Plus edition. No data leaves the device.
- **SoundVibes:** local, private speech-to-text for both sides of a call (microphone and system audio). It uses faster-whisper, detects language per utterance (EN/DE/RU) and can add offline live translation. Written in Python with 170 unit tests.
- **DataVibes:** a config-driven Python SDK that builds deterministic, versioned dataset snapshots (15 datasets, 219 tests) on a CI schedule. VBWD sells them as metered data products.

## Education

- **MBA, IT & Biotechnology**, Lomonosov Moscow State University (MSU) · 1998 – 2000
- **B.Sc. Bioinformatics**, Lomonosov Moscow State University (MSU) · 1994 – 1998

## Languages

English C2; German  B2 (nur  Hochdeutsch und Badisch); French B1;  Thai B1; Arabic A2; Chinese A1
