---
title: "Event 2"
date: 2026-10-10
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Event 2: NextGen Builders — Hành trình từ Nền tảng Hạ tầng đến Kỹ sư AI Tuyến đầu

- **Thời gian:** Chủ Nhật, 25/10/2026 (09:00 – 12:00)
- **Địa điểm:** TP. Hồ Chí Minh (Sự kiện cộng đồng AWS Student Builder Group)
- **Vai trò:** Thực tập sinh / Builder tham dự
- **Đơn vị tổ chức:** AWS Student Builder Group (tiền thân là AWS Cloud Club, hoạt động từ 06/2025 và đổi tên ngày 14/01/2026) cùng đối tác doanh nghiệp & First Cloud AI Journey (FCJ)

---

## 1. Tổng quan sự kiện & Diễn giả

### 1.1. Tổng quan & Mục tiêu sự kiện
**NextGen Builders** là chương trình chào đón các thành viên mới do cộng đồng **AWS Student Builder Group** phối hợp cùng các kỹ sư doanh nghiệp và chương trình **First Cloud AI Journey (FCJ)** tổ chức. Sự kiện hướng tới việc trang bị nền tảng kiến thức thực chiến trải dài từ tầng hạ tầng bảo mật (**Security, EC2, Terraform**) đến tầng ứng dụng AI doanh nghiệp (**Forward Deployed Engineer & AI Contact Center**), đồng thời định hướng phương pháp tự học và phát triển sự nghiệp bền vững.

### 1.2. Danh sách Ban tổ chức, Diễn giả & Khách mời
- **Ban tổ chức & Diễn giả cộng đồng:**
  1. **Bạn Sơn Nam** — Leader, *AWS Student Builder Group*
  2. **Bạn Nguyễn Hồng Phúc** — Core Team, *AWS Student Builder Group*
  3. **Bạn Nguyễn Thành Huy** — Thành viên nhóm *HCMUTE*
  4. **Bạn Thái Duy** — Thành viên nhóm *HCMUTE*
- **Khách mời doanh nghiệp & Cộng đồng:**
  5. **Anh Trần Kiệt** — AI Engineer, *Re:AI*
  6. **Anh Khiêm** — DevOps Engineer, *Steel Solution*
  7. **Anh Lực & Bạn Hợp** — Admin chương trình *First Cloud AI Journey (FCJ)*

---

## 2. Nội dung chuyên môn chi tiết

### 2.1. Tổng quan AWS Student Builder Group & Phương pháp học tập thực chiến
- **Mạng lưới cộng đồng:** Hiện có **9 AWS Student Builder Group** tại TP.HCM và Hà Nội, kết nối thành mạng lưới phi lợi nhuận đồng hành xuyên suốt từ giảng đường đại học đến khi các thành viên đi làm tại các đối tác lớn của AWS (như VPBank...) và quay lại hỗ trợ thế hệ sau.
- **Mô hình học tập 5 nhóm chuyên môn:** Thành viên được phân vào 5 mảng (**Software, DevOps, AI, Security, Data**), chia nhỏ mục tiêu học mỗi ngày theo lộ trình tài liệu chuẩn. Cuối tuần, đại diện từng nhóm thuyết trình lại kiến thức đã học (kể cả kiến thức môn học trên trường) và lưu trữ trên kênh YouTube cộng đồng để rèn tư duy hệ thống và kỹ năng giao tiếp.

### 2.2. Session 1: Nền tảng Bảo mật (Security Foundation) — Diễn giả: Nguyễn Hồng Phúc
- **Bộ ba cốt lõi CIA:**
  - **Confidentiality (Tính bảo mật):** Chỉ người có quyền mới đọc được dữ liệu (mã hóa AES, RSA) — *Kiểm tra: Ai đọc được?*
  - **Integrity (Tính toàn vẹn):** Dữ liệu chính xác, không bị sửa đổi trái phép (mã hash SHA, chữ ký số) — *Kiểm tra: Có bị sửa trái phép không?*
  - **Availability (Tính sẵn sàng):** Hệ thống luôn hoạt động khi cần (backup, chống DDoS) — *Kiểm tra: Khi cần có dùng được không?* (Ví dụ: App ngân hàng không lộ dữ liệu nhưng không chuyển khoản được là vi phạm chữ A).
- **Authentication vs. Authorization:**
  - **Authentication (Xác thực - HTTP 401):** Trả lời câu hỏi *"Bạn là ai?"* (mật khẩu, vân tay, OTP).
  - **Authorization (Phân quyền - HTTP 403):** Trả lời câu hỏi *"Bạn được phép làm gì?"*. Thiếu kiểm tra quyền truy cập đối tượng dẫn đến lỗ hổng **Broken Access Control** (Top 1 OWASP Top 10), như đổi ID đơn hàng trên URL để xem giỏ hàng người khác.
- **Phân biệt 4 khái niệm rủi ro qua Demo SQL Injection:** Với payload `administrator'--` để vượt qua bước đăng nhập: trang đăng nhập là **Threat** (mối đe dọa), câu truy vấn SQL không lọc đầu vào là **Vulnerability** (lỗ hổng), hành vi chèn payload là **Exploit** (khai thác), và hậu quả lộ tài khoản quản trị là **Risk** (rủi ro).
- **Tư duy phòng thủ hiện đại:** Thu hẹp bề mặt tấn công (**Attack Surface** — đóng các cổng nhạy cảm tránh bị quét Nmap), phòng thủ nhiều lớp (**Defense in Depth**), đặc quyền tối thiểu (**Least Privilege**) và **Zero Trust** (*"Never trust, always verify"*).
- **Xử lý tình huống (Q&A):** Khi xảy ra đồng thời 2 sự cố trước giờ mở bán vé concert (CTV giữ nhầm quyền Admin và Web quá tải), cần đánh giá ngữ cảnh rủi ro thực tế: nếu có nguy cơ phá hoại nội bộ thì thu hồi quyền trước; nếu không thì ưu tiên khôi phục tính sẵn sàng để mở bán vé rồi điều chỉnh phân quyền ngay sau đó.

### 2.3. Session 2: Làm quen với Amazon EC2 — Diễn giả: Nguyễn Thành Huy
- **Kiến trúc hạ tầng & Quy tắc đặt tên Instance Types:**
  - Triển khai theo **Region** (tối ưu độ trễ, tuân thủ pháp lý, chi phí) và **Availability Zone (AZ)** (cách ly lỗi vật lý khi chạy Multi-AZ).
  - Giải mã tên gọi (ví dụ `c7gn.2xlarge`): `c` (họ Compute), `7` (thế hệ 7), `g` (chip Graviton), `n` (tối ưu mạng), `2xlarge` (kích thước), thuộc 6 nhóm họ phục vụ từng bài toán tải khác nhau.
- **So sánh 4 mô hình thanh toán (Pricing Models):**

| Mô hình thanh toán | Đặc điểm & Mức tiết kiệm | Trường hợp áp dụng tối ưu |
|---|---|---|
| **On-Demand** | Linh hoạt cao nhất, trả theo giây/giờ, không cam kết, đơn giá cao nhất | Hệ thống mới, tải biến động khó dự đoán hoặc phần cốt lõi không được phép gián đoạn |
| **Spot Instances** | Tận dụng tài nguyên dư của AWS, **rẻ hơn tới 90%**, có thể bị thu hồi với cảnh báo trước 2 phút | Tác vụ chịu lỗi/gián đoạn, batch processing, môi trường test, **CI/CD** |
| **Savings Plans & Reserved Instances** | Cam kết mức sử dụng 1–3 năm, tiết kiệm **66%–75%** chi phí | Hệ thống production có tải ổn định, dự đoán được dài hạn |

- **Mạng & Bảo mật trên EC2:**
  - **Security Group (SG):** Tường lửa ảo dạng *Stateful*, chỉ chứa luật *Allow*, thiết lập tách tầng (Web Server ở Public Subnet mở port 80/443; RDS ở Private Subnet chỉ mở port 3306 cho nguồn từ chính SG của Web Server).
  - **Quản lý IP:** Phân biệt **Private IP** (nội bộ VPC), **Public IP** (đổi khi stop/start), và **Elastic IP** (IP tĩnh — lưu ý AWS tính phí Public IPv4 từ tháng 02/2024).
- **Bộ ba Lưu trữ & Khôi phục (EBS – AMI – Snapshot):**
  - **EBS:** Ổ đĩa ảo gắn theo AZ (ưu tiên **gp3** thay gp2 để tối ưu chi phí; hỗ trợ mã hóa AES-256, Multi-Attach, Elastic Volumes).
  - **AMI:** Bản mẫu đóng gói OS và ứng dụng (Public, Marketplace, Private, Shared) giúp khởi tạo máy chủ đồng nhất.
  - **Snapshot:** Bản sao lưu gia tăng (incremental) lưu trên Amazon S3, phục vụ Disaster Recovery sang Region khác.
- **Góc nhìn doanh nghiệp (Anh Khiêm – DevOps Engineer):** Các dịch vụ như EKS hay Elastic Beanstalk đều vận hành trên nền EC2. Sử dụng AMI từ AWS Marketplace giúp hợp nhất hóa đơn bên thứ ba (như MongoDB) về chung hóa đơn AWS, đồng thời kết hợp **Golden AMI** với **Auto Scaling Group** để mở rộng hệ thống chuẩn hóa và nhanh chóng.

### 2.4. Session 3: Infrastructure as Code với Terraform — Diễn giả: Thái Duy
- **Hạn chế của thao tác thủ công (ClickOps):** Dễ sai sót khi cấu hình nhiều bước, thiếu kiểm soát phiên bản (audit/versioning), khó nhân rộng và dễ gặp hiện tượng lệch cấu hình (**Configuration Drift**).
- **Tư duy Declarative với HCL:** Kỹ sư khai báo trạng thái hạ tầng mong muốn (*cái gì*), còn thứ tự khởi tạo (*như thế nào*), quản lý trạng thái (**State Management**), đồ thị phụ thuộc (**Dependency Graph**) và chạy song song (**Parallelism**) do Terraform Engine tự động xử lý trên đa nền tảng Cloud.
- **Quy trình 4 bước & Cấu trúc HCL:**
  - Workflow chuẩn: `terraform init` (tải Provider) ➔ `terraform plan` (dry-run đối chiếu manifest, state file và cloud) ➔ `terraform apply` (triển khai thật) ➔ `terraform destroy` (thu hồi hạ tầng).
  - 7 block cốt lõi: `terraform`, `provider`, `resource`, `variable`, `locals`, `data`, `output`.
- **Bài học từ Demo & Q&A:** Khi dựng hạ tầng gồm VPC, Internet Gateway, Subnet, Route Table, Security Group, EC2 và S3, cần lưu ý 2 lỗi thực tế giữa bước `plan` và `apply`: (1) IAM User thiếu quyền khiến `plan` thành công nhưng `apply` thất bại; (2) Chỉnh sửa thủ công trên Console xen giữa lúc chạy `plan` và `apply` làm lệch file State gây xung đột tài nguyên.

### 2.5. Session 4: Forward Deployed Engineer (FDE) & Thực tế sản phẩm AI — Diễn giả: Anh Trần Kiệt (Re:AI)
- **Xu hướng nghề nghiệp FDE:** Bắt nguồn từ Palantir (2007) và phổ biến mạnh mẽ bởi OpenAI, Anthropic. FDE là kỹ sư AI "tuyến đầu" làm việc trực tiếp cùng khách hàng doanh nghiệp để biến công nghệ AI thành giải pháp giải quyết bài toán thương mại thực tế.
- **5 trụ cột năng lực của FDE:**
  1. **Software Engineer** (nền tảng kỹ thuật phần mềm vững chắc).
  2. **AI Engineer** (làm chủ LLM, RAG, MCP, Memory, Context Engineering).
  3. **AI Solution Architect** (đảm bảo triển khai ổn định, kiểm soát edge cases).
  4. **Domain Knowledge** (am hiểu nghiệp vụ và quy định bảo mật dữ liệu PII trong ngân hàng, y tế...).
  5. **Solution Architect** (tư vấn lộ trình kiến trúc tổng thể).
- **Case Study & Live Demo hệ thống AI Contact Center cho Ngân hàng:**
  - **Bài toán & Hiệu quả:** Giải quyết quá tải sàng lọc hàng ngàn CV mỗi tháng cho bộ phận HR ngân hàng cùng các nghiệp vụ tổng đài tự động (xác thực danh tính khóa thẻ, tra cứu giao dịch). Hệ thống PoC trên **800 cuộc gọi** đạt tỷ lệ nhận diện đúng ý định và xử lý tới **93%**.
  - **Kiến trúc kỹ thuật:** Chuỗi xử lý Cascade **Speech-to-Text ➔ LLM (Amazon Bedrock) ➔ Text-to-Speech**, vận hành trên hạ tầng đáp ứng tiêu chuẩn khắt khe của ngân hàng (triển khai on-premise hoặc Private Cloud, chạy Multi-AZ đảm bảo High Availability, xử lý GPU song song, mạng Private VPC, mã hóa KMS, xoay vòng key tự động với Secrets Manager và giám sát bảo mật qua GuardDuty/CloudTrail).
  - **Bảo mật AI & Xử lý hậu kỳ (Q&A):** Phòng chống **Prompt Injection** bằng cách tách biệt System Prompt và input người dùng qua thẻ tag, lọc đầu vào độc hại bằng lớp **Guardrails**, và dùng một LLM độc lập kiểm định đầu ra trước khi chuyển thành giọng nói; đồng thời lưu trữ bản ghi audio/video, tạo transcript, trích xuất trường thông tin và chấm điểm ứng viên tự động sau cuộc gọi.

---

## 3. Những bài học tâm đắc nhất (Key Takeaways)

1. **Sự chủ động là chìa khóa tạo ra cơ hội:** Kiến thức tự học chỉ thực sự phát huy giá trị khi ta chủ động đứng lên chia sẻ, đặt câu hỏi và chứng minh năng lực trước cộng đồng và nhà tuyển dụng.
2. **Bắt đầu từ bài toán và nguyên nhân gốc rễ (Root Cause), không chạy theo "hype":** Kỹ sư giỏi không áp dụng công nghệ mới chỉ vì trào lưu mà lắng nghe vấn đề của người dùng bằng ngôn ngữ nghiệp vụ, tìm đúng nguyên nhân gốc rễ để chọn giải pháp đơn giản, tiết kiệm và hiệu quả nhất.
3. **Kiến thức nền tảng và kỹ năng giao tiếp vẫn là gốc rễ:** Mọi hệ thống AI hiện đại đều vận hành trên nền tảng cốt lõi của mạng máy tính, bảo mật (CIA, Least Privilege), máy chủ (EC2), tự động hóa (Terraform) và sự thấu hiểu giữa con người với con người.
4. **Sự tự tin của kỹ sư Việt Nam:** Khi nắm chắc kiến thức nền tảng trên giảng đường kết hợp thực hành nghiêm túc, sinh viên và kỹ sư Việt Nam hoàn toàn đủ năng lực xây dựng các sản phẩm công nghệ đạt chuẩn quốc tế.

---

## 4. Kế hoạch hành động sau sự kiện (Action Plan)

1. **Sinh hoạt đều đặn trong nhóm chuyên môn của CLB:** Hoàn thành mục tiêu học tập mỗi ngày theo lộ trình tài liệu và đăng ký thuyết trình vào cuối tuần để rèn tư duy hệ thống lẫn kỹ năng trình bày.
2. **Thực hành triển khai hạ tầng AWS & Terraform:** Tự tay dựng kiến trúc mạng cơ bản (VPC phân tách Public/Private Subnet, EC2, Security Group) và chuyển đổi toàn bộ sang mã nguồn Terraform để thành thạo chu trình `init - plan - apply - destroy`.
3. **Xây dựng một bản thử nghiệm thực tế (PoC):** Xác định một bài toán thực tế trong học tập hoặc đời sống, thiết kế giải pháp kết hợp Cloud và AI/LLM, triển khai lên AWS, đo lường hiệu quả và chia sẻ kết quả lên cộng đồng hoặc LinkedIn để nhận phản hồi.

---

## 5. Lời kết & Trải nghiệm sự kiện

{{< rawhtml >}}
<div class="qa-card">
  <div class="qa-header">
    Đúc kết trải nghiệm sau sự kiện NextGen Builders
  </div>
  <div class="qa-answer">
    Buổi sự kiện <strong>NextGen Builders</strong> đã mang lại cho em một bức tranh toàn cảnh và liền mạch từ tầng hạ tầng bảo mật cốt lõi (Security, EC2, Terraform) cho đến tầng ứng dụng thực tế tại doanh nghiệp (AI Contact Center, vai trò Forward Deployed Engineer). Sự kiện không chỉ củng cố nền tảng kỹ thuật mà còn truyền cảm hứng mạnh mẽ về thái độ học tập chủ động, giúp em định hướng rõ ràng lộ trình phát triển bản thân trong lĩnh vực Cloud và AI.
  </div>
</div>
{{< /rawhtml >}}

## 6. Ảnh tham gia sự kiện

![Ảnh selfie tại sự kiện NextGen Builders](/images/4-EventParticipated/4.2-Event2/attendance-selfie.jpg)

![Người tham dự tại sự kiện NextGen Builders](/images/4-EventParticipated/4.2-Event2/attendance-workshop-audience.png)

![Phần chia sẻ về vai trò Forward Deployed Engineer](/images/4-EventParticipated/4.2-Event2/attendance-fde-talk.png)
