# Cách dùng bộ file `figma-prompts/`

File `kiosk-registration-figma-prompts.md` (1 file, ~850 dòng, 54 màn) đã được tách thành 12 file nhỏ để dễ đưa cho nhiều AI/designer khác nhau làm song song, không tốn token copy/paste cả file lớn.

## Khi đưa cho 1 AI/designer khác làm riêng 1 flow

**Chỉ cần đưa đúng 1 file** (vd `03-hi-entitlement.md`) — **KHÔNG cần kèm `00-base.md` hay bất kỳ file nào khác**. Mỗi file trong 11 file flow (`01` đến `11`) đã hoàn toàn tự chứa:

- Màu/font/khung thiết bị đúng cho flow đó (khối "Base rules" rút gọn ở đầu file).
- Quy tắc chuyển cảnh, quy ước liên kết `→ [N]` sang file khác.
- **2 hành vi xuyên-suốt mọi màn ki-ốt** (nút "Gọi điều dưỡng" + overlay idle-warning) — đã nhúng thẳng vào 7 file ki-ốt (`01`,`02`,`03`,`04`,`05`,`07`,`09`), định nghĩa gốc ở `08-help-and-resume.md`.
- Đích đi/đến của MỌI màn trong file, kể cả màn là điểm cuối (cấp cứu, giao phiếu tận tay...) đều ghi rõ lý do.

`00-base.md` giờ là file **tùy chọn, không ai bắt buộc phải đọc** — chỉ tồn tại để tra cứu nhanh (gộp lại bảng khung 4 thiết bị + toàn bộ timing hiệu ứng chuyển ở 1 chỗ cho người muốn xem tổng quan), KHÔNG chứa thông tin nào mà 11 file flow kia thiếu.

## Khi cần tra nhanh tổng quan cả 54 màn (không bắt buộc)

`00-base.md` gộp: bảng khung 4 loại thiết bị, timing hiệu ứng chuyển, bảng tổng hợp 11 file flow, Ghi chú chung (dữ liệu demo nhất quán, màn dùng chung, nguồn tham chiếu khi thiếu thông tin).

## Màn dùng chung giữa nhiều flow (KHÔNG vẽ trùng)

| Màn | Định nghĩa gốc ở file | Flow khác tham chiếu |
|---|---|---|
| `[2]` `[3]` `[4]` kiosk-identify / -manual / -confirm-identity | `01-walk-in-registration.md` | `05-family-registration.md` (quét từng người thân) |
| `[6]` ticket-printed | `01-walk-in-registration.md` | kết quả chung của hi-entitlement/payment khi gọi từ walk-in |
| `[7]`-`[12]` symptom-routing | `02-symptom-routing.md` | `01`, `05`, `06` (gọi như flow con) |
| `[13]`-`[16]`, `[44]`-`[46]` hi-entitlement | `03-hi-entitlement.md` | `01`, `05`, `06`, `07` (gọi như flow con) |
| `[53]` kiosk-handoff-to-desk | `03-hi-entitlement.md` | `08-help-and-resume.md` (tham chiếu lại, không vẽ lại) |
| `[17]`-`[19]`, `[47]` payment | `04-payment.md` | `01`, `05` (gọi như flow con) |
| `[40]` desk-case-queue | `11-desk-exceptions.md` | đích chung của mọi luồng chuyển quầy |

## Thứ tự khuyến nghị nếu dựng Figma/prototype tuần tự

`01 → 02 → 03 → 04 → 05 → 06 → 07 → 08 → 09 → 10 → 11` (đúng số thứ tự file) — nhưng vì mỗi file độc lập, có thể dựng song song theo bất kỳ thứ tự nào.
