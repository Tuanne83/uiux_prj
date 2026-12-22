---
type: srs-erd
feature: kiosk-registration
updated: 2026-11-14
---

# kiosk-registration — Sơ đồ quan hệ dữ liệu

```mermaid
erDiagram
    TAI_KHOAN_WEB ||--o{ NGUOI_BENH : "quản lý hồ sơ"
    NGUOI_BENH ||--o| THE_BHYT : "sở hữu"
    NGUOI_BENH ||--o{ PHIEU_KHAM : "có nhiều lượt khám"
    NGUOI_BENH ||--o{ LICH_HEN : "được đặt lịch cho"
    LICH_HEN ||--o| PHIEU_KHAM : "check-in thành"
    PHIEU_KHAM }o--|| PHONG_KHAM : "vào khám tại"
    PHIEU_KHAM ||--o| PHIEU_CHUYEN : "ghi nhận"
    PHIEU_KHAM ||--o| GIAO_DICH_THANH_TOAN : "thu tiền qua"
    LICH_HEN ||--o| GIAO_DICH_THANH_TOAN : "thanh toán giữ chỗ qua"

    TAI_KHOAN_WEB {
        string so_dinh_danh PK "số định danh cá nhân dùng làm tên đăng nhập"
        string so_dien_thoai "dùng để liên hệ"
        boolean da_dong_y_xu_ly_du_lieu "có thể rút lại"
        date ngay_dong_y
    }

    NGUOI_BENH {
        string so_dinh_danh PK "12 chữ số, định danh duy nhất chống trùng hồ sơ"
        string ho_ten
        date ngay_sinh "dùng để tự nhận diện diện ưu tiên theo tuổi"
        string gioi_tinh
        string dien_uu_tien "tự động theo tuổi hoặc tự khai chờ xác minh"
        boolean co_nguoi_giam_ho "bắt buộc khi dưới 16 tuổi"
    }

    THE_BHYT {
        string ma_the PK "10 số hoặc 15 ký tự"
        string ma_noi_dang_ky_ban_dau "đối chiếu với mã cơ sở bệnh viện"
        date gia_tri_tu_ngay
        date gia_tri_den_ngay
        string muc_huong
        string tinh_trang "đang có giá trị, chưa tới hạn, hết hạn hoặc tạm dừng"
    }

    PHIEU_CHUYEN {
        string ma_phieu PK
        string co_so_chuyen "trạm y tế xã hoặc cơ sở khác"
        date ngay_ky "hiệu lực 10 ngày làm việc kể từ ngày này"
        string hinh_thuc "điện tử hoặc bản giấy"
        string trang_thai_xac_minh "đã đối chiếu bản gốc hay chưa"
    }

    LICH_HEN {
        string ma_hen PK "sinh mã QR cho người bệnh giữ"
        string chuyen_khoa
        date ngay_kham
        string khung_gio
        string hinh_thuc_kham "bảo hiểm hoặc dịch vụ"
        string trang_thai "xem sơ đồ trạng thái Lịch hẹn"
    }

    PHIEU_KHAM {
        string so_thu_tu PK "số ki-ốt cấp ra chính là số khám tại phòng"
        string day_so "UT ưu tiên, CT chuyển tuyến, hoặc số thường"
        string dien_huong "đúng nơi đăng ký, có phiếu chuyển, hoặc thông cấp"
        string trang_thai "xem sơ đồ trạng thái Phiếu khám"
        datetime thoi_diem_cap_so
        boolean la_phieu_tam "cấp ở chế độ ngoại tuyến"
    }

    GIAO_DICH_THANH_TOAN {
        string ma_giao_dich PK "dùng để tra khi kẹt giấy in"
        decimal so_tien "lấy từ bảng giá của bệnh viện"
        string hinh_thuc "mã QR tại ki-ốt, tiền mặt tại quầy, hoặc QR trên web"
        datetime thoi_diem_thu_tien "là thời điểm lập hóa đơn"
        string trang_thai "xem sơ đồ trạng thái Giao dịch"
    }

    PHONG_KHAM {
        string ma_phong PK
        string chuyen_khoa "không in lên phiếu"
        string vi_tri "tầng và khu nhà, phần này in lên phiếu"
        string nhom_trieu_chung "để gợi ý phòng từ hình ảnh cơ thể"
    }
```

## Ghi chú quan hệ

| Quan hệ | Giải thích nghiệp vụ |
|---|---|
| Lịch hẹn — Phiếu khám là **không bắt buộc** | Khám vãng lai không có lịch hẹn; chỉ lượt đặt trước mới sinh cặp này. Trễ hẹn quá 20 phút thì lịch cũ bị hủy ưu tiên và phiếu khám mới được cấp theo diện vãng lai |
| Phiếu chuyển gắn vào **Phiếu khám**, không gắn vào Người bệnh | Phiếu chuyển chỉ có hiệu lực 10 ngày làm việc cho một lượt khám; gắn vào người bệnh sẽ hiểu nhầm là có giá trị lâu dài |
| Thẻ BHYT là dữ liệu **tra cứu**, không phải dữ liệu hệ thống tự quản | Thông tin lấy từ Cổng giám định tại thời điểm khám, không lưu lâu dài tại ki-ốt |
| Giao dịch thanh toán gắn được vào **cả Lịch hẹn lẫn Phiếu khám** | Đặt lịch dịch vụ trên web thu tiền trước khi có phiếu khám; khám vãng lai thu tiền khi đã có phiếu |
| Tài khoản web quản lý **nhiều** hồ sơ người bệnh | Một người đăng ký hộ cả nhà; hồ sơ dưới 16 tuổi cần đồng ý của người giám hộ |
