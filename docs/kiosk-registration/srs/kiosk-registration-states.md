---
type: srs-states
feature: kiosk-registration
updated: 2026-11-14
---

# kiosk-registration — Sơ đồ trạng thái

## State: Lịch hẹn

```mermaid
stateDiagram-v2
    state "Tạm thời, chờ thanh toán" as TamThoi
    state "Đã xác nhận" as DaXacNhan
    state "Đã hủy tự động" as HuyTuDong
    state "Chờ duyệt hoàn" as ChoDuyetHoan
    state "Đang hoàn tiền" as DangHoan
    state "Đã hoàn tiền" as DaHoan
    state "Từ chối hoàn, chờ giải quyết tại quầy" as TuChoiHoan
    state "Quá giờ hẹn, bảo lưu phí" as QuaGioHen
    state "Đã check-in" as DaCheckIn

    [*] --> TamThoi : Người bệnh tạo lịch trên web
    TamThoi --> DaXacNhan : Thanh toán thành công trong 10 phút
    TamThoi --> DaXacNhan : Khám bảo hiểm, xác nhận giữ chỗ
    TamThoi --> HuyTuDong : Quá 10 phút chưa thanh toán
    DaXacNhan --> ChoDuyetHoan : Hủy lịch trước giờ hẹn từ 12 tiếng
    ChoDuyetHoan --> DangHoan : Kế toán duyệt yêu cầu hoàn
    ChoDuyetHoan --> TuChoiHoan : Kế toán từ chối
    TuChoiHoan --> ChoDuyetHoan : Người bệnh bổ sung thông tin tại quầy
    DangHoan --> DaHoan : Ngân hàng chuyển trả trong 5 đến 7 ngày làm việc
    DaXacNhan --> DaCheckIn : Quét mã hẹn đúng giờ hoặc trễ không quá 20 phút
    DaXacNhan --> QuaGioHen : Trễ quá 20 phút
    HuyTuDong --> [*]
    DaHoan --> [*]
    DaCheckIn --> [*]
    QuaGioHen --> [*]
```

| Chuyển trạng thái | Quay lại được? | Ghi chú nghiệp vụ |
|---|---|---|
| Tạm thời sang Đã hủy tự động | Không — phải đặt lịch mới | Khung giờ được nhả lại cho người khác |
| Đã xác nhận sang Quá giờ hẹn | Không | Tiền đã đóng được bảo lưu, người bệnh nhận số vãng lai mới |
| Từ chối hoàn sang Chờ duyệt hoàn | Có | Lối quay lại duy nhất trong sơ đồ này |

## State: Phiếu khám

```mermaid
stateDiagram-v2
    state "Mới tạo" as MoiTao
    state "Chờ xác minh phiếu chuyển" as ChoXacMinh
    state "Chờ thanh toán" as ChoThanhToan
    state "Chờ thu ngân kích hoạt" as ChoThuNgan
    state "Đã cấp số, hợp lệ vào khám" as DaCapSo
    state "Đã gọi lần 1" as GoiLan1
    state "Đã gọi lần 2" as GoiLan2
    state "Qua lượt" as QuaLuot
    state "Đang khám" as DangKham
    state "Hoàn tất" as HoanTat

    [*] --> MoiTao : Ki-ốt nhận diện xong người bệnh
    MoiTao --> DaCapSo : Diện bảo hiểm, thẻ còn giá trị
    MoiTao --> ChoThanhToan : Diện dịch vụ hoặc thẻ không còn giá trị
    MoiTao --> ChoXacMinh : Khác nơi đăng ký, không tra được phiếu điện tử
    ChoThanhToan --> DaCapSo : Quét mã QR và đối soát thành công
    ChoThanhToan --> ChoThuNgan : Chọn đóng tiền mặt tại quầy
    ChoThuNgan --> DaCapSo : Thu ngân xác nhận đã nhận tiền
    ChoXacMinh --> DaCapSo : Quầy đối chiếu bản gốc và nhập mã phiếu
    DaCapSo --> GoiLan1 : Loa gọi lần thứ nhất
    GoiLan1 --> DangKham : Người bệnh có mặt
    GoiLan1 --> GoiLan2 : Vắng mặt, gọi lại sau 60 giây
    GoiLan2 --> DangKham : Người bệnh có mặt
    GoiLan2 --> QuaLuot : Vẫn vắng mặt
    QuaLuot --> DaCapSo : Nhân viên tiếp đón dời lượt
    DangKham --> HoanTat : Bác sĩ khám xong
    HoanTat --> [*]
```

| Chuyển trạng thái | Quay lại được? | Ghi chú nghiệp vụ |
|---|---|---|
| Chờ xác minh phiếu chuyển sang Đã cấp số | Có | Nhánh C2 của Luồng C, phiếu thuộc dãy ưu tiên CT nên không xếp hàng chung |
| Qua lượt sang Đã cấp số | Có | Chỉ nhân viên tiếp đón mới dời lượt được, người bệnh không tự chen ngang |
| Chờ thanh toán sang Đã cấp số | Không | Một khi đã cấp số thì không quay lại trạng thái chờ tiền |

> Phiếu tạm cấp ở chế độ ngoại tuyến vào thẳng trạng thái **Chờ xác minh phiếu chuyển** nếu khác nơi đăng ký, hoặc **Chờ thanh toán** nếu thuộc diện thu phí. Nhân viên quầy xử lý tiếp khi có mạng trở lại.

## State: Giao dịch thanh toán

```mermaid
stateDiagram-v2
    state "Chờ đối soát" as ChoDoiSoat
    state "Chờ thu ngân" as ChoThuNgan
    state "Thành công" as ThanhCong
    state "Đã hủy" as DaHuy
    state "Đã lập hóa đơn" as DaLapHoaDon

    [*] --> ChoDoiSoat : Người bệnh chọn trả bằng mã QR
    [*] --> ChoThuNgan : Người bệnh chọn đóng tiền mặt tại quầy
    ChoDoiSoat --> ThanhCong : Ngân hàng báo tiền về trong 3 phút
    ChoDoiSoat --> DaHuy : Quá 3 phút không có tín hiệu
    ChoThuNgan --> ThanhCong : Thu ngân xác nhận đã nhận tiền
    ThanhCong --> DaLapHoaDon : Đẩy sang phần mềm viện phí theo thời điểm thu tiền
    DaLapHoaDon --> [*]
    DaHuy --> [*]
```

| Chuyển trạng thái | Quay lại được? | Ghi chú nghiệp vụ |
|---|---|---|
| Chờ đối soát sang Đã hủy | Không — người bệnh phải chọn lại cách trả tiền | Không in phiếu, ki-ốt quay về màn hình chờ |
| Thành công sang Đã lập hóa đơn | Không | Thời điểm lập hóa đơn là thời điểm thu tiền, không phải thời điểm in phiếu |

> Trường hợp đã **Thành công** nhưng máy in kẹt giấy: giao dịch vẫn ở trạng thái Thành công và hóa đơn vẫn lập đúng thời điểm thu tiền. Nhân viên tra mã giao dịch để in lại phiếu, xem `E-kiosk-registration-010`.
