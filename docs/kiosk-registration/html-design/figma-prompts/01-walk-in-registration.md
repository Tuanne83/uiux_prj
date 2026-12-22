---
type: figma-prompts
feature: kiosk-registration
status: stale
updated: 2026-12-07
links:
  - docs/kiosk-registration/srs/kiosk-registration-userflow.md
  - docs/kiosk-registration/html-design/figma-prompts/00-base.md
---

# kiosk-registration — Figma Prompts: Flow 1 walk-in-registration (7 màn)

> File độc lập — đưa riêng file này cho 1 AI/designer khác vẫn đủ hiểu để dựng cả 7 màn, không cần mở file nào khác trong folder `figma-prompts/`. Bản đầy đủ của "Base rules" (bảng khung 4 loại thiết bị, timing chi tiết, lý do thiết kế) nằm ở `00-base.md` cùng folder — chỉ cần tra khi nghi ngờ.

> Mục tiêu nghiệp vụ: Lấy số khám vãng lai cho người đi một mình, không đặt lịch trước (T1).

## Base rules (dán kèm — áp dụng mọi màn trong file này)

Bối cảnh: ki-ốt đăng ký khám bệnh viện Việt Nam. Người dùng chính lớn tuổi, đồng bào dân tộc thiểu số, đọc tiếng Việt hạn chế, thị lực kém, sợ chạm màn hình. Operate mode, light mode duy nhất.

**Khung thiết kế:** Ki-ốt cảm ứng 32-inch đặt ĐỨNG (portrait) — **1080 × 1920px**, tỉ lệ 9:16. Bố cục xếp THEO CHIỀU DỌC (header trên → nội dung chính giữa → nút/banner cấp cứu gần đáy), KHÔNG xếp nhiều thẻ/nút thành hàng ngang tràn khung như kiểu landscape.

Màu: Primary `#0284C7` (chữ trắng trên nền này) · Success `#16A34A` (CHỈ icon/badge nhỏ trên nền trắng, KHÔNG BAO GIỜ phủ toàn nền màn hình) · Warning/Edge `#F59E0B` · Destructive/Emergency `#DC2626` (chỉ cấp cứu/lỗi nặng) · Background `#FFFFFF`/`#F8FAFC` · Text `#0F172A`/`#475569` · Border `#E2E8F0`.

Font: Be Vietnam Pro 600-700 (heading/số liệu, 32-40px) · Noto Sans 400-500 (body ≥24px) · Google Fonts.

Quy tắc bắt buộc:
- **Nút "Gọi điều dưỡng hỗ trợ" có mặt ở MỌI màn ki-ốt** (góc màn, không nổi bật bằng nút chính) — chạm bất kỳ lúc nào → màn `[36] help-requested` (file `08-help-and-resume.md`), giữ nguyên dữ liệu phiên.
- **Overlay `[52] kiosk-idle-warning`** (file `08-help-and-resume.md`) tự xuất hiện ĐÈ lên màn đang dở khi dừng quá lâu không thao tác — không cần vẽ ở từng màn, chỉ cần biết hành vi này tồn tại trên mọi màn của flow này (trừ màn tự-chờ-hệ-thống).
- 1 hành động chính/màn. Nút ≥64-80px cao, khoảng cách giữa nút ≥24px.
- Icon LUÔN kèm label chữ — KHÔNG emoji, KHÔNG icon-only.
- Mỗi trạng thái loại trừ nhau (thành công/lỗi/hết hạn...) = màn riêng, không nhồi chung 1 khung.
- Flow này có 7 màn chính tuần tự theo happy-path ([1a]→[1b]→[2]→[3]→[4]→[5]→[6]) → **BẮT BUỘC thêm chỉ báo bước** ("Bước X/Y" hoặc dot stepper) gần header ở mọi màn chính (không tính màn error/toast tạm thời).
- Không hover-only state. TRÁNH: neumorphism, gradient sặc sỡ, màu neon, dark mode, animation marketing.
- Chuyển cảnh — **Figma Prototype: Animation = Smart Animate cho MỌI connection** (KHÔNG Dissolve/Push/Slide/Instant). Layer PHẢI cùng tên giữa 2 frame để Smart Animate nội suy đúng. Tiến (Tiếp tục/Xác nhận) = content layer lệch phải +24px/opacity 0 ở frame đích, 250ms Ease Out; lùi (Quay lại) = ngược hướng, lệch trái -24px; màn kết quả dùng lại cách dựng "tiến" (KHÔNG bounce/confetti). Nếu build code: CSS `@media (prefers-reduced-motion: reduce){*{animation:none!important;transition:none!important}}`.
- Dữ liệu demo (tên/năm sinh/số lượng) PHẢI nhất quán giữa mọi màn trong file này khi cùng tham chiếu 1 người (vd năm sinh ở [4] phải khớp badge ưu tiên "≥75 tuổi" ở [5] nếu dùng).
- Đích chuyển màn sang FILE KHÁC ghi dạng `→ [N] tên-màn (file khác)` — không viết cú pháp HTML.
- **Khi build bằng code (HTML/CSS): BẮT BUỘC cơ chế thu phóng theo cửa sổ trình duyệt (scale-to-fit)** cho khung 1080×1920px — CSS var `--s` + `transform:scale(var(--s))`, JS tính lại `--s` khi `resize`, giới hạn KHÔNG scale > 1 (giữ đúng tỉ lệ thật, tránh vỡ nét). Công thức đầy đủ: `00-base.md` Mục "Thu phóng theo khung trình duyệt". Thiếu cơ chế này → khung bị cắt/tràn khi cửa sổ nhỏ hơn 1080×1920.

---

### [1a] kiosk-welcome-consent

```
Màn ĐẦU TIÊN, CHỈ làm 1 việc: xin đồng ý xử lý dữ liệu cá nhân.

- Header: logo bệnh viện trái, chọn ngôn ngữ (Việt/English) + icon giọng nói phải
- Giữa: "Kính chào quý người bệnh" + "Chạm để bắt đầu" (heading lớn, icon tay chạm)
- 1 đoạn giải thích ngắn lý do cần đồng ý
- 1 checkbox DUY NHẤT: "Tôi đồng ý xử lý dữ liệu cá nhân theo quy định"
- 1 nút "Tiếp tục": xám disabled khi chưa tích → Primary active khi đã tích
- Helper: "Cần hỗ trợ? Mời đến quầy tiếp đón."
- Banner cấp cứu cố định đáy màn, icon dấu cộng #DC2626, "Trường hợp cấp cứu — đi thẳng lối này"
KHÔNG hiện 3 nút lựa chọn nhu cầu ở màn này.

ĐÍCH: tích checkbox + chạm "Tiếp tục" → [1b] kiosk-welcome-options (cùng file).

Entry: màn này là màn GỐC của toàn bộ ki-ốt — mọi reset phiên (idle-timeout không phản hồi ở `[52]` file 08) đều quay về đây.
```

### [1b] kiosk-welcome-options

```
Màn THỨ HAI, hiện sau khi đã đồng ý ở màn 1a (fade/slide vào).

- Header giống hệt màn 1a
- Góc trái dưới header: link nhỏ "← Xem lại thông tin đồng ý" (màu #475569, không nổi bật) quay về màn 1a, giữ nguyên checkbox đã tích
- Giữa: "Kính chào quý người bệnh" + "Quý khách cần làm gì hôm nay?"
- DUY NHẤT 1 bộ 3 thẻ lớn, xếp ngang, icon + label, Primary đầy đủ (active ngay):
  1. Icon giấy tờ — "Lấy số khám (Chưa đặt lịch)"
  2. Icon lịch — "Đã đặt lịch hẹn trước"
  3. Icon nhóm người — "Đăng ký cho nhóm gia đình"
- Banner cấp cứu cố định đáy màn
KHÔNG checkbox ở màn này. KHÔNG lặp lại bộ 3 thẻ (chỉ 1 bản duy nhất trong khung).

ĐÍCH: thẻ 1 → [2] kiosk-identify (tiếp flow này). Thẻ 2 → [32] checkin-scan (file 07-appointment-checkin). Thẻ 3 → [2] kiosk-identify (file 05-family-registration dùng lại màn [2]/[3]/[4] chung, rồi rẽ sang family).
```

### [2] kiosk-identify

```
Mục đích: nhận diện người bệnh qua 4 cách — căn cước gắn chip, mã QR VssID/VNeID, mã vạch thẻ BHYT giấy, hoặc chuyển nhập tay.

- Heading: "Đưa giấy tờ vào đầu đọc" + icon đầu đọc lớn, hoạt ảnh quét nhẹ (không phức tạp)
- 4 icon nhỏ hàng ngang bên dưới minh họa 4 loại giấy tờ chấp nhận, mỗi icon có label ngắn
- Nút phụ "Nhập tay" (outline, không phải Primary) góc dưới — dẫn sang [3]
- Nút "Quay lại" góc trên trái, về [1b]
STATES (vẽ riêng):
- Default: đang chờ quét
- Lỗi lần 1: toast nhỏ "Chưa đọc được, thử lại" — vẫn ở màn này
- Lỗi lần 2: tự chuyển sang [3] kiosk-identify-manual (ghi chú transition, không cần vẽ riêng)

ĐÍCH: đầu đọc nhận được giấy tờ hợp lệ → [4] kiosk-confirm-identity (cùng file).

Màn này DÙNG CHUNG với flow 05-family-registration (quét người thứ 2, 3, 4 lặp lại đúng màn này, rồi dẫn sang [20] family-person-confirm file 05 thay vì [4]).
```

### [3] kiosk-identify-manual

```
Mục đích: nhập tay số định danh (12 số) hoặc mã thẻ BHYT (10 số/15 ký tự) bằng bàn phím cỡ lớn.

- Form: 1 ô input lớn, bàn phím số ảo cỡ lớn (phím ≥64px) hiện ngay dưới, không cần bàn phím hệ thống
- Label rõ: "Nhập số định danh cá nhân hoặc mã thẻ BHYT"
- Nút "Tiếp tục" Primary, disabled tới khi đủ ký tự hợp lệ
- Nút "Quay lại" về [2]
STATES:
- Default
- Lỗi `E-003` (sai định dạng): border đỏ quanh input + message inline dưới input: "Số không đúng định dạng (10, 12 hoặc 15 ký tự)" — màu Destructive #DC2626, KHÔNG dùng toast che khuất bàn phím
- Không tìm thấy hồ sơ: chuyển sang [36] help-requested (file 08-help-and-resume)

ĐÍCH: đúng định dạng và tìm thấy hồ sơ → [4] kiosk-confirm-identity (cùng file).
```

### [4] kiosk-confirm-identity

```
Mục đích: xác nhận đúng người trước khi tiếp tục.

- Card trung tâm: họ tên + năm sinh (chữ rất lớn, Be Vietnam Pro 700) + số định danh che bớt giữa (`0123****8901`)
- 2 nút ngang bằng nhau, cỡ lớn: "Đúng là tôi" (Primary) / "Không phải tôi (Quét lại)" (outline, quay về [2])
Không cần thêm thông tin nào khác trên màn — giữ tối giản để tránh lộ thông tin nhạy cảm (không ghi khoa khám ở đây).

ĐÍCH: "Đúng là tôi" → [5] kiosk-priority (cùng file).
```

### [5] kiosk-priority

```
Mục đích: xác nhận diện ưu tiên (tự nhận theo tuổi, hoặc tự khai thai sản/khuyết tật/người có công).

- Heading: "Diện ưu tiên khám"
- Nếu hệ thống tự nhận diện (< 6 tuổi, ≥ 75 tuổi): hiện sẵn badge diện ưu tiên + text giải thích, có nút "Đúng vậy, tiếp tục"
- Nếu không tự nhận diện: hiện danh sách lựa chọn tự khai (thai sản / khuyết tật nặng / người có công / không thuộc diện nào) dạng radio card lớn
- Nút "Tiếp tục" Primary, nút "Quay lại" về [4]

ĐÍCH: "Tiếp tục" → [7] symptom-who (file 02-symptom-routing) để chọn phòng khám theo triệu chứng, rồi vòng lại khu vực thanh toán/BHYT trước khi tới [6] ticket-printed.
```

### [6] ticket-printed

```
Mục đích: xác nhận phiếu đã in — màn SUCCESS, dùng màu Success #16A34A cho icon/badge.

- Icon check lớn màu Success + "Đã in phiếu khám của quý khách"
- Minh họa phiếu 2 vùng: vùng công khai (số thứ tự RẤT lớn) + vùng riêng tư (mờ đi, chỉ icon đại diện, không hiện chi tiết thật trên màn hình)
- Sơ đồ chỉ đường đơn giản tới phòng khám (icon bản đồ + mũi tên, không cần bản đồ chi tiết)
- 2 nút: "Hoàn tất" (Primary, dẫn tới [39] lobby-display, file 10-wayfinding-and-call) / "Đăng ký thêm cho người thân" (outline, nếu chưa đủ 4 người trong phiên → [2] kiosk-identify, cùng file này, quét giấy tờ người tiếp theo — [2] sẽ tự dẫn sang [20] family-person-confirm file 05, KHÔNG nhảy thẳng tới [20])

Màn này DÙNG CHUNG — là đích "thành công" của cả flow này, flow hi-entitlement và flow payment khi gọi từ walk-in-registration.
```
