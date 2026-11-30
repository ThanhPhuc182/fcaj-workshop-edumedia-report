---
title: "Week 9 Worklog"
date: 2026-10-29
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

**29/10/2026 – 05/11/2026**

### Week 9 Objectives:

- Build the **Query Planner** (`apps/agent/`) powered by **Amazon Bedrock (Amazon Nova)** to parse natural Vietnamese queries.
- Implement the **Hybrid Search Engine** (`apps/search/`) combining 256-d cosine similarity with keyword overlap scoring.

### Tasks Carried Out This Week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Day 1 | - Design structured JSON output prompts for **Amazon Nova** in `apps/agent/` to extract user intent, subject filters, media type, and semantic keywords from Vietnamese queries | 29/10/2026 | 29/10/2026 | [Amazon Nova User Guide](https://docs.aws.amazon.com/nova/latest/userguide/what-is-nova.html) |
| Day 2 | - Implement candidate retrieval in `apps/agent/` querying DynamoDB `category-index` GSI based on parsed filters | 30/10/2026 | 30/10/2026 | [DynamoDB Query Operations](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.html) |
| Day 3 | - Implement cosine vector similarity calculation and Vietnamese keyword overlap scoring in `apps/search/` | 03/11/2026 | 03/11/2026 | [Amazon Titan Embeddings Best Practices](https://docs.aws.amazon.com/bedrock/latest/userguide/titan-embedding-models.html) |
| Day 4 | - Tune hybrid ranking weights (vector score + lexical overlap) and add fallback handling when Nova returns broad queries | 04/11/2026 | 04/11/2026 | [FastAPI Dependency Injection](https://fastapi.tiangolo.com/tutorial/dependencies/) |
| Day 5 | - Expose `/search` endpoint in FastAPI and evaluate real Vietnamese queries (e.g., *"tìm công thức đạo hàm"*, *"bài giảng triết học phần lượng chất"*) | 05/11/2026 | 05/11/2026 | [Amazon Bedrock Guardrails](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails.html) |

### Week 9 Achievements:

- Delivered an intelligent Vietnamese query planner using Amazon Nova (`apps/agent/`).
- Built the hybrid search engine (`apps/search/`) returning ranked lecture slides and exact video/audio timestamps.

### References:

- Amazon Nova User Guide: <https://docs.aws.amazon.com/nova/latest/userguide/what-is-nova.html>
- Amazon DynamoDB Query Operations: <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.html>