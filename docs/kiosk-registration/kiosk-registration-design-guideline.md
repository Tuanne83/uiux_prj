---
type: design-guideline
feature: kiosk-registration
status: draft
updated: 2026-11-27
links:
  - docs/kiosk-registration/srs/kiosk-registration-userflow.md
  - docs/kiosk-registration/kiosk-registration-urd.md
---

# kiosk-registration — Design Guideline

> Áp dụng cho `/wireframe-html` và `/prototype-html` của feature này. Quy ước `primary_device: desktop` trong `kiosk-registration-userflow.md` chỉ là breakpoint viết tài liệu BA — **không phải tỉ lệ vật lý thật**. Khi dựng Figma/HTML thật, dùng đúng 4 khung theo loại màn — xem bảng chi tiết + lý do trong `kiosk-registration-figma-prompts.md` Mục 0:
> - Ki-ốt người bệnh (32-inch **đặt đứng/portrait**): **1080 × 1920px**, bố cục xếp DỌC
> - Màn nhân viên quầy (`desk-exceptions`): 1440 × 900px ngang
> - Màn hình TV khu chờ (`lobby-display`): 1920 × 1080px ngang, chữ cực lớn đọc từ xa
> - `web-booking`: mobile 375px
>
> Chế độ duy nhất: **light mode**. Ki-ốt đặt ở sảnh viện, ánh sáng mạnh — nền tối hoặc gradient sẽ chói và khó đọc với người lớn tuổi (nhóm UG-01).

## 1. Màu sắc

Bộ màu map thẳng với `classDef happy/error/edge` đã dùng trong 12 sơ đồ mermaid của `kiosk-registration-userflow.md` — để tài liệu nghiệp vụ và UI nói cùng một ngôn ngữ màu từ đầu.

| Vai trò | Hex | Dùng ở đâu | Lý do |
|---|---|---|---|
| Primary | `#0284C7` | Header, nút hành động chính (Tiếp tục, Xác nhận) | Xanh dương đậm — đủ tối để chữ trắng lên trên đạt contrast cao; quen mắt người Việt với "y tế/nhà nước/tin cậy" |
| Primary — chữ trên nền Primary | `#FFFFFF` | Chữ trên nút Primary | Contrast đạt chuẩn trên nền `#0284C7` |
| Success | `#16A34A` | Phiếu in thành công, thanh toán OK, xác nhận lịch hẹn | Khớp `classDef happy` trong userflow |
| Warning / Edge | `#F59E0B` | Phiếu tạm (`ticket-provisional`), timeout thanh toán, chờ xác minh BHYT | Khớp `classDef edge` trong userflow |
| Destructive / Emergency | `#DC2626` | Mã lỗi `E-xxx`, `symptom-emergency`, validation sai | Khớp `classDef error`; **chỉ dùng cho tình huống nghiêm trọng thật**, không lạm dụng cho mọi cảnh báo nhẹ |
| Background | `#FFFFFF` | Nền chính mọi màn | Ánh sáng sảnh viện mạnh — nền càng sáng càng dễ đọc |
| Background phụ | `#F8FAFC` | Card, khối phân vùng nội dung | Tạo phân lớp nhẹ không cần shadow đậm |
| Text chính | `#0F172A` | Body text | Gần đen, contrast cao trên nền trắng |
| Text phụ / muted | `#475569` | Ghi chú, helper text | Vẫn đủ contrast, không quá tương phản như text chính |
| Border | `#E2E8F0` | Viền input, chia khối | Nhẹ, không cạnh tranh với nội dung |

**Nguyên tắc dùng:** mỗi màu semantic (Success/Warning/Destructive) chỉ xuất hiện khi ĐÚNG ý nghĩa đó — không trang trí. 1 màn chỉ nên có 1 màu nhấn chính ngoài neutral + đúng 1 semantic color nếu màn đó đang ở trạng thái đó.

## 2. Typography

Pairing **"Vietnamese Friendly"**: tối ưu dấu tiếng Việt tốt hơn các font accessibility gốc tiếng Anh (vd Atkinson Hyperlegible).

| Dùng cho | Font | Cỡ chữ | Ghi chú |
|---|---|---|---|
| Số thứ tự (queue number) | Be Vietnam Pro, weight 700 | 80-120px | Thông tin quan trọng nhất, đọc từ xa — xem URD USC-06a/06b (khoảng cách đọc 1.5m) |
| Heading màn hình | Be Vietnam Pro, weight 600-700 | 32-40px | |
| Body / label | Noto Sans, weight 400-500 | ≥24px | Lớn hơn mức web thường (16px) — ki-ốt đứng, khoảng cách đọc xa hơn desktop |
| Helper / phụ chú | Noto Sans, weight 400 | ≥18px | Không nhỏ hơn — tránh gây khó đọc cho UG-01 |
| Số liệu (ngày, mã, số điện thoại) | Be Vietnam Pro, tabular figures | theo context | Tránh nhảy layout khi số thay đổi |

Google Fonts: `https://fonts.googleapis.com/css2?family=Be+Vietnam+Pro:wght@400;500;600;700&family=Noto+Sans:wght@400;500;700&display=swap`

## 3. Bố cục & phối element (Operate mode — không phải Persuade)

Ki-ốt là nơi người bệnh **hoàn thành một việc**, không phải nơi bị thuyết phục — ưu tiên scanability và nhất quán hơn hiệu ứng thị giác.

- **1 hành động chính / màn** — khớp `ba-conventions.md` Mục 8 (1 state/màn, form không trải rộng hết khung desktop).
- **Nút chạm ≥ 64-80px** — lớn hơn mức tối thiểu 44px của web thường, vì tay người lớn tuổi kém chính xác hơn.
- **Khoảng cách giữa các nút ≥ 24px** — đặc biệt ở màn nhiều lựa chọn cạnh nhau (`symptom-pick`, `kiosk-priority`), tránh chạm nhầm.
- **Icon luôn kèm label chữ + giọng nói đọc to** — không icon-only. Người dùng ít quen công nghệ không đoán được icon trừu tượng (đã quy định trong userflow Mục 1).
- **Không hover-only state** — kiosk là màn chạm, không có con trỏ chuột thật.
- **Form (login web, nhập tay) không trải rộng hết khung** — đặt trong 1 box căn giữa hẹp theo `ba-conventions.md` Mục 8, dù thiết bị chính là desktop 1024.
- **Mỗi trạng thái loại trừ nhau = 1 màn riêng** (vd `verify-email-success` khác `verify-email-expired`) — theo `ba-conventions.md` Mục 8, không nhồi 2 kết quả vào 1 khung.

## 4. Feedback & chuyển động

- Nhấn nút: đổi màu nhẹ trong 150-200ms để xác nhận đã chạm thành công — không cần hiệu ứng cầu kỳ.
- Màn chờ hệ thống (`pay-qr` đếm 3 phút, `hi-checking` đếm 10 giây): hiện đồng hồ đếm ngược + hình tiến trình, tránh màn hình trống im lặng.
- **Không** dùng animation kiểu marketing (parallax, stagger, gradient chuyển động) — gây rối với người lớn tuổi và không phục vụ mục đích tác vụ.

## 5. Tránh

- Neumorphism — tự thân rủi ro accessibility cao (contrast thấp do shadow/embossed), không hợp UG-01.
- Gradient sặc sỡ, màu neon/vibrant — không hợp môi trường y tế, gây rối mắt.
- Dark mode — không cần cho thiết bị công cộng dùng ánh sáng mạnh của sảnh viện.
- Icon không có label chữ đi kèm.
- Dùng màu Destructive (`#DC2626`) cho cảnh báo nhẹ (làm giảm độ nghiêm trọng khi dùng đúng chỗ thật).

## Nguồn

- `/ui-ux-pro-max` — color palette "Medical Clinic/Healthcare App" (đã điều chỉnh độ đậm cho contrast), typography pairing "Vietnamese Friendly".
- `/impeccable` — khung Operate mode (scanability/consistency ưu tiên hơn expression).
- [[docs/kiosk-registration/srs/kiosk-registration-userflow.md|User Flow]] — nguồn `classDef happy/error/edge` và danh sách 54 màn hình.
- [[docs/kiosk-registration/kiosk-registration-urd.md|URD]] — USC-06a/06b (khoảng cách đọc), nhóm người dùng UG-01.
