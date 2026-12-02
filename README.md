<div align="center">

# Hi, I'm Adil Nawaz 👋

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Inter&weight=600&size=22&pause=1000&color=3B82F6&center=true&vCenter=true&width=640&lines=Tech+Lead+%40+Refrens;Backend-focused+Full-Stack+Engineer;Payments+%E2%80%A2+Ledgers+%E2%80%A2+Accounting+%E2%80%A2+APIs;Node.js+%7C+TypeScript+%7C+PostgreSQL" alt="Typing SVG" /></a>

<p>
  <a href="https://www.nawazadil.com/"><img src="https://img.shields.io/badge/Portfolio-nawazadil.com-111827?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/adil-nawaz-0a1294152/"><img src="https://img.shields.io/badge/LinkedIn-Adil_Nawaz-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:nawazadil17@outlook.com"><img src="https://img.shields.io/badge/Email-Say_hi-EA4335?style=for-the-badge&logo=maildotru&logoColor=white" alt="Email" /></a>
</p>

</div>

---

### 🧭 About me

- 🏦 **Tech Lead at [Refrens](https://www.refrens.com/)**: I lead a team of 5 engineers building the financial systems behind invoicing, accounting, payments and compliance for businesses.
- 📈 Promoted **Full-Stack Engineer (2021) → Senior Engineer (2023) → Tech Lead (2025)**.
- 🧱 I own architecture and delivery across **17+ repositories**: a double-entry accounting engine, cross-border payments and escrow, a public REST API, GST/ZATCA e-invoicing and a subscription billing service.
- 🎯 What I care about: **correct money movement**, idempotent APIs, transactional integrity and systems that stay fast as data grows.
- 📍 Bangalore, India · 🎓 B.Tech, NIT Puducherry

---

### 🛠️ Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=ts,js,nodejs,nestjs,express,postgres,mongodb,redis,elasticsearch,prisma&perline=10" alt="Backend" />
  <br/>
  <img src="https://skillicons.dev/icons?i=react,nextjs,tailwind,docker,aws,githubactions,vercel,git,linux,sentry&perline=10" alt="Frontend and DevOps" />
</p>

<p align="center">
  <code>Feathers.js</code> <code>BullMQ</code> <code>Knex.js</code> <code>React Native</code> <code>Expo</code> <code>Zustand</code> <code>TanStack Query</code> <code>Zod</code> <code>Winston</code>
</p>

---

### 🚀 What I've built at Refrens

<details open>
<summary><b>📒 Accounting engine and data integrity</b></summary>
<br/>

- **Saturn**: co-architected and led a **PostgreSQL double-entry accounting engine** (Feathers.js + TypeScript) with multi-currency forex gain/loss, ITC eligibility and item-wise GL account routing.
- **Atomic voucher numbering**: removed race conditions that created duplicate voucher numbers under concurrent writes.
- **Client/vendor merge engine** across MongoDB and PostgreSQL: a resumable operator CLI that repoints references across 13 collections and merges ledgers in a single Postgres transaction. It resolved a production case of **27 duplicates across 52 ledgers**.
- **MongoDB ↔ PostgreSQL consistency**: reverse voucher entries are created automatically on delete, bulk delete and cancellation.
- **Parent-business architecture**: aggregated reports across multi-state GSTIN businesses under one PAN.

</details>

<details open>
<summary><b>💸 Cross-border payments and escrow</b></summary>
<br/>

- Owned the **Tazapay** cross-border payments integration end to end, and later migrated the gateway from **V1 to V3**.
- Built **milestone-based project escrow** that links leads, quotations and invoices to escrow agreements.
- Built **business KYC onboarding** with S3 presigned evidence uploads, and a **payout engine** with auto/manual modes, fee tiers, forex handling and an admin payout console.
- Built **bulk PAN and bank verification** via Cashfree. Wallet balances are now calculated from an **incremental checkpoint** instead of a scan of every transaction.
- Built **automated payment reminders** over email and WhatsApp.

</details>

<details open>
<summary><b>🔌 Public API platform</b></summary>
<br/>

- Designed **public REST APIs (`/api/v1`)** for payment and payout receipts: multi-document settlement, strict field allowlists, per-business isolation and a shared error envelope.
- Added **`Idempotency-Key`** support, so client retries never create duplicate financial records.
- Built **API credential management**: one-time secrets, key rotation and revocation everywhere.

</details>

<details open>
<summary><b>🧾 Tax compliance</b></summary>
<br/>

- **GSTR-2B reconciliation**, end to end: matching algorithm, category tab views, GSTN auth via Vayana and one-click document creation from 2B data.
- **GST e-invoicing (IRN)**: single and bulk generation, export supply types, signed QR codes and data-repair tooling.
- **ZATCA (Saudi Arabia)** e-invoicing: VAT fields, Arabic-safe QR codes and locked editing for compliant invoices.
- **Bank statement reconciliation**: CSV and PDF (OCR) ingestion through BullMQ, balance-chain validation, and 1:1 to N:N bank-to-ledger mapping.

</details>

<details open>
<summary><b>⚡ Performance and reliability</b></summary>
<br/>

- Led **PostgreSQL performance work** across services, auditing and tuning indexes with `EXPLAIN ANALYZE`.
- Rewrote **bulk PDF export** to stream zips into **S3 multipart uploads** with a bounded concurrency pool. Memory now depends on pool size, not batch size.
- Built a **Redis currency-rate cache** with distributed-lock stampede protection, fail-open behaviour and previous-day fallback.
- Reworked **BullMQ queue routing** by job size and priority, so large jobs no longer block small ones.

</details>

<details open>
<summary><b>🔁 Billing and integrations</b></summary>
<br/>

- **Marika**: architected a subscription billing service with a 5-method dynamic pricing engine, proration, renewals, dunning, cancel/sunset flows and entitlement aggregation.
- Set up structured logging (Sentry, Winston), rate limiting and CI/CD for a new Feathers.js 5 service.
- **Digio eSign and DSC** for legally compliant invoice signing: signing lifecycle, webhooks, signed PDF storage, audit trail and credit-based paywall.
- **Shopify app** (Node.js, React, Prisma) with webhook-driven order and subscription sync.

</details>

---

### 🌟 Featured projects

<table>
<tr>
<td width="50%" valign="top">

#### 💰 [FairShare](https://github.com/naw7az/fairshare-api)
A production-grade expense-splitting app, similar to Splitwise.

- Ledger plus derived-state design: immutable expense and settlement events, snapshotted balances, CQRS-style modules
- EQUAL / PERCENTAGE / EXACT splits with **greedy debt simplification**
- Cross-group balances, cursor-paginated feed, push notifications

`NestJS` `TypeScript` `PostgreSQL` `BullMQ` `Expo` `React Native`

[API](https://github.com/naw7az/fairshare-api) · [Mobile](https://github.com/naw7az/fairshare-mobile)

</td>
<td width="50%" valign="top">

#### 🔎 [Elastic UI](https://elasticui-client.vercel.app/)
A full-stack Elasticsearch GUI client, inspired by MongoDB Compass.

- Dual-mode query editor: no-code **Easy mode** built from live index mappings, plus raw JSON **Pro mode** with history
- Multi-connection management through a Next.js proxy, so credentials never reach the browser

`Next.js 16` `TypeScript` `shadcn/ui` `TanStack Query` `CodeMirror 6`

[Live demo](https://elasticui-client.vercel.app/) · [Client](https://github.com/naw7az/elasticui-client)

</td>
</tr>
</table>

---

### 📊 GitHub stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=naw7az&show_icons=true&hide_border=true&theme=transparent&count_private=true" alt="GitHub stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=naw7az&layout=compact&hide_border=true&theme=transparent" alt="Top languages" />
</p>

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=naw7az&hide_border=true&theme=transparent" alt="GitHub streak" />
</p>

<div align="center">
<sub>Currently thinking about: ledgers, idempotency and why money should never be eventually consistent.</sub>
</div>
