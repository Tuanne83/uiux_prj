---
type: figma-prompts
feature: kiosk-registration
status: stale
updated: 2026-12-07
links:
  - docs/kiosk-registration/srs/kiosk-registration-userflow.md
  - docs/kiosk-registration/html-design/figma-prompts/00-base.md
---

# kiosk-registration — Figma Prompts: Flow 7 appointment-checkin (5 màn)

> File độc lập. Bản đầy đủ "Base rules" ở `00-base.md` cùng folder.

> Mục tiêu nghiệp vụ: Check-in tại ki-ốt cho người đã đặt lịch trước, tra lại BHYT tại thời điểm khám và in số (T4).

> **Sửa so với bản gốc:** tài liệu nghiệp vụ cũ ghi "Khung 1024px" cho flow này — đây là breakpoint viết tài liệu BA, KHÔNG phải tỉ lệ vật lý thật. Vì đây là màn người bệnh thao tác trực tiếp trên ki-ốt (giống walk-in-registration), khung ĐÚNG là ki-ốt portrait 1080×1920, không phải 1024 landscape.

## Base rules (dán kèm — áp dụng mọi màn trong file này)

Bối cảnh: ki-ốt đăng ký khám bệnh viện Việt Nam. Người dùng chính lớn tuổi, đồng bào dân tộc thiểu số, đọc tiếng Việt hạn chế, thị lực kém. Operate mode, light mode duy nhất.

**Khung thiết kế:** Ki-ốt cảm ứng 32-inch đặt ĐỨNG (portrait) — **1080 × 1920px**, tỉ lệ 9:16. Xếp khối THEO CHIỀU DỌC.

Màu: Primary `#0284C7` · Success `#16A34A` (chỉ icon/badge, KHÔNG dùng ở flow này — không có màn success riêng, check-in xong rẽ qua hi-entitlement) · Warning/Edge `#F59E0B` (dùng ở [34], [35]) · Destructive `#DC2626` (chỉ cấp cứu, KHÔNG dùng ở đây) · Background `#FFFFFF`/`#F8FAFC` · Text `#0F172A`/`#475569` · Border `#E2E8F0`.

Font: Be Vietnam Pro 600-700 (heading) · Noto Sans 400-500 (body ≥24px) · Google Fonts.

Quy tắc bắt buộc:
- **Nút "Gọi điều dưỡng hỗ trợ" có mặt ở MỌI màn ki-ốt** (góc màn, không nổi bật bằng nút chính) — chạm bất kỳ lúc nào → màn `[36] help-requested` (file `08-help-and-resume.md`), giữ nguyên dữ liệu phiên.
- **Overlay `[52] kiosk-idle-warning`** (file `08-help-and-resume.md`) tự xuất hiện ĐÈ lên màn đang dở khi dừng quá lâu không thao tác — không cần vẽ ở từng màn, chỉ cần biết hành vi này tồn tại trên mọi màn của flow này (trừ màn tự-chờ-hệ-thống).
- 1 hành động chính/màn. Nút ≥64-80px, khoảng cách ≥24px.
- Icon LUÔN kèm label — KHÔNG emoji, KHÔNG icon-only.
- Mỗi trạng thái loại trừ nhau = màn riêng. Chỉ 5 màn, KHÔNG bắt buộc chỉ báo bước.
- TRÁNH: neumorphism, gradient, dark mode, animation marketing.
- Chuyển cảnh — **Figma Prototype: Animation = Smart Animate cho MỌI connection** (KHÔNG Dissolve/Push/Slide/Instant). Layer PHẢI cùng tên giữa 2 frame. Tiến = content layer lệch phải +24px/opacity 0 ở đích, 250ms Ease Out; lùi = ngược hướng. Nếu build code: `prefers-reduced-motion` CSS guard.
- Đích sang FILE KHÁC ghi dạng `→ [N] tên-màn (file khác)`.
- **Khi build bằng code (HTML/CSS): BẮT BUỘC cơ chế thu phóng theo cửa sổ trình duyệt (scale-to-fit)** cho khung 1080×1920px — CSS var `--s` + `transform:scale(var(--s))`, JS tính lại `--s` khi `resize`, giới hạn KHÔNG scale > 1. Công thức đầy đủ: `00-base.md` Mục "Thu phóng theo khung trình duyệt". Thiếu cơ chế này → khung bị cắt/tràn khi cửa sổ nhỏ hơn 1080×1920.

---

### [32] checkin-scan

```
Mục đích: quét mã QR lịch hẹn hoặc nhập mã tay.

- Icon camera/quét lớn + "Quét mã QR lịch hẹn của quý khách"
- Nút phụ "Nhập mã bằng tay" nếu màn điện thoại khó quét
- Nút "Quay lại" về [1b] kiosk-welcome-options (file 01-walk-in-registration)

Mã QR được quét ở đây là mã đã cấp tại [28] web-booking-confirm (file 06-web-booking) — đây là CẦU NỐI web→ki-ốt, bắt đầu lại từ [30] web-booking-list (file 06) khi người dùng mang điện thoại ra quầy.

ĐÍCH (tự động theo kết quả quét/nhập mã):
- Tìm thấy lịch hẹn đang ở trạng thái "Đã xác nhận" → [33] checkin-confirm (cùng file).
- Không tìm thấy mã hẹn hoặc lịch hẹn đã bị hủy → [35] checkin-notfound (cùng file).
```

### [33] checkin-confirm

```
Mục đích: xác nhận thông tin lịch hẹn trước khi check-in.

- Card: họ tên + khung giờ đã hẹn (chữ lớn)
- Nút "Xác nhận, Check-in" Primary — dẫn sang tra lại BHYT
- Nút "Quay lại" (outline), về [32]

ĐÍCH: "Xác nhận, Check-in" → [13] hi-checking (file 03-hi-entitlement) để tra lại quyền lợi BHYT tại thời điểm khám. "Quay lại" → [32] checkin-scan.

**Ghi chú dispatch tại [15] hi-entitlement (file 03)** — khi [13] hi-checking được gọi TỪ FLOW NÀY, sau khi [15] hi-entitlement xử lý xong các nhánh BHYT thông thường (xem file 03), flow này còn có 1 điều kiện RIÊNG đánh giá SONG SONG — độ trễ so với giờ hẹn — quyết định đích cuối của [15]:
- Đến sớm, đúng giờ, hoặc trễ ≤ 20 phút → [6] ticket-printed (file 01-walk-in-registration).
- Trễ > 20 phút (`E-002`, `BR-012`) → [34] checkin-late (cùng file, dưới đây).
```

### [34] checkin-late

```
Mục đích: báo trễ hẹn quá 20 phút — màn Warning #F59E0B.

- Icon đồng hồ + "Đã trễ hơn 20 phút so với giờ hẹn"
- Text trấn an: "Tiền đã đóng vẫn được giữ nguyên, quý khách sẽ nhận số khám vãng lai mới"
- Nút "Tôi đã hiểu, Nhận số mới" Primary

Entry: tới từ [15] hi-entitlement (file 03) khi trễ hẹn > 20 phút — xem "Ghi chú dispatch tại [15]" ở màn [33] phía trên.

ĐÍCH: "Tôi đã hiểu, Nhận số mới" → thẳng [6] ticket-printed (file 01-walk-in-registration) — hủy ưu tiên giờ hẹn, bảo lưu tiền đã đóng, in số thứ tự vãng lai mới ngay (KHÔNG quay lại [5] kiosk-priority để làm lại từ đầu diện ưu tiên).
```

### [35] checkin-notfound

```
Mục đích: báo không tìm thấy mã hẹn — màn Warning #F59E0B.

- Icon cảnh báo + "Không tìm thấy lịch hẹn này"
- 2 nút: "Chuyển sang đăng ký khám vãng lai" (Primary) / "Gọi điều dưỡng hỗ trợ" (outline)

ĐÍCH: "Chuyển sang đăng ký khám vãng lai" → [2] kiosk-identify (file 01). "Gọi điều dưỡng hỗ trợ" → [36] help-requested (file 08-help-and-resume).
```
