---
title: "Week 3 Worklog"
date: 2026-09-11
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

**11/09/2026 – 18/09/2026**

### Week 3 Objectives:

- Provision all cloud resources as Infrastructure as Code (IaC) using **AWS SAM** (`infra/template.yaml`).
- Enforce security defaults (SSE-S3 encryption, IAM least privilege) and configure local development orchestration via Docker.

### Tasks Carried Out This Week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Day 1 | - Initialize `infra/template.yaml` with SAM Globals (Python 3.12 runtime, memory, timeout, environment variables) <br> - Define private Amazon S3 media bucket with SSE-S3 encryption and CORS rules | 11/09/2026 | 11/09/2026 | [AWS SAM Template Anatomy](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-specification-template-anatomy.html) |
| Day 2 | - Declare Amazon SQS (`agentsys-ingest-queue`) and Dead-Letter Queue (DLQ) with redrive policy <br> - Configure DynamoDB table with `category-index` GSI and `NEW_AND_OLD_IMAGES` Stream | 14/09/2026 | 14/09/2026 | [Amazon SQS Dead-Letter Queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html) |
| Day 3 | - Define IAM execution roles and scoped policies for API, Ingest, and Stream Aggregator Lambdas <br> - Declare API Gateway HTTP/REST endpoints and EventBridge rules in SAM | 16/09/2026 | 16/09/2026 | [AWS SAM Policy Templates](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-policy-templates.html) |
| Day 4 | - Configure `docker-compose.yml` for local backend/frontend orchestration <br> - Validate SAM template syntax using `sam validate --lint` | 17/09/2026 | 17/09/2026 | [Docker Compose Overview](https://docs.docker.com/compose/) |
| Day 5 | - Run test build with `sam build -t infra/template.yaml` <br> - Verify dependency packaging in `requirements.txt` for Lambda Python 3.12 compatibility | 18/09/2026 | 18/09/2026 | [AWS SAM CLI `sam build`](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-build.html) |

### Week 3 Achievements:

- Completed `infra/template.yaml` declaring S3, SQS+DLQ, DynamoDB, Lambda, API Gateway, and EventBridge resources.
- Passed `sam validate` and `sam build` cleanly with Python 3.12 runtime packaging.
- Established reproducible local development orchestration with `docker-compose.yml`.

### References:

- AWS SAM Developer Guide: <https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html>
- Amazon S3 Server-Side Encryption: <https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingServerSideEncryption.html>
- Docker Compose Documentation: <https://docs.docker.com/compose/>