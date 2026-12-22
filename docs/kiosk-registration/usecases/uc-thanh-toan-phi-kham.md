# Use Case: Thanh toán tiền công khám

> Scope: Hệ thống đăng ký khám bệnh · Level: subfunction

## Primary Actor

Người bệnh hoặc người nhà thuộc diện phải trả tiền công khám đầu buổi.

## Stakeholders & Interests

| Stakeholder | Interest |
|---|---|
| Phòng Tài chính kế toán | Hóa đơn lập đúng thời điểm thu tiền, số liệu khớp với phiếu thu |
| Nhân viên thu ngân | Nhận được phiếu đã có sẵn thông tin, không phải bắt người bệnh khai lại |

## Trigger

Hệ thống xác định người bệnh thuộc diện thu phí đầu buổi: khám dịch vụ theo yêu cầu, không có bảo hiểm, hoặc thẻ không còn giá trị sử dụng.

## Preconditions

- Đã xác định được người bệnh và phòng khám.
- Bảng giá dịch vụ khám của bệnh viện đã được cấu hình trong hệ thống.

## Guarantees

- **Minimal Guarantee:** không thu tiền hai lần của cùng một lượt khám; mọi khoản đã thu đều có mã giao dịch tra được.
- **Success Guarantee:** tiền được ghi nhận với thời điểm thu chính xác, dữ liệu đẩy sang phần mềm viện phí để phát hành hóa đơn, và người bệnh cầm phiếu vào khám.

## Main Success Scenario

1. Hệ thống lấy giá tiền công khám từ bảng giá của bệnh viện và hiển thị cho người bệnh.
2. Hệ thống hiển thị hai lựa chọn: quét mã QR tại máy, hoặc đóng tiền mặt tại quầy.
3. Người bệnh chọn quét mã QR.
4. Hệ thống hiển thị mã QR động và bắt đầu đếm ngược 3 phút.
5. Người bệnh quét mã và chuyển khoản.
6. Ngân hàng báo đối soát thành công.
7. Hệ thống ghi thời điểm thu tiền và đẩy dữ liệu sang phần mềm quản lý viện phí.
8. Hệ thống in phiếu cho người bệnh vào thẳng phòng khám.

## Extensions

**3a. Người bệnh chọn đóng tiền mặt tại quầy:**
- 3a1. Hệ thống in phiếu giữ số ở trạng thái "Chờ thu ngân kích hoạt".
- 3a2. Người bệnh mang phiếu sang quầy thu ngân mà không phải khai lại thông tin.
- 3a3. Thu ngân nhận tiền và kích hoạt phiếu; phiếu chuyển sang trạng thái hợp lệ vào khám.

**6a. Quá 3 phút không có tín hiệu tiền về:**
- 6a1. Hệ thống báo `E-kiosk-registration-001`, hủy giao dịch và không in phiếu.
- 6a2. Hệ thống mời người bệnh thử lại hoặc chuyển sang đóng tiền mặt tại quầy.

**6b. Mạng chập chờn khiến mã QR không hiển thị được:**
- 6b1. Hệ thống chuyển thẳng sang lựa chọn đóng tiền mặt tại quầy, không để người bệnh mắc kẹt.

**8a. Máy in kẹt giấy sau khi tiền đã về:**
- 8a1. Hệ thống báo `E-kiosk-registration-010` và giữ trạng thái giao dịch là thành công.
- 8a2. Nhân viên quầy tra mã giao dịch và in lại phiếu; hóa đơn vẫn lập theo thời điểm thu tiền ban đầu.

**7a. Người bệnh không lấy hóa đơn:**
- 7a1. Hệ thống tổng hợp hóa đơn điện tử vào cuối ngày theo quy định về hóa đơn.

## Related Requirements

FR-kiosk-registration-016 đến 019
BR-kiosk-registration-010, 022
E-kiosk-registration-001, E-kiosk-registration-010
