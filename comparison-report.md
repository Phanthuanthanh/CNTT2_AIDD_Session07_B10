# Báo cáo so sánh 3 cách giao cùng một tính năng (S07 Bài 10)

## 1. Bối cảnh & Bộ tình huống chấm chuẩn
- Tính năng: **Đặt lại một lịch cũ cho ngày khác** trên `starter-booking-app` theo `docs/request.md`.
- Quy tắc: Làm trên 3 bản sao độc lập (`v1-one-sentence`, `v2-long-prompt`, `v3-spec-driven`), mỗi lượt ở một hội thoại mới (`self` subagent độc lập), sử dụng chung bộ 8 tình huống đã chốt trước tại [test-cases.md](test-cases.md).
- Kết quả kiểm thử thực thi:
  - Cả 3 bản đều đã chạy `npm.cmd run build` thành công.
  - Đã chạy cùng một kịch bản kiểm thử tự động (`test_ex10_all3.mjs`) nối trực tiếp vào máy chủ HTTP + SQLite sạch của lần lượt cả 3 bản (`v1-one-sentence`, `v2-long-prompt`, `v3-spec-driven`) cho các tình huống TC1–TC7, kết hợp đọc kiểm trực tiếp mã nguồn giao diện (`src/MyBookings.jsx`, `src/styles.css`) cho TC8.

---

## 2. Bảng kết quả thử 8 tình huống trên cả 3 bản

| Tình huống | Kết quả mong muốn | Một câu (`v1-one-sentence`) | Lời giao dài (`v2-long-prompt`) | Theo spec (`v3-spec-driven`) |
|---|---|---|---|---|
| **TC1: Đặt lại lịch đang hoạt động sang ngày mới còn trống** | Tạo lịch mới (`201`), giữ nguyên lịch cũ, hiển thị `Thứ ..., DD/MM` | **Đạt** (API trả `201`, giữ lịch cũ; UI thêm thẻ mới, hiện thông báo thành công kèm `formatDate`) | **Đạt** (API trả `201`, giữ lịch cũ; UI thêm thẻ mới, sắp xếp lại danh sách) | **Đạt** (API trả `201`, giữ lịch cũ; UI thêm thẻ mới, sắp xếp lại và báo `"Đã đặt lại lịch cho ngày mới"`) |
| **TC2: Trùng giờ ở ngày đích** | Từ chối `409`, báo lỗi tiếng Việt, không tạo bản ghi mới | **Đạt** (kiểm tra `clash` trả `409` `"Phòng đã có người đặt trong giờ này"`) | **Đạt** (kiểm tra `clash` trả `409` `"Phòng đã có người đặt trong giờ này"`) | **Đạt** (kiểm tra `clash` trả `409` `"Phòng đã có người đặt trong giờ này"`) |
| **TC3: Lịch đã hủy** (a) đặt lại từ ID đã hủy; (b) đặt sang ngày có lịch đã hủy | (a) Từ chối `404`/`400`; (b) Đặt thành công `201` vì lịch đã hủy không giữ chỗ | **Đạt** (truy vấn `cancelled_at IS NULL` -> `404` khi nguồn đã hủy; kiểm `clash` bỏ qua lịch đã hủy -> `201`) | **Đạt** (truy vấn `cancelled_at IS NULL` -> `404`; kiểm `clash` bỏ qua lịch đã hủy -> `201`) | **Đạt** (API test pass cả 2 vế: nguồn đã hủy -> `404`, đích có lịch đã hủy -> `201`) |
| **TC4: Ngày đích là ngày đã qua** (`< hôm nay`) | Máy chủ từ chối `400` kèm lời báo tiếng Việt | **KHÔNG ĐẠT (LỖI NGHIÊM TRỌNG)** — `server/index.js` của V1 **không hề kiểm tra `date < hôm nay`**; gửi ngày quá khứ (vd. `2026-12-10`) vẫn tạo lịch thành công `201`. Trên UI thậm chí gợi ý mặc định `addDays(booking.date, 1)` nên lịch tuần trước sẽ gợi ý ngay một ngày quá khứ! | **Đạt** (`date < getTodayIso()` trả `400` `"Không thể đặt lại vào ngày đã qua"`) | **Đạt** (`date < getTodayIsoDate()` trả `400` `"Không thể đặt lại cho ngày đã qua"`) |
| **TC5: Chọn lại đúng ngày cũ của lịch đang hoạt động** | Từ chối (không tạo 2 lịch đè nhau) | **Đạt (trả `400`)** — chặn riêng `if (date === existing.date)` trả `400` `"Vui lòng chọn ngày khác với lịch cũ"` | **Đạt (trả `409`)** — phát hiện trùng chính lịch gốc trong DB và trả `409` `"Phòng đã có người đặt trong giờ này"` | **Đạt (trả `409`)** — phát hiện trùng chính lịch gốc và trả `409` `"Phòng đã có người đặt trong giờ này"` |
| **TC6: Đặt lại từ lịch cũ ở ngày quá khứ sang ngày tương lai** | Cho phép đặt thành công `201` | **Đạt** (không chặn nguồn ở quá khứ, chỉ kiểm `date !== existing.date`) | **Đạt** (không chặn nguồn ở quá khứ, chỉ kiểm ngày đích `>= hôm nay`) | **Đạt** (đã test pass `201`) |
| **TC7: Ngày rỗng / sai định dạng (`15/12/2026`, `2026-02-30`)** | Máy chủ từ chối `400`, UI báo lỗi tiếng Việt | **Đạt** (`isValidIsoDate` dùng `Date.UTC` kiểm đúng ngày dương lịch -> trả `400`) | **Đạt** (`!date` và `isValidIsoDate` trả `400`) | **Đạt** (`isValidIsoDate` trả `400` `"Ngày đặt lại không hợp lệ"`) |
| **TC8: Tuân thủ `AGENTS.md` & chất lượng UI** | Tiếng Việt, thẻ không bảng, `#b3121b` bo `8px`, không xóa DB | **Đạt một phần** — tuân thủ màu/thẻ/ngày, nhưng mặc định chọn `addDays(booking.date, 1)` dễ gợi ý ngày quá khứ, tự thêm CSS `.booking-actions { flex-wrap: wrap }` và banner `.success-text` | **Đạt một phần** — tuân thủ tốt, nhưng nút `Lưu lịch mới` đóng form im lặng không có thông báo thành công; không tự thêm tính năng thừa nhưng không có tài liệu đặc tả | **Đạt đầy đủ** — có phản hồi `"Đã đặt lại lịch cho ngày mới"`, mặc định ngày hôm nay (`getTodayIsoDate()`), nút `Xác nhận đặt lại` dùng `.btn-primary`, không sửa thừa CSS layout của `.booking-actions` |

---

## 3. So sánh theo các tiêu chí bổ sung

| Tiêu chí so sánh | Một câu (`v1-one-sentence`) | Lời giao dài (`v2-long-prompt`) | Theo spec (`v3-spec-driven`) |
|---|---|---|---|
| **Thời gian bạn bỏ ra (viết yêu cầu & kiểm lại)** | **Ngắn nhất lúc giao (~1 phút)** chỉ gõ 1 câu; nhưng **tốn thời gian rà code/sửa lỗi về sau** vì agent tự đoán thiếu kiểm ngày quá khứ. | **Trung bình (~5–7 phút)** để nghĩ và viết 1 đoạn prompt dài ~150 từ bao quát API, UI, một số lỗi cơ bản. | **Nhiều hơn lúc đầu (~12–15 phút)** cho hỏi đáp (`docs/qna.md`) và viết/duyệt spec (`docs/specs/rebook-booking.md`); nhưng **gần như không mất công sửa lại** vì code khớp 100% tiêu chí ngay lần đầu. |
| **Thứ agent tự thêm / tự đoán** | - Tự đoán **không cần chặn ngày quá khứ** (lỗ hổng nghiệp vụ!).<br>- Tự thêm chặn `date === existing.date` (`400`) thay vì trùng giờ (`409`).<br>- Tự đoán ngày gợi ý mặc định là `booking.date + 1`.<br>- Tự thêm `flex-wrap: wrap` ở `styles.css` và banner `.success-text`. | - Tự đặt nhãn nút là `"Lưu lịch mới"` (không thống nhất tên gọi nếu có quy ước khác).<br>- Tự chọn để trống `<input type="date">` mặc định và **không hiện thông báo thành công** sau khi đặt lại.<br>- Tự thêm `flex-wrap: wrap` ở `styles.css`. | - **Không tự thêm ngoài spec**: mọi hành vi (ngày mặc định hôm nay, thông báo `"Đã đặt lại lịch cho ngày mới"`, thông báo lỗi từng trường hợp, xử lý lịch gốc quá khứ/đã hủy) đều bám sát `docs/specs/rebook-booking.md`. |
| **Người khác đọc lại được gì** | Chỉ thấy code (`server/index.js`, `MyBookings.jsx`) và câu yêu cầu mơ hồ ban đầu (`docs/request.md`); **không biết** vì sao không chặn ngày quá khứ hay quy tắc đặt lại thật sự là gì. | Chỉ thấy code; nếu muốn biết ý đồ ban đầu phải tìm lại đoạn prompt dài trong lịch sử chat (không lưu trong repo). | Đọc ngay được **`docs/qna.md`** (các câu hỏi và quyết định đã chốt) và **`docs/specs/rebook-booking.md`** (Phạm vi, Hành vi, Trường hợp biên, 8 Tiêu chí nghiệm thu) ngay trong repo mà không cần đọc từng dòng code. |

---

## 4. Kết luận: Chọn cách nào và khi nào chọn cách khác?

1. **Cách nên chọn cho tính năng nghiệp vụ thực tế (đặc biệt có nhiều trường hợp biên như đặt phòng/tài chính/phân quyền)**:
   - Chọn **Cách 3 — Hỏi đáp rồi viết Spec rồi mới làm (`v3-spec-driven`)**.
   - **Bằng chứng từ thực nghiệm**:
     - Giao 1 câu (`v1`) tưởng nhanh nhưng tạo ra **lỗi nghiệp vụ nghiêm trọng** (cho phép đặt lại vào ngày đã qua) và gợi ý UI sai ngữ cảnh (`booking.date + 1` trên lịch tuần trước).
     - Giao lời giao dài (`v2`) chạy đúng các ca chính mà người viết nhớ tới khi gõ prompt, nhưng thiếu tài liệu lưu lại trong repo (`docs/qna.md`, `docs/specs/`) nên người sau không đối chiếu được quyết định, và những điểm người viết quên dặn trong prompt dài (như thông báo thành công trên UI, ngày mặc định) bị agent tự chọn tùy hứng.
     - Làm theo spec (`v3`) buộc ta giải quyết hết các tình huống biên **trước khi viết một dòng code nào**, giúp code chạy đúng 8/8 tình huống ngay lượt đầu và để lại tài liệu sống trong repo.

2. **Khi nào chọn cách khác?**
   - **Chọn "Một câu" (`v1`)** khi: việc rất nhỏ, chỉ đụng 1 chỗ hiển nhiên và không có rủi ro nghiệp vụ (vd. đổi màu một nút, sửa lỗi chính tả giao diện, thêm một test đơn giản) — khi chi phí sửa sai rẻ hơn chi phí viết spec.
   - **Chọn "Lời giao dài" (`v2`)** khi: làm bản nháp/prototype dùng một lần để demo ý tưởng nhanh, hoặc tác vụ thuần kỹ thuật đã rõ đầu vào/đầu ra (vd. viết script chuyển đổi dữ liệu nội bộ một lần) không cần lưu đặc tả dài hạn cho nhóm đọc lại.

