**TÀI LIỆU KẾT QUẢ PHÂN TÍCH NGHIỆP VỤ**

**Quy trình mở tài khoản ngân hàng trực tuyến eKYC**

*Dự án: Mở tài khoản ngân hàng trực tuyến eKYC - ABC Bank*

| **Thông tin**      | **Nội dung**                                                                                                                    |
|--------------------|---------------------------------------------------------------------------------------------------------------------------------|
| Tên bài tập        | Bài tập 01: Phân tích yêu cầu nghiệp vụ mở tài khoản ngân hàng trực tuyến eKYC bằng Prompt                                      |
| Vai trò phân tích  | Senior Business Analyst - 10 năm kinh nghiệm trong lĩnh vực FinTech/Ngân hàng số                                                |
| Mục tiêu nghiệp vụ | Số hóa hoàn toàn quy trình mở tài khoản, hướng đến Zero manual operation                                                        |
| Phạm vi tài liệu   | Actors, Business Flow, Functional Requirements, Non-Functional Requirements, Assumptions & Business Rules, User Story, Use Case |

*Ngày lập tài liệu: 01/07/2026*

# MỤC LỤC

> 1\. Bối cảnh và mục tiêu hệ thống
>
> 2\. Actors - Các tác nhân tham gia hệ thống
>
> 3\. Business Flow - Luồng nghiệp vụ
>
> 4\. Functional Requirements - Yêu cầu chức năng
>
> 5\. Non-Functional Requirements - Yêu cầu phi chức năng
>
> 6\. Assumptions & Business Rules - Giả định và quy tắc nghiệp vụ
>
> 7\. User Story
>
> 8\. Use Case
>
> 9\. Kết luận

# 1. Bối cảnh và mục tiêu hệ thống

**ABC Bank** muốn số hóa hoàn toàn quy trình mở tài khoản/thẻ ngân hàng
thông qua ứng dụng di động. Thay vì khách hàng phải đến quầy giao dịch,
toàn bộ quá trình định danh, xác thực giấy tờ, xác thực khuôn mặt, đối
chiếu dữ liệu và cấp số tài khoản sẽ được thực hiện trực tuyến.

**Mục tiêu cốt lõi của ngân hàng là “Zero manual operation”**, tức là
giảm tối đa sự can thiệp thủ công của giao dịch viên, tăng tốc độ mở tài
khoản, giảm chi phí vận hành và nâng cao trải nghiệm khách hàng.

## Mục tiêu nghiệp vụ chính

- Cho phép khách hàng mở tài khoản mọi lúc, mọi nơi trên mobile app.

- Tự động hóa các bước định danh và xác thực khách hàng bằng eKYC.

- Tích hợp với Core Banking để tạo CIF và số tài khoản tự động.

- Giảm tỷ lệ hồ sơ cần giao dịch viên xử lý thủ công.

- Đảm bảo bảo mật dữ liệu cá nhân, dữ liệu giấy tờ và dữ liệu sinh trắc
  học.

# 2. Actors - Các tác nhân tham gia hệ thống

| **Actor**                  | **Mô tả vai trò**                                                                                     |
|----------------------------|-------------------------------------------------------------------------------------------------------|
| Khách hàng cá nhân         | Người tải ứng dụng, đăng ký thông tin, chụp CCCD, quét khuôn mặt và yêu cầu mở tài khoản.             |
| Mobile Banking App         | Kênh giao tiếp chính giữa khách hàng và ngân hàng.                                                    |
| eKYC System                | Hệ thống xử lý định danh điện tử, OCR giấy tờ, kiểm tra khuôn mặt và xác minh dữ liệu.                |
| OCR Service                | Dịch vụ trích xuất thông tin từ ảnh CCCD như họ tên, ngày sinh, số CCCD, địa chỉ, ngày cấp.           |
| Liveness Detection Service | Dịch vụ kiểm tra khuôn mặt thật, chống giả mạo bằng ảnh, video, deepfake hoặc mặt nạ.                 |
| Face Matching Service      | Dịch vụ so khớp khuôn mặt khách hàng với ảnh trên CCCD.                                               |
| Core Banking System        | Hệ thống lõi ngân hàng, nơi tạo hồ sơ khách hàng, CIF và số tài khoản.                                |
| AML/Fraud Detection System | Hệ thống kiểm tra rủi ro gian lận, danh sách đen và phòng chống rửa tiền.                             |
| Notification Service       | Gửi OTP, thông báo kết quả đăng ký, thông báo tài khoản được cấp hoặc bị từ chối.                     |
| Admin/Operation Team       | Chỉ tham gia trong các trường hợp ngoại lệ, lỗi hệ thống hoặc hồ sơ cần kiểm tra nâng cao.            |
| External Data Provider     | Bên thứ ba hoặc cơ sở dữ liệu định danh hỗ trợ đối chiếu thông tin khách hàng nếu ngân hàng tích hợp. |

# 3. Business Flow - Luồng nghiệp vụ từng bước

| **Bước** | **Tên bước**                           | **Mô tả nghiệp vụ**                                                                                                                 |
|----------|----------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| Bước 1   | Khách hàng tải và mở ứng dụng ABC Bank | Khách hàng tải app từ App Store/Google Play và chọn chức năng “Mở tài khoản trực tuyến”.                                            |
| Bước 2   | Nhập thông tin cơ bản                  | Khách hàng nhập số điện thoại, email, họ tên, ngày sinh, mã giới thiệu nếu có và đồng ý điều khoản xử lý dữ liệu cá nhân.           |
| Bước 3   | Xác thực OTP                           | Hệ thống gửi OTP về số điện thoại. Khách hàng nhập OTP để xác minh số điện thoại.                                                   |
| Bước 4   | Chụp ảnh hai mặt CCCD                  | Khách hàng chụp mặt trước và mặt sau CCCD. Hệ thống kiểm tra chất lượng ảnh như độ nét, ánh sáng, đầy đủ góc và không bị che khuất. |
| Bước 5   | OCR và trích xuất dữ liệu CCCD         | Hệ thống tự động đọc thông tin CCCD, hiển thị lại cho khách hàng kiểm tra và xác nhận.                                              |
| Bước 6   | Quét khuôn mặt và kiểm tra Liveness    | Khách hàng quét khuôn mặt theo hướng dẫn. Hệ thống kiểm tra người thật và chống giả mạo bằng ảnh, video, deepfake.                  |
| Bước 7   | So khớp khuôn mặt với ảnh CCCD         | Hệ thống so sánh khuôn mặt vừa quét với ảnh trên CCCD. Nếu đạt ngưỡng, hồ sơ tiếp tục xử lý.                                        |
| Bước 8   | Đối chiếu dữ liệu và kiểm tra rủi ro   | Hệ thống kiểm tra trùng khách hàng, danh sách AML/Fraud, thiết bị/IP/số điện thoại bất thường và tính nhất quán dữ liệu.            |
| Bước 9   | Tạo CIF và cấp số tài khoản            | Nếu hồ sơ hợp lệ, Core Banking tạo mã khách hàng/CIF, tạo tài khoản thanh toán và trả số tài khoản về hệ thống.                     |
| Bước 10  | Hoàn tất onboarding                    | Khách hàng nhận thông báo thành công và thiết lập mật khẩu, PIN hoặc sinh trắc học để sử dụng app.                                  |

# 4. Functional Requirements - Yêu cầu chức năng

| **Mã yêu cầu** | **Yêu cầu chức năng**                                                                                   |
|----------------|---------------------------------------------------------------------------------------------------------|
| FR-01          | Hệ thống cho phép khách hàng đăng ký mở tài khoản trực tuyến trên mobile app.                           |
| FR-02          | Hệ thống cho phép khách hàng nhập thông tin cơ bản như họ tên, số điện thoại, email, ngày sinh.         |
| FR-03          | Hệ thống phải gửi và xác thực OTP qua số điện thoại khách hàng.                                         |
| FR-04          | Hệ thống cho phép khách hàng chụp ảnh mặt trước và mặt sau CCCD.                                        |
| FR-05          | Hệ thống phải kiểm tra chất lượng ảnh CCCD trước khi xử lý OCR.                                         |
| FR-06          | Hệ thống phải tự động trích xuất thông tin từ CCCD bằng OCR.                                            |
| FR-07          | Hệ thống cho phép khách hàng xem lại và xác nhận thông tin OCR.                                         |
| FR-08          | Hệ thống phải hỗ trợ quét khuôn mặt khách hàng theo thời gian thực.                                     |
| FR-09          | Hệ thống phải thực hiện kiểm tra Liveness để xác định người thật.                                       |
| FR-10          | Hệ thống phải so khớp khuôn mặt khách hàng với ảnh trên CCCD.                                           |
| FR-11          | Hệ thống phải kiểm tra trùng lặp khách hàng dựa trên số CCCD, số điện thoại hoặc CIF hiện có.           |
| FR-12          | Hệ thống phải tích hợp với hệ thống AML/Fraud để kiểm tra rủi ro.                                       |
| FR-13          | Hệ thống phải tự động phê duyệt hồ sơ nếu toàn bộ điều kiện hợp lệ.                                     |
| FR-14          | Hệ thống phải tự động từ chối hoặc yêu cầu bổ sung nếu hồ sơ không đạt điều kiện.                       |
| FR-15          | Hệ thống phải tạo CIF và số tài khoản trên Core Banking sau khi hồ sơ được duyệt.                       |
| FR-16          | Hệ thống phải gửi thông báo kết quả mở tài khoản cho khách hàng.                                        |
| FR-17          | Hệ thống phải lưu lại toàn bộ lịch sử xử lý hồ sơ phục vụ kiểm tra, đối soát và audit.                  |
| FR-18          | Hệ thống phải cho phép khách hàng thử lại khi ảnh CCCD hoặc khuôn mặt không đạt chất lượng.             |
| FR-19          | Hệ thống phải giới hạn số lần thử eKYC để phòng chống gian lận.                                         |
| FR-20          | Hệ thống phải hỗ trợ xử lý ngoại lệ khi lỗi OCR, lỗi nhận diện khuôn mặt hoặc lỗi kết nối Core Banking. |

# 5. Non-Functional Requirements - Yêu cầu phi chức năng

## 5.1. Bảo mật

- Dữ liệu CCCD, ảnh khuôn mặt, số điện thoại và thông tin cá nhân phải
  được mã hóa khi truyền và khi lưu trữ.

- Hệ thống phải sử dụng HTTPS/TLS cho toàn bộ giao tiếp giữa app và
  server.

- Token phiên đăng nhập phải có thời hạn và được bảo vệ chống đánh cắp.

- Hệ thống phải có cơ chế chống giả mạo thiết bị, replay attack và bot.

- Dữ liệu sinh trắc học phải được phân quyền truy cập nghiêm ngặt.

## 5.2. Hiệu năng

- Thời gian xử lý OCR nên dưới 5 giây trong điều kiện bình thường.

- Thời gian kiểm tra Liveness và Face Matching nên dưới 10 giây.

- Toàn bộ quy trình mở tài khoản nên hoàn tất trong vòng 3-5 phút nếu
  khách hàng cung cấp dữ liệu hợp lệ.

- Hệ thống phải chịu được lưu lượng lớn trong các chiến dịch marketing
  hoặc giai đoạn cao điểm.

## 5.3. Tính sẵn sàng

- Hệ thống eKYC nên có độ sẵn sàng cao, ví dụ 99,5% trở lên.

- Khi một dịch vụ bên thứ ba gặp lỗi, hệ thống cần có cơ chế retry,
  fallback hoặc thông báo rõ ràng cho khách hàng.

- Dữ liệu đang nhập dở nên được lưu tạm để khách hàng không phải thực
  hiện lại toàn bộ từ đầu.

## 5.4. Trải nghiệm người dùng

- Giao diện phải đơn giản, dễ hiểu và phù hợp với người không rành công
  nghệ.

- Ứng dụng phải hướng dẫn rõ cách chụp CCCD và quét khuôn mặt.

- Thông báo lỗi phải cụ thể, ví dụ “Ảnh bị lóa”, “Không thấy đủ bốn góc
  CCCD”, “Khuôn mặt chưa đủ sáng”.

- Quy trình không nên yêu cầu quá nhiều bước gây rời bỏ.

## 5.5. Khả năng mở rộng

- Hệ thống phải có khả năng mở rộng khi số lượng người dùng tăng.

- Các dịch vụ OCR, Liveness, Face Matching, AML nên được thiết kế theo
  hướng module hóa để dễ thay thế hoặc nâng cấp.

## 5.6. Tuân thủ và kiểm toán

- Hệ thống phải lưu log đầy đủ các bước xử lý hồ sơ.

- Mỗi quyết định phê duyệt hoặc từ chối cần có lý do rõ ràng.

- Hệ thống phải hỗ trợ truy xuất dữ liệu khi cần kiểm toán nội bộ hoặc
  phục vụ yêu cầu của cơ quan quản lý.

- Việc xử lý dữ liệu cá nhân cần có sự đồng ý rõ ràng của khách hàng.

# 6. Assumptions & Business Rules - Giả định và quy tắc nghiệp vụ

## 6.1. Assumptions - Giả định

| **Mã** | **Giả định**                                                                                                       |
|--------|--------------------------------------------------------------------------------------------------------------------|
| AS-01  | Khách hàng là cá nhân mở tài khoản thanh toán VND tại ABC Bank.                                                    |
| AS-02  | Khách hàng sử dụng CCCD hợp lệ, còn hiệu lực và không bị hư hỏng nghiêm trọng.                                     |
| AS-03  | Khách hàng có điện thoại thông minh có camera trước/sau và kết nối Internet ổn định.                               |
| AS-04  | Hệ thống có tích hợp với Core Banking để tạo CIF và số tài khoản tự động.                                          |
| AS-05  | Hệ thống có tích hợp với dịch vụ OCR, Liveness Detection và Face Matching.                                         |
| AS-06  | Ngân hàng có sẵn rule engine để tự động quyết định duyệt, từ chối hoặc yêu cầu xác minh bổ sung.                   |
| AS-07  | Trường hợp ngoại lệ vẫn có thể được chuyển sang bộ phận vận hành, nhưng mục tiêu là giảm tối đa tỷ lệ này.         |
| AS-08  | Khách hàng đã đồng ý với điều khoản sử dụng, chính sách bảo mật và xử lý dữ liệu cá nhân trước khi thực hiện eKYC. |

## 6.2. Business Rules - Quy tắc nghiệp vụ

| **Mã** | **Quy tắc nghiệp vụ**                                                                                                            |
|--------|----------------------------------------------------------------------------------------------------------------------------------|
| BR-01  | Mỗi số CCCD chỉ được mở một hồ sơ khách hàng cá nhân chính trong hệ thống.                                                       |
| BR-02  | Số điện thoại phải được xác thực OTP trước khi tiếp tục quy trình eKYC.                                                          |
| BR-03  | Ảnh CCCD phải rõ nét, đầy đủ bốn góc, không bị lóa, không bị che khuất.                                                          |
| BR-04  | Thông tin OCR phải trùng khớp với thông tin khách hàng đã nhập ở mức tối thiểu theo quy định của ngân hàng.                      |
| BR-05  | Điểm Liveness phải đạt ngưỡng tối thiểu thì mới được chuyển sang bước Face Matching.                                             |
| BR-06  | Điểm Face Matching phải đạt ngưỡng an toàn do ngân hàng cấu hình.                                                                |
| BR-07  | Nếu khách hàng thất bại eKYC quá số lần cho phép, hồ sơ sẽ bị khóa tạm thời hoặc yêu cầu thực hiện lại sau một khoảng thời gian. |
| BR-08  | Nếu khách hàng nằm trong danh sách cảnh báo gian lận hoặc AML, hệ thống không được tự động cấp tài khoản.                        |
| BR-09  | Nếu thông tin khách hàng đã tồn tại trong Core Banking, hệ thống không tạo CIF mới mà xử lý theo luồng khách hàng hiện hữu.      |
| BR-10  | Tài khoản chỉ được cấp khi toàn bộ bước xác thực danh tính, kiểm tra rủi ro và tạo hồ sơ hoàn tất thành công.                    |
| BR-11  | Tất cả thao tác của khách hàng và quyết định của hệ thống phải được ghi log.                                                     |
| BR-12  | Khách hàng phải đồng ý điều khoản xử lý dữ liệu cá nhân trước khi chụp CCCD và quét khuôn mặt.                                   |
| BR-13  | Trong trường hợp hệ thống Core Banking không phản hồi, hồ sơ phải được lưu ở trạng thái Pending và retry tự động.                |
| BR-14  | Nếu hồ sơ bị từ chối, hệ thống phải hiển thị lý do phù hợp, tránh tiết lộ quá nhiều thông tin có thể bị lợi dụng để gian lận.    |

# 7. Danh sách User Story

| **Mã User Story** | **User Story**                                                                                                                                                          |
|-------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| US-01             | As a khách hàng cá nhân, I want to đăng ký mở tài khoản trực tuyến trên ứng dụng ABC Bank, So that tôi không cần đến quầy giao dịch để mở tài khoản ngân hàng.          |
| US-02             | As a khách hàng cá nhân, I want to nhập thông tin cơ bản như họ tên, số điện thoại, email và ngày sinh, So that ngân hàng có thông tin ban đầu để tạo hồ sơ khách hàng. |
| US-03             | As a khách hàng cá nhân, I want to xác thực số điện thoại bằng OTP, So that ngân hàng có thể đảm bảo số điện thoại đăng ký thuộc về tôi.                                |
| US-04             | As a khách hàng cá nhân, I want to chụp ảnh mặt trước và mặt sau CCCD, So that hệ thống có thể xác minh giấy tờ tùy thân của tôi.                                       |
| US-05             | As a khách hàng cá nhân, I want to được hướng dẫn cách chụp CCCD đúng chuẩn, So that tôi có thể gửi ảnh rõ nét và tránh phải chụp lại nhiều lần.                        |
| US-06             | As a khách hàng cá nhân, I want to xem lại thông tin được hệ thống trích xuất từ CCCD, So that tôi có thể kiểm tra và xác nhận thông tin trước khi gửi hồ sơ.           |
| US-07             | As a khách hàng cá nhân, I want to quét khuôn mặt theo hướng dẫn trên ứng dụng, So that ngân hàng có thể xác minh tôi là người thật đang thực hiện đăng ký.             |
| US-08             | As a khách hàng cá nhân, I want to được thông báo nếu ảnh CCCD hoặc khuôn mặt không đạt yêu cầu, So that tôi biết lỗi cụ thể và có thể thực hiện lại đúng cách.         |
| US-09             | As a khách hàng cá nhân, I want to nhận kết quả mở tài khoản ngay sau khi hoàn tất eKYC, So that tôi biết hồ sơ của mình được phê duyệt hay bị từ chối.                 |
| US-10             | As a khách hàng cá nhân, I want to nhận số tài khoản tự động nếu hồ sơ hợp lệ, So that tôi có thể sử dụng dịch vụ ngân hàng ngay sau khi đăng ký thành công.            |
| US-11             | As a khách hàng cá nhân, I want to thiết lập mật khẩu, PIN hoặc sinh trắc học sau khi mở tài khoản, So that tôi có thể bảo vệ tài khoản của mình khi sử dụng ứng dụng.  |
| US-12             | As a hệ thống eKYC, I want to kiểm tra chất lượng ảnh CCCD trước khi OCR, So that hệ thống chỉ xử lý các ảnh đủ điều kiện và giảm lỗi nhận diện.                        |
| US-13             | As a hệ thống eKYC, I want to trích xuất thông tin từ CCCD bằng OCR, So that quy trình nhập liệu được tự động hóa và giảm thao tác thủ công.                            |
| US-14             | As a hệ thống eKYC, I want to kiểm tra Liveness khuôn mặt khách hàng, So that hệ thống có thể phát hiện hành vi giả mạo bằng ảnh, video hoặc deepfake.                  |
| US-15             | As a hệ thống eKYC, I want to so khớp khuôn mặt khách hàng với ảnh trên CCCD, So that hệ thống có thể xác nhận người đăng ký đúng là chủ giấy tờ.                       |
| US-16             | As a hệ thống ngân hàng, I want to kiểm tra khách hàng đã tồn tại trong Core Banking hay chưa, So that tránh tạo trùng hồ sơ khách hàng hoặc trùng CIF.                 |
| US-17             | As a hệ thống ngân hàng, I want to kiểm tra khách hàng với danh sách AML/Fraud, So that ngân hàng có thể phòng chống rửa tiền và gian lận.                              |
| US-18             | As a hệ thống ngân hàng, I want to tự động cấp số tài khoản khi hồ sơ đạt điều kiện, So that ngân hàng đạt mục tiêu Zero manual operation.                              |
| US-19             | As an operation/admin user, I want to xem danh sách hồ sơ ngoại lệ cần xử lý, So that tôi có thể hỗ trợ các trường hợp hệ thống không thể tự động phê duyệt.            |
| US-20             | As an auditor/compliance officer, I want to truy xuất lịch sử xử lý hồ sơ eKYC, So that tôi có thể kiểm tra tính tuân thủ và phục vụ công tác kiểm toán.                |

# 8. Danh sách Use Case

| **Use Case ID** | **Tên Use Case**                   | **Actor chính**      | **Actor phụ**              | **Mục tiêu**                                                                          |
|-----------------|------------------------------------|----------------------|----------------------------|---------------------------------------------------------------------------------------|
| UC-01           | Đăng ký mở tài khoản trực tuyến    | Khách hàng cá nhân   | Mobile App, eKYC System    | Cho phép khách hàng bắt đầu quy trình mở tài khoản trên ứng dụng ABC Bank.            |
| UC-02           | Xác thực OTP                       | Khách hàng cá nhân   | Notification Service       | Xác minh số điện thoại khách hàng đăng ký là hợp lệ.                                  |
| UC-03           | Chụp ảnh hai mặt CCCD              | Khách hàng cá nhân   | Mobile App, eKYC System    | Thu thập hình ảnh giấy tờ tùy thân phục vụ định danh khách hàng.                      |
| UC-04           | Trích xuất thông tin CCCD bằng OCR | eKYC System          | OCR Service                | Tự động đọc và trích xuất thông tin từ ảnh CCCD.                                      |
| UC-05           | Kiểm tra Liveness                  | Khách hàng cá nhân   | Liveness Detection Service | Đảm bảo khách hàng là người thật đang thực hiện đăng ký.                              |
| UC-06           | Face Matching                      | eKYC System          | Face Matching Service      | Xác nhận người đăng ký là chủ sở hữu CCCD.                                            |
| UC-07           | Kiểm tra khách hàng đã tồn tại     | eKYC System          | Core Banking System        | Tránh tạo trùng hồ sơ khách hàng trong hệ thống ngân hàng.                            |
| UC-08           | Kiểm tra AML và gian lận           | eKYC System          | AML/Fraud Detection System | Đảm bảo khách hàng không thuộc nhóm rủi ro cao, danh sách đen hoặc nghi ngờ gian lận. |
| UC-09           | Tự động phê duyệt hồ sơ            | eKYC System          | Rule Engine                | Tự động quyết định hồ sơ có đủ điều kiện mở tài khoản hay không.                      |
| UC-10           | Tạo CIF và cấp số tài khoản        | Core Banking System  | eKYC System                | Tạo hồ sơ khách hàng và số tài khoản ngân hàng tự động.                               |
| UC-11           | Thông báo kết quả mở tài khoản     | Notification Service | Khách hàng cá nhân         | Thông báo cho khách hàng biết kết quả xử lý hồ sơ.                                    |
| UC-12           | Xử lý hồ sơ ngoại lệ               | Operation/Admin User | eKYC System                | Hỗ trợ xử lý các hồ sơ không thể phê duyệt hoàn toàn tự động.                         |

| **Use Case ID** | **Tiền điều kiện**                                                                    | **Luồng chính**                                                                                                                                                                                                                            | **Luồng thay thế**                                                                                       | **Kết quả**                                                       |
|-----------------|---------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------|
| UC-01           | Khách hàng đã tải và mở ứng dụng ABC Bank.                                            | 1\. Khách hàng mở app. 2. Chọn “Mở tài khoản trực tuyến”. 3. Hệ thống hiển thị form đăng ký. 4. Khách hàng nhập thông tin cơ bản. 5. Hệ thống lưu thông tin tạm thời.                                                                      | Nếu khách hàng chưa đồng ý điều khoản, hệ thống không cho phép tiếp tục.                                 | Hồ sơ đăng ký ban đầu được tạo trên hệ thống.                     |
| UC-02           | Khách hàng đã nhập số điện thoại.                                                     | 1\. Hệ thống gửi OTP đến số điện thoại. 2. Khách hàng nhập OTP. 3. Hệ thống kiểm tra OTP. 4. Nếu OTP đúng, khách hàng được chuyển sang bước tiếp theo.                                                                                     | Nếu OTP sai hoặc hết hạn, hệ thống yêu cầu nhập lại hoặc gửi lại OTP.                                    | Số điện thoại khách hàng được xác thực thành công.                |
| UC-03           | Khách hàng đã xác thực OTP thành công.                                                | 1\. Hệ thống hướng dẫn khách hàng chụp CCCD. 2. Khách hàng chụp mặt trước CCCD. 3. Khách hàng chụp mặt sau CCCD. 4. Hệ thống kiểm tra chất lượng ảnh. 5. Nếu ảnh đạt, chuyển sang bước OCR.                                                | Nếu ảnh mờ, lóa, thiếu góc hoặc sai loại giấy tờ, hệ thống yêu cầu chụp lại.                             | Ảnh CCCD hợp lệ được gửi đến hệ thống eKYC.                       |
| UC-04           | Ảnh CCCD đạt chất lượng.                                                              | 1\. Hệ thống gửi ảnh CCCD đến OCR Service. 2. OCR Service đọc thông tin trên CCCD. 3. Hệ thống nhận dữ liệu trả về. 4. Hệ thống hiển thị thông tin cho khách hàng kiểm tra. 5. Khách hàng xác nhận thông tin.                              | Nếu OCR không đọc được dữ liệu, hệ thống yêu cầu khách hàng chụp lại CCCD.                               | Thông tin CCCD được trích xuất và xác nhận.                       |
| UC-05           | Khách hàng đã hoàn tất bước xác nhận thông tin CCCD.                                  | 1\. Hệ thống yêu cầu khách hàng quét khuôn mặt. 2. Khách hàng thực hiện theo hướng dẫn như nhìn thẳng, quay đầu, chớp mắt. 3. Liveness Service phân tích dữ liệu khuôn mặt. 4. Hệ thống trả kết quả đạt hoặc không đạt.                    | Nếu phát hiện ảnh, video, deepfake hoặc khuôn mặt không rõ, hệ thống yêu cầu thử lại hoặc từ chối hồ sơ. | Khách hàng vượt qua bước kiểm tra người thật.                     |
| UC-06           | Khách hàng đã vượt qua kiểm tra Liveness.                                             | 1\. Hệ thống lấy ảnh khuôn mặt từ bước Liveness. 2. Hệ thống lấy ảnh chân dung trên CCCD. 3. Face Matching Service so sánh hai khuôn mặt. 4. Hệ thống nhận điểm matching. 5. Nếu điểm đạt ngưỡng, hồ sơ tiếp tục xử lý.                    | Nếu điểm matching thấp, hệ thống yêu cầu thử lại hoặc từ chối hồ sơ.                                     | Danh tính khách hàng được xác thực thành công.                    |
| UC-07           | Thông tin CCCD đã được xác thực.                                                      | 1\. Hệ thống gửi số CCCD, số điện thoại và thông tin cá nhân đến Core Banking. 2. Core Banking kiểm tra dữ liệu khách hàng hiện có. 3. Hệ thống xác định khách hàng mới hoặc khách hàng đã tồn tại.                                        | Nếu khách hàng đã tồn tại, hệ thống chuyển sang luồng khách hàng hiện hữu thay vì tạo CIF mới.           | Hệ thống xác định được trạng thái khách hàng.                     |
| UC-08           | Danh tính khách hàng đã được xác thực.                                                | 1\. Hệ thống gửi thông tin khách hàng đến hệ thống AML/Fraud. 2. Hệ thống kiểm tra danh sách đen, danh sách cảnh báo, dấu hiệu gian lận. 3. Hệ thống trả về kết quả rủi ro. 4. Nếu rủi ro thấp, hồ sơ được tiếp tục xử lý.                 | Nếu khách hàng có rủi ro cao, hồ sơ bị từ chối hoặc chuyển sang xử lý ngoại lệ.                          | Hồ sơ khách hàng được đánh giá rủi ro.                            |
| UC-09           | Khách hàng đã hoàn tất OCR, Liveness, Face Matching, kiểm tra trùng lặp và AML/Fraud. | 1\. Rule Engine tổng hợp kết quả các bước kiểm tra. 2. Hệ thống đối chiếu với quy tắc nghiệp vụ. 3. Nếu toàn bộ điều kiện đạt, hồ sơ được phê duyệt tự động.                                                                               | Nếu có điều kiện không đạt, hồ sơ bị từ chối hoặc chuyển sang trạng thái Pending/Manual Review.          | Hồ sơ được tự động phê duyệt, từ chối hoặc chuyển xử lý ngoại lệ. |
| UC-10           | Hồ sơ eKYC đã được phê duyệt.                                                         | 1\. eKYC System gửi thông tin khách hàng sang Core Banking. 2. Core Banking tạo mã khách hàng/CIF. 3. Core Banking tạo tài khoản thanh toán. 4. Core Banking trả số tài khoản về hệ thống.                                                 | Nếu Core Banking lỗi hoặc không phản hồi, hồ sơ được lưu ở trạng thái Pending và hệ thống retry sau.     | Khách hàng được cấp số tài khoản thành công.                      |
| UC-11           | Hồ sơ đã có kết quả phê duyệt, từ chối hoặc pending.                                  | 1\. Hệ thống nhận kết quả xử lý hồ sơ. 2. Notification Service gửi thông báo qua app, SMS hoặc email. 3. Khách hàng nhận kết quả.                                                                                                          | Nếu gửi SMS/email thất bại, hệ thống ghi log và retry.                                                   | Khách hàng được thông báo kết quả mở tài khoản.                   |
| UC-12           | Hồ sơ ở trạng thái Pending hoặc Manual Review.                                        | 1\. Admin truy cập danh sách hồ sơ ngoại lệ. 2. Admin xem thông tin khách hàng, ảnh CCCD, kết quả Liveness, Face Matching và AML/Fraud. 3. Admin đưa ra quyết định phê duyệt hoặc từ chối. 4. Hệ thống ghi nhận quyết định và lý do xử lý. | Nếu thiếu dữ liệu, Admin yêu cầu khách hàng bổ sung hoặc thực hiện lại eKYC.                             | Hồ sơ ngoại lệ được xử lý và lưu lịch sử kiểm tra.                |

# 9. Kết luận

**Hệ thống mở tài khoản trực tuyến eKYC của ABC Bank** cần được thiết kế
theo hướng tự động hóa cao, bảo mật mạnh và có khả năng kiểm soát rủi
ro. Các thành phần quan trọng nhất của hệ thống gồm OCR giấy tờ tùy
thân, kiểm tra Liveness, so khớp khuôn mặt, kiểm tra AML/Fraud và tích
hợp Core Banking.

**Để đạt mục tiêu Zero manual operation,** ngân hàng cần xây dựng rule
engine đủ mạnh để tự động phân loại hồ sơ thành ba nhóm:

- Tự động phê duyệt nếu hồ sơ hợp lệ và rủi ro thấp.

- Tự động từ chối nếu hồ sơ không đạt điều kiện rõ ràng.

- Chuyển xử lý ngoại lệ chỉ với các trường hợp rủi ro cao, dữ liệu không
  nhất quán hoặc lỗi hệ thống.

**Kết quả phân tích cho thấy** quy trình eKYC giúp ngân hàng giảm chi
phí vận hành, tăng tốc độ phục vụ khách hàng, mở rộng khả năng tiếp cận
dịch vụ ngân hàng số và nâng cao năng lực cạnh tranh trên thị trường
FinTech.
