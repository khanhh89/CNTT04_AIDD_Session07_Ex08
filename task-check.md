# Kết quả rà soát plan và tự kiểm hai task đầu

Dự án: bản sao `starter-booking-app` tại `CNTT04_AIDD_Session07_Ex08`.
Spec gốc đã chép nguyên văn (không sửa): `docs/specs/equipment-request.md`.
Kế hoạch triển khai: `docs/plans/equipment-request.md`.

## 1. Các chỗ đã duyệt và sửa trong plan trước khi viết code

Bản nháp plan ban đầu từ agent có đủ thứ tự dữ liệu -> API -> màn hình, nhưng sau khi đọc kỹ mình đã sửa 4 điểm trước khi cho viết code:

1. **Tách màn hình thành hai task nhỏ (Task 3 và Task 4):** Bản nháp gộp cả `BookingForm.jsx` và `MyBookings.jsx` vào chung một Task 3. Mình tách riêng Task 3 (màn Đặt phòng) và Task 4 (màn Lịch của tôi) để dễ kiểm độc lập từng màn.
2. **Bổ sung bước kiểm chạy lặp lại migration ở Task 1:** Ngoài kiểm 3 dòng dữ liệu cũ (id 1, 2, 3) còn nguyên và có cột `equipment = '[]'`, thêm bước chạy `npm run show:bookings` lần hai để chắc chắn không lỗi trùng cột khi khởi động lại server.
3. **Bổ sung ca biên cho API ở Task 2:** Thêm ca kiểm `equipment` không phải mảng (ví dụ chuỗi `"Máy chiếu"`), ca cố tình gửi `equipment` khác khi gọi `PATCH /api/bookings/:id/reschedule` (phải bỏ qua, giữ nguyên thiết bị cũ), và bổ sung bước kiểm 3 màn cũ trên `http://localhost:5190` sau Task 2.
4. **Thêm mục câu hỏi khi thấy spec còn thiếu:** Đúng quy tắc không tự sửa spec, mình ghi riêng 4 điểm còn mở ở cuối `docs/plans/equipment-request.md` để hỏi lại chị Linh (gửi trùng tên thiết bị, truyền `equipment` trong request đổi giờ, câu báo lỗi cụ thể, và trạng thái 3 ô đánh dấu sau khi đặt phòng xong).

## 2. Bảng tự kiểm hai task đầu

| Task | Cách kiểm | Bạn đã làm gì | Thấy gì | Đạt? |
|---|---|---|---|---|
| 1 (Dữ liệu - `server/db.js`) | Giữ sẵn `server/data.db` có 3 lịch cũ (id 1, 2, 3). Chạy `npm run show:bookings` 2 lần liên tiếp để kiểm cột `equipment` và xác nhận dữ liệu cũ còn nguyên, không lỗi trùng cột. | Tạo trước `server/data.db` từ bản gốc (3 dòng: id 1 Họp nhóm tuần, id 2 Demo cho khách, id 3 Phỏng vấn). Sau khi sửa `server/db.js`, chạy `npm run show:bookings` 2 lần liên tiếp. | Cả 2 lần đều chạy không lỗi. Bảng `bookings` có thêm cột `equipment` với giá trị `'[]'` cho đủ 3 dòng cũ (id 1, 2, 3 giữ nguyên thông tin). | Đạt |
| 2 (API - `server/index.js`) | Chạy `npm run server`, gọi lần lượt: (1) `GET /api/bookings` kiểm lịch cũ; (2) `POST /api/bookings` với `["Micro", "Máy chiếu"]`; (3) `POST` không gửi `equipment`; (4) `POST` với `["Tivi"]` và với chuỗi `"Máy chiếu"`; (5) `PATCH /api/bookings/:id/reschedule` (thử gửi kèm `equipment: ["Bảng trắng"]`); (6) chạy `npm run show:bookings` và `npm run build`. | Khởi chạy server tại `http://localhost:5191` và gửi đầy đủ các yêu cầu trên bằng `fetch`, sau đó chạy `npm run show:bookings` và `npm run build`. | (1) `GET` trả đủ 3 lịch cũ với `equipment: []`. (2) `POST` `["Micro", "Máy chiếu"]` trả 201, lưu và trả đúng thứ tự `["Máy chiếu", "Micro"]` (id 4). (3) `POST` không gửi `equipment` trả 201, lưu `[]` (id 5). (4) `POST` với `["Tivi"]` và `"Máy chiếu"` đều trả 400 `{"error":"Thiết bị không hợp lệ"}`, không tạo dòng mới. (5) `PATCH /api/bookings/4/reschedule` trả 200, dòng cũ id 4 ghi `cancelled_at`, dòng mới id 6 vẫn giữ nguyên `["Máy chiếu", "Micro"]`. (6) `vite build` xong sau 1.44s, không lỗi. | Đạt |

## 3. Kiểm tra dữ liệu cũ và ba màn cũ

- **Dữ liệu cũ trong `server/data.db`:** Kiểm bằng `npm run show:bookings` sau cả Task 1 và Task 2, 3 lịch đặt ban đầu (`id 1` Nam - Họp nhóm tuần, `id 2` Nam - Demo cho khách, `id 3` Hà - Phỏng vấn) vẫn còn nguyên vẹn, `cancelled_at` là `null`, `equipment` là `'[]'`.
- **Ba màn cũ trên `http://localhost:5190`:** Chạy đồng thời `npm run server` và `npm run dev`:
  - Màn `Phòng họp`: tải qua proxy `/api/rooms` đủ 3 phòng (Phòng Sen, Phòng Trúc, Phòng Mai) và nút "Đặt phòng này" hiển thị bình thường (xem `evidence/03-app-localhost-5190.png`).
  - Màn `Đặt phòng`: payload cũ chưa có trường `equipment` vẫn được `POST /api/bookings` chấp nhận (HTTP 201, lưu `[]`).
  - Màn `Lịch của tôi`: proxy `/api/bookings?owner=Nam` trả về đủ các lịch chưa hủy của Nam (gồm 2 lịch cũ id 1, 2 và 2 lịch thử id 5, 6), không ảnh hưởng cấu trúc trường dữ liệu cũ của giao diện.
- **Phạm vi thực hiện:** Chỉ làm xong và kiểm đạt 2 task đầu (Task 1 và Task 2); chưa sửa các tệp giao diện ở Task 3 và Task 4 theo đúng yêu cầu đề bài.
