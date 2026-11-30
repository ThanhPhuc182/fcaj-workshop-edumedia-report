---
title: "Event 3"
date: 2026-11-28
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Event 3: Taking AI Systems from Prototype to Enterprise Production on Cloud

- **Date:** Saturday, November 14, 2026 (09:00 AM – 12:00 PM)
- **Location:** Ho Chi Minh City (AWS Cloud & Enterprise AI Technical Seminar)
- **Role:** Intern / Builder attendee
- **Organized by:** AWS Cloud & AI Community

---

## 1. Event Overview & Speakers

### 1.1. Event Overview & Objectives
As Artificial Intelligence (AI) and AI Agent systems rapidly evolve, building a working Prototype is merely the starting point. The real challenge for engineers and enterprises lies in deploying those systems into **Production** securely, reliably, scalably, and cost-effectively.

This seminar delivered an end-to-end perspective—from foundational engineering mindsets and large-scale enterprise case studies to deep-dive technical architectures and live demonstrations of deploying production-grade AI Agents on **AWS Cloud**.

### 1.2. Speakers & Host
- **Technical Speakers:** **Anh Phúc Khang**, **Chị Thu Huyền**, **Bạn Lâm Anh**, **Anh Bảo**, **Anh Khương**
- **Event Host:** **MC Hiếu**

---

## 2. Detailed Technical Insights

### 2.1. Core Mindset: Prototype vs. Production AI

| Dimension | Prototype AI ("Cooking at Home") | Production / Enterprise AI ("Operating a Restaurant Chain") |
|---|---|---|
| **Environment & Data** | Academic experiments, clean datasets (e.g., Kaggle), free local iteration | Open 24/7 serving millions of users with continuously shifting real-world data (**Data Drift**) |
| **Success Metrics** | Primarily measured by model **Accuracy** | Business value, **Latency**, operational cost, and **SLA** commitments (e.g., 99.9% uptime allows at most 8.8 hours of downtime/year) |

- **AI Lifecycle & Operations:** An AI feature spans four stages—**Data ➔ Model ➔ Feature ➔ User**—operating across **Training** (periodic model updates) and **Inference** (repeated real-time execution on new inputs, which accounts for the majority of operational cost and latency).
- **4 Mandatory Pillars for Production AI:**
  1. **Security:** Encrypt data *in-transit* and *at-rest* using **AWS KMS**; enforce **Least Privilege** access via **AWS IAM**; mitigate **Prompt Injection** risks with input/output **Guardrails**.
  2. **Scalability:** Automatically adapt to peak and off-peak traffic via **Load Balancers**, **Auto Scaling** (favoring **Horizontal Scaling**), and **Serverless (AWS Lambda)**.
  3. **Reliability:** Ensure resilience through **Health Checks** to filter corrupted data, exponential backoff **Retries**, multi-Region/Availability Zone **Failover**, and comprehensive **Alarms/Monitoring**.
  4. **Cost Efficiency:** Scale down during low traffic, optimize token lengths, apply **Right-sizing**, **Caching**, and **Model Routing** (routing simple tasks to smaller/cheaper models and reserving large models for complex reasoning; avoiding unnecessary Multi-agent overhead).

### 2.2. Practical Lessons from Enterprise Case Studies

According to speaker **Thu Huyền**, enterprise AI adoption revolves around three core problem domains: **(1) Security & Scalability**, **(2) Integration & Context Management**, and **(3) Observe & Evaluate**:

- **Case Study — Cox Automotive:** Operating across 29,000 employees and fragmented subsidiary data, Cox Automotive standardized its environment using **Amazon Bedrock AgentCore** (combining Runtime, Identity, Guardrails, Memory, and Observability) prior to scaling.
  - *Impact:* Promoted **17 out of 57 POCs** to Production; reduced vehicle repair cost estimation at subsidiary Clutch from **8–48 hours down to 3 minutes**; scaled capacity manifold without increasing development overhead and shortened POC-to-Production timelines to just **1 month**.
- **Case Study — Mobileye:** Facing **66% of internal IT tickets** merely asking about data pipeline statuses (consuming heavy engineering hours in log inspection where legacy rule-based systems fell short), Mobileye built a **Hybrid Architecture**: keeping ticketing on-premise while an **Orchestrator Agent** calls **AgentCore Runtime** integrated with **Identity (Secrets Manager)**, an **LLM Gateway**, and **EC2** log collectors (requiring zero open inbound ports).
  - *Impact:* Achieved a **98% success rate** (surpassing the 95% target), automated 66% of tickets, and cut response times from hours to minutes.
- **Observe & Evaluate:** Beyond basic logging, production systems require full tracing of Agent inputs, outputs, state transitions, and tool actions, paired with multi-layered evaluation (deterministic logic/Guardrails checks, **LLM-as-a-judge**, and **Simulation/Red-teaming** for load and adversarial testing).

### 2.3. Deep-Dive Architecture: Strands SDK & Amazon Bedrock AgentCore

A modern Agent system is structured across three distinct layers: **Model (the brain) – Agent Application (business logic) – AgentCore (managed supporting infrastructure)**.

- **Strands Agents SDK & AgentCore Runtime:** **Strands SDK** is an open-source toolkit for building the **Agent Loop** (**Model ↔ Tool**) within application code, while **AgentCore Runtime** provides managed compute with strict **Session Isolation** and automatic scaling. Under the **AWS Shared Responsibility Model**, developers remain responsible for *Business Rules*, *Data & Tools*, and comprehensive *Testing* (covering both happy paths and edge/error cases).
- **4 Additional Core Components of AgentCore:**
  1. **Identity:** Bidirectional authentication covering **Inbound** (authenticating users via JWT/IAM/Cognito ➔ issuing a *Workload Access Token (WAT)* so raw user credentials are never exposed to the Agent) and **Outbound** (combining WAT with tool credentials stored in *Token Vault* to mint *Outbound Tokens*).
  2. **Gateway:** Middleware connecting hundreds of Agents with thousands of Tools/APIs, dynamically discovering and mapping relevant tools while enforcing policy-based **Human-in-the-loop** controls (e.g., auto-approving refunds under $100 while pausing $200 requests for manager approval).
  3. **Memory:** Overcomes Context Window limits by separating **Short-term memory** (session conversation history with flexible TTL) from **Long-term memory** (using an *Extraction Model* to distill insights and vectorize them for *Semantic Search*), partitioned by *Namespace*, encrypted with **AWS KMS**, and supporting Batch APIs to ingest 5–10 years of historical on-premise data.
  4. **Observability:** End-to-end monitoring of traces, latency, token consumption, CPU/RAM metrics, and automated quality **Evaluation**, with real-time alerting when thresholds are breached.

### 2.4. Live Demo & Self-Hosted AWS Cloud Deployment Architecture

Speakers emphasized that enterprises and students do not strictly need AgentCore (which has restrictions on AWS Free Tier accounts) to build production-grade AI Agents, provided the architecture satisfies the four core production pillars:

- **Enterprise AI Assistant Demo (Anh Khương):** Built with **Strands SDK** using an **Orchestrator / Routing** pattern coordinating three specialized agents via the **ReAct Pattern (Reason and Act)**, incorporating **Human-in-the-loop** approvals and **Langfuse** for Observability:
  1. **QA Agent (RAG):** Queries company policies via **Indexing ➔ Vectorize ➔ Querying (Cosine Similarity)** to prevent hallucinations and cite exact document page numbers.
  2. **Ticket Agent:** Diagnoses employee VPN issues, generates standardized IT tickets, and sends Slack notifications.
  3. **Research Agent:** Searches real-time incident updates across the web via the **Tavily API**.
- **Self-Hosted AWS Cloud Architecture (Alternative to AgentCore):**
  - Containerize the application with **Docker ➔ Amazon ECR ➔ Amazon ECS on AWS Fargate** deployed across **2 Availability Zones** (ensuring High Availability and Scalability) behind an **Application Load Balancer (ALB)**.
  - Invoke foundation models via **Amazon Bedrock**, persist session state (*Checkpointer*) in **Amazon DynamoDB**, route external tool calls through a **NAT Gateway** in Private Subnets, secure credentials with **IAM** and **Secrets Manager**, and monitor costs and infrastructure health via **Cost Explorer/Budgets** and **CloudWatch**.
- **Practical Security Solutions (Q&A):** Combining **Bedrock Guardrails** (leveraging built-in Prompt Injection databases and lightweight classifier LLMs) with **Rate Limiting** against spam, alongside **PII Masking** (redacting phone numbers, national IDs, and addresses) and strict per-User-ID Session State isolation.

---

## 3. Key Takeaways & Mindset Shift

1. **Shifting from Prototype to Production Mindset:** Previously, building AI meant finding the best model, crafting prompts, and getting code to run locally. This event underscored that enterprise AI success hinges on systems engineering and **MLOps/Cloud** discipline—protecting customer data, defending against Prompt Injection, handling concurrent load, and controlling token costs.
2. **Choosing the Right Pattern Over Blind Hype:** Understanding architectural patterns (*Sequential, Parallel, Evaluator, Routing*) clarifies when a Multi-agent setup is warranted versus when a simple single-agent flow delivers lower latency and cost.
3. **Owning Self-Managed AWS Infrastructure:** Combining **Strands SDK + Docker + ECS/Fargate + DynamoDB + Langfuse** empowers students and developers to build enterprise-ready systems independently without hitting Free Tier restrictions or high platform costs.

---

## 4. Action Plan

1. **Apply Directly to Academic & Personal Projects:**
   - Adopt **Strands SDK** paired with citation-backed **RAG** pipelines to maximize reliability and minimize hallucinations.
   - Integrate **Langfuse** from day one to track traces, latency, and per-request token expenditure.
   - Strictly avoid hard-coding API keys—manage secrets via **Secrets Manager**/environment variables and implement **PII Masking** whenever handling user data.
2. **Career Development Focus:** Deepen hands-on expertise in **AWS Cloud**, Containerization (**Docker/ECS**), and AI security/observability to bridge the gap from student to production-ready engineer.

---

## 5. Event Experience & Conclusion

{{< rawhtml >}}
<div class="qa-card">
  <div class="qa-header">
    Final Reflection
  </div>
  <div class="qa-answer">
    Attending <strong>Taking AI Systems from Prototype to Enterprise Production on Cloud</strong> bridged modern architectural theory with real-world enterprise deployment practices. Beyond equipping me with practical technical knowledge across <strong>AWS Cloud, Bedrock AgentCore, and Strands SDK</strong>, the event shaped my engineering standards for building reliable, secure, and cost-efficient AI systems in production.
  </div>
</div>
{{< /rawhtml >}}

## 6. Event Photos

<div class="event-photo-grid">

![Selfie in the Event 3 audience](/images/4-EventParticipated/4.3-Event3/attendance-selfie.jpg)

![Audience watching the From Prototype to Production presentation](/images/4-EventParticipated/4.3-Event3/attendance-prototype-to-production.jpg)

![Event feedback slide with a QR code](/images/4-EventParticipated/4.3-Event3/attendance-feedback.jpg)

</div>
