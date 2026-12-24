# Bài tập Ex04: Spec còn bỏ ngỏ quyết định

- Họ tên: Võ Nguyễn Quốc Đạt
- Lớp: HCM_KS24_CNTT1
- Ngày làm: 24/12/2026

## 1. Bảng chỗ hở trong spec ban đầu (tự đọc trước khi hỏi agent)

Đối chiếu từng câu trong `docs/specs/booking-window.md` (bản gốc ở commit `0e32e32`) với `docs/team-answers.md`:

| STT | Câu trong spec | Loại (bỏ ngỏ / tự thêm / đổi điều đã chốt / thiếu) | Chốt lại thế nào |
|---|---|---|---|
| 1 | `"chỉ cho đặt trong khoảng một tháng tới"` | Đổi điều đã chốt | Sửa thành **14 ngày kể từ hôm nay**, tính cả hôm nay và ngày thứ 14 (`today <= date <= today + 14`). |
| 2 | `"Nếu muốn, thêm màn quản trị để đổi số ngày."` | Tự thêm / đổi điều đã chốt | Xóa khỏi phạm vi Làm, chuyển sang **Không làm** (nhóm đã chốt không làm màn quản trị). |
| 3 | `"hiện lời báo khi vượt"` / `"báo lỗi phù hợp"` | Bỏ ngỏ / thiếu | Ghi rõ hai mẫu câu cụ thể: vượt 14 ngày báo `"Chỉ được đặt phòng trước tối đa 14 ngày (xa nhất đến ngày <DD/MM/YYYY>)."` và ngày đã qua báo `"Không thể đặt phòng cho ngày đã qua."`. |
| 4 | `"Lịch đã đặt từ trước mà vượt giới hạn sẽ bị hủy hoặc giữ nguyên."` | Bỏ ngỏ / đổi điều đã chốt | Chốt rõ: **luôn giữ nguyên**, không tự động hủy và không ẩn khỏi danh sách. |
| 5 | `"Ngày cuối cùng của khoảng cho phép có thể được tính hoặc không."` | Bỏ ngỏ / đổi điều đã chốt | Chốt rõ: **tính cả** ngày thứ 14 (`today + 14 ngày` vẫn đặt được; `today + 15 ngày` mới bị chặn). |
| 6 | `"Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi."` | Tự thêm / bỏ ngỏ | Tự chốt rõ: lịch cũ có ngày `>= today` (kể cả lịch đặt trước đó xa hơn 14 ngày) được đổi giờ không bị chặn bởi mốc 14 ngày; lịch có ngày `< today` thì từ chối đổi giờ với HTTP `400`. |
| 7 | `"Giới hạn được kiểm ở màn Đặt phòng."` | Thiếu / đổi điều đã chốt | Bắt buộc kiểm ở **máy chủ (`POST /api/bookings`, trả HTTP `400`)**; giao diện chỉ hỗ trợ hiển thị và không thay thế kiểm tra của máy chủ. |
| 8 | Chưa nêu cách xác định ngày `"hôm nay"` theo múi giờ nào | Thiếu | Tự chốt: tính theo **giờ địa phương của máy chủ** (`YYYY-MM-DD`, không dùng `toISOString()` UTC). |
| 9 | `"Đặt một ngày trong khoảng cho phép thì thành công."` / `"Đặt một ngày quá xa thì hệ thống xử lý hợp lý."` | Bỏ ngỏ / thiếu | Viết lại thành **6 tiêu chí nghiệm thu cụ thể**, kiểm được bằng HTTP status, thông báo lỗi và số bản ghi trong DB cho các mốc `today`, `today + 14`, `today + 15`, `today - 1`, gọi thẳng API, lịch cũ `> 14 ngày`, và không có màn quản trị. |

## 2. Đối chiếu khi nhờ agent duyệt ở hội thoại mới

- **Chỗ agent tìm thêm được:**
  - Nhắc rõ rủi ro lệch ngày khi dùng UTC (`toISOString()`) ở Việt Nam (`UTC+7`) nên cần chốt cách tính `"hôm nay"` theo giờ địa phương máy chủ.
  - Phát hiện thêm lỗ hổng ở quy tắc đổi giờ (`reschedule`): câu gốc chỉ nói *"không cần kiểm giới hạn vì ngày không đổi"* nhưng bỏ sót trường hợp lịch đã thuộc ngày quá khứ (`< today`).
- **Chỗ agent bỏ sót hoặc báo nhầm:**
  - Ban đầu chỉ tập trung vào ranh giới `today + 14` / `today + 15` mà chưa tách riêng hai thông báo lỗi (lỗi ngày đã qua vs lỗi vượt 14 ngày có kèm `<DD/MM/YYYY>`).
  - Từng gợi ý thêm hằng số cấu hình môi trường `MAX_BOOKING_DAYS` (báo thừa/không cần thiết vì đề đã chốt không làm màn quản trị đổi số ngày; giữ cố định 14 ngày cho rõ phạm vi).

## 3. Các chỗ chưa có câu trả lời trong `team-answers.md` (tự chốt kèm lý do)

| Tình huống chưa có trong `team-answers.md` | Quyết định tự chốt | Lý do |
|---|---|---|
| Đổi giờ (`reschedule`) một lịch đã có | Lịch có ngày `>= today` được đổi giờ bình thường (kể cả lịch đặt trước đó xa hơn 14 ngày); lịch có ngày `< today` bị từ chối HTTP `400`. | Vừa đảm bảo nguyên tắc "lịch đã đặt từ trước giữ nguyên", vừa tránh làm sai lệch dữ liệu lịch sử đã qua. |
| Cách tính ngày `"hôm nay"` | Dùng giờ địa phương của máy chủ (`YYYY-MM-DD`), không dùng UTC `toISOString()`. | Tránh bị lệch lùi 1 ngày từ 00:00 đến 06:59 sáng tại Việt Nam (`UTC+7`). |
| Mã trạng thái HTTP và định dạng ngày trong lời báo lỗi | Trả HTTP `400` kèm lời báo tiếng Việt, ngày xa nhất hiển thị dạng `DD/MM/YYYY`. | Đúng quy ước lỗi đầu vào REST và khớp thói quen hiển thị ngày cho người dùng Việt Nam. |

## 4. Kết quả đọc lại phần thay đổi (`git diff`)

- Đã sửa duy nhất tệp `docs/specs/booking-window.md` (không sửa `docs/team-answers.md`, **không viết code**).
- Kiểm tra đối chiếu toàn bộ 6 điều trong `docs/team-answers.md`:
  1. Xa nhất 14 ngày, tính cả ngày thứ 14 → Đã khớp.
  2. Hôm nay đặt được, ngày đã qua thì không → Đã khớp.
  3. Lịch đã đặt từ trước giữ nguyên kể cả xa hơn 14 ngày → Đã khớp.
  4. Máy chủ từ chối, không chỉ chặn trên màn hình → Đã khớp.
  5. Lời báo ghi rõ ngày xa nhất còn đặt được (`DD/MM/YYYY`) → Đã khớp.
  6. Không làm màn quản trị → Đã khớp.
- Bằng chứng trực quan: xem `evidence/spec-diff.png` và `evidence/spec-final.png`.
