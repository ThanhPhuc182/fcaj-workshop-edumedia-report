---
title: "Nhật ký Tuần 2"
date: 2026-09-03
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

**03/09/2026 – 10/09/2026**

### Mục tiêu Tuần 2:

- Hoàn thiện đặc tả yêu cầu chức năng và phi chức năng cho **EduMedia AI**.
- Thiết kế sơ đồ kiến trúc tổng thể AWS Serverless & Generative AI.
- Định nghĩa lược đồ Single-Table Amazon DynamoDB, các domain models (`apps/domain.py`) và cấu hình Pydantic (`config/`).

### Công việc thực hiện trong tuần:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| Ngày 1 | - Phân tích vấn đề của sinh viên khi quản lý tài liệu bài giảng rời rạc (ảnh chụp bảng, slide, ghi âm, video) <br> - Xác định các user stories cốt lõi: tải lên qua presigned URL, OCR/ASR bất đồng bộ và tìm kiếm ngữ nghĩa tiếng Việt tự nhiên | 03/09/2026 | 03/09/2026 | [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) |
| Ngày 2 | - Thiết kế pipeline dữ liệu Serverless 4 giai đoạn (Client/Ingestion, Background Processing, Stream Aggregation, Hybrid Search) <br> - Phác thảo sơ đồ kiến trúc và tài liệu đặc tả kỹ thuật trong thư mục `docs/` | 04/09/2026 | 04/09/2026 | [AWS Serverless Architectures](https://aws.amazon.com/serverless/) |
| Ngày 3 | - Thiết kế các mẫu truy cập (access patterns) theo mô hình Single-Table DynamoDB cho metadata media và các phân đoạn bài giảng <br> - Định nghĩa Global Secondary Index (`category-index`) phục vụ lọc theo môn học dưới 10ms | 08/09/2026 | 08/09/2026 | [DynamoDB Single-Table Design](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-general-nosql-design.html) |
| Ngày 4 | - Hiện thực các domain data models cốt lõi và hàm tiện ích trong `apps/domain.py` <br> - Định nghĩa schema cho hình ảnh, bản ghi âm (transcript), mốc thời gian và vector embedding 256 chiều | 09/09/2026 | 09/09/2026 | [Pydantic V2 Documentation](https://docs.pydantic.dev/latest/) |
| Ngày 5 | - Xây dựng hệ thống quản lý cấu hình môi trường tập trung trong `config/` bằng `pydantic-settings` <br> - Rà soát tài liệu kiến trúc và mô hình dữ liệu cùng mentor | 10/09/2026 | 10/09/2026 | [Pydantic Settings](https://docs.pydantic.dev/latest/concepts/pydantic_settings/) |

### Kết quả đạt được Tuần 2:

- Hoàn thiện bộ sơ đồ kiến trúc và tài liệu đặc tả kỹ thuật trong `docs/`.
- Chốt thiết kế Single-Table DynamoDB kèm chỉ mục `category-index` GSI và kích hoạt DynamoDB Streams.
- Xây dựng xong các domain models chuẩn kiểu dữ liệu (`apps/domain.py`) và cấu hình biến môi trường (`config/`).

### Tài liệu tham khảo:

- AWS Well-Architected Framework: <https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html>
- Amazon DynamoDB Best Practices: <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-general-nosql-design.html>
- Pydantic V2 Documentation: <https://docs.pydantic.dev/latest/>