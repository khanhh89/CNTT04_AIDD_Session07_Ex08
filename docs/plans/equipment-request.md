# Plan: Ghi thiết bị cần chuẩn bị

- Tham chiếu spec: `docs/specs/equipment-request.md` (giữ nguyên, không sửa trong quá trình làm).
- Quy ước áp dụng: `AGENTS.md` (giao diện và lỗi tiếng Việt; tên biến, hàm, tệp tiếng Anh; hủy ghi `cancelled_at`, đổi giờ hủy dòng cũ và thêm dòng mới).
- Thứ tự thực hiện: Dữ liệu (Task 1) -> API (Task 2) -> Màn hình Đặt phòng (Task 3) -> Màn hình Lịch của tôi (Task 4).
- Nguyên tắc làm việc: chỉ bắt đầu task sau khi task trước đã kiểm đạt.

## Task 1: Dữ liệu - Thêm cột thiết bị vào bảng `bookings`

- Tệp thay đổi: `server/db.js`
- Việc cần làm:
  1. Trong câu lệnh `CREATE TABLE IF NOT EXISTS bookings`, bổ sung cột `equipment TEXT NOT NULL DEFAULT '[]'` để lưu danh sách thiết bị dưới dạng JSON mảng.
  2. Trong phần kiểm tra schema bảng hiện có (`PRAGMA table_info(bookings)`), nếu chưa có cột `equipment` thì chạy `ALTER TABLE bookings ADD COLUMN equipment TEXT NOT NULL DEFAULT '[]'` (giống cách dự án đang xử lý cột `cancelled_at`).
  3. Không xóa hay ghi đè `server/data.db` để toàn bộ lịch đặt cũ được giữ nguyên.
- Cách kiểm:
  1. Đảm bảo `server/data.db` đang có sẵn 3 lịch mẫu cũ (id 1, 2, 3) trước khi chạy code mới.
  2. Chạy `npm run show:bookings`: bảng kết quả vẫn đủ 3 dòng cũ (id 1, 2, 3 với đầy đủ tên phòng, người đặt, tiêu đề, ngày giờ) và có thêm cột `equipment` mang giá trị `'[]'`.
  3. Chạy lại `npm run show:bookings` lần thứ hai để chắc chắn migration không báo lỗi trùng cột khi chạy lặp lại.

## Task 2: API - Kiểm tra, lưu, trả về và giữ nguyên thiết bị khi đổi giờ

- Tệp thay đổi: `server/index.js`
- Việc cần làm:
  1. Khai báo danh sách thiết bị hợp lệ theo đúng thứ tự trong spec:
     `const ALLOWED_EQUIPMENT = ['Máy chiếu', 'Micro', 'Bảng trắng'];`
  2. Viết hàm `parseEquipment(input)`:
     - Nếu `input === undefined` hoặc `input === null`: trả về hợp lệ với mảng rỗng `[]` (tương thích ngược với màn Đặt phòng cũ khi chưa gửi trường `equipment`).
     - Nếu `input` không phải mảng, hoặc có bất kỳ phần tử nào không nằm trong `ALLOWED_EQUIPMENT` (ví dụ `"Tivi"`): trả về lỗi.
     - Nếu hợp lệ: lọc phần tử trùng và sắp xếp lại đúng theo thứ tự `ALLOWED_EQUIPMENT` (`Máy chiếu`, `Micro`, `Bảng trắng`).
  3. Viết hàm `deserializeEquipment(raw)` chuyển chuỗi JSON từ cột `equipment` thành mảng chuỗi đã sắp đúng thứ tự (nếu `raw` rỗng hoặc `null` thì trả `[]`).
  4. Cập nhật `BOOKING_SELECT` lấy thêm `b.equipment`, trả về trường `equipment` dạng mảng ở `GET /api/bookings` (cả có và không có `?owner=...`) và trong phản hồi `{ok: true, booking}` của `PATCH /api/bookings/:id/reschedule`.
  5. Cập nhật `POST /api/bookings`:
     - Kiểm tra `body.equipment` bằng `parseEquipment`; nếu không hợp lệ thì trả HTTP `400` với `{error: 'Thiết bị không hợp lệ'}` và không lưu vào cơ sở dữ liệu.
     - Nếu hợp lệ thì lưu `JSON.stringify(equipment)` vào cột `equipment`.
  6. Cập nhật `PATCH /api/bookings/:id/reschedule`:
     - Đọc thêm cột `equipment` từ bản ghi `existing`.
     - Khi hủy dòng cũ và tạo dòng mới trong transaction, chép nguyên `existing.equipment` sang dòng mới (bỏ qua nếu payload cố tình gửi `equipment` khác, đúng phạm vi không cho sửa thiết bị sau khi đặt).
- Cách kiểm:
  1. Khởi chạy `npm run server` (`http://localhost:5191`).
  2. Gọi `GET /api/bookings`: đủ 3 lịch cũ, mỗi lịch có `equipment: []`.
  3. Gọi `POST /api/bookings` gửi `equipment: ["Micro", "Máy chiếu"]`: nhận HTTP `201`; gọi `GET /api/bookings` thấy lịch mới lưu đúng thứ tự `["Máy chiếu", "Micro"]`.
  4. Gọi `POST /api/bookings` không gửi trường `equipment`: nhận HTTP `201`, lưu `equipment: []`.
  5. Gọi `POST /api/bookings` gửi `equipment: ["Tivi"]` và một lượt gửi `equipment: "Máy chiếu"` (không phải mảng): cả hai trả HTTP `400` kèm lời báo lỗi tiếng Việt; kiểm tra lại bằng `npm run show:bookings` không phát sinh lịch mới.
  6. Gọi `PATCH /api/bookings/:id/reschedule` cho lịch vừa tạo ở bước 3 (kể cả thử truyền thêm `equipment: ["Bảng trắng"]` trong body): trả HTTP `200`, lịch mới vẫn giữ nguyên `equipment: ["Máy chiếu", "Micro"]`, dòng cũ được ghi `cancelled_at`.
  7. Khởi chạy `npm run dev` (`http://localhost:5190`), mở đủ 3 màn cũ (Phòng họp, Đặt phòng, Lịch của tôi) và xác nhận hiển thị và thao tác không bị lỗi; kiểm tra `server/data.db` vẫn còn nguyên 3 lịch cũ ban đầu.

## Task 3: Màn hình Đặt phòng - Thêm 3 ô đánh dấu thiết bị

- Tệp thay đổi: `src/BookingForm.jsx`, `src/styles.css`
- Việc cần làm:
  1. Thêm `equipment: []` vào state mặc định của form (3 ô mặc định không chọn).
  2. Hiển thị 3 ô đánh dấu theo đúng thứ tự: `Máy chiếu`, `Micro`, `Bảng trắng`.
  3. Khi gửi biểu mẫu `POST /api/bookings`, đính kèm `equipment` theo thứ tự chuẩn và header `'content-type': 'application/json'`.
  4. Chỉnh lại CSS riêng cho nhóm checkbox trong `src/styles.css` để không bị ăn theo rule `input { width: 100% }`.
- Cách kiểm:
  1. Mở màn Đặt phòng trên `http://localhost:5190`: thấy đủ 3 ô đánh dấu mặc định chưa chọn, giao diện không bị vỡ dòng.
  2. Chọn `Micro` trước rồi chọn `Máy chiếu`, bấm Đặt phòng: báo "Đã đặt phòng", kiểm tra `GET /api/bookings` thấy lịch mới có `["Máy chiếu", "Micro"]`.
  3. Đặt thêm một lịch không đánh dấu ô nào: kiểm tra `GET /api/bookings` thấy `equipment: []`.

## Task 4: Màn hình Lịch của tôi - Hiện dòng "Cần: ..." trên thẻ lịch

- Tệp thay đổi: `src/MyBookings.jsx`, `src/styles.css`
- Việc cần làm:
  1. Trên mỗi thẻ `.booking-card`, nếu `booking.equipment` có phần tử thì hiện `<p className="booking-equipment">Cần: ...</p>` theo đúng thứ tự `Máy chiếu, Micro, Bảng trắng`. Nếu rỗng thì không hiện dòng này.
  2. Không thêm phần sửa thiết bị trong form Đổi giờ; sau khi đổi giờ, cập nhật thẻ từ `result.booking` trả về.
  3. Thêm style `.booking-equipment` đồng bộ với thẻ lịch hiện có.
- Cách kiểm:
  1. Chạy `npm run build` không lỗi.
  2. Kiểm đủ 5 tiêu chí nghiệm thu trong `docs/specs/equipment-request.md` trên `http://localhost:5190`:
     - Lịch chọn `Micro` và `Máy chiếu` hiện đúng `Cần: Máy chiếu, Micro`.
     - Lịch không chọn thiết bị không có dòng `Cần`.
     - Đổi giờ lịch có thiết bị xong thẻ vẫn hiện đủ `Cần: Máy chiếu, Micro`.
     - Gọi API với `"Tivi"` bị từ chối, tải lại không thấy lịch mới.
     - Các lịch cũ có từ trước vẫn hiện bình thường.

## Các điểm spec còn thiếu ghi lại để hỏi chị Linh

1. Khi gọi API gửi trùng tên thiết bị (ví dụ `["Micro", "Micro"]`), hệ thống nên tự gộp thành một hay từ chối báo lỗi? (Hiện tạm chốt tự gộp ở Task 2.)
2. Khi gọi API đổi giờ (`PATCH /api/bookings/:id/reschedule`) mà request cố tình kèm trường `equipment`, hệ thống nên bỏ qua và giữ thiết bị cũ hay trả lỗi HTTP 400? (Hiện tạm chốt bỏ qua và giữ nguyên thiết bị cũ.)
3. Lời báo lỗi cụ thể khi truyền thiết bị ngoài 3 loại cho phép có cần câu chữ cố định không? (Hiện tạm trả `"Thiết bị không hợp lệ"`.)
4. Ở màn Đặt phòng (Task 3), sau khi đặt phòng thành công thì 3 ô đánh dấu thiết bị có tự bỏ chọn về mặc định hay giữ lại trạng thái vừa chọn?
