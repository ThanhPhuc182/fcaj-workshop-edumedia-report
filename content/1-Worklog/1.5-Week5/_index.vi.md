---
title: "Nhật ký Tuần 5"
date: 2026-09-23
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu Tuần 5:

- Xây dựng pipeline tiếp nhận dữ liệu bất đồng bộ, chịu lỗi cao kết nối **Amazon S3 → Amazon SQS → AWS Lambda**.
- Hiện thực cơ chế xử lý theo lô (batch processing), báo cáo lỗi từng phần (partial batch failure) và xử lý hàng đợi lỗi Dead-Letter Queue (DLQ).

### Công việc thực hiện trong tuần:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| Ngày 1 | - Cấu hình thông báo sự kiện S3 `ObjectCreated` gửi trực tiếp vào hàng đợi `agentsys-ingest-queue` <br> - Thiết lập bộ lọc prefix/suffix để tránh vòng lặp kích hoạt đệ quy | 23/09/2026 | 23/09/2026 | [Amazon S3 Event Notifications](https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html) |
| Ngày 2 | - Viết SQS ingest Lambda handler trong `apps/lambda_handlers/` <br> - Phân tích payload sự kiện S3 (tên bucket, giải mã URL key, dung lượng file và phân luồng theo loại media) | 24/09/2026 | 24/09/2026 | [Using Lambda with Amazon SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html) |
| Ngày 3 | - Áp dụng mẫu phản hồi `ReportBatchItemFailures` để các bản ghi lỗi được thử lại độc lập mà không xử lý lại các bản ghi đã thành công trong cùng batch | 25/09/2026 | 25/09/2026 | [Lambda Partial Batch Responses](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html#services-sqs-batchfailurereporting) |
| Ngày 4 | - Tinh chỉnh SQS Visibility Timeout (gấp 6 lần timeout của Lambda) và tham số `maxReceiveCount` cho cơ chế chuyển tiếp DLQ <br> - Bổ sung structured JSON logging phục vụ truy vết quá trình tiếp nhận dữ liệu | 28/09/2026 | 28/09/2026 | [Amazon SQS Visibility Timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html) |
| Ngày 5 | - Mô phỏng tải lên tệp lỗi định dạng và lỗi tạm thời để kiểm tra luồng đẩy tin nhắn sang DLQ <br> - Kiểm thử tính bất biến (idempotency) khi nhận trùng sự kiện từ S3 | 29/09/2026 | 29/09/2026 | [AWS Lambda Idempotency](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html) |

### Kết quả đạt được Tuần 5:

- Hoàn thành pipeline tiếp nhận dữ liệu bất đồng bộ S3 → SQS → Lambda, đảm bảo không thất thoát dữ liệu khi người dùng tải lên đồng loạt.
- Hiện thực cơ chế xử lý lỗi từng phần trong batch và xác nhận khả năng cô lập tin nhắn lỗi tự động vào DLQ.

### Tài liệu tham khảo:

- Amazon S3 Event Notifications: <https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html>
- Using AWS Lambda with Amazon SQS: <https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html>