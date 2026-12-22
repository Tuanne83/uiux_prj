---
type: figma-prompts
feature: kiosk-registration
status: stale
updated: 2026-12-07
links:
  - docs/kiosk-registration/srs/kiosk-registration-userflow.md
  - docs/kiosk-registration/html-design/figma-prompts/00-base.md
---

# kiosk-registration — Figma Prompts: Flow 8 help-and-resume (3 màn mới + 1 màn dùng chung)

> File độc lập. Bản đầy đủ "Base rules" ở `00-base.md` cùng folder. Màn [53] kiosk-handoff-to-desk đã được định nghĩa đầy đủ ở `03-hi-entitlement.md` — file này KHÔNG vẽ lại, chỉ tham chiếu (1 Figma component dùng chung).

> Mục tiêu nghiệp vụ: Gọi điều dưỡng hỗ trợ khi người bệnh kẹt hoặc ki-ốt lỗi, giữ phiên và quay về đúng bước đang dở (T9).

## Base rules (dán kèm — áp dụng mọi màn trong file này)

Bối cảnh: ki-ốt đăng ký khám bệnh viện Việt Nam. Người dùng chính lớn tuổi, đồng bào dân tộc thiểu số, đọc tiếng Việt hạn chế, thị lực kém. Operate mode, light mode duy nhất.

**Khung thiết kế:** Ki-ốt cảm ứng 32-inch đặt ĐỨNG (portrait) — **1080 × 1920px**, tỉ lệ 9:16. Xếp khối THEO CHIỀU DỌC. ([37] help-staff-mode vẫn hiện TRÊN ki-ốt — cùng khung, chỉ đổi visual để phân biệt chế độ nhân viên.)

Màu: Primary `#0284C7` · Success `#16A34A` (không dùng ở flow này) · Warning/Edge `#F59E0B` (không dùng ở flow này — đây không phải màn lỗi, chỉ là màn hỗ trợ/chờ) · Destructive `#DC2626` (không dùng) · Background `#FFFFFF`/`#F8FAFC` · Text `#0F172A`/`#475569` · Border `#E2E8F0`.

Font: Be Vietnam Pro 600-700 (heading) · Noto Sans 400-500 (body ≥24px) · Google Fonts.

Quy tắc bắt buộc:
- 1 hành động chính/màn (hoặc không nút nào nếu là màn tự chờ). Nút ≥64-80px.
- Icon LUÔN kèm label — KHÔNG emoji, KHÔNG icon-only.
- [52] kiosk-idle-warning là OVERLAY/DIALOG nhẹ đè lên màn đang dở, KHÔNG phải chuyển hẳn màn — giữ ngữ cảnh đang làm gì.
- Chỉ 3 màn mới, KHÔNG bắt buộc chỉ báo bước.
- TRÁNH: neumorphism, gradient, dark mode, animation marketing.
- Chuyển cảnh — **Figma Prototype: Animation = Smart Animate** (KHÔNG Dissolve/Push/Slide/Instant). Layer PHẢI cùng tên giữa 2 state. Dialog/overlay ([52]) = overlay layer opacity 0→đích, hộp thoại layer scale 0.96→1 + opacity 0→1, 200ms Ease Out — KHÔNG phải cách dựng "tiến/lùi trượt ngang" như chuyển màn thường. Nếu build code: `prefers-reduced-motion` CSS guard.
- Đích sang FILE KHÁC ghi dạng `→ [N] tên-màn (file khác)`.
- **Khi build bằng code (HTML/CSS): BẮT BUỘC cơ chế thu phóng theo cửa sổ trình duyệt (scale-to-fit)** cho khung 1080×1920px — CSS var `--s` + `transform:scale(var(--s))`, JS tính lại `--s` khi `resize`, giới hạn KHÔNG scale > 1. Công thức đầy đủ: `00-base.md` Mục "Thu phóng theo khung trình duyệt". Thiếu cơ chế này → khung bị cắt/tràn khi cửa sổ nhỏ hơn 1080×1920.

---

### [52] kiosk-idle-warning

```
Mục đích: hỏi trước khi xóa phiên không thao tác — hiện dạng overlay/dialog nhẹ ĐÈ lên màn đang dở (không chuyển hẳn màn), để giữ ngữ cảnh.

- Text lớn: "Cô/bác có cần thêm thời gian không?"
- 2 nút lớn: "Cần thêm thời gian" (Primary, đóng overlay, giữ nguyên màn đang dở) / "Gọi điều dưỡng" (outline)
- Không có nút "Không cần" — im lặng quá thời hạn sẽ tự xóa phiên (ghi chú transition, không cần vẽ riêng)

ĐÍCH: "Cần thêm thời gian" → đóng overlay, quay về ĐÚNG màn đang thao tác dở trước khi overlay hiện ra (KHÔNG ép về [1a]/[2] kiosk-identify). "Gọi điều dưỡng" → [36] help-requested (cùng file). KHÔNG có phản hồi sau khi overlay hiện (hết thời hạn gia hạn) → xóa sạch dữ liệu tạm của phiên, quay về [1a] kiosk-welcome-consent (file 01-walk-in-registration).

Entry: overlay này tự xuất hiện ĐÈ LÊN BẤT KỲ màn ki-ốt nào ở 8 flow ki-ốt (`01-walk-in-registration.md`, `02-symptom-routing.md`, `03-hi-entitlement.md`, `04-payment.md`, `05-family-registration.md`, `07-appointment-checkin.md`, `09-offline-fallback.md`, và chính file này) khi dừng quá lâu không thao tác ở bất kỳ bước nào — KHÔNG riêng 1 màn cụ thể, KHÔNG riêng flow này. Đây là hành vi xuyên-suốt toàn hệ ki-ốt: `[52]` là component overlay DUY NHẤT, vẽ 1 lần ở đây rồi mọi flow kia tái sử dụng.

Dialog này KHÔNG hiện trên màn tự chờ hệ thống (`hi-checking` [13] file 03, `pay-qr` [18] file 04) — các màn đó được miễn timeout vì hệ thống đang tự xử lý, không phải người dùng đứng im.
```

### [36] help-requested

```
Mục đích: báo điều dưỡng đang tới, giữ nguyên dữ liệu.

- Icon người hỗ trợ + "Điều dưỡng đang tới, mời đứng đây"
- Text trấn an: "Toàn bộ thông tin quý khách đã nhập vẫn được giữ nguyên"
- Không cần nút — màn chờ tự động (nhưng cần mô tả rõ 3 kết cục tiếp theo bên dưới cho đủ bối cảnh, dù không phải nút bấm của người bệnh)

Entry: màn này là đích của [3] kiosk-identify-manual khi không tìm thấy hồ sơ (file 01), [35] checkin-notfound khi chọn "Gọi điều dưỡng hỗ trợ" (file 07), [52] kiosk-idle-warning khi chọn "Gọi điều dưỡng" (cùng file), VÀ từ 1 nút "Gọi điều dưỡng hỗ trợ" có mặt trên MỌI màn của 8 flow ki-ốt (góc màn, không nổi bật bằng nút chính) — chạm bất kỳ lúc nào từ bất kỳ màn ki-ốt nào đều dẫn thẳng về đây, giữ nguyên toàn bộ dữ liệu phiên đang nhập.

ĐÍCH (do điều dưỡng xử lý, không phải người bệnh bấm — nên vẽ dạng "trạng thái tiếp theo" thay vì nút):
- Điều dưỡng hướng dẫn xong tại chỗ (không phải lỗi kỹ thuật, ~90% số ca) → quay lại ĐÚNG bước đang dở của flow đang chạy trước khi bị gián đoạn — đây chính là mục tiêu nghiệp vụ T9 của flow này, KHÔNG ép về [1a]/[2] kiosk-identify.
- Điều dưỡng xác định ki-ốt gặp lỗi kỹ thuật hoặc thẻ không đọc được → [37] help-staff-mode (cùng file, nhập mã PIN).
- Điều dưỡng xác định không có giấy tờ/không tìm thấy hồ sơ (khác bản chất lỗi kỹ thuật, cần quầy xác minh thủ công) → [53] kiosk-handoff-to-desk (file 03-hi-entitlement).
```

### [37] help-staff-mode

```
Mục đích: chế độ kỹ thuật cho điều dưỡng, mở bằng mã PIN — visual khác biệt rõ (vd dải màu viền khác) để phân biệt với màn người bệnh.

- Bàn phím số nhập mã PIN
- Sau khi mở: hiện công cụ chẩn đoán đơn giản (không cần thiết kế sâu, đây là màn vận hành nội bộ) + nút "Chuyển ca về quầy tiếp đón"

Entry: mở từ [36] help-requested khi điều dưỡng xác định lỗi kỹ thuật ki-ốt; PIN entry cũng CÓ THỂ truy cập từ bất kỳ màn ki-ốt nào khác qua 1 affordance ẩn (không phải luồng chính của người bệnh).

ĐÍCH: điều dưỡng gỡ xong lỗi tại ki-ốt (~10% số ca KHÔNG cần chuyển quầy) → quay lại ĐÚNG bước đang dở để người bệnh tiếp tục (giống [36], không ép về đầu). "Chuyển ca về quầy tiếp đón" (không gỡ được) → [53] kiosk-handoff-to-desk (file 03-hi-entitlement, in phiếu chuyển quầy kèm mã vạch) → tự động tiếp [40] desk-case-queue (file 11-desk-exceptions). KHÔNG nhảy thẳng [37]→[40] mà bỏ qua [53].
```

---

## Màn dùng chung (tham chiếu, KHÔNG vẽ lại ở đây)

### [53] kiosk-handoff-to-desk

Định nghĩa đầy đủ ở `03-hi-entitlement.md` (cùng folder `figma-prompts/`). Flow này tái sử dụng đúng 1 Figma component — không tạo bản thứ 2.
