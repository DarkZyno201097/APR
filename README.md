<div align="center">

<img src="assets/logo.svg" width="112" alt="Logo Avionics PCB Reverse">

# Avionics PCB Reverse (APR)

**Dựng lại netlist từ một bo mạch thật: chụp ảnh, đặt linh kiện, đo thông mạch, xuất sang KiCad hoặc Altium, rồi tra bo cạnh sơ đồ để sửa.**

[![Phiên bản](https://img.shields.io/github/v/release/DarkZyno201097/APR?label=phi%C3%AAn%20b%E1%BA%A3n&color=1971c2)](https://github.com/DarkZyno201097/APR/releases/latest)
[![Lượt tải](https://img.shields.io/github/downloads/DarkZyno201097/APR/total?label=l%C6%B0%E1%BB%A3t%20t%E1%BA%A3i&color=2bb673)](https://github.com/DarkZyno201097/APR/releases)
![Windows 10 | 11](https://img.shields.io/badge/Windows-10%20%7C%2011%20(64%20bit)-0078D4)
![Giấy phép](https://img.shields.io/badge/gi%E1%BA%A5y%20ph%C3%A9p-th%C6%B0%C6%A1ng%20m%E1%BA%A1i-e67700)

### [⬇ Tải bản mới nhất cho Windows](https://github.com/DarkZyno201097/APR/releases/latest)

Tiếng Việt · [English](README.en.md)

</div>

![Tab Đo kiểm của APR 1.5.1 với bo ví dụ MB60 đã đo xong](assets/trang-dau.jpg)

## APR dùng để làm gì

Bạn có một bo mạch nhưng không có sơ đồ. APR giúp bạn đi từ ảnh chụp bo đến netlist, giữ lại bằng chứng đo cho từng đường nối, rồi dùng chính kết quả đó để tra cứu và sửa bo. Ứng dụng chạy hoàn toàn trên máy của bạn, không cần mạng.

## Làm việc theo bảy tab

| Tab | Việc cần làm |
| --- | --- |
| **01 Ảnh** | Nhập ảnh hai mặt bo, đặt góc, nhập kích thước thật. Thêm được tối đa năm mặt bên |
| **02 Linh kiện** | Khoanh linh kiện, lấy bộ chân từ kho hoặc tạo mới ngay trên ảnh |
| **03 Thư viện** | Tìm, nhập và duyệt linh kiện trong kho hơn 3.900 mã |
| **04 Đo kiểm** | Dò thông mạch, ghi chân nào nối với chân nào |
| **05 Netlist** | Đặt tên net, kiểm lỗi, xuất gói cho KiCad, Altium và BoardView |
| **06 TraceView** | Xem bo cạnh sơ đồ PDF, bấm ở một bên để tìm ở bên kia |
| **07 PCB Doctor** | Đọc hướng dẫn sửa chữa HTML hoặc PDF theo từng cụm chức năng |

<table>
<tr>
<td width="50%"><img src="assets/buoc-1-can-goc.gif" alt="Kéo các điểm về đúng góc bo"><br><b>1. Nắn ảnh theo góc bo</b></td>
<td width="50%"><img src="assets/buoc-2-tao-linh-kien.gif" alt="Khoanh thân, bấm ba chân, app điền các chân còn lại"><br><b>2. Khoanh thân, bấm ba chân</b></td>
</tr>
<tr>
<td><img src="assets/buoc-3-chi-chan-1.gif" alt="Bấm vào chân 1 thật, linh kiện tự xoay"><br><b>3. Chỉ chân 1, linh kiện tự xoay</b></td>
<td><img src="assets/buoc-4-do-mach.gif" alt="Chạm que đo và bấm chân vừa bíp"><br><b>4. Đo và bấm chân vừa bíp</b></td>
</tr>
<tr>
<td><img src="assets/buoc-5-xuat-netlist.gif" alt="Xuất netlist"><br><b>5. Xuất netlist</b></td>
<td><img src="assets/buoc-6-tra-so-do.gif" alt="Bấm một chân trên bo, sơ đồ sáng lên đúng chân đó"><br><b>6. Tra bo cạnh sơ đồ</b></td>
</tr>
</table>

## Tính năng chính

### Tạo linh kiện không cần biết Altium hay KiCad

Bấm **Tạo linh kiện** ở tab 02, khoanh thân, gõ mã, rồi bấm những chân mà hình bên trái tô đỏ. App tạo đủ chân, symbol và footprint, lưu vào kho để dùng lại cho bo sau.

![Dải hướng dẫn tạo linh kiện, chân cần bấm có màu đỏ](assets/tao-linh-kien.png)

- Mã đã có trong kho thì bấm **Dùng mẫu trong kho**, khỏi chấm chân.
- Hàng chân nằm theo khung bạn khoanh. Chân 1 sai chỗ thì nhấn `K` rồi bấm vào chân 1 thật, hoặc `G` để xoay 90°.
- Linh kiện giống nhau: `D` nhân bản, `Y` tạo cả dãy, `N` thêm theo danh sách.

### Đo có bằng chứng

- Mỗi đường nối giữ lại phép đo đã tạo ra nó. Đo sai thì thay bằng phép đo mới có lý do, lịch sử vẫn còn.
- Nhìn màu là biết chân nào xong, chân nào còn thiếu, chỗ nào nghi ngờ.
- Ghi xong, ảnh tự phóng tới chân kế tiếp. `Ctrl+D` chốt cả net đang nối chung.

### Kho linh kiện đi kèm

- Hơn 3.900 linh kiện có sơ đồ chân, phần lớn kèm symbol và footprint, trong đó hơn 1.600 mã chữ Nga.
- Tra theo mã, mô tả, tên chân, vỏ hoặc hãng. Nhập thêm từ Altium hoặc KiCad.

### Xuất và tra cứu

- Xuất netlist KiCad, `netlist.json`, thư viện của bo và BoardView (GenCAD).
- TraceView: bấm một chân trên bo, sơ đồ PDF nhảy đến đúng chỗ, và ngược lại. PDF xuất bằng **Smart PDF** của Altium tra được từng chân và từng dây; PDF có chữ khác tra được theo linh kiện.
- `Ctrl+F` rồi gõ `D10.158` để nhảy tới đúng chân. `F1` mở hướng dẫn có hình ở bất kỳ tab nào.

## Ảnh từng tab

Ảnh chụp từ bản 1.5.1. App có hai giao diện sáng và tối.

<table>
<tr>
<td width="50%"><a href="assets/01-anh.jpg"><img src="assets/01-anh.jpg" alt="Tab 01 Ảnh"></a><br><b>01 Ảnh</b></td>
<td width="50%"><a href="assets/02-linh-kien.jpg"><img src="assets/02-linh-kien.jpg" alt="Tab 02 Linh kiện"></a><br><b>02 Linh kiện</b></td>
</tr>
<tr>
<td><a href="assets/03-thu-vien.jpg"><img src="assets/03-thu-vien.jpg" alt="Tab 03 Thư viện"></a><br><b>03 Thư viện</b></td>
<td><a href="assets/04-do-kiem.jpg"><img src="assets/04-do-kiem.jpg" alt="Tab 04 Đo kiểm"></a><br><b>04 Đo kiểm</b></td>
</tr>
<tr>
<td><a href="assets/05-netlist.jpg"><img src="assets/05-netlist.jpg" alt="Tab 05 Netlist"></a><br><b>05 Netlist</b></td>
<td><a href="assets/06-traceview.jpg"><img src="assets/06-traceview.jpg" alt="Tab 06 TraceView đang tra D5 cạnh một sơ đồ mẫu"></a><br><b>06 TraceView</b> (sơ đồ mẫu)</td>
</tr>
<tr>
<td><a href="assets/07-pcb-doctor.jpg"><img src="assets/07-pcb-doctor.jpg" alt="Tab 07 PCB Doctor"></a><br><b>07 PCB Doctor</b> (hướng dẫn mẫu)</td>
<td valign="top"><br>Xem các thay đổi của từng bản ở <a href="CHANGELOG.md">Lịch sử phiên bản</a>.</td>
</tr>
</table>

## Cài đặt

**Yêu cầu:** Windows 10 hoặc 11 bản 64 bit, khoảng 2 GB trống. Nhập thư viện Altium cần cài thêm [KiCad](https://www.kicad.org/download/).

1. Tải `AvionicsPCBReverse-<phiên bản>-setup.exe` ở trang [Releases](https://github.com/DarkZyno201097/APR/releases/latest).
2. Nhấp đúp để chạy. Không chọn **Run as administrator**.
3. Ở trang **Key của máy này**, bấm **Chép mã** và gửi mã cho người bán. Có thể đóng trình cài đặt trong lúc chờ.
4. Nhận được tệp `.pcbrkey` thì mở lại bộ cài, chọn tệp đó rồi cài tiếp.
5. Mở app, chọn **Trợ giúp → Mở project ví dụ…** để thử với bo MB60 đã đo xong.

Hướng dẫn nằm trong ba tệp `Huong-dan-su-dung.pdf` (ngắn), `Huong-dan-tao-linh-kien.pdf` (tạo linh kiện mới) và `Huong-dan-day-du.pdf` (đầy đủ) đi kèm mỗi bản phát hành.

> [!NOTE]
> Bộ cài chưa có chữ ký số nên Windows có thể hiện "Windows protected your PC". Hãy kiểm mã SHA-256 bên dưới, đúng thì bấm **More info** rồi **Run anyway**.

<details>
<summary><b>Kiểm tệp tải về có nguyên vẹn không</b></summary>

Mở PowerShell trong thư mục chứa tệp và chạy:

```powershell
Get-FileHash .\AvionicsPCBReverse-*-setup.exe -Algorithm SHA256
```

So kết quả với tệp `SHA256SUMS.txt` ở cùng bản phát hành. Khác nhau thì không cài, hãy tải lại.

</details>

**Cập nhật:** chạy bộ cài mới đè lên bản cũ. Key, kho thư viện và project được giữ nguyên.

**Gỡ cài đặt:** key trên máy bị xóa. Kho thư viện và project được giữ lại. Cài lại sau khi gỡ thì cần key mới.

## Key bản quyền

APR là phần mềm thương mại. Bạn tải bộ cài tự do, nhưng cần key để cài và dùng.

- Mỗi key dùng cho đúng một máy.
- Muốn mua hoặc xin key, liên hệ người bán đã giao dịch với bạn.
- **Không đăng mã cài đặt hoặc tệp `.pcbrkey` lên GitHub.** Mọi nội dung ở đây đều công khai.

## Hỏi đáp

<details>
<summary><b>App có gửi dữ liệu của tôi lên mạng không?</b></summary>

App không cần mạng để chạy. Ảnh bo, phép đo và thư viện nằm trên máy bạn.

</details>

<details>
<summary><b>Tôi có thể thử trước khi dùng cho bo của mình không?</b></summary>

Có. Sau khi cài, mở project ví dụ MB60 gồm 252 linh kiện và 304 net. App tạo một bản riêng cho bạn nên cứ sửa thoải mái.

</details>

<details>
<summary><b>Nhập ảnh từ điện thoại được không?</b></summary>

Được, kể cả ảnh `.heic` của iPhone. Xem cách chụp đúng ở **Trợ giúp → Hướng dẫn chụp ảnh…**.

</details>

<details>
<summary><b>Mã nguồn ở đâu?</b></summary>

Repo này chỉ để phát hành ứng dụng và tài liệu. Mã nguồn của APR không công khai.

</details>

## Báo lỗi

Mở một [Issue](https://github.com/DarkZyno201097/APR/issues/new/choose), ghi số phiên bản trên thanh tiêu đề và các bước gây lỗi. Che thông tin riêng trong ảnh chụp trước khi gửi.

## Điều khoản

Phần mềm có bản quyền © 2026 Chanh Dinh. Bạn chỉ được dùng trên đúng máy đã được cấp key. Nghiêm cấm sao chép, chia sẻ, bẻ khóa hoặc dịch ngược khi chưa có văn bản đồng ý của tác giả. Đọc toàn văn ở [LICENSE.txt](LICENSE.txt).

Các thành phần mã nguồn mở đi kèm theo giấy phép riêng của chúng, xem [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

Kết quả của APR phụ thuộc vào ảnh và phép đo bạn nhập. Hãy kiểm lại sơ đồ trước khi dùng để sửa chữa hoặc chế tạo.

## Tác giả

**Chanh Dinh** · [@DarkZyno201097](https://github.com/DarkZyno201097)
