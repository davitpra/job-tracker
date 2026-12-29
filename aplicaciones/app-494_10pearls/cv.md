# DAVID PRADO
Title: Senior Full Stack Engineer | Node.js + React
Contact: London, ON | (phone, email and links come from templates/cv-template.docx)

## PROFESSIONAL SUMMARY
Senior Full Stack Engineer with 6+ years of experience, almost 4 of them on company teams. For the last 2, I’ve worked independently: I talk to the users, make the technical decisions and ship to production myself. I build SaaS applications with Node.js, NestJS, TypeScript, React and PostgreSQL, including multi-tenant platforms, REST APIs and relational data models. I’ve worked with resident diet and allergy data in a care residence, auditable health and safety records, and the web services of a government tax agency. I use Cursor, Claude Code and Codex daily, with specs and automated testing keeping the output reviewable. Native Spanish speaker, based in Canada and available as a contractor.

## TECHNICAL SKILLS
**Core stack:** Node.js, NestJS, TypeScript, React, PostgreSQL, REST APIs, Next.js, JavaScript, Express
**SaaS & architecture:** Multi-tenant SaaS architecture, Row-Level Security, role-based access control (RBAC), OAuth/OIDC, workflow engines, monorepos (pnpm), modular monolith, clean architecture, offline-first
**Data & queues:** Relational data modeling, Prisma, Drizzle, MongoDB, Redis, BullMQ, pg-boss, GraphQL
**Healthcare & compliance:** Healthcare data privacy, security and compliance, immutable audit trails, OHSA
**Cloud & DevOps:** AWS (EC2, S3, Lambda, API Gateway, CloudWatch), Docker, Kubernetes, CI/CD
**Monitoring & observability:** Datadog, Sentry, Kibana, health checks and alerts, production support
**Testing & quality:** Automated testing, Jest, Vitest, Cypress, Playwright, code reviews, SonarQube
**AI-assisted development:** Cursor, Claude Code, Codex, agentic coding workflows, spec-driven development
**Frontend:** Vite, React Query / TanStack, Redux, Tailwind, PWA, responsive UI, WCAG
**Ways of working:** Scrum, Agile, Jira, ADRs

## PROFESSIONAL EXPERIENCE

### Full-Stack Developer (Independent) | Mar 2024 – Present
Self-employed | London, ON · Remote
Custom web systems and AI-powered products for small businesses and my own ventures, mostly replacing paper-based or manual workflows. Spec-driven delivery with AI coding agents used daily: architecture decisions recorded as ADRs, specs before code, and integration tests in CI.

#### Offline Inspection System · Ontario Greenhouses, London, ON | Aug 2026 – Oct 2026
- Designed and built, as the sole developer, a React and NestJS platform for health & safety, maintenance and electrical inspections, piloted with **~30 users** across two sites.
- Modeled the workflow in PostgreSQL: each finding moves from report to assigned owner, corrective action and closure, with its history kept.
- Isolated data per site with Row-Level Security, and added database-level immutability and hash-chained audit logs aligned with OHSA requirements.
- Solved offline sync with the outbox pattern on IndexedDB and Service Workers. Set up Sentry and alerts.
- Documented the architecture in **12 ADRs** and used Cursor with spec-driven development (OpenSpec) and integration tests in CI.
**Stack:** TypeScript · React · Vite · TanStack · NestJS · PostgreSQL · Drizzle · pg-boss · Docker

#### Claw & Soul · AI Pet Art E-commerce · Technical Co-Founder | Apr 2025 – Present
- Built end to end an e-commerce platform that turns pet photos into AI art, sharing technical and product decisions with a business partner.
- Designed an asynchronous pipeline in NestJS with BullMQ/Redis: photo analysis with vision models, dynamic prompting, and generation with fal.ai, with swappable art styles (Strategy pattern).
- Deployed AWS Lambda and API Gateway services for Shopify webhooks and image processing, with S3 presigned URLs for uploads.
**Stack:** Next.js · React · TypeScript · NestJS · PostgreSQL · BullMQ/Redis · AWS · Shopify · GraphQL

#### ClawPuzzle · AI personalization platform for Puzzle Salvaje, Ecuador | Aug 2026 – Oct 2026
- Adapted an in-house generation engine for a second product: redesigned the data model, removed **90+ obsolete files**, and merged two repositories into a monorepo.
**Stack:** Next.js · React · TypeScript · NestJS · PostgreSQL · Prisma · fal.ai · Shopify

#### Meal Ordering System · Horizon Place care residence, London, ON | Mar 2024 – Aug 2024
- Identified the need to digitize paper meal orders while working in the residence's dietary department, then built a full-stack web application piloted with **60+ residents**, **14 tables**, and **two shifts**.
- Eliminated errors by displaying allergies, diets, and preferences in real time, saving **10–20 minutes per service**. Earned approval from the manager and the regional coordinator.
- Now extending the idea independently into a meal-management app, with a data model that covers care homes, schools and medical centers.
**Stack:** Next.js · React · Strapi · Socket.IO

### Frontend Software Engineer (Contract) | Nov 2024 – Feb 2025
Delphi (via Randstad) | Phoenix, AZ, USA · Remote from London, ON
- Migrated pages and components from WordPress to Next.js with SSR and SSG, as part of a migration that raised Lighthouse Performance from **45 to 90**.
- Integrated REST APIs with Axios and React Query for the vehicle parts catalog and store locator, reducing redundant requests.
- Wrote unit tests with Jest and E2E tests with Cypress, and took part in code reviews within a distributed Scrum team.

### Senior Software Developer | Jan 2022 – Aug 2023
Kruger Corp | Quito, Ecuador
- Technical lead for the order tracking module of Urbano, a multi-tenant logistics platform processing **5,000+ daily shipments**: the full lifecycle from customer creation to routing, delivery, and payment collection, within a three-developer team.
- Developed order, payment collection, and cash-on-delivery reconciliation services with Node.js, NestJS and PostgreSQL, plus React and Vite views for customers and internal operations.
- Made architecture decisions and designed the relational data model for the order and payment flow. Reviewed code and mentored junior developers.
- Supported production on AWS (EC2, S3, CloudWatch) and Kubernetes, with Datadog and Sentry for monitoring, unit tests and CI/CD.

### Software Developer | Jan 2020 – Oct 2021
Idukay | Quito, Ecuador
- Integrated a multi-tenant SaaS training platform (Node.js, React, MongoDB) with the web services of the SRI, Ecuador's government tax authority, for electronic invoicing: XML generation, status and error handling, and automatic delivery to users, processing **60–70 invoices per month**.
- Built the reporting module end to end, with backend and React frontend, for **~50 students and 8 courses**. Tested critical logic with Jest and gave customer support in Spanish.

## EDUCATION

### Entrepreneurship & Innovation Program and LeapIN Business Accelerator | Apr 2025 – Aug 2025
Fanshawe College | London, ON, Canada

### Diploma, Internet Applications and Web Development | Sep 2023 – Apr 2025
Fanshawe College | London, ON, Canada

### Full Stack Developer with JavaScript · React Front-end Developer | 2019 – 2023
Platzi | Online

## LANGUAGES
**Spanish:** Native · **English:** Professional
