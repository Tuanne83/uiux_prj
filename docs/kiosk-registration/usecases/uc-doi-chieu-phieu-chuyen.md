# Use Case: Đối chiếu nơi đăng ký ban đầu và phiếu chuyển

> Scope: Hệ thống đăng ký khám bệnh · Level: subfunction

## Primary Actor

Người bệnh có thẻ bảo hiểm đăng ký khám ban đầu tại cơ sở khác.

## Stakeholders & Interests

| Stakeholder | Interest |
|---|---|
| Cơ quan Bảo hiểm xã hội | Hồ sơ giám định ghi đúng diện hưởng, không sai lệch khi quyết toán |
| Bệnh viện | Không bị xuất toán vì ghi sai diện; không thu sai tiền của người bệnh |
| Nhân viên tiếp đón | Chỉ nhận ca thật sự cần đối chiếu bản gốc, không nhận cả ca máy tự xử được |

## Trigger

Hệ thống vừa tra cứu xong thẻ bảo hiểm và có mã nơi đăng ký khám ban đầu. Use case này chạy chèn vào giữa **Lấy số khám tại ki-ốt**, và chạy lại khi **Check-in lịch hẹn tại ki-ốt**.

## Preconditions

- Đã tra cứu thành công Cổng giám định và nhận được mã nơi đăng ký khám ban đầu.
- Thẻ bảo hiểm đang trong thời hạn có giá trị sử dụng.

## Guarantees

- **Minimal Guarantee:** người bệnh **luôn được cấp số**, không bao giờ bị từ chối tiếp nhận vì lý do khác nơi đăng ký ban đầu.
- **Success Guarantee:** diện hưởng đúng được ghi vào hồ sơ giám định, và người bệnh hiểu rõ quyền lợi của mình trước khi phiếu được in.

## Main Success Scenario

1. Hệ thống so mã nơi đăng ký khám ban đầu với mã cơ sở của bệnh viện.
2. Hai mã trùng nhau; hệ thống ghi diện "Đúng nơi đăng ký ban đầu" vào hồ sơ.
3. Hệ thống trả quyền điều khiển về use case gọi nó để người bệnh đi tiếp.

## Extensions

**2a. Hai mã khác nhau, có phiếu chuyển điện tử còn hiệu lực (nhánh C1):**
- 2a1. Hệ thống tra cứu phiếu chuyển điện tử trên kênh của Bảo hiểm xã hội theo số định danh cá nhân.
- 2a2. Kênh trả về phiếu được ký trong vòng 10 ngày làm việc.
- 2a3. Hệ thống ghi mã phiếu vào hồ sơ khám và hiển thị tên cơ sở đã chuyển.
- 2a4. Người bệnh đi tiếp như luồng chính.

**2b. Hai mã khác nhau, không tra được phiếu điện tử nhưng người bệnh có bản giấy (nhánh C2):**
- 2b1. Hệ thống báo `E-kiosk-registration-008` và hỏi người bệnh có mang giấy chuyển tuyến bản giấy không.
- 2b2. Người bệnh trả lời có.
- 2b3. Hệ thống in phiếu thuộc dãy ưu tiên `CT` và hướng dẫn người bệnh tới quầy tiếp đón.
- 2b4. Chuyển sang **Nhân viên xử lý ca ngoại lệ tại quầy** để đối chiếu bản gốc.

**2c. Hai mã khác nhau, người bệnh không có phiếu chuyển nào (nhánh C3):**
- 2c1. Người bệnh trả lời không có.
- 2c2. Hệ thống ghi diện "Thông cấp" vào hồ sơ giám định.
- 2c3. Hệ thống hiển thị quyền lợi người bệnh được hưởng **trước khi in phiếu**, để tránh tranh cãi tại cửa phòng khám.
- 2c4. Hệ thống cấp số bình thường và người bệnh đi tiếp như luồng chính.

**2d. Mất mạng đúng lúc đang tra phiếu chuyển điện tử:**
- 2d1. Hệ thống xử lý như nhánh C2: in phiếu dãy `CT` và chuyển quầy.
- 2d2. Nhân viên tra cứu lại khi có mạng trở lại rồi nhập mã phiếu.

**2e. Phiếu chuyển tra được nhưng đã quá 10 ngày làm việc:**
- 2e1. Hệ thống coi như không có phiếu và đi theo nhánh C3.

## Related Requirements

FR-kiosk-registration-007 đến 010
BR-kiosk-registration-002, 003, 004
E-kiosk-registration-008
**Phụ thuộc:** nhánh C1 chỉ chạy được nếu Bảo hiểm xã hội mở kênh tra cứu cho cơ sở tiếp nhận — xem OQ-9 trong spec.
