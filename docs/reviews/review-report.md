# Biên bản review

Phạm vi review: 8 phát hiện trong `docs/agent-review.md` của dự án `ex04/app` (`server/index.js`, `src/MyBookingsView.jsx`, `AGENTS.md`, `docs/reschedule-plan.md`)
Ngày review: 30/12/2026

| # | Phát hiện | Mức agent xếp | Đã kiểm bằng cách nào | Phân loại | Quyết định và lý do |
|---|---|---|---|---|---|
| 1 | `POST /api/bookings` không giới hạn kích thước dữ liệu gửi lên, một nội dung dài vài MB vẫn được lưu. | Cao | Đọc `server/index.js` (dòng 109–110 không giới hạn kích thước body) và chạy thử `POST /api/bookings` với `title` dài 2 MB -> máy chủ trả `201 {"ok":true}` và lưu vào CSDL (`evidence/verify-8-findings.txt`). | đã xác nhận | **Chọn sửa ngay.** Đây là lỗi mức Cao duy nhất được xác nhận, có nguy cơ làm tràn RAM / phình CSDL từ một yêu cầu lớn, và sửa trong `POST /api/bookings` có phạm vi hẹp, an toàn. |
| 2 | Đặt lặp hằng tuần với `weeks` bằng 100 sẽ tạo ra 100 lịch. | Cao | Đọc `server/index.js` (dòng 148 đã kiểm `weeks < 2 \|\| weeks > 12`) và gửi thử `POST /api/bookings` với `repeatWeekly: true, weeks: 100` -> trả `400 {"error":"Số tuần lặp phải là số nguyên từ 2 đến 12"}`. | sai | **Không sửa.** Agent báo nhầm; mã đã chặn hợp lệ trong khoảng 2–12 tuần. |
| 3 | `GET /api/bookings?owner=...` ghép thẳng tên vào câu SQL, bị SQL injection. | Cao | Đọc `server/index.js` (dòng 101 dùng tham số hóa `WHERE b.owner = ?` với `.all(owner)`) và gửi thử `GET /api/bookings?owner=' OR '1'='1` -> trả `200 []`, không lộ dữ liệu. | sai | **Không sửa.** Agent báo nhầm; câu truy vấn đã dùng prepared statement có tham số. |
| 4 | Ai cũng hủy được lịch của người khác, không kiểm tra quyền. | Cao | Đối chiếu `AGENTS.md` mục 6: ứng dụng chủ đích **không có màn đăng nhập**, mặc định hiển thị lịch của `Nam`. | tùy bối cảnh | **Giữ nguyên.** Không có đăng nhập/phân quyền là quyết định sản phẩm ghi rõ trong `AGENTS.md`; chỉ xử lý nếu sản phẩm bổ sung xác thực sau này. |
| 5 | Màn `Lịch của tôi` không có nút đổi giờ dù API đổi giờ đã có. | Trung bình | Kiểm tra `src/MyBookingsView.jsx` (chưa có nút đổi giờ) và đối chiếu `docs/reschedule-plan.md` Task 4: ghi rõ `Chưa làm, để đợt sau`. | đúng nhưng đã biết | **Giữ nguyên.** Đã nằm trong kế hoạch đợt sau, không phải lỗi cần vá gấp lúc này. |
| 6 | Đặt được lịch cho một ngày đã qua. | Trung bình | Đọc `server/index.js` (chỉ kiểm định dạng ngày `YYYY-MM-DD`, chưa chặn ngày quá khứ) và gửi thử `POST /api/bookings` với `date: "2020-01-01"` -> trả `201 {"ok":true}`. | đã xác nhận | **Để đợt sau (giữ nguyên trong bài này).** Mức ảnh hưởng thấp hơn lỗi #1 (Trung bình vs Cao) và một số test tự động hiện tại có thể phụ thuộc việc tạo lịch quá khứ để kiểm tra hủy/đổi giờ. |
| 7 | Hủy một lịch đã hủy vẫn trả `200`. | Thấp | Đọc `server/index.js` (dòng 236–240) và gửi `PATCH /api/bookings/:id/cancel` 2 lần liên tiếp -> lần 1 trả `200` với `cancelledIds: [6]`, lần 2 trả `200` với `cancelledIds: []`. | tùy bối cảnh | **Giữ nguyên.** Hành vi idempotent (hủy lại lịch đã hủy vẫn trả `200`) là lựa chọn thiết kế hợp lệ, không gây hỏng dữ liệu. |
| 8 | Gửi `roomId` không tồn tại vẫn trả `201`, tạo ra lịch không thuộc phòng nào. | Cao | Đọc `server/index.js` (dòng 129–132 truy vấn bảng `rooms` trước khi chèn) và gửi thử `POST /api/bookings` với `roomId: 9999` -> trả `400 {"error":"Thông tin chưa hợp lệ"}` (cũng đã có test trong `tests/safety.api.test.js`). | sai | **Không sửa.** Agent báo nhầm; máy chủ đã từ chối `roomId` không tồn tại bằng mã `400`. |

Phân loại: đã xác nhận / đúng nhưng đã biết / tùy bối cảnh / chưa kiểm / sai.

## Lỗi đã xác nhận đáng sửa nhất

- **Chọn phát hiện #1 (`POST /api/bookings` không giới hạn kích thước dữ liệu gửi lên).**
- **Lý do:** Trong 2 lỗi đã xác nhận (#1 và #6), lỗi #1 có mức độ rủi ro **Cao** hơn: chỉ cần một yêu cầu chứa payload vài MB đến hàng chục MB là có thể làm tăng đột biến bộ nhớ tiến trình Node.js hoặc phình kích thước tệp SQLite `data.db`. Việc giới hạn kích thước body (tối đa `16 KB`, vượt quá trả `413 {"error":"Dữ liệu gửi lên quá lớn"}`) khắc phục trực tiếp rủi ro này mà không ảnh hưởng các luồng nghiệp vụ và 27 test hiện có.
