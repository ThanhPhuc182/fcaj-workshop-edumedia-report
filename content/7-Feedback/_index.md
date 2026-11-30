---
title: "Sharing and Feedback"
date: 2026-11-30
weight: 7
chapter: false
pre: " <b> 7. </b> "
---

### Overall Evaluation

Participating in the **First Cloud AI Journey (FCAJ) — AWS Vietnam** internship program from August 26, 2026 to November 30, 2026 has been a defining milestone in my transition from university coursework to real-world cloud engineering. From the very first week, I was impressed by the open environment and genuine "builder" culture across the FCAJ community. The quiet workspace consistently maintained a focused yet comfortable atmosphere—whenever I ran into tricky roadblocks with IAM boundaries, AWS SAM packaging, or Bedrock quotas, fellow interns and coordinators readily shared debugging insights. In addition, the program was very accommodating of student schedules by offering the flexibility to choose in-office days, while providing full access to cloud resources and standard guides from the AWS Study Group so I could build with confidence.

Equally impactful was the guidance from my mentor and the FCAJ admin team, which played a decisive role in my week-over-week growth. Rather than handing out ready-made solutions, my mentor consistently asked thought-provoking questions that pushed me to reason through architectural trade-offs—from asynchronous state handling and DynamoDB access patterns to vector dimensionality and least-privilege security. As a result, I was able to apply my academic foundations directly to **EduMedia AI**, gaining hands-on fluency in **AWS SAM**, event-driven Serverless pipelines (S3, SQS, Lambda, EventBridge, DynamoDB Streams), AWS AI/GenAI services (Rekognition, Transcribe `vi-VN`, Amazon Bedrock Nova and Titan V2), as well as offline test automation with **Pytest and Moto**.

### Additional Questions

Looking back over these three months, the most satisfying moment of my internship was seeing **EduMedia AI** come together as a working system end-to-end: watching a Vietnamese lecture recording upload directly via an S3 presigned URL, flow asynchronously through SQS, Transcribe, and DynamoDB Streams topic summarization, and become searchable down to the exact second on our CloudFront-hosted React app—all backed by 143 passing automated tests.

To help future cohorts ramp up even more smoothly from week one, I think the program could introduce a standardized **FinOps & Sandbox Cost Guardrail Starter Kit**—complete with pre-built AWS Budgets templates and unit-cost estimators for AI services like Bedrock and Transcribe so newcomers can experiment boldly without worrying about accidental spend. If a friend asked whether they should intern at FCAJ, my answer would be an immediate yes; unlike programs that assign trivial busywork, FCAJ empowers students to architect, build, test, and document a complete cloud-native product from scratch.

### Suggestions & Expectations

Going forward, hosting a mid-program **Architecture & Code Clinic** around Week 5 or 6 for peer-reviewing SAM templates and DynamoDB schemas, sharing a community repository of Moto/Pytest mock templates for AWS AI services, and organizing a few casual cross-cohort coffee meetups would further strengthen both engineering quality and team bonding.

After completing this internship, I would love to stay closely involved with the FCAJ ecosystem—whether by advancing into deeper cloud architecture tracks, contributing reference materials to the AWS Study Group, or returning to support upcoming cohorts of interns. Thank you to my mentor, the FCAJ organizing team, and all my fellow interns for a truly meaningful and fulfilling three-month journey.