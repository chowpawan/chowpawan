![header](https://capsule-render.vercel.app/api?type=waving&color=0:1a1a2e,100:16213e&height=120&section=header&text=Hey,%20I'm%20Pavan!&fontSize=40&fontColor=ffffff&fontAlignY=70)

# Hello, I'm Pavan 👋

```bash
/pavan $ cat about.json
{
  "name": "Pavan Poka",
  "role": "Software Engineer @ Intuit",
  "focus": "Backend, Distributed Systems & AI Tooling",
  "location": "Mountain View, CA",
  "stack": ["Java", "Spring", "Kafka", "Redis", "GraphQL", "Docker", "Kubernetes", "AWS EKS", "Python"],
  "now": "QuickBooks Risk Management (Drools rules for fraud & lending)",
  "before": "QuickBooks Sales & Invoicing (tier-0, primary on-call)"
}
```

---

## 📊 Impact at a Glance

| | |
|---|---|
| ⏱️ **45 → 10 min** | On-call triage with a LangChain agent backed by a 9-tool Splunk MCP server (78% faster) |
| ⚡ **~700 ms → ~2 ms** | Company-info lookup after adding Redis (AWS ElastiCache) caching to a dozen+ slow downstream calls |
| 🔁 **112 → 1** | Contacts API calls per read after caching |
| 🧑‍💻 **250+ engineers** | Across 10 teams using my MCP server to query the sales database from AI coding assistants |
| 🚨 **~10 min** | To isolate the failing call in a US-East P0 that blocked invoice creation for ~50K customers |
| 👀 **380+ PRs** | Reviewed for teammates on QuickBooks |

---

## 🛠️ Tech Stack

### Languages & Frameworks
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white)
![GraphQL](https://img.shields.io/badge/GraphQL-E10098?style=for-the-badge&logo=graphql&logoColor=white)
![Drools](https://img.shields.io/badge/Drools-DRL_%26_BPMN-4A4A4A?style=for-the-badge)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)

### Distributed Systems & Cloud
![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=for-the-badge&logo=apache-kafka&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2CA5E0?style=for-the-badge&logo=docker&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)

### Data & Observability
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-005C84?style=for-the-badge&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)
![Splunk](https://img.shields.io/badge/Splunk-000000?style=for-the-badge&logo=splunk&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)

### AI Tooling
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![MCP](https://img.shields.io/badge/MCP_Servers-000000?style=for-the-badge&logo=modelcontextprotocol&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=claude&logoColor=white)
![Cursor](https://img.shields.io/badge/Cursor-000000?style=for-the-badge&logo=cursor&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)

---

## 🌍 Open Source Contributions

| Project | Contribution | Status |
|---|---|---|
| [**Faust**](https://github.com/faust-streaming/faust) (Kafka stream processing for Python, originally built at Robinhood) | [**Fixed a data-loss bug in offset commits**](https://github.com/faust-streaming/faust/pull/807): with concurrent agents, off-by-one errors in commit and gap tracking let the consumer commit past messages that were still being processed, so they were lost after a crash. Reproduced on a real Kafka broker, including transactional topics, and added regression tests | ✅ Merged |

---

## 🚀 Featured Projects

| Project | Description | Stack |
|---|---|---|
| [**MiniKV**](https://github.com/chowpawan/MiniKV) | LSM-tree key-value store from scratch: write-ahead log, MemTable, SSTables, Bloom filters, and compaction. **9.25M mixed ops/sec on 8 threads** | Java |
| [**Distributed Payment System**](https://github.com/chowpawan/Distributed-Payment-Processing-System) | Four Stripe payment services with Redis idempotency keys to stop duplicate charges, a Saga that recovers after crashes, a reconciliation job, and HMAC-signed webhooks. 27 JUnit tests | Java, Spring Boot, Redis, Stripe |
| [**CentSight**](https://github.com/chowpawan/centsight) | Full-stack finance app: mobile-first React PWA and REST APIs that sync bank and card data via Plaid, with OAuth2 sign-in and encrypted tokens, deployed to AWS via Terraform | Java, Spring Boot, React, PostgreSQL, Plaid |
| [**EventBus**](https://github.com/chowpawan/EventBus) | Kafka event bus with schema validation, per-topic dead letter queues, exponential backoff retries, idempotent producer, and Prometheus lag metrics | Java, Kafka, Spring Boot |
| [**PassKey**](https://github.com/chowpawan/PassKey) | Password vault unlocked with a passkey instead of a master password: full WebAuthn ceremony, AES-GCM-encrypted entries, and HttpOnly session cookies. [Live demo](https://pass-key-self.vercel.app) | FastAPI, React, TS, WebAuthn |
| [**APIGateway**](https://github.com/chowpawan/APIGateWay) | Spring Boot gateway with Token Bucket / Leaky Bucket rate limiting on Redis (atomic Lua), Resilience4j circuit breakers, and JWT auth | Java, Redis, Spring Boot |

---

## 💼 For Recruiters

> I'm a **Software Engineer at Intuit**. On **QuickBooks Sales & Invoicing**, a tier-0 service, I built the Java REST APIs for invoice creation, designed the V3 API orchestration, and **migrated QuickBooks sales APIs out of the monolith** into a standalone service, running old and new side by side and shifting traffic in stages. I built **GraphQL endpoints** for the QuickBooks mobile app and added **Redis caching** that cut a company-info lookup from ~700 ms to ~2 ms.
>
> As **primary on-call**, I isolated the failing call in a US-East P0 that blocked invoice creation for ~50K customers in about 10 minutes, led the traffic cutover, then root-caused and fixed the unbounded cache that was OOM-crashing pods.
>
> I also build **AI tooling**: a LangChain agent with a Splunk MCP server that cut on-call triage from 45 to 10 minutes, and an MCP server used by 250+ engineers.
>
> Now on **QuickBooks Risk Management**, I write and ship Drools rules for fraud, sanctions screening, and lending decisions.

---

## 🎓 Education & Certifications

- **M.S., Computer Science**, Southeast Missouri State University (GPA 3.7/4.0)
- **B.Tech, Computer Science and Engineering**, Acharya Nagarjuna University
- **Claude Certified Architect, Foundations** (Anthropic) · **AWS Certified Cloud Practitioner**

---

## 🤝 Connect with me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/pavankalp)
[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=About.me&logoColor=white)](https://chowpawan.github.io/Portfolio/)
[![Resume](https://img.shields.io/badge/Resume-1a1a2e?style=for-the-badge&logo=readdotcv&logoColor=white)](https://venkata1-resume.tiiny.site)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:pawanpoka3333@gmail.com)

![footer](https://capsule-render.vercel.app/api?type=waving&color=0:16213e,100:1a1a2e&height=80&section=footer)
