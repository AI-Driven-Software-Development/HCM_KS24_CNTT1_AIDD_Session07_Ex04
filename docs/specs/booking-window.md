# Spec: Giới hạn đặt phòng trước

## Vấn đề
Có người giữ chỗ phòng họp trước cả quý rồi không sử dụng, làm giảm khả năng đặt phòng cho các cuộc họp gần ngày diễn ra.

## Phạm vi
- **Làm:**
  - Giới hạn ngày đặt phòng mới trong khoảng từ **hôm nay** đến hết **14 ngày kể từ hôm nay** (tính cả hôm nay và ngày thứ 14).
  - Kiểm tra giới hạn ở **máy chủ (`POST /api/bookings`)** và hiển thị phản hồi lỗi rõ ràng trên màn **Đặt phòng**.
  - Hiển thị lời báo lỗi ghi rõ **ngày xa nhất còn đặt được** (định dạng `DD/MM/YYYY`) khi vượt giới hạn, và lời báo rõ ràng khi chọn ngày đã qua.
- **Không làm:**
  - Màn quản trị để cấu hình hoặc đổi số ngày giới hạn.
  - Hạn mức số lượt đặt theo từng người.
  - Quy trình duyệt ngoại lệ cho lịch đặt xa hơn 14 ngày.

## Hành vi
1. **Cách tính ngày hiện tại ("hôm nay"):** Tính theo **giờ địa phương của máy chủ** (`YYYY-MM-DD`, không dùng UTC `toISOString()`) để tránh lệch ngày vào khung giờ sáng sớm tại Việt Nam.
2. **Khoảng ngày hợp lệ khi tạo lịch mới (`POST /api/bookings`):**
   - Hợp lệ khi `today <= date <= today + 14 ngày` (tính cả `today` và `today + 14 ngày`).
   - Nếu `date > today + 14 ngày`: máy chủ từ chối với **HTTP `400`**, không lưu vào cơ sở dữ liệu, trả lời báo: `"Chỉ được đặt phòng trước tối đa 14 ngày (xa nhất đến ngày <DD/MM/YYYY>)."`
   - Nếu `date < today`: máy chủ từ chối với **HTTP `400`**, không lưu vào cơ sở dữ liệu, trả lời báo: `"Không thể đặt phòng cho ngày đã qua."`
3. **Lịch đã đặt từ trước:** Mọi lịch đã tồn tại trong cơ sở dữ liệu trước khi áp dụng quy tắc này đều **được giữ nguyên**, kể cả khi ngày họp xa hơn 14 ngày (không tự động hủy, không ẩn khỏi danh sách).
4. **Phía giao diện (màn Đặt phòng):** Có thể giới hạn chọn ngày trên ô nhập để hỗ trợ người dùng, nhưng phải hiển thị nguyên văn thông báo lỗi từ máy chủ khi yêu cầu bị từ chối; máy chủ là nơi quyết định cuối cùng.

## Trường hợp biên
- **Ngày hôm nay (`today`):** Cho phép đặt bình thường (kiểm tra trùng giờ như hiện tại).
- **Ngày thứ 14 (`today + 14 ngày`):** Cho phép đặt (tính cả biên trên).
- **Ngày thứ 15 (`today + 15 ngày`):** Bị máy chủ từ chối với HTTP `400`, lời báo nêu rõ ngày thứ 14 (`DD/MM/YYYY`).
- **Ngày hôm qua (`today - 1 ngày`):** Bị máy chủ từ chối với HTTP `400`, lời báo `"Không thể đặt phòng cho ngày đã qua."`
- **Gọi thẳng API (bỏ qua giao diện):** Gửi `POST /api/bookings` trực tiếp với ngày hôm qua hoặc ngày thứ 15 vẫn bị máy chủ trả HTTP `400` và không ghi thêm dòng vào cơ sở dữ liệu.
- **Đổi giờ một lịch cũ (`reschedule`):**
  - Với lịch đã đặt từ trước có ngày `>= today` (kể cả lịch đặt trước đó xa hơn 14 ngày): cho phép đổi giờ mà **không** bị chặn bởi giới hạn 14 ngày vì ngày họp không thay đổi và lịch cũ được giữ nguyên.
  - Với lịch có ngày `< today` (ngày đã qua): từ chối đổi giờ với HTTP `400` để không làm sai lệch lịch sử quá khứ.

## Tiêu chí nghiệm thu
1. Đặt phòng cho **hôm nay (`today`)** với khung giờ hợp lệ: máy chủ trả **HTTP `201`**, lịch được lưu và hiển thị trong danh sách.
2. Đặt phòng cho **ngày thứ 14 (`today + 14 ngày`)** với khung giờ hợp lệ: máy chủ trả **HTTP `201`**, lịch được lưu và hiển thị trong danh sách.
3. Đặt phòng cho **ngày thứ 15 (`today + 15 ngày`)** qua giao diện hoặc gọi trực tiếp `POST /api/bookings`: máy chủ trả **HTTP `400`**, nội dung lỗi ghi đúng ngày thứ 14 dạng `DD/MM/YYYY`, số lượng bản ghi trong cơ sở dữ liệu không đổi.
4. Đặt phòng cho **ngày hôm qua (`today - 1 ngày`)** qua giao diện hoặc gọi trực tiếp `POST /api/bookings`: máy chủ trả **HTTP `400`**, trả lời báo `"Không thể đặt phòng cho ngày đã qua."`, cơ sở dữ liệu không đổi.
5. Một lịch đã tồn tại từ trước có ngày xa hơn 14 ngày (ví dụ `today + 30 ngày`) vẫn hiển thị nguyên vẹn trong danh sách sau khi bật tính năng, không bị hủy.
6. Không có màn hình, nút bấm hay API quản trị nào để thay đổi số ngày giới hạn.
