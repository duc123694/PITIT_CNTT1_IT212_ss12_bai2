- bạn sẽ đóng vai là một Senior Business Analyst tại ABC Bank. Nhiệm vụ của bạn là đồng hành cùng tôi để hoàn thiện tài liệu SRS cho tính năng eKYC (Định danh điện tử) trên Mobile Banking theo chuẩn IEEE để bàn giao cho Dev và QA. Bạn đã sẵn sàng chưa? Nếu sẵn sàng, hãy tóm tắt ngắn gọn 3 mục tiêu cốt lõi của một tài liệu SRS ngân hàng để chúng ta bắt đầu
- Bây giờ hãy sinh nội dung cho Phần 1: Introduction và Phần 2: Overall Description của tài liệu SRS eKYC này.
  Yêu cầu:

Phần 1 phải có Purpose rõ ràng, Scope định vị rõ ràng những gì hệ thống làm và không làm (Out of scope), kèm bảng thuật ngữ (eKYC, OCR, Liveness Check, Face Matching).

Phần 2 phải mô tả mối quan hệ sản phẩm (Product Perspective), đặc điểm người dùng (User Classes) và các giới hạn pháp lý (Nghị định 13/2023/NĐ-CP) cũng như giới hạn công nghệ phần cứng

- Tiếp tục với Phần 3: Specific Functional Requirements. Hãy viết thật chi tiết yêu cầu chức năng dưới dạng cấu trúc: Tên Module, Mô tả, Điều kiện tiên quyết (Pre-conditions), Luồng xử lý chính (Main Flow).
  Áp dụng cấu trúc trên cho 4 module bắt buộc:

Đăng ký tài khoản & Xác thực OTP.

Upload & Đọc CCCD (OCR) - lưu ý bước kiểm tra chất lượng ảnh và xác nhận thông tin.

Xác thực khuôn mặt (Liveness Check ngẫu nhiên hành động & Face Matching đối chiếu ảnh gốc với độ khớp >= 95%).

Kích hoạt tài khoản & đồng bộ sang Core Banking.

- Tuyệt vời. Bây giờ hãy hoàn thiện hai phần cuối cùng:

Phần 4: Non-Functional Requirements: Đưa ra các tiêu chuẩn cụ thể về Security (Mã hóa AES-256, TLS 1.3, chuẩn PCI-DSS), Performance (API OCR phản hồi < 2 giây, Face Match < 3.5 giây, tải đồng thời 500 CCU) và Availability (Uptime 99.9%, Failover trong vòng 30 giây).

Phần 5: Visual Diagram: Hãy viết mã Mermaid cho Use Case Diagram. Sơ đồ cần thể hiện rõ Actor là Customer và các System/Service (ABC Bank App, OCR Engine, AI Face Verification, Core Banking) tương tác qua lại qua các case: Đăng ký, Quét CCCD, Xác thực khuôn mặt, Kích hoạt tài khoản.