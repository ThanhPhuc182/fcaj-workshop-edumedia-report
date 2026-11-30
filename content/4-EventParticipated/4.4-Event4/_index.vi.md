---
title: "Event 4"
date: 2026-11-30
weight: 4
chapter: false
pre: " <b> 4.4. </b> "
---

# Event 4: AWS Student Community Day Việt Nam 2026

- **Thời gian:** Thứ Bảy, 21/11/2026 (09:00 – 12:00)
- **Địa điểm:** TP. Hồ Chí Minh (Sự kiện AWS Student Community Day Việt Nam 2026)
- **Vai trò:** Thực tập sinh / Builder tham dự
- **Đơn vị tổ chức:** 4 nhóm AWS Student Builder Groups (HCMUTE, SGU, HUFLIT, PTIT) dưới sự dẫn dắt của AWS & chương trình First Cloud AI Journey (FCJ)

---

## 1. Tổng quan sự kiện & Diễn giả

### 1.1. Tổng quan & Mục tiêu sự kiện
**AWS Student Community Day Việt Nam 2026** là sự kiện cột mốc lần đầu tiên được tổ chức tại Việt Nam, đánh dấu chặng đường tròn 1 năm hình thành và phát triển của cộng đồng **AWS Student Builder Groups**. Sự kiện được đồng tổ chức bởi 4 nhóm sinh viên tiên phong đến từ các trường đại học tại TP.HCM gồm:
- **ĐH Sư phạm Kỹ thuật TP.HCM (HCMUTE)**
- **ĐH Sài Gòn (SGU)**
- **ĐH Ngoại ngữ - Tin học TP.HCM (HUFLIT)**
- **Học viện Công nghệ Bưu chính Viễn thông (PTIT)**

Dưới sự dẫn dắt của **AWS**, chương trình **First Cloud AI Journey (FCJ)** và các diễn giả chuyên gia, sự kiện mang đến góc nhìn thực tế về thị trường lao động công nghệ, kiến thức chuyên sâu về **Cloud Security & Networking**, ứng dụng **AI Agent** trong điều tra sự cố vận hành, cũng như những bài học trưởng thành truyền cảm hứng từ chính các bạn sinh viên.

### 1.2. Danh sách Diễn giả & Đại diện cộng đồng
- **Diễn giả chuyên đề:**
  1. **Anh Nguyễn Gia Hưng** — Đại diện *AWS / First Cloud AI Journey (FCJ)*
  2. **Anh Khang** — *AWS Community Builder*
- **Đại diện 4 AWS Student Builder Groups:**
  3. **Thái Duy & Hoàng Phúc** — Đại diện nhóm *HCMUTE*
  4. **Gia Hào & Cẩm Đào** — Đại diện nhóm *SGU*
  5. **Hữu Nghị & Trung Kiên** — Đại diện nhóm *HUFLIT*
  6. **Công Lý & Ngọc Nhi** — Đại diện nhóm *PTIT*

---

## 2. Nội dung kiến thức & Góc nhìn cốt lõi

### 2.1. Thực tế thị trường lao động & Tư duy "Xây dựng sản phẩm thật" — Anh Nguyễn Gia Hưng
- **Mức độ cạnh tranh khốc liệt của ngành CNTT:** Mỗi năm có hàng chục nghìn sinh viên IT tốt nghiệp, trong khi doanh nghiệp ngày càng siết chặt tiêu chuẩn tuyển dụng (nhiều vị trí nhận tới hàng trăm hồ sơ nhưng chỉ chọn số ít ứng viên xuất sắc nhất).
- **Bằng cấp chỉ là điều kiện cần:** Việc "qua môn", đạt điểm số cao hay cầm tấm bằng đại học giờ đây chỉ là nền tảng cơ bản, không còn là lợi thế cạnh tranh khác biệt.
- **Tích lũy năng lực thực chiến từ sớm:** Để trụ vững và nằm trong nhóm ứng viên hàng đầu, sinh viên cần rèn luyện kỹ năng giải quyết bài toán thực tế và tự tay xây dựng các sản phẩm hoàn chỉnh thay vì chỉ học lý thuyết suông.

### 2.2. Bảo mật & Hạ tầng mạng trên Cloud trong kỷ nguyên AI — Anh Khang (AWS Community Builder)
- **Nguồn gốc rủi ro bảo mật doanh nghiệp:** Phần lớn lỗ hổng xuất phát từ yếu tố con người (cấu hình sai/ẩu như mở port 22 `0.0.0.0/0` hoặc để lộ database ra Internet) và cấp quyền thiếu kiểm soát cho AI. Trong môi trường có hàng trăm đến hàng nghìn tài khoản AWS/VPC, việc kết nối thiếu quy hoạch giữa Dev/Lab và Production dễ gây leo thang tấn công nghiêm trọng.
- **Kiến trúc Phòng thủ nhiều lớp (Defense in Depth):**

| Lớp bảo vệ | Giải pháp & Công cụ AWS cốt lõi |
|---|---|
| **Lớp biên (Edge)** | Bảo vệ điểm tiếp xúc đầu tiên bằng **Amazon CloudFront, ALB, AWS WAF và AWS Shield** |
| **Lớp mạng (VPC)** | Quy hoạch phân vùng mạng rõ ràng (theo dự án, Business Unit, Prod/Non-prod), tránh trùng lặp dải IP; làm chủ **VPC Peering, Transit Gateway, AWS PrivateLink, Direct Connect và Site-to-Site VPN** |
| **Lớp Subnet & Compute** | Kết hợp **Security Group** (stateful) ở tầng tài nguyên (EC2, ECS, EKS, Lambda) với **Network ACL** (stateless) ở tầng subnet và **Network Policy** trong cụm Kubernetes |
| **DNS & Kiểm soát nâng cao** | Sử dụng **Route 53 Resolver DNS Firewall** và **AWS Network Firewall** để lọc lưu lượng theo tên miền độc hại |

- **Tự động hóa & Giám sát:** Bật Logging/Monitoring để phát hiện truy cập bất thường và chuẩn hóa hạ tầng bằng **Infrastructure as Code (IaC)** (Terraform, CDK, CloudFormation) kết hợp **GitOps/CI-CD** nhằm loại bỏ thao tác thủ công (*click-ops*), tăng tính minh bạch và giảm sai sót con người.
- **Thích ứng trước làn sóng AI:** Khi AI viết mã IaC và dựng POC nhanh gấp nhiều lần con người khiến vị trí Fresher/Junior thu hẹp, lợi thế cạnh tranh duy nhất của kỹ sư trẻ là nắm vững kiến thức nền tảng (để kiểm chứng đúng/sai kết quả của AI) và biến AI thành công cụ khuếch đại năng lực.

### 2.3. Bài học kinh nghiệm & Tinh thần từ 4 AWS Student Builder Groups

1. **HCMUTE (Thái Duy & Hoàng Phúc) — Mô hình Learn & Build và Tư duy "hòn đá dưới chân":**
   - Tổ chức lộ trình phát triển bài bản theo 5 định hướng nghề nghiệp: **Cybersecurity, Software, DevOps, AI và Data**.
   - Không tự tạo áp lực vẽ kế hoạch 20–30 năm mà tập trung bước chắc từng *"hòn đá dưới chân"*, kết hợp đam mê với năng lực và nhu cầu thị trường; rèn kỹ năng diễn đạt lại kiến thức cho người khác hiểu và tận dụng sức mạnh kết nối (**Referral**) từ cộng đồng.
2. **SGU (Gia Hào & Cẩm Đào) — Ứng dụng AI Agent điều tra sự cố & Tư duy khoa học:**
   - Ứng dụng **CloudThinker AI Agent** để điều tra nguyên nhân gốc rễ (**Root Cause Analysis**) và xử lý các lỗi vận hành thực tế trên Kubernetes (như `OOMKilled`, lỗi triển khai service).
   - Thực hành kỷ luật kiểm chứng khi dùng AI: gắn nhãn độ tin cậy cho từng bằng chứng (**VERIFIED, INFERRED, ASSUMED, BLOCKED**), kiểm tra từng mắt xích trong chuỗi nhân quả và phân biệt rạch ròi giữa *tương quan* với *nhân quả*.
3. **HUFLIT (Hữu Nghị & Trung Kiên) — Tinh thần Bias for Action & Shared Power:**
   - Lan tỏa thông điệp **Bias for Action** (dám bắt đầu, hành động ngay không chần chừ) và **Shared Power** (chia sẻ để cùng tiến bộ).
   - Rút ra bài học thực tế khi đi thực tập: xử lý chuyên nghiệp khi gặp sự cố bảo mật (như lỡ đẩy file `.env` lên repository công ty thì phải lập tức báo cáo mentor/cấp trên và tiến hành **rotate key**) cùng sự tự tin bước ra khỏi vùng an toàn (*"dám đứng lên nói để người khác nhớ đến mình"*).
4. **PTIT (Công Lý & Ngọc Nhi) — Giá trị Learn – Build – Connect & Quy trình truy vết lỗi:**
   - Áp dụng chu trình học tập **Trước – Trong – Sau** sự kiện: chuẩn bị sẵn câu hỏi trước khi tham dự; ghi chú chủ động khi nghe; và rèn thói quen tự truy vết lỗi (như `Access Denied`) theo 3 bước (**luồng request ➔ quyền IAM ➔ log hệ thống**) trước khi nhờ mentor hỗ trợ.

---

## 3. Tự đánh giá & Bài học cốt lõi (Key Takeaways)

1. **Chuyển dịch tư duy học tập:** Thay đổi từ mục tiêu *"học để qua môn"* sang *"học để giải quyết vấn đề thực tế"* và tạo ra sản phẩm chạy được.
2. **Nền tảng vững chắc là bộ lọc trước AI:** Công cụ AI càng mạnh thì kiến thức nền tảng (Mạng máy tính, Linux, Security, kiến trúc AWS) càng đóng vai trò quyết định để kỹ sư kiểm soát rủi ro và đánh giá chất lượng hệ thống.
3. **Kỷ luật xử lý sự cố và tinh thần chủ động:** Biết cách tự truy vết lỗi có hệ thống, trung thực và nhanh chóng xử lý sự cố bảo mật (như rotate key), đồng thời chủ động chia sẻ kiến thức để mở rộng mạng lưới kết nối nghề nghiệp.

---

## 4. Kế hoạch hành động của bản thân (Action Plan)

1. **Củng cố kiến thức nền tảng:** Hệ thống và nắm vững kiến thức cốt lõi về Mạng máy tính, Linux, Bảo mật và kiến trúc Cloud cơ bản (**VPC, IAM, Security Group, NACL**) trước khi đi sâu vào các công nghệ phức tạp.
2. **Thực hành đi đôi với tự động hóa:** Khi triển khai các bài lab trên AWS, không chỉ làm theo hướng dẫn rồi xóa mà chủ động phân tích rủi ro bảo mật, đọc log/truy vết lỗi và từng bước chuyển sang quản lý hạ tầng bằng **IaC (Terraform/CDK)**.
3. **Ứng dụng AI thông minh và có kiểm chứng:** Tận dụng AI để tăng tốc độ học tập và phát triển dự án, nhưng luôn kiểm chứng kết quả bằng tư duy phản biện, dán nhãn độ tin cậy bằng chứng và đối chiếu kiến thức nền.
4. **Chủ động đóng góp cho cộng đồng:** Tích cực tham gia meetup, workshop, luyện kỹ năng trình bày/viết bài chia sẻ kiến thức học được (blog/recap) và xây dựng mạng lưới kết nối chất lượng với mentor cùng cộng đồng sinh viên công nghệ.

---

## 5. Lời kết & Trải nghiệm sự kiện

{{< rawhtml >}}
<div class="qa-card">
  <div class="qa-header">
    Đúc kết trải nghiệm sau AWS Student Community Day Việt Nam 2026
  </div>
  <div class="qa-answer">
    Sự kiện <strong>AWS Student Community Day Việt Nam 2026</strong> không chỉ mang lại cho em những kiến thức kỹ thuật giá trị về bảo mật hạ tầng Cloud và phương pháp vận hành AI Agent thực tế, mà còn tiếp thêm nguồn cảm hứng mạnh mẽ từ chính câu chuyện trưởng thành của 4 cộng đồng sinh viên <strong>HCMUTE, SGU, HUFLIT và PTIT</strong>. Đây là dấu mốc quan trọng giúp em củng cố tinh thần <em>Learn – Build – Connect</em> trên hành trình phát triển sự nghiệp công nghệ.
  </div>
</div>
{{< /rawhtml >}}

## 6. Ảnh tham gia sự kiện

<div class="event-photo-grid">

![Ảnh selfie tại AWS Student Community Day Việt Nam 2026](/images/4-EventParticipated/4.4-Event4/attendance-selfie.jpg)

![Diễn giả trình bày về bảo vệ hệ thống theo nhiều lớp](/images/4-EventParticipated/4.4-Event4/attendance-layered-security.jpg)

![Diễn giả trình bày chủ đề From Ideas to Experience](/images/4-EventParticipated/4.4-Event4/attendance-ideas-to-experience.jpg)

</div>
