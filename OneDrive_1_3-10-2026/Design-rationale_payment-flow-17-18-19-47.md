# Design Rationale — Payment & Check-in flows

> Ghi chú phân tích nguyên tắc thiết kế cho các màn hình kiosk (thanh toán + check-in lịch hẹn), phục vụ phần "Developer-based evaluation" của task cá nhân (Appointment & check-in logic · Payment workflows · Alternative flows · Transaction failure recovery).

## Phần A — Payment flow ([17] pay-method · [18] pay-qr · [19] pay-timeout · [47] print-error-paid)

## 1. Áp heuristic cho từng màn

### [17] pay-method — Chọn cách đóng phí khám

- **Visibility of system status** (Nielsen #1): bảng chia rõ Tổng tiền / Phần BHYT trả / Phần người bệnh trả — khách thấy ngay con số cuối cùng phải trả, không phải tự tính.
- **Flexibility and efficiency of use** (#7): cho 2 lựa chọn kênh thanh toán (QR / tiền mặt tại quầy) ngay từ đầu, không ép một đường duy nhất.
- **Match between system and real world** (#2): ngôn ngữ thuần Việt, không thuật ngữ ngân hàng.

### [18] pay-qr — Quét mã để đóng phí khám

- **Visibility of system status**: đồng hồ đếm ngược 3:00 cho biết mã còn hiệu lực bao lâu — tránh khách quét mã đã chết mà không biết.
- **User control and freedom** (#3): nút "Đổi cách thanh toán" luôn có mặt — không khóa khách vào 1 kênh nếu họ đổi ý giữa chừng.

### [19] pay-timeout — Mã QR đã hết hạn

- **Help users recognize, diagnose, and recover from errors** (#9): tiêu đề nói thẳng chuyện gì xảy ra, rồi đưa ngay 2 lối thoát cụ thể (lấy mã mới / chuyển tiền mặt) — không chỉ báo lỗi suông.
- **Error prevention** (#5) — chi tiết tinh tế nhất ở màn này: dòng "Nếu đã chuyển tiền, nhờ nhân viên kiểm tra trước khi đóng thêm" xử lý đúng race-condition "khách đã bấm chuyển tiền đúng lúc mã hết hạn" — chủ động ngăn khách trả tiền lần 2, không chờ phát sinh khiếu nại.
- **Giảm lo âu / trust signal** (nguyên tắc UX chuẩn cho payment-error, không nằm trong 10 heuristic gốc nhưng rất phổ biến trong fintech/payment UX): "Đăng ký của quý khách vẫn còn nguyên, chưa mất gì" — trấn an loss-aversion trước khi đưa hành động tiếp theo.

### [47] print-error-paid — Đã nhận được thanh toán, máy in lỗi

- **Error isolation**: tách bạch rõ "Đã nhận được thanh toán" (OK) với "Máy in chưa in được phiếu" (lỗi) — không gộp 2 việc lại thành 1 thông báo "lỗi giao dịch" mơ hồ, giúp khách hiểu đúng bản chất: tiền không mất, chỉ máy in hỏng.
- **Error prevention** (#5): "Quý khách không cần đóng tiền lại" — chặn đứng phản xạ tự nhiên là trả tiền lại khi thấy máy báo lỗi.
- **Recognition rather than recall** (#6): giữ nguyên Mã giao dịch GD-001234 + số tiền trên màn hình để khách mang ra quầy — không bắt khách nhớ hay ghi chép lại.

## 2. Nguyên tắc xuyên suốt cả 4 màn

1. **Consistency and standards** (#4) — header, nút "Gọi điều dưỡng hỗ trợ", link "Trường hợp cấp cứu" lặp lại y hệt vị trí ở mọi màn, kể cả màn lỗi.
2. **"Always leave an exit" / graceful degradation** — mọi trạng thái lỗi (hết hạn QR, lỗi in) đều có ít nhất 1 lối thoát hoạt động được (mã mới, tiền mặt, ra quầy), không bao giờ là màn cụt (dead-end).
3. **Error prevention đi trước Error recovery** — điểm hay nhất của chuỗi này: thay vì chỉ xử lý lỗi SAU khi xảy ra, 2 màn [19] và [47] đều chủ động chặn lỗi phái sinh (trả tiền 2 lần) TRƯỚC khi nó có cơ hội xảy ra.
4. Soi theo **ISO 9241-11** (khung mà chính `Evaluation.pdf` của nhóm dùng để chấm):
   - **Effectiveness** — khách vẫn hoàn tất thanh toán dù kênh đầu tiên fail (đổi QR/cash).
   - **Efficiency** — tối thiểu bước bấm để đổi hướng.
   - **Satisfaction** — ngôn ngữ trấn an giảm stress, đặc biệt quan trọng với nhóm user cao tuổi/dân tộc thiểu số (đúng hidden requirement H1 trong `IT4441E_ClientBriefing_B1.pptx.pdf`).

## Nguồn tham chiếu (Phần A)

- Wireframe: `UIUX - 2026.1.zip` → `04 · Thanh toán.png`, `11 · Xử lý ngoại lệ tại quầy.png` (`CA GD-001234`)
- Screen numbering: `User flow fixed.pdf` ([17]/[18]/[19]/[47])
- Evaluation framework: `Evaluation.pdf` §Evaluation plan (ISO 9241-11 grid), §4.3 Developer perspective (C-06)
- Hidden requirement H1: `IT4441E_ClientBriefing_B1.pptx.pdf`

## Phần B — Check-in flow ([32] checkin-scan · [32b] checkin-manual · [33] checkin-confirm · [34] checkin-late · [35] checkin-notfound)

### 1. Áp heuristic cho từng màn

**[32] checkin-scan**
- **Flexibility and efficiency of use** (#7) + **Error prevention** (#5): có sẵn lối "Nhập mã bằng tay" ngay từ đầu — phòng trường hợp camera kiosk không đọc được QR (màn hình điện thoại trầy, sáng quá/tối quá), không bắt khách kẹt ở 1 kênh duy nhất.

**[32b] checkin-manual**
- **Match between system and real world** (#2): bàn phím số quen thuộc, tiền tố "HEN-" hiển thị cố định để khách chỉ cần nhớ 6 số sau.
- **User control and freedom** (#3): có "Xóa mã" sửa lỗi gõ nhầm tại chỗ, không phải xóa hết gõ lại.

**[33] checkin-confirm**
- **Visibility of system status** (#1) kết hợp mẫu **confirmation pattern** (xác nhận trước khi chốt): hiện họ tên + khung giờ + mã trước khi bấm Check-in — cho khách cơ hội phát hiện nếu quét/gõ nhầm mã của người khác trước khi hệ thống commit. Điểm này đặc biệt có giá trị khi liên hệ với hidden requirement H4 (1 người bấm hộ cả nhóm gia đình) — bước xác nhận này là chốt chặn chống nhầm người trong nhóm.

**[34] checkin-late**
- **Help users recognize, diagnose, and recover from errors** (#9): nêu rõ ngưỡng cụ thể (trễ hơn 20 phút), không mơ hồ.
- **Trust signal / giảm lo âu** (cùng pattern với màn pay-timeout): "Tiền đã đóng vẫn được giữ nguyên" — trấn an mất tiền trước khi báo tin xấu (trễ hẹn), rồi mới đưa hành động "Nhận số mới".

**[35] checkin-notfound**
- **Error message rõ nguyên nhân** (#9): "Mã hẹn không khớp hoặc lịch hẹn đã bị hủy" — nêu đúng 2 khả năng thay vì lỗi chung chung kiểu "có lỗi xảy ra".
- **Không bao giờ là màn cụt**: luôn có "Chuyển sang đăng ký khám vãng lai" để thoát sang luồng khác.

### 2. Nguyên tắc xuyên suốt riêng của chuỗi check-in

So với chuỗi thanh toán (retry cùng kênh: QR mới / đổi sang tiền mặt), chuỗi check-in dùng một chiến lược recovery khác: **chuyển hẳn sang một luồng khác** khi luồng chính thất bại (late/notfound → walk-in registration) thay vì chỉ "thử lại". Đây là 2 kiểu error-recovery hợp lệ khác nhau, đáng nêu rõ trong báo cáo:

- **Retry-same-channel** (payment: QR mới / đổi kênh thanh toán).
- **Redirect-to-alternate-flow** (check-in: late/notfound → đăng ký khám vãng lai).

Cả hai đều tuân thủ nguyên tắc chung "always leave an exit", chỉ khác ở hình thức lối thoát.

## Nguồn tham chiếu (Phần B)

- Wireframe: `UIUX - 2026.1.zip` → `07 · Check-in lịch hẹn.png`
- Screen numbering: `User flow fixed.pdf` ([32]/[32b]/[33]/[34]/[35])
- Hidden requirement H4: `IT4441E_ClientBriefing_B1.pptx.pdf`

## Phần C — Offline fallback flow ([38] ticket-provisional · A "In được" · B "Không in được")

### 1. Áp heuristic

- **Help users recognize, diagnose, and recover from errors** (#9) + **blame deflection**: banner "SỰ CỐ TẠM THỜI — không phải lỗi của quý khách" tách rạch ròi "đây là lỗi hệ thống" khỏi "đây là lỗi của bạn" — giảm cảm giác bị trách/bối rối, đặc biệt quan trọng với nhóm user ít kinh nghiệm công nghệ (liên hệ hidden requirement H1).
- **Graceful degradation**: cùng 1 tình huống lỗi (máy in hỏng) nhưng hệ thống không dừng hẳn — hạ cấp từ "phiếu giấy" (nhánh A) xuống "mã trên màn hình" (nhánh B) thay vì chặn đứng toàn bộ quy trình.
- **Consistency and standards** (#4): 2 nhánh A/B giữ y hệt layout, cùng mã `T-023`, chỉ khác phương tiện xuất (giấy vs màn hình) — khách không phải học lại cách đọc thông tin dù rơi vào nhánh nào.
- **Recognition rather than recall** (#6): mã hiển thị to, font rõ, không chi tiết thừa — dễ đọc/dễ chụp lại, dễ đọc to cho nhân viên quầy nghe.
- **Flexibility and efficiency of use** (#7) ở nhánh B: "Quý khách có thể đọc hoặc chụp lại mã" — chấp nhận nhiều cách khách tự lưu bằng chứng, không ép 1 cách duy nhất khi không có giấy.
- **Testability (prototyping)**: dòng "I: in được phiếu tạm · O: không in được. Chọn trước khi mô phỏng sự cố" là một affordance kiểm thử — cho phép chọn trước nhánh A/B trước khi chạy demo, giúp prototype tái lập lỗi có kiểm soát (determinism cho test case) thay vì ngẫu nhiên.

### 2. Liên kết vòng recovery

Nhánh B không dừng ở đây — nối tiếp sang màn `CA T-023` ở quầy tiếp đón (đối chiếu mã tạm với hồ sơ đã đồng bộ, xem Phần A/desk-exception) — khép kín vòng recovery: lỗi tại kiosk → xác minh tại quầy → phiếu chính thức.

Đây chính là hiện thực hóa trực tiếp hidden requirement **H2** (mất điện/mất mạng thường xuyên) trong `IT4441E_ClientBriefing_B1.pptx.pdf`: "Offline mode with local caching and resync; a fallback paper-ticket plan."

## Nguồn tham chiếu (Phần C)

- Wireframe: `UIUX - 2026.1.zip` → `09 · Dự phòng offline.png`, `11 · Xử lý ngoại lệ tại quầy.png` (`CA T-023`)
- Screen numbering: `User flow fixed.pdf` ([38])
- Hidden requirement H2: `IT4441E_ClientBriefing_B1.pptx.pdf`
