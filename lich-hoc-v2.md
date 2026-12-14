# Lịch học RPA (UiPath) v2: nhiệm vụ theo từng ngày

## 1. Quy ước

- **Chủ nhật và thứ Hai:** 8 giờ mỗi ngày. Học nội dung mới và làm dự án.
- **Thứ Ba đến thứ Bảy:** 1,5 giờ mỗi ngày.
- **Mỗi ngày có 2 loại nhiệm vụ:**
  - **Bắt buộc:** cần hoàn thành để đạt mốc của tuần.
  - **Nâng cao:** làm khi đã xong bắt buộc. Đây là phần thử thách, không có đáp án sẵn.
- **Tuần được coi là xong khi đạt mốc,** không phụ thuộc ngày trên lịch.
- **Ghi kết quả** vào `todo-tracking.md` cuối mỗi ngày.

## 2. Tiến độ hiện tại (cập nhật 14/12/2026)

- ✅ Cài UiPath, HelloRPA, SQLBolt Lesson 1 (13 câu).
- ✅ Biến, Input Dialog, Mini project 1 (đã kiểm tra 3 trường hợp).
- Nội dung của ngày 15/12 đã học xong. Nhiệm vụ của ngày này được nâng cấp bên dưới.

---

## Tuần 1: Nền tảng (13/12 – 19/12)

- **CN 13/12, T2 14/12:** ✅ đã hoàn thành.
- **T3 15/12**
  - Bắt buộc: While, For Each. Viết bot lặp qua danh sách 5 tên và in từng tên.
  - Nâng cao: viết bot đếm số lần một từ xuất hiện trong một đoạn văn bản.
- **T4 16/12**
  - Bắt buộc: SQLBolt Lesson 2–3 (WHERE, AND/OR).
  - Nâng cao: tự viết 5 câu hỏi về bảng Vehicles trong SQLBolt và trả lời bằng SQL.
- **T5 17/12**
  - Bắt buộc: SQLBolt Lesson 4 (ORDER BY, LIMIT, DISTINCT).
  - Nâng cao: viết truy vấn lấy 3 xe đầu tiên, sắp xếp theo số bánh, không trùng lặp.
- **T6 18/12**
  - Bắt buộc: thêm kiểm tra tên rỗng vào mini project 1.
  - Nâng cao: tách logic kiểm tra năm sinh thành một workflow con (Invoke Workflow File).
- **T7 19/12**
  - Bắt buộc: ghi nhật ký tuần.
  - Nâng cao: viết tóm tắt 1 trang về những gì đã học, kèm sơ đồ quy trình của mini project 1.
- **Mốc tuần 1:** mini project 1 chạy đúng với mọi trường hợp, kể cả tên rỗng.

## Tuần 2: Excel và tổng hợp dữ liệu (20/12 – 26/12)

- **CN 20/12**
  - Bắt buộc: Read Range, Write Cell, Data Table (Filter, Add Row).
  - Nâng cao: đọc file Excel có ô trống và ô sai kiểu số, ghi báo cáo các dòng lỗi.
- **T2 21/12**
  - Bắt buộc: mini project 2, lọc điểm học viên.
  - Nâng cao: thêm cột xếp loại (Giỏi, Khá, Trung bình) dựa trên điểm trung bình.
- **T3 22/12**
  - Bắt buộc: For Each Row trên Data Table.
  - Nâng cao: đọc hai file Excel và ghép dữ liệu theo mã học viên.
- **T4 23/12**
  - Bắt buộc: SQL COUNT, SUM, AVG, GROUP BY.
  - Nâng cao: viết truy vấn tìm nhóm có tổng cao nhất, dùng HAVING.
- **T5 24/12**
  - Bắt buộc: ghi kết quả ra file mới, kiểm tra lại.
  - Nâng cao: tạo file Excel có nhiều sheet, mỗi sheet là một nhóm xếp loại.
- **T6 25/12**
  - Bắt buộc: bài tập GROUP BY.
  - Nâng cao: viết bot tự động báo lỗi qua email nếu có dòng không hợp lệ.
- **T7 26/12**
  - Bắt buộc: ôn tập và nhật ký.
  - Nâng cao: đo thời gian chạy bot trên 1.000 dòng và ghi lại kết quả.
- **Mốc tuần 2:** `dat.xlsx` đúng số học viên đạt, xử lý được dòng lỗi.

## Tuần 3: Xử lý lỗi, file, web và JOIN (27/12 – 2/1)

- **CN 27/12**
  - Bắt buộc: Try Catch, Throw, Log Message cấp Error. Copy, Move, Create Directory.
  - Nâng cao: viết bot tự thử lại thao tác copy file tối đa 3 lần, mỗi lần cách nhau 5 giây.
- **T2 28/12**
  - Bắt buộc: mini project 3, đăng nhập the-internet.herokuapp.com và ghi log.
  - Nâng cao: thử đăng nhập sai 3 lần và ghi lại thông báo lỗi trên trang.
- **T3 29/12**
  - Bắt buộc: Selector và Wait trên the-internet.herokuapp.com.
  - Nâng cao: đổi selector sang cách khác (ID, XPath) và so sánh độ ổn định.
- **T4 30/12**
  - Bắt buộc: SQL JOIN.
  - Nâng cao: viết truy vấn JOIN ba bảng để tìm khách hàng và đơn hàng.
- **T5 31/12**
  - Bắt buộc: sửa lỗi mini project 3.
  - Nâng cao: thêm ghi log có thời gian thực hiện từng bước.
- **T6 1/1**
  - Bắt buộc: bài tập JOIN.
  - Nâng cao: tìm khách hàng chưa có đơn nào (LEFT JOIN).
- **T7 2/1**
  - Bắt buộc: nhật ký.
  - Nâng cao: viết hướng dẫn 1 trang cách xử lý khi trang web thay đổi giao diện.
- **Mốc tuần 3:** log có cả trường hợp thành công và lỗi.

## Tuần 4: Scraping, SQL nâng cao và phân tích nghiệp vụ (3/1 – 9/1)

- **CN 3/1**
  - Bắt buộc: Data Scraping bảng từ web. Viết SRS mẫu.
  - Nâng cao: thu thập dữ liệu từ hai trang và ghép lại thành một bảng.
- **T2 4/1**
  - Bắt buộc: mini project 4, lấy bảng từ web ghi vào Excel.
  - Nâng cao: thêm cột tính phần trăm và xếp hạng.
- **T3 5/1**
  - Bắt buộc: Indicator, Anchor.
  - Nâng cao: bot tự động chụp ảnh màn hình khi gặp lỗi.
- **T4 6/1**
  - Bắt buộc: SQL HAVING, subquery.
  - Nâng cao: viết truy vấn dùng subquery để tìm đơn hàng có giá trị cao hơn trung bình.
- **T5 7/1**
  - Bắt buộc: phỏng vấn giả lập một người về quy trình họ đang làm.
  - Nâng cao: viết lại quy trình đó thành sơ đồ, xác nhận lại với người được phỏng vấn.
- **T6 8/1**
  - Bắt buộc: hoàn thiện SRS mẫu.
  - Nâng cao: thêm mục "rủi ro và cách xử lý" vào SRS.
- **T7 9/1**
  - Bắt buộc: nhật ký.
  - Nâng cao: đánh giá SRS của mình theo tiêu chí: rõ ràng, đầy đủ, có thể kiểm thử.
- **Mốc tuần 4:** SRS mẫu có đủ mục đích, người dùng, đầu vào, đầu ra, quy tắc và rủi ro.

## Tuần 5: VB.NET và REFramework (10/1 – 16/1)

- **CN 10/1**
  - Bắt buộc: script Python tạo 500 đơn hàng test (10% lỗi, kèm đáp án). Học REFramework.
  - Nâng cao: thêm 3 kiểu lỗi mới vào dữ liệu test (ngày sai, trùng mã, số âm).
- **T2 11/1**
  - Bắt buộc: tạo project Dự án A theo mẫu REFramework.
  - Nâng cao: tách cấu hình ra file Config.xlsx, không để giá trị cứng trong workflow.
- **T3 12/1**
  - Bắt buộc: VB.NET cơ bản: Dim, If, For, Function.
  - Nâng cao: viết hàm VB.NET kiểm tra mã đơn hàng hợp lệ (đúng định dạng).
- **T4 13/1**
  - Bắt buộc: đọc đơn hàng từ Excel vào Transaction.
  - Nâng cao: xử lý ngoại lệ khi file Excel bị khóa.
- **T5 14/1**
  - Bắt buộc: VB.NET List và Dictionary.
  - Nâng cao: dùng Dictionary để đếm số đơn theo trạng thái.
- **T6 15/1**
  - Bắt buộc: chạy thử 50 đơn đầu, sửa lỗi.
  - Nâng cao: chạy 500 đơn và ghi lại số đơn lỗi theo từng loại.
- **T7 16/1**
  - Bắt buộc: nhật ký.
  - Nâng cao: viết bảng tổng hợp lỗi theo loại từ kết quả chạy 500 đơn.
- **Mốc tuần 5:** bot chạy hết 500 đơn mà không dừng giữa chừng.

## Tuần 6: SQL Server và Dự án A (17/1 – 23/1)

- **CN 17/1**
  - Bắt buộc: cài SQL Server Express, tạo bảng DonHang, TonKho, NhatKy.
  - Nâng cao: thiết kế khóa chính và khóa ngoại cho các bảng, giải thích lý do.
- **T2 18/1**
  - Bắt buộc: Database activities (Connect, Execute Query). Đọc đơn "Mới" vào Data Table.
  - Nâng cao: dùng tham số hóa truy vấn để tránh SQL injection.
- **T3 19/1**
  - Bắt buộc: SQL INSERT, UPDATE.
  - Nâng cao: viết trigger ghi lại thay đổi trạng thái đơn hàng.
- **T4 20/1**
  - Bắt buộc: cập nhật trạng thái đơn sau khi xử lý.
  - Nâng cao: thêm giao dịch (transaction) để cập nhật đơn và tồn kho cùng lúc.
- **T5 21/1**
  - Bắt buộc: chạy 50 đơn đầu từ SQL.
  - Nâng cao: chạy 500 đơn và đo thời gian.
- **T6 22/1**
  - Bắt buộc: sửa lỗi.
  - Nâng cao: tối ưu truy vấn chọn đơn "Mới" bằng index, so sánh thời gian trước và sau.
- **T7 23/1**
  - Bắt buộc: nhật ký.
  - Nâng cao: viết tài liệu thiết kế database 1 trang.
- **Mốc tuần 6:** 50 đơn đầu được cập nhật đúng.

## Tuần 7: Tồn kho, retry, email và log (24/1 – 30/1)

- **CN 24/1**
  - Bắt buộc: kiểm tra tồn kho, đơn hết hàng chuyển sang "Lỗi". Retry Scope.
  - Nâng cao: phân loại lỗi tạm thời (thử lại được) và lỗi vĩnh viễn (không thử lại).
- **T2 25/1**
  - Bắt buộc: gửi email xác nhận (SMTP). Ghi NhatKy từng đơn.
  - Nâng cao: gửi email cảnh báo cho quản lý khi số đơn lỗi vượt 5%.
- **T3 26/1**
  - Bắt buộc: chạy thử dữ liệu lỗi.
  - Nâng cao: viết 5 kịch bản lỗi mới và kiểm tra bot xử lý đúng.
- **T4 27/1**
  - Bắt buộc: sửa lỗi phát hiện được.
  - Nâng cao: thêm cơ chế khóa đơn khi đang xử lý, tránh xử lý trùng.
- **T5 28/1**
  - Bắt buộc: hoàn thiện luồng xử lý đơn.
  - Nâng cao: viết sơ đồ trạng thái của đơn hàng (Mới, Đang xử lý, Đã xử lý, Lỗi).
- **T6 29/1**
  - Bắt buộc: ôn tập, ghi chú lỗi.
  - Nâng cao: đọc log và tìm 3 chỗ có thể cải thiện.
- **T7 30/1**
  - Bắt buộc: nhật ký.
  - Nâng cao: viết hướng dẫn xử lý khi email không gửi được.
- **Mốc tuần 7:** luồng xử lý đơn hoàn chỉnh, có log và phân loại lỗi.

## Tuần 8: Kiểm thử Dự án A (31/1 – 6/2)

- **CN 31/1**
  - Bắt buộc: viết 10 test case.
  - Nâng cao: viết test case cho từng nhánh của luồng xử lý, kể cả nhánh hiếm.
- **T2 1/2**
  - Bắt buộc: chạy test case, so với đáp án, sửa lỗi.
  - Nâng cao: dùng UiPath Test Suite để tự động hóa test.
- **T3 2/2**
  - Bắt buộc: tài liệu vận hành Dự án A.
  - Nâng cao: thêm mục xử lý sự cố theo mức độ nghiêm trọng.
- **T4 3/2**
  - Bắt buộc: chạy đủ 500 đơn.
  - Nâng cao: chạy 5.000 đơn và xem tỷ lệ lỗi có thay đổi không.
- **T5 4/2**
  - Bắt buộc: sửa lỗi còn lại.
  - Nâng cao: viết bảng so sánh lỗi trước và sau khi sửa.
- **T6 5/2**
  - Bắt buộc: tổng kết Dự án A.
  - Nâng cao: nhờ một người khác đọc workflow và ghi lại góp ý.
- **T7 6/2**
  - Bắt buộc: nhật ký.
  - Nâng cao: sửa lại workflow theo góp ý và ghi lại đã thay đổi gì.
- **Mốc tuần 8:** tỷ lệ xử lý đúng ít nhất 95% trên 500 đơn.

## Tuần 9: Orchestrator và Dự án B (7/2 – 13/2)

- **CN 7/2**
  - Bắt buộc: tạo tài khoản Orchestrator Community Cloud, triển khai bot Dự án A.
  - Nâng cao: tạo hai môi trường (test và production) và triển khai bot lên cả hai.
- **T2 8/2**
  - Bắt buộc: Queue (Add Queue Item, Get Transaction Item). Mini project 9: gộp 12 file CSV.
  - Nâng cao: thêm xử lý khi một file CSV bị thiếu cột và vẫn gộp được các file còn lại.
- **T3 9/2**
  - Bắt buộc: Assets để lưu thông số. Roles và Users.
  - Nâng cao: lưu mật khẩu trong Credential Asset, không để trong code.
- **T4 10/2**
  - Bắt buộc: xem log trên Orchestrator.
  - Nâng cao: đặt cảnh báo khi số item lỗi vượt ngưỡng.
- **T5 11/2**
  - Bắt buộc: sửa lỗi Dự án B.
  - Nâng cao: đo thời gian gộp 12 file và tối ưu nếu chậm.
- **T6 12/2**
  - Bắt buộc: ôn tập.
  - Nâng cao: viết hướng dẫn triển khai bot lên Orchestrator 1 trang.
- **T7 13/2**
  - Bắt buộc: nhật ký.
  - Nâng cao: chạy Dự án A từ queue với 500 item và ghi lại kết quả.
- **Mốc tuần 9:** Dự án A chạy từ queue trên Orchestrator.

## Tuần 10: Dashboard Tableau và Triggers (14/2 – 20/2)

- **CN 14/2**
  - Bắt buộc: Tableau Public, dimension và measure, biểu đồ cột và đường.
  - Nâng cao: tạo biểu đồ hai trục (dual axis) so sánh số đơn và tỷ lệ lỗi.
- **T2 15/2**
  - Bắt buộc: mini project 10, dashboard có 3 biểu đồ và bộ lọc.
  - Nâng cao: thêm tính toán (calculated field) cho tỷ lệ lỗi theo ngày.
- **T3 16/2**
  - Bắt buộc: xuất bản lên Tableau Public.
  - Nâng cao: thêm chú thích và mô tả cho từng biểu đồ.
- **T4 17/2**
  - Bắt buộc: hoàn thiện dashboard.
  - Nâng cao: thêm tab dashboard riêng cho quản lý và cho nhân viên.
- **T5 18/2**
  - Bắt buộc: Triggers và lịch chạy trên Orchestrator.
  - Nâng cao: đặt lịch chạy khác nhau cho hai môi trường.
- **T6 19/2**
  - Bắt buộc: ghi chú.
  - Nâng cao: thử nghiệm trigger khi có lỗi và ghi lại kết quả.
- **T7 20/2**
  - Bắt buộc: lưu link dashboard.
  - Nâng cao: viết hướng dẫn đọc dashboard cho người không biết kỹ thuật.
- **Mốc tuần 10:** dashboard hoạt động, bot chạy theo lịch.

## Tuần 11: Báo cáo tự động và Dự án B (21/2 – 27/2)

- **CN 21/2**
  - Bắt buộc: tạo báo cáo Excel nhiều sheet bằng Write Range.
  - Nâng cao: tạo biểu đồ trong Excel bằng code.
- **T2 22/2**
  - Bắt buộc: gửi email có file đính kèm, nội dung lấy từ template.
  - Nâng cao: gửi email HTML có bảng dữ liệu trong nội dung.
- **T3 23/2**
  - Bắt buộc: Windows Task Scheduler.
  - Nâng cao: đặt lịch báo cáo khác nhau cho từng nhóm người nhận.
- **T4 24/2**
  - Bắt buộc: log và thông báo khi gửi thành công hoặc thất bại.
  - Nâng cao: thêm cơ chế gửi lại email thất bại.
- **T5 25/2**
  - Bắt buộc: chạy thử toàn bộ luồng.
  - Nâng cao: chạy với dữ liệu bẩn (file thiếu cột, sai định dạng).
- **T6 26/2**
  - Bắt buộc: sửa lỗi.
  - Nâng cao: viết test case tự động cho Dự án B.
- **T7 27/2**
  - Bắt buộc: tài liệu vận hành Dự án B.
  - Nâng cao: viết runbook xử lý khi email không gửi được.
- **Mốc tuần 11:** Dự án B chạy đầu đến cuối, có test case.

## Tuần 12: Dự án tổng hợp (28/2 – 6/3)

- **CN 28/2**
  - Bắt buộc: nhận yêu cầu mơ hồ (ví dụ: "đối chiếu hóa đơn với đơn hàng và báo cáo chênh lệch"). Viết câu hỏi làm rõ.
  - Nâng cao: viết lại yêu cầu thành SRS sau khi nhận được câu trả lời từ người đóng vai khách hàng.
- **T2 1/3**
  - Bắt buộc: thiết kế workflow và sơ đồ quy trình.
  - Nâng cao: thiết kế để bot có thể mở rộng sang nhiều loại hóa đơn.
- **T3 2/3**
  - Bắt buộc: chuẩn bị dữ liệu bẩn (hóa đơn và đơn hàng có lỗi).
  - Nâng cao: dữ liệu có 15–20% lỗi thật (tên khác cách viết, ngày khác định dạng, mã trùng).
- **T4 3/3**
  - Bắt buộc: xây dựng luồng đối chiếu.
  - Nâng cao: gọi REST API thật để lấy tỷ giá hoặc thông tin bổ sung, đọc JSON.
- **T5 4/3**
  - Bắt buộc: xử lý lỗi và ghi log.
  - Nâng cao: lưu thông tin nhạy cảm bằng Credential Asset.
- **T6 5/3**
  - Bắt buộc: chạy thử.
  - Nâng cao: chạy trên Orchestrator với hai môi trường.
- **T7 6/3**
  - Bắt buộc: nhật ký.
  - Nâng cao: viết test case và tỷ lệ phủ.
- **Mốc tuần 12:** bot đối chiếu được dữ liệu bẩn, có test và log.

## Tuần 13: Hoàn thiện và chứng chỉ (7/3 – 13/3)

- **CN 7/3**
  - Bắt buộc: hoàn thiện tài liệu cho dự án tổng hợp.
  - Nâng cao: viết phần "bài học và điều sẽ làm khác" trong tài liệu.
- **T2 8/3**
  - Bắt buộc: ôn tập để thi UiPath Certified RPA Developer Foundation.
  - Nâng cao: làm đề thi thử và phân tích câu sai.
- **T3 9/3**
  - Bắt buộc: ôn lại các phần yếu.
  - Nâng cao: viết giải thích cho một người mới về cách REFramework hoạt động.
- **T4 10/3**
  - Bắt buộc: luyện thuyết trình tiếng Anh 5–7 phút.
  - Nâng cao: thuyết trình trước một người khác và nhận góp ý.
- **T5 11/3**
  - Bắt buộc: chuẩn bị portfolio.
  - Nâng cao: viết mô tả từng dự án theo phong cách case study.
- **T6 12/3**
  - Bắt buộc: quay video demo.
  - Nâng cao: thêm phụ đề tiếng Anh cho video.
- **T7 13/3**
  - Bắt buộc: nhật ký.
  - Nâng cao: viết kế hoạch học tiếp theo sau khóa.
- **Mốc tuần 13:** sẵn sàng thi chứng chỉ và có portfolio.

## Tuần 14: CV và phỏng vấn (14/3 – 20/3)

- **CN 14/3**
  - Bắt buộc: viết CV. Mỗi dự án có bài toán, cách giải, kết quả đo được.
  - Nâng cao: viết CV bằng tiếng Anh và tiếng Trung (nếu ứng tuyển tại Đài Loan).
- **T2 15/3**
  - Bắt buộc: chỉnh CV theo từng tin tuyển dụng.
  - Nâng cao: viết thư xin việc riêng cho từng tin.
- **T3 16/3**
  - Bắt buộc: luyện phỏng vấn kỹ thuật (giải thích dự án).
  - Nâng cao: trả lời 10 câu hỏi phỏng vấn về xử lý lỗi và thiết kế.
- **T4 17/3**
  - Bắt buộc: luyện phỏng vấn nghiệp vụ (hỏi và phân tích yêu cầu).
  - Nâng cao: đóng vai người phỏng vấn để luyện người khác.
- **T5 18/3**
  - Bắt buộc: ôn tập.
  - Nâng cao: đọc lại toàn bộ tài liệu dự án và sửa lỗi.
- **T6 19/3**
  - Bắt buộc: chuẩn bị hồ sơ.
  - Nâng cao: tìm 10 tin tuyển dụng phù hợp và ghi lại yêu cầu.
- **T7 20/3**
  - Bắt buộc: nộp đơn ứng tuyển đầu tiên.
  - Nâng cao: nộp ít nhất 5 đơn trong tuần.
- **Mốc tuần 14:** đã nộp đơn và có lịch phỏng vấn đầu tiên.

---

## 3. Ghi chú

- Nhiệm vụ "nâng cao" là phần thử thách. Nếu không làm kịp trong ngày, chuyển sang ngày hôm sau, không bỏ qua.
- Bạn đang làm nhanh hơn kế hoạch, nên hãy tập trung vào chất lượng hơn tốc độ: mỗi bài nên giải thích được tại sao làm như vậy.
- Lịch cũ `lich-hoc-13-tuan.md` giữ để tham khảo.
