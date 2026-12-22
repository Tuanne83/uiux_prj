---
type: figma-prompts
feature: kiosk-registration
status: stale
updated: 2026-12-07
links:
  - docs/kiosk-registration/srs/kiosk-registration-userflow.md
  - docs/kiosk-registration/html-design/figma-prompts/00-base.md
---

# kiosk-registration — Figma Prompts: Flow 11 desk-exceptions (4 màn)

> File độc lập. Bản đầy đủ "Base rules" ở `00-base.md` cùng folder.

> Mục tiêu nghiệp vụ: Xử lý các ca ngoại lệ mà ki-ốt chuyển về quầy tiếp đón, kiểm trùng hồ sơ và kích hoạt phiếu (T10). Đây là công cụ nội bộ cho nhân viên — có thể dùng mật độ thông tin cao hơn (density cao, bảng dữ liệu), KHÔNG cần tuân nghiêm ngặt "cỡ chữ lớn cho người già" như màn ki-ốt.

## Base rules (dán kèm — áp dụng mọi màn trong file này)

Bối cảnh: công cụ nội bộ cho nhân viên quầy tiếp đón bệnh viện, dùng trên máy desktop thông thường tại quầy — KHÔNG phải màn người bệnh. Light mode duy nhất.

**Khung thiết kế:** Màn hình desktop nhân viên, NGANG (landscape) — **1440 × 900px**. KHÁC hẳn các flow ki-ốt (dọc) và flow web (mobile) — đây là 1 trong 2 flow dùng landscape (cạnh `wayfinding-and-call`).

Màu: Primary `#0284C7` · Success `#16A34A` (chỉ icon/badge ở [43], KHÔNG phủ nền toàn màn) · Warning/Edge `#F59E0B` (dùng cho badge loại ca trong bảng [40]) · Destructive `#DC2626` (dùng hạn chế, chỉ nếu có ca lỗi nghiêm trọng cần nổi bật trong bảng) · Background `#FFFFFF`/`#F8FAFC` · Text `#0F172A`/`#475569` · Border `#E2E8F0`.

Font: Be Vietnam Pro 600-700 (heading) · Noto Sans 400-500 (body) — cỡ chữ THƯỜNG (14-16px là được, KHÔNG cần ≥24px như màn ki-ốt, vì nhân viên đã quen dùng máy tính).

Quy tắc bắt buộc:
- Mật độ thông tin CAO hơn màn ki-ốt — dùng bảng dữ liệu (`<table>` thật), nhiều cột, density cao được phép.
- Icon kèm label khi dùng để biểu thị trạng thái/loại ca (badge màu).
- Mỗi trạng thái loại trừ nhau = màn riêng — [42] desk-duplicate-check có 2 nhánh (có trùng / không trùng), vẽ 2 biến thể.
- Hỗ trợ điều hướng bàn phím (focus state rõ, tab order hợp lý) — nhân viên dùng bàn phím/mouse thường xuyên hơn chạm.
- TRÁNH: neumorphism, gradient, dark mode, animation marketing.
- Chuyển cảnh — **Figma Prototype: Animation = Smart Animate** (KHÔNG Dissolve/Push/Slide/Instant). Layer PHẢI cùng tên giữa 2 frame. Tiến/lùi vẫn theo cách dựng chung (content layer lệch phải/trái +24px/opacity 0 ở đích) nhưng có thể giảm duration xuống ~150-180ms (ngắn hơn chuẩn 250ms) vì đây là công cụ tác vụ lặp nhiều lần/ngày — ưu tiên phản hồi NHANH hơn trình diễn.
- Đích sang FILE KHÁC ghi dạng `→ [N] tên-màn (file khác)`.
- **Khi build bằng code (HTML/CSS): BẮT BUỘC cơ chế thu phóng theo cửa sổ trình duyệt (scale-to-fit)** cho khung 1440×900px — CSS var `--s` + `transform:scale(var(--s))`, JS tính lại `--s` khi `resize`, giới hạn KHÔNG scale > 1. Công thức đầy đủ: `00-base.md` Mục "Thu phóng theo khung trình duyệt". Thiếu cơ chế này → khung bị cắt/tràn khi cửa sổ nhỏ hơn 1440×900.

---

### [40] desk-case-queue

```
Mục đích: danh sách hàng đợi ca chuyển về quầy.

- Bảng: mã ca / loại ca (badge màu theo 6 loại: thẻ lỗi, phiếu chuyển giấy, tiền mặt, phiếu tạm, dời lượt, không giấy tờ) / thời gian chuyển / trạng thái
- Click 1 dòng mở [41]

Màn này là ĐÍCH chung của mọi luồng chuyển quầy: [53] kiosk-handoff-to-desk (file 03), [17]/[47] (file 04-payment), [37] help-staff-mode (file 08).
```

### [41] desk-case-detail

```
Mục đích: 1 vùng xử lý thống nhất cho 6 loại ca (thẻ lỗi, phiếu chuyển giấy, tiền mặt, phiếu tạm, dời lượt, không giấy tờ).

- Panel trái: dữ liệu ki-ốt đã đọc được (nếu có) + lý do chuyển quầy
- Panel phải: form xử lý tương ứng loại ca (hiện động theo loại — vd nhập mã phiếu chuyển giấy, hoặc nút xác nhận thu tiền mặt)
- Nút "Kiểm trùng & Kích hoạt" Primary cuối panel
- Nút "Quay lại danh sách" (outline)

ĐÍCH: "Kiểm trùng & Kích hoạt" → [42] desk-duplicate-check (cùng file). "Quay lại danh sách" → [40] desk-case-queue.
```

### [42] desk-duplicate-check

```
Mục đích: kiểm tra 1:1 hồ sơ trùng (bắt buộc mọi loại ca).

Vẽ 2 biến thể (loại trừ nhau):
- Biến thể "có trùng": hiện 2 hồ sơ cạnh nhau để so sánh, nút "Gộp" hoặc "Chọn hồ sơ đúng"
- Biến thể "không trùng": message xác nhận ngắn + nút "Xác nhận kích hoạt phiếu"

ĐÍCH: cả 2 biến thể → [43] desk-activated (cùng file) sau khi nhân viên xác nhận.
```

### [43] desk-activated

```
Mục đích: xác nhận phiếu đã kích hoạt — màn Success #16A34A (chỉ icon, nền trắng).

- Icon check + "Phiếu đã được kích hoạt"
- Chỉ dẫn bước tiếp theo cho người bệnh (text ngắn để nhân viên đọc lại cho họ)
- Nút "Xử lý ca tiếp theo" (Primary) + ghi chú "Giao phiếu cho người bệnh, mời ra khu chờ" (hành động ngoài hệ thống, không phải nút bấm)

ĐÍCH: nhân viên giao phiếu đã kích hoạt cho người bệnh → người bệnh quay lại khu chờ, xem [39] lobby-display (file 10-wayfinding-and-call) — hội tụ T10 về T8. "Xử lý ca tiếp theo" (của nhân viên) → quay về [40] desk-case-queue (cùng file).
```
