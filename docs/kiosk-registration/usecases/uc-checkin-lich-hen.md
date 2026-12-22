# Use Case: Check-in lịch hẹn tại ki-ốt

> Scope: Hệ thống đăng ký khám bệnh · Level: sea

## Primary Actor

Người bệnh hoặc người nhà đã đặt lịch trước trên cổng web.

## Stakeholders & Interests

| Stakeholder | Interest |
|---|---|
| Người bệnh | Việc phải làm tại viện rút xuống còn một thao tác quét mã |
| Bệnh viện | Lịch đã đặt được dùng thật, không để chỗ trống vì người đặt không đến |

## Trigger

Người bệnh đến sảnh vào ngày khám, chạm màn hình ki-ốt và chọn "Đã đặt lịch".

## Preconditions

- Có mã QR lịch hẹn còn hiệu lực trên điện thoại hoặc đã in ra.
- Lịch hẹn đang ở trạng thái đã xác nhận.

## Guarantees

- **Minimal Guarantee:** tiền đã đóng trên web không bao giờ bị mất, kể cả khi đến trễ quá giờ hẹn.
- **Success Guarantee:** người bệnh cầm phiếu số thứ tự đã giữ sẵn mà không phải nhập lại thông tin nào.

## Main Success Scenario

1. Người bệnh chạm màn hình và chọn "Đã đặt lịch".
2. Người bệnh đưa mã QR lịch hẹn vào đầu đọc của ki-ốt.
3. Hệ thống kiểm tra mã hẹn hợp lệ và còn hiệu lực.
4. Hệ thống tra cứu lại giá trị sử dụng thẻ bảo hiểm tại thời điểm khám.
5. Hệ thống thực hiện **Đối chiếu nơi đăng ký ban đầu và phiếu chuyển**.
6. Hệ thống xác định người bệnh đến đúng giờ hoặc trễ không quá 20 phút.
7. Hệ thống in ngay phiếu số thứ tự đã cấp sẵn kèm số phòng và vị trí.
8. Lịch hẹn chuyển sang trạng thái đã check-in.

## Extensions

**3a. Mã hẹn không hợp lệ hoặc đã dùng rồi:**
- 3a1. Hệ thống mời người bệnh ra quầy tiếp đón để nhân viên kiểm tra.

**4a. Thẻ bảo hiểm đã hết hạn kể từ lúc đặt lịch:**
- 4a1. Hệ thống báo `E-kiosk-registration-006` và chuyển người bệnh sang diện thu phí hoặc ra quầy tư vấn.

**6a. Người bệnh đến trễ quá 20 phút so với giờ hẹn:**
- 6a1. Hệ thống báo `E-kiosk-registration-002`.
- 6a2. Hệ thống hủy quyền ưu tiên giờ hẹn nhưng **bảo lưu khoản tiền đã đóng trên web**.
- 6a3. Hệ thống cấp số thứ tự vãng lai mới, xếp vào cuối hàng hiện tại, không thu tiền lần hai.

**2a. Điện thoại hết pin hoặc màn hình vỡ không quét được mã:**
- 2a1. Người bệnh ra quầy tiếp đón; nhân viên tra lịch hẹn theo số định danh và kích hoạt phiếu.

**4b. Mất mạng không tra cứu lại được thẻ:**
- 4b1. Chuyển sang **Cấp số khi mất mạng**, in phiếu tạm và xác minh tại quầy.

## Related Requirements

FR-kiosk-registration-028, 029 · 005 đến 010
BR-kiosk-registration-012
E-kiosk-registration-002, E-kiosk-registration-006
