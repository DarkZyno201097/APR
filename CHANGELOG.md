# Lịch sử phiên bản

## v1.5.1 · 02/01/2027

**Hàng chân nằm đúng theo khung khoanh**

- Dùng lại mẫu do app tạo từ bo khác, hoặc mẫu trong kho ghi kích thước gồm cả chân, không còn kéo hàng chân lệch 90° so với khung bạn khoanh. Thân gần vuông vẫn có thể nhầm chiều, khi đó nhấn `K`.
- Góc chân 1 khóa trước khi gán mã từ kho giờ được giữ.
- Đặt xong, app nhắc cách sửa khi chân 1 sai chỗ: nhấn `K` rồi bấm vào chân 1 thật.

**Giao diện**

- Nút **Tạo linh kiện** chuyển sang góc trên bên phải ảnh. Góc trái chỉ còn các nút xem mặt bo.

**Cần biết**

- Linh kiện đã đặt lệch từ trước không tự đổi. Chọn nó rồi nhấn `K` hoặc `G`, hoặc xóa và khoanh lại.

## v1.5.0 · 02/01/2027

**Tạo linh kiện dễ hơn nhiều**

- **Nút Tạo linh kiện ở tab 02:** khoanh thân, gõ mã, bấm vài chân theo hình chỉ dẫn. App tự tạo đủ chân, footprint và symbol, lưu vào kho. Không cần biết Altium hay KiCad, không phải sang tab 03.
- Mã đã có trong kho thì bấm **Dùng mẫu trong kho**, khỏi chấm chân. Gõ chữ Nga hay Latin đều tìm ra.
- Linh kiện đã khoanh mà chưa có chân: bấm **Chấm vài chân trên ảnh** ở khung **Còn thiếu**.
- Có tài liệu riêng: `Huong-dan-tao-linh-kien.pdf`.

**Xoay linh kiện và chân 1**

- **Chỉ chân 1** (`K`): bấm vào chân 1 thật trên ảnh, linh kiện tự xoay cho khớp.
- **Xoay 90°** (`G`), hoặc nút xoay cạnh ô khóa chân đầu.
- Khoanh cả chân lẫn thân không còn làm vỏ SO-8, TSSOP và một số vỏ dẹt bị xoay lệch 90°.

**Thêm footprint ở tab 03**

- Nút không còn mờ mà không rõ lý do. Ảnh chưa có kích thước thật thì app nói rõ và đưa bạn tới tab 01.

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
