# Use Case: Đặt lịch khám trên cổng web

> Scope: Hệ thống đăng ký khám bệnh · Level: sea

## Primary Actor

Người nhà hoặc người bệnh chủ động sắp xếp lịch khám từ nhà.

## Stakeholders & Interests

| Stakeholder | Interest |
|---|---|
| Lãnh đạo bệnh viện | Càng nhiều người đặt trước thì càng giảm dồn ứ ở sảnh buổi sáng |
| Người thân dưới 16 tuổi | Dữ liệu cá nhân chỉ được xử lý khi có đồng ý của người giám hộ |

## Trigger

Người dùng truy cập cổng web và đăng nhập bằng số định danh cá nhân.

## Preconditions

- Đã có tài khoản web, hoặc đăng ký mới kèm đồng ý xử lý dữ liệu cá nhân.
- Còn khung giờ trống trong ngày muốn khám.

## Guarantees

- **Minimal Guarantee:** không giữ chỗ ảo. Lịch chưa thanh toán trong thời hạn thì tự hủy và nhả khung giờ cho người khác.
- **Success Guarantee:** người dùng có mã hẹn dùng được tại ki-ốt, và biết chắc chỗ đã được giữ.

## Main Success Scenario

1. Người dùng đăng nhập bằng số định danh cá nhân.
2. Người dùng chọn hồ sơ người khám trong danh sách gia đình.
3. Người dùng chọn chuyên khoa hoặc triệu chứng, ngày khám và khung giờ còn trống.
4. Hệ thống kiểm tra hạn mức đặt lịch trong ngày và tạo lịch hẹn tạm.
5. Người dùng chọn khám theo diện bảo hiểm.
6. Hệ thống xác nhận giữ chỗ và ghi rõ sẽ xác thực thẻ tại viện.
7. Hệ thống cấp mã QR lịch hẹn kèm thông tin số phòng khám.
8. Người dùng lưu lại mã hẹn để mang tới viện.

## Extensions

**2a. Người thân chưa có trong danh sách:**
- 2a1. Người dùng thêm hồ sơ người thân mới.
- 2a2. Hồ sơ dưới 16 tuổi thì hệ thống bắt buộc xác nhận đồng ý của cha mẹ hoặc người giám hộ trước khi lưu.
- 2a3. Hệ thống ghi nhận căn cứ đại diện khi một người xử lý dữ liệu của người khác.

**4a. Vượt hạn mức đặt lịch trong ngày:**
- 4a1. Hệ thống báo `E-kiosk-registration-004` và nêu rõ hạn mức áp dụng.
- 4a2. Người dùng chọn ngày khác hoặc chuyên khoa khác.

**5a. Người dùng chọn khám dịch vụ theo yêu cầu:**
- 5a1. Hệ thống hiển thị mã QR thanh toán tiền công khám và giữ chỗ trong 10 phút.
- 5a2. Thanh toán thành công trong thời hạn thì lịch chuyển sang đã xác nhận.
- 5a3. Quá 10 phút chưa thanh toán thì hệ thống tự hủy lịch tạm và nhả lại khung giờ.

**8a. Người dùng muốn hủy lịch đã đặt:**
- 8a1. Hủy trước giờ hẹn từ 12 tiếng trở lên thì hệ thống chuyển yêu cầu sang trạng thái "Chờ duyệt hoàn".
- 8a2. Phòng Tài chính kế toán duyệt rồi lệnh hoàn tiền mới được gửi ngân hàng.
- 8a3. Kế toán từ chối thì người dùng bổ sung thông tin tại quầy và yêu cầu được xét lại.
- 8a4. Hủy muộn hơn 12 tiếng thì không được hoàn tiền.

**3a. Mạng chập chờn làm mất phiên giữa chừng:**
- 3a1. Lịch tạm vẫn còn trong thời hạn thanh toán; người dùng mở lại mục lịch hẹn của mình để hoàn tất.

## Related Requirements

FR-kiosk-registration-023 đến 027
BR-kiosk-registration-011, 013, 014, 016
E-kiosk-registration-004
