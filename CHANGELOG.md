# Lịch sử phiên bản

## v1.4.0 · 28/12/2026

**Tính năng mới**

- **Tab 07 PCB Doctor:** đọc hướng dẫn sửa chữa (HTML hoặc PDF) ngay cạnh bo, mỗi cụm chức năng là một tab con.
- **Xoay ảnh** ở mọi tab: `Alt+E`, `Alt+Q`, về hướng gốc bằng `Alt+W`.
- **Tìm chân:** `Ctrl+F`, gõ `D10.158` là nhảy tới đúng chân.
- **Thư viện lớn hơn:** hơn 3.900 linh kiện. Máy đang dùng bản cũ được tự thêm phần còn thiếu ở lần mở đầu tiên, linh kiện của bạn được giữ nguyên.

**Đo kiểm**

- Chân đã đánh NC mà nay đo có nối thì `Ctrl+D` tự bỏ NC.
- Bấm một dòng trong bảng **Nối với** để xem điểm đó trên bo.
- Phím đo và menu NC dùng được cả khi đang mở **Lịch sử đo**.

**Cần biết**

- Gói `.pcbrpack` có kèm hướng dẫn PCB Doctor chỉ mở được bằng bản 1.4.0 trở lên.

## v1.3.1 · 26/12/2026

- Sau khi ghi, ảnh tự phóng tới chân kế tiếp. Giữ chuột phải để dời ảnh.
- Các nút đổi thành biểu tượng, rê chuột để xem tên. Lịch sử đo dễ đọc hơn.
- Bấm lại một trạng thái trong chú giải để tắt nhấp nháy.

## v1.2.1 · 24/12/2026

- `Ctrl+D` chuyển xanh mọi điểm đang nối chung. Điểm nào còn vướng thì app nêu tên và lý do.

## v1.2.0 · 24/12/2026

**Tính năng mới**

- **Tab 06 TraceView:** xem bo cạnh sơ đồ PDF. Bấm một chân ở bên nào, bên kia nhảy đến chân đó và cả net sáng lên.
- **Mặt bên:** thêm tối đa năm mặt ngoài TOP và BOTTOM, mỗi mặt có ảnh và kích thước riêng.
- Tạo linh kiện và footprint mới theo một luồng: đặt chân hoặc nhập kích thước, app lưu footprint vào kho và gắn cho linh kiện.
- Tra kho theo mã, mô tả, tên chân, vỏ hoặc hãng.
- Ký hiệu chân dễ đọc hơn. Tab 05 và 06 hiện pad thật của footprint.

**Mượt hơn**

- Kéo ảnh, đổi mặt bo, mở tab lần đầu và khởi động nhanh hơn.

**Cần biết trước khi cập nhật**

- Project đã mở để sửa bằng bản 1.2 không mở lại được bằng bản cũ hơn. Cập nhật mọi máy dùng chung project.

## v1.1.0 · 23/12/2026

**Sửa lỗi**

- Trang hướng dẫn bị chìm chữ khi Windows và app dùng hai chế độ sáng, tối khác nhau.
- Cửa sổ "Hướng dẫn chụp ảnh", "Linh kiện mới" và vài hộp thoại khác bị sai màu cùng nguyên nhân.
- Nhập thư viện Altium lớn không còn bị báo quá thời gian giữa chừng.

## v1.0.0 · 23/12/2026

- Hướng dẫn có hình chuyển động cho từng tab, mở bằng `F1`.
- Project ví dụ MB60 đi kèm: **Trợ giúp → Mở project ví dụ…**.
- Số phiên bản hiện trên thanh tiêu đề.
