---
type: figma-prompts
feature: kiosk-registration
status: stale
updated: 2026-12-07
links:
  - docs/kiosk-registration/srs/kiosk-registration-userflow.md
  - docs/kiosk-registration/html-design/figma-prompts/00-base.md
---

# kiosk-registration — Figma Prompts: Flow 3 hi-entitlement (9 màn)

> File độc lập. Bản đầy đủ "Base rules" ở `00-base.md` cùng folder.

> Mục tiêu nghiệp vụ: Tra cứu quyền lợi BHYT và phiếu chuyển tuyến, xác định có phải đóng phí đầu buổi không (T5). Flow con dùng chung — gọi từ `walk-in-registration`, `family-registration`, `web-booking`, `appointment-checkin`.

## Base rules (dán kèm — áp dụng mọi màn trong file này)

Bối cảnh: ki-ốt đăng ký khám bệnh viện Việt Nam. Người dùng chính lớn tuổi, đồng bào dân tộc thiểu số, đọc tiếng Việt hạn chế, thị lực kém. Operate mode, light mode duy nhất.

**Khung thiết kế:** Ki-ốt cảm ứng 32-inch đặt ĐỨNG (portrait) — **1080 × 1920px**, tỉ lệ 9:16. Xếp khối THEO CHIỀU DỌC.

Màu: Primary `#0284C7` · Success `#16A34A` (CHỈ icon/badge nhỏ, KHÔNG phủ nền toàn màn) · Warning/Edge `#F59E0B` (dùng nhiều ở flow này — hầu hết màn [16],[44],[45],[46],[53] là Warning) · Destructive `#DC2626` (chỉ cấp cứu/lỗi nặng, KHÔNG dùng trong flow này) · Background `#FFFFFF`/`#F8FAFC` · Text `#0F172A`/`#475569` · Border `#E2E8F0`.

Font: Be Vietnam Pro 600-700 (heading) · Noto Sans 400-500 (body ≥24px) · Google Fonts.

Quy tắc bắt buộc:
- **Nút "Gọi điều dưỡng hỗ trợ" có mặt ở MỌI màn ki-ốt** (góc màn, không nổi bật bằng nút chính) — chạm bất kỳ lúc nào → màn `[36] help-requested` (file `08-help-and-resume.md`), giữ nguyên dữ liệu phiên.
- **Overlay `[52] kiosk-idle-warning`** (file `08-help-and-resume.md`) tự xuất hiện ĐÈ lên màn đang dở khi dừng quá lâu không thao tác — không cần vẽ ở từng màn, chỉ cần biết hành vi này tồn tại trên mọi màn của flow này (trừ màn tự-chờ-hệ-thống).
- 1 hành động chính/màn. Nút ≥64-80px, khoảng cách ≥24px.
- Icon LUÔN kèm label — KHÔNG emoji, KHÔNG icon-only.
- Mỗi trạng thái loại trừ nhau = màn riêng. Flow này gồm nhiều nhánh WARNING độc lập ([16],[44],[45],[46]) — KHÔNG gộp chung 1 khung.
- Flow con, không tính chỉ báo bước riêng (phần của chuỗi lớn hơn do flow gọi quyết định).
- Màn tự chờ hệ thống (`hi-checking` [13]) chỉ icon loading xoay, không hiệu ứng vào/ra khác.
- TRÁNH: neumorphism, gradient, dark mode, animation marketing.
- Chuyển cảnh — **Figma Prototype: Animation = Smart Animate cho MỌI connection** (KHÔNG Dissolve/Push/Slide/Instant). Layer PHẢI cùng tên giữa 2 frame. Tiến = content layer lệch phải +24px/opacity 0 ở đích, 250ms Ease Out; lùi = ngược hướng; màn Warning dùng lại cách dựng "tiến" (không hiệu ứng riêng); `hi-checking` [13] là màn tự chờ — chỉ icon loading xoay liên tục (Smart Animate lặp nhiều state), KHÔNG áp hiệu ứng tiến/lùi. Nếu build code: `prefers-reduced-motion` CSS guard.
- Đích sang FILE KHÁC ghi dạng `→ [N] tên-màn (file khác)`.
- **Khi build bằng code (HTML/CSS): BẮT BUỘC cơ chế thu phóng theo cửa sổ trình duyệt (scale-to-fit)** cho khung 1080×1920px — CSS var `--s` + `transform:scale(var(--s))`, JS tính lại `--s` khi `resize`, giới hạn KHÔNG scale > 1. Công thức đầy đủ: `00-base.md` Mục "Thu phóng theo khung trình duyệt". Thiếu cơ chế này → khung bị cắt/tràn khi cửa sổ nhỏ hơn 1080×1920.

---

### [13] hi-checking

```
Mục đích: báo đang tra cứu, giữ người dùng yên tâm trong lúc chờ (tối đa 10 giây).

- Icon tiến trình xoay nhẹ (loading spinner đơn giản, không phức tạp) + "Đang tra cứu quyền lợi bảo hiểm y tế..."
- Text phụ: "Vui lòng chờ trong giây lát"
- KHÔNG có nút nào trên màn này (đang xử lý tự động)

Màn này là ĐIỂM VÀO của flow — tới từ [12] room-suggested (file 02), [27] web-slot-pick (file 06), hoặc [33] checkin-confirm (file 07).

ĐÍCH (tự động, KHÔNG phải nút bấm — rẽ theo kết quả tra cứu, màn này là 1 dispatcher thật, không có đích cố định):
- Quá 10 giây không phản hồi hoặc lỗi mạng (`E-009`) → [16] hi-gateway-timeout.
- Mất mạng/mất điện lưới giữa lúc tra cứu → [38] ticket-provisional (file 09-offline-fallback).
- Thẻ chưa tới ngày hiệu lực (`E-005`) → [44] hi-card-not-yet-valid.
- Thẻ hết hạn/tạm dừng (`E-006`) → [45] hi-card-expired.
- Thông tin nhân thân không khớp (`E-007`) → [46] hi-identity-mismatch.
- Thẻ còn hạn, đúng nơi ĐK ban đầu, HOẶC khác nơi ĐK nhưng có phiếu chuyển tuyến điện tử hợp lệ (≤10 ngày làm việc) → [15] hi-entitlement.
- Khác nơi ĐK ban đầu và không tra được phiếu chuyển điện tử (`E-008`) → [14] hi-referral-ask.
```

### [14] hi-referral-ask

```
Mục đích: hỏi có phiếu chuyển tuyến bản giấy không.

- Text: "Chưa tra được phiếu chuyển tuyến điện tử. Quý khách có mang theo phiếu chuyển bản giấy không?"
- 2 nút lớn: "Có, tôi có bản giấy" / "Không có bản giấy"

ĐÍCH: "Không có bản giấy" → [15] hi-entitlement (hưởng diện Thông cấp cơ bản, cùng file). "Có, tôi có bản giấy" → [53] kiosk-handoff-to-desk (màn dưới, cùng file — in phiếu ưu tiên `CT-xxx` để nhân viên đối chiếu bản gốc).
```

### [15] hi-entitlement

```
Mục đích: kết quả quyền lợi bằng lời thường — màn kết quả, dùng Success nếu đủ điều kiện BHYT.

- Icon + badge Success #16A34A: "Quý khách được BHYT chi trả — không mất phí đầu buổi" (hoặc text tương ứng diện C1/C3)
- Text giải thích ngắn bằng ngôn ngữ thường, không thuật ngữ bảo hiểm
- Nút "Tôi đã hiểu" / "Tiếp tục" Primary

Màn này không có 1 đích cố định, tùy flow gọi:
"Tôi đã hiểu" → [6] ticket-printed (file 01, nếu từ walk-in-registration) / [21] family-add-or-finish (file 05, nếu từ family-registration) / [27] web-slot-pick (file 06, nếu từ web-booking) / dispatch riêng theo giờ hẹn nếu từ appointment-checkin (xem file 07, mục "Ghi chú dispatch tại [15]"). Vẽ 3-4 nút riêng cho demo đủ các nhánh nếu cần minh họa.

ĐÍCH phụ: nếu đang ở nhánh KHÔNG thu phí (walk-in) và lệnh in thất bại → tự động [38] ticket-provisional (file 09-offline-fallback) thay vì [6].
```

### [16] hi-gateway-timeout

```
Mục đích: báo cổng giám định không phản hồi sau 10s — màn Warning, dùng #F59E0B.

- Icon đồng hồ/warning + "Hệ thống bảo hiểm phản hồi chậm"
- Text trấn an: "Quý khách vẫn được cấp số bình thường, sẽ xác minh lại quyền lợi tại quầy"
- Nút "Tôi đã hiểu" Primary

Giống màn [15] — cấp số bình thường kèm cờ xác minh (KHÔNG phải phiếu tạm). ĐÍCH giống [15]: → [6] ticket-printed (file 01) / [21] family-add-or-finish (file 05) / [27] web-slot-pick (file 06) tùy flow gọi.
```

### [44] hi-card-not-yet-valid

```
Mục đích: báo thẻ BHYT chưa tới ngày hiệu lực — màn Warning #F59E0B.

- Icon lịch + "Thẻ BHYT chưa có hiệu lực"
- Hiện rõ ngày bắt đầu hiệu lực (chữ lớn)
- 2 nút: "Khám theo diện dịch vụ" (Primary) / "Ra quầy để được tư vấn" (outline)

ĐÍCH: "Khám theo diện dịch vụ" → [17] pay-method (file 04-payment). "Ra quầy để được tư vấn" → [53] kiosk-handoff-to-desk (màn dưới, cùng file này).
```

### [45] hi-card-expired

```
Mục đích: báo thẻ BHYT hết hạn/tạm dừng — màn Warning #F59E0B.

- Icon cảnh báo + "Thẻ BHYT đã hết hiệu lực"
- 2 nút: "Khám dịch vụ (Xác minh thẻ sau)" (Primary) / "Ra quầy tiếp đón" (outline)

ĐÍCH: "Khám dịch vụ..." → [17] pay-method (file 04-payment). "Ra quầy tiếp đón" → [53] kiosk-handoff-to-desk (màn dưới, cùng file này).
```

### [46] hi-identity-mismatch

```
Mục đích: báo thông tin nhân thân không khớp — màn Warning #F59E0B, nghiêm hơn (gần Destructive nhưng không phải cấp cứu).

- Icon cảnh báo + "Thông tin trên thẻ chưa khớp giấy tờ tùy thân"
- 1 nút duy nhất: "Đã hiểu, ra quầy tiếp đón" (Primary) — không cho chọn tiếp vì cần nhân viên xác minh (`BR-007`)

ĐÍCH: → [53] kiosk-handoff-to-desk (màn dưới, cùng file này).
```

### [53] kiosk-handoff-to-desk (màn dùng chung — hi-entitlement + payment + help-and-resume)

```
Mục đích: báo ngắn gọn lý do chuyển quầy (ngôn ngữ nghiệp vụ, KHÔNG mã lỗi kỹ thuật), in phiếu chuyển quầy kèm mã vạch, chỉ đường.

- Icon chuyển hướng + lý do bằng 1 câu đơn giản (vd "Cần nhân viên xác minh thêm thông tin", hoặc "Cần đóng tiền mặt tại quầy thu ngân", hoặc "Máy in lỗi, tiền đã thu không mất")
- Minh họa phiếu chuyển quầy có mã vạch lớn
- Chỉ đường đơn giản tới quầy tiếp đón
- Nút "Tôi đã hiểu"

Entry: màn này được gọi từ NHIỀU nơi — [14] hi-referral-ask (có bản giấy), [44]/[45]/[46] (các nhánh Warning trong file này), [17]/[19]/[47] (file 04-payment — đóng tiền mặt tại quầy, chuyển từ timeout, lỗi in sau khi đã thu tiền), và [37] help-staff-mode / [36] help-requested (file 08-help-and-resume, khi điều dưỡng không gỡ được lỗi hoặc xác định thiếu giấy tờ).

ĐÍCH: "Tôi đã hiểu" → luôn là [40] desk-case-queue (file 11-desk-exceptions) — đây là đích cố định (khác [15]/[16]), vì mọi ca chuyển quầy đều vào chung 1 hàng đợi.

Màn này được file 04-payment và 08-help-and-resume tham chiếu lại (không vẽ lại), vì cùng 1 Figma component.
```
