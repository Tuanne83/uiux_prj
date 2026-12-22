---
type: figma-prompts
feature: kiosk-registration
status: draft
updated: 2026-12-08
links:
  - docs/kiosk-registration/srs/kiosk-registration-userflow.md
  - docs/kiosk-registration/kiosk-registration-design-guideline.md
---

# kiosk-registration — Figma Prompts: Base (dùng chung cho mọi flow)

> Bản ĐẦY ĐỦ của "Base rules" dán trước mọi prompt màn. Mỗi file `figma-prompts/NN-{flow-slug}.md` đã có 1 bản RÚT GỌN của chính file này ngay ở đầu (đủ để sinh được 1 flow mà không cần mở file này) — chỉ mở file này khi cần tra chi tiết timing/lý do thiết kế, hoặc khi cần sinh prompt cho TOÀN BỘ feature cùng lúc. Nguồn nội dung: `kiosk-registration-userflow.md` Mục 2 + 3.5, `kiosk-registration-design-guideline.md`.

```
Bối cảnh: ki-ốt/web đăng ký khám bệnh viện đa khoa tuyến huyện vùng núi phía Bắc Việt Nam. Người dùng chính lớn tuổi, đồng bào dân tộc thiểu số, đọc tiếng Việt hạn chế, thị lực kém, sợ chạm màn hình vì sợ làm hỏng máy. Operate mode — ưu tiên rõ ràng, dễ quét mắt hơn trang trí.

THIẾT BỊ — PHÂN BIỆT RÕ 4 LOẠI KHUNG (quy ước "desktop 1024" trong tài liệu BA chỉ là breakpoint viết tài liệu, KHÔNG phải tỉ lệ vật lý thật — dùng đúng khung dưới đây khi dựng Figma/prototype):

| Loại màn | Thiết bị thật | Khung thiết kế | Áp dụng cho |
|---|---|---|---|
| Ki-ốt người bệnh | Màn cảm ứng 32-inch **đặt đứng (portrait)** | **1080 × 1920px** (dọc, tỉ lệ 9:16) | Toàn bộ màn walk-in/symptom/hi-entitlement/payment/family/appointment-checkin/help-and-resume/offline-fallback — tức mọi màn người bệnh trực tiếp thao tác trên ki-ốt |
| Màn nhân viên quầy | Màn hình desktop thường, **ngang (landscape)** | 1440 × 900px (ngang) | Flow `desk-exceptions` (các màn [40]-[43]) |
| Màn hình TV khu chờ | TV/màn lớn công cộng, **ngang (landscape)**, chỉ xem không chạm | 1920 × 1080px (ngang) | `lobby-display` [39] |
| Web đặt lịch | Điện thoại cá nhân — mô phỏng **iPhone 12 Pro** | **390 × 844px** (mobile, dọc, CSS point — tỉ lệ pixel thật 3x = 1170×2532) | Flow `web-booking` |

Vì khung ki-ốt là DỌC (1080×1920), bố cục mọi màn ki-ốt phải xếp các khối THEO CHIỀU DỌC (header trên cùng → nội dung chính giữa → nút hành động/banner cấp cứu gần đáy), KHÔNG xếp 3 nút/thẻ thành hàng ngang tràn khung như khi nghĩ theo landscape — ưu tiên xếp dọc (stack) hoặc lưới 1-2 cột, chữ/nút vẫn giữ cỡ lớn đã quy định ở trên.
CHẾ ĐỘ: light mode duy nhất.

MÀU SẮC
- Primary: #0284C7 — header, nút hành động chính; chữ trắng #FFFFFF trên nền này
- Success: #16A34A — CHỈ dùng cho icon tròn/badge nhỏ trên nền trắng (vd icon check trong vòng tròn `#DCFCE7`), KHÔNG BAO GIỜ tô phủ toàn bộ nền màn hình bằng Success — mọi màn kết quả thành công vẫn giữ nền trắng `#FFFFFF` như các màn khác
- Warning/Edge: #F59E0B — phiếu tạm, timeout, chờ xác minh
- Destructive/Emergency: #DC2626 — CHỈ cho lỗi nghiêm trọng/cấp cứu, không lạm dụng
- Background: #FFFFFF, khối phụ #F8FAFC
- Text chính #0F172A, text phụ #475569, border #E2E8F0

TYPOGRAPHY
- Heading: Be Vietnam Pro 600-700, 32-40px
- Body/label: Noto Sans 400-500, ≥24px (ki-ốt) / ≥16px (web mobile)
- Helper: Noto Sans 400, ≥18px (ki-ốt) / ≥14px (web)
- Số thứ tự/số liệu quan trọng: Be Vietnam Pro Bold, tabular figures, rất lớn khi là thông tin chính

NGUYÊN TẮC CHUNG
- 1 hành động chính / màn. Nút ki-ốt ≥64-80px cao, khoảng cách giữa nút ≥24px. Nút web ≥44px.
- Icon LUÔN kèm label chữ — không icon-only. Icon có giọng nói đọc to (ghi chú trong prompt khi có).
- Form không trải rộng hết khung desktop — đặt trong 1 box căn giữa hẹp (~380-460px) nếu màn đó là form/login.
- Mỗi trạng thái loại trừ nhau (thành công/lỗi/hết hạn...) = vẽ THÀNH MÀN RIÊNG, không nhồi 2 kết quả vào 1 khung.
- **Chỉ báo bước (memory-lapse slip)**: flow nào có ≥4 màn CHÍNH đi tuần tự theo đường happy-path trong CÙNG 1 file (không tính màn lỗi/cảnh báo/màn tự chờ hệ thống) PHẢI hiển thị chỉ báo đang ở bước mấy/tổng mấy bước — dạng chấm tròn nhỏ (dot stepper) hoặc text "Bước X/Y" đặt gần header, để người lớn tuổi không bị lạc mất vị trí giữa chuỗi thao tác dài. KHÔNG áp dụng cho: màn chờ tự động (`hi-checking`, `pay-qr`), màn kết quả cuối (`ticket-printed`...), màn cảnh báo/lỗi (không tính là bước chính), và flow chỉ có 1-3 màn.
- Không hover-only state.
- TRÁNH: neumorphism, gradient sặc sỡ, màu neon, dark mode, animation marketing, icon không label.

HIỆU ỨNG CHUYỂN ĐỘNG — bắt buộc đúng bảng này, KHÔNG tự chọn hiệu ứng khác cho cùng 1 loại hành động giữa các màn.

**Trong Figma Prototype: MỌI connection chuyển màn (và biến thể/component state) đặt Animation = `Smart Animate`.** KHÔNG dùng `Dissolve`/`Instant`/`Push`/`Move In`/`Move Out`/`Slide In`/`Slide Out` — các preset đó không nội suy mượt theo layer, chỉ Smart Animate mới cho hiệu ứng fade+trượt/scale đúng như mô tả dưới đây. **Điều kiện bắt buộc để Smart Animate hoạt động: layer phải CÙNG TÊN giữa frame nguồn và frame đích** (vd header luôn đặt tên `Header`, nút chính luôn đặt tên `Primary Button`, card luôn đặt tên `Card`) — Figma chỉ tự động nội suy vị trí/opacity/scale cho layer trùng tên; layer đổi tên hoặc cấu trúc khác đi sẽ bị Figma coi là "biến mất + xuất hiện mới" (cắt cứng, không mượt).

| Loại chuyển cảnh | Animation (Figma) | Cách dựng để Smart Animate nội suy đúng | Thời lượng | Easing |
|---|---|---|---|---|
| Nhấn nút (feedback tức thời) | Smart Animate (giữa 2 variant state của component) | Variant "Default" và "Pressed" cùng tên layer, chỉ đổi màu nền — KHÔNG đổi size/vị trí | 150-200ms | Ease |
| Tiến tới màn kế (bấm "Tiếp tục"/"Xác nhận"/thẻ lựa chọn) | Smart Animate | Ở frame đích, đặt toàn bộ content layer (cùng tên frame nguồn) lệch sang phải +24px và opacity 0 lúc BẮT ĐẦU — Figma tự nội suy về vị trí gốc + opacity 100% | 250ms | Ease Out |
| Quay lại màn trước ("Quay lại"/"← Xem lại...") | Smart Animate | Ngược hướng: content layer ở frame đích lệch sang TRÁI -24px, opacity 0 lúc bắt đầu | 250ms | Ease Out |
| Mở dialog/overlay giữa màn (vd `kiosk-idle-warning`) | Smart Animate | Nền phủ (overlay layer) opacity 0→đích; hộp thoại layer scale 0.96→1 + opacity 0→1, cùng tên layer giữa state ẩn/hiện | 200ms | Ease Out |
| Mở bottom sheet (vd `web-cancel-refund`) | Smart Animate | Sheet layer (cùng tên) đặt vị trí Y = chiều cao khung lúc bắt đầu, nội suy trượt lên vị trí đích | 250ms | Ease Out |
| Màn kết quả (thành công/cảnh báo/lỗi) | Smart Animate | DÙNG LẠI đúng cách dựng "tiến tới màn kế" — KHÔNG thêm hiệu ứng riêng (không icon bật nảy, không confetti/sparkle) | 250ms | Ease Out |
| Màn tự chờ hệ thống (`hi-checking`, đếm ngược) | Smart Animate (chỉ áp cho icon loading xoay liên tục hoặc số đổi, lặp lại cùng 1 frame — KHÔNG phải chuyển frame) | Icon loading: xoay 360° liên tục qua nhiều state; số đổi: text layer cùng tên, chỉ đổi nội dung số | liên tục | Linear |

Khi build bằng code (HTML/CSS) thay vì Figma, map đúng tương đương: fade-out/fade-in + translateX/scale/translateY theo mô tả ở cột "Cách dựng" — bắt buộc thêm vào CSS mọi file:
```css
@media (prefers-reduced-motion: reduce){
  *{animation:none!important;transition:none!important}
}
```

CẤM: bounce/spring quá đà, confetti khi thành công, parallax, hoặc 2 màn cùng loại hành động nhưng hiệu ứng khác nhau trong cùng 1 file.
```

## Thu phóng theo khung trình duyệt (BẮT BUỘC cho MỌI file build bằng code — Figma prototype không cần mục này)

Khung thiết kế (1080×1920 ki-ốt / 1440×900 bàn nhân viên / 1920×1080 TV / 390×844 mobile) là __kích thước thiết kế cố định__, KHÔNG phải kích thước cửa sổ trình duyệt. Khi build bằng HTML/CSS (không phải xem trong Figma), mọi file BẮT BUỘC có cơ chế co giãn theo cửa sổ (scale-to-fit) — nếu không, khung sẽ bị cắt/tràn khi cửa sổ trình duyệt nhỏ hơn khung thiết kế.

**Công thức bắt buộc, dùng ĐÚNG 1 kiểu cho cả 4 loại khung** (thay `FRAME_W`/`FRAME_H` bằng đúng số của khung đang dựng):

```css
:root{ --s:1; }
.wrap{ width:calc(FRAME_Wpx*var(--s)); height:calc(FRAME_Hpx*var(--s)); position:relative; }
.frame{ position:absolute; top:0; left:0; width:FRAME_Wpx; height:FRAME_Hpx; transform:scale(var(--s)); transform-origin:0 0; }
```

```js
function fit(){
  var s = Math.min(
    (window.innerWidth  - 32) / FRAME_W,
    (window.innerHeight - 32) / FRAME_H,
    1   // KHÔNG BAO GIỜ scale > 1 — giữ đúng kích thước thật, tránh vỡ nét khi phóng to quá
  );
  document.documentElement.style.setProperty('--s', Math.max(s, 0.2).toFixed(4));
}
fit();
window.addEventListener('resize', fit);
```

Quy tắc:
- MỌI file HTML trong feature này (cả 4 loại khung — kiosk/desk/TV/mobile) dùng ĐÚNG công thức trên, chỉ đổi `FRAME_W`/`FRAME_H` theo khung của chính file đó — không tự chế cách khác, tránh mỗi file co giãn theo kiểu riêng.
- `Math.min(..., 1)` đảm bảo KHÔNG scale lên quá 100% — hiển thị đúng tỉ lệ thiết bị thật khi cửa sổ đủ lớn, chỉ co lại khi cửa sổ nhỏ hơn khung.
- `Math.max(s, 0.2)` chặn sàn — không co nhỏ tới mức chữ không đọc được trên cửa sổ quá bé.
- Toolbar demo (nếu file có nút chuyển màn thủ công để test) đặt NGOÀI `.wrap`, không bị nhân theo `var(--s)`.
- File gộp nhiều khung khác kích thước trong 1 trang (nếu có) → mỗi khung tính `--s` riêng (biến CSS riêng), KHÔNG dùng chung 1 `--s` cho các khung có `FRAME_W/FRAME_H` khác nhau.

## Hành vi xuyên-suốt mọi màn ki-ốt (KHÔNG riêng 1 flow nào — áp dụng cho MỌI màn thuộc 8 flow ki-ốt: 01,02,03,04,05,07,08,09; KHÔNG áp cho web-booking/wayfinding/desk-exceptions)

Theo `kiosk-registration-userflow.md` Mục 3.5 (nhóm `help-and-resume`), 2 hành vi sau tồn tại trên **mọi màn ki-ốt**, không phải chỉ ở flow `help-and-resume`:

1. **Nút "Gọi điều dưỡng hỗ trợ"** — có mặt ở MỌI màn ki-ốt (thường góc màn, không nổi bật bằng nút chính), chạm vào bất kỳ lúc nào → `[36] help-requested` (file `08-help-and-resume.md`), giữ nguyên toàn bộ dữ liệu phiên.
2. **`[52] kiosk-idle-warning`** — overlay tự xuất hiện khi dừng quá lâu không thao tác ở BẤT KỲ bước ki-ốt nào (không riêng 1 màn cụ thể).

Khi dựng Figma cho 1 flow ki-ốt, nhớ thêm 2 affordance này vào MỌI màn (trừ màn tự-chờ-hệ-thống như `hi-checking`/`pay-qr` — các màn đó có timeout riêng, không cần nút gọi điều dưỡng nổi bật vì đang xử lý tự động).

## Ghi chú mapping [1a]/[1b] vs userflow.md gốc

`kiosk-registration-userflow.md` Mục 1-3.5 gọi màn đầu là **1 màn duy nhất `kiosk-welcome [1]`**. Bộ prompt này tách thành **2 màn `[1a]` (xin đồng ý) + `[1b]` (chọn nhu cầu)** theo quyết định UX đã chốt trong session thiết kế (tránh nhồi checkbox đồng ý + 3 thẻ lựa chọn vào 1 khung). Khi đối chiếu với userflow.md, **tách theo Ý ĐỊNH của transition** (KHÔNG gộp chung 1 quy tắc):

- **"Quay lại" bình thường trong cùng phiên** (vd từ `checkin-scan [32]`) — người dùng ĐÃ đồng ý ở đầu phiên, chỉ muốn đổi lựa chọn nhu cầu → trỏ tới **`[1b]`** (giữ nguyên trạng thái đã đồng ý, chỉ quay lại bước chọn thẻ).
- **Xóa sạch phiên / reset hoàn toàn** (vd idle-timeout không phản hồi sau `[52] kiosk-idle-warning`) — dữ liệu tạm bị xóa, coi như người mới tới → trỏ tới **`[1a]`** (phải xin đồng ý lại từ đầu).
- **Mọi transition ĐI TỪ `[1]`** (chọn 1 trong 3 nhu cầu) trong userflow.md gốc → hiểu là đi từ **`[1b]`** (màn có 3 thẻ lựa chọn, vì lúc đó đã qua `[1a]` rồi).

## Quy ước liên kết giữa các file flow

Mỗi flow nằm 1 file riêng trong folder này (`01-walk-in-registration.md` ... `11-desk-exceptions.md`). Khi 1 màn dẫn sang màn thuộc FILE KHÁC, ghi chú đích theo cú pháp đơn giản đã dùng nhất quán trong tài liệu nghiệp vụ gốc:

```
"Tiếp tục" → [N] tên-màn-đích
```

Chỉ ghi __số thứ tự + slug màn đích__ — KHÔNG viết cú pháp HTML (`<a href>`), KHÔNG yêu cầu JS đọc `location.hash`. Người dựng prototype tự nối file theo số đó; đây là tài liệu nội dung/thiết kế, không phải đặc tả kỹ thuật liên-file.

## Ghi chú chung (áp dụng mọi flow)

- **Dữ liệu demo nhất quán trong CÙNG 1 file**: khi chọn số liệu minh họa cụ thể (tên, tuổi, số lượng người, số tiền...) cho 1 placeholder ở màn này, PHẢI dùng lại đúng số liệu đó ở mọi màn khác trong cùng file có tham chiếu tới cùng 1 thực thể — không tự ý đổi số giữa các màn (vd năm sinh dùng để suy ra tuổi phải khớp với nhãn "diện ưu tiên ≥75 tuổi"; số người đã đăng ký ở màn hỏi-thêm phải khớp số dòng ở màn tổng hợp).
- Mọi màn `error`/`edge` (Warning/Destructive) PHẢI tách màn riêng theo state, không nhồi chung — đúng `ba-conventions.md` Mục 8.
- Màn dùng chung nhiều flow (`kiosk-identify`, `ticket-printed`, `hi-entitlement`, `kiosk-handoff-to-desk`...) chỉ cần 1 bộ Figma component — các flow khác tái sử dụng, không vẽ lại. File flow nào định nghĩa gốc màn đó sẽ ghi chú rõ; file khác chỉ tham chiếu lại bằng số + slug.
- Thiếu thông tin cụ thể (icon chính xác, copy wording cuối) → tham chiếu `kiosk-registration-userflow.md` Mục 2/3.5 trước khi tự suy diễn thêm.

## Danh sách 11 file flow (54 màn)

| # | File | Flow | Số màn | Khung |
|---|---|---|---|---|
| 1 | `01-walk-in-registration.md` | walk-in-registration | 7 | Ki-ốt 1080×1920 |
| 2 | `02-symptom-routing.md` | symptom-routing | 6 | Ki-ốt 1080×1920 |
| 3 | `03-hi-entitlement.md` | hi-entitlement | 9 | Ki-ốt 1080×1920 |
| 4 | `04-payment.md` | payment | 5 | Ki-ốt 1080×1920 |
| 5 | `05-family-registration.md` | family-registration | 4 | Ki-ốt 1080×1920 |
| 6 | `06-web-booking.md` | web-booking | 13 | Mobile 390×844 (iPhone 12 Pro) |
| 7 | `07-appointment-checkin.md` | appointment-checkin | 5 | Ki-ốt 1080×1920 |
| 8 | `08-help-and-resume.md` | help-and-resume | 3 | Ki-ốt 1080×1920 |
| 9 | `09-offline-fallback.md` | offline-fallback | 1 | Ki-ốt 1080×1920 |
| 10 | `10-wayfinding-and-call.md` | wayfinding-and-call | 1 | TV 1920×1080 |
| 11 | `11-desk-exceptions.md` | desk-exceptions | 4 | Desktop nhân viên 1440×900 |
