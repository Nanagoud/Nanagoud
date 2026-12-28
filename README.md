<p><img src="assets/header.svg" width="100%" alt="Nanagoud H Thabbannavar, backend engineer in Bengaluru. One production GraphQL query went from 20 seconds to about 4."></p>

I'm a backend engineer with 4 years of experience on multi-tenant B2B SaaS. Most of my work is performance, data integrity and permissions: finding the cause in production, fixing it, then repairing the data it touched. I'm currently at **Delightree**, and was previously at **Numocity Technologies**.

<a href="mailto:nanagoud007@gmail.com"><img src="assets/email.svg" height="38" alt="Email me"></a>&nbsp;
<a href="https://linkedin.com/in/nanagoud-thabbannavar"><img src="assets/linkedin.svg" height="38" alt="LinkedIn"></a>

## What I build

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/map-dark.svg">
  <img src="assets/map-light.svg" width="100%" alt="Three tenants pass through sign-in and permissions on separate lines, then each is routed to its own database. Slow work goes through BullMQ and Kafka. Charger events, over 1M a day, go to TimescaleDB.">
</picture>

<sub>A composite of systems from both jobs, not one company's architecture.</sub>

## Results

| Result | How |
|:--|:--|
| **A 20-second GraphQL query now takes about 4** | Removed an oversized filter and a forced projection, and slimmed the session load |
| **API responses 60% faster, database load down 50%** | Connection pooling, query tuning, pagination and indexing |
| **Payment latency down 40%, transaction success up to 98%** | Redis session caching, with idempotency keys, retries and circuit breakers around Razorpay and Stripe |
| **Sub-second queries on 1M+ charger events a day** | TimescaleDB hypertables and continuous aggregates |
| **Storage costs down 25%** | One TypeScript SDK for AWS S3, Azure Blob and GCP, replacing duplicated code in 8+ microservices |

## Tools I use

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark.svg">
  <img src="assets/stack-light.svg" width="100%" alt="TypeScript, JavaScript, Node.js, Express, GraphQL, Apollo, MongoDB, PostgreSQL, TimescaleDB, Redis, SQLite, Kafka, Docker, GitHub Actions, GCP Storage, Firebase, Jest, Mocha">
</picture>

Also Bull/BullMQ, SQL Server, AWS S3, Azure Blob and Functions, Mongoose, Dart, Chai, Apollo Studio and Axiom.

## Side projects

- **[Notion clone](https://github.com/Nanagoud/nana-s-clone-youtube)**: a document editor with real-time collaboration, sign-in, and AI summaries and translation. Next.js, TypeScript, Firestore, Liveblocks and Cloudflare Workers.
- **[Tenzies](https://github.com/Nanagoud/Tenzies)**: a dice game in React and Vite.
- **[NeetCode submissions](https://github.com/Nanagoud/neetcode-submissions)**: my algorithm practice.

## Education and awards

B.E. in Computer Science and Engineering, B.N.M. Institute of Technology, 2022 (CGPA 8.5/10). Electric Performer Award 2024 and Rising Star Award 2023, both at Numocity Technologies.
