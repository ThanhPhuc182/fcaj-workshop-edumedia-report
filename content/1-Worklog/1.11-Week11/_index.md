---
title: "Week 11 Worklog"
date: 2026-11-14
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

**14/11/2026 – 21/11/2026**

### Week 11 Objectives:

- Build a comprehensive **Pytest** test suite (`tests/`) with **Moto** and `unittest.mock` achieving ≥80% code coverage without live AWS credentials.
- Configure **Amazon CloudWatch Alarms** and operational metrics for production observability.

### Tasks Carried Out This Week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Day 1 | - Set up Pytest fixtures and Moto mocks for S3, SQS, and DynamoDB in `tests/` <br> - Write unit tests for `apps/domain.py`, `apps/classify/`, and `apps/search/` | 16/11/2026 | 16/11/2026 | [Pytest Documentation](https://docs.pytest.org/en/stable/) <br> [Moto — Mock AWS Services](https://docs.getmoto.org/en/latest/) |
| Day 2 | - Write integration tests for FastAPI routes (`TestClient`), auth/rate-limiting guardrails, and S3 presigned URL generation | 17/11/2026 | 17/11/2026 | [FastAPI Testing](https://fastapi.tiangolo.com/tutorial/testing/) |
| Day 3 | - Write mock tests for Rekognition, Transcribe, Bedrock (Titan & Nova), SQS batch handlers, and `pipeline/` DynamoDB Stream aggregator | 18/11/2026 | 18/11/2026 | [Python `unittest.mock`](https://docs.python.org/3/library/unittest.mock.html) |
| Day 4 | - Run full suite (`pytest tests/ -v --cov=apps --cov=pipeline --cov-fail-under=80`) and expand edge-case coverage to reach **143 passing tests** | 19/11/2026 | 19/11/2026 | [Pytest-Cov Documentation](https://pytest-cov.readthedocs.io/en/latest/) |
| Day 5 | - Declare **Amazon CloudWatch Alarms** in `infra/template.yaml` monitoring Lambda error rates, SQS DLQ visible messages, and DynamoDB/Lambda throttling | 20/11/2026 | 20/11/2026 | [Amazon CloudWatch Alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html) |

### Week 11 Achievements:

- Achieved **143/143 passing unit & integration tests** running completely offline against Moto/unittest mocks with >80% coverage across `apps/` and `pipeline/`.
- Configured automated CloudWatch Alarms for error rates, DLQ backlog, and throttling.

### References:

- Pytest Documentation: <https://docs.pytest.org/en/stable/>
- Moto AWS Mocking Library: <https://docs.getmoto.org/en/latest/>
- Amazon CloudWatch User Guide: <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html>