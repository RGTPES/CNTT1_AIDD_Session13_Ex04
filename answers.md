# Bài 04: Tám phát hiện, không phải cái nào cũng đúng

## 1. Biên bản phân loại 8 phát hiện
- Đã lập đầy đủ theo mẫu tại [`docs/reviews/review-report.md`](docs/reviews/review-report.md) kèm bằng chứng chạy thử thực tế tại [`evidence/verify-8-findings.txt`](evidence/verify-8-findings.txt).
- Tổng kết phân loại:
  - **Đã xác nhận (2):** #1 (không giới hạn kích thước body `POST /api/bookings`), #6 (đặt được ngày quá khứ).
  - **Sai (3):** #2 (`weeks=100` đã bị chặn trả `400`), #3 (`owner` đã dùng prepared statement `?`, không bị SQLi), #8 (`roomId` không tồn tại đã trả `400`).
  - **Đúng nhưng đã biết (1):** #5 (nút đổi giờ trên `Lịch của tôi` ghi rõ trong `docs/reschedule-plan.md` Task 4 là "Chưa làm, để đợt sau").
  - **Tùy bối cảnh (2):** #4 (ứng dụng chủ đích không có đăng nhập theo `AGENTS.md`), #7 (hủy lại lịch đã hủy trả `200` theo kiểu idempotent).

## 2. Lỗi đã xác nhận chọn sửa và lý do
- **Chọn lỗi #1:** `POST /api/bookings` không giới hạn kích thước dữ liệu gửi lên.
- **Lý do:** Đây là lỗi mức **Cao** duy nhất được xác nhận (nguy cơ tràn bộ nhớ / phình tệp SQLite từ một yêu cầu lớn), phạm vi sửa hẹp và không làm vỡ bộ 27 test hiện có.

## 3. Kiểm tra `git diff --stat` sau khi sửa
Kết quả `git diff --stat` (lưu tại `evidence/git-diff-stat.txt`, commit `1b07c02`):

```text
 server/index.js          | 15 ++++++++++++++-
 tests/safety.api.test.js |  8 ++++++++
 2 files changed, 22 insertions(+), 1 deletion(-)
```

- **Kết luận:** Không có bất kỳ tệp mã nào đổi ngoài phạm vi. Các mục #2–#8 đều được giữ nguyên. Toàn bộ `28/28` test đều qua (`evidence/test-green.txt`).
