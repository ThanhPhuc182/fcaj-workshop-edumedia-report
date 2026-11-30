---
title: "Nhật ký Tuần 12"
date: 2026-11-22
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

**22/11/2026 – 30/11/2026**

### Mục tiêu Tuần 12:

- Tự động hóa quy trình đóng gói, triển khai (`scripts/deploy_stack.py`) và thu hồi tài nguyên đám mây an toàn (`scripts/cleanup.sh`).
- Thực hiện đo đạc hiệu năng (benchmark), kiểm soát tối ưu chi phí và hoàn tất toàn bộ tài liệu báo cáo thực tập.

### Công việc thực hiện trong tuần:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| Ngày 1 | - Viết script `scripts/deploy_stack.py` tự động đóng gói thư viện runtime, chạy `sam build` và `sam deploy` <br> - Triển khai toàn bộ stack lên region `us-east-1` và kiểm tra các giá trị CloudFormation outputs | 23/11/2026 | 23/11/2026 | [AWS SAM CLI `sam deploy`](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-deploy.html) |
| Ngày 2 | - Chạy các script benchmark trong `scripts/` đo độ trễ cold-start/warm của API, tốc độ truy vấn DynamoDB GSI (<10ms) và thời gian phản hồi đầu cuối của Hybrid Search | 24/11/2026 | 24/11/2026 | [AWS Lambda Performance Optimization](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html) |
| Ngày 3 | - Viết và kiểm thử `scripts/cleanup.sh` để làm rỗng S3 buckets và xóa hoàn toàn CloudFormation stacks (`./scripts/cleanup.sh us-east-1 agentsys`) tránh phát sinh chi phí AWS ngoài ý muốn | 26/11/2026 | 26/11/2026 | [AWS CloudFormation Delete Stack](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cfn-console-delete-stack.html) |
| Ngày 4 | - Diễn tập chạy thử nghiệm toàn quy trình (tải lên → OCR/Transcribe → tìm kiếm Bedrock → giao diện CloudFront → dọn dẹp tài nguyên) <br> - Rà soát lại chính sách IAM, CloudWatch logs và bảng theo dõi chi phí | 27/11/2026 | 27/11/2026 | [AWS Cost Management](https://docs.aws.amazon.com/cost-management/latest/userguide/what-is-costmanagement.html) |
| Ngày 5 | - Hoàn thiện tài liệu README dự án, sơ đồ kiến trúc và báo cáo tổng kết thực tập FCAJ <br> - Trình bày và nghiệm thu sản phẩm **EduMedia AI** cùng mentor | 30/11/2026 | 30/11/2026 | [AWS Study Group — Cloud Journey](https://cloudjourney.awsstudygroup.com/) |

### Kết quả đạt được Tuần 12:

- Hoàn thiện công cụ triển khai một câu lệnh (`scripts/deploy_stack.py`) và kịch bản thu hồi tài nguyên sạch sẽ (`scripts/cleanup.sh`).
- Xác nhận hiệu năng thực tế trên cloud đạt độ trễ truy vấn GSI dưới 10ms và tìm kiếm ngữ nghĩa tiếng Việt chính xác.
- Hoàn tất toàn bộ hạng mục bàn giao, tài liệu kỹ thuật và buổi đánh giá cuối kỳ thực tập FCAJ.

### Tài liệu tham khảo:

- AWS SAM CLI Reference: <https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-command-reference.html>
- AWS Cost Management User Guide: <https://docs.aws.amazon.com/cost-management/latest/userguide/what-is-costmanagement.html>
- AWS Study Group — First Cloud AI Journey: <https://cloudjourney.awsstudygroup.com/>