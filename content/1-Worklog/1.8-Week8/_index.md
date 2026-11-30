---
title: "Week 8 Worklog"
date: 2026-10-21
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

**21/10/2026 – 28/10/2026**

### Week 8 Objectives:

- Build the **Stream Aggregation Pipeline** (`pipeline/`) triggered by **DynamoDB Streams**.
- Automatically chunk long lecture transcripts and summarize topic-based sections using **Amazon Bedrock**.

### Tasks Carried Out This Week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Day 1 | - Study DynamoDB Streams event structure (`INSERT`, `MODIFY`) and configure Lambda Event Source Mapping with filter criteria | 21/10/2026 | 21/10/2026 | [DynamoDB Streams and AWS Lambda](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.Lambda.html) |
| Day 2 | - Implement timestamp-aware lecture chunking algorithm in `pipeline/` to split long transcripts into semantic topic windows | 22/10/2026 | 22/10/2026 | [Amazon Bedrock Prompt Engineering](https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-engineering-guidelines.html) |
| Day 3 | - Integrate Bedrock summarization prompts to generate concise Vietnamese topic summaries for each lecture chunk | 26/10/2026 | 26/10/2026 | [Amazon Bedrock Converse API](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html) |
| Day 4 | - Generate 256-d embeddings for each summarized chunk and write chunk records back to DynamoDB (with stream filter guards to prevent infinite loops) | 27/10/2026 | 27/10/2026 | [Lambda Event Filtering for DynamoDB](https://docs.aws.amazon.com/lambda/latest/dg/invocation-eventfiltering.html) |
| Day 5 | - Test stream aggregation on 45-minute sample lecture transcripts and validate chunk timestamps and summary quality | 28/10/2026 | 28/10/2026 | [AWS Lambda Event Source Mappings](https://docs.aws.amazon.com/lambda/latest/dg/invocation-eventsourcemapping.html) |

### Week 8 Achievements:

- Completed the DynamoDB Streams aggregator in `pipeline/` with event filtering to prevent recursive triggers.
- Enabled automatic topic-based chunking and Vietnamese summarization for long lectures, improving search granularity down to exact timestamps.

### References:

- DynamoDB Streams & Lambda: <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.Lambda.html>
- Amazon Bedrock Converse API: <https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html>