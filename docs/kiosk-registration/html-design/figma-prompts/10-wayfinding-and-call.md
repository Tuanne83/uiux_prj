---
type: figma-prompts
feature: kiosk-registration
status: stale
updated: 2026-12-07
links:
  - docs/kiosk-registration/srs/kiosk-registration-userflow.md
  - docs/kiosk-registration/html-design/figma-prompts/00-base.md
---

# kiosk-registration — Figma Prompts: Flow 10 wayfinding-and-call (1 màn)

> File độc lập. Bản đầy đủ "Base rules" ở `00-base.md` cùng folder.

> Mục tiêu nghiệp vụ: Hiển thị số thứ tự và chỉ đường tại khu chờ, gọi số qua loa tối đa 2 lần trước khi chuyển "Qua lượt" (T8).

## Base rules (dán kèm — áp dụng màn này)

Bối cảnh: màn hình TV/màn lớn công cộng ở khu chờ bệnh viện — người dùng CHỈ XEM, không chạm. Light mode duy nhất.

**Khung thiết kế:** TV/màn lớn công cộng, NGANG (landscape) — **1920 × 1080px**. Khác hẳn mọi flow khác (vốn là ki-ốt dọc) — đây là màn duy nhất trong feature dùng landscape cho người bệnh xem (không phải nhân viên).

Màu: Primary `#0284C7` (dùng cho header/dải trạng thái) · Background `#FFFFFF`/`#F8FAFC` · Text `#0F172A`/`#475569` · Border `#E2E8F0`. KHÔNG dùng Success/Warning/Destructive — đây là màn thông tin trung lập, không phải kết quả/lỗi.

Font: Be Vietnam Pro Bold, tabular figures — số thứ tự RẤT lớn (≥150px, đọc được từ xa trong phòng chờ đông người). Noto Sans 500 cho tên phòng/tầng.

Quy tắc bắt buộc:
- KHÔNG chạm được — không có nút, không hover state.
- Icon LUÔN kèm label nếu có dùng icon.
- Chữ/tương phản PHẢI đủ cao để đọc từ xa (tối thiểu khoảng cách đọc tương đương 1 phòng chờ, không phải khoảng cách cầm tay như ki-ốt/mobile).
- TRÁNH: neumorphism, gradient, dark mode, animation marketing, chữ nhỏ.
- Chuyển cảnh — **Figma Prototype: nếu mô phỏng cập nhật số, dùng Smart Animate** giữa các state của bảng số (layer số cùng tên, chỉ đổi nội dung/giá trị) — KHÔNG dùng Dissolve (sẽ chớp tắt cứng). Không áp "tiến/lùi" trượt ngang vì màn này không có điều hướng/chuyển frame.
- **Khi build bằng code (HTML/CSS): BẮT BUỘC cơ chế thu phóng theo cửa sổ trình duyệt (scale-to-fit)** cho khung 1920×1080px — CSS var `--s` + `transform:scale(var(--s))`, JS tính lại `--s` khi `resize`, giới hạn KHÔNG scale > 1. Công thức đầy đủ: `00-base.md` Mục "Thu phóng theo khung trình duyệt". Thiếu cơ chế này → khung bị cắt/tràn khi cửa sổ nhỏ hơn 1920×1080.

---

### [39] lobby-display

```
Màn hình TV/màn lớn công cộng ở khu chờ, không chạm — người dùng chỉ xem, cỡ chữ phải đọc được từ xa (lớn hơn cả ki-ốt thông thường, ước tính ≥150px cho số thứ tự).

- Bảng số thứ tự đang gọi: số + tên phòng/tầng, chữ rất lớn, dễ quét mắt theo hàng
- Không hiện họ tên đầy đủ (`FR-036`)
- Thiết kế rõ ràng, tương phản cao để nhìn từ xa trong phòng chờ đông người

Entry: màn này là đích cuối của nhiều flow khác (vd "Hoàn tất" ở [6] ticket-printed file 01, [23] family-tickets-printed file 05, [43] desk-activated file 11) — người bệnh sau khi lấy số thì ra khu chờ xem màn này.

ĐÍCH (business transition, KHÔNG phải tương tác chạm): loa + màn hình gọi 2 lần (cách nhau 60 giây) nhưng người bệnh vắng mặt → phiếu tự chuyển trạng thái "Qua lượt" (`BR-018`) → người bệnh phải ra [40] desk-case-queue (file 11-desk-exceptions) xin dời lượt. Đây KHÔNG phải màn cụt — "Qua lượt" là 1 badge/trạng thái hiện trên chính bảng số của màn này, cần thiết kế rõ (khác màu với "đang gọi").
```
