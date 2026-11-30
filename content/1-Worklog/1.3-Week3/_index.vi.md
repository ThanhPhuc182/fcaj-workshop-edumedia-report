---
title: "Nhật ký Tuần 3"
date: 2026-09-11
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

**11/09/2026 – 18/09/2026**

### Mục tiêu Tuần 3:

- Khởi tạo toàn bộ hạ tầng đám mây dưới dạng Infrastructure as Code (IaC) bằng **AWS SAM** (`infra/template.yaml`).
- Áp dụng cấu hình bảo mật mặc định (mã hóa SSE-S3, phân quyền IAM tối thiểu) và thiết lập môi trường chạy cục bộ qua Docker.

### Công việc thực hiện trong tuần:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| Ngày 1 | - Khởi tạo `infra/template.yaml` với phần cấu hình chung SAM Globals (runtime Python 3.12, bộ nhớ, timeout, biến môi trường) <br> - Khai báo Amazon S3 bucket riêng tư với mã hóa SSE-S3 và quy tắc CORS | 11/09/2026 | 11/09/2026 | [AWS SAM Template Anatomy](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-specification-template-anatomy.html) |
| Ngày 2 | - Khai báo hàng đợi Amazon SQS (`agentsys-ingest-queue`) và Dead-Letter Queue (DLQ) kèm chính sách redrive <br> - Cấu hình bảng DynamoDB với GSI `category-index` và Stream chế độ `NEW_AND_OLD_IMAGES` | 14/09/2026 | 14/09/2026 | [Amazon SQS Dead-Letter Queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html) |
| Ngày 3 | - Định nghĩa IAM execution roles và policies giới hạn quyền cho các hàm API, Ingest và Stream Aggregator Lambda <br> - Khai báo các endpoint API Gateway và quy tắc EventBridge trong SAM | 16/09/2026 | 16/09/2026 | [AWS SAM Policy Templates](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-policy-templates.html) |
| Ngày 4 | - Cấu hình `docker-compose.yml` để điều phối môi trường backend/frontend cục bộ <br> - Kiểm tra cú pháp file template SAM bằng lệnh `sam validate --lint` | 17/09/2026 | 17/09/2026 | [Docker Compose Overview](https://docs.docker.com/compose/) |
| Ngày 5 | - Chạy thử quá trình đóng gói với `sam build -t infra/template.yaml` <br> - Kiểm tra tính tương thích của các thư viện trong `requirements.txt` với môi trường Lambda Python 3.12 | 18/09/2026 | 18/09/2026 | [AWS SAM CLI `sam build`](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-build.html) |

### Kết quả đạt được Tuần 3:

- Hoàn thiện file `infra/template.yaml` khai báo đầy đủ S3, SQS+DLQ, DynamoDB, Lambda, API Gateway và EventBridge.
- Vượt qua bước kiểm tra `sam validate` và đóng gói thành công với `sam build` trên runtime Python 3.12.
- Thiết lập môi trường phát triển cục bộ đồng nhất thông qua `docker-compose.yml`.

### Tài liệu tham khảo:

- AWS SAM Developer Guide: <https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html>
- Amazon S3 Server-Side Encryption: <https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingServerSideEncryption.html>
- Docker Compose Documentation: <https://docs.docker.com/compose/>