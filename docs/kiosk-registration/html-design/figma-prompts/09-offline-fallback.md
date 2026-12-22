---
type: figma-prompts
feature: kiosk-registration
status: stale
updated: 2026-12-07
links:
  - docs/kiosk-registration/srs/kiosk-registration-userflow.md
  - docs/kiosk-registration/html-design/figma-prompts/00-base.md
---

# kiosk-registration — Figma Prompts: Flow 9 offline-fallback (1 màn, 2 biến thể)

> File độc lập. Bản đầy đủ "Base rules" ở `00-base.md` cùng folder.

> Mục tiêu nghiệp vụ: Cấp phiếu tạm hoặc mã tra cứu dự phòng khi mất mạng, mất điện hoặc máy in lỗi giữa phiên đăng ký (TS-07).

## Base rules (dán kèm — áp dụng màn này)

Bối cảnh: ki-ốt đăng ký khám bệnh viện Việt Nam. Người dùng chính lớn tuổi, đồng bào dân tộc thiểu số, đọc tiếng Việt hạn chế, thị lực kém. Operate mode, light mode duy nhất.

**Khung thiết kế:** Ki-ốt cảm ứng 32-inch đặt ĐỨNG (portrait) — **1080 × 1920px**, tỉ lệ 9:16. Xếp khối THEO CHIỀU DỌC.

Màu: Primary `#0284C7` · Success `#16A34A` (không dùng) · Warning/Edge `#F59E0B` (màu CHỦ ĐẠO của màn này) · Destructive `#DC2626` (KHÔNG dùng — đây không phải lỗi của người dùng, không nên gây hoảng) · Background `#FFFFFF`/`#F8FAFC` · Text `#0F172A`/`#475569` · Border `#E2E8F0`.

Font: Be Vietnam Pro 600-700 (heading, mã tra cứu RẤT lớn) · Noto Sans 400-500 (body ≥24px) · Google Fonts.

Quy tắc bắt buộc:
- **Nút "Gọi điều dưỡng hỗ trợ" có mặt ở MỌI màn ki-ốt** (góc màn, không nổi bật bằng nút chính) — chạm bất kỳ lúc nào → màn `[36] help-requested` (file `08-help-and-resume.md`), giữ nguyên dữ liệu phiên.
- **Overlay `[52] kiosk-idle-warning`** (file `08-help-and-resume.md`) tự xuất hiện ĐÈ lên màn đang dở khi dừng quá lâu không thao tác — không cần vẽ ở từng màn, chỉ cần biết hành vi này tồn tại trên mọi màn của flow này (trừ màn tự-chờ-hệ-thống).
- 1 màn, 2 biến thể loại trừ nhau (in được / không in được) — vẽ 2 bản riêng, không nhồi chung.
- Icon LUÔN kèm label — KHÔNG emoji, KHÔNG icon-only.
- Chỉ 1 màn, không áp dụng chỉ báo bước.
- TRÁNH: neumorphism, gradient, dark mode, animation marketing.
- Chuyển cảnh — **Figma Prototype: Animation = Smart Animate** (KHÔNG Dissolve/Push/Slide/Instant). Layer PHẢI cùng tên giữa 2 frame. Màn Warning dùng cách dựng "tiến" tiêu chuẩn (content layer lệch phải +24px/opacity 0 ở đích, 250ms Ease Out) khi tới từ màn trước. Nếu build code: `prefers-reduced-motion` CSS guard.
- **Khi build bằng code (HTML/CSS): BẮT BUỘC cơ chế thu phóng theo cửa sổ trình duyệt (scale-to-fit)** cho khung 1080×1920px — CSS var `--s` + `transform:scale(var(--s))`, JS tính lại `--s` khi `resize`, giới hạn KHÔNG scale > 1. Công thức đầy đủ: `00-base.md` Mục "Thu phóng theo khung trình duyệt". Thiếu cơ chế này → khung bị cắt/tràn khi cửa sổ nhỏ hơn 1080×1920.

---

### [38] ticket-provisional

```
Mục đích: trấn an + cấp phương án dự phòng — màn Warning #F59E0B, KHÔNG dùng Destructive (đây không phải lỗi người dùng).

- Icon kết nối lỗi/máy in lỗi + "Hệ thống đang gặp sự cố tạm thời — không phải lỗi của quý khách"
- Biến thể A (in được): minh họa phiếu tạm có mã tra cứu lớn
- Biến thể B (không in được): hiện mã tra cứu cỡ RẤT lớn ngay trên màn hình để người dùng đọc/chụp lại
- Text: "Mời mang phiếu/mã này tới quầy tiếp đón"

Entry — 3 điểm vào đã xác nhận trong tài liệu nghiệp vụ (KHÔNG phải "bất kỳ chỗ nào" mơ hồ, dù về nguyên lý có thể xảy ra ở nhiều bước):
- [13] hi-checking (file 03-hi-entitlement): mất mạng Internet/mất điện lưới giữa lúc tra cứu BHYT (`E-009`/`E-011`).
- [18] pay-qr (file 04-payment): mã QR không hiện được do mất mạng.
- [15] hi-entitlement (file 03-hi-entitlement): lệnh in thất bại ở nhánh KHÔNG thu phí (walk-in).

ĐÍCH: sau khi hiện phiếu tạm/mã tra cứu, người bệnh cầm sang quầy → tự động đồng bộ về [40] desk-case-queue (file 11-desk-exceptions) ngay khi có mạng trở lại (`FR-030`, `FR-031`) — KHÔNG đi qua [53] kiosk-handoff-to-desk (file 03) vì đây là luồng offline riêng, không phải luồng chuyển quầy thông thường.
```
