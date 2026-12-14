# To-do tracking: Lịch học RPA v2 (14 tuần)

Cách dùng: khi xong việc nào, đổi `[ ]` thành `[x]`. Mỗi ngày có nhiệm vụ **bắt buộc** (dòng chính) và **nâng cao** (dòng con, làm khi đã xong bắt buộc). Cuối mỗi tuần, ghi kết quả vào dòng "Kết quả tuần".

**Bắt đầu:** Chủ nhật 13/12/2026

---

## Tuần 1: Nền tảng (13/12 – 19/12)

- [x] CN 13/12: Cài UiPath Studio Community, làm HelloRPA (đã có "Bot đã chạy" trong Output)
- [x] CN 13/12: SQLBolt Lesson 1 (13 câu)
- [x] T2 14/12: Biến, Input Dialog
- [x] T2 14/12: Mini project 1: Máy tính tuổi (đã kiểm tra 3 trường hợp: 1995, 2050, 1800)
- [ ] T3 15/12: While, For Each
  - [ ] Nâng cao: bot đếm số lần một từ xuất hiện trong đoạn văn
- [ ] T4 16/12: SQLBolt Lesson 2–3 (WHERE, AND/OR)
  - [ ] Nâng cao: tự viết 5 câu hỏi về bảng Vehicles và trả lời bằng SQL
- [ ] T5 17/12: SQLBolt Lesson 4 (ORDER BY, LIMIT, DISTINCT)
  - [ ] Nâng cao: lấy 3 xe đầu tiên, sắp theo số bánh, không trùng lặp
- [ ] T6 18/12: Thêm kiểm tra tên rỗng vào mini project 1
  - [ ] Nâng cao: tách logic kiểm tra năm sinh thành workflow con (Invoke Workflow File)
- [ ] T7 19/12: Ghi nhật ký tuần
  - [ ] Nâng cao: tóm tắt 1 trang và sơ đồ quy trình mini project 1

**Mốc tuần 1:** mini project 1 chạy đúng mọi trường hợp, kể cả tên rỗng.
**Kết quả tuần 1:** Mini project 1 đã chạy đúng 3 trường hợp. HelloRPA đã có "Bot đã chạy" trong Output. SQLBolt Lesson 1 đã xong 13 câu.

---

## Tuần 2: Excel và tổng hợp dữ liệu (20/12 – 26/12)

- [ ] CN 20/12: Read Range, Write Cell, Data Table (Filter, Add Row)
  - [ ] Nâng cao: đọc file Excel có ô trống và ô sai kiểu số, ghi báo cáo các dòng lỗi
- [ ] T2 21/12: Mini project 2: lọc điểm học viên
  - [ ] Nâng cao: thêm cột xếp loại (Giỏi, Khá, Trung bình)
- [ ] T3 22/12: For Each Row trên Data Table
  - [ ] Nâng cao: đọc hai file Excel và ghép theo mã học viên
- [ ] T4 23/12: SQL COUNT, SUM, AVG, GROUP BY
  - [ ] Nâng cao: tìm nhóm có tổng cao nhất, dùng HAVING
- [ ] T5 24/12: Ghi kết quả ra file mới
  - [ ] Nâng cao: file Excel nhiều sheet, mỗi sheet là một nhóm xếp loại
- [ ] T6 25/12: Bài tập GROUP BY
  - [ ] Nâng cao: bot gửi email báo lỗi khi có dòng không hợp lệ
- [ ] T7 26/12: Ôn tập, ghi nhật ký
  - [ ] Nâng cao: đo thời gian chạy trên 1.000 dòng

**Mốc tuần 2:** `dat.xlsx` đúng số học viên đạt, xử lý được dòng lỗi.
**Kết quả tuần 2:** _______________

---

## Tuần 3: Xử lý lỗi, file, web và JOIN (27/12 – 2/1)

- [ ] CN 27/12: Try Catch, Throw, Log Message cấp Error; Copy, Move, Create Directory
  - [ ] Nâng cao: thử lại thao tác copy tối đa 3 lần, cách nhau 5 giây
- [ ] T2 28/12: Mini project 3: đăng nhập the-internet.herokuapp.com và ghi log
  - [ ] Nâng cao: thử đăng nhập sai 3 lần, ghi lại thông báo lỗi
- [ ] T3 29/12: Selector và Wait
  - [ ] Nâng cao: đổi selector sang ID, XPath và so sánh độ ổn định
- [ ] T4 30/12: SQL JOIN
  - [ ] Nâng cao: JOIN ba bảng khách hàng, đơn hàng và sản phẩm
- [ ] T5 31/12: Sửa lỗi mini project 3
  - [ ] Nâng cao: ghi log thời gian thực hiện từng bước
- [ ] T6 1/1: Bài tập JOIN
  - [ ] Nâng cao: LEFT JOIN tìm khách hàng chưa có đơn nào
- [ ] T7 2/1: Ghi nhật ký
  - [ ] Nâng cao: hướng dẫn 1 trang khi giao diện web thay đổi

**Mốc tuần 3:** log có cả trường hợp thành công và lỗi.
**Kết quả tuần 3:** _______________

---

## Tuần 4: Scraping, SQL nâng cao và phân tích nghiệp vụ (3/1 – 9/1)

- [ ] CN 3/1: Data Scraping bảng từ web; viết SRS mẫu
  - [ ] Nâng cao: gộp dữ liệu từ hai trang web thành một bảng
- [ ] T2 4/1: Mini project 4: lấy bảng từ web ghi vào Excel
  - [ ] Nâng cao: thêm cột phần trăm và xếp hạng
- [ ] T3 5/1: Indicator, Anchor
  - [ ] Nâng cao: bot tự chụp ảnh màn hình khi gặp lỗi
- [ ] T4 6/1: SQL HAVING, subquery
  - [ ] Nâng cao: subquery tìm đơn có giá trị cao hơn trung bình
- [ ] T5 7/1: Phỏng vấn giả lập (1 người, ghi lại quy trình)
  - [ ] Nâng cao: vẽ sơ đồ quy trình và xác nhận lại với người được phỏng vấn
- [ ] T6 8/1: Hoàn thiện SRS mẫu
  - [ ] Nâng cao: thêm mục rủi ro và cách xử lý
- [ ] T7 9/1: Ghi nhật ký
  - [ ] Nâng cao: tự đánh giá SRS theo tiêu chí rõ ràng, đầy đủ, kiểm thử được

**Mốc tuần 4:** SRS mẫu có đủ mục đích, người dùng, đầu vào, đầu ra, quy tắc và rủi ro.
**Kết quả tuần 4:** _______________

---

## Tuần 5: VB.NET và REFramework (10/1 – 16/1)

- [ ] CN 10/1: Script Python tạo 500 đơn hàng test (10% lỗi, có đáp án); học REFramework
  - [ ] Nâng cao: thêm 3 kiểu lỗi mới (ngày sai, trùng mã, số âm)
- [ ] T2 11/1: Tạo project Dự án A theo mẫu REFramework
  - [ ] Nâng cao: tách cấu hình ra Config.xlsx, không để giá trị cứng trong workflow
- [ ] T3 12/1: VB.NET cơ bản: Dim, If, For, Function
  - [ ] Nâng cao: hàm VB kiểm tra mã đơn hàng đúng định dạng
- [ ] T4 13/1: Đọc đơn hàng từ Excel vào Transaction
  - [ ] Nâng cao: xử lý ngoại lệ khi file Excel bị khóa
- [ ] T5 14/1: VB.NET List và Dictionary
  - [ ] Nâng cao: dùng Dictionary đếm số đơn theo trạng thái
- [ ] T6 15/1: Chạy thử 50 đơn đầu, sửa lỗi
  - [ ] Nâng cao: chạy 500 đơn và ghi số lỗi theo từng loại
- [ ] T7 16/1: Ghi nhật ký
  - [ ] Nâng cao: bảng tổng hợp lỗi theo loại từ kết quả 500 đơn

**Mốc tuần 5:** bot chạy hết 500 đơn mà không dừng giữa chừng.
**Kết quả tuần 5:** _______________

---

## Tuần 6: SQL Server và Dự án A (17/1 – 23/1)

- [ ] CN 17/1: Cài SQL Server Express; tạo bảng DonHang, TonKho, NhatKy
  - [ ] Nâng cao: thiết kế khóa chính và khóa ngoại, giải thích lý do
- [ ] T2 18/1: Database activities (Connect, Execute Query); đọc đơn "Mới"
  - [ ] Nâng cao: tham số hóa truy vấn để tránh SQL injection
- [ ] T3 19/1: SQL INSERT, UPDATE
  - [ ] Nâng cao: trigger ghi lại thay đổi trạng thái đơn
- [ ] T4 20/1: Cập nhật trạng thái đơn sau khi xử lý
  - [ ] Nâng cao: transaction cập nhật đơn và tồn kho cùng lúc
- [ ] T5 21/1: VB.NET: class và object cơ bản
  - [ ] Nâng cao: chạy 500 đơn và đo thời gian
- [ ] T6 22/1: Sửa lỗi
  - [ ] Nâng cao: thêm index cho truy vấn chọn đơn "Mới", so sánh thời gian
- [ ] T7 23/1: Ghi nhật ký
  - [ ] Nâng cao: tài liệu thiết kế database 1 trang

**Mốc tuần 6:** 50 đơn đầu được cập nhật đúng.
**Kết quả tuần 6:** _______________

---

## Tuần 7: Tồn kho, retry, email và log (24/1 – 30/1)

- [ ] CN 24/1: Kiểm tra tồn kho; đơn hết hàng chuyển "Lỗi"; Retry Scope
  - [ ] Nâng cao: phân loại lỗi tạm thời (thử lại được) và lỗi vĩnh viễn
- [ ] T2 25/1: Gửi email xác nhận (SMTP); ghi NhatKy từng đơn
  - [ ] Nâng cao: email cảnh báo quản lý khi lỗi vượt 5%
- [ ] T3 26/1: Chạy thử dữ liệu lỗi
  - [ ] Nâng cao: viết 5 kịch bản lỗi mới và kiểm tra bot xử lý đúng
- [ ] T4 27/1: Sửa lỗi phát hiện được
  - [ ] Nâng cao: khóa đơn khi đang xử lý để tránh xử lý trùng
- [ ] T5 28/1: Hoàn thiện luồng xử lý đơn
  - [ ] Nâng cao: sơ đồ trạng thái đơn (Mới, Đang xử lý, Đã xử lý, Lỗi)
- [ ] T6 29/1: VB.NET: xử lý ngoại lệ; ôn tập, ghi chú lỗi
  - [ ] Nâng cao: đọc log, tìm 3 chỗ có thể cải thiện
- [ ] T7 30/1: Ghi nhật ký
  - [ ] Nâng cao: hướng dẫn xử lý khi email không gửi được

**Mốc tuần 7:** luồng xử lý đơn hoàn chỉnh, có log và phân loại lỗi.
**Kết quả tuần 7:** _______________

---

## Tuần 8: Kiểm thử Dự án A (31/1 – 6/2)

- [ ] CN 31/1: Viết 10 test case
  - [ ] Nâng cao: test case cho từng nhánh, kể cả nhánh hiếm
- [ ] T2 1/2: Chạy test case, so với đáp án, sửa lỗi
  - [ ] Nâng cao: dùng UiPath Test Suite để tự động hóa test
- [ ] T3 2/2: Tài liệu vận hành Dự án A
  - [ ] Nâng cao: mục xử lý sự cố theo mức độ nghiêm trọng
- [ ] T4 3/2: Chạy đủ 500 đơn
  - [ ] Nâng cao: chạy 5.000 đơn, xem tỷ lệ lỗi có thay đổi không
- [ ] T5 4/2: Sửa lỗi còn lại
  - [ ] Nâng cao: bảng so sánh lỗi trước và sau khi sửa
- [ ] T6 5/2: Tổng kết Dự án A
  - [ ] Nâng cao: nhờ người khác đọc workflow và ghi góp ý
- [ ] T7 6/2: Ghi nhật ký
  - [ ] Nâng cao: sửa theo góp ý và ghi lại đã thay đổi gì

**Mốc tuần 8:** tỷ lệ xử lý đúng ít nhất 95% trên 500 đơn.
**Kết quả tuần 8:** _______________

---

## Tuần 9: Orchestrator và Dự án B (7/2 – 13/2)

- [ ] CN 7/2: Tạo tài khoản Orchestrator Community Cloud; triển khai bot Dự án A
  - [ ] Nâng cao: tạo hai môi trường (test và production), triển khai lên cả hai
- [ ] T2 8/2: Queue (Add Queue Item, Get Transaction Item); Mini project 9: gộp 12 file CSV
  - [ ] Nâng cao: xử lý khi một file thiếu cột, vẫn gộp các file còn lại
- [ ] T3 9/2: Assets; Roles và Users
  - [ ] Nâng cao: lưu mật khẩu trong Credential Asset, không để trong code
- [ ] T4 10/2: Xem log trên Orchestrator
  - [ ] Nâng cao: đặt cảnh báo khi số item lỗi vượt ngưỡng
- [ ] T5 11/2: Sửa lỗi Dự án B
  - [ ] Nâng cao: đo và tối ưu thời gian gộp 12 file
- [ ] T6 12/2: Ôn tập
  - [ ] Nâng cao: hướng dẫn triển khai bot lên Orchestrator, 1 trang
- [ ] T7 13/2: Ghi nhật ký
  - [ ] Nâng cao: chạy Dự án A từ queue với 500 item, ghi kết quả

**Mốc tuần 9:** Dự án A chạy từ queue trên Orchestrator.
**Kết quả tuần 9:** _______________

---

## Tuần 10: Dashboard Tableau và Triggers (14/2 – 20/2)

- [ ] CN 14/2: Tableau Public: dimension, measure, biểu đồ cột và đường
  - [ ] Nâng cao: biểu đồ hai trục so sánh số đơn và tỷ lệ lỗi
- [ ] T2 15/2: Mini project 10: dashboard 3 biểu đồ có bộ lọc
  - [ ] Nâng cao: calculated field tính tỷ lệ lỗi theo ngày
- [ ] T3 16/2: Xuất bản lên Tableau Public
  - [ ] Nâng cao: thêm chú thích và mô tả cho từng biểu đồ
- [ ] T4 17/2: Hoàn thiện dashboard
  - [ ] Nâng cao: tab riêng cho quản lý và cho nhân viên
- [ ] T5 18/2: Triggers và lịch chạy trên Orchestrator
  - [ ] Nâng cao: lịch chạy khác nhau cho hai môi trường
- [ ] T6 19/2: Ghi chú
  - [ ] Nâng cao: thử trigger khi có lỗi và ghi lại kết quả
- [ ] T7 20/2: Lưu link dashboard
  - [ ] Nâng cao: hướng dẫn đọc dashboard cho người không kỹ thuật

**Mốc tuần 10:** dashboard hoạt động, bot chạy theo lịch.
**Kết quả tuần 10:** _______________

---

## Tuần 11: Báo cáo tự động và Dự án B (21/2 – 27/2)

- [ ] CN 21/2: Báo cáo Excel nhiều sheet (Write Range)
  - [ ] Nâng cao: tạo biểu đồ trong Excel bằng code
- [ ] T2 22/2: Gửi email có file đính kèm, nội dung từ template
  - [ ] Nâng cao: email HTML có bảng dữ liệu trong nội dung
- [ ] T3 23/2: Windows Task Scheduler
  - [ ] Nâng cao: lịch báo cáo riêng cho từng nhóm người nhận
- [ ] T4 24/2: Log và thông báo thành công/thất bại
  - [ ] Nâng cao: cơ chế gửi lại email thất bại
- [ ] T5 25/2: Chạy thử toàn bộ luồng
  - [ ] Nâng cao: chạy với dữ liệu bẩn (thiếu cột, sai định dạng)
- [ ] T6 26/2: Sửa lỗi
  - [ ] Nâng cao: test case tự động cho Dự án B
- [ ] T7 27/2: Tài liệu vận hành Dự án B
  - [ ] Nâng cao: runbook khi email không gửi được

**Mốc tuần 11:** Dự án B chạy đầu đến cuối, có test case.
**Kết quả tuần 11:** _______________

---

## Tuần 12: Dự án tổng hợp (28/2 – 6/3)

- [ ] CN 28/2: Nhận yêu cầu mơ hồ, viết câu hỏi làm rõ
  - [ ] Nâng cao: viết lại yêu cầu thành SRS sau khi có câu trả lời
- [ ] T2 1/3: Thiết kế workflow và sơ đồ quy trình
  - [ ] Nâng cao: thiết kế để mở rộng sang nhiều loại hóa đơn
- [ ] T3 2/3: Chuẩn bị dữ liệu bẩn (hóa đơn và đơn hàng có lỗi)
  - [ ] Nâng cao: 15–20% lỗi thật (tên khác cách viết, ngày khác định dạng, mã trùng)
- [ ] T4 3/3: Xây dựng luồng đối chiếu
  - [ ] Nâng cao: gọi REST API thật, đọc JSON
- [ ] T5 4/3: Xử lý lỗi, ghi log, dùng Credential Asset
  - [ ] Nâng cao: lưu thông tin nhạy cảm bằng Credential Asset
- [ ] T6 5/3: Chạy thử trên Orchestrator
  - [ ] Nâng cao: chạy trên hai môi trường
- [ ] T7 6/3: Ghi nhật ký
  - [ ] Nâng cao: viết test case và tính tỷ lệ phủ

**Mốc tuần 12:** bot đối chiếu được dữ liệu bẩn, có test và log.
**Kết quả tuần 12:** _______________

---

## Tuần 13: Hoàn thiện và chứng chỉ (7/3 – 13/3)

- [ ] CN 7/3: Hoàn thiện tài liệu dự án tổng hợp
  - [ ] Nâng cao: viết phần "bài học và điều sẽ làm khác"
- [ ] T2 8/3: Ôn tập thi UiPath Certified RPA Developer Foundation
  - [ ] Nâng cao: làm đề thi thử và phân tích câu sai
- [ ] T3 9/3: Ôn lại các phần yếu
  - [ ] Nâng cao: giải thích REFramework cho một người mới
- [ ] T4 10/3: Luyện thuyết trình tiếng Anh 5–7 phút
  - [ ] Nâng cao: thuyết trình trước một người khác và nhận góp ý
- [ ] T5 11/3: Chuẩn bị portfolio
  - [ ] Nâng cao: viết mô tả từng dự án theo kiểu case study
- [ ] T6 12/3: Quay video demo
  - [ ] Nâng cao: thêm phụ đề tiếng Anh
- [ ] T7 13/3: Ghi nhật ký
  - [ ] Nâng cao: kế hoạch học tiếp sau khóa

**Mốc tuần 13:** sẵn sàng thi chứng chỉ và có portfolio.
**Kết quả tuần 13:** _______________

---

## Tuần 14: CV và phỏng vấn (14/3 – 20/3)

- [ ] CN 14/3: Viết CV (bài toán, cách giải, kết quả đo được)
  - [ ] Nâng cao: CV bằng tiếng Anh và tiếng Trung
- [ ] T2 15/3: Chỉnh CV theo từng tin tuyển dụng
  - [ ] Nâng cao: thư xin việc riêng cho từng tin
- [ ] T3 16/3: Luyện phỏng vấn kỹ thuật (giải thích dự án)
  - [ ] Nâng cao: trả lời 10 câu hỏi về xử lý lỗi và thiết kế
- [ ] T4 17/3: Luyện phỏng vấn nghiệp vụ
  - [ ] Nâng cao: đóng vai người phỏng vấn để luyện người khác
- [ ] T5 18/3: Ôn tập và đọc lại tài liệu dự án
  - [ ] Nâng cao: sửa lỗi trong tài liệu
- [ ] T6 19/3: Tìm và ghi lại 10 tin tuyển dụng phù hợp
  - [ ] Nâng cao: ghi lại yêu cầu của từng tin
- [ ] T7 20/3: Nộp đơn ứng tuyển đầu tiên
  - [ ] Nâng cao: nộp ít nhất 5 đơn trong tuần

**Mốc tuần 14:** đã nộp đơn và có lịch phỏng vấn đầu tiên.
**Kết quả tuần 14:** _______________

---

## Tổng kết

- Số tuần hoàn thành: ____ / 14
- Dự án A đạt mốc: [ ]
- Dự án B đạt mốc: [ ]
- Dự án tổng hợp đạt mốc: [ ]
- Đã thi chứng chỉ: [ ]
- Đã nộp đơn: [ ]
