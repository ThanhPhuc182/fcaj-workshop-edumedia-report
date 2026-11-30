---
title: "Event 2"
date: 2026-10-10
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Event 2: NextGen Builders — From Infrastructure Foundations to Forward Deployed AI Engineering

- **Date:** Sunday, October 25, 2026 (09:00 AM – 12:00 PM)
- **Location:** Ho Chi Minh City (AWS Student Builder Group Community Event)
- **Role:** Intern / Builder attendee
- **Organized by:** AWS Student Builder Group (formerly AWS Cloud Club, active since June 2025 and officially rebranded on January 14, 2026) in collaboration with industry guests and First Cloud AI Journey (FCJ)

---

## 1. Event Overview & Speakers

### 1.1. Event Overview & Objectives
**NextGen Builders** is an onboarding and technical orientation program organized by the **AWS Student Builder Group** alongside industry engineers and the **First Cloud AI Journey (FCJ)** community. The event aimed to equip participants with practical knowledge spanning from foundational cloud infrastructure and security (**Security, EC2, Terraform**) to enterprise AI solutions (**Forward Deployed Engineer & AI Contact Center**), while fostering sustainable self-learning habits.

### 1.2. Organizers, Speakers & Industry Guests
- **Community Organizers & Speakers:**
  1. **Sơn Nam** — Leader, *AWS Student Builder Group*
  2. **Nguyễn Hồng Phúc** — Core Team, *AWS Student Builder Group*
  3. **Nguyễn Thành Huy** — Member, *HCMUTE Group*
  4. **Thái Duy** — Member, *HCMUTE Group*
- **Industry & Community Guests:**
  5. **Anh Trần Kiệt** — AI Engineer, *Re:AI*
  6. **Anh Khiêm** — DevOps Engineer, *Steel Solution*
  7. **Anh Lực & Bạn Hợp** — Admins, *First Cloud AI Journey (FCJ)*

---

## 2. Detailed Technical Sessions

### 2.1. AWS Student Builder Group Overview & Practical Learning Methodology
- **Community Network:** Currently comprises **9 AWS Student Builder Groups** across Ho Chi Minh City and Hanoi, forming a non-profit network that supports members from university through graduation and into careers at major AWS partners (such as VPBank), where alumni return to mentor the next generation.
- **5 Technical Track Learning Model:** Members are organized into 5 specialized tracks (**Software, DevOps, AI, Security, Data**), breaking down daily study goals from curated learning materials. Every weekend, representatives present what they have learned (including university coursework) and archive recordings on the community YouTube channel to sharpen structured thinking and communication skills.

### 2.2. Session 1: Security Foundation — Speaker: Nguyễn Hồng Phúc
- **The CIA Triad:**
  - **Confidentiality:** Ensuring only authorized parties can read data (via encryption such as AES, RSA) — *Check: Who can read it?*
  - **Integrity:** Ensuring data accuracy without unauthorized modification in transit or at rest (via SHA hashes, digital signatures) — *Check: Has it been altered?*
  - **Availability:** Ensuring systems remain accessible when needed (via backups, DDoS mitigation) — *Check: Is it usable when needed?* (e.g., a banking app that leaks no data but fails to process transfers violates Availability).
- **Authentication vs. Authorization:**
  - **Authentication (HTTP 401):** Answers *"Who are you?"* (passwords, biometrics, OTP).
  - **Authorization (HTTP 403):** Answers *"What are you allowed to do?"*. Missing object-level permission checks lead to **Broken Access Control** (OWASP Top 10 #1), such as changing an order ID in a URL to view another user's cart.
- **Distinguishing 4 Risk Concepts via SQL Injection Demo:** Using the payload `administrator'--` to bypass login authentication: the login page represents the **Threat**, the unvalidated SQL query is the **Vulnerability**, injecting the payload is the **Exploit**, and unauthorized admin account exposure is the **Risk**.
- **Modern Defense Principles:** Minimizing the **Attack Surface** (closing unnecessary ports against Nmap scans), **Defense in Depth** (layered controls across Firewall, Auth, and Encryption), **Least Privilege**, and **Zero Trust** (*"Never trust, always verify"*).
- **Incident Prioritization Case (Q&A):** When facing two simultaneous incidents right before a concert ticket launch (a contractor mistakenly holding Admin rights and web traffic overload), prioritization depends on risk context: revoke excessive privileges first if insider sabotage is plausible; otherwise, restore availability to launch sales and adjust permissions immediately afterward.

### 2.3. Session 2: Getting Started with Amazon EC2 — Speaker: Nguyễn Thành Huy
- **Infrastructure Architecture & Instance Naming Conventions:**
  - Deployed across **Regions** (optimizing latency, compliance, and cost) and **Availability Zones (AZs)** (isolating physical failures in Multi-AZ setups).
  - Decoding instance types (e.g., `c7gn.2xlarge`): `c` (Compute family), `7` (7th generation), `g` (Graviton processor), `n` (network optimized), `2xlarge` (instance size), spanning 6 core instance families tailored to different workloads.
- **Comparison of 4 EC2 Pricing Models:**

| Pricing Model | Key Characteristics & Savings | Ideal Use Cases |
|---|---|---|
| **On-Demand** | Maximum flexibility, pay by second/hour, no commitment, highest unit price | New applications, unpredictable spiky traffic, or mission-critical workloads |
| **Spot Instances** | Leverages spare AWS capacity, **up to 90% discount**, subject to reclamation with a 2-minute warning | Fault-tolerant/interruptible workloads, batch jobs, testing, **CI/CD pipelines** |
| **Savings Plans & Reserved Instances** | 1-to-3-year commitment, saving **66%–75%** over On-Demand | Steady-state, predictable production workloads |

- **EC2 Networking & Security:**
  - **Security Groups (SG):** Virtual *Stateful* firewalls supporting *Allow* rules only, configured in tiers (Web Servers in Public Subnets allow ports 80/443; RDS in Private Subnets allows port 3306 exclusively from the Web Server's SG).
  - **IP Addressing:** Differentiating **Private IP** (internal VPC traffic), **Public IP** (changes upon stop/start), and **Elastic IP** (static public IPv4 — billed by AWS since February 2024).
- **Storage & Recovery Trio (EBS – AMI – Snapshot):**
  - **EBS:** AZ-bound virtual block storage (prefer **gp3** over gp2 for cost-performance; supports AES-256 encryption, Multi-Attach, Elastic Volumes).
  - **AMI:** Pre-packaged OS and application templates (Public, Marketplace, Private, Shared) for consistent instance provisioning.
  - **Snapshot:** Incremental EBS backups stored on Amazon S3, supporting cross-region Disaster Recovery.
- **Enterprise Perspective (Anh Khiêm – DevOps Engineer):** Higher-level services like EKS and Elastic Beanstalk run on EC2 under the hood. In production enterprises, sourcing AMIs via AWS Marketplace consolidates third-party software billing (such as MongoDB) into a single AWS invoice, while pairing **Golden AMIs** with **Auto Scaling Groups** ensures rapid, standardized scaling.

### 2.4. Session 3: Infrastructure as Code with Terraform — Speaker: Thái Duy
- **Limitations of Manual Console Operations (ClickOps):** Error-prone multi-step setups, lack of version control and audit trails, slow scalability, and **Configuration Drift** over time.
- **Declarative Paradigm with HCL:** Engineers declare the desired infrastructure state (*what* to build), while resource ordering (*how* to build), **State Management**, **Dependency Graphs**, and **Parallelism** are handled automatically by the Terraform Engine across multiple cloud providers.
- **4-Step Workflow & HCL Structure:**
  - Standard lifecycle: `terraform init` (download Providers) ➔ `terraform plan` (dry-run comparing manifest, state file, and live cloud) ➔ `terraform apply` (provision resources) ➔ `terraform destroy` (tear down infrastructure).
  - 7 core HCL blocks: `terraform`, `provider`, `resource`, `variable`, `locals`, `data`, `output`.
- **Lessons from Live Demo & Q&A:** While provisioning a full stack (VPC, Internet Gateway, Subnets, Route Tables, Security Groups, EC2, and S3), two real-world failure modes between `plan` and `apply` stood out: (1) Missing IAM User permissions allowing `plan` to pass while `apply` fails; (2) Manual Console edits made between `plan` and `apply` causing State file drift and resource conflicts.

### 2.5. Session 4: Forward Deployed Engineer (FDE) & Real-World AI Products — Speaker: Anh Trần Kiệt (Re:AI)
- **The Rise of the FDE Role:** Originating at Palantir (2007) and popularized by OpenAI and Anthropic, an FDE is a "frontline" AI engineer working directly with enterprise clients to turn AI capabilities into solutions for real commercial problems.
- **5 Competency Pillars of an FDE:**
  1. **Software Engineering** (solid core engineering fundamentals).
  2. **AI Engineering** (LLM, RAG, MCP, Memory, Context Engineering).
  3. **AI Solution Architecture** (reliable deployment and handling edge cases).
  4. **Domain Knowledge** (understanding industry workflows and PII compliance in banking/healthcare).
  5. **Solution Architecture** (advising on end-to-end technical roadmaps).
- **Case Study & Live Demo — Banking AI Contact Center:**
  - **Problem & Impact:** Solved HR bottlenecks in screening thousands of monthly CVs alongside inbound/outbound call center workflows (identity verification for card locking, transaction inquiries). A Proof-of-Concept across **800 calls** achieved a **93%** intent recognition and resolution accuracy.
  - **Technical Architecture:** Cascade pipeline (**Speech-to-Text ➔ LLM via Amazon Bedrock ➔ Text-to-Speech**) integrated with bank-grade AWS security and infrastructure: on-premise or Private Cloud deployment, Multi-AZ High Availability, parallel GPU inference, Private VPC networking, KMS encryption, automated key rotation via Secrets Manager, and threat monitoring with GuardDuty/CloudTrail.
  - **AI Guardrails & Post-Call Pipeline (Q&A):** Mitigated **Prompt Injection** by isolating System Prompts from user input via structured tags, filtering malicious inputs with **Guardrails**, and validating outputs with a secondary LLM before audio synthesis; followed by post-call audio/video archiving, transcription, structured field extraction, and automated candidate scoring.

---

## 3. Key Takeaways

1. **Proactivity Unlocks Opportunities:** Self-study only creates real value when paired with stepping up to share knowledge, ask thoughtful questions, and demonstrate capability to peers and recruiters.
2. **Start from the Root Cause, Not the Hype:** Great engineers do not adopt technology merely because it is trending; they listen to users in business terms, diagnose the root cause, and select the simplest, most cost-effective solution.
3. **Fundamentals and Communication Remain Core:** Every advanced AI system still relies on foundational networking, security (CIA, Least Privilege), compute (EC2), infrastructure automation (Terraform), and human communication.
4. **Confidence in Vietnamese Engineering Talent:** Combining solid university fundamentals with disciplined hands-on practice empowers Vietnamese students and engineers to build globally competitive products.

---

## 4. Action Plan

1. **Participate Actively in Community Study Tracks:** Complete daily micro-learning goals within the club's specialized track and volunteer for weekend presentations to strengthen structured communication.
2. **Practice Hands-On AWS & Terraform Provisioning:** Build a foundational VPC architecture (Public/Private Subnets, EC2, Security Groups) and codify the entire stack in Terraform to master the `init - plan - apply - destroy` workflow.
3. **Build and Share a Practical Proof-of-Concept (PoC):** Identify a real-world problem in study or daily life, design a Cloud + AI/LLM solution, deploy a working PoC on AWS, measure its impact, and share the results with the community or on LinkedIn for feedback.

---

## 5. Event Experience & Conclusion

{{< rawhtml >}}
<div class="qa-card">
  <div class="qa-header">
    Reflection on NextGen Builders
  </div>
  <div class="qa-answer">
    Attending <strong>NextGen Builders</strong> gave me a cohesive end-to-end perspective spanning foundational cloud security and infrastructure (Security, EC2, Terraform) to production enterprise AI applications (AI Contact Center and the Forward Deployed Engineer role). Beyond strengthening my technical foundation, the event inspired a proactive learning mindset and clarified my career roadmap in Cloud and AI engineering.
  </div>
</div>
{{< /rawhtml >}}

## 6. Event Photos

![Selfie at the NextGen Builders event](/images/4-EventParticipated/4.2-Event2/attendance-selfie.jpg)

![Attendees at the NextGen Builders event](/images/4-EventParticipated/4.2-Event2/attendance-workshop-audience.png)

![Talk on the Forward Deployed Engineer role](/images/4-EventParticipated/4.2-Event2/attendance-fde-talk.png)
