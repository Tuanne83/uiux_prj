---
type: figma-prompts
feature: kiosk-registration
status: stale
updated: 2026-12-07
links:
  - docs/kiosk-registration/srs/kiosk-registration-userflow.md
  - docs/kiosk-registration/html-design/figma-prompts/00-base.md
---

# kiosk-registration — Figma Prompts: Flow 4 payment (5 màn)

> File độc lập. Bản đầy đủ "Base rules" ở `00-base.md` cùng folder.

> Mục tiêu nghiệp vụ: Thu phí công khám đầu buổi cho người không được BHYT chi trả hoặc khám dịch vụ (T7). Flow con dùng chung — gọi từ `walk-in-registration`, `family-registration`, `hi-entitlement`.

## Base rules (dán kèm — áp dụng mọi màn trong file này)

Bối cảnh: ki-ốt đăng ký khám bệnh viện Việt Nam. Người dùng chính lớn tuổi, đồng bào dân tộc thiểu số, đọc tiếng Việt hạn chế, thị lực kém. Operate mode, light mode duy nhất.

**Khung thiết kế:** Ki-ốt cảm ứng 32-inch đặt ĐỨNG (portrait) — **1080 × 1920px**, tỉ lệ 9:16. Xếp khối THEO CHIỀU DỌC.

Màu: Primary `#0284C7` · Success `#16A34A` (chỉ icon/badge, KHÔNG dùng trong flow này — không có màn success riêng) · Warning/Edge `#F59E0B` (dùng ở [19], [47]) · Destructive `#DC2626` (chỉ cấp cứu/lỗi nặng, KHÔNG dùng ở đây — lỗi in sau khi thu tiền KHÔNG phải Destructive vì tiền đã an toàn) · Background `#FFFFFF`/`#F8FAFC` · Text `#0F172A`/`#475569` · Border `#E2E8F0`.

Font: Be Vietnam Pro 600-700 (heading, số tiền RẤT lớn) · Noto Sans 400-500 (body ≥24px) · Google Fonts.

Quy tắc bắt buộc:
- **Nút "Gọi điều dưỡng hỗ trợ" có mặt ở MỌI màn ki-ốt** (góc màn, không nổi bật bằng nút chính) — chạm bất kỳ lúc nào → màn `[36] help-requested` (file `08-help-and-resume.md`), giữ nguyên dữ liệu phiên.
- **Overlay `[52] kiosk-idle-warning`** (file `08-help-and-resume.md`) tự xuất hiện ĐÈ lên màn đang dở khi dừng quá lâu không thao tác — không cần vẽ ở từng màn, chỉ cần biết hành vi này tồn tại trên mọi màn của flow này (trừ màn tự-chờ-hệ-thống).
- 1 hành động chính/màn. Nút ≥64-80px, khoảng cách ≥24px.
- Icon LUÔN kèm label — KHÔNG emoji, KHÔNG icon-only.
- Mỗi trạng thái loại trừ nhau = màn riêng ([17] chọn cách trả / [18] đang chờ QR / [19] hết hạn QR / [47] lỗi in sau khi đã thu tiền — 4 trạng thái KHÁC NHAU, không gộp).
- Màn tự chờ hệ thống ([18] pay-qr: đồng hồ đếm ngược thật) chỉ hiệu ứng số đổi/icon loading, không hiệu ứng vào/ra khác.
- TRÁNH: neumorphism, gradient, dark mode, animation marketing.
- Chuyển cảnh — **Figma Prototype: Animation = Smart Animate cho MỌI connection** (KHÔNG Dissolve/Push/Slide/Instant). Layer PHẢI cùng tên giữa 2 frame. Tiến = content layer lệch phải +24px/opacity 0 ở đích, 250ms Ease Out; lùi = ngược hướng; `pay-qr` [18] là màn tự chờ — chỉ đồng hồ đếm ngược đổi số (Smart Animate giữa các state số), KHÔNG áp hiệu ứng tiến/lùi. Nếu build code: `prefers-reduced-motion` CSS guard.
- **QUAN TRỌNG — tránh lỗi nghiệp vụ đã gặp trước đây**: màn [47] print-error-paid (lỗi in SAU KHI đã thu tiền) tuyệt đối KHÔNG dẫn ngược lại [17] pay-method — tiền đã thu xong, quay lại màn chọn cách trả là sai nghiệp vụ.
- Đích sang FILE KHÁC ghi dạng `→ [N] tên-màn (file khác)`.
- **Khi build bằng code (HTML/CSS): BẮT BUỘC cơ chế thu phóng theo cửa sổ trình duyệt (scale-to-fit)** cho khung 1080×1920px — CSS var `--s` + `transform:scale(var(--s))`, JS tính lại `--s` khi `resize`, giới hạn KHÔNG scale > 1. Công thức đầy đủ: `00-base.md` Mục "Thu phóng theo khung trình duyệt". Thiếu cơ chế này → khung bị cắt/tràn khi cửa sổ nhỏ hơn 1080×1920.

---

### [17] pay-method

```
Mục đích: chọn cách đóng phí.

- Card hiện rõ: Tổng tiền (chữ lớn) / Phần BHYT trả / Phần người bệnh trả — bố cục bảng đơn giản 3 dòng
- 2 nút lớn: "Quét mã QR ngân hàng" (Primary) / "Đóng tiền mặt tại quầy" (outline)
- Nút "Quay lại"

ĐÍCH: "Quét mã QR ngân hàng" → [18] pay-qr (cùng file). "Đóng tiền mặt tại quầy" → [53] kiosk-handoff-to-desk (file 03-hi-entitlement, màn dùng chung) — báo lý do "Cần đóng tiền mặt tại quầy thu ngân", in phiếu chuyển quầy kèm mã vạch (mang trạng thái "Chờ thu ngân kích hoạt"); từ đó tự động chuyển tiếp sang [40] desk-case-queue (file 11) — KHÔNG chỉ hiện message tĩnh, phải thực sự chuyển màn. "Quay lại" → [15] hi-entitlement (file 03-hi-entitlement).

Màn này là ĐIỂM VÀO của flow — tới từ [44]/[45] hi-card-not-yet-valid/hi-card-expired (file 03-hi-entitlement).
```

### [18] pay-qr

```
Mục đích: hiện mã QR động, chờ xác nhận tối đa 3 phút.

- Mã QR lớn căn giữa + đồng hồ đếm ngược 3:00 rõ ràng ngay trên/dưới mã
- Text: "Quét mã bằng ứng dụng ngân hàng hoặc ví điện tử"
- Nút phụ nhỏ "Đổi cách thanh toán" quay về [17]

ĐÍCH: thanh toán thành công — tùy flow gọi (giống hi-entitlement): → [6] ticket-printed (file 01-walk-in-registration) hoặc [23] family-tickets-printed (file 05-family-registration). KHÔNG quay lại [17] khi thành công. Mã QR không hiện được do mất mạng → [38] ticket-provisional (file 09-offline-fallback).
```

### [19] pay-timeout

```
Mục đích: báo hết hạn chờ thanh toán — màn Warning #F59E0B.

- Icon đồng hồ hết giờ + "Mã QR đã hết hạn"
- Text trấn an: "Đăng ký của quý khách vẫn còn nguyên, chưa mất gì"
- 2 nút: "Lấy mã QR mới" (Primary, quay về [18] tạo mã mới) / "Chuyển sang đóng tiền mặt tại quầy" (outline, → [53] kiosk-handoff-to-desk file 03-hi-entitlement, màn dùng chung)
```

### [47] print-error-paid

```
Mục đích: báo lỗi in sau khi đã thu tiền — trấn an tiền không mất, màn Warning #F59E0B (không phải Destructive vì tiền đã an toàn). Entry: tới từ [18] pay-qr khi máy in báo lỗi/kẹt giấy SAU KHI ngân hàng đã báo nhận tiền thành công (`E-010`).

- Icon máy in lỗi + "Đã nhận được thanh toán của quý khách"
- Hiện mã giao dịch lớn, dễ đọc/chép lại
- Text: "Mời mang mã này ra quầy để nhận phiếu in lại"
- 1 nút: "Ra quầy nhận phiếu" Primary

ĐÍCH: "Ra quầy nhận phiếu" → [53] kiosk-handoff-to-desk (file 03-hi-entitlement, màn dùng chung) — báo lý do "Máy in lỗi, tiền đã thu không mất", in phiếu chuyển quầy kèm mã vạch + mã giao dịch; từ đó tự động chuyển tiếp sang [40] desk-case-queue (file 11). TUYỆT ĐỐI KHÔNG quay lại [17] pay-method — xem cảnh báo ở "Base rules" phía trên.
```
