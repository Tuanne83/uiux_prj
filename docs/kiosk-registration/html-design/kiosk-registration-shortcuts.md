# Phím tắt và điều kiện chuyển màn — bản prototype HTML

> Rút từ `ON_KEY_DOWN` của **cả 11 section** trong Figma (`Pj30o3IkGS2p7bxzQ01Haa`), đối chiếu từng phím với
> `kiosk-registration-prototype.html`. Mục 1 là phím **có thật trong Figma**; Mục 2 là phím **chỉ có trong bản
> HTML**; Mục 3 là giá trị gõ vào quyết định màn kế tiếp; Mục 4 là các mốc thời gian tự chạy. Chi tiết nhánh
> điều kiện từng flow nằm ở `kiosk-registration-figma-interactions.md`.

## 1. Phím tắt có thật trong Figma

### 1.1 Toàn bộ màn ki-ốt

| Phím | Màn áp dụng | Hành động |
|---|---|---|
| `F8` | 01a (2 trạng thái) · 01b · 02a · 02b · 03a–03d · 04 · 05a · 05a2 · 05b · 05c · 06 · 07 · 08 · 09 · 10 · 11 · 12 · 13 · 14 · 15 · 16 · 20 · 21 · 22 · 23 · 32 · 32b · 33 · 34 · 35 · 38 (A và B) · 44 · 45 · 46 · 53 · lớp phủ 52 | Mở lớp phủ nhập mã nhân viên (PIN), đồng thời xoá sạch ô mã và dòng nhắc |

### 1.2 Flow 01 · Đăng ký khám vãng lai

| Phím | Màn | Hành động |
|---|---|---|
| `I` | 01b · Chọn nhu cầu | Mở lớp phủ "cảnh báo không thao tác" |
| `Enter` | 02a · Chờ quét · 02b · Lỗi lần 1 | Quét thành công → nạp danh tính NGUYỄN VĂN AN / 1948 → rẽ 3 nhánh (20 xác nhận từng người · 04 xác nhận danh tính · 21 thêm-hay-kết thúc) |
| `E` | 02a | Quét lỗi lần 1 → sang 02b |
| `E` | 02b | Quét lỗi lần 2 → sang 03a nhập tay |
| `D` | 03a · Nhập tay · 03d · Bàn phím chữ | Sang 03b — màn lỗi sai định dạng E-003 |

### 1.3 Flow 02 · Định tuyến triệu chứng

| Phím | Màn | Hành động |
|---|---|---|
| `1` | 09 · Chọn triệu chứng | Sang 12 · Phòng khám gợi ý |
| `2` | 09 | Sang 10 · Hỏi thêm triệu chứng |
| `3` | 09 | Sang 11 · Cảnh báo cấp cứu |

### 1.4 Flow 03 · Tra cứu quyền lợi BHYT

| Phím | Màn | Hành động |
|---|---|---|
| `1`…`7` | 13 · hi-checking | Chọn kịch bản 0…6 (đủ quyền lợi · cổng chậm · mất mạng · thẻ chưa hiệu lực · thẻ hết hạn · sai danh tính · hỏi giấy chuyển) |
| `L` | 13 | Lối tắt ép kịch bản 2 — mất mạng |
| `F` | 13 | Đặt bối cảnh "nhóm gia đình" |
| `W` | 13 | Đặt bối cảnh "đặt lịch qua web" |
| `I` / `O` | 13 · 15 | Máy in hoạt động / máy in hỏng |
| `P` | 15 · hi-entitlement | Sang 17 · màn đóng phí |
| `X` | 15 | Đặt kịch bản 7 — ngoại tuyến |

### 1.5 Flow 04 · Thanh toán

| Phím | Màn | Hành động |
|---|---|---|
| `E` | 18 · pay-qr | Ép mã QR hết hạn → sang 19 |
| `P` | 18 | Đã thu tiền nhưng in lỗi → sang 47 · print-error-paid |
| `F` | 18 | Chỉ đánh dấu máy in phiếu hỏng — **không chuyển màn** |
| `N` | 18 | Sang phiếu tạm: 38-A nếu in được, 38-B nếu không in được |
| `I` / `O` | 18 | Máy in hoạt động / máy in hỏng |

### 1.6 Flow 06 · Đặt lịch qua web

| Phím | Màn | Hành động |
|---|---|---|
| `P` | 50 · web-pay-qr (cả bản tĩnh và bản có nhịp đếm) | Đánh dấu đã thanh toán → sang màn hoàn tất |

### 1.7 Flow 07 · Check-in lịch hẹn

| Phím | Màn | Hành động |
|---|---|---|
| `Enter` | 32 · checkin-scan | Tra cứu lịch hẹn → rẽ 3 nhánh (33 xác nhận · 34 đến muộn · 35 không tìm thấy) |
| `L` | 32 | Ép nhánh đến muộn (lệch giờ hẹn 21 phút) |
| `E` | 32 | Ép nhánh không tìm thấy → 35 |

### 1.8 Flow 08 · Hỗ trợ và tiếp tục (lớp phủ)

| Phím | Lớp phủ | Hành động |
|---|---|---|
| `R` | 36 · help-requested | Đóng lớp phủ, quay về màn đang làm dở |
| `T` | 36 | Chuyển sang lớp phủ nhập mã nhân viên, xoá sạch ô mã — cùng việc với nút **Nhập mã PIN** mới thêm trên màn 36 |
| `H` | 36 | Sang 53 · kiosk-handoff-to-desk |
| `F8` | 52 · kiosk-idle-warning | Chuyển sang lớp phủ nhập mã nhân viên |

### 1.9 Flow 11 · Xử lý ngoại lệ tại quầy

| Phím | Màn | Hành động |
|---|---|---|
| `↓` / `↑` | 40 · desk-case-queue | Chuyển dòng ca đang chọn |
| `Tab` | 40 · 41 · 42 | Đổi tiêu điểm trong màn |
| `Enter` | 40 | Mở ca đang chọn (7 loại ca → 7 màn 41 khác nhau) |
| `D` / `R` | 40 (biến thể hồ sơ offline) | Chưa có hồ sơ offline / đã có mạng trở lại và hồ sơ đã đồng bộ |
| `Esc` | 41 · 42 | Quay lại hàng đợi |
| `Enter` | 41 | Sang bước kiểm trùng |
| `←` / `→` | 42 · Có trùng | Chọn hồ sơ giữ lại |
| `Enter` | 42 | Xác nhận → 43 · desk-activated |
| `Enter` | 43 | Ca kế tiếp → quay về hàng đợi |

### 1.10 Flow 05, 09, 10

Ba luồng này **không có phím tắt riêng** trong Figma — chỉ `F8` theo Mục 1.1 (Flow 05 trên 4 màn,
Flow 09 trên 2 màn; Flow 10 không có phím nào).

## 2. Phím chỉ có trong bản HTML

| Phím | Màn | Lý do thêm |
|---|---|---|
| `G` | 21 · 22 · 23 | Nạp sẵn nhóm 4/4 người để xem ngay màn tổng hợp — Figma dựng dần qua từng vòng quét nên không cần phím này |
| `F9` | mọi màn | Mở lớp phủ 52 · cảnh báo không thao tác (trong Figma lớp phủ này chỉ tự bật sau 90 giây) |
| `F10` | mọi màn | Mở lớp phủ 52b · cảnh báo không thao tác sau khi đã thanh toán |
| `Esc` | khi có lớp phủ | Đóng lớp phủ — lối thoát chung của bản HTML |

## 3. Giá trị gõ vào quyết định màn kế tiếp

### 3.1 Số định danh ở màn nhập tay (03a–03d)

| Gõ vào | Kết quả |
|---|---|
| Đúng 10 hoặc 12 chữ số, hoặc đủ 15 ký tự | Nút "Tiếp tục" bật sáng |
| Độ dài khác | Nút mờ; bấm vẫn đi tới 03b · lỗi sai định dạng E-003 |
| `000000000000` | Mở lớp phủ 36 · gọi điều dưỡng hỗ trợ |

### 3.2 Mã lịch hẹn ở màn 32b · nhập mã bằng tay (6 chữ số)

| Mã | Điều kiện kèm theo | Kết quả |
|---|---|---|
| `001234` | Chưa đặt qua web | 33 · xác nhận — Nguyễn Văn An · 09/12/2026 · 09:00–09:30 |
| `001234` | Đã đặt qua web và lịch còn hiệu lực | 33 · xác nhận — lấy tên và giờ từ lịch web |
| `001236` | — | 33 · xác nhận — 09/12/2026 · 08:00–08:30 |
| `001237` | — | 33 · xác nhận — Lò Thị Lan · 07/12/2026 · 14:00–14:30 (lệch 21 phút nên rẽ sang 34 · đến muộn) |
| Đủ 6 số nhưng không khớp | — | 35 · không tìm thấy lịch hẹn |

> Bản HTML khác Figma (CR-20261228-001): `001236` là 10/12/2026 · 08:00–08:30; mã đã hủy sang màn 35;
> lịch đặt thêm trên web có mã từ `001238`.

### 3.3 Mã nhân viên ở lớp phủ 37

| Gõ vào | Kết quả |
|---|---|
| `2580` | Mở bảng chẩn đoán thiết bị |
| 4 số khác | Báo sai mã, xoá ô nhập |

### 3.4 Mật khẩu ở màn đăng nhập web (54)

| Gõ vào | Kết quả |
|---|---|
| `MinhHoa123` | Đăng nhập thành công |
| Mật khẩu khác | 54e · báo sai; sai lần thứ 5 thì khoá 15 phút (CR-20261228-001, Figma là lần thứ 6) |

### 3.5 Mã ca ở màn quầy (40)

Mã ca là dữ liệu sẵn trong hàng đợi, **không gõ vào**: `CC-0121` · `T-023` · `GD-001234` và bốn mã khác.
Số phiếu in ra ở màn 43 do Figma đặt riêng cho từng ca, không suy từ mã ca.

## 4. Mốc thời gian tự chạy

| Mốc | Nơi áp dụng | Kết quả |
|---|---|---|
| 90 giây không thao tác | mọi màn ki-ốt 1080 × 1920 (trừ 13 và 02b, hai màn này có mốc riêng bên dưới) | Tự mở lớp phủ 52 · cảnh báo không thao tác |
| 2,6 giây | 02b · Lỗi lần 1 | Tự quay về 02a · chờ quét — muốn dùng phím `E` ở 02b thì phải bấm trong 2,6 giây đó |
| 5 giây | 53 · kiosk-handoff-to-desk | Tự sang 40 · hàng đợi quầy |
| 20 giây trong lớp phủ 52 | lớp phủ 52 | Nếu đã thanh toán thì sang màn quầy nhận phiếu in lại; chưa thanh toán thì xoá sạch và về sảnh |
| 3 phút | 18 · pay-qr | Mã QR hết hạn → sang 19 |
| 10 phút | 50 · web-pay-qr | Mã QR của web hết hạn |
| 15 phút | 54e · khoá đăng nhập | Hết khoá, cho đăng nhập lại |
| 10 giây | 13 · hi-checking | Trả kết quả tra cứu (bản HTML rút còn 2,2 giây cho dễ thử) |
