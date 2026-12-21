# DAVID PRADO
Title: Full-Stack Developer | System Architecture & Solution Design
Contact: London, ON | (phone, email and links come from templates/cv-template.docx)

## PROFESSIONAL SUMMARY
Full-Stack Developer and Solution Designer with 6+ years of experience, almost 4 of them on company teams. For the last 2, I’ve worked independently: I talk to the users, make the technical decisions and ship to production myself. I translate business, operational and security requirements into practical solution designs, and I document them before writing code: architecture diagrams, data flows, dependency maps, interface documentation and design decisions recorded as ADRs. I design for resiliency and supportability: offline-first systems, database-level security and auditable records. At Kruger I evaluated technology products and vendor solutions and configured server and network infrastructure for a logistics platform processing 5,000+ shipments per day, where I was technical lead for the order module. I explain technical choices to technical and non-technical stakeholders, from Health & Safety staff to leadership.

## TECHNICAL SKILLS
**Architecture & design:** Solution design, architecture diagrams, data flows, dependency maps, interface documentation, ADRs (design decisions), offline-first (outbox pattern), modular monolith, clean architecture, Strategy pattern
**Security & resiliency:** Row-Level Security, role-based permissions, OAuth/OIDC, immutable hash-chained audit trails, offline sync with Service Workers and IndexedDB
**Infrastructure & cloud:** Server and network configuration, Linux servers, Docker, Kubernetes, AWS, CI/CD, Git, GitHub, Bitbucket, Vercel, Railway, Render
**Integration & data:** REST APIs, GraphQL, web services (XML), PostgreSQL, MongoDB, Redis, BullMQ, pg-boss, Socket.IO, Prisma, Drizzle
**Core stack:** TypeScript, JavaScript, React, Next.js, Node.js, NestJS, Python (basic)
**Testing & practices:** Jest, Cypress, integration testing, code review, technical documentation, Agile/Scrum, Jira, generative AI, Claude Code, Codex

## PROFESSIONAL EXPERIENCE

### Full-Stack Developer (Independent) | Mar 2024 – Present
Self-employed | London, ON · Remote
Custom web systems and AI-powered products for small businesses and my own ventures, mostly replacing paper-based or manual workflows. Technical documentation across each solution's lifecycle: specs before code, diagrams, ADRs and integration tests in CI, with AI coding agents (Claude Code, Codex) used daily.

#### Offline Inspection System · Ontario Greenhouses, London, ON | Aug 2026 – Oct 2026
- Gathered requirements with Health & Safety and Human Resources to digitize inspections across two sites, and identified the lack of connectivity in the greenhouse as the reason the previous tool was abandoned.
- Translated those operational and compliance requirements into an offline-first PWA for health & safety, maintenance, and electrical inspections, designed and built as the sole developer and piloted with **~30 users**. It tracks each finding through to corrective action.
- Designed for resiliency: offline sync with the outbox pattern on IndexedDB and Service Workers, so field work continues without network access. Implemented database-level immutability, per-site Row-Level Security, and hash-chained audit logs aligned with OHSA requirements.
- Documented the solution with architecture diagrams, data flows, dependency maps and **12 ADRs**, and applied spec-driven development (OpenSpec) with integration tests in CI.
- Guided the pilot users through installing and configuring the app on their phones and tablets, and supported them in English.
**Stack:** TypeScript · React · Vite · TanStack · NestJS · PostgreSQL · Drizzle · pg-boss · Dexie · Docker

#### Claw & Soul · AI Pet Art E-commerce · Technical Co-Founder | Apr 2025 – Present
- Built end to end, with a business partner, an e-commerce platform that turns pet photos into AI art and paint-by-numbers kits (Fanshawe Entrepreneurship & Innovation Program).
- Designed an asynchronous AI pipeline with BullMQ/Redis: photo analysis with vision models, dynamic prompting, and generation with fal.ai. Documented its architecture, data flows and service dependencies, and traced failed jobs to their cause.
- Integrated headless Shopify through its GraphQL APIs, modeling the product catalog, art styles and print formats with metaobjects and metafields. Implemented swappable art styles using the Strategy pattern.
**Stack:** Next.js · React · TypeScript · NestJS · PostgreSQL · BullMQ/Redis · fal.ai · Shopify · GraphQL · AWS

#### ClawPuzzle · AI personalization platform for Puzzle Salvaje, Ecuador | Aug 2026 – Oct 2026
- Built the technology for Puzzle Salvaje, a custom puzzle business with **5+ years** of operation and **thousands of units sold** in Ecuador, to launch a new line of AI-personalized wooden puzzles, integrated with the Shopify store through its GraphQL API.
- Modernized an in-house generation engine: redesigned the data model, removed **90+ obsolete files**, and merged two repositories into a monorepo while preserving Git history.
**Stack:** Next.js · React · TypeScript · NestJS · PostgreSQL · Prisma · fal.ai · Shopify · GraphQL

#### Meal Ordering System · Horizon Place care residence, London, ON | Mar 2024 – Aug 2024
- Identified the need to digitize paper meal orders while working in the residence's dietary department, then designed and built a full-stack web application to replace them.
- Piloted the app with **60+ residents**, **14 tables**, and **two shifts**, and won leadership approval. Eliminated errors by showing allergies, diets and preferences in real time, saving **10–20 minutes per service**.
**Stack:** Next.js · React · Strapi · Socket.IO

### Frontend Software Engineer (Contract) | Nov 2024 – Feb 2025
Delphi (via Randstad) | Phoenix, AZ, USA · Remote from London, ON
- Migrated pages and components from WordPress to Next.js with SSR and SSG, as part of a modernization that raised Lighthouse Performance from **45 to 90**, along with technical SEO and accessibility improvements.
- Integrated REST APIs with Axios and React Query for the vehicle parts catalog and store locator, optimizing caching and reducing redundant requests.
- Wrote unit tests with Jest and E2E tests with Cypress to ensure migration stability within a distributed Agile/Scrum team.

### Senior Software Developer | Jan 2022 – Aug 2023
Kruger Corp | Quito, Ecuador
- Technical lead for the order tracking module of Urbano, a logistics platform processing **5,000+ daily shipments**: the full lifecycle from customer creation to routing, delivery, and payment collection, within a three-developer team.
- Made architecture decisions and designed the data model for the order and payment flow, documented with architecture diagrams, data flows and dependency maps.
- Evaluated technology products and vendor solutions for architectural fit, security, supportability and lifecycle, and configured server and network infrastructure for the module's services.
- Developed order, payment collection, and cash-on-delivery reconciliation services with NestJS and PostgreSQL, plus React views for internal operations. Ensured quality through unit testing, code review and production deployment support, and mentored junior developers.

### Software Developer | Jan 2020 – Oct 2021
Idukay | Quito, Ecuador
- Integrated a professional training platform (MERN) with the web services of the SRI, Ecuador's tax authority, for electronic invoicing: XML invoice generation, status and error handling, and automatic delivery to users, processing **60–70 invoices per month**.
- Built the reporting module end to end, with backend and React frontend, for **~50 students and 8 courses**, and tested critical logic with Jest. Provided customer support in Spanish to the platform's clients.

## EDUCATION

### Entrepreneurship & Innovation Program and LeapIN Business Accelerator | Apr 2025 – Aug 2025
Fanshawe College | London, ON, Canada
- Developed a startup project from concept to prototype with mentorship from industry experts.

### Diploma, Internet Applications and Web Development | Sep 2023 – Apr 2025
Fanshawe College | London, ON, Canada

### Full Stack Developer with JavaScript · React Front-end Developer | 2019 – 2023
Platzi | Online

## LANGUAGES
**Spanish:** Native · **English:** Professional
