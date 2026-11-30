---
title: "Week 4 Worklog"
date: 2026-09-19
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

**19/09/2026 – 26/09/2026**

### Week 4 Objectives:

- Build the **FastAPI** REST backend (`apps/api/`) with authentication, rate limiting, and schema validation.
- Implement the direct-to-S3 **Presigned Upload/Download URL** workflow and AWS Lambda API proxy handler.

### Tasks Carried Out This Week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Day 1 | - Scaffold FastAPI application in `apps/api/main.py` with `/health` and Swagger UI (`/docs`) <br> - Implement request/response Pydantic schemas and standardized error handling | 21/09/2026 | 21/09/2026 | [FastAPI Documentation](https://fastapi.tiangolo.com/) |
| Day 2 | - Implement authentication middleware and rate-limiting guardrails in `apps/api/` <br> - Add input validation for supported media MIME types (JPG, PNG, MP3, MP4) and file size limits | 22/09/2026 | 22/09/2026 | [FastAPI Security](https://fastapi.tiangolo.com/tutorial/security/) |
| Day 3 | - Build Boto3 S3 wrapper in `apps/aws/` to generate time-limited Presigned PUT/GET URLs <br> - Expose `/upload-url` and media retrieval endpoints | 23/09/2026 | 23/09/2026 | [Boto3 S3 Presigned URLs](https://boto3.amazonaws.com/v1/documentation/api/latest/guide/s3-presigned-urls.html) |
| Day 4 | - Implement AWS Lambda API proxy entry point in `apps/lambda_handlers/` (using Mangum) <br> - Test FastAPI routing locally via Uvicorn (`port 8000`) | 24/09/2026 | 24/09/2026 | [Mangum — ASGI on AWS Lambda](https://mangum.io/) |
| Day 5 | - Verify end-to-end direct browser-to-S3 upload using presigned URLs via Swagger UI <br> - Validate CORS headers and S3 SSE-S3 encryption on uploaded objects | 25/09/2026 | 25/09/2026 | [Amazon S3 CORS Configuration](https://docs.aws.amazon.com/AmazonS3/latest/userguide/cors.html) |

### Week 4 Achievements:

- Delivered a working FastAPI backend with `/docs`, `/health`, auth middleware, and rate limiting.
- Implemented secure S3 Presigned URL generation so large media files bypass API Gateway payload limits.
- Wrapped FastAPI for serverless execution on AWS Lambda via `apps/lambda_handlers/`.

### References:

- FastAPI Official Docs: <https://fastapi.tiangolo.com/>
- Boto3 S3 Presigned URLs: <https://boto3.amazonaws.com/v1/documentation/api/latest/guide/s3-presigned-urls.html>
- Mangum Documentation: <https://mangum.io/>