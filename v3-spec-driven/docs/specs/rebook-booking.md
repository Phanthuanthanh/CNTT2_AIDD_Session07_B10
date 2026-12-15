# Spec: Đặt lại lịch cũ cho ngày khác

## Vấn đề
Lễ tân thường xuyên phải đặt lại các cuộc họp định kỳ hoặc của khách quen với cùng phòng, người đặt, nội dung và khung giờ, chỉ khác ngày, thay vì phải nhập lại toàn bộ biểu mẫu từ đầu.

## Phạm vi
- Làm:
  - Thêm nút **Đặt lại** trên từng thẻ lịch trong màn **Lịch của tôi** (`MyBookings.jsx`) để mở form chọn ngày mới và tạo bản sao lịch cho ngày đó.
  - Thêm API `POST /api/bookings/:id/rebook` nhận `{ date }` (`YYYY-MM-DD`) để tạo lịch mới dựa trên lịch gốc (giữ nguyên lịch gốc).
  - Kiểm tra đầy đủ ở **máy chủ**: ngày hợp lệ (`YYYY-MM-DD`), không phải ngày đã qua, lịch gốc tồn tại và chưa hủy, không trùng giờ với lịch còn hiệu lực khác.
- Không làm:
  - Không sửa hoặc hủy lịch gốc khi đặt lại.
  - Không cho đổi phòng, tiêu đề, hoặc giờ trong thao tác Đặt lại (đã có chức năng Đổi giờ riêng).
  - Không thay đổi dữ liệu mẫu sẵn có hoặc xóa dòng khỏi bảng `bookings`.

## Hành vi
1. **Giao diện (`src/MyBookings.jsx`)**:
   - Trên mỗi thẻ lịch (khi không ở chế độ Xác nhận hủy hoặc Đổi giờ), hiển thị nút **Đặt lại** (`.btn-secondary`).
   - Khi bấm **Đặt lại**, mở form inline ngay trong thẻ lịch đó gồm:
     - Ô chọn ngày `<input type="date">` (mặc định là ngày hôm nay hoặc để người dùng chọn ngày mới).
     - Nút **Xác nhận đặt lại** (`.btn-primary`, màu `#b3121b`, bo góc `8px`) và nút **Đóng** (`.btn-secondary`).
     - Khu vực hiển thị lỗi tiếng Việt nếu có.
   - Khi bấm **Xác nhận đặt lại**:
     - Gọi `POST /api/bookings/:id/rebook` với `{ date }`.
     - Nếu thành công (`201`): thêm bản ghi `booking` mới vào danh sách (giữ nguyên lịch cũ), sắp xếp lại theo `date` tăng dần rồi `startTime` tăng dần, đóng form đặt lại và hiển thị thông báo ngắn bằng tiếng Việt (vd. `"Đã đặt lại lịch cho ngày mới"`).
     - Nếu lỗi (`400` / `404` / `409`): giữ form mở và hiển thị nguyên thông báo `result.error` từ máy chủ.
2. **Máy chủ (`server/index.js`)**:
   - Endpoint: `POST /api/bookings/:id/rebook`, đọc JSON `{ date }`.
   - Kiểm tra `date`:
     - Nếu thiếu, sai định dạng `YYYY-MM-DD`, hoặc không phải ngày lịch hợp lệ (vd. `2026-02-30`): trả `400` với `{ error: "Ngày đặt lại không hợp lệ" }`.
     - Nếu `date < hôm nay` (so sánh chuỗi `YYYY-MM-DD` theo ngày địa phương hiện tại của máy chủ): trả `400` với `{ error: "Không thể đặt lại cho ngày đã qua" }`.
   - Tìm lịch gốc: `SELECT id, room_id, owner, title, date, start_time, end_time FROM bookings WHERE id = ? AND cancelled_at IS NULL`.
     - Nếu không tìm thấy (không tồn tại hoặc đã bị hủy): trả `404` với `{ error: "Không tìm thấy lịch đặt" }`.
   - Kiểm tra trùng giờ trên `(existing.room_id, date)` với `cancelled_at IS NULL AND start_time < existing.end_time AND end_time > existing.start_time`:
     - Nếu trùng: trả `409` với `{ error: "Phòng đã có người đặt trong giờ này" }`.
   - Thêm dòng mới vào `bookings` với `(existing.room_id, existing.owner, existing.title, date, existing.start_time, existing.end_time)` (không cập nhật `cancelled_at` của lịch gốc).
   - Truy vấn lại bản ghi vừa tạo theo `BOOKING_SELECT` và trả HTTP `201` với `{ ok: true, booking }`.

## Trường hợp biên
- **Lịch gốc có ngày ở quá khứ (`existing.date < hôm nay`)**: vẫn cho phép đặt lại miễn `date` mới `>= hôm nay` và không trùng giờ.
- **Chọn lại đúng ngày cũ của lịch gốc**: bị từ chối `409` vì chính lịch gốc đang còn hiệu lực chiếm khung giờ đó.
- **Ngày đích có lịch đã hủy (`cancelled_at IS NOT NULL`)**: không tính là trùng giờ; đặt lại thành công.
- **Lịch gốc đã bị hủy**: máy chủ từ chối `404`, không tạo lịch mới.
- **Ngày sai định dạng / không tồn tại / ngày đã qua**: máy chủ từ chối `400` (kể cả gọi API trực tiếp không qua UI).

## Tiêu chí nghiệm thu
1. Đặt lại một lịch đang hoạt động sang ngày tương lai còn trống -> `201`, tạo lịch mới, lịch cũ vẫn còn nguyên, UI hiện đủ cả 2 thẻ lịch với định dạng `Thứ ..., DD/MM`.
2. Đặt lại sang ngày bị trùng giờ -> `409`, báo `"Phòng đã có người đặt trong giờ này"`, không tạo bản ghi mới.
3. Đặt lại từ một lịch đã hủy -> `404`; đặt lại sang ngày có lịch đã hủy cùng giờ -> `201` thành công.
4. Đặt lại sang ngày đã qua -> `400`, không tạo bản ghi mới.
5. Đặt lại vào đúng ngày cũ của lịch gốc -> `409`, không tạo bản ghi trùng.
6. Đặt lại từ một lịch cũ ở ngày đã qua sang ngày tương lai còn trống -> `201` thành công.
7. Gửi ngày rỗng hoặc sai định dạng (`15/12/2026`, `2026-02-30`) -> `400`, UI hiện lỗi tiếng Việt rõ ràng và không crash.
8. Tuân thủ `AGENTS.md` và `npm run build` thành công không lỗi.

