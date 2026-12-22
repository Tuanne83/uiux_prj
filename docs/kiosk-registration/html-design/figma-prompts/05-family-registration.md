---
type: figma-prompts
feature: kiosk-registration
status: stale
updated: 2026-12-07
links:
  - docs/kiosk-registration/srs/kiosk-registration-userflow.md
  - docs/kiosk-registration/html-design/figma-prompts/00-base.md
---

# kiosk-registration — Figma Prompts: Flow 5 family-registration (4 màn)

> File độc lập. Bản đầy đủ "Base rules" ở `00-base.md` cùng folder.

> Mục tiêu nghiệp vụ: Đăng ký liên tiếp cho cả nhóm gia đình (2-4 người) trong 1 phiên, gộp thanh toán và in phiếu (T2).

## Base rules (dán kèm — áp dụng mọi màn trong file này)

Bối cảnh: ki-ốt đăng ký khám bệnh viện Việt Nam. Người dùng chính lớn tuổi, đồng bào dân tộc thiểu số, đọc tiếng Việt hạn chế, thị lực kém. Operate mode, light mode duy nhất.

**Khung thiết kế:** Ki-ốt cảm ứng 32-inch đặt ĐỨNG (portrait) — **1080 × 1920px**, tỉ lệ 9:16. Xếp khối THEO CHIỀU DỌC.

Màu: Primary `#0284C7` · Success `#16A34A` (CHỈ icon/badge nhỏ ở [23], KHÔNG BAO GIỜ phủ toàn nền màn hình bằng Success — màn [23] vẫn nền trắng) · Warning/Edge `#F59E0B` · Destructive `#DC2626` (chỉ cấp cứu, KHÔNG dùng ở flow này) · Background `#FFFFFF`/`#F8FAFC` · Text `#0F172A`/`#475569` · Border `#E2E8F0`.

Font: Be Vietnam Pro 600-700 (heading, tên+năm sinh rất lớn) · Noto Sans 400-500 (body ≥24px) · Google Fonts.

Quy tắc bắt buộc:
- **Nút "Gọi điều dưỡng hỗ trợ" có mặt ở MỌI màn ki-ốt** (góc màn, không nổi bật bằng nút chính) — chạm bất kỳ lúc nào → màn `[36] help-requested` (file `08-help-and-resume.md`), giữ nguyên dữ liệu phiên.
- **Overlay `[52] kiosk-idle-warning`** (file `08-help-and-resume.md`) tự xuất hiện ĐÈ lên màn đang dở khi dừng quá lâu không thao tác — không cần vẽ ở từng màn, chỉ cần biết hành vi này tồn tại trên mọi màn của flow này (trừ màn tự-chờ-hệ-thống).
- 1 hành động chính/màn. Nút ≥64-80px, khoảng cách ≥24px.
- Icon LUÔN kèm label — KHÔNG emoji, KHÔNG icon-only.
- Mỗi trạng thái loại trừ nhau = màn riêng.
- Chỉ 4 màn, KHÔNG bắt buộc chỉ báo bước (ngưỡng ≥4 màn CHÍNH tuần tự — flow này đúng 4 màn người-thân-xác-nhận→thêm/kết thúc→tổng hợp→in, có thể thêm "Bước X/4" nếu muốn rõ ràng hơn vì số lượng người thân lặp lại [20] nhiều lần).
- **QUAN TRỌNG — dữ liệu demo PHẢI nhất quán trong file này**: số người đã đăng ký hiển thị ở [21] ("Đã đăng ký {N}/4 người") PHẢI khớp đúng số dòng hiển thị ở bảng tổng hợp [22] family-summary ngay sau — không tự chọn số liệu khác nhau giữa 2 màn.
- TRÁNH: neumorphism, gradient, dark mode, animation marketing.
- Chuyển cảnh — **Figma Prototype: Animation = Smart Animate cho MỌI connection** (KHÔNG Dissolve/Push/Slide/Instant). Layer PHẢI cùng tên giữa 2 frame. Tiến = content layer lệch phải +24px/opacity 0 ở đích, 250ms Ease Out; lùi = ngược hướng; màn kết quả [23] dùng lại cách dựng "tiến" (không confetti). Nếu build code: `prefers-reduced-motion` CSS guard.
- Đích sang FILE KHÁC ghi dạng `→ [N] tên-màn (file khác)`.
- **Khi build bằng code (HTML/CSS): BẮT BUỘC cơ chế thu phóng theo cửa sổ trình duyệt (scale-to-fit)** cho khung 1080×1920px — CSS var `--s` + `transform:scale(var(--s))`, JS tính lại `--s` khi `resize`, giới hạn KHÔNG scale > 1. Công thức đầy đủ: `00-base.md` Mục "Thu phóng theo khung trình duyệt". Thiếu cơ chế này → khung bị cắt/tràn khi cửa sổ nhỏ hơn 1080×1920.

---

### [20] family-person-confirm

```
Mục đích: xác nhận từng người thân vừa quét, có tùy chọn đánh dấu vắng mặt.

- Card lớn: tên + năm sinh người thân (chữ rất lớn)
- Checkbox phụ: "Người này đang chờ ngoài xe / vắng mặt" (`BR-017`)
- 2 nút: "Đúng người này" (Primary) / "Quét nhầm, quét lại" (outline)

Màn này lặp lại cho mỗi người thân — bước quét trước nó dùng lại [2] kiosk-identify (file 01-walk-in-registration).

ĐÍCH: "Đúng người này" → LUÔN đi [7] symptom-who (file 02-symptom-routing) để chọn triệu chứng/phòng, BẤT KỂ có tích "vắng mặt" hay không (`BR-017`) — người đăng ký hộ trả lời thay nếu người đó đang vắng mặt, vẫn tra BHYT và xếp phòng/STT đầy đủ ngay như người có mặt. Checkbox "vắng mặt" chỉ để GHI NHÃN hiển thị sau này (ở [22]/[23]), KHÔNG rẽ nhánh bỏ qua tra cứu.
```

### [21] family-add-or-finish

```
Mục đích: hỏi thêm người hay kết thúc.

- Text: "Đã đăng ký {N}/4 người. Thêm người tiếp theo?"
- 2 nút lớn: "Thêm người thân" (Primary, disabled nếu đã đủ 4 — hiện message `E-012`) / "Kết thúc, xem tổng hợp" (outline)

LƯU Ý: giá trị {N} ở màn này PHẢI khớp với số dòng hiển thị ở màn [22] family-summary ngay sau — nếu dùng dữ liệu demo cụ thể (vd "2/4"), bảng tổng hợp màn 22 cũng phải có đúng 2 dòng, không tự chọn số khác.

ĐÍCH: "Thêm người thân" → [2] kiosk-identify (file 01, quét người tiếp theo) → lặp lại [20]. "Kết thúc" → [22] family-summary (cùng file). Màn này luôn đến SAU khi người thân vừa quét đã qua xong [7] symptom-who + hi-entitlement (mọi người, kể cả vắng mặt, đều đã có phòng/quyền lợi xác định trước khi tới đây — `BR-017`).
```

### [22] family-summary

```
Mục đích: tổng hợp danh sách cả nhóm trước khi in.

- Bảng/danh sách mỗi người 1 dòng: tên + số phòng/vị trí (đã xác định đầy đủ cho CẢ người có mặt lẫn vắng mặt, do người đăng ký hộ trả lời thay — `BR-017`) + badge trạng thái "Vắng mặt" (chỉ hiện ở người đang vắng mặt, màu Warning `#F59E0B`; người có mặt không có badge), có nút "Sửa" nhỏ mỗi dòng
- Nút "Xác nhận và In tất cả" Primary, full-width dưới danh sách

ĐÍCH: "Sửa" tại 1 dòng → [20] family-person-confirm (cùng file, cho phép chỉnh lại thông tin/triệu chứng/phòng của đúng người đó). "Xác nhận và In tất cả" → nếu trong nhóm có ít nhất 1 người thuộc diện thu phí đầu buổi: [17] pay-method (file 04-payment) → quay về [23]; nếu TẤT CẢ đều thuộc diện BHYT chi trả: thẳng → [23] family-tickets-printed (cùng file).
```

### [23] family-tickets-printed

```
Mục đích: xác nhận cả nhóm đã in phiếu — màn Success #16A34A (chỉ icon/badge, nền vẫn trắng #FFFFFF — KHÔNG tô phủ nền xanh toàn màn, đây là lỗi đã gặp ở lần sinh trước, phải tránh).

- Icon check lớn + "Đã in {N} phiếu cho cả nhóm"
- Danh sách rút gọn: tên viết tắt mỗi người + số thứ tự + badge "Vắng mặt" (màu Warning `#F59E0B`, giống badge ở [22]) cạnh tên nếu người đó đang vắng mặt
- Nút "Hoàn tất" Primary

{N} ở đây PHẢI khớp TỔNG số người trong nhóm ở bảng [22] (cả có mặt lẫn vắng mặt) — người vắng mặt vẫn được in phiếu đầy đủ như người có mặt (`BR-017`), không trừ ra khỏi N.

ĐÍCH: "Hoàn tất" → [39] lobby-display (file 10-wayfinding-and-call).
```
