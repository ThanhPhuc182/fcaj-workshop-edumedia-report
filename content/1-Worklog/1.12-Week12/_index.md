---
title: "Week 12 Worklog"
date: 2026-11-22
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

**22/11/2026 – 30/11/2026**

### Week 12 Objectives:

- Automate end-to-end build, deployment (`scripts/deploy_stack.py`), and safe cloud resource teardown (`scripts/cleanup.sh`).
- Run performance benchmarks, verify cost efficiency, and finalize internship documentation.

### Tasks Carried Out This Week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Day 1 | - Implement `scripts/deploy_stack.py` to automate runtime dependency staging, `sam build`, and `sam deploy` <br> - Deploy full stack to `us-east-1` and verify CloudFormation outputs | 23/11/2026 | 23/11/2026 | [AWS SAM CLI `sam deploy`](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-deploy.html) |
| Day 2 | - Run benchmark scripts in `scripts/` measuring API cold-start/warm latency, DynamoDB GSI query speed (<10ms), and hybrid search end-to-end response time | 24/11/2026 | 24/11/2026 | [AWS Lambda Performance Optimization](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html) |
| Day 3 | - Write and test `scripts/cleanup.sh` to empty S3 buckets and tear down CloudFormation stacks (`./scripts/cleanup.sh us-east-1 agentsys`) preventing ongoing AWS charges | 26/11/2026 | 26/11/2026 | [AWS CloudFormation Delete Stack](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cfn-console-delete-stack.html) |
| Day 4 | - Perform full end-to-end demo rehearsal (upload → OCR/Transcribe → Bedrock search → CloudFront UI → cleanup) <br> - Audit IAM policies, CloudWatch logs, and billing dashboard | 27/11/2026 | 27/11/2026 | [AWS Cost Management](https://docs.aws.amazon.com/cost-management/latest/userguide/what-is-costmanagement.html) |
| Day 5 | - Finalize project README, architecture documentation, and FCAJ internship report <br> - Present final **EduMedia AI** deliverable to mentors | 30/11/2026 | 30/11/2026 | [AWS Study Group — Cloud Journey](https://cloudjourney.awsstudygroup.com/) |

### Week 12 Achievements:

- Delivered one-command deployment (`scripts/deploy_stack.py`) and zero-cost-leak teardown (`scripts/cleanup.sh`).
- Verified end-to-end production performance, sub-10ms GSI queries, and accurate Vietnamese semantic search.
- Completed all FCAJ internship deliverables, documentation, and final project review.

### References:

- AWS SAM CLI Reference: <https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-command-reference.html>
- AWS Cost Management User Guide: <https://docs.aws.amazon.com/cost-management/latest/userguide/what-is-costmanagement.html>
- AWS Study Group — First Cloud AI Journey: <https://cloudjourney.awsstudygroup.com/>