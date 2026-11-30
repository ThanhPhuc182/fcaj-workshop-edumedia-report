---
title: "Nhật ký Tuần 4"
date: 2026-09-19
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

**19/09/2026 – 26/09/2026**

### Mục tiêu Tuần 4:

- Xây dựng REST API backend bằng **FastAPI** (`apps/api/`) tích hợp xác thực, giới hạn tần suất (rate limiting) và kiểm tra dữ liệu đầu vào.
- Triển khai luồng tải file trực tiếp lên S3 thông qua **Presigned Upload/Download URL** và bộ chuyển tiếp AWS Lambda API proxy.

### Công việc thực hiện trong tuần:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| Ngày 1 | - Khởi tạo ứng dụng FastAPI trong `apps/api/main.py` với endpoint `/health` và tài liệu Swagger UI (`/docs`) <br> - Xây dựng Pydantic schemas cho request/response và cơ chế xử lý lỗi chuẩn hóa | 21/09/2026 | 21/09/2026 | [FastAPI Documentation](https://fastapi.tiangolo.com/) |
| Ngày 2 | - Xây dựng middleware xác thực và cơ chế giới hạn tốc độ truy cập (rate limiting) trong `apps/api/` <br> - Bổ sung kiểm tra định dạng file hợp lệ (JPG, PNG, MP3, MP4) và giới hạn dung lượng tải lên | 22/09/2026 | 22/09/2026 | [FastAPI Security](https://fastapi.tiangolo.com/tutorial/security/) |
| Ngày 3 | - Viết lớp giao tiếp Boto3 S3 trong `apps/aws/` để sinh Presigned PUT/GET URL có giới hạn thời gian hiệu lực <br> - Xây dựng các endpoint `/upload-url` và truy xuất tài liệu | 23/09/2026 | 23/09/2026 | [Boto3 S3 Presigned URLs](https://boto3.amazonaws.com/v1/documentation/api/latest/guide/s3-presigned-urls.html) |
| Ngày 4 | - Hiện thực entry point AWS Lambda API proxy trong `apps/lambda_handlers/` (sử dụng Mangum) <br> - Kiểm thử định tuyến FastAPI cục bộ qua Uvicorn (`cổng 8000`) | 24/09/2026 | 24/09/2026 | [Mangum — ASGI on AWS Lambda](https://mangum.io/) |
| Ngày 5 | - Kiểm thử luồng tải file trực tiếp từ trình duyệt lên S3 bằng presigned URL thông qua Swagger UI <br> - Xác minh cấu hình CORS headers và trạng thái mã hóa SSE-S3 trên các file đã tải lên | 25/09/2026 | 25/09/2026 | [Amazon S3 CORS Configuration](https://docs.aws.amazon.com/AmazonS3/latest/userguide/cors.html) |

### Kết quả đạt được Tuần 4:

- Hoàn thiện backend FastAPI đầy đủ `/docs`, `/health`, middleware xác thực và rate limiting.
- Triển khai thành công cơ chế S3 Presigned URL giúp các tệp media dung lượng lớn tải trực tiếp lên S3 mà không bị vướng giới hạn payload của API Gateway.
- Đóng gói FastAPI sẵn sàng chạy trên môi trường serverless AWS Lambda thông qua `apps/lambda_handlers/`.

### Tài liệu tham khảo:

- FastAPI Official Docs: <https://fastapi.tiangolo.com/>
- Boto3 S3 Presigned URLs: <https://boto3.amazonaws.com/v1/documentation/api/latest/guide/s3-presigned-urls.html>
- Mangum Documentation: <https://mangum.io/>