---
title: "Nhật ký Tuần 10"
date: 2026-11-06
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

**06/11/2026 – 13/11/2026**

### Mục tiêu Tuần 10:

- Phát triển giao diện người dùng **React 18 SPA** (`gallery_web/`) sử dụng Vite, Tailwind CSS và Lucide icons.
- Tích hợp luồng tải file trực tiếp lên S3, giao diện tìm kiếm ngữ nghĩa, trình phát media nhảy theo mốc thời gian và phân phối qua **Amazon CloudFront**.

### Công việc thực hiện trong tuần:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| Ngày 1 | - Khởi tạo dự án React 18 trong `gallery_web/` với Vite, Tailwind CSS và Lucide icons <br> - Xây dựng khung giao diện chính, thanh lọc theo môn học và tầng gọi API client | 06/11/2026 | 06/11/2026 | [React 18 Documentation](https://react.dev/) <br> [Vite Guide](https://vite.dev/guide/) |
| Ngày 2 | - Xây dựng hộp thoại tải lên (Upload Modal) kéo-thả yêu cầu presigned URL từ FastAPI và đẩy tệp trực tiếp lên S3 kèm thanh tiến trình | 09/11/2026 | 09/11/2026 | [Tailwind CSS Docs](https://tailwindcss.com/docs) |
| Ngày 3 | - Phát triển thanh tìm kiếm tiếng Việt tự nhiên và thẻ kết quả hiển thị trích đoạn OCR/transcript cùng điểm độ tương đồng | 11/11/2026 | 11/11/2026 | [Lucide React Icons](https://lucide.dev/guide/packages/lucide-react) |
| Ngày 4 | - Hiện thực trình xem ảnh trong thư viện (Media Gallery) và trình phát Audio/Video hỗ trợ nhấn để tua thẳng tới mốc thời gian khớp nội dung | 12/11/2026 | 12/11/2026 | [MDN HTMLMediaElement API](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement) |
| Ngày 5 | - Đóng gói bản build production (`npm run build`), tải static assets lên S3 và cấu hình **Amazon CloudFront** distribution với Origin Access Control (OAC) và edge caching | 13/11/2026 | 13/11/2026 | [Amazon CloudFront with S3 OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) |

### Kết quả đạt được Tuần 10:

- Hoàn thiện giao diện React 18 SPA (`gallery_web/`) chạy mượt mà ở môi trường cục bộ (`cổng 5174`) và trên production qua CloudFront.
- Mang lại trải nghiệm tải file trực tiếp lên S3 và tua nhanh bài giảng theo từng mốc thời gian tìm kiếm được.

### Tài liệu tham khảo:

- React Official Documentation: <https://react.dev/>
- Amazon CloudFront Developer Guide: <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html>