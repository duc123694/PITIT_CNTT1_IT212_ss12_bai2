# TÀI LIỆU ĐẶC TẢ YÊU CẦU PHẦN MỀM (SRS)
## HỆ THỐNG ĐỊNH DANH ĐIỆN TỬ (eKYC) TRÊN MOBILE BANKING - ABC BANK
**Mã tài liệu:** ABC-SRS-EKYC-01  
**Phiên bản:** v1.0  
**Ngày lập:** 2026-07-02  
**Trạng thái:** Bản dự thảo (Draft)  
**Tác giả:** Đội ngũ Business Analyst - ABC Bank

---

## PHẦN 1: GIỚI THIỆU (INTRODUCTION)

### 1.1 Mục đích (Purpose)
Tài liệu Đặc tả Yêu cầu Phần mềm (SRS) này mô tả chi tiết các yêu cầu chức năng (Functional Requirements) và phi chức năng (Non-functional Requirements) cho phân hệ Định danh điện tử (eKYC - Electronic Know Your Customer) tích hợp trên ứng dụng Mobile Banking của ABC Bank.
Tài liệu này được biên soạn theo tiêu chuẩn IEEE Std 830-1998 nhằm:
* Làm cơ sở thống nhất yêu cầu giữa Khối Vận hành (Operations), Khối Quản trị Rủi ro (Risk Management) và Khối Công nghệ Thông tin (IT).
* Cung cấp thông tin chi tiết cho Đội ngũ Phát triển (Developers) thiết kế kiến trúc hệ thống, xây dựng cơ sở dữ liệu và lập trình API.
* Cung cấp tiêu chí nghiệm thu và nền tảng cho Đội ngũ Kiểm thử (QA/QC) xây dựng kịch bản kiểm thử (Test Cases).

### 1.2 Quy ước tài liệu (Document Conventions)
* Các thuật ngữ kỹ thuật và nghiệp vụ được viết tắt theo bảng định nghĩa tại mục 1.5.
* Mức độ ưu tiên của yêu cầu được ký hiệu như sau:
    * **[Must]**: Yêu cầu bắt buộc phải có trong phiên bản đầu tiên để hệ thống hoạt động.
    * **[Should]**: Yêu cầu quan trọng nên có, giúp tăng trải nghiệm người dùng hoặc hiệu năng.
    * **[Could]**: Yêu cầu có thể triển khai sau nếu còn thời gian hoặc nguồn lực.

### 1.3 Đối tượng hướng tới và Hướng dẫn đọc (Intended Audience and Reading Suggestions)
Tài liệu này dành cho các đối tượng sau:
* **Project Manager (PM) / Product Owner (PO):** Đọc toàn bộ tài liệu để theo dõi tiến độ và quản lý phạm vi dự án.
* **Software Developers (Frontend/Backend/AI Engineer):** Đọc kỹ Phần 2 (Mô tả tổng quan) và Phần 3 (Yêu cầu chi tiết hệ thống - sẽ xây dựng tiếp theo) để thiết kế kiến trúc hệ thống và lập trình.
* **Quality Assurance (QA) / Testers:** Tập trung vào các quy tắc nghiệp vụ (Business Rules), luồng nghiệp vụ (Workflows) và Yêu cầu phi chức năng ở Phần 3 để thiết kế Test Cases.
* **Compliance & Risk Control Team:** Đọc các phần liên quan đến bảo mật thông tin và tuân thủ pháp lý ở Mục 2.5.

### 1.4 Phạm vi sản phẩm (Product Scope)

#### 1.4.1 Các hạng mục nằm trong phạm vi (In-Scope)
Hệ thống eKYC trên Mobile Banking của ABC Bank bao gồm các luồng xử lý tự động sau:
1. **Thu thập thông tin Giấy tờ tùy thân (ID Document Capture):** Hỗ trợ chụp và nhận diện các loại giấy tờ: Căn cước công dân (CCCD) mã vạch, CCCD gắn chíp, Hộ chiếu (Passport) còn hạn sử dụng.
2. **Trích xuất thông tin tự động (OCR):** Tự động nhận diện và trích xuất các trường thông tin chữ và số trên giấy tờ tùy thân với độ chính xác cao.
3. **Kiểm tra thực thể sống (Liveness Check):** Xác thực người thực hiện giao dịch là thực thể sống tại thời điểm thực tế (Active/Passive Liveness), ngăn chặn hành vi giả mạo bằng ảnh chụp, video, mặt nạ 3D hoặc deepfake.
4. **So khớp khuôn mặt (Face Matching):** So sánh ảnh chân dung chụp trực tiếp tại bước Liveness Check với ảnh trên giấy tờ tùy thân (OCR) hoặc ảnh được lưu trữ trong Chip của CCCD thông qua đầu đọc NFC trên điện thoại.
5. **Tích hợp kiểm tra danh sách đen (AML & Fraud Prevention):** Đối chiếu thông tin khách hàng với danh sách cấm vận, danh sách rửa tiền (AML) và danh sách đen nội bộ của ABC Bank.
6. **Xác thực mã OTP:** Gửi và xác thực mã OTP qua SMS hoặc Soft OTP để xác nhận số điện thoại chính chủ của khách hàng.

#### 1.4.2 Các hạng mục nằm ngoài phạm vi (Out-of-Scope)
Các chức năng sau không thuộc phạm vi giải quyết của phân hệ eKYC này và sẽ được kế thừa hoặc xử lý bởi hệ thống khác:
* **Hệ thống lõi ngân hàng (Core Banking):** Việc mở tài khoản thanh toán vật lý, cấp hạn mức tín dụng hoặc phát hành thẻ vật lý sau khi eKYC thành công sẽ do Core Banking xử lý.
* **Xác thực trực tiếp tại quầy (Face-to-Face KYC):** Các trường hợp eKYC thất bại quá số lần quy định hoặc hồ sơ bị đánh giá rủi ro cao sẽ phải chuyển hướng ra quầy giao dịch vật lý để nhân viên ngân hàng xác minh thủ công.
* **Kết nối trực tiếp Cơ sở dữ liệu Quốc gia về Dân cư (C06):** Trong giai đoạn này, hệ thống chỉ đọc dữ liệu từ Chip CCCD qua NFC và so khớp cục bộ, chưa bao gồm luồng API xác thực thời gian thực trực tiếp kết nối tới cổng C06 của Bộ Công An (sẽ triển khai ở phase sau).

### 1.5 Bảng thuật ngữ (Glossary)

| Thuật ngữ / Viết tắt | Định nghĩa đầy đủ | Mô tả chi tiết |
| :--- | :--- | :--- |
| **eKYC** | Electronic Know Your Customer | Định danh khách hàng bằng phương thức điện tử, cho phép ngân hàng xác lập mối quan hệ với khách hàng trực tuyến mà không cần gặp mặt trực tiếp. |
| **OCR** | Optical Character Recognition | Công nghệ nhận dạng ký tự quang học, dùng để chuyển đổi hình ảnh chữ viết (trên giấy tờ tùy thân) thành dữ liệu văn bản để máy tính xử lý. |
| **Liveness Check** | Kiểm tra thực thể sống | Kỹ thuật kiểm tra nhằm đảm bảo khuôn mặt thu nhận từ camera là của một con người thực sự đang tương tác thời gian thực, tránh các hình thức gian lận giả lập. |
| **Face Matching** | So khớp khuôn mặt | Thuật toán so sánh hai khuôn mặt để đưa ra tỷ lệ tương đồng (Confidence Score), từ đó xác định xem hai hình ảnh đó có phải của cùng một người hay không. |
| **NFC** | Near-Field Communication | Công nghệ giao tiếp trường gần, dùng để đọc dữ liệu sinh trắc học và thông tin cá nhân được mã hóa và lưu trữ an toàn trong chip của CCCD. |
| **AML** | Anti-Money Laundering | Quy trình và hệ thống phòng chống rửa tiền, dùng để sàng lọc danh sách khách hàng nhằm phát hiện các đối tượng rủi ro cao. |
| **NHNN** | Ngân hàng Nhà nước | Ngân hàng Nhà nước Việt Nam - Cơ quan quản lý và ban hành các quy chế nghiệp vụ ngân hàng. |

---

## PHẦN 2: MÔ TẢ TỔNG QUAN (OVERALL DESCRIPTION)

### 2.1 Bối cảnh sản phẩm (Product Perspective)
Phân hệ eKYC là một cấu phần cốt lõi thuộc hệ sinh thái ứng dụng Mobile Banking của ABC Bank. Hệ thống tương tác với các thành phần khác theo sơ đồ ngữ cảnh dưới đây:

```mermaid
graph TD
    User([Khách hàng sử dụng Mobile App]) -->|1. Cung cấp Giấy tờ & Khuôn mặt| MobileApp[Mobile Banking App Android/iOS]
    MobileApp -->|2. Gửi ảnh/Dữ liệu NFC| eKYCGateway[eKYC API Gateway - Backend]
    
    subgraph ABC Bank Backend System
        eKYCGateway -->|3. Yêu cầu OCR/Face Match| AIService[AI Processing Engine OCR/Liveness/FaceMatch]
        eKYCGateway -->|4. Sàng lọc AML| AMLSystem[AML & Fraud Detection System]
        eKYCGateway -->|5. Tạo tài khoản/Thông tin| CoreBanking[Core Banking System]
    end

    subgraph External Systems
        MobileApp -->|Đọc thông tin Chip| CCCDChip[Chip CCCD của Khách hàng via NFC]
        eKYCGateway -.->|Xác thực OTP| SMSGateway[SMS Gateway / Telecom Providers]
    end
```

* **Mối quan hệ hệ thống:** Phân hệ eKYC nhận dữ liệu đầu vào (hình ảnh, video, dữ liệu NFC) từ thiết bị di động của khách hàng, điều phối qua API Gateway đến công cụ xử lý AI để nhận diện, đối chiếu với hệ thống AML, và cuối cùng gửi thông tin định danh hợp lệ sang Core Banking để tạo hồ sơ khách hàng (CIF) trực tuyến.

### 2.2 Đặc điểm người dùng (User Classes and Characteristics)
Hệ thống eKYC phục vụ trực tiếp các nhóm đối tượng sau:

1. **Khách hàng cá nhân (End Users):**
    * **Đặc điểm:** Là các cá nhân muốn mở tài khoản ngân hàng trực tuyến qua Mobile App. Độ tuổi đa dạng (từ 15 tuổi trở lên), trình độ công nghệ từ cơ bản đến nâng cao.
    * **Yêu cầu hành vi:** Mong muốn quy trình nhanh gọn (dưới 2 phút), hướng dẫn rõ ràng, giao diện trực quan và phản hồi lỗi tức thì (ví dụ: thông báo ảnh mờ, thiếu ánh sáng).
2. **Kiểm soát viên eKYC (Back-office Operations / Compliance Officers):**
    * **Đặc điểm:** Nhân viên phòng Vận hành/Tuân thủ của ABC Bank, có chuyên môn nghiệp vụ về kiểm soát rủi ro và xác minh danh tính.
    * **Yêu cầu hành vi:** Sử dụng hệ thống quản trị (Admin Portal) để hậu kiểm các hồ sơ eKYC bị nghi ngờ (trạng thái Pending Approval), phê duyệt hoặc từ chối các case đặc biệt.

### 2.3 Giới hạn thiết kế và triển khai (Design and Implementation Constraints)

#### 2.3.1 Ràng buộc Pháp lý (Legal Constraints)
Hệ thống eKYC của ABC Bank bắt buộc phải tuân thủ nghiêm ngặt các quy định pháp lý hiện hành tại Việt Nam:
1. **Nghị định 13/2023/NĐ-CP về Bảo vệ dữ liệu cá nhân:**
    * **Yêu cầu tuân thủ:** Hệ thống phải thu thập sự đồng ý rõ ràng của khách hàng (Consent Form) trước khi thu thập hình ảnh chân dung, dữ liệu sinh trắc học và thông tin CCCD.
    * **Lưu trữ dữ liệu:** Toàn bộ dữ liệu cá nhân nhạy cảm (dữ liệu sinh trắc học, ảnh chụp CCCD) phải được mã hóa khi truyền tải (in transit) và khi lưu trữ (at rest). Nghiêm cấm chia sẻ thông tin này cho bên thứ ba khi chưa có sự đồng ý của khách hàng.
    * **Quyền của chủ thể dữ liệu:** Hệ thống phải hỗ trợ các cơ chế cho phép khách hàng yêu cầu kiểm tra hoặc yêu cầu xóa dữ liệu (nếu phù hợp với quy định của Luật Ngân hàng).
2. **Thông tư số 16/2020/TT-NHNN của Ngân hàng Nhà nước:**
    * Quy định về việc mở và sử dụng tài khoản thanh toán bằng phương thức điện tử.
    * Yêu cầu lưu trữ đầy đủ các thông tin định danh, file âm thanh/hình ảnh/video ghi hình khách hàng trong quá trình eKYC phục vụ công tác thanh tra, kiểm tra.
    * Thiết lập hạn mức giao dịch đối với tài khoản mở bằng eKYC (tối đa 100 triệu đồng/tháng/khách hàng) cho đến khi khách hàng hoàn tất xác minh trực tiếp tại quầy.

#### 2.3.2 Ràng buộc Công nghệ và Phần cứng (Technology & Hardware Constraints)
Hệ thống bị giới hạn bởi năng lực thiết bị di động của người dùng cuối:
1. **Camera thiết bị:**
    * Camera trước và sau của điện thoại phải có độ phân giải tối thiểu từ **5.0 Megapixels** trở lên, có tính năng lấy nét tự động (Autofocus) để đảm bảo chất lượng ảnh chụp giấy tờ rõ nét, không bị nhòe.
2. **Công nghệ NFC (Near-Field Communication):**
    * Để thực hiện luồng eKYC nâng cao (đọc dữ liệu Chip CCCD), thiết bị của người dùng bắt buộc phải hỗ trợ NFC.
    * **Yêu cầu hệ điều hành:** iPhone hỗ trợ NFC (từ iPhone 7 trở lên, hệ điều hành iOS 13.0 trở lên); Thiết bị Android hỗ trợ NFC (hệ điều hành Android 8.0 trở lên).
    * **Hạn chế phần cứng:** Tốc độ đọc NFC phụ thuộc vào vị trí đặt ăng-ten NFC trên từng dòng máy và độ dày của ốp lưng điện thoại.
3. **Môi trường Mạng & Băng thông:**
    * Quy trình eKYC yêu cầu truyền tải các tệp tin hình ảnh dung lượng lớn và luồng dữ liệu video ngắn (để kiểm tra Liveness).
    * Băng thông mạng yêu cầu tối thiểu là kết nối **3G/4G ổn định** hoặc **Wifi có tốc độ upload tối thiểu 1.5 Mbps**. Nếu mạng yếu, hệ thống phải tự động tối ưu hóa nén ảnh hoặc cảnh báo người dùng trước khi gửi yêu cầu lên máy chủ.

### 2.4 Giả định và Phụ thuộc (Assumptions and Dependencies)
* **Giả định:** Người dùng cuối sở hữu giấy tờ tùy thân còn giá trị pháp lý, không bị rách nát, tẩy xóa hay che khuất thông tin.
* **Phụ thuộc:**
    * Dịch vụ gửi SMS OTP hoạt động ổn định từ các nhà mạng viễn thông tại Việt Nam (Viettel, Mobifone, Vinaphone,...).
    * Thư viện SDK sinh trắc học bên thứ ba (nếu có sử dụng) hoạt động ổn định trên cả hai hệ điều hành iOS và Android.

---

## PHẦN 3: YÊU CẦU CHỨC NĂNG CHI TIẾT (SPECIFIC FUNCTIONAL REQUIREMENTS)

### 3.1 Module 1: Đăng ký tài khoản & Xác thực OTP
* **Tên Module:** Đăng ký tài khoản & Xác thực OTP (Account Registration & OTP Verification).
* **Mô tả:**
  Cho phép người dùng khởi tạo quy trình mở tài khoản bằng cách cung cấp số điện thoại. Hệ thống thực hiện gửi mã OTP để xác thực số điện thoại chính chủ và còn hoạt động trước khi tiếp tục các bước định danh eKYC tiếp theo.
* **Điều kiện tiên quyết (Pre-conditions):**
    1. Người dùng đã cài đặt ứng dụng Mobile Banking của ABC Bank trên thiết bị di động có kết nối Internet.
    2. Thiết bị di động của người dùng đang trong vùng phủ sóng viễn thông ổn định để nhận tin nhắn SMS chứa mã OTP.
* **Luồng xử lý chính (Main Flow):**
    1. Khách hàng mở ứng dụng Mobile Banking, chọn chức năng **"Mở tài khoản trực tuyến (eKYC)"**.
    2. Hệ thống hiển thị màn hình nhập thông tin đăng ký ban đầu bao gồm: **Số điện thoại** và hộp kiểm đồng ý điều khoản sử dụng dịch vụ (bao gồm Bản đồng ý xử lý dữ liệu cá nhân theo Nghị định 13/2023/NĐ-CP).
    3. Khách hàng nhập số điện thoại và nhấn chọn đồng ý với điều khoản sử dụng.
    4. Hệ thống kiểm tra tính hợp lệ của số điện thoại:
        * Định dạng số điện thoại Việt Nam (10 chữ số, có các đầu số hợp lệ của các nhà mạng tại Việt Nam).
        * Số điện thoại chưa từng tồn tại trên cơ sở dữ liệu khách hàng hiện tại của ABC Bank.
    5. Hệ thống gọi API sang SMS Gateway để yêu cầu gửi một mã OTP gồm 6 chữ số ngẫu nhiên về số điện thoại vừa đăng ký. Thời hạn hiệu lực của mã OTP là **120 giây (2 phút)**.
    6. Hệ thống chuyển hướng màn hình sang giao diện nhập mã OTP, hiển thị đồng hồ đếm ngược thời gian hiệu lực (Countdown timer).
    7. Khách hàng nhận được tin nhắn SMS chứa mã OTP và nhập mã OTP này vào ứng dụng.
    8. Hệ thống xác thực mã OTP do khách hàng nhập:
        * Nếu mã OTP hợp lệ và còn hiệu lực: Hệ thống ghi nhận số điện thoại đã được xác thực thành công và tự động chuyển tiếp sang **Module 2: Đọc CCCD (OCR)**.
        * Nếu mã OTP không hợp lệ hoặc đã hết hạn: Hệ thống hiển thị thông báo lỗi tương ứng và cho phép khách hàng nhấn nút "Gửi lại OTP" (nút này chỉ sáng lên sau khi đồng hồ đếm ngược trở về 0).
* **Quy tắc nghiệp vụ & Ngoại lệ (Business Rules & Exception Flows):**
    * *Giới hạn gửi lại OTP:* Khách hàng chỉ được phép yêu cầu gửi lại OTP tối đa **3 lần liên tiếp** trong 1 phiên giao dịch đăng ký. Nếu vượt quá số lần quy định, số điện thoại này sẽ bị tạm khóa đăng ký trên hệ thống trong **24 giờ**.
    * *OTP không khớp:* Hệ thống chỉ cho phép nhập sai mã OTP tối đa **5 lần**. Nếu nhập sai quá 5 lần, phiên đăng ký hiện tại sẽ bị hủy bỏ, khách hàng phải thực hiện lại quy trình từ đầu.

### 3.2 Module 2: Upload & Đọc CCCD (OCR)
* **Tên Module:** Chụp ảnh và Trích xuất thông tin Căn cước công dân (OCR Processing).
* **Mô tả:**
  Hệ thống hướng dẫn khách hàng chụp ảnh mặt trước và mặt sau của Căn cước công dân (CCCD). Sau đó, hệ thống sử dụng thuật toán AI kiểm tra chất lượng ảnh để ngăn chặn lỗi mờ, lóa, mất góc hoặc giả mạo ảnh chụp. Khi ảnh đạt chuẩn, hệ thống tự động trích xuất dữ liệu bằng công nghệ OCR và hiển thị lại thông tin để khách hàng kiểm tra và xác nhận.
* **Điều kiện tiên quyết (Pre-conditions):**
    1. Số điện thoại đăng ký đã được xác thực OTP thành công ở **Module 1**.
    2. Ứng dụng đã được người dùng cấp quyền truy cập Camera của thiết bị.
* **Luồng xử lý chính (Main Flow):**
    1. Hệ thống hiển thị giao diện hướng dẫn chụp ảnh giấy tờ (mẹo đặt thẻ nằm trong khung hình, chụp ở nơi đủ sáng, không chụp lóa đèn flash, không chụp từ bản photocopy).
    2. Khách hàng đưa mặt trước CCCD vào khung định vị trên camera và nhấn chụp.
    3. Hệ thống gửi ảnh lên AI Processing Engine để tiến hành kiểm tra chất lượng ảnh (Quality Check):
        * *Độ mờ/nhòe (Blur):* Ảnh phải có độ chi tiết rõ ràng, không bị rung tay.
        * *Lóa sáng (Glare):* Ảnh không bị phản chiếu ánh sáng mạnh che mất thông tin hoặc ảnh chân dung gốc.
        * *Cắt góc (Crop/Obstruction):* Bốn góc của CCCD phải nằm hoàn toàn bên trong khung ảnh chụp.
        * *Giả mạo (Anti-spoofing):* Ảnh chụp phải là thẻ CCCD vật lý thực tế, không chấp nhận việc chụp từ màn hình thiết bị khác hoặc chụp bản in photocopy đen trắng.
    4. Nếu ảnh mặt trước không đạt chất lượng: Hệ thống hiển thị thông báo lỗi chi tiết (ví dụ: *"Ảnh bị lóa sáng ở góc trên bên trái, vui lòng đổi góc chụp và thử lại"*) và yêu cầu khách hàng chụp lại mặt trước.
    5. Nếu ảnh mặt trước đạt chất lượng: Hệ thống lưu tạm thời ảnh mặt trước và hiển thị hướng dẫn chụp mặt sau CCCD.
    6. Khách hàng thực hiện chụp mặt sau CCCD. Hệ thống lặp lại bước kiểm tra chất lượng ảnh ở Bước 3.
    7. Nếu cả 2 mặt ảnh chụp đạt chuẩn, hệ thống gửi dữ liệu ảnh đến công cụ OCR để tự động nhận dạng và trích xuất các thông tin sau:
        * *Mặt trước:* Số CCCD, Họ và tên, Ngày sinh, Giới tính, Quốc tịch, Quê quán, Nơi thường trú, Ngày hết hạn.
        * *Mặt sau:* Đặc điểm nhân dạng, Ngày cấp, Nơi cấp (Cục Cảnh sát Quản lý hành chính về trật tự xã hội).
    8. Hệ thống hiển thị màn hình "Xác nhận thông tin cá nhân", tự động điền các trường dữ liệu trích xuất được từ bước OCR vào các ô tương ứng để khách hàng đối chiếu với thẻ vật lý của họ.
    9. Khách hàng tiến hành rà soát thông tin:
        * Đối với các trường thông tin cố định nhạy cảm (Số CCCD, Họ tên, Ngày sinh, Ngày cấp): Hệ thống khóa hiển thị (chỉ đọc), không cho phép khách hàng chỉnh sửa trực tiếp. Nếu phát hiện sai sót do OCR nhận diện nhầm, khách hàng phải nhấn nút **"Chụp lại giấy tờ"** để hệ thống OCR lại.
        * Đối với các trường thông tin thay đổi (Địa chỉ thường trú, Nghề nghiệp hiện tại, Email liên hệ): Hệ thống cho phép khách hàng chỉnh sửa hoặc điền thêm thông tin còn thiếu.
    10. Khách hàng nhấn nút **"Xác nhận và Tiếp tục"** để hệ thống lưu hồ sơ OCR tạm thời và chuyển sang **Module 3**.

### 3.3 Module 3: Xác thực khuôn mặt (Liveness Check & Face Matching)
* **Tên Module:** Xác thực sinh trắc học khuôn mặt (Liveness Detection & Face Matching).
* **Mô tả:**
  Hệ thống thực hiện xác thực sinh trắc học để đảm bảo người đăng ký là thực thể sống bằng cách yêu cầu thực hiện chuỗi hành động ngẫu nhiên (Liveness Check). Tiếp theo, hệ thống thực hiện đối chiếu khuôn mặt (Face Matching) giữa ảnh chụp trực tiếp từ liveness với ảnh chân dung trên CCCD đã quét ở Module 2 (yêu cầu độ trùng khớp tối thiểu >= 95% để tự động duyệt).
* **Điều kiện tiên quyết (Pre-conditions):**
    1. Hồ sơ thông tin cá nhân và hình ảnh CCCD đã được xác nhận thành công ở **Module 2**.
    2. Người dùng đứng trước camera trước trong điều kiện đủ ánh sáng, không bị che khuôn mặt bởi kính râm, mũ hoặc khẩu trang.
* **Luồng xử lý chính (Main Flow):**
    1. Hệ thống hiển thị màn hình hướng dẫn xác thực khuôn mặt (giữ điện thoại thẳng đứng ngang tầm mắt, đưa mặt vào giữa vòng tròn định vị, giữ khoảng cách từ 30-40cm).
    2. Khách hàng đưa mặt vào khung hình hình oval hiển thị trên màn hình.
    3. Hệ thống kích hoạt quy trình **Liveness Check ngẫu nhiên hành động (Interactive Liveness)**:
        * Hệ thống tự động phát ra chỉ dẫn ngẫu nhiên yêu cầu khách hàng thực hiện tuần tự 2 trong số các hành động sau:
            * *Hành động A:* Quay đầu sang trái 30 độ và quay lại giữa.
            * *Hành động B:* Quay đầu sang phải 30 độ và quay lại giữa.
            * *Hành động C:* Nháy mắt liên tiếp 2 lần.
            * *Hành động D:* Mỉm cười nhẹ.
        * Camera trước ghi hình và thuật toán AI tiến hành phân tích từng khung hình (Frame-by-frame) để kiểm tra xem khách hàng có thực hiện đúng chỉ dẫn và hành vi đó có phải là của người thật tại thời gian thực hay không (phòng tránh giả mạo bằng video deepfake, ảnh in hoặc mặt nạ silicon).
    4. Nếu kiểm tra Liveness thất bại: Hệ thống báo lỗi và cho phép thực hiện lại (tối đa 3 lần).
    5. Nếu kiểm tra Liveness thành công: Hệ thống tự động chụp và trích xuất 01 ảnh chân dung rõ nét nhất từ luồng video liveness để làm ảnh chân dung gốc của khách hàng.
    6. Hệ thống thực hiện quy trình **Face Matching (So khớp khuôn mặt)**:
        * Hệ thống gửi ảnh chân dung vừa trích xuất và ảnh chân dung trên CCCD đã OCR ở Module 2 sang AI Engine để thực hiện so sánh đối chiếu đặc điểm sinh trắc học khuôn mặt.
        * AI Engine tính toán độ tương đồng sinh học và trả về điểm phần trăm trùng khớp (Confidence Score).
    7. Hệ thống đối chiếu kết quả theo các ngưỡng nghiệp vụ quy định:
        * **Trường hợp 1 (Tự động duyệt):** Nếu điểm trùng khớp **>= 95%**, hệ thống đánh giá khách hàng trùng khớp hoàn toàn, lưu trạng thái xác thực là **"Passed"** và tự động chuyển sang **Module 4: Kích hoạt tài khoản**.
        * **Trường hợp 2 (Chuyển hậu kiểm thủ công):** Nếu điểm trùng khớp nằm trong khoảng **từ 80% đến dưới 95%**, hệ thống chuyển trạng thái hồ sơ eKYC thành **"Pending Approval"** (Chờ hậu kiểm từ kiểm soát viên ở Back-office) để quyết định sau, đồng thời hiển thị thông báo khách hàng chờ phê duyệt trong vòng tối đa 15 phút.
        * **Trường hợp 3 (Từ chối):** Nếu điểm trùng khớp **< 80%**, hệ thống đánh giá xác thực khuôn mặt thất bại, chuyển trạng thái hồ sơ thành **"Failed"** và hiển thị thông báo lỗi yêu cầu đăng ký lại hoặc ra quầy giao dịch gần nhất của ngân hàng để định danh trực tiếp.

### 3.4 Module 4: Kích hoạt tài khoản & Đồng bộ Core Banking
* **Tên Module:** Kích hoạt tài khoản eKYC & Đồng bộ dữ liệu Core Banking (Account Activation & Core Sync).
* **Mô tả:**
  Thực hiện các bước kiểm tra tuân thủ phòng chống rửa tiền (AML), gửi yêu cầu tạo mã CIF và kích hoạt tài khoản thanh toán trên hệ thống Core Banking của ngân hàng, đồng thời tạo thông tin đăng nhập và thông báo tài khoản cho khách hàng.
* **Điều kiện tiên quyết (Pre-conditions):**
    1. Module 3 (Xác thực khuôn mặt) đã được xác nhận thành công (Trạng thái eKYC đạt "Passed" hoặc đã được kiểm soát viên phê duyệt thủ công từ trạng thái "Pending Approval").
    2. Kết nối API kết nối đến hệ thống Core Banking và Hệ thống AML hoạt động bình thường.
* **Luồng xử lý chính (Main Flow):**
    1. eKYC Gateway gửi thông tin định danh cá nhân của khách hàng (Họ tên, số CCCD, ngày sinh) đến hệ thống **AML & Fraud Detection System** của ABC Bank để thực hiện sàng lọc danh sách đen (Blacklist/Sanction list/PEP).
    2. Hệ thống nhận phản hồi kiểm tra AML:
        * *Nếu trùng khớp danh sách đen (AML Hit):* Hệ thống từ chối đăng ký, chuyển trạng thái hồ sơ thành **"Rejected-AML"** và lưu log chi tiết gửi đến bộ phận Compliance của Ngân hàng. Hiển thị thông báo trên ứng dụng cho khách hàng biết giao dịch chưa thể hoàn thành và đề nghị liên hệ Hotline để được hỗ trợ.
        * *Nếu không trùng khớp (AML Clear):* Hệ thống tiếp tục quy trình kích hoạt.
    3. eKYC Gateway tự động mã hóa gói hồ sơ khách hàng (bao gồm thông tin cá nhân, ảnh CCCD 2 mặt, ảnh chân dung liveness, kết quả chấm điểm Face Matching) theo chuẩn mã hóa AES-256 và gửi yêu cầu tạo tài khoản đến hệ thống **Core Banking**.
    4. Core Banking thực hiện xử lý nghiệp vụ:
        * Kiểm tra số CCCD trên cơ sở dữ liệu hệ thống để tránh trùng lặp thông tin khách hàng cũ.
        * Tạo mã khách hàng duy nhất (**Mã CIF**) trên Core Banking.
        * Mở **Tài khoản thanh toán** mới cho khách hàng với số tài khoản được tạo tự động theo dải số được cấu hình riêng cho sản phẩm eKYC.
        * Đăng ký số điện thoại của khách hàng làm số điện thoại nhận thông báo biến động số dư và số điện thoại liên kết ứng dụng.
        * Thiết lập hạn mức giao dịch trực tuyến ban đầu áp dụng cho tài khoản eKYC (tối đa 100 triệu VNĐ/tháng theo Thông tư 16 của NHNN).
    5. Core Banking gửi phản hồi thành công chứa Số CIF và Số tài khoản thanh toán về eKYC Gateway.
    6. Hệ thống tạo tài khoản người dùng ứng dụng Mobile Banking:
        * *Tên đăng nhập (Username):* Mặc định là Số điện thoại đã xác thực ở Module 1.
        * *Mật khẩu khởi tạo:* Được sinh ngẫu nhiên và gửi bảo mật qua tin nhắn SMS/Email của khách hàng.
    7. Hệ thống cập nhật trạng thái hồ sơ eKYC thành công tuyệt đối (**"Active"**).
    8. Ứng dụng hiển thị màn hình chúc mừng **"Mở tài khoản thành công"** trực quan, bao gồm: Họ tên khách hàng, Số tài khoản thanh toán mới, Tên chi nhánh quản lý tài khoản và nút "Đăng nhập ngay". Yêu cầu bắt buộc người dùng thay đổi mật khẩu trong lần đăng nhập đầu tiên để đảm bảo an toàn.

---

## PHẦN 4: YÊU CẦU PHI CHỨC NĂNG (NON-FUNCTIONAL REQUIREMENTS)

### 4.1 Yêu cầu Bảo mật (Security Requirements)
1. **Mã hóa dữ liệu (Encryption):**
    * *Dữ liệu truyền tải (In-transit):* Tất cả các kết nối mạng API giữa ứng dụng Mobile App và hệ thống Backend phải bắt buộc sử dụng giao thức mã hóa an toàn **TLS 1.3** kết hợp HTTPS.
    * *Dữ liệu lưu trữ (At-rest):* Toàn bộ dữ liệu cá nhân nhạy cảm của khách hàng (ảnh chụp CCCD, ảnh chân dung sinh trắc học, dữ liệu OCR thô) khi lưu trữ tại Database của ngân hàng phải được mã hóa bằng thuật toán mã hóa đối xứng **AES-256**.
2. **Tuân thủ Tiêu chuẩn ngành (Compliance Standards):**
    * Hệ thống phải tuân thủ nghiêm ngặt chuẩn bảo mật dữ liệu thẻ thanh toán **PCI-DSS (Payment Card Industry Data Security Standard)** nhằm ngăn ngừa rủi ro rò rỉ dữ liệu hoặc xâm nhập hệ thống trái phép.
    * Dữ liệu sinh trắc học khuôn mặt thu thập trong quá trình eKYC tuyệt đối không được phép lưu trữ cục bộ trên thiết bị của khách hàng (Client device). Thiết bị chỉ đóng vai trò ghi nhận thông tin tạm thời và đẩy dữ liệu lên máy chủ xử lý tập trung được bảo vệ sau tường lửa.
3. **Bảo mật API (API Security):**
    * Sử dụng cơ chế xác thực và phân quyền dựa trên mã thông báo ngắn hạn (**JWT - JSON Web Token**) có ký số và hết hạn sau 15 phút.
    * Thực hiện cơ chế **SSL Pinning** trên ứng dụng di động để ngăn chặn các cuộc tấn công bắt gói tin trung gian (Man-in-the-Middle).

### 4.2 Yêu cầu Hiệu năng (Performance Requirements)
1. **Thời gian phản hồi dịch vụ (Response Time):**
    * *API trích xuất thông tin (OCR API):* Thời gian từ lúc ứng dụng gửi ảnh CCCD lên server đến khi trả về kết quả OCR điền sẵn trên form phải dưới **2.0 giây** trong điều kiện kết nối mạng chuẩn.
    * *API So khớp khuôn mặt (Face Matching API):* Thời gian xử lý kiểm tra Liveness và so sánh đối chiếu đặc điểm sinh học khuôn mặt phải dưới **3.5 giây**.
2. **Khả năng chịu tải (Concurrency & Scalability):**
    * Hệ thống phải đáp ứng khả năng tải đồng thời tối thiểu là **500 CCU** (Concurrent Users - 500 người dùng thực hiện eKYC đồng thời) tại cùng một thời điểm trong khung giờ cao điểm mà không gặp hiện tượng treo dịch vụ hay làm thời gian phản hồi vượt quá 1.5 lần mức quy định thông thường.
    * Hệ thống Backend có khả năng tự động co giãn (Auto-scaling) dựa trên tài nguyên CPU/RAM tiêu thụ thực tế của cụm dịch vụ AI Engine.

### 4.3 Yêu cầu Độ tin cậy & Khả năng sẵn sàng (Reliability & Availability Requirements)
1. **Tỷ lệ sẵn sàng (Uptime):**
    * Dịch vụ eKYC trên hệ thống Mobile Banking phải đảm bảo tỷ lệ sẵn sàng hoạt động tối thiểu là **99.9%** hàng tháng (tương đương với thời gian gián đoạn tích lũy không vượt quá 43 phút trong 1 tháng).
2. **Thời gian tự phục hồi (Failover Time):**
    * Hệ thống được cấu hình dự phòng nóng (Active-Active / Multi-Region deployment).
    * Khi xảy ra sự cố đột ngột ở máy chủ chính (lỗi phần cứng, mất kết nối mạng cục bộ), cơ chế tự động chuyển mạch (**Failover**) phải kích hoạt và định tuyến toàn bộ yêu cầu sang cụm máy chủ dự phòng trong vòng tối đa **30 giây** để đảm bảo quá trình đăng ký của khách hàng không bị gián đoạn.

---

## PHẦN 5: BIỂU ĐỒ TRỰC QUAN (VISUAL DIAGRAMS)

### 5.1 Use Case Diagram (Biểu đồ ca sử dụng)
Sơ đồ dưới đây mô tả sự tương tác giữa Khách hàng (Customer) với ứng dụng Mobile Banking của ABC Bank và các hệ thống dịch vụ xử lý nền (OCR Engine, AI Face Verification, Core Banking) trong suốt quy trình eKYC:

```mermaid
graph LR
    %% Actors
    Customer((Khách hàng))
    
    %% System Boundary
    subgraph ABC_Mobile_Banking_App ["Hệ thống Mobile Banking (ABC Bank)"]
        UC1(UC1: Đăng ký & Xác thực OTP)
        UC2(UC2: Chụp & Quét OCR CCCD)
        UC3(UC3: Xác thực khuôn mặt Liveness & Face Match)
        UC4(UC4: Kích hoạt tài khoản & Đồng bộ Core)
        
        %% Relationships within app
        UC1 -.->|include| UC2
        UC2 -.->|include| UC3
        UC3 -.->|include| UC4
    end

    %% External / Backend Services
    subgraph Backend_Services ["Dịch vụ xử lý Backend"]
        SMS_Service[SMS Gateway Provider]
        OCR_Service[OCR AI Engine]
        Face_Service[AI Face Verification Service]
        Core_System[Core Banking System]
    end

    %% Interactions
    Customer -->|1. Nhập SĐT & OTP| UC1
    Customer -->|2. Chụp CCCD| UC2
    Customer -->|3. Thực hiện Liveness| UC3
    Customer -->|4. Nhận thông tin tài khoản| UC4

    UC1 -->|Gửi SMS OTP| SMS_Service
    UC2 -->|Gửi ảnh để phân tích| OCR_Service
    UC3 -->|So khớp khuôn mặt| Face_Service
    UC4 -->|Tạo mã CIF & Tài khoản| Core_System

    %% Styling
    classDef actor fill:#f9f,stroke:#333,stroke-width:2px;
    classDef usecase fill:#e1f5fe,stroke:#0288d1,stroke-width:2px;
    classDef service fill:#fff9c4,stroke:#fbc02d,stroke-width:2px;
    
    class Customer actor;
    class UC1,UC2,UC3,UC4 usecase;
    class SMS_Service,OCR_Service,Face_Service,Core_System service;
```