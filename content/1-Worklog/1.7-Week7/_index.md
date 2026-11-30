---
title: "Week 7 Worklog"
date: 2026-10-13
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

**13/10/2026 – 20/10/2026**

### Week 7 Objectives:

- Integrate **Amazon Bedrock (Titan Text Embeddings V2)** to generate 256-dimensional semantic vectors.
- Implement rule-based taxonomy classification (`apps/classify/`) and persist structured metadata into **Amazon DynamoDB**.

### Tasks Carried Out This Week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Day 1 | - Enable Bedrock model access (`amazon.titan-embed-text-v2:0`) and build Bedrock runtime wrapper in `apps/aws/` <br> - Configure 256-dimension normalized vector output for cost/storage efficiency | 13/10/2026 | 13/10/2026 | [Amazon Titan Text Embeddings V2](https://docs.aws.amazon.com/bedrock/latest/userguide/titan-embedding-models.html) |
| Day 2 | - Build text preprocessing pipeline combining OCR text, Rekognition labels, and Vietnamese transcripts before embedding <br> - Handle token truncation and retry backoff for Bedrock throttling | 14/10/2026 | 14/10/2026 | [Amazon Bedrock Runtime API](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_InvokeModel.html) |
| Day 3 | - Implement taxonomy heuristics and rule-based subject classification in `apps/classify/` (e.g., Calculus, Philosophy, Computer Science, Whiteboard vs. Slide) | 16/10/2026 | 16/10/2026 | [AWS Serverless Best Practices](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html) |
| Day 4 | - Implement DynamoDB repository layer in `apps/aws/` to write metadata, category tags, and 256-d vectors <br> - Verify `category-index` GSI queries return results in under 10ms | 19/10/2026 | 19/10/2026 | [DynamoDB Global Secondary Indexes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html) |
| Day 5 | - Run integration tests verifying full flow: S3 Upload → OCR/Transcript → Titan 256-d Vector → DynamoDB Item | 20/10/2026 | 20/10/2026 | [Boto3 DynamoDB Resource](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/dynamodb.html) |

### Week 7 Achievements:

- Integrated Amazon Titan Text Embeddings V2 generating compact 256-d vectors for Vietnamese and English lecture content.
- Built `apps/classify/` taxonomy engine and persisted enriched metadata into DynamoDB with sub-10ms GSI lookups.

### References:

- Amazon Titan Text Embeddings V2: <https://docs.aws.amazon.com/bedrock/latest/userguide/titan-embedding-models.html>
- Amazon DynamoDB GSI Guide: <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html>