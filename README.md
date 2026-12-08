### Hi, I'm Novy L 👋

Fullstack engineer and former head of tech with 20+ years of shipping software. I design, build and run whole products, from database to deployment. In 2026 I shipped five production systems solo, three of them with AI in production.

📍 Bandung, Indonesia (UTC+7) · Open to full-time roles, remote or with relocation to Australia, the US or Europe, and to building products with partners.  
🌐 Portfolio and case studies: [nopecode96.github.io](https://nopecode96.github.io)

---

### How I build: AI in the loop, deterministic core

AI speeds up my work, but I decide where it runs in production. Wherever a model sits in a user's path:

- **Output is validated.** LLM results must pass a schema before anything is saved or shown.
- **Failure has a fallback.** If the model fails or times out, the system falls back to another model, an API or rule-based answers.
- **Money and trust stay with humans.** Payment and payout questions are handed to a person, not answered by a model.
- **The core stays deterministic.** Payments, permissions, tenancy and documents run on plain, tested code.

---

### Systems in production

Most application repositories are private (client and commercial work). Full architectures and case studies live at [nopecode96.github.io](https://nopecode96.github.io).

| System | What it is | AI | Stack |
| --- | --- | --- | --- |
| **[Locallytrip](https://locallytrip.com)** | Travel marketplace and community | Itinerary builder + translation | Next.js 16, React 19, Prisma, PostgreSQL, Gemini, Docker |
| **[etalase.online](https://etalase.online)** | Link-in-bio storefront for creators and small shops | Support agent with human handoff | Next.js 14, Auth.js, Prisma, PostgreSQL, n8n, Python, Gemini, Docker |
| **[AsistenCuan](https://asistencuan.shop)** | WhatsApp assistant for affiliate sellers | Daily content engine | WhatsApp bot, generative AI, PostgreSQL, admin dashboard |
| **[SistemForwarding](https://sistemforwarding.com)** | Multi-tenant ERP for freight forwarders | None, by design | Next.js 16, React 19, Prisma, PostgreSQL 16, Docker, Nginx |
| **[AK-PJUTS](https://akpjuts.id)** | National contractor platform, four portals in one codebase (client project) | None, by design | Next.js 14, TypeScript, Prisma, PostgreSQL, Flutter, Docker, Nginx |

---

### Open-source packages (npm)

Zero-dependency, production-tested TypeScript libraries extracted from the systems above—published in [`nopecode-kits`](https://github.com/nopecode96/nopecode-kits) and on [npm](https://www.npmjs.com/~nopecode96):

| Package | What it solves | Install |
| --- | --- | --- |
| **[`resilient-llm-guard`](https://www.npmjs.com/package/resilient-llm-guard)** | Sequential multi-model fallback chains, per-provider timeouts, retries with jitter, and strict JSON schema validation | `npm i resilient-llm-guard` |
| **[`llm-quota-guard`](https://www.npmjs.com/package/llm-quota-guard)** | Sliding-window token, cost, and request quota enforcement with post-call usage reconciliation | `npm i llm-quota-guard` |
| **[`webhook-idempotency`](https://www.npmjs.com/package/webhook-idempotency)** | Timing-safe HMAC-SHA256 verification, replay protection, and idempotency key guards against double charges | `npm i webhook-idempotency` |
| **[`tenant-rbac`](https://www.npmjs.com/package/tenant-rbac)** | Type-safe multi-tenant role and permission evaluator with cross-tenant isolation and conditional rules | `npm i tenant-rbac` |
| **[`geo-bounds-query`](https://www.npmjs.com/package/geo-bounds-query)** | Bounding-box pre-filtering and Haversine radius sorting for sub-100ms nearby search without PostGIS | `npm i geo-bounds-query` |
| **[`whatsapp-flow-router`](https://www.npmjs.com/package/whatsapp-flow-router)** | Type-safe conversational state machine with session TTLs and deterministic human-handoff rules | `npm i whatsapp-flow-router` |

---

### Stack

- **Languages:** TypeScript, JavaScript, Python, Dart, SQL
- **Frontend:** Next.js (App Router), React, Tailwind CSS, Flutter, PWA
- **Backend:** Node.js, Express, Prisma, PostgreSQL, Zod, Auth.js
- **AI & automation:** Gemini API, structured JSON output, model fallback chains, quota tracking, n8n, WhatsApp & Telegram bots
- **Infrastructure:** Docker, Nginx, Ubuntu VPS, GitHub Actions, Playwright E2E
- **Integrations:** QRIS, PayPal, Mailjet, Google Maps, Firebase Cloud Messaging

---

### Before 2026

- **IT Specialist & Team Lead, Velhive** (Singapore, remote, 2024–2026): led 25 developers; built SEO, AEO and GEO plugins.
- **Head of Product & Tech, MyRobin.ID** (2021–2024): HR-tech platform acquired by BetterPlace; led 20+ people.
- **Head of Tech, US DOJ ICITAP Indonesia** (2018–2021): crime-reporting system for the national police's women and children protection units.

📫 [LinkedIn](https://www.linkedin.com/in/nlavanda/) · [YouTube](https://www.youtube.com/@NopeCode) · [Portfolio](https://nopecode96.github.io) · [npm](https://www.npmjs.com/~nopecode96)
