---
title: "Nhật ký Tuần 8"
date: 2026-10-21
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

**21/10/2026 – 28/10/2026**

### Mục tiêu Tuần 8:

- Xây dựng **Stream Aggregation Pipeline** (`pipeline/`) được kích hoạt tự động từ **DynamoDB Streams**.
- Tự động phân đoạn các bản ghi bài giảng dài và tóm tắt nội dung theo từng chủ đề bằng **Amazon Bedrock**.

### Công việc thực hiện trong tuần:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| Ngày 1 | - Nghiên cứu cấu trúc sự kiện DynamoDB Streams (`INSERT`, `MODIFY`) và cấu hình Lambda Event Source Mapping kèm điều kiện lọc (filter criteria) | 21/10/2026 | 21/10/2026 | [DynamoDB Streams and AWS Lambda](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.Lambda.html) |
| Ngày 2 | - Hiện thực thuật toán chia nhỏ bài giảng (chunking) theo mốc thời gian trong `pipeline/` để tách các transcript dài thành từng cụm chủ đề ngữ nghĩa | 22/10/2026 | 22/10/2026 | [Amazon Bedrock Prompt Engineering](https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-engineering-guidelines.html) |
| Ngày 3 | - Tích hợp prompt tóm tắt qua Bedrock để sinh đoạn tóm tắt tiếng Việt súc tích cho từng phân đoạn bài giảng | 26/10/2026 | 26/10/2026 | [Amazon Bedrock Converse API](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html) |
| Ngày 4 | - Tạo vector embedding 256 chiều cho từng phân đoạn đã tóm tắt và lưu lại vào DynamoDB (có bộ lọc stream guard để ngăn vòng lặp vô hạn) | 27/10/2026 | 27/10/2026 | [Lambda Event Filtering for DynamoDB](https://docs.aws.amazon.com/lambda/latest/dg/invocation-eventfiltering.html) |
| Ngày 5 | - Kiểm thử luồng tổng hợp dữ liệu trên các bản ghi bài giảng mẫu dài 45 phút, đánh giá độ chính xác của mốc thời gian và chất lượng bản tóm tắt | 28/10/2026 | 28/10/2026 | [AWS Lambda Event Source Mappings](https://docs.aws.amazon.com/lambda/latest/dg/invocation-eventsourcemapping.html) |

### Kết quả đạt được Tuần 8:

- Hoàn thiện bộ xử lý tổng hợp luồng dữ liệu DynamoDB Streams trong `pipeline/` với cơ chế lọc sự kiện chống kích hoạt đệ quy.
- Tự động hóa việc chia nhỏ và tóm tắt bài giảng dài theo chủ đề, nâng cao độ chi tiết khi tìm kiếm đến từng mốc thời gian cụ thể.

### Tài liệu tham khảo:

- DynamoDB Streams & Lambda: <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.Lambda.html>
- Amazon Bedrock Converse API: <https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html>