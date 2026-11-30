---
title: "Nhật ký Tuần 11"
date: 2026-11-14
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

**14/11/2026 – 21/11/2026**

### Mục tiêu Tuần 11:

- Xây dựng bộ kiểm thử tự động **Pytest** (`tests/`) kết hợp **Moto** và `unittest.mock` đạt độ phủ mã nguồn ≥80% mà không cần kết nối tài khoản AWS thật.
- Thiết lập hệ thống cảnh báo **Amazon CloudWatch Alarms** và các chỉ số giám sát vận hành.

### Công việc thực hiện trong tuần:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| Ngày 1 | - Thiết lập Pytest fixtures và giả lập Moto cho S3, SQS, DynamoDB trong `tests/` <br> - Viết unit tests cho `apps/domain.py`, `apps/classify/` và `apps/search/` | 16/11/2026 | 16/11/2026 | [Pytest Documentation](https://docs.pytest.org/en/stable/) <br> [Moto — Mock AWS Services](https://docs.getmoto.org/en/latest/) |
| Ngày 2 | - Viết integration tests cho các tuyến FastAPI (`TestClient`), cơ chế xác thực/rate-limiting và sinh S3 presigned URL | 17/11/2026 | 17/11/2026 | [FastAPI Testing](https://fastapi.tiangolo.com/tutorial/testing/) |
| Ngày 3 | - Viết mock tests cho Rekognition, Transcribe, Bedrock (Titan & Nova), SQS batch handlers và bộ tổng hợp DynamoDB Stream trong `pipeline/` | 18/11/2026 | 18/11/2026 | [Python `unittest.mock`](https://docs.python.org/3/library/unittest.mock.html) |
| Ngày 4 | - Chạy toàn bộ bộ kiểm thử (`pytest tests/ -v --cov=apps --cov=pipeline --cov-fail-under=80`) và bổ sung các trường hợp biên để đạt **143 bài test pass** | 19/11/2026 | 19/11/2026 | [Pytest-Cov Documentation](https://pytest-cov.readthedocs.io/en/latest/) |
| Ngày 5 | - Khai báo **Amazon CloudWatch Alarms** trong `infra/template.yaml` giám sát tỷ lệ lỗi Lambda, số tin nhắn tồn đọng trong SQS DLQ và tình trạng throttling của DynamoDB/Lambda | 20/11/2026 | 20/11/2026 | [Amazon CloudWatch Alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html) |

### Kết quả đạt được Tuần 11:

- Đạt **143/143 unit & integration tests vượt qua** hoàn toàn trên môi trường giả lập Moto/unittest mocks với độ phủ code >80% trên cả `apps/` và `pipeline/`.
- Cấu hình sẵn sàng các cảnh báo tự động trên CloudWatch cho tỷ lệ lỗi, hàng đợi DLQ và giới hạn băng thông.

### Tài liệu tham khảo:

- Pytest Documentation: <https://docs.pytest.org/en/stable/>
- Moto AWS Mocking Library: <https://docs.getmoto.org/en/latest/>
- Amazon CloudWatch User Guide: <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html>