# Hi, I'm Rubén Rangel 👋

*[Leer en español](README.es.md)*

**Senior full-stack engineer in Medellín, Colombia: Laravel, Node.js and applied AI.**
I've been putting software into production for over 20 years, and today I work with AI agents every day. Experience is what lets me use them well: I know what to measure, what to verify and what not to delegate.

📍 Open to senior full-stack or backend roles: remote, hybrid or on-site in Medellín or Argentina.

🌐 [rubenrangel.org](https://rubenrangel.org/en) · ✍️ [Blog](https://rubenrangel.org/en/blog) · 💼 [LinkedIn](https://www.linkedin.com/in/rubenerangelg/) · 📧 rubenrang@gmail.com

---

## 🔨 Projects

- **[ai-agent-demo](https://github.com/rubenerangel/ai-agent-demo)**: an agent that resolves e-commerce refund claims on simulated data. The model decides which tools to call and in what order, and the browser replays every step. Laravel and the Anthropic Messages API. [Try it live](https://rubenrangel.org/en/agent-demo).
- **[home-showings](https://github.com/rubenerangel/home-showings)**: booking for home visits, built so that no slot is ever booked twice. Ordered locks in one transaction, PostgreSQL exclusion constraints as the last line of defense, and concurrency tests with real processes. Laravel 13, Vue 3, TypeScript, PostgreSQL.
- **[arrow-fin](https://github.com/rubenerangel/arrow-fin)**: a technical challenge. Daily snapshot of positions, P&L and risk for futures traders, live over WebSocket, with tenant isolation enforced in the data layer. NestJS, Prisma, PostgreSQL.
- **[pyme-contable](https://github.com/rubenerangel/pyme-contable)** *(in progress)*: accounting for construction SMBs in Colombia. So far it has the multi-company foundation: row-level security, an audit log, and journal entries that PostgreSQL itself forces to balance. Laravel 13, PostgreSQL.
- **[LeadBrief](https://github.com/rubenerangel/leadbrief)** *(in progress)*: contact briefs for sales reps where every claim must cite its source note. So far it has the domain model, reproducible synthetic data, and [requirements with a measured latency baseline](https://github.com/rubenerangel/leadbrief/blob/main/docs/NFR.md); retrieval and evals come next. Laravel, pgvector, local models on Ollama.

**Infrastructure labs:** [tf-exp](https://github.com/rubenerangel/tf-exp) (Terraform with a plan on every PR, keyless AWS auth through OIDC and manual approval for prod), [ecr-lab](https://github.com/rubenerangel/ecr-lab) (images to AWS ECR from GitHub Actions) and [go-docker-vercel](https://github.com/rubenerangel/go-docker-vercel) (a Go image [cut from 354 MB to 16 MB](https://rubenrangel.org/en/blog/from-354-mb-to-16-mb-docker-under-the-hood-multi-stage-and-vercel-deploy)).

## 🤖 How I work with AI

On my personal projects I build with Claude Code on my own harness. **An instruction guides the agent; what stops it is code**: hooks that protect approved tests, a guard that limits what each agent can touch, CI that blocks the merge, and an independent read-only review.

- **I measure before I change.** After a 24-run experiment I moved from six agents to a hybrid workflow: 57% fewer output tokens and 44% less active time than my previous one (medians on the two tasks where I tested it). It gave up some quality, and I wrote that down too. [Read the experiment](https://rubenrangel.org/en/blog/one-agent-or-six-my-ai-flow-was-slow-and-expensive-so-i-measured-it).
- **I run Claude on my own site**: a chat assistant, the agent demo and form moderation, with rate limits and a daily budget, plus LinkedIn drafts that I approve one by one.
- **[Venezuela Aid Directory](https://rubenrangel.org/en/ayudavenezuela)**: built and deployed alone in 24 hours after the June 2026 earthquake. Claude Haiku moderates the help form, and if it fails, nothing is published.

## ✍️ Recent posts

- [I put Cloudflare Access in front of my admin. A URL with %2F walked right past it.](https://rubenrangel.org/en/blog/i-put-cloudflare-access-in-front-of-my-admin-a-url-with-2f-walked-right-past-it)
- [Five caches, one deploy: Laravel in containers](https://rubenrangel.org/en/blog/five-caches-one-deploy-laravel-in-containers)
- [Stripe puts its AI agents in boxes. I did the same with my accounting system.](https://rubenrangel.org/en/blog/stripe-puts-its-ai-agents-in-boxes-i-did-the-same-with-my-accounting-system)

## 💼 Selected work

| Company | What I did | Stack |
|---|---|---|
| **Ansira** (2024 to 2026) | Contributor on the Contact Management team of a marketing SaaS with 100+ brands and 1M+ contacts. Led the refactor of the connection layer for 3 clients into a single Factory, and implemented the fix for a Kafka incident after a 3M-contact load. | PHP, Laravel, Vue.js, Java, Kafka, BigQuery |
| **SproutLoud** (2022 to 2024, acquired by Ansira) | Led the replacement of a 1,200-line coupled class with Strangler Fig: one month, no production incidents. Implemented a web forms microservice. | PHP, Laravel, Vue.js, PostgreSQL, Datadog |
| **Imaginamos** (2022) | Backend of a school admissions platform: 4 microservices on Kubernetes. | NestJS, TypeScript, PostgreSQL, Redis, AWS (EKS, ECR, S3, SES) |
| **Tres Astronautas** (2021 to 2022) | API for a property management platform: Wompi payments end to end, with tokenized cards and automatic membership renewals. | NestJS, TypeScript, MongoDB Atlas, Docker, AWS |
| **Tecnova** (2021 to 2022) | Validation of the files that feed the fuel price system of Chile's National Energy Commission. | PHP, Laravel, MySQL |

## 🧰 Stack

- **Backend:** PHP · Laravel · Node.js · NestJS · TypeScript · Java (Spring Boot)
- **Frontend:** Vue.js · Angular
- **AI:** Claude Code · Anthropic API · tool calling · agent harness and evals
- **Data and events:** PostgreSQL · MySQL · MongoDB · DynamoDB · Redis · BigQuery · Kafka
- **Cloud and DevOps:** AWS · Google Cloud · Docker · Kubernetes · Terraform · GitHub Actions · Datadog
- **Practices:** TDD · hexagonal architecture · dependency injection · CI/CD
