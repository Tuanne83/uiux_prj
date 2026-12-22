# Use Case: Cấp số khi mất mạng

> Scope: Hệ thống đăng ký khám bệnh · Level: sea

## Primary Actor

Người bệnh đang thao tác tại ki-ốt khi hạ tầng gặp sự cố.

## Stakeholders & Interests

| Stakeholder | Interest |
|---|---|
| Nhân viên tiếp đón | Nhận được danh sách hồ sơ đệm để xác minh nhanh, thay vì cả sảnh dồn về quầy cùng lúc |
| Cơ quan Bảo hiểm xã hội | Dữ liệu đệm được đồng bộ đầy đủ khi có mạng, không mất lượt khám nào |
| Bộ phận bảo vệ dữ liệu | Dữ liệu cá nhân lưu tạm trên ki-ốt được mã hóa và xóa sau khi đồng bộ |

## Trigger

Mất kết nối mạng hoặc mất điện lưới trong lúc người bệnh đang thao tác tại ki-ốt, hoặc Cổng giám định không phản hồi quá 10 giây.

## Preconditions

- Ki-ốt còn hoạt động nhờ bộ lưu điện, hoặc mất mạng nhưng còn điện.
- Đã đọc được ít nhất thông tin định danh của người bệnh.

## Guarantees

- **Minimal Guarantee:** người bệnh **không rời ki-ốt tay không**. Đây là cam kết mà toàn bộ use case này tồn tại để bảo vệ.
- **Success Guarantee:** người bệnh cầm phiếu tạm và biết rõ phải mang nó đi đâu; dữ liệu được đồng bộ đầy đủ khi mạng trở lại.

## Main Success Scenario

1. Hệ thống phát hiện mất kết nối hoặc Cổng giám định quá hạn phản hồi.
2. Hệ thống chuyển sang chế độ ngoại tuyến và hiển thị thông báo trấn an người bệnh rằng máy vẫn hoạt động.
3. Hệ thống lưu đệm dữ liệu đã đọc được ở dạng mã hóa trên ki-ốt.
4. Hệ thống in phiếu tạm ghi rõ "Thanh toán và xác minh tại quầy".
5. Hệ thống hướng dẫn người bệnh mang phiếu tạm sang quầy tiếp đón.
6. Người bệnh cầm phiếu tạm rời ki-ốt.
7. Khi có mạng trở lại, hệ thống tự gửi gói đồng bộ lên máy chủ.
8. Đồng bộ thành công thì hệ thống xóa bản đệm cục bộ ngay.

## Extensions

**1a. Mất điện lưới đột ngột, bộ lưu điện kích hoạt:**
- 1a1. Hệ thống báo `E-kiosk-registration-011` và duy trì hoạt động tối thiểu 30 phút.
- 1a2. Hết thời gian lưu điện thì ki-ốt tắt; người bệnh sang quầy nhận phiếu giấy dự phòng.
- 1a3. Ki-ốt khởi động lại sẽ xóa toàn bộ dữ liệu phiên dở dang.

**2a. Người bệnh tưởng mình vừa làm hỏng máy:**
- 2a1. Thông báo phải nói rõ đây là sự cố đường truyền, không phải lỗi thao tác của người dùng.
- 2a2. Hệ thống nêu rõ phiếu tạm vẫn có giá trị giữ chỗ.

**4a. Máy in cũng không hoạt động:**
- 4a1. Hệ thống hiển thị mã tra cứu trên màn hình để người bệnh ghi lại hoặc chụp ảnh.
- 4a2. Nhân viên quầy tra theo mã này để cấp phiếu giấy dự phòng.

**5a. Nhiều người cùng rơi vào tình huống này một lúc:**
- 5a1. Nhân viên mở danh sách hồ sơ đệm trên màn hình tiếp nhận.
- 5a2. Nhân viên xác minh từng ca theo thứ tự phiếu tạm, chuyển sang **Nhân viên xử lý ca ngoại lệ tại quầy**.

**7a. Đồng bộ thất bại:**
- 7a1. Hệ thống giữ nguyên bản đệm mã hóa và thử lại.
- 7a2. Bản đệm chỉ được xóa sau khi đồng bộ thành công, không xóa theo lịch.

## Related Requirements

FR-kiosk-registration-030, 031 · 005 · 032
BR-kiosk-registration-021
E-kiosk-registration-009, E-kiosk-registration-011
NFR-kiosk-registration-010 (0 người rời ki-ốt tay không)
