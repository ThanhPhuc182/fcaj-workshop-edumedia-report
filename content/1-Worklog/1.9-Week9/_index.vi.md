---
title: "Nhật ký Tuần 9"
date: 2026-10-29
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

**29/10/2026 – 05/11/2026**

### Mục tiêu Tuần 9:

- Xây dựng bộ phân tích truy vấn **Query Planner** (`apps/agent/`) sử dụng **Amazon Bedrock (Amazon Nova)** để hiểu câu hỏi tiếng Việt tự nhiên.
- Hiện thực thuật toán tìm kiếm lai **Hybrid Search Engine** (`apps/search/`) kết hợp độ tương đồng vector cosine 256 chiều và độ trùng khớp từ khóa.

### Công việc thực hiện trong tuần:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| Ngày 1 | - Thiết kế prompt đầu ra JSON có cấu trúc cho **Amazon Nova** trong `apps/agent/` nhằm bóc tách ý định người dùng, bộ lọc môn học, loại media và từ khóa ngữ nghĩa từ câu truy vấn tiếng Việt | 29/10/2026 | 29/10/2026 | [Amazon Nova User Guide](https://docs.aws.amazon.com/nova/latest/userguide/what-is-nova.html) |
| Ngày 2 | - Hiện thực bước truy xuất ứng viên trong `apps/agent/` thông qua truy vấn DynamoDB GSI `category-index` dựa trên các bộ lọc đã phân tích | 30/10/2026 | 30/10/2026 | [DynamoDB Query Operations](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.html) |
| Ngày 3 | - Hiện thực thuật toán tính độ tương đồng vector cosine và chấm điểm trùng khớp từ khóa tiếng Việt trong `apps/search/` | 03/11/2026 | 03/11/2026 | [Amazon Titan Embeddings Best Practices](https://docs.aws.amazon.com/bedrock/latest/userguide/titan-embedding-models.html) |
| Ngày 4 | - Tinh chỉnh trọng số xếp hạng kết hợp (điểm vector + điểm từ khóa) và bổ sung cơ chế dự phòng khi Nova nhận diện truy vấn tổng quát | 04/11/2026 | 04/11/2026 | [FastAPI Dependency Injection](https://fastapi.tiangolo.com/tutorial/dependencies/) |
| Ngày 5 | - Mở endpoint `/search` trên FastAPI và đánh giá với các truy vấn tiếng Việt thực tế (VD: *"tìm công thức đạo hàm"*, *"bài giảng triết học phần lượng chất"*) | 05/11/2026 | 05/11/2026 | [Amazon Bedrock Guardrails](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails.html) |

### Kết quả đạt được Tuần 9:

- Xây dựng thành công bộ phân tích truy vấn tiếng Việt thông minh bằng Amazon Nova (`apps/agent/`).
- Hoàn thiện engine tìm kiếm lai (`apps/search/`) trả về chính xác slide bài giảng và mốc thời gian video/audio liên quan nhất.

### Tài liệu tham khảo:

- Amazon Nova User Guide: <https://docs.aws.amazon.com/nova/latest/userguide/what-is-nova.html>
- Amazon DynamoDB Query Operations: <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.html>