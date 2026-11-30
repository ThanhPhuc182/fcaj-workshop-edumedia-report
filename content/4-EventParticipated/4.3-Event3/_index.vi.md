---
title: "Event 3"
date: 2026-11-28
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Event 3: Đưa Hệ thống AI từ Prototype lên Production cấp Doanh nghiệp trên nền tảng Cloud

- **Thời gian:** Thứ Bảy, 14/11/2026 (09:00 – 12:00)
- **Địa điểm:** TP. Hồ Chí Minh (Sự kiện chuyên đề AWS Cloud & Enterprise AI)
- **Vai trò:** Thực tập sinh / Builder tham dự
- **Đơn vị tổ chức:** Cộng đồng AWS Cloud & AI

---

## 1. Tổng quan sự kiện & Diễn giả

### 1.1. Tổng quan & Mục tiêu sự kiện
Trong bối cảnh Trí tuệ nhân tạo (AI) và các hệ thống AI Agent đang phát triển mạnh mẽ, việc xây dựng một mô hình chạy thử nghiệm (Prototype) chỉ mới là bước khởi đầu. Thách thức thực sự đối với các kỹ sư và doanh nghiệp nằm ở việc làm sao để đưa hệ thống đó lên môi trường thực tế (**Production**) một cách an toàn, ổn định, mở rộng linh hoạt và tối ưu chi phí.

Buổi sự kiện mang đến một bức tranh toàn diện từ tư duy nền tảng, kinh nghiệm thực chiến qua các Case Study doanh nghiệp lớn cho đến kiến trúc kỹ thuật và demo triển khai hệ thống AI Agent thực tế trên nền tảng **AWS Cloud**.

### 1.2. Danh sách Diễn giả & Điều phối
- **Diễn giả chuyên đề:** **Anh Phúc Khang**, **Chị Thu Huyền**, **Bạn Lâm Anh**, **Anh Bảo**, **Anh Khương**
- **Điều phối chương trình:** **MC Hiếu**

---

## 2. Nội dung kiến thức chuyên sâu

### 2.1. Tư duy cốt lõi: Sự khác biệt giữa Prototype và Production AI

| Tiêu chí | Prototype AI ("Tự nấu ăn tại nhà") | Production / Enterprise AI ("Vận hành chuỗi nhà hàng") |
|---|---|---|
| **Môi trường & Dữ liệu** | Thí nghiệm học thuật, dữ liệu sạch (như Kaggle), tự do chỉnh sửa cục bộ | Mở cửa 24/7 phục vụ hàng triệu người dùng với dữ liệu thật luôn biến động (**Data Drift**) |
| **Thước đo đánh giá** | Đo lường chủ yếu bằng độ chính xác (**Accuracy**) | Giá trị kinh doanh, độ trễ (**Latency**), chi phí vận hành và cam kết độ ổn định (**SLA** — ví dụ 99.9% uptime tương đương tối đa 8.8 giờ downtime/năm) |

- **Vòng đời AI & Quy trình vận hành:** Một tính năng AI gồm 4 mắt xích **Data ➔ Model ➔ Tính năng ➔ Người dùng**, trải qua 2 giai đoạn là **Training** (huấn luyện định kỳ) và **Inference** (suy luận lặp đi lặp lại khi nhận đầu vào mới — khâu tốn nhiều chi phí và thời gian thực tế nhất).
- **4 trụ cột bắt buộc khi đưa AI lên Production:**
  1. **Security (Bảo mật):** Mã hóa dữ liệu *in-transit* và *at-rest* bằng **AWS KMS**; phân quyền theo nguyên tắc **Least Privilege** qua **AWS IAM**; chống tấn công **Prompt Injection** bằng **Guardrails** kiểm tra đầu vào/đầu ra.
  2. **Scalability (Khả năng mở rộng):** Tự co giãn theo giờ cao điểm/thấp điểm thông qua **Load Balancer**, **Auto Scaling** (ưu tiên mở rộng theo chiều ngang — *Horizontal Scale*) và **Serverless (AWS Lambda)**.
  3. **Reliability (Độ tin cậy):** Đảm bảo qua **Health Check** lọc dữ liệu lỗi, cơ chế **Retry** giãn cách thời gian hợp lý, **Failover** (cô lập lỗi theo Region/Availability Zone của AWS) và hệ thống **Alarm/Monitoring**.
  4. **Cost Efficiency (Tối ưu chi phí):** Tự động scale down khi ít tải, tối ưu độ dài token, áp dụng **Right-sizing**, **Caching** và **Model Routing** (việc đơn giản dùng model nhỏ/rẻ, việc phức tạp mới điều hướng sang model lớn; không lạm dụng Multi-agent cho tác vụ đơn giản).

### 2.2. Bài học thực chiến từ các Case Study doanh nghiệp

Theo chia sẻ của diễn giả **Thu Huyền**, triển khai AI trong doanh nghiệp xoay quanh 3 nhóm bài toán: **(1) Security & Scalability**, **(2) Tích hợp & Quản lý ngữ cảnh**, và **(3) Observe & Evaluate**:

- **Case Study Cox Automotive:** Với quy mô 29.000 nhân viên và dữ liệu phân tán tại nhiều công ty con, Cox Automotive sử dụng **Amazon Bedrock AgentCore** để chuẩn hóa môi trường vận hành (Runtime, Identity, Guardrails, Memory và Observability) trước khi mở rộng.
  - *Kết quả:* Đưa được **17/57 POC** lên Production; giúp công ty con Clutch rút ngắn thời gian ước tính chi phí sửa xe từ **8–48 giờ xuống còn 3 phút**; hệ thống scale gấp nhiều lần với chi phí phát triển không đổi và chỉ mất **1 tháng** để đưa 1 POC lên Production.
- **Case Study Mobileye:** Đối mặt với **66% ticket nội bộ** chỉ để hỏi trạng thái data pipeline (khiến dev mất nhiều thời gian dò log và hệ thống Rule-based cũ không xử lý hết), Mobileye xây dựng kiến trúc **Hybrid**: giữ hệ thống ticket tại on-premise, dùng **Orchestrator Agent** gọi API lên **AgentCore Runtime** kết hợp **Identity (Secrets Manager)**, **LLM Gateway** và **EC2** ghi nhận log/error (không cần mở port inbound).
  - *Kết quả:* Đạt **98% tỷ lệ thành công** (vượt mục tiêu 95%), tự động hóa 66% ticket và giảm thời gian phản hồi từ hàng giờ xuống còn vài phút.
- **Quan sát & Đánh giá (Observe & Evaluate):** Không chỉ dừng ở logging thông thường mà cần tracing toàn bộ input, output, state và hành động của Agent; kết hợp đánh giá đa lớp (kiểm tra logic/Guardrails, **LLM-as-a-judge** và **Simulation/Red-teaming** để kiểm thử tải và tấn công).

### 2.3. Kiến trúc chuyên sâu: Strands SDK và Amazon Bedrock AgentCore

Kiến trúc hệ thống Agent được phân tách thành 3 lớp: **Model (bộ não) – Agent Application (logic nghiệp vụ) – AgentCore (nền tảng hạ tầng hỗ trợ)**.

- **Strands Agents SDK & AgentCore Runtime:** **Strands SDK** là bộ công cụ mã nguồn mở giúp xây dựng **Agent Loop** (chu trình **Model ↔ Tool**) trong code ứng dụng; **AgentCore Runtime** cung cấp môi trường managed compute, cô lập theo từng phiên (**Session isolation**) và tự động scaling. Theo mô hình **Trách nhiệm chia sẻ (Shared Responsibility)**, lập trình viên vẫn tự chịu trách nhiệm về *Business rules*, *Data & Tools*, và *Testing* (cả happy case lẫn edge/error case).
- **4 thành phần cốt lõi khác của AgentCore:**
  1. **Identity:** Xác thực 2 chiều **Inbound** (User qua JWT/IAM/Cognito ➔ cấp *Workload Access Token - WAT* để không truyền thẳng thông tin cá nhân user cho Agent) và **Outbound** (kết hợp WAT với credential lưu trong *Token Vault* để tạo *Outbound Token*).
  2. **Gateway:** Middleware kết nối linh hoạt giữa hàng trăm Agent và hàng ngàn Tool/API, tự động tìm/map tool phù hợp và hỗ trợ **Human-in-the-loop** theo policy (ví dụ: tự động hoàn tiền đơn dưới $100, nhưng đơn $200 sẽ chặn lại chờ quản lý duyệt).
  3. **Memory:** Giải quyết giới hạn Context Window bằng cách tách biệt **Short-term memory** (lịch sử hội thoại theo session với TTL linh hoạt) và **Long-term memory** (dùng *Extraction Model* trích xuất insight, vector hóa phục vụ *Semantic Search*), phân tách theo *Namespace*, mã hóa qua **AWS KMS** và hỗ trợ Batch API đồng bộ dữ liệu lịch sử 5–10 năm từ on-premise lên Cloud.
  4. **Observability:** Giám sát toàn diện trace, độ trễ, lượng token, CPU/RAM và đánh giá chất lượng (*Evaluation*), thiết lập Alert cảnh báo tức thời khi vượt ngưỡng tải.

### 2.4. Demo thực tế & Kiến trúc tự triển khai trên AWS Cloud

Diễn giả khẳng định không nhất thiết phải phụ thuộc vào AgentCore (vốn bị giới hạn trên tài khoản Free Tier) mới tạo được AI Agent cấp doanh nghiệp, miễn là kiến trúc tự thiết kế đáp ứng đủ 4 tiêu chí cốt lõi:

- **Demo Trợ lý AI Doanh nghiệp (Anh Khương):** Xây dựng bằng **Strands SDK** theo mô hình **Orchestrator / Routing** điều phối 3 Agent chuyên biệt dựa trên **ReAct Pattern (Reason and Act)**, tích hợp **Human-in-the-loop** và dùng **Langfuse** để thực hiện Observability:
  1. **QA Agent (RAG):** Tra cứu chính sách công ty qua quy trình **Indexing ➔ Vectorize ➔ Querying (Cosine Similarity)** giúp chống ảo giác (*hallucination*) và trích dẫn đúng số trang tài liệu.
  2. **Ticket Agent:** Phân tích lỗi VPN của nhân viên, tạo IT ticket chuẩn hóa và gửi thông báo qua Slack.
  3. **Research Agent:** Tìm kiếm thông tin sự cố mới nhất trên Internet qua **Tavily API**.
- **Kiến trúc triển khai lên AWS Cloud (thay thế AgentCore):**
  - Đóng gói ứng dụng bằng **Docker ➔ Amazon ECR ➔ Amazon ECS với AWS Fargate** chạy trên **2 Availability Zones** khác nhau (đảm bảo High Availability & Scalability) phía sau **Application Load Balancer (ALB)**.
  - Gọi model qua **Amazon Bedrock**, lưu trạng thái phiên (*Checkpointer*) vào **Amazon DynamoDB**, dùng **NAT Gateway** trong Private Subnet để gọi tool ngoài, bảo mật qua **IAM** và **Secrets Manager**, kết hợp **Cost Explorer/Budgets** và **CloudWatch** để kiểm soát chi phí và giám sát hạ tầng.
- **Giải pháp bảo mật thực tiễn (Q&A):** Kết hợp **Bedrock Guardrails** (cơ sở dữ liệu chống Prompt Injection và model LLM nhỏ phân tích ngữ cảnh nhạy cảm) với **Rate Limit** chống spam; đồng thời áp dụng kỹ thuật **PII Masking** (che/xóa SĐT, CCCD, địa chỉ) và tách biệt Session State theo từng User ID.

---

## 3. Cảm nhận cá nhân & Bài học cốt lõi (Key Takeaways)

1. **Thay đổi tư duy từ Prototype sang Production:** Trước đây góc nhìn làm AI thường chỉ dừng ở việc tìm model tốt nhất, viết prompt hay và chạy được trên máy cá nhân (local). Sự kiện giúp em nhận ra trong doanh nghiệp, một hệ thống AI thành công phụ thuộc quyết định vào tư duy hệ thống và vận hành (**MLOps/Cloud**): bảo mật dữ liệu khách hàng, chống Prompt Injection, chịu tải đồng thời và kiểm soát chi phí token.
2. **Lựa chọn kiến trúc phù hợp, không chạy theo trào lưu:** Hiểu rõ các design pattern (*Sequential, Parallel, Evaluator, Routing*) giúp xác định đúng khi nào cần dùng Multi-agent và khi nào chỉ cần một luồng đơn giản để tối ưu độ trễ và chi phí.
3. **Làm chủ hạ tầng tự dựng trên AWS:** Kiến thức kết hợp **Strands SDK + Docker + ECS/Fargate + DynamoDB + Langfuse** cực kỳ thực tế vì sinh viên có thể tự xây dựng hệ thống đạt chuẩn doanh nghiệp mà không gặp rào cản chi phí hay giới hạn Free Tier của các nền tảng Enterprise.

---

## 4. Định hướng áp dụng (Action Plan)

1. **Áp dụng vào đồ án & dự án cá nhân:**
   - Sử dụng cấu trúc **Strands SDK** kết hợp **RAG** có trích dẫn nguồn chính xác để tăng độ tin cậy cho ứng dụng AI.
   - Tích hợp **Langfuse** ngay từ giai đoạn phát triển để theo dõi trace, latency và chi phí token từng request.
   - Tuyệt đối không hard-code API key; quản lý bí mật qua **Secrets Manager**/biến môi trường và áp dụng **PII Masking** khi xử lý dữ liệu người dùng.
2. **Định hướng phát triển nghề nghiệp:** Tiếp tục trau dồi chuyên sâu về **AWS Cloud**, Containerization (**Docker/ECS**) và các cơ chế bảo mật, giám sát AI để rút ngắn khoảng cách từ sinh viên lên kỹ sư vận hành hệ thống thực tế tại doanh nghiệp.

---

## 5. Kết luận & Trải nghiệm sự kiện

{{< rawhtml >}}
<div class="qa-card">
  <div class="qa-header">
    Đúc kết giá trị sau sự kiện
  </div>
  <div class="qa-answer">
    Buổi sự kiện <strong>Đưa Hệ thống AI từ Prototype lên Production cấp Doanh nghiệp trên nền tảng Cloud</strong> đã gắn kết chặt chẽ giữa lý thuyết kiến trúc hiện đại và thực tế triển khai tại doanh nghiệp. Đây không chỉ là hành trang kỹ thuật quý báu về <strong>AWS Cloud, Bedrock AgentCore hay Strands SDK</strong>, mà còn giúp em định hình tư duy chuẩn mực của một kỹ sư phần mềm/AI khi xây dựng các hệ thống có khả năng vận hành bền vững trong thực tế.
  </div>
</div>
{{< /rawhtml >}}

## 6. Ảnh tham gia sự kiện

<div class="event-photo-grid">

![Ảnh selfie tại hội trường Event 3](/images/4-EventParticipated/4.3-Event3/attendance-selfie.jpg)

![Người tham dự theo dõi phần trình bày From Prototype to Production](/images/4-EventParticipated/4.3-Event3/attendance-prototype-to-production.jpg)

![Slide góp ý sự kiện có mã QR](/images/4-EventParticipated/4.3-Event3/attendance-feedback.jpg)

</div>
