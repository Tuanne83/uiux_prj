---
type: figma-prompts
feature: kiosk-registration
status: stale
updated: 2026-12-08
links:
  - docs/kiosk-registration/srs/kiosk-registration-userflow.md
  - docs/kiosk-registration/html-design/figma-prompts/00-base.md
---

# kiosk-registration — Figma Prompts: Flow 6 web-booking (13 màn, khung mobile iPhone 12 Pro 390×844px)

> File độc lập. Bản đầy đủ "Base rules" ở `00-base.md` cùng folder.

> Mục tiêu nghiệp vụ: Đặt lịch khám từ xa trên web trước ngày khám, cho người nhà chủ động chọn triệu chứng/phòng, ngày giờ và hình thức khám (T3).

## Base rules (dán kèm — áp dụng mọi màn trong file này)

Bối cảnh: web đặt lịch khám bệnh viện Việt Nam, dùng trên điện thoại cá nhân — người đặt hộ (con/cháu) cho người lớn tuổi, không nhất thiết là người bệnh trực tiếp. Light mode duy nhất.

**Khung thiết kế:** Điện thoại cá nhân, mô phỏng **iPhone 12 Pro** — khung Figma Frame đúng **390 × 844px** (đơn vị CSS point/pixel thiết kế, KHÔNG phải pixel vật lý; iPhone 12 Pro có pixel vật lý 1170×2532 ở tỉ lệ 3x nhưng dựng frame bằng 390×844 là chuẩn). Mọi màn trong file này dùng ĐÚNG 1 kích thước frame này — không tự đổi sang 375/414/430px của model điện thoại khác. Form/login/modal đặt trong 1 box hẹp căn giữa (~342px, padding 24px mỗi bên trong frame 390px), KHÔNG trải rộng hết màn hình.

Màu: Primary `#0284C7` · Success `#16A34A` (chỉ icon/badge, KHÔNG phủ nền toàn màn) · Warning/Edge `#F59E0B` · Destructive/Emergency `#DC2626` (dùng nhạt hơn cho hành động hủy/rút đồng ý — KHÔNG phải cấp cứu) · Background `#FFFFFF`/`#F8FAFC` · Text `#0F172A`/`#475569` · Border `#E2E8F0`.

Font: Be Vietnam Pro 600-700 (heading, 28-32px trên mobile) · Noto Sans 400-500 (body ≥16px) · Google Fonts.

Quy tắc bắt buộc:
- 1 hành động chính/màn. Nút web ≥44px cao.
- Icon LUÔN kèm label — KHÔNG emoji, KHÔNG icon-only.
- Mỗi trạng thái loại trừ nhau = màn riêng ([24] login / [54] locked là 2 màn KHÁC NHAU, [54] KHÔNG phải modal đè lên [24]).
- Flow này có nhiều hơn 4 màn chính tuần tự trên happy-path đặt lịch mới ([25]→[26] nếu cần→[7]symptom-who(file 02)→[27]→[28]) → nên có chỉ báo bước trên nhánh đặt-lịch-mới (KHÔNG áp cho [24]/[54]/[48] là màn đăng nhập/đăng ký, KHÔNG áp cho [30]/[31]/[49] là màn quản lý lịch đã có).
- Không hover-only. TRÁNH: neumorphism, gradient, dark mode, animation marketing.
- Chuyển cảnh — **Figma Prototype: Animation = Smart Animate cho MỌI connection** (KHÔNG Dissolve/Push/Slide/Instant). Layer PHẢI cùng tên giữa 2 frame để nội suy đúng. Tiến = content layer lệch phải +24px/opacity 0 ở đích, 250ms Ease Out; lùi = ngược hướng; mở bottom sheet ([31]) = sheet layer (cùng tên) đặt vị trí Y = chiều cao khung lúc bắt đầu, nội suy trượt lên, 250ms Ease Out. Nếu build code: `prefers-reduced-motion` CSS guard.
- Error inline khi sai mật khẩu KHÔNG xác nhận số định danh tồn tại hay không (chống dò tài khoản).
- Đích sang FILE KHÁC ghi dạng `→ [N] tên-màn (file khác)`.
- **Khi build bằng code (HTML/CSS): BẮT BUỘC cơ chế thu phóng theo cửa sổ trình duyệt (scale-to-fit)** cho khung 390×844px (iPhone 12 Pro) — CSS var `--s` + `transform:scale(var(--s))`, JS tính lại `--s` khi `resize`, giới hạn KHÔNG scale > 1 (giữ đúng tỉ lệ điện thoại thật, tránh vỡ nét). Công thức đầy đủ: `00-base.md` Mục "Thu phóng theo khung trình duyệt". Thiếu cơ chế này → khung bị cắt/tràn khi cửa sổ nhỏ hơn 390×844.

---

### [24] web-login

```
Mobile 390×844px (iPhone 12 Pro). Form đăng nhập trong 1 box hẹp căn giữa (~342px), KHÔNG trải rộng hết màn hình.

- Input số định danh (12 số) + input mật khẩu (có icon ẩn/hiện)
- Nút "Đăng nhập" Primary full-width trong box
- Link phụ "Đăng ký tài khoản mới" dưới nút
- Error inline dưới input khi sai mật khẩu: "Sai mật khẩu, còn dưới 5 lần thử" (KHÔNG xác nhận số định danh tồn tại hay không — chống dò tài khoản)

ĐÍCH: đăng nhập đúng → [25] web-patient-pick. Sai quá 5 lần → [54] web-login-locked. "Đăng ký tài khoản mới" → [48] web-register.
```

### [54] web-login-locked

```
Mobile 390×844px (iPhone 12 Pro), màn riêng (không phải modal đè lên [24]).

- Icon khóa + "Đăng nhập tạm thời bị khóa"
- Đồng hồ đếm ngược 15:00 rõ ràng
- Text: "Vui lòng thử lại sau khi hết thời gian khóa"
- Không có input nào active trên màn này

ĐÍCH: hết 15 phút khóa → tự động mở lại [24] web-login, cho nhập lại.
```

### [48] web-register

```
Mobile 390×844px (iPhone 12 Pro), form trong box hẹp căn giữa.

- Input: số định danh (12 số), số điện thoại, mật khẩu
- Checkbox đồng ý xử lý dữ liệu cá nhân — nút "Hoàn tất đăng ký" disabled tới khi tích
- Link "Đã có tài khoản? Đăng nhập" → về [24]

ĐÍCH: đăng ký thành công → [25] web-patient-pick.
```

### [25] web-patient-pick

```
Mobile 390×844px (iPhone 12 Pro).

- Heading: "Chọn người khám"
- Danh sách card người thân đã lưu (ảnh đại diện mặc định + tên), chạm để chọn
- Nút phụ "+ Thêm hồ sơ người thân" dưới danh sách
- Icon "Lịch hẹn của tôi" góc trên phải (dẫn sang [30])

ĐÍCH: chọn 1 người → sang flow con [7] symptom-who (file 02-symptom-routing, layout thu gọn cho mobile 390×844px — iPhone 12 Pro — khi dùng ở đây, KHÔNG dùng khung ki-ốt 1080×1920 gốc của file 02). "+ Thêm hồ sơ" → [26] web-relative-add.
```

### [26] web-relative-add

```
Mobile 390×844px (iPhone 12 Pro), form trong box.

- Input: họ tên, ngày sinh, số định danh người thân
- Nếu dưới 16 tuổi (tự tính từ ngày sinh): hiện thêm checkbox bắt buộc "Tôi là cha/mẹ hoặc người giám hộ hợp pháp, xác nhận thông tin trên" (`BR-014`)
- Nút "Lưu hồ sơ" Primary, disabled nếu thiếu checkbox giám hộ khi cần
- Nút "Quay lại" (outline), về [25]

ĐÍCH: "Lưu hồ sơ" hợp lệ → thẳng [7] symptom-who (file 02-symptom-routing) để chọn triệu chứng/chuyên khoa cho người thân vừa thêm (KHÔNG quay về danh sách [25] — đặt lịch tiếp tục luôn cho người này). "Quay lại" → [25] web-patient-pick.
```

### [27] web-slot-pick

```
Mobile 390×844px (iPhone 12 Pro). Hiện SAU khi đã chọn triệu chứng/phòng (từ flow con symptom-routing, file 02).

- Hiện rõ phòng khám đã xác định ở đầu trang (không sửa được ở đây)
- Lịch chọn ngày dạng carousel ngang các ngày gần nhất
- Lưới khung giờ còn trống (chip), disabled nếu đã kín — nếu TOÀN BỘ ngày đã chọn hết giờ: hiện message "Ngày này đã hết khung giờ trống, mời chọn ngày khác"
- Radio chọn hình thức khám: "Khám BHYT (giữ chỗ, xác thực tại viện)" / "Khám dịch vụ (cần thanh toán giữ chỗ)"
- Nút "Tiếp tục" Primary
- Nút "Quay lại" (outline), về [25]

ĐÍCH: "Khám BHYT" → thẳng [28] web-booking-confirm (hoặc [29] nếu trùng lịch). "Khám dịch vụ" → [50] web-pay-qr trước khi tới [28]. "Quay lại" → [25] web-patient-pick.
```

### [29] web-booking-conflict

```
Mobile 390×844px (iPhone 12 Pro) — màn Warning #F59E0B.

- Icon cảnh báo + "Trùng lịch hoặc vượt giới hạn đặt lịch trong ngày"
- Text giải thích ngắn gọn giới hạn (không nhồi số liệu kỹ thuật)
- 2 nút: "Đổi khung giờ khác" (Primary, về [27]) / "Xem lịch hẹn đã có" (outline, → [30])
```

### [28] web-booking-confirm

```
Mobile 390×844px (iPhone 12 Pro) — màn Success #16A34A (chỉ icon, nền trắng).

- Icon check + "Đặt lịch thành công"
- Card: mã hẹn (chữ lớn) + mã QR để mang tới ki-ốt + số phòng + ngày giờ
- Nút "Xem danh sách lịch hẹn" Primary
- Nút "Quay về trang chủ" (outline, dưới nút Primary)

ĐÍCH: "Xem danh sách lịch hẹn" → [30] web-booking-list. "Quay về trang chủ" → [25] web-patient-pick. Mã QR trên phiếu này được quét lại ở [32] checkin-scan (file 07-appointment-checkin) vào ngày hẹn.
```

### [50] web-pay-qr

```
Mobile 390×844px (iPhone 12 Pro).

- Mã QR lớn + đồng hồ đếm ngược 10:00
- Text: "Giữ chỗ trong 10 phút, vui lòng thanh toán để hoàn tất đặt lịch dịch vụ"

ĐÍCH: thanh toán thành công → [28] web-booking-confirm. Hết giờ → [51] web-pay-timeout.
```

### [51] web-pay-timeout

```
Mobile 390×844px (iPhone 12 Pro) — màn Warning #F59E0B.

- Icon đồng hồ hết giờ + "Đã hết 10 phút giữ chỗ"
- Text: "Lịch hẹn tạm đã hủy, khung giờ đã được nhả lại"
- Nút "Chọn lại khung giờ" Primary, về [27]
```

### [30] web-booking-list

```
Mobile 390×844px (iPhone 12 Pro).

- Icon/nút "Quay về trang chủ" góc trên trái (header)
- Danh sách card lịch hẹn, mỗi card: ngày giờ + trạng thái (badge màu theo trạng thái: Đã xác nhận=Success, Chờ duyệt hoàn/Đang hoàn tiền=Warning, Từ chối hoàn=Destructive nhạt)
- Mỗi card có nút "Hủy lịch" nếu đang Đã xác nhận
- Link "Quyền riêng tư & Rút lại đồng ý dữ liệu" cuối trang → [49]

ĐÍCH: "Hủy lịch" → mở bottom sheet [31] web-cancel-refund (đè lên màn này, không chuyển hẳn màn). "Quay về trang chủ" → [25] web-patient-pick. Tới ngày khám, người dùng mang mã QR (đã cấp ở [28]) ra ki-ốt sảnh viện → [32] checkin-scan (file 07-appointment-checkin) — đây là CẦU NỐI duy nhất từ web sang ki-ốt, không phải nút bấm trong app mà là hành động ngoài đời (cầm điện thoại ra quầy quét).
```

### [31] web-cancel-refund

```
Mobile 390×844px (iPhone 12 Pro) — modal/sheet xác nhận (trượt từ dưới lên, đè lên [30]).

- Text rõ điều kiện hoàn tiền: "Hủy trước 12 tiếng: hoàn tiền trong 5-7 ngày làm việc. Hủy dưới 12 tiếng: không hoàn tiền" — tính thời gian còn lại hiện ngay trên màn
- 2 nút: "Xác nhận hủy" (Destructive nhạt, vì là hành động không hoàn tác) / "Quay lại (Không hủy)" (outline, mặc định focus)

ĐÍCH: cả 2 nút đều đóng sheet, quay về [30] web-booking-list — khác nhau ở TRẠNG THÁI card: "Xác nhận hủy" đổi badge card đó thành "Chờ duyệt hoàn" (nếu hủy trước giờ hẹn ≥12h) hoặc "Đã hủy, không hoàn phí" (nếu <12h); "Quay lại (Không hủy)" giữ nguyên trạng thái "Đã xác nhận".
```

### [49] web-privacy-withdraw

```
Mobile 390×844px (iPhone 12 Pro).

- Hiện lại nội dung đã đồng ý trước đó (tóm tắt)
- Nút "Xác nhận rút lại đồng ý" (Destructive nhạt) — cảnh báo rõ hệ quả: sẽ đăng xuất và không dùng được đặt lịch online nữa
- Nút "Quay lại" (outline)

ĐÍCH: "Xác nhận rút lại đồng ý" → thu hồi quyền xử lý dữ liệu, đăng xuất → [24] web-login. "Quay lại" → [30] web-booking-list (không đổi gì).
```
