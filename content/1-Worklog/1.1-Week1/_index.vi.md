---
title: "Nhật ký Tuần 1"
date: 2026-08-26
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

**26/08/2026 – 02/09/2026**

### Mục tiêu Tuần 1:

- Hoàn tất thủ tục gia nhập chương trình **First Cloud AI Journey (FCAJ) — AWS Vietnam**, nắm rõ nội quy thực tập và quy chuẩn báo cáo.
- Nắm vững kiến thức nền tảng về các dịch vụ AWS Serverless, Storage và Security phục vụ cho dự án **EduMedia AI**.
- Cài đặt và kiểm thử hoàn chỉnh bộ công cụ phát triển cục bộ (Python 3.12+, Node.js 20+, AWS CLI, AWS SAM CLI và Docker).

### Công việc thực hiện trong tuần:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| Ngày 1 | - Làm quen với mentor và các thành viên trong nhóm FCAJ <br> - Đọc và ghi chú nội quy thực tập, quy trình Git và quy định viết Daily Worklog <br> - Tìm hiểu phạm vi bài toán của dự án **EduMedia AI** | 26/08/2026 | 26/08/2026 | [AWS Study Group — Cloud Journey](https://cloudjourney.awsstudygroup.com/) |
| Ngày 2 | - Nghiên cứu các nhóm dịch vụ lõi cho kiến trúc Serverless: <br>&emsp; + Compute: AWS Lambda <br>&emsp; + Storage & Database: Amazon S3, Amazon DynamoDB <br>&emsp; + Integration & Monitoring: Amazon SQS, API Gateway, CloudWatch <br> - Tìm hiểu Mô hình Trách nhiệm Chia sẻ (Shared Responsibility Model) | 27/08/2026 | 27/08/2026 | [Overview of Amazon Web Services](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/introduction.html) |
| Ngày 3 | - Bảo mật tài khoản AWS: bật MFA cho tài khoản Root, tạo IAM User với nguyên tắc quyền tối thiểu (Least Privilege) <br> - Thiết lập AWS Budgets & CloudWatch Billing Alarms để kiểm soát chi phí <br> - Cài đặt và cấu hình **AWS CLI v2** (`aws configure`) | 28/08/2026 | 28/08/2026 | [IAM Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) <br> [AWS CLI v2 User Guide](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) |
| Ngày 4 | - Cài đặt môi trường phát triển cục bộ cho **EduMedia AI**: <br>&emsp; + Python 3.12+ & môi trường ảo (`venv`) <br>&emsp; + Node.js 20+ & npm <br>&emsp; + Docker Desktop & **AWS SAM CLI** <br> - Khởi tạo cấu trúc kho mã nguồn Git (`edumedia-ai/`) và file `.env.example` | 31/08/2026 | 31/08/2026 | [AWS SAM CLI Installation](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html) <br> [Docker Documentation](https://docs.docker.com/get-started/) |
| Ngày 5 | - **Thực hành:** <br>&emsp; + Kiểm tra danh tính AWS CLI (`aws sts get-caller-identity`) và cấu hình Region <br>&emsp; + Thao tác cơ bản với Amazon S3 qua CLI (tạo, liệt kê, xóa bucket thử nghiệm) <br>&emsp; + Kiểm thử kết nối SDK **Boto3** trên Python và xác minh `sam --version` | 01/09/2026 | 01/09/2026 | [Boto3 Documentation](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html) |

### Kết quả đạt được Tuần 1:

- Hoàn tất quá trình onboarding tại FCAJ và thiết lập quy trình làm việc với Git cùng thói quen ghi nhận Daily Worklog.
- Hiểu rõ vai trò của các dịch vụ AWS Serverless cốt lõi (S3, Lambda, DynamoDB, SQS, CloudWatch) trong kiến trúc hệ thống **EduMedia AI**.
- Cấu hình an toàn cho tài khoản AWS với MFA, IAM User phân quyền tối thiểu và cảnh báo ngân sách tự động.
- Cài đặt và kiểm thử thành công toàn bộ môi trường phát triển cục bộ:
  - **AWS CLI v2** cấu hình sẵn Access Key, Secret Key và Region mặc định (`us-east-1`).
  - **Python 3.12+**, **Node.js 20+**, **Docker** và **AWS SAM CLI** sẵn sàng cho giai đoạn lập trình và triển khai IaC.
- Xác nhận kết nối và thao tác thành công với tài nguyên AWS thông qua cả AWS CLI lẫn thư viện Python **Boto3**.

### Tài liệu tham khảo:

- AWS Study Group — First Cloud AI Journey: <https://cloudjourney.awsstudygroup.com/>
- Overview of Amazon Web Services: <https://docs.aws.amazon.com/whitepapers/latest/aws-overview/introduction.html>
- AWS IAM Best Practices: <https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html>
- AWS CLI v2 User Guide: <https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html>
- AWS SAM CLI Developer Guide: <https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html>
- Boto3 AWS SDK for Python: <https://boto3.amazonaws.com/v1/documentation/api/latest/index.html>