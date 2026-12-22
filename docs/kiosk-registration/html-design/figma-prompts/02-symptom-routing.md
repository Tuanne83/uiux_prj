---
type: figma-prompts
feature: kiosk-registration
status: stale
updated: 2026-12-07
links:
  - docs/kiosk-registration/srs/kiosk-registration-userflow.md
  - docs/kiosk-registration/html-design/figma-prompts/00-base.md
---

# kiosk-registration — Figma Prompts: Flow 2 symptom-routing (6 màn)

> File độc lập — đưa riêng file này cho 1 AI/designer khác vẫn đủ hiểu để dựng cả 6 màn. Bản đầy đủ "Base rules" ở `00-base.md` cùng folder.

> Mục tiêu nghiệp vụ: Chọn phòng khám theo triệu chứng, không bắt người bệnh phải tự biết tên khoa chuyên môn (T6). Flow con dùng chung — được gọi từ `walk-in-registration`, `family-registration`, `web-booking`.

## Base rules (dán kèm — áp dụng mọi màn trong file này)

Bối cảnh: ki-ốt đăng ký khám bệnh viện Việt Nam. Người dùng chính lớn tuổi, đồng bào dân tộc thiểu số, đọc tiếng Việt hạn chế, thị lực kém. Operate mode, light mode duy nhất.

**Khung thiết kế:** Ki-ốt cảm ứng 32-inch đặt ĐỨNG (portrait) — **1080 × 1920px**, tỉ lệ 9:16. Xếp khối THEO CHIỀU DỌC, KHÔNG xếp nhiều thẻ thành hàng ngang tràn khung.

Màu: Primary `#0284C7` · Success `#16A34A` (chỉ icon/badge) · Warning/Edge `#F59E0B` · Destructive/Emergency `#DC2626` (chỉ cấp cứu/lỗi nặng — flow này CÓ 1 màn cấp cứu thật, xem [11]) · Background `#FFFFFF`/`#F8FAFC` · Text `#0F172A`/`#475569` · Border `#E2E8F0`.

Font: Be Vietnam Pro 600-700 (heading, 32-40px) · Noto Sans 400-500 (body ≥24px) · Google Fonts.

Quy tắc bắt buộc:
- **Nút "Gọi điều dưỡng hỗ trợ" có mặt ở MỌI màn ki-ốt** (góc màn, không nổi bật bằng nút chính) — chạm bất kỳ lúc nào → màn `[36] help-requested` (file `08-help-and-resume.md`), giữ nguyên dữ liệu phiên.
- **Overlay `[52] kiosk-idle-warning`** (file `08-help-and-resume.md`) tự xuất hiện ĐÈ lên màn đang dở khi dừng quá lâu không thao tác — không cần vẽ ở từng màn, chỉ cần biết hành vi này tồn tại trên mọi màn của flow này (trừ màn tự-chờ-hệ-thống).
- 1 hành động chính/màn. Nút ≥64-80px, khoảng cách ≥24px.
- Icon LUÔN kèm label — KHÔNG emoji, KHÔNG icon-only.
- Mỗi trạng thái loại trừ nhau = màn riêng.
- Flow này có 6 màn nhưng rẽ nhánh nhiều (who → body → pick → followup có điều kiện → emergency có điều kiện → room) — **không coi là 1 chuỗi tuyến tính 4+ bước cố định**, nên KHÔNG bắt buộc chỉ báo bước; nếu muốn thêm cho rõ ràng thì dùng dạng "Bước {X}/4" chỉ tính nhánh happy chính (who→body→pick→room).
- Không hover-only. TRÁNH: neumorphism, gradient, dark mode, animation marketing.
- Chuyển cảnh — **Figma Prototype: Animation = Smart Animate cho MỌI connection** (KHÔNG Dissolve/Push/Slide/Instant). Layer PHẢI cùng tên giữa 2 frame để nội suy đúng. Tiến = content layer lệch phải +24px/opacity 0 ở đích, 250ms Ease Out; lùi = ngược hướng; màn cảnh báo cấp cứu [11] dùng lại cách dựng "tiến" (không giật/nhấp nháy). Nếu build code: thêm `prefers-reduced-motion` CSS guard.
- Đích sang FILE KHÁC ghi dạng `→ [N] tên-màn (file khác)`.
- **Khi build bằng code (HTML/CSS): BẮT BUỘC cơ chế thu phóng theo cửa sổ trình duyệt (scale-to-fit)** cho khung 1080×1920px — CSS var `--s` + `transform:scale(var(--s))`, JS tính lại `--s` khi `resize`, giới hạn KHÔNG scale > 1. Công thức đầy đủ: `00-base.md` Mục "Thu phóng theo khung trình duyệt". Thiếu cơ chế này → khung bị cắt/tràn khi cửa sổ nhỏ hơn 1080×1920.

---

### [7] symptom-who

```
Mục đích: hỏi khám cho ai để nạp đúng bộ triệu chứng.

- Heading: "Khám cho ai?"
- 3 thẻ lớn ngang hàng, icon minh họa: "Người lớn" / "Trẻ em" / "Phụ nữ mang thai"
- Nút "Quay lại" góc trên trái

ĐÍCH: chọn 1 trong 3 thẻ → [8] symptom-body (cùng file). "Quay lại" → về đúng màn gọi flow con này: [5] kiosk-priority nếu từ `walk-in-registration` (file 01); [21] family-add-or-finish nếu từ `family-registration` (file 05); [25] web-patient-pick hoặc [26] web-relative-add nếu từ `web-booking` (file 06).

Màn này là ĐIỂM VÀO của flow con — được gọi từ [5] kiosk-priority (file 01), [21] family-add-or-finish (file 05), hoặc trực tiếp trong web-booking (file 06, layout khác — xem ghi chú web-booking).
```

### [8] symptom-body

```
Mục đích: chạm vùng cơ thể đau thay vì đọc tên khoa.

- Hình minh họa cơ thể người (đơn giản, line-art rõ ràng) chiếm phần lớn màn, các vùng chạm được lớn (đầu, ngực, bụng, tay chân, da...) có viền sáng khi chạm
- Label tên vùng hiện khi chạm, đọc to qua giọng nói
- Nút "Quay lại" về [7]

ĐÍCH: chạm vùng cơ thể đang đau → [9] symptom-pick (cùng file).
```

### [9] symptom-pick

```
Mục đích: chọn triệu chứng chính từ bộ hình ảnh theo vùng đã chọn.

- Lưới thẻ hình ảnh 2 cột (≤4 thẻ hiển thị cùng lúc theo nguyên tắc minimal choices, hợp với khung dọc 1080px), mỗi thẻ icon + label ngắn, đọc to khi chạm
- Nút phụ "Không có mục nào khớp" (outline) → mặc định gợi ý Nội tổng hợp
- Nút "Quay lại" về [8]

ĐÍCH: chọn 1 thẻ triệu chứng — rẽ 3 nhánh tùy loại triệu chứng (KHÔNG phải cùng 1 đích cho mọi lựa chọn):
- Triệu chứng đã rõ, không nguy hiểm → [12] room-suggested.
- Triệu chứng còn mơ hồ, cần hỏi thêm → [10] symptom-followup.
- Triệu chứng thuộc danh mục nguy hiểm → [11] symptom-emergency (chặn cấp số ngay).
"Không có mục nào khớp" → thẳng [12] room-suggested (gợi ý Nội tổng hợp).
```

### [10] symptom-followup

```
Mục đích: hỏi thêm 1 câu Có/Không khi triệu chứng còn mơ hồ.

- Heading: câu hỏi rõ ràng, cỡ chữ lớn
- 2 nút lớn ngang bằng: "Có" / "Không"
- Nút "Quay lại" về [9]

ĐÍCH: "Có" (có dấu hiệu nguy hiểm) → [11] symptom-emergency. "Không" → [12] room-suggested. Màn này chỉ hiện khi triệu chứng chọn ở [9] thuộc nhóm cần hỏi thêm — không phải mọi lượt đều qua màn này.
```

### [11] symptom-emergency

```
Mục đích: dừng luồng khi phát hiện dấu hiệu nguy hiểm — màn CẢNH BÁO, dùng Destructive #DC2626 làm màu chủ đạo cho banner/icon (ngoại lệ duy nhất cho phép dùng nhiều Destructive hơn bình thường vì đây đúng là tình huống khẩn).

- Icon cảnh báo lớn + "Cần cấp cứu ngay"
- Chỉ đường rõ ràng, lớn tới khoa Cấp cứu (icon mũi tên to)
- Text: "Điều dưỡng đang được báo tới hỗ trợ quý khách"
- 1 nút nhỏ phụ (không nổi bật): "Chạm nhầm, không phải trường hợp cấp cứu" quay lại [9]

ĐÍCH: đây là màn ĐIỂM CUỐI của luồng ki-ốt trong tình huống cấp cứu — SAU KHI hiện màn này, KHÔNG có màn tiếp theo trên ki-ốt để người bệnh tự thao tác tiếp (điều dưỡng đã được báo và xử lý trực tiếp, dẫn người bệnh đi, ngoài phạm vi ki-ốt). Nếu cần minh họa trạng thái "đang chờ điều dưỡng tới" kéo dài, có thể tham khảo layout tương tự [36] help-requested (file 08-help-and-resume) nhưng đây KHÔNG phải cùng 1 màn — [11] là cảnh báo cấp cứu tức thời, [36] là chờ hỗ trợ thông thường.
```

### [12] room-suggested

```
Mục đích: hiện phòng khám gợi ý, không hiện tên khoa nhạy cảm.

- Card lớn: số phòng + tầng (chữ rất lớn), KHÔNG hiện tên khoa chuyên môn bằng chữ
- Icon vị trí phòng trên sơ đồ đơn giản
- 2 nút: "Đúng phòng này" (Primary) / "Chọn lại" (outline, về [8])

ĐÍCH: "Đúng phòng này" → [13] hi-checking (file 03-hi-entitlement) — flow con tiếp theo, không kết thúc ở màn này.
```
