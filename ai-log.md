# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Soạn script kiểm thử chạy trực tiếp vào máy chủ `ex04/app` để kiểm chứng thực tế các phát hiện trong `docs/agent-review.md` (#1 payload 2 MB, #2 `weeks=100`, #3 SQL injection `owner=' OR '1'='1`, #6 ngày quá khứ `2020-01-01`, #7 hủy lịch đã hủy, #8 `roomId=9999`), không sửa code dự án. | Trả về script Node gửi lần lượt các yêu cầu thật tới server tạm dùng DB riêng và in mã HTTP + nội dung trả về. | Tự chạy script và đối chiếu từng dòng với `server/index.js`, `AGENTS.md`, `docs/reschedule-plan.md`, `src/MyBookingsView.jsx`; lưu kết quả vào `evidence/verify-8-findings.txt` và lập `docs/reviews/review-report.md`. |
| 2 | Chỉ sửa đúng phát hiện #1: giới hạn kích thước request body của `POST /api/bookings` tối đa 16 KB (vượt quá trả `413` kèm thông báo tiếng Việt), kèm test mới trong `tests/safety.api.test.js`. Giữ nguyên toàn bộ các mục khác (#2–#8), không đụng file nào ngoài phạm vi. | Thêm test `rejects an oversized booking payload with 413` trong `tests/safety.api.test.js` và thêm bộ đếm byte `MAX_BOOKING_BODY_BYTES = 16 * 1024` trong `POST /api/bookings` ở `server/index.js`. | Chạy test đỏ trước (`201 !== 413`, lưu `evidence/test-red.txt`), chạy test sau khi sửa (`28/28 pass`, lưu `evidence/test-green.txt`), kiểm `git diff --stat` (`evidence/git-diff-stat.txt`) thấy chỉ có 2 file đổi (`server/index.js`, `tests/safety.api.test.js`). |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Bản `docs/agent-review.md` ban đầu do agent review tự động tạo có 3 phát hiện **sai hoàn toàn** (#2 `weeks=100`, #3 SQL injection, #8 `roomId=9999`), 1 phát hiện **đúng nhưng đã biết** trong plan (#5), và 2 phát hiện **tùy bối cảnh** (#4 không đăng nhập theo `AGENTS.md`, #7 idempotent cancel). Nếu giao "sửa hết đi" mà không kiểm thì sẽ sửa sai hoặc phá quyết định sản phẩm.
- Phát hiện bằng cách nào: Đọc trực tiếp `server/index.js`, `AGENTS.md`, `docs/reschedule-plan.md` và tự chạy yêu cầu thật vào server (`evidence/verify-8-findings.txt`).
- Đã xử lý và kiểm lại ra sao: Phân loại đủ 8 phát hiện trong `docs/reviews/review-report.md`, chỉ chọn sửa lỗi #1 (mức Cao duy nhất được xác nhận), và xác nhận `git diff --stat` không chạm bất kỳ file nào ngoài phạm vi.
