---
title: "Week 2 Worklog"
date: 2026-09-03
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

**03/09/2026 – 10/09/2026**

### Week 2 Objectives:

- Finalize functional and non-functional requirements for **EduMedia AI**.
- Design the end-to-end AWS Serverless & Generative AI architecture diagram.
- Define the Single-Table Amazon DynamoDB schema, domain models (`apps/domain.py`), and Pydantic configuration (`config/`).

### Tasks Carried Out This Week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Day 1 | - Analyze student pain points with unorganized lecture media (whiteboards, slides, audio, video) <br> - Define core user stories: presigned upload, async OCR/ASR, and natural Vietnamese semantic search | 03/09/2026 | 03/09/2026 | [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) |
| Day 2 | - Design the 4-stage Serverless data pipeline (Client/Ingestion, Background Processing, Stream Aggregation, Hybrid Search) <br> - Draft architecture diagrams and technical specifications in `docs/` | 04/09/2026 | 04/09/2026 | [AWS Serverless Architectures](https://aws.amazon.com/serverless/) |
| Day 3 | - Design Single-Table DynamoDB access patterns for media metadata and lecture chunks <br> - Define Global Secondary Index (`category-index`) for sub-10ms subject filtering | 08/09/2026 | 08/09/2026 | [DynamoDB Single-Table Design](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-general-nosql-design.html) |
| Day 4 | - Implement core domain data models and helper utilities in `apps/domain.py` <br> - Define metadata schemas for images, transcripts, timestamps, and 256-d embeddings | 09/09/2026 | 09/09/2026 | [Pydantic V2 Documentation](https://docs.pydantic.dev/latest/) |
| Day 5 | - Build centralized environment configuration in `config/` using `pydantic-settings` <br> - Review architecture and data model specifications with mentors | 10/09/2026 | 10/09/2026 | [Pydantic Settings](https://docs.pydantic.dev/latest/concepts/pydantic_settings/) |

### Week 2 Achievements:

- Completed architecture diagrams and technical specifications in `docs/`.
- Finalized the Single-Table DynamoDB schema with `category-index` GSI and DynamoDB Streams enabled.
- Implemented typed domain models (`apps/domain.py`) and validated environment settings (`config/`).

### References:

- AWS Well-Architected Framework: <https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html>
- Amazon DynamoDB Best Practices: <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-general-nosql-design.html>
- Pydantic V2 Documentation: <https://docs.pydantic.dev/latest/>