---

## type: sitemap
feature: kiosk-registration
status: draft
updated: 2026-12-10
links:
  - docs/kiosk-registration/srs/kiosk-registration-userflow.md
  - docs/kiosk-registration/srs/kiosk-registration-spec.md
  - docs/kiosk-registration/usecases/kiosk-registration-usecase-index.md

# kiosk-registration — Sitemap

> Bản đồ toàn bộ 54 màn hình của hệ thống, nhóm theo **giao diện vật lý** (ki-ốt sảnh, màn hình/loa sảnh, web portal, màn hình quầy nhân viên) rồi theo flow. Đây là bản đồ *màn hình*, khác `srs/kiosk-registration-userflow.md` là bản đồ *hành trình* (thứ tự thao tác theo tình huống).

## 0. Sơ đồ trực quan

> Sơ đồ dưới dùng mũi tên thật để **ép phân cấp 4 tầng** (gốc → giao diện → flow → màn hình) — vẫn là cấu trúc chứa, KHÔNG phải luồng điều hướng (màn lá không có mũi tên ra là bình thường, không phải nhánh cụt nghiệp vụ). Cầu nối giữa các cụm giao diện xem "Ghi chú cấu trúc" ở cuối file; luồng đầy đủ xem `srs/kiosk-registration-userflow.md`.

```mermaid
flowchart TD
  ROOT(("kiosk-registration"))

  ROOT --> KIOSK["KI-ỐT CẢM ỨNG<br/>desktop 1024"]
  ROOT --> LOBBY["MÀN HÌNH / LOA SẢNH<br/>public display"]
  ROOT --> WEBP["WEB PORTAL<br/>mobile 375"]
  ROOT --> DESK["MÀN HÌNH QUẦY<br/>desktop 1024"]

  KIOSK --> n1["[1] kiosk-welcome"]
  KIOSK --> FWALKIN{{"walk-in-registration"}}
  KIOSK --> FSYMPTOM{{"symptom-routing<br/>dùng chung, 3 flow gọi"}}
  KIOSK --> FHI{{"hi-entitlement<br/>dùng chung, 4 flow gọi"}}
  KIOSK --> FPAY{{"payment<br/>dùng chung, 2 flow gọi"}}
  KIOSK --> FFAMILY{{"family-registration"}}
  KIOSK --> FCHECKIN{{"appointment-checkin"}}
  KIOSK --> FHELP{{"help-and-resume"}}
  KIOSK --> FOFFLINE{{"offline-fallback"}}

  FWALKIN --> n2["[2] kiosk-identify"]
  FWALKIN --> n3["[3] kiosk-identify-manual"]
  FWALKIN --> n4["[4] kiosk-confirm-identity"]
  FWALKIN --> n5["[5] kiosk-priority"]
  FWALKIN --> n6["[6] ticket-printed"]

  FSYMPTOM --> n7["[7] symptom-who"]
  FSYMPTOM --> n8["[8] symptom-body"]
  FSYMPTOM --> n9["[9] symptom-pick"]
  FSYMPTOM --> n10["[10] symptom-followup"]
  FSYMPTOM --> n11["[11] symptom-emergency"]
  FSYMPTOM --> n12["[12] room-suggested"]

  FHI --> n13["[13] hi-checking"]
  FHI --> n14["[14] hi-referral-ask"]
  FHI --> n15["[15] hi-entitlement"]
  FHI --> n16["[16] hi-gateway-timeout"]
  FHI --> n44["[44] hi-card-not-yet-valid"]
  FHI --> n45["[45] hi-card-expired"]
  FHI --> n46["[46] hi-identity-mismatch"]

  FPAY --> n17["[17] pay-method"]
  FPAY --> n18["[18] pay-qr"]
  FPAY --> n19["[19] pay-timeout"]
  FPAY --> n47["[47] print-error-paid"]

  FFAMILY --> n20["[20] family-person-confirm"]
  FFAMILY --> n21["[21] family-add-or-finish"]
  FFAMILY --> n22["[22] family-summary"]
  FFAMILY --> n23["[23] family-tickets-printed"]

  FCHECKIN --> n32["[32] checkin-scan"]
  FCHECKIN --> n33["[33] checkin-confirm"]
  FCHECKIN --> n34["[34] checkin-late"]
  FCHECKIN --> n35["[35] checkin-notfound"]

  FHELP --> n52["[52] kiosk-idle-warning"]
  FHELP --> n36["[36] help-requested"]
  FHELP --> n37["[37] help-staff-mode"]
  FHELP --> n53["[53] kiosk-handoff-to-desk"]

  FOFFLINE --> n38["[38] ticket-provisional"]

  LOBBY --> n39["[39] lobby-display"]

  WEBP --> n24["[24] web-login"]
  WEBP --> n54["[54] web-login-locked"]
  WEBP --> n48["[48] web-register"]
  WEBP --> n25["[25] web-patient-pick"]
  WEBP --> n26["[26] web-relative-add"]
  WEBP --> n27["[27] web-slot-pick"]
  WEBP --> n28["[28] web-booking-confirm"]
  WEBP --> n29["[29] web-booking-conflict"]
  WEBP --> n50["[50] web-pay-qr"]
  WEBP --> n51["[51] web-pay-timeout"]
  WEBP --> n30["[30] web-booking-list"]
  WEBP --> n31["[31] web-cancel-refund"]
  WEBP --> n49["[49] web-privacy-withdraw"]

  DESK --> n40["[40] desk-case-queue"]
  DESK --> n41["[41] desk-case-detail"]
  DESK --> n42["[42] desk-duplicate-check"]
  DESK --> n43["[43] desk-activated"]

  classDef cluster fill:#ddd,stroke:#333,stroke-width:2px,font-weight:bold
  classDef flow fill:#fff,stroke:#999,stroke-dasharray: 3 3
  classDef kiosk fill:#e8f4fd,stroke:#2b7cb8
  classDef web fill:#fef3e0,stroke:#c77d12
  classDef desk fill:#f0e8f8,stroke:#7b3fa0
  classDef lobby fill:#eafaf1,stroke:#1e8449

  class KIOSK,LOBBY,WEBP,DESK cluster
  class FWALKIN,FSYMPTOM,FHI,FPAY,FFAMILY,FCHECKIN,FHELP,FOFFLINE flow
  class n1,n2,n3,n4,n5,n6,n7,n8,n9,n10,n11,n12,n13,n14,n15,n16,n44,n45,n46,n17,n18,n19,n47,n20,n21,n22,n23,n32,n33,n34,n35,n52,n36,n37,n53,n38 kiosk
  class n24,n54,n48,n25,n26,n27,n28,n29,n50,n51,n30,n31,n49 web
  class n40,n41,n42,n43 desk
  class n39 lobby
```

## 1. Ki-ốt cảm ứng (sảnh, desktop 1024)

### Cổng vào

- **[1] kiosk-welcome** — chạm để bắt đầu, chọn ngôn ngữ, bật giọng nói, đồng ý xử lý dữ liệu. Phân luồng tới: Lấy số (chưa đặt lịch) → `walk-in-registration`; Đã đặt lịch trước → `appointment-checkin`; Đăng ký nhóm gia đình → `family-registration`.

### Flow: walk-in-registration

- **[2] kiosk-identify** — đưa giấy tờ vào đầu đọc.
- **[3] kiosk-identify-manual** — nhập tay mã số, bàn phím cỡ lớn.
- **[4] kiosk-confirm-identity** — xác nhận đúng người.
- **[5] kiosk-priority** — diện ưu tiên, tự hiện hoặc tự khai.
- **[6] ticket-printed** — phiếu đã in 2 vùng kèm sơ đồ chỉ đường.

### Flow: symptom-routing (sub-flow dùng chung — mở từ 3 flow: walk-in-registration, family-registration, web-booking)

> ⚠️ Màn [7]–[12] đang mô tả theo thiết bị ki-ốt desktop 1024, nhưng cũng được gọi từ web-booking (mobile 375) — xem OQ-1.

- **[7] symptom-who** — khám cho ai: người lớn, trẻ em, phụ nữ mang thai.
- **[8] symptom-body** — chạm vùng cơ thể đang đau.
- **[9] symptom-pick** — chọn triệu chứng chính, có hình và đọc to.
- **[10] symptom-followup** — câu hỏi có/không khi triệu chứng còn mơ hồ.
- **[11] symptom-emergency** — dừng luồng, chỉ đường khoa Cấp cứu, báo điều dưỡng.
- **[12] room-suggested** — phòng được gợi ý, số phòng và tầng.

### Flow: hi-entitlement (sub-flow tra BHYT, dùng chung — mở từ 4 flow: walk-in-registration, family-registration, web-booking, appointment-checkin)

> Đích trả về: **[6] ticket-printed** (BHYT còn hạn) hoặc **[17] pay-method** (phải thu phí) hoặc **[53] kiosk-handoff-to-desk** (gặp E-005/E-006/E-007). Cùng cờ thiết bị OQ-1 cho web-booking.

- **[13] hi-checking** — đang tra cứu, có hình tiến trình.
- **[14] hi-referral-ask** — chưa tra được bản điện tử, hỏi có bản giấy không.
- **[15] hi-entitlement** — kết quả quyền lợi bằng lời thường.
- **[16] hi-gateway-timeout** — cổng giám định không trả lời trong 10 giây (E-009).
- **[44] hi-card-not-yet-valid** — thẻ chưa tới ngày có giá trị (E-005).
- **[45] hi-card-expired** — thẻ hết hạn hoặc tạm dừng (E-006).
- **[46] hi-identity-mismatch** — thông tin nhân thân không khớp (E-007).

### Flow: payment (sub-flow thu phí, dùng chung — mở từ 2 flow: walk-in-registration, family-registration)

> Web-booking KHÔNG dùng sub-flow này — có luồng thu phí riêng: **[50] web-pay-qr** / **[51] web-pay-timeout**.

- **[17] pay-method** — tổng tiền, phần bảo hiểm trả, phần người bệnh trả, chọn cách trả.
- **[18] pay-qr** — quét mã QR động, chờ xác nhận 3 phút.
- **[19] pay-timeout** — mã hết hạn sau 3 phút (E-001), đăng ký vẫn còn nguyên.
- **[47] print-error-paid** — kẹt giấy sau khi đã thu tiền (E-010), hiện mã giao dịch để ra quầy in lại.

### Flow: family-registration

- **[20] family-person-confirm** — đây là ai, tên và năm sinh cỡ lớn.
- **[21] family-add-or-finish** — thêm người nữa hay kết thúc.
- **[22] family-summary** — mỗi người một dòng, sửa được trước khi in.
- **[23] family-tickets-printed** — các phiếu đã in, xếp theo thứ tự được gọi.

### Flow: appointment-checkin

- **[32] checkin-scan** — quét mã hẹn hoặc nhập mã bằng tay.
- **[33] checkin-confirm** — xác nhận tên và giờ hẹn.
- **[34] checkin-late** — trễ quá 20 phút (E-002), hủy ưu tiên giờ hẹn, cấp số vãng lai mới.
- **[35] checkin-notfound** — không tìm thấy lịch hẹn, mời đăng ký vãng lai hoặc gọi hỗ trợ.

### Flow: help-and-resume (lớp phủ toàn ki-ốt)

- **[52] kiosk-idle-warning** — hỏi có cần thêm thời gian không.
- **[36] help-requested** — điều dưỡng đang tới, dữ liệu giữ nguyên.
- **[37] help-staff-mode** — chế độ nhân viên, mở bằng mã PIN. Một trong nhiều đường dẫn sang cụm màn hình quầy (xem Mục 4) — KHÔNG phải đường duy nhất.
- **[53] kiosk-handoff-to-desk** — in phiếu chuyển quầy kèm mã vạch, chỉ đường.

### Flow: offline-fallback

- **[38] ticket-provisional** — in phiếu tạm hoặc hiện mã tra cứu khi mất mạng/điện (E-011).

## 2. Màn hình/loa sảnh (public display)

### Flow: wayfinding-and-call

- **[39] lobby-display** — số thứ tự và phòng hiện bằng chữ, loa gọi tối đa 2 lần cách nhau 60 giây. Vào từ **[6]**, **[23]**, **[43]** (phiếu vừa in hoặc kích hoạt). Ra: người bệnh tự đi tới phòng khám (ngoài phạm vi hệ thống), hoặc sang **[40] desk-case-queue** nếu "qua lượt" sau 2 lần gọi.

## 3. Web portal (mobile 375, ở nhà)

### Flow: web-booking

- **[24] web-login** — đăng nhập bằng số định danh, khóa 15 phút nếu sai 5 lần.
- **[54] web-login-locked** — khóa đăng nhập 15 phút, hiện thời gian còn lại.
- **[48] web-register** — đăng ký bằng số định danh, tích đồng ý xử lý dữ liệu cá nhân.
- **[25] web-patient-pick** — chọn người khám.
- **[26] web-relative-add** — thêm hồ sơ người thân, có đồng ý của người giám hộ nếu dưới 16 tuổi.
- **[27] web-slot-pick** — chọn ngày, khung giờ còn trống, hình thức khám BHYT hoặc dịch vụ.
- **[28] web-booking-confirm** — mã hẹn và mã QR.
- **[29] web-booking-conflict** — vượt hạn mức hoặc trùng lịch (E-004), mời đổi giờ.
- **[50] web-pay-qr** — quét QR thanh toán phí khám trên web, giữ chỗ 10 phút.
- **[51] web-pay-timeout** — hết hạn 10 phút, tự hủy lịch tạm, nhả khung giờ.
- **[30] web-booking-list** — lịch hẹn của tôi.
- **[31] web-cancel-refund** — xác nhận hủy: hoàn tiền nếu trước 12 tiếng, không hoàn nếu dưới 12 tiếng.
- **[49] web-privacy-withdraw** — xác nhận rút lại đồng ý xử lý dữ liệu cá nhân.

## 4. Màn hình quầy (nhân viên tiếp đón, desktop 1024)

> Vào qua nhiều đường, KHÔNG chỉ một: **[37] help-staff-mode**, **[53] kiosk-handoff-to-desk**, **[17]/[19]/[47]** (ca thu tiền mặt hoặc lỗi in sau khi đã thu tiền), **[38]** (phiếu tạm ngoại tuyến cần xác minh), **[39]** (người bệnh "qua lượt" sau 2 lần gọi). **[43]** quay lại **[40]** khi quầy còn ca khác trong hàng đợi (nội bộ quầy, không phải lối vào mới).

### Flow: desk-exceptions

- **[40] desk-case-queue** — hàng ca mà ki-ốt chuyển về.
- **[41] desk-case-detail** — ki-ốt đã đọc được gì và vì sao chuyển về, một vùng xử lý cho cả 6 loại ca.
- **[42] desk-duplicate-check** — kiểm trùng hồ sơ 1:1, chạy bắt buộc cho mọi loại ca.
- **[43] desk-activated** — phiếu đã kích hoạt, báo bước tiếp theo cho người bệnh.

## Ghi chú cấu trúc

- **3 sub-flow dùng chung** (`symptom-routing`, `hi-entitlement`, `payment`) không phải hành trình riêng — mở giữa chừng rồi trả về đúng chỗ gọi. Số flow gọi khác nhau theo từng sub-flow (xem đầu mỗi mục): symptom-routing = 3 flow, hi-entitlement = 4 flow, payment = 2 flow (web-booking không dùng payment chung, có luồng thu phí riêng).
- **Điểm giao giữa các flow** (không phải trùng lặp): [2]/[3]/[4]/[5] dùng lại giữa walk-in ↔ family (mỗi người trong nhóm lặp lại bước nhận diện); [6] ticket-printed dùng lại giữa walk-in ↔ appointment-checkin; [53] kiosk-handoff-to-desk là đích chung của hi-entitlement ↔ help-and-resume.
- **Cầu nối giữa 4 cụm giao diện:** [30] web-booking-list → [32] checkin-scan (web sang ki-ốt); [43] desk-activated → [39] lobby-display (quầy sang màn hình sảnh); [39] lobby-display → [40] desk-case-queue khi "qua lượt" (màn hình sảnh sang quầy).
- **Cụm màn hình quầy có nhiều đường vào** (xem Mục 4) — KHÔNG có ranh giới duy nhất.
- Tổng **54 màn hình** phủ **4 cụm giao diện**: ki-ốt công khai (gồm 1 màn hình nhân viên ẩn, [37]) / màn hình-loa sảnh công khai không tương tác / web cá nhân / quầy nội bộ.

## Open Questions

> Các điểm dưới đây chạm tới SRS/actor — sitemap ghi nhận để xử lý qua `/srs` hoặc `/cr`, KHÔNG tự sửa SRS ở đây.

- [ ] OQ-1: `symptom-routing` và `hi-entitlement` được web-booking (mobile 375) gọi, nhưng màn [7]–[16]/[44]–[46] đang mô tả cho ki-ốt desktop 1024. Có bản mobile riêng hay dùng chung? Cần xác nhận trước khi vẽ wireframe web.
- [ ] OQ-2: [24] web-login + [54] web-login-locked (khóa 15 phút/5 lần sai) chưa có FR/BR/E tương ứng trong SRS. Đăng nhập chỉ bằng số định danh (không bí mật) không có yếu tố xác thực thứ 2 — rủi ro bảo mật, chạm Luật Bảo vệ dữ liệu cá nhân 91/2025. Cần bổ sung FR/BR qua `/srs` hoặc `/cr`.
- [ ] OQ-3: [11] symptom-emergency (màn động: dừng luồng, báo điều dưỡng) mâu thuẫn với SRS Mục 1 ("cấp cứu ngoài phạm vi hệ thống, ki-ốt chỉ hiển thị biển chỉ dẫn tĩnh"). Cần chốt lại phạm vi.
- [ ] OQ-4: actor "nhân viên thu ngân" (FR-034, gắn với [43] desk-activated) không có trong bảng actor SRS Mục 2. Cần bổ sung hoặc xác nhận tiếp đón kiêm thu ngân.
- [ ] OQ-5: "Phòng Tài chính kế toán" (actor duyệt hoàn tiền, FR-027) không có giao diện nào trong sitemap — xác nhận ngoài phạm vi hệ thống hay cần thêm màn.
- [ ] OQ-6: [1] kiosk-welcome chưa có nhánh/màn cho trường hợp "không đồng ý xử lý dữ liệu cá nhân".
- [ ] OQ-7: [41] desk-case-detail gộp xử lý cho cả 6 loại ca trong "một vùng xử lý" — cần xác nhận wireframe có tách nội dung theo loại ca hay dùng 1 khung động.
- [ ] OQ-8: [31] web-cancel-refund và [38] ticket-provisional mỗi màn gộp 2 kết quả loại trừ nhau (hoàn tiền/không hoàn; in được/chỉ hiện mã) — theo rule "1 màn = 1 trạng thái" có thể cần tách ở bước `/wireframe-html`.
