---
title: "Week 5 Worklog"
date: 2026-09-27
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

**27/09/2026 – 04/10/2026**

### Week 5 Objectives:

- Build the decoupled, fault-tolerant ingestion pipeline connecting **Amazon S3 → Amazon SQS → AWS Lambda**.
- Implement batch message processing, partial batch failure reporting, and Dead-Letter Queue (DLQ) handling.

### Tasks Carried Out This Week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Day 1 | - Configure S3 `ObjectCreated` event notifications targeting `agentsys-ingest-queue` <br> - Apply prefix/suffix filters to prevent recursive triggers | 28/09/2026 | 28/09/2026 | [Amazon S3 Event Notifications](https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html) |
| Day 2 | - Implement SQS ingest Lambda handler in `apps/lambda_handlers/` <br> - Parse S3 event payloads (bucket, URL-decoded key, file size, media type routing) | 29/09/2026 | 29/09/2026 | [Using Lambda with Amazon SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html) |
| Day 3 | - Implement `ReportBatchItemFailures` response pattern so failed records retry independently without reprocessing successful items in the batch | 30/09/2026 | 30/09/2026 | [Lambda Partial Batch Responses](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html#services-sqs-batchfailurereporting) |
| Day 4 | - Tune SQS Visibility Timeout (6x Lambda timeout) and `maxReceiveCount` for DLQ redrive <br> - Add structured JSON logging for ingestion traceability | 01/10/2026 | 01/10/2026 | [Amazon SQS Visibility Timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html) |
| Day 5 | - Simulate malformed media uploads and transient errors to verify DLQ routing <br> - Verify idempotency when duplicate S3 events arrive | 02/10/2026 | 02/10/2026 | [AWS Lambda Idempotency](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html) |

### Week 5 Achievements:

- Completed the asynchronous S3 → SQS → Lambda ingestion pipeline with zero data loss under burst uploads.
- Implemented partial batch failure handling and verified automatic DLQ isolation for poison-pill messages.

### References:

- Amazon S3 Event Notifications: <https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html>
- Using AWS Lambda with Amazon SQS: <https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html>