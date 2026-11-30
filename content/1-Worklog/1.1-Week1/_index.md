---
title: "Week 1 Worklog"
date: 2026-08-26
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

**26/08/2026 – 02/09/2026**

### Week 1 Objectives:

- Complete onboarding with **First Cloud AI Journey (FCAJ) — AWS Vietnam** and align on internship guidelines and reporting standards.
- Master core AWS Serverless, Storage, and Security concepts required for **EduMedia AI**.
- Set up and verify the complete local development toolchain (Python 3.12+, Node.js 20+, AWS CLI, AWS SAM CLI, and Docker).

### Tasks Carried Out This Week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Day 1 | - Complete FCAJ onboarding, connect with mentors and team members <br> - Review internship rules, Git workflow, and daily worklog requirements <br> - Review the problem scope for **EduMedia AI** | 26/08/2026 | 26/08/2026 | [AWS Study Group — Cloud Journey](https://cloudjourney.awsstudygroup.com/) |
| Day 2 | - Study AWS core service groups for Serverless architectures: <br>&emsp; + Compute: AWS Lambda <br>&emsp; + Storage & Database: Amazon S3, Amazon DynamoDB <br>&emsp; + Integration & Monitoring: Amazon SQS, API Gateway, CloudWatch <br> - Review the AWS Shared Responsibility Model | 27/08/2026 | 27/08/2026 | [Overview of Amazon Web Services](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/introduction.html) |
| Day 3 | - Secure AWS account: enable MFA for Root user, create an IAM Admin/Dev user with least-privilege policies <br> - Configure AWS Budgets & CloudWatch Billing Alarms to prevent unexpected costs <br> - Install and configure **AWS CLI v2** (`aws configure`) | 28/08/2026 | 28/08/2026 | [IAM Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) <br> [AWS CLI v2 User Guide](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) |
| Day 4 | - Install local development toolchain for **EduMedia AI**: <br>&emsp; + Python 3.12+ & virtual environment (`venv`) <br>&emsp; + Node.js 20+ & npm <br>&emsp; + Docker Desktop & **AWS SAM CLI** <br> - Initialize Git repository structure (`edumedia-ai/`) and `.env.example` | 31/08/2026 | 31/08/2026 | [AWS SAM CLI Installation](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html) <br> [Docker Documentation](https://docs.docker.com/get-started/) |
| Day 5 | - **Practice:** <br>&emsp; + Verify AWS CLI identity (`aws sts get-caller-identity`) and region settings <br>&emsp; + Run basic S3 CLI operations (create/list/remove test bucket) <br>&emsp; + Test **Boto3** SDK connectivity in Python and verify `sam --version` | 01/09/2026 | 01/09/2026 | [Boto3 Documentation](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html) |

### Week 1 Achievements:

- Completed FCAJ onboarding and established a structured daily worklog and Git workflow.
- Gained a solid understanding of AWS Serverless building blocks (S3, Lambda, DynamoDB, SQS, CloudWatch) and how they map to the **EduMedia AI** platform.
- Secured the AWS environment with MFA, IAM least-privilege credentials, and billing alerts.
- Successfully installed and verified the full local development stack:
  - **AWS CLI v2** configured with Access Key, Secret Key, and default region (`us-east-1`).
  - **Python 3.12+**, **Node.js 20+**, **Docker**, and **AWS SAM CLI** ready for local development and IaC deployment.
- Verified programmatic access to AWS services via both AWS CLI and Python **Boto3**.

### References:

- AWS Study Group — First Cloud AI Journey: <https://cloudjourney.awsstudygroup.com/>
- Overview of Amazon Web Services: <https://docs.aws.amazon.com/whitepapers/latest/aws-overview/introduction.html>
- AWS IAM Best Practices: <https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html>
- AWS CLI v2 User Guide: <https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html>
- AWS SAM CLI Developer Guide: <https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html>
- Boto3 AWS SDK for Python: <https://boto3.amazonaws.com/v1/documentation/api/latest/index.html>