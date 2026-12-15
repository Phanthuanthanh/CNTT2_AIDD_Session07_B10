# Hỏi đáp làm rõ yêu cầu: Đặt lại lịch cũ cho ngày khác

Nguồn yêu cầu (`docs/request.md`): *"Khách quen hay họp lại y như lần trước, chỉ khác ngày. Cho mình bấm một cái để đặt lại được không?"*

1. **Đặt lại lịch cũ cho ngày khác là tạo lịch mới hay dời lịch cũ?**
   - Chốt: **Tạo một lịch đặt mới** cho ngày được chọn và **giữ nguyên lịch cũ** (không gán `cancelled_at` cho lịch cũ).
2. **Những trường nào được sao chép từ lịch cũ?**
   - Chốt: Giữ nguyên `room_id`, `owner`, `title`, `start_time`, `end_time`; chỉ thay đổi `date` sang ngày mới do người dùng chọn.
3. **Lịch cũ có ngày ở quá khứ có được dùng làm mẫu để đặt lại sang ngày tương lai không?**
   - Chốt: **Có**. Vì khách quen hay họp lại như lần trước nên nguồn có thể là lịch từ tuần trước/hôm qua; chỉ ràng buộc **ngày đích mới** không được ở quá khứ.
4. **Lịch đã bị hủy (`cancelled_at IS NOT NULL`) có cho phép đặt lại không?**
   - Chốt: **Không**. Lịch đã hủy không hiện trên danh sách, không giữ chỗ ở ngày đích, và nếu gọi API đặt lại từ ID đã hủy thì máy chủ trả `404`.
5. **Ngày đích hợp lệ được quy định thế nào?**
   - Chốt: Phải đúng định dạng lịch dương `YYYY-MM-DD` (ngày tồn tại thực tế) và `>= ngày hôm nay` theo giờ địa phương trên máy chủ. Ngày thiếu, sai định dạng hoặc ngày đã qua đều bị máy chủ từ chối (HTTP `400`) với thông báo tiếng Việt.
6. **Xử lý trùng giờ và chọn lại đúng ngày cũ như thế nào?**
   - Chốt: Kiểm tra trùng trên cùng `room_id` và `date` mới với các lịch chưa hủy (`cancelled_at IS NULL AND start_time < end_time AND end_time > start_time`). Nếu chọn lại đúng ngày cũ của lịch đang hoạt động, hệ thống tự phát hiện trùng với chính lịch gốc và từ chối (`409`). Nếu ngày đích chỉ có lịch đã hủy, vẫn đặt thành công.
7. **Giao diện và quy ước thiết kế cần tuân thủ?**
   - Chốt: Tuân thủ `AGENTS.md`: toàn bộ nhãn và báo lỗi bằng tiếng Việt; dùng thẻ (không dùng `<table>`); nút xác nhận chính dùng `.btn-primary` (`#b3121b`, bo góc `8px`); ngày hiển thị `Thứ ..., DD/MM`, API/DB giữ `YYYY-MM-DD`; không xóa dòng trong DB; không tự thêm tính năng ngoài phạm vi.

