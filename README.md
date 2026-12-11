# Ahmad Danish Ikhwan

**Backend & Data Engineer** · Shah Alam, Malaysia

I build backend systems and data pipelines that hold up in production: job queues, real-time services, idempotent ingestion and tested warehouse models. I'm a Software Engineering graduate of the **Moscow Aviation Institute**, where I studied on scholarship. I started with full-stack TypeScript and now focus on data engineering on Google Cloud.

[Portfolio](https://danishikhwan.dev) · [Résumé](https://danishikhwan.dev/resume.pdf) · [LinkedIn](https://my.linkedin.com/in/ahmad-danish-ikhwan-bin-zairul-akhbar-6895a215a) · [Email](mailto:danishikhwn03@gmail.com)

---

### About

- 🎓 **B.Sc. Software Engineering**, Moscow Aviation Institute, Russia (2022 – 2026), on scholarship
- 💼 **Backend Developer Intern** (2024): built an AI-powered real-time chat application (Express, TypeScript, WebSockets)
- 💼 **Junior Application Developer**, HPCS Sdn Bhd (May – Aug 2021)
- 🏆 **2nd Place**, Young Founder Summit Asia, Beijing (2019)
- 🔭 **Now:** building [SocialPulse AI](https://github.com/dnshikhwan/socialpulse), an end-to-end data platform on GCP
- 🌱 **Learning:** Dagster orchestration, analytics engineering with dbt, and LLM-powered data apps (Text-to-SQL + RAG)

---

### Selected work

**[SocialPulse AI](https://github.com/dnshikhwan/socialpulse)**: *Analytics platform for top YouTube creators (in progress)*
- Daily, idempotent ingestion from the YouTube Data API into a date-partitioned Parquet lake on GCS (Polars). It keeps API quota use low with uploads-playlist reads, batched calls and capped comment sampling.
- Bronze → Silver → Gold warehouse in dbt + DuckDB, with growth and engagement marts and data tests on every grain.
- GCP infrastructure in Terraform. CI/CD on GitHub Actions authenticates with Workload Identity Federation, so no keys are stored. Includes secret scanning and Dependabot.
- *Next:* Dagster orchestration with a test-gated publish step, Discord alerting, and a Text-to-SQL + RAG copilot.

`Python` `Polars` `dbt` `DuckDB` `GCS` `Terraform` `GitHub Actions`

**[OptiTruck](https://github.com/dnshikhwan/optitruck-server)**: *Truck load and route optimisation platform (final-year project)* · [Live](https://optitruck-client.vercel.app) · [Client](https://github.com/dnshikhwan/optitruck-client)
- 3D load-packing engine that runs several heuristics (Bottom-Left-Fill, Extreme Point, GRASP-VND, greedy search). Each plan is checked against centre-of-gravity, fragility, support and LIFO multi-stop unloading rules.
- Delivery route planning with nearest-neighbour construction plus 2-opt improvement.
- Long optimisation jobs run on BullMQ queues and worker threads, with progress pushed to the browser over Socket.IO.
- Multi-tenant NestJS API (companies, invitations, drivers, trucks, shipments) with JWT auth, PostgreSQL (TypeORM) and Redis caching.

`TypeScript` `NestJS` `PostgreSQL` `Redis` `BullMQ` `Socket.IO` `React`

**[Document Ingestion Pipeline](https://github.com/dnshikhwan/reducto-clone)**: *Local extraction of invoices and financial reports (EN/MS)*
- Converts PDFs and images to Markdown and structured tables using Docling, with a local Qwen model labelling table structure.
- Validates extracted figures with arithmetic: line items, subtotals, tax and totals must reconcile. Results are marked `verified`, `unverified` or `low_confidence`, so a number that couldn't be checked is never reported as correct.
- Free and local: no paid APIs, and documents never leave the machine.

`Python` `Docling` `Qwen` `TypeScript`

**More projects**

| Project | What it is | Stack |
|---|---|---|
| [Emaily](https://github.com/dnshikhwan/emaily) | Email campaigns with scheduled sending via job queues | NestJS, PostgreSQL, Redis, BullMQ, Docker |
| [URL Shortener](https://github.com/dnshikhwan/url-shortener-redis) | Short links with Redis caching and click analytics | NestJS, PostgreSQL, Redis |
| [NotifyHub](https://github.com/dnshikhwan/notifyhub-server) | Webhooks as a service ([client](https://github.com/dnshikhwan/notifyhub-client)) | NestJS, TypeScript |
| [Real-Time Chat](https://github.com/dnshikhwan/message.io-prod) | WebSocket messaging app with AI features (internship project) · [Live](https://message-io-0x09.onrender.com/) | Node.js, Socket.IO, MongoDB, React |
| [MMASO Platform](https://github.com/dnshikhwan/mmaso_platform) | Learning dashboard for Malaysian students at MAI: announcements, notes, admin panel | React, TypeScript |
| [Calorie Tracker](https://github.com/dnshikhwan/calorie-tracker) | Food logging with daily calorie totals, run as three Docker containers | Next.js, NestJS, Prisma, PostgreSQL, Docker |

---

### Tech

| Area | Stack |
|---|---|
| Data | Python, Polars, dbt, DuckDB, Dagster, Parquet, PostgreSQL |
| Cloud & infra | Google Cloud, Terraform, Docker, GitHub Actions |
| Backend | TypeScript, Node.js, NestJS, Express, GraphQL, Redis, BullMQ, Socket.IO |
| Frontend | React, Next.js, TailwindCSS |

---

### GitHub activity

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=dnshikhwan&theme=github_dark" width="70%" alt="Contribution profile" />
</p>
<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=dnshikhwan&theme=github_dark" width="34%" alt="GitHub stats" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=dnshikhwan&theme=github_dark&utcOffset=8" width="34%" alt="Commits by time of day" />
</p>
<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=dnshikhwan&theme=github_dark" width="34%" alt="Top languages by commit" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=dnshikhwan&theme=github_dark" width="34%" alt="Repositories per language" />
</p>
