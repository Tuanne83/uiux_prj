# Use Case: Đăng ký hộ nhiều người

> Scope: Hệ thống đăng ký khám bệnh · Level: sea

## Primary Actor

Người nhà đăng ký hộ cho nhóm gia đình, gồm cả người đang không có mặt tại ki-ốt.

## Stakeholders & Interests

| Stakeholder | Interest |
|---|---|
| Người thân được đăng ký hộ | Hồ sơ của mình không bị gán nhầm sang người khác; khoa khám tế nhị không bị người quen trong sảnh nhìn thấy |
| Cơ quan Bảo hiểm xã hội | Không bị trục lợi bằng cách lấy số hộ rồi người khác vào khám |

## Trigger

Người nhà chọn "Đăng ký thêm người nhà" sau khi vừa lấy số xong cho một người, hoặc bắt đầu phiên với nhiều bộ giấy tờ trong tay.

## Preconditions

- Người nhà cầm giấy tờ của từng người cần đăng ký.
- Phiên hiện tại chưa đủ 4 người.

## Guarantees

- **Minimal Guarantee:** không hồ sơ nào bị gán nhầm sang người khác. Thà dừng một hồ sơ còn hơn ghi sai.
- **Success Guarantee:** mỗi người có một phiếu riêng khớp đúng danh tính, và không ai trong sảnh đọc được người nào khám khoa nào.

## Main Success Scenario

1. Người nhà chọn đăng ký tiếp cho người thân.
2. Hệ thống lưu hồ sơ người vừa xong và mở lại bước nhận diện cho người mới.
3. Người nhà đưa giấy tờ của người kế tiếp vào đầu đọc.
4. Hệ thống hiển thị họ tên vừa đọc được và yêu cầu người nhà xác nhận đúng người trước khi đi tiếp.
5. Người nhà xác nhận.
6. Hệ thống chạy các bước tra cứu, đối chiếu và chọn triệu chứng như với người đầu tiên.
7. Hệ thống in phiếu riêng cho người này, không in tên khoa khám bệnh.
8. Lặp lại bước 1 tới 7 cho tới khi hết người hoặc đủ 4 người trong phiên.
9. Người nhà chọn kết thúc; hệ thống hiển thị sơ đồ chỉ đường.

## Extensions

**4a. Người nhà phát hiện quét nhầm giấy tờ:**
- 4a1. Người nhà bấm quay lại và quét lại đúng giấy tờ.
- 4a2. Hệ thống giữ nguyên các hồ sơ đã hoàn tất trước đó, không bắt làm lại từ đầu.

**8a. Đã đủ 4 người trong phiên:**
- 8a1. Hệ thống báo `E-kiosk-registration-012` và mời bắt đầu phiên mới cho người thứ năm trở đi.

**6a. Người được đăng ký đang không có mặt tại ki-ốt:**
- 6a1. Hệ thống cấp phiếu giữ chỗ nhưng **không mở hồ sơ bảo hiểm** của người đó.
- 6a2. Khi vào phòng khám, điều dưỡng đối chiếu danh tính trực tiếp rồi hồ sơ bảo hiểm mới được mở.

**6b. Người được đăng ký khám chuyên khoa nhạy cảm:**
- 6b1. Hệ thống che bớt thông tin trên màn hình và không in tên khoa lên phiếu.
- 6b2. Người nhà cầm phiếu mà không phải che chắn trước người quen trong sảnh.

**2a. Người nhà bỏ đi giữa chừng:**
- 2a1. Hết thời gian chờ không thao tác, hệ thống cảnh báo và cho gia hạn.
- 2a2. Vẫn không có tương tác thì hệ thống xóa dữ liệu phiên và quay về màn hình chào; các phiếu đã in trước đó vẫn có hiệu lực.

## Related Requirements

FR-kiosk-registration-022 · 021 · 035
BR-kiosk-registration-015, 017, 019, 021
E-kiosk-registration-012
