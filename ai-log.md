# Nhật ký giao việc

- Họ tên: Võ Nguyễn Quốc Đạt
- Lớp: HCM_KS24_CNTT1
- Ngày làm: 24/12/2026

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Đọc `docs/team-answers.md` và `docs/specs/booking-window.md`. Liệt kê mọi chỗ spec nói hai đường, tự thêm, đổi điều đã chốt hoặc còn thiếu. Chưa sửa tệp, chưa viết code. | Chỉ ra các điểm lệch chính (1 tháng vs 14 ngày, màn quản trị, lịch cũ bị hủy hoặc giữ nguyên, biên ngày 14, chỉ kiểm ở UI, tiêu chí mơ hồ) và bổ sung 2 điểm: múi giờ tính `"hôm nay"` và đổi giờ cho lịch ngày quá khứ. | Đối chiếu lại với bảng 9 chỗ hở đã tự lập trước đó trong `answers.md` mục 1 và 2. |
| 2 | Sửa lại `docs/specs/booking-window.md` theo đúng 6 điều trong `docs/team-answers.md` và 3 quyết định tự chốt (reschedule, local date máy chủ, HTTP `400` + mẫu lỗi tiếng Việt). Không sửa `docs/team-answers.md`, không viết code. | Viết lại đủ 5 mục (`Vấn đề`, `Phạm vi`, `Hành vi`, `Trường hợp biên`, `Tiêu chí nghiệm thu`) với 6 tiêu chí kiểm thử cụ thể. | Chạy `git diff docs/specs/booking-window.md`, kiểm chéo đủ 6 điều trong `team-answers.md` và chụp bằng chứng `evidence/spec-diff.png`, `evidence/spec-final.png`. |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Đổi giờ (`reschedule`) một lịch đã có | Lịch `>= today` được đổi giờ không bị chặn bởi mốc 14 ngày; lịch `< today` từ chối HTTP `400`. | Bảo vệ lịch đã đặt trước đó đúng thỏa thuận nhóm và tránh sửa lịch sử đã qua. |
| Cách tính ngày `"hôm nay"` | Theo giờ địa phương của máy chủ (`YYYY-MM-DD`), không dùng UTC. | Tránh lệch ngày lúc 00:00–06:59 sáng theo giờ Việt Nam (`UTC+7`). |
| Mã lỗi và câu thông báo | HTTP `400`; tách riêng lỗi ngày đã qua và lỗi vượt 14 ngày (ghi rõ ngày thứ 14 dạng `DD/MM/YYYY`). | Rõ ràng cho người dùng và dễ kiểm chứng tự động ở cả API lẫn UI. |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- Lệch gì: Ở lượt duyệt đầu, agent gợi ý thêm biến môi trường `MAX_BOOKING_DAYS` để cấu hình số ngày giới hạn, và chưa tách rõ 2 mẫu câu thông báo lỗi (ngày quá khứ vs vượt 14 ngày kèm ngày xa nhất `DD/MM/YYYY`).
- Phát hiện bằng cách nào: Đọc đối chiếu trực tiếp gợi ý của agent với 6 điều trong `docs/team-answers.md` (nhóm đã chốt không làm màn quản trị đổi số ngày và bắt buộc lời báo nêu rõ ngày xa nhất còn đặt được).
- Đã xử lý và kiểm lại ra sao: Loại bỏ đề xuất biến cấu hình thừa, chốt cố định 14 ngày và ghi nguyên văn hai mẫu lời báo tiếng Việt trong `docs/specs/booking-window.md`; kiểm lại bằng `git diff` và chụp ảnh đối chiếu `evidence/spec-diff.png`, `evidence/spec-final.png`.
