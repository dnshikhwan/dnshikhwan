# Ahmad Danish Ikhwan

**Software Engineer — Backend, Full-Stack, Data & AI Systems** · Shah Alam, Selangor, Malaysia

I build backend services, full-stack web applications, data pipelines, and verifiable local-LLM systems in **TypeScript** and **Python**. Software Engineering graduate of the **Moscow Aviation Institute** (CGPA 4.35/5.0, studied on scholarship).

[Portfolio](https://danishikhwan.dev) · [LinkedIn](https://www.linkedin.com/in/ahmad-danish-ikhwan) · [Email](mailto:danishikhwn03@gmail.com)

---

### Background

- **Education:** B.Sc. Software Engineering, Moscow Aviation Institute, Russia (Sep 2022 – Jul 2026) · CGPA 4.35/5.0
- **Ask4Key Sdn Bhd** *(Sep – Nov 2026, Contract)*: Built the FastAPI, Chroma, and local Gemma RAG backend indexing Delphix and KnowBe4 cybersecurity documentation for private, on-premise engineering search.
- **PixelPro Sdn Bhd** *(Dec 2024 – Feb 2025, Intern)*: Built the TypeScript/Express/Socket.IO/MongoDB real-time messaging backend (~40 REST endpoints, 2-step bcrypt + email OTP + tempSession JWT auth, reusable RBAC middleware).
- **HPCS Sdn Bhd** *(May – Jul 2021, Contract)*: Delivered full-stack React/REST features and a shared 20-component UI library across 2 client admin panels.
- **Now:** Building [SocialPulse](https://github.com/dnshikhwan/socialpulse), an end-to-end data platform on GCP (`Polars`, `Parquet`, `dbt`, `DuckDB`, `Terraform`).

---

### Selected Work

**[SocialPulse](https://github.com/dnshikhwan/socialpulse)** — *Cloud Data Lake & Analytics Warehouse*
- Daily, idempotent YouTube Data API ingestion into a date-partitioned **Parquet** lake on **Google Cloud Storage** using **Polars** (60+ automated tests).
- Bronze -> Silver -> Gold warehouse in **dbt + DuckDB** with growth/engagement marts and data tests.
- **Terraform** IaC + keyless **Workload Identity Federation** in GitHub Actions CI/CD (zero stored keys).

`Python` `Polars` `Parquet` `dbt` `DuckDB` `GCS` `Terraform` `GitHub Actions`

**[Local Invoice Ingestion Engine](https://github.com/dnshikhwan/reducto-clone)** — *Verifiable Local-LLM Document Pipeline*
- Parses PDFs and images with **Docling** and restricts a local 4B Qwen model (`llama.cpp`) strictly to table labeling—deterministic Python copies every numeric value so the model never writes numbers.
- Achieved **99.58% cell accuracy** across 18 synthetic documents (158/158 header fields across 20 invoices) and rejected **100% of 134 single-fault corrupted invoice mutations** via arithmetic reconciliation checks.
- Next.js review dashboard backed by **340+ pytest and Vitest tests** in GitHub Actions CI.

`Python` `FastAPI` `Next.js` `Docling` `llama.cpp` `pytest` `Vitest`

**[OptiTruck](https://github.com/dnshikhwan/optitruck-server)** — *3D Bin Packing & Vehicle Routing Platform* · [Live](https://optitruck.danishikhwan.dev) · [Client](https://github.com/dnshikhwan/optitruck-client)
- Offloaded 5 3D load-packing solvers (Greedy, FFD, BLF, Extreme Point, GRASP/VND) to **BullMQ** worker threads, cutting Node.js event-loop blocking by **3.7s/job** and sustaining **sub-70ms p95 API latency** across **2,830 k6 requests** (20 concurrent users, 0 errors, 1,415 queued jobs cleared).
- Multi-tenant **NestJS** API with PostgreSQL, Redis, live Socket.IO progress updates, interactive **Three.js** 3D load viewer, and English/Russian i18n deployed on AWS EC2 (Docker, Nginx, SSL) and Vercel.

`TypeScript` `NestJS` `PostgreSQL` `Redis` `BullMQ` `Socket.IO` `React` `Three.js` `Docker` `AWS` `k6`

**More Projects**

| Project | What it is | Stack |
|---|---|---|
| [Lindung.ai](https://github.com/dnshikhwan/lindung.ai) | Privacy-preserving AI wrapper ([Live](https://lindung-ai.danishikhwan.dev)) | TypeScript, Next.js |
| [Emaily](https://github.com/dnshikhwan/emaily) | Scheduled email campaigns with priority job queues & retry backoff | NestJS, PostgreSQL, Redis, BullMQ, Docker |
| [URL Shortener](https://github.com/dnshikhwan/url-shortener-redis) | Short links with Redis caching and async click analytics | NestJS, PostgreSQL, Redis |
| [NotifyHub](https://github.com/dnshikhwan/notifyhub-server) | Webhooks as a service ([Client](https://github.com/dnshikhwan/notifyhub-client)) | NestJS, TypeScript |
| [MMASO Platform](https://github.com/dnshikhwan/mmaso_platform) | Learning dashboard and admin panel for Malaysian students at MAI | React, TypeScript |
| [Calorie Tracker](https://github.com/dnshikhwan/calorie-tracker) | Containerized food logging app (3 Docker containers) | Next.js, NestJS, Prisma, PostgreSQL, Docker |

---

### Core Stack

| Area | Technologies |
|---|---|
| **Languages** | TypeScript, Python, JavaScript, SQL |
| **Backend & APIs** | Node.js, NestJS, Express.js, FastAPI, REST APIs, Socket.IO, BullMQ |
| **Data & AI** | PostgreSQL, Redis, MongoDB, Polars, Parquet, dbt, DuckDB, Chroma (Vector DB), RAG, Local LLMs (Gemma, llama.cpp), Docling |
| **Frontend** | React, Next.js, Three.js |
| **Cloud, DevOps & Testing** | Docker, AWS (EC2), Google Cloud Storage, Terraform, GitHub Actions, Nginx, k6, pytest, Vitest |

---

### GitHub Activity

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
