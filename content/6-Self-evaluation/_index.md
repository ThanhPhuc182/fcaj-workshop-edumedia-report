---
title: "Self-Evaluation"
date: 2026-11-30
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

### Internship Overview

| Field | Details |
| :--- | :--- |
| **Intern Name** | `[Nguyen Thanh Phuc]` (`[23521211]` — `[University of Information Technology (UIT)]`) |
| **Host Organization** | Amazon Web Services Vietnam Co., Ltd. |
| **Program** | First Cloud AI Journey (FCAJ) |
| **Internship Period** | August 26, 2026 – November 30, 2026 |
| **Capstone Project** | **EduMedia AI** — Smart Lecture Storage & Semantic Search Platform on AWS |
| **Submission Date** | November 30, 2026 |
| **Mentor** | `[Lữ Hoàn Thiện]` — `[Program Manager]` |

---

## 1. Comprehensive Self-Assessment (12 Criteria)

Over the internship period from **August 26, 2026** to **November 30, 2026** at **Amazon Web Services Vietnam Co., Ltd.**, I transitioned from academic software concepts to building a production-grade, event-driven cloud system. Adopting an **IaC-first, bottom-up engineering workflow**, I architected, tested, and deployed **EduMedia AI** end-to-end across AWS Serverless, NoSQL, and Generative AI services.

Below is an objective evaluation of my performance across the 12 program criteria:

| No. | Criterion | Concrete Evidence & Self-Reflection | Good | Fair | Average |
| :---: | :--- | :--- | :---: | :---: | :---: |
| 1 | **Professional knowledge & skills** | Built a complete serverless stack using AWS SAM (`infra/template.yaml`), S3 (SSE-S3 & Presigned URLs), SQS + DLQ, Lambda, EventBridge, Rekognition, Transcribe (`vi-VN`), DynamoDB (GSI + Streams), Bedrock (Nova & Titan V2), CloudFront, and CloudWatch. | ✅ | ☐ | ☐ |
| 2 | **Ability to learn** | Quickly mastered asynchronous event-driven patterns, DynamoDB single-table modeling, Vietnamese NLP query planning with Amazon Nova, and offline AWS mocking with Moto. | ✅ | ☐ | ☐ |
| 3 | **Proactiveness** | Independently engineered a 143-test Pytest suite (>80% coverage) running offline via Moto, built one-command deployment (`scripts/deploy_stack.py`) and teardown (`scripts/cleanup.sh`) scripts, and implemented batch failure reporting. | ✅ | ☐ | ☐ |
| 4 | **Sense of responsibility** | Maintained consistent daily engineering logs across all 12 intensive weeks (26/08 – 17/11) and delivered the working backend, React 18 SPA, automated tests, and final documentation on schedule. | ✅ | ☐ | ☐ |
| 5 | **Discipline** | Strictly followed FCAJ internship guidelines, Git branching/commit conventions, IAM least-privilege policies, and cloud budget hygiene throughout the program. | ✅ | ☐ | ☐ |
| 6 | **Progressive mindset** | Iteratively refined system reliability based on mentor feedback—adding SQS partial batch failure handling, DynamoDB Stream event filters, and CloudWatch operational alarms. | ✅ | ☐ | ☐ |
| 7 | **Communication** | Documented system architecture, API contracts (Swagger `/docs`), and bilingual worklogs clearly; still working on making live technical demos more concise under strict time limits. | ☐ | ✅ | ☐ |
| 8 | **Teamwork** | Actively participated in FCAJ peer discussions, shared troubleshooting insights on AWS SAM packaging and Bedrock permissions, and incorporated review suggestions constructively. | ✅ | ☐ | ☐ |
| 9 | **Professional conduct** | Demonstrated punctuality, respect, and accountability in all interactions with mentors, program coordinators, and fellow interns. | ✅ | ☐ | ☐ |
| 10 | **Problem-solving skills** | Resolved Lambda timeout risks on long audio files via EventBridge callbacks, prevented infinite recursion in DynamoDB Streams chunking via event filtering, and combined vector + lexical scoring for Vietnamese search accuracy. | ✅ | ☐ | ☐ |
| 11 | **Contribution to project** | Delivered all core modules (`apps/`, `pipeline/`, `gallery_web/`, `infra/`, `scripts/`, `tests/`), achieving sub-10ms GSI lookups, automated lecture chunking, and zero-cost-leak cloud cleanup. | ✅ | ☐ | ☐ |
| 12 | **Overall** | Successfully fulfilled all technical, operational, and reporting milestones of the FCAJ internship with a verified end-to-end cloud application. | ✅ | ☐ | ☐ |

---

## 2. Key Engineering Challenges & How They Were Solved

1. **Decoupling Long-Running Media Processing Without Lambda Timeouts:**
   * *Challenge:* University lecture recordings (MP3/MP4) take several minutes to transcribe in Vietnamese (`vi-VN`), making synchronous processing inside Lambda impossible.
   * *Resolution:* Designed an event-driven state pipeline (`S3 ObjectCreated` → `SQS agentsys-ingest-queue` → `StartTranscriptionJob`) paired with an **Amazon EventBridge** rule catching `COMPLETED` state changes to parse timestamped transcripts asynchronously, backed by `ReportBatchItemFailures` and a Dead-Letter Queue (DLQ).

2. **Preventing Infinite Trigger Loops in DynamoDB Streams Aggregation:**
   * *Challenge:* The stream aggregator (`pipeline/`) listens to DynamoDB Streams to summarize long lectures into topic chunks and writes those new chunk items back into the same DynamoDB table—risking recursive Lambda invocations.
   * *Resolution:* Applied Lambda Event Source Mapping filter criteria to trigger the aggregator exclusively on raw parent media records (`INSERT`/`MODIFY`) while ignoring generated chunk records.

3. **Balancing Vietnamese Semantic Recall with Low Query Latency:**
   * *Challenge:* Pure vector search can miss exact Vietnamese academic terms (e.g., *"công thức đạo hàm"*), while scanning all items is slow and costly.
   * *Resolution:* Built a two-stage **Hybrid Search** pipeline (`apps/agent/` + `apps/search/`): **Amazon Nova** extracts structured subject filters to narrow candidates via DynamoDB's `category-index` GSI (<10ms), followed by weighted scoring combining **256-d Titan Embeddings V2** cosine similarity with Vietnamese keyword overlap.

4. **Handling Noisy Whiteboard OCR & Vietnamese Diacritics Normalization:**
   * *Challenge:* Classroom whiteboard photos often contain background noise, skewed angles, and fragmented text lines that degrade semantic embedding quality.
   * *Resolution:* Filtered low-confidence bounding boxes from Rekognition `DetectText`, reconstructed spatial text blocks enriched with `DetectLabels` and rule-based taxonomy (`apps/classify/`), and normalized UTF-8 Vietnamese diacritics prior to generating 256-d vectors.

5. **Securing Large Media Uploads Beyond API Gateway Payload Limits:**
   * *Challenge:* Routing raw lecture videos and high-resolution images directly through FastAPI on AWS Lambda hits API Gateway payload limits and spikes compute memory.
   * *Resolution:* Implemented time-limited **S3 Presigned PUT/GET URLs** (`apps/aws/`) with strict MIME-type/size validation and rate-limiting middleware (`apps/api/`), enforcing SSE-S3 encryption at rest and **CloudFront Origin Access Control (OAC)** for private content delivery.

6. **Offline Verification of Multi-Service AI & Streaming Workflows:**
   * *Challenge:* Running frequent integration tests against live AWS AI services (Bedrock, Rekognition, Transcribe) slows down local iteration and incurs unnecessary cloud charges.
   * *Resolution:* Engineered a **143-test Pytest suite** (`tests/`) combining **Moto** (emulating S3, SQS, and DynamoDB) with deterministic `unittest.mock` fixtures for Bedrock, Rekognition, and Transcribe payloads—achieving >80% code coverage completely offline.

---

## 3. Areas for Improvement

- **Earlier Frontend–Backend Integration:** Developing `gallery_web/` in Week 10 meant API payload adjustments happened late in the cycle; building a minimal UI prototype alongside FastAPI in Week 4 would tighten feedback loops.
- **Distributed Tracing Instrumentation:** While CloudWatch Alarms monitor error rates, DLQ depth, and throttling, adding end-to-end **AWS X-Ray** trace segments across SQS, Bedrock, and DynamoDB calls would accelerate bottleneck diagnosis.
- **Automated Concurrency & Load Stress Testing:** Beyond single-request latency benchmarks (`scripts/`), running formal concurrency load tests (e.g., Locust or k6) earlier would better quantify Lambda cold-start spikes and Bedrock throttling behavior during peak exam-period traffic.
- **Modularizing Infrastructure as Code:** As `infra/template.yaml` grew to define storage, queues, AI workers, APIs, CloudFront, and CloudWatch Alarms in a single file, refactoring into nested SAM/CloudFormation stacks would improve maintainability for multi-developer workflows.
- **Granular Token & Media FinOps Telemetry:** Adding custom CloudWatch metrics to track per-query Bedrock token consumption and Transcribe audio minutes would enable finer-grained unit-cost visibility per active student.
- **Concise Technical Storytelling:** Continue sharpening the ability to summarize complex architectural trade-offs concisely during executive presentations and live demos.

---

## 4. Future Roadmap

- **CI/CD Pipeline Automation:** Integrate **GitHub Actions** with AWS OIDC to automatically run the 143-test Pytest suite (`--cov-fail-under=80`) and trigger `scripts/deploy_stack.py` on every merge to `main`.
- **Canary Releases & Automated Rollbacks:** Configure AWS CodeDeploy canary/linear traffic shifting for Lambda aliases in `infra/template.yaml`, wired directly to CloudWatch Alarms for automatic rollback on error-rate spikes.
- **Multi-User Authentication & Vector Scaling:** Add **Amazon Cognito** user pools for personalized student lecture libraries and evaluate **Amazon OpenSearch Serverless** or **Aurora pgvector (HNSW)** when catalog size grows beyond tens of thousands of lecture chunks.
- **Grounded RAG Study Assistant & Auto-Flashcards:** Extend the Amazon Nova agent (`apps/agent/`) from semantic search into a conversational study companion that answers student questions strictly from retrieved lecture transcripts/slides with timestamp citations and generates revision flashcards.
- **Document Ingestion Expansion (PDF & PPTX):** Upgrade the ingestion worker to parse native PDF textbooks and PowerPoint lecture slides alongside whiteboard captures, audio recordings, and video clips.
- **Mobile PWA with Offline Capture:** Enhance `gallery_web/` into a Progressive Web App (PWA) so students can snap whiteboard photos directly in low-connectivity lecture halls and auto-sync via S3 presigned URLs once back online.