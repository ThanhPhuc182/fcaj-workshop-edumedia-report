---
title: "Nhật ký Tuần 7"
date: 2026-10-13
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

**13/10/2026 – 20/10/2026**

### Mục tiêu Tuần 7:

- Tích hợp **Amazon Bedrock (Titan Text Embeddings V2)** để tạo vector biểu diễn ngữ nghĩa 256 chiều.
- Xây dựng bộ phân loại danh mục dựa trên luật (`apps/classify/`) và lưu trữ metadata chuẩn hóa vào **Amazon DynamoDB**.

### Công việc thực hiện trong tuần:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| Ngày 1 | - Kích hoạt quyền truy cập mô hình Bedrock (`amazon.titan-embed-text-v2:0`) và viết lớp gọi Bedrock runtime trong `apps/aws/` <br> - Cấu hình đầu ra vector chuẩn hóa 256 chiều nhằm tối ưu chi phí lưu trữ và tốc độ tính toán | 13/10/2026 | 13/10/2026 | [Amazon Titan Text Embeddings V2](https://docs.aws.amazon.com/bedrock/latest/userguide/titan-embedding-models.html) |
| Ngày 2 | - Xây dựng pipeline tiền xử lý văn bản kết hợp nội dung OCR, nhãn Rekognition và transcript tiếng Việt trước khi tạo embedding <br> - Xử lý giới hạn độ dài token và cơ chế thử lại (retry backoff) khi Bedrock bị throttling | 14/10/2026 | 14/10/2026 | [Amazon Bedrock Runtime API](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_InvokeModel.html) |
| Ngày 3 | - Hiện thực bộ luật phân loại taxonomy trong `apps/classify/` để gắn nhãn môn học và định dạng tài liệu (VD: Giải tích, Triết học, Khoa học máy tính, Ảnh bảng hay Slide) | 16/10/2026 | 16/10/2026 | [AWS Serverless Best Practices](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html) |
| Ngày 4 | - Xây dựng tầng lưu trữ DynamoDB trong `apps/aws/` để ghi metadata, thẻ phân loại và vector 256 chiều <br> - Kiểm thử truy vấn qua GSI `category-index` đảm bảo tốc độ phản hồi dưới 10ms | 19/10/2026 | 19/10/2026 | [DynamoDB Global Secondary Indexes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html) |
| Ngày 5 | - Chạy kiểm thử tích hợp toàn luồng: Tải lên S3 → OCR/Transcript → Vector Titan 256-d → Bản ghi DynamoDB | 20/10/2026 | 20/10/2026 | [Boto3 DynamoDB Resource](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/dynamodb.html) |

### Kết quả đạt được Tuần 7:

- Tích hợp thành công Amazon Titan Text Embeddings V2 tạo vector 256 chiều gọn nhẹ cho nội dung bài giảng tiếng Việt và tiếng Anh.
- Hoàn thiện bộ phân loại `apps/classify/` và lưu trữ metadata đã làm giàu vào DynamoDB với tốc độ truy xuất GSI dưới 10ms.

### Tài liệu tham khảo:

- Amazon Titan Text Embeddings V2: <https://docs.aws.amazon.com/bedrock/latest/userguide/titan-embedding-models.html>
- Amazon DynamoDB GSI Guide: <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html>