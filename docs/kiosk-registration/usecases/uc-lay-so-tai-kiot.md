# Use Case: Lấy số khám tại ki-ốt

> Scope: Hệ thống đăng ký khám bệnh · Level: sea

## Primary Actor

Người bệnh tự thao tác tại ki-ốt (có thể có người thân đứng cạnh nhắc).

## Stakeholders & Interests

| Stakeholder | Interest |
|---|---|
| Nhân viên tiếp đón | Ca thông thường được ki-ốt xử lý hết, chỉ ca khó mới về quầy |
| Cơ quan Bảo hiểm xã hội | Hồ sơ giám định ghi đúng diện hưởng và đúng nơi đăng ký ban đầu |

## Trigger

Người bệnh đến sảnh bệnh viện, chạm màn hình ki-ốt và chọn "Chưa đặt lịch".

## Preconditions

- Người bệnh mang theo ít nhất một trong ba loại giấy tờ: thẻ căn cước gắn chip, mã QR bảo hiểm trên VssID hoặc VNeID, hoặc thẻ bảo hiểm bản giấy.
- Ki-ốt đang hoạt động và kết nối được Cổng tiếp nhận dữ liệu giám định.

## Guarantees

- **Minimal Guarantee:** người bệnh luôn rời ki-ốt với một phiếu trong tay, dù là phiếu tạm phải ra quầy hoàn tất. Không ai bị dừng lại tay không.
- **Success Guarantee:** người bệnh cầm phiếu ghi số thứ tự, số phòng và vị trí, hồ sơ đã vào hệ thống bệnh viện với diện hưởng đúng.

## Main Success Scenario

1. Người bệnh chạm màn hình ki-ốt; hệ thống hiển thị thông báo xử lý dữ liệu cá nhân và biển chỉ dẫn cấp cứu.
2. Người bệnh chọn "Chưa đặt lịch".
3. Người bệnh đưa giấy tờ vào đầu đọc; hệ thống nhận diện được người bệnh.
4. Hệ thống tra cứu Cổng giám định và nhận về mã thẻ, họ tên, ngày sinh, mã nơi đăng ký ban đầu, giá trị sử dụng và mức hưởng.
5. Hệ thống xác định thẻ đang có giá trị sử dụng.
6. Hệ thống thực hiện **Đối chiếu nơi đăng ký ban đầu và phiếu chuyển** và ghi diện hưởng vào hồ sơ.
7. Hệ thống tự nhận diện diện ưu tiên theo tuổi nếu người bệnh thuộc nhóm dưới 6 tuổi hoặc từ đủ 75 tuổi.
8. Người bệnh chạm chọn vùng cơ thể đang đau qua hình minh họa; hệ thống gợi ý phòng khám tương ứng.
9. Người bệnh xác nhận phòng khám.
10. Hệ thống xác định người bệnh thuộc diện bảo hiểm nên không thu tiền ở bước lấy số.
11. Hệ thống tạo hồ sơ trong hệ thống bệnh viện theo định danh duy nhất.
12. Hệ thống in phiếu gồm số thứ tự, số phòng và vị trí tầng hoặc khu nhà.
13. Người bệnh chọn kết thúc; hệ thống hiển thị sơ đồ chỉ đường tới phòng khám.

## Extensions

**3a. Không đọc được giấy tờ tự động:**
- 3a1. Hệ thống mời người bệnh nhập tay mã số bảo hiểm.
- 3a2. Nhập sai định dạng thì hệ thống báo `E-kiosk-registration-003` và mời nhập lại hoặc gọi nhân viên.

**4a. Cổng giám định không phản hồi trong 10 giây hoặc báo lỗi:**
- 4a1. Hệ thống báo `E-kiosk-registration-009`, chuyển sang **Cấp số khi mất mạng**.

**5a. Thẻ chưa tới ngày có giá trị sử dụng:**
- 5a1. Hệ thống báo `E-kiosk-registration-005` kèm ngày bắt đầu hưởng.
- 5a2. Người bệnh chọn khám theo diện dịch vụ, chuyển sang **Thanh toán tiền công khám**; hoặc ra quầy tư vấn.

**5b. Thẻ hết hạn hoặc tạm dừng:**
- 5b1. Hệ thống báo `E-kiosk-registration-006` và mời người bệnh ra quầy tiếp đón.

**5c. Thông tin nhân thân trên thẻ không khớp:**
- 5c1. Hệ thống báo `E-kiosk-registration-007` và chuyển thẳng người bệnh sang quầy.

**7a. Người bệnh thuộc diện ưu tiên phải tự khai (thai sản, khuyết tật, người có công):**
- 7a1. Người bệnh bấm chọn diện của mình.
- 7a2. Hệ thống cấp số dãy ưu tiên kèm cờ chờ xác minh tại quầy.

**8a. Người bệnh phân vân không biết chọn gì:**
- 8a1. Người bệnh bấm nút gọi điều dưỡng hỗ trợ.
- 8a2. Điều dưỡng tới chỉ dẫn, người bệnh tiếp tục từ bước đang dở.

**10a. Người bệnh thuộc diện phải trả tiền công khám:**
- 10a1. Chuyển sang **Thanh toán tiền công khám**, rồi quay lại bước 11.

**12a. Máy in kẹt giấy sau khi giao dịch đã thành công:**
- 12a1. Hệ thống báo `E-kiosk-registration-010` và giữ nguyên trạng thái đã thu tiền.
- 12a2. Nhân viên quầy tra mã giao dịch và in lại phiếu.

**13a. Người bệnh còn người thân cần đăng ký:**
- 13a1. Người bệnh chọn đăng ký tiếp, chuyển sang **Đăng ký hộ nhiều người**.

## Related Requirements

FR-kiosk-registration-001 đến 006 · 011 đến 014 · 016 · 020 đến 022 · 035 đến 038
BR-kiosk-registration-001, 005, 006, 007, 008, 009, 019
