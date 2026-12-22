# DAVID PRADO
Title: Full-Stack Software Engineer
Contact: London, ON | (phone, email and links come from templates/cv-template.docx)

## PROFESSIONAL SUMMARY
Full-Stack Software Engineer with 6+ years of experience, almost 4 of them on company teams. For the last 2, I’ve worked independently: I talk to the users, make the technical decisions and ship to production myself. I build SaaS and web applications with TypeScript, Node.js and React, and I own features across the full software development lifecycle: design, implementation, automated tests and production support. My background includes educational technology, with a training platform for students, instructors and administrators. I was also technical lead for the order module of a logistics platform processing 5,000+ shipments per day, where I reviewed code and mentored junior developers.

## TECHNICAL SKILLS
**Core stack:** TypeScript, JavaScript, Node.js, React, Next.js (SSR/SSG), NestJS, Express, PostgreSQL
**Testing & code quality:** Automated tests, Jest, Cypress, Vitest, Playwright, integration testing, code reviews, SonarQube, ESLint, Prettier
**DevOps & cloud:** CI/CD, GitHub Actions, Docker, Kubernetes, AWS, Git, GitHub, Bitbucket, Vercel, Linux VPS
**Monitoring:** Sentry, Datadog, CloudWatch, health checks and alerts
**Backend & data:** REST APIs, GraphQL, Prisma, Drizzle, MongoDB, MySQL, Redis, BullMQ, Row-Level Security
**Frontend:** React Query / TanStack, Redux, Vite, PWA, Tailwind, HTML5, CSS, Sass, WCAG accessibility, web performance (Lighthouse)
**Architecture & practices:** System architecture, clean architecture, modular monolith, monorepos (pnpm), ADRs, Agile/Scrum, Jira
**AI-assisted development:** Claude Code, Codex, agentic coding workflows, spec-driven development

## PROFESSIONAL EXPERIENCE

### Full-Stack Developer (Independent) | Mar 2024 – Present
Self-employed | London, ON · Remote
Custom web systems and AI-powered products for small businesses and my own ventures, mostly replacing paper-based or manual workflows. Spec-driven delivery with AI coding agents (Claude Code, Codex) used daily: architecture decisions recorded as ADRs, specs before code, and integration tests in CI.

#### Offline Inspection System · Ontario Greenhouses, London, ON | Aug 2026 – Oct 2026
- Gathered requirements with cross-functional stakeholders in Health & Safety and Human Resources to digitize inspections at two sites. Found that poor connectivity was why the previous tool was abandoned.
- Designed and built, as the sole developer, an offline-first PWA in TypeScript, React and NestJS, piloted with **~30 users**. It organizes work areas, assigns owners, and tracks findings to corrective action.
- Solved offline sync with the outbox pattern on IndexedDB and Service Workers, and protected the records with per-site Row-Level Security and hash-chained audit logs aligned with OHSA requirements.
- Set up Sentry error monitoring and alerts, ran integration tests in the CI/CD pipeline, and recorded risks and trade-offs in **12 ADRs**.
**Stack:** TypeScript · React · Vite · TanStack · Node.js · NestJS · PostgreSQL · Drizzle · pg-boss · Docker

#### ClawPuzzle · AI personalization platform for Puzzle Salvaje, Ecuador | Aug 2026 – Oct 2026
- Built the technology for a custom puzzle business with **5+ years** of operation to launch a new line of AI-personalized wooden puzzles, connected to its Shopify store through the GraphQL API.
- Shipped the personalization flow to production, covered by Jest unit tests for the logic and integration tests for the API and database in CI.
- Reduced technical debt in an in-house generation engine: redesigned the data model, removed **90+ obsolete files**, and merged two repositories into a monorepo while preserving Git history.
**Stack:** Next.js · React · TypeScript · NestJS · PostgreSQL · Prisma · fal.ai · Shopify · GraphQL

#### Claw & Soul · AI Pet Art E-commerce, Technical Co-Founder | Apr 2025 – Present
- Built end to end an e-commerce platform that turns pet photos into AI art and paint-by-numbers kits, and shaped technical and product decisions with a business partner.
- Designed an asynchronous Node.js pipeline with BullMQ/Redis: photo analysis with vision models, dynamic prompting, and generation with fal.ai.
- Audited every API endpoint for authentication and added auth guards where they were needed.
**Stack:** Next.js · React · TypeScript · NestJS · PostgreSQL · BullMQ/Redis · AWS · Shopify · GraphQL

#### Meal Ordering System · Horizon Place care residence, London, ON | Mar 2024 – Aug 2024
- Designed and built a full-stack web application to replace paper meal orders, piloted with **60+ residents** and **two shifts**, saving **10–20 minutes per service**.
- Eliminated errors by displaying allergies, diets, and preferences to staff in real time.
- Presented it to non-technical leadership and earned approval from the manager and regional coordinator.
**Stack:** Next.js · React · Strapi · Socket.IO

### Frontend Software Engineer (Contract) | Nov 2024 – Feb 2025
Delphi (via Randstad) | Phoenix, AZ, USA · Remote from London, ON
- Migrated pages and components from WordPress to Next.js with SSR and SSG, as part of a migration that raised Lighthouse Performance from **45 to 90**, along with technical SEO and accessibility improvements.
- Integrated REST APIs with Axios and React Query for the vehicle parts catalog and store locator, optimizing caching and reducing redundant requests.
- Wrote automated tests with Jest (unit) and Cypress (E2E) and took part in code reviews within a distributed Agile/Scrum team, with GitHub Actions and SonarQube in the delivery process.

### Senior Software Developer | Jan 2022 – Aug 2023
Kruger Corp | Quito, Ecuador
- Technical lead for the order tracking module of Urbano, a logistics platform processing **5,000+ daily shipments**: the full lifecycle from customer creation to routing, delivery, and payment collection, within a three-developer team.
- Developed order, payment collection, and cash-on-delivery reconciliation services with Node.js (NestJS) and PostgreSQL, plus React views for customers and internal operations.
- Investigated a production issue where orders went missing when couriers lost their connection, and built with the team an offline flow that saved each order and sent it once the connection returned.
- Made architecture decisions and designed the data model for the order and payment flow, reviewed code, and mentored junior developers.
- Monitored production with Datadog, Sentry and CloudWatch, configured server infrastructure, and supported deployments on AWS.

### Software Developer | Jan 2020 – Oct 2021
Idukay | Quito, Ecuador
- Built the reporting module of a SaaS training platform (MongoDB, Express, React, Node.js) end to end for **~50 students and 8 courses**: progress, grades, and pass rates per course for instructors and administrators, plus a progress map for students.
- Integrated the platform with the web services of the SRI, Ecuador's tax authority, for electronic invoicing, with status and error handling, processing **60–70 invoices per month**.
- Tested critical logic with Jest, took part in code reviews, mentored junior developers, and supported the platform's business clients.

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
