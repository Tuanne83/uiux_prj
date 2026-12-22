# Use Case: Nhân viên xử lý ca ngoại lệ tại quầy

> Scope: Hệ thống đăng ký khám bệnh · Level: sea

## Primary Actor

Nhân viên tiếp đón tại quầy.

## Stakeholders & Interests

| Stakeholder | Interest |
|---|---|
| Người bệnh | Không phải khai lại thông tin đã đưa cho ki-ốt; được giải quyết ngay tại chỗ |
| Cơ quan Bảo hiểm xã hội | Diện hưởng ghi vào hồ sơ giám định là đúng, không bị xuất toán |
| Bản thân nhân viên tiếp đón | Vai trò chuyển sang xử lý ca khó chứ không bị ki-ốt thay thế |

## Trigger

Ki-ốt chuyển một ca sang quầy: phiếu chuyển bản giấy cần đối chiếu, thẻ bảo hiểm có vấn đề, người bệnh đóng tiền mặt, hoặc phiếu tạm cấp trong lúc mất mạng.

## Preconditions

- Ca đã được ki-ốt đọc giấy tờ và đẩy sang danh sách của quầy.
- Nhân viên đã đăng nhập màn hình tiếp nhận.

## Guarantees

- **Minimal Guarantee:** người bệnh không phải khai lại từ đầu những gì ki-ốt đã đọc được.
- **Success Guarantee:** phiếu của người bệnh được kích hoạt với diện hưởng ghi đúng theo quy định hiện hành.

## Main Success Scenario

1. Nhân viên mở danh sách ca mà ki-ốt chuyển sang.
2. Nhân viên chọn ca của người bệnh đang đứng trước quầy.
3. Hệ thống hiển thị dữ liệu thẻ mà ki-ốt đã đọc được, trong một màn đọc được bằng một lần nhìn.
4. Nhân viên nhận bản gốc phiếu chuyển từ người bệnh và đối chiếu với thông tin trên màn hình.
5. Nhân viên nhập mã phiếu chuyển vào hệ thống.
6. Hệ thống ghi diện hưởng tương ứng vào hồ sơ giám định.
7. Nhân viên kích hoạt phiếu; phiếu chuyển sang trạng thái hợp lệ vào khám.
8. Người bệnh cầm phiếu đi tới phòng khám.

## Extensions

**4a. Ca là thu tiền mặt chứ không phải phiếu chuyển:**
- 4a1. Nhân viên thu ngân nhận tiền từ người bệnh.
- 4a2. Nhân viên kích hoạt phiếu đang ở trạng thái chờ thu ngân.
- 4a3. Hệ thống ghi thời điểm thu tiền và đẩy sang phần mềm viện phí.

**4b. Ca là thẻ bảo hiểm có vấn đề (hết hạn, sai nhân thân):**
- 4b1. Nhân viên kiểm tra giấy tờ tùy thân của người bệnh.
- 4b2. Nhân viên chọn diện thu phí phù hợp hoặc hướng dẫn người bệnh bổ sung giấy tờ.

**4c. Ca là phiếu tạm cấp trong lúc mất mạng:**
- 4c1. Khi có mạng trở lại, nhân viên tra cứu lại Cổng giám định cho ca này.
- 4c2. Nhân viên xác nhận thông tin rồi kích hoạt phiếu.

**5a. Phiếu chuyển bản gốc đã quá 10 ngày làm việc:**
- 5a1. Nhân viên ghi nhận là không còn hiệu lực.
- 5a2. Hệ thống chuyển ca sang diện thông cấp và **vẫn cấp số**, không từ chối người bệnh.

**5b. Phiếu chuyển bản gốc có dấu hiệu không khớp với người bệnh:**
- 5b1. Nhân viên từ chối ghi nhận phiếu và ghi lý do vào hồ sơ.
- 5b2. Ca chuyển sang diện thông cấp, người bệnh vẫn được cấp số.

**2a. Người bệnh bị "Qua lượt" do vắng mặt khi loa gọi:**
- 2a1. Nhân viên dời lượt cho người bệnh trong hệ thống.
- 2a2. Phiếu quay lại trạng thái đã cấp số và chờ gọi lại.

## Related Requirements

FR-kiosk-registration-032 đến 034 · 009 · 018
BR-kiosk-registration-003, 004, 018
E-kiosk-registration-006, E-kiosk-registration-007, E-kiosk-registration-010
