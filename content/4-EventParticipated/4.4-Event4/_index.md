---
title: "Event 4"
date: 2026-11-30
weight: 4
chapter: false
pre: " <b> 4.4. </b> "
---

# Event 4: AWS Student Community Day Vietnam 2026

- **Date:** Saturday, November 21, 2026 (09:00 AM – 12:00 PM)
- **Location:** Ho Chi Minh City (AWS Student Community Day Vietnam 2026)
- **Role:** Intern / Builder attendee
- **Organized by:** 4 pioneering AWS Student Builder Groups (HCMUTE, SGU, HUFLIT, PTIT) under the guidance of AWS & First Cloud AI Journey (FCJ)

---

## 1. Event Overview & Speakers

### 1.1. Event Overview & Objectives
**AWS Student Community Day Vietnam 2026** marked a historic milestone as the inaugural student-led AWS Community Day in Vietnam, celebrating the one-year anniversary of the **AWS Student Builder Groups** community. The event was co-organized by four pioneering university chapters in Ho Chi Minh City:
- **Ho Chi Minh City University of Technology and Education (HCMUTE)**
- **Saigon University (SGU)**
- **Ho Chi Minh City University of Foreign Languages – Information Technology (HUFLIT)**
- **Posts and Telecommunications Institute of Technology (PTIT)**

Guided by **AWS**, the **First Cloud AI Journey (FCJ)** program, and industry speakers, the event offered candid insights into the tech job market, deep-dive technical sessions on **Cloud Security & Networking**, real-world **AI Agent** troubleshooting workflows, and inspiring growth stories shared directly by student builders.

### 1.2. Speakers & Community Representatives
- **Technical Speakers:**
  1. **Anh Nguyễn Gia Hưng** — Representative, *AWS / First Cloud AI Journey (FCJ)*
  2. **Anh Khang** — *AWS Community Builder*
- **Representatives from 4 AWS Student Builder Groups:**
  3. **Thái Duy & Hoàng Phúc** — *HCMUTE Chapter*
  4. **Gia Hào & Cẩm Đào** — *SGU Chapter*
  5. **Hữu Nghị & Trung Kiên** — *HUFLIT Chapter*
  6. **Công Lý & Ngọc Nhi** — *PTIT Chapter*

---

## 2. Core Technical Insights & Perspectives

### 2.1. Labor Market Reality & The "Build Real Products" Mindset — Anh Nguyễn Gia Hưng
- **Intense IT Market Competition:** Tens of thousands of IT students graduate annually while enterprises tighten hiring bars (with hundreds of applicants competing for a handful of openings).
- **Degrees Are Only a Baseline:** Passing exams, achieving high GPAs, or holding a bachelor's degree is now merely a baseline requirement rather than a competitive differentiator.
- **Early Hands-On Execution:** To stand out among top candidates, students must cultivate practical problem-solving skills early and build end-to-end working products instead of relying solely on theoretical study.

### 2.2. Cloud Security & Network Architecture in the AI Era — Anh Khang (AWS Community Builder)
- **Root Causes of Cloud Security Breaches:** Most vulnerabilities stem from human misconfigurations (such as exposing SSH port 22 to `0.0.0.0/0` or leaving databases publicly accessible) and granting unchecked permissions to AI agents. In enterprises managing hundreds or thousands of AWS accounts/VPCs, poorly segmented connections between Dev/Lab and Production environments create severe lateral movement and privilege escalation risks.
- **Defense in Depth Architecture:**

| Defense Layer | Core AWS Solutions & Controls |
|---|---|
| **Edge Layer** | Protect external entry points using **Amazon CloudFront, ALB, AWS WAF, and AWS Shield** |
| **Network Layer (VPC)** | Plan clear network segmentation (by project, Business Unit, Prod/Non-prod) without CIDR overlaps; master **VPC Peering, Transit Gateway, AWS PrivateLink, Direct Connect, and Site-to-Site VPN** |
| **Subnet & Compute Layer** | Combine stateful **Security Groups** at the resource level (EC2, ECS, EKS, Lambda) with stateless **Network ACLs** at the subnet boundary and **Network Policies** inside Kubernetes clusters |
| **DNS & Advanced Inspection** | Deploy **Route 53 Resolver DNS Firewall** and **AWS Network Firewall** to filter malicious domain traffic |

- **Automation & Observability:** Enable comprehensive Logging/Monitoring to detect anomalous activity and standardize infrastructure using **Infrastructure as Code (IaC)** (Terraform, CDK, CloudFormation) paired with **GitOps/CI-CD** to eliminate manual *click-ops*, ensuring auditability and minimizing human error.
- **Adapting to the AI Wave:** As AI writes IaC and builds POCs faster than humans—shrinking traditional Fresher/Junior openings—a young engineer's true edge lies in mastering core fundamentals (to validate AI-generated outputs) and leveraging AI as a productivity multiplier.

### 2.3. Lessons & Spirit from the 4 AWS Student Builder Groups

1. **HCMUTE (Thái Duy & Hoàng Phúc) — Learn & Build Model and the "Stepping Stones" Mindset:**
   - Structured development tracks across five career pathways: **Cybersecurity, Software, DevOps, AI, and Data**.
   - Avoid overwhelming 20-to-30-year master plans in favor of focusing on the immediate *"stepping stones beneath your feet,"* aligning passion with capability and market demand; distinguish between understanding a concept personally and explaining it clearly to others while leveraging community **referrals**.
2. **SGU (Gia Hào & Cẩm Đào) — AI Agents for Root Cause Analysis & Scientific Rigor:**
   - Applied **CloudThinker AI Agent** to automate infrastructure **Root Cause Analysis (RCA)** and resolve real Kubernetes operational incidents (such as `OOMKilled` and service deployment failures).
   - Practiced disciplined evidence validation when working with AI: tagging claims by confidence level (**VERIFIED, INFERRED, ASSUMED, BLOCKED**), verifying every link in the causal chain, and separating correlation from causation.
3. **HUFLIT (Hữu Nghị & Trung Kiên) — Bias for Action & Shared Power:**
   - Championed **Bias for Action** (starting immediately without hesitation) and **Shared Power** (growing together through open knowledge sharing).
   - Shared crucial internship lessons: handling security incidents professionally (such as immediately notifying mentors/leads and **rotating keys** if a `.env` file is accidentally pushed to a company repo) and stepping out of one's comfort zone (*"speaking up so people remember who you are"*).
4. **PTIT (Công Lý & Ngọc Nhi) — Learn – Build – Connect & Structured Debugging:**
   - Applied a **Before – During – After** event learning loop: preparing questions beforehand, taking active structured notes, and following a 3-step self-debugging workflow (**request flow ➔ IAM permissions ➔ system logs**) when encountering lab errors like `Access Denied` before escalating to mentors.

---

## 3. Self-Reflection & Key Takeaways

1. **Shifting Learning Mindset:** Transitioning from *"studying to pass exams"* to *"learning to solve real-world problems"* and ship functional products.
2. **Fundamentals as an AI Filter:** The more capable AI tools become, the more critical core foundations (Networking, Linux, Security, AWS architecture) are for validating outputs and governing production risk.
3. **Disciplined Troubleshooting & Proactivity:** Cultivating systematic debugging habits, responding transparently and swiftly to security incidents (e.g., key rotation), and actively sharing knowledge to build a strong professional network.

---

## 4. Personal Action Plan

1. **Strengthen Core Technical Foundations:** Review and master Networking, Linux, Security, and core AWS architecture (**VPC, IAM, Security Groups, NACLs**) before chasing complex abstractions.
2. **Pair Hands-On Labs with Automation:** Move beyond following tutorials and deleting resources—analyze security risks, inspect logs/errors, and progressively codify labs using **IaC (Terraform/CDK)**.
3. **Use AI Intelligently with Verification:** Leverage AI to accelerate learning and project delivery while verifying every output through critical thinking, evidence tagging, and foundational knowledge.
4. **Contribute Actively to the Community:** Participate regularly in meetups and workshops, practice presenting and writing technical recaps/blogs, and build meaningful connections with mentors and fellow builders.

---

## 5. Event Experience & Conclusion

{{< rawhtml >}}
<div class="qa-card">
  <div class="qa-header">
    Reflection on AWS Student Community Day Vietnam 2026
  </div>
  <div class="qa-answer">
    Attending <strong>AWS Student Community Day Vietnam 2026</strong> equipped me with practical insights into cloud infrastructure security and AI-assisted incident investigation while inspiring me through the growth journeys of the four student communities—<strong>HCMUTE, SGU, HUFLIT, and PTIT</strong>. This milestone reinforced my commitment to the <em>Learn – Build – Connect</em> spirit as I advance my career in Cloud and AI engineering.
  </div>
</div>
{{< /rawhtml >}}

## 6. Event Photos

<div class="event-photo-grid">

![Selfie at AWS Student Community Day Vietnam 2026](/images/4-EventParticipated/4.4-Event4/attendance-selfie.jpg)

![Speaker presenting layered system security](/images/4-EventParticipated/4.4-Event4/attendance-layered-security.jpg)

![Speaker presenting From Ideas to Experience](/images/4-EventParticipated/4.4-Event4/attendance-ideas-to-experience.jpg)

</div>
