---
type: srs-flows
feature: kiosk-registration
updated: 2026-11-14
---

# kiosk-registration — Sơ đồ luồng

> Ba luồng vẽ dạng sequence vì đều là tương tác theo thời gian giữa người bệnh, ki-ốt và các hệ thống ngoài, có nhánh lỗi. Mã lỗi trích từ Mục 6 của `kiosk-registration-spec.md`.

## Flow: Luồng A — Tiếp đón và lấy số tại ki-ốt

**Use case liên quan:** UC-lay-so-tai-kiot · **FR:** FR-kiosk-registration-001 đến 022

```mermaid
sequenceDiagram
    actor NB as Người bệnh
    participant KI as Ki-ốt
    participant GD as Cổng giám định BHYT
    participant NH as Ngân hàng
    participant HIS as Hệ thống bệnh viện

    NB->>KI: Chạm màn hình, chọn "Chưa đặt lịch"
    KI-->>NB: Hiện thông báo xử lý dữ liệu và biển chỉ dẫn cấp cứu
    NB->>KI: Đưa giấy tờ (chip căn cước, QR VssID, hoặc mã vạch thẻ giấy)

    alt Đọc được giấy tờ
        KI->>GD: Tra cứu thẻ theo số định danh
        alt Cổng phản hồi trong 10 giây
            GD-->>KI: Mã thẻ, họ tên, ngày sinh, nơi ĐK ban đầu, giá trị sử dụng, mức hưởng
        else Quá 10 giây hoặc cổng lỗi
            GD--xKI: Không phản hồi (E-kiosk-registration-009)
            KI-->>NB: In phiếu tạm "Thanh toán và xác minh tại quầy"
        end
    else Không đọc được
        KI-->>NB: Mời nhập tay mã số bảo hiểm (E-kiosk-registration-003 nếu sai định dạng)
    end

    KI->>KI: Kiểm tra giá trị sử dụng thẻ
    alt Thẻ đang có giá trị
        Note over KI: Chuyển sang Luồng C đối chiếu nơi đăng ký ban đầu
    else Chưa tới ngày có giá trị
        KI-->>NB: Báo ngày bắt đầu hưởng (E-kiosk-registration-005), chuyển diện thu phí
    else Hết hạn hoặc tạm dừng
        KI-->>NB: Mời ra quầy (E-kiosk-registration-006)
    end

    NB->>KI: Chạm chọn vùng cơ thể đang đau qua hình ảnh
    KI-->>NB: Gợi ý phòng khám tương ứng
    NB->>KI: Xác nhận phòng khám

    KI->>KI: Xác định diện thu phí đầu buổi
    alt Diện bảo hiểm, thẻ còn giá trị
        Note over KI: Không thu tiền ở bước lấy số
    else Diện dịch vụ hoặc không bảo hiểm
        KI-->>NB: Hiện số tiền và hai lựa chọn trả tiền
        alt Chọn quét mã QR
            NB->>NH: Quét và chuyển khoản
            NH-->>KI: Báo đối soát thành công
            KI->>KI: Ghi thời điểm thu tiền
        else Quá 3 phút không có tiền về
            KI-->>NB: Hủy giao dịch (E-kiosk-registration-001)
        else Chọn đóng tiền mặt tại quầy
            KI-->>NB: In phiếu giữ số, trạng thái chờ thu ngân kích hoạt
        end
    end

    KI->>HIS: Tạo hồ sơ theo định danh duy nhất
    HIS-->>KI: Xác nhận đã ghi nhận
    KI-->>NB: In phiếu gồm số thứ tự, số phòng, vị trí tầng và khu

    alt Còn người thân cần đăng ký
        NB->>KI: Chọn đăng ký tiếp, tối đa 4 người mỗi phiên
    else Kết thúc
        KI-->>NB: Hiện sơ đồ chỉ đường tới phòng khám
    end
```

## Flow: Luồng B — Đặt lịch trên web và check-in tại ki-ốt

**Use case liên quan:** UC-dat-lich-web, UC-checkin-lich-hen · **FR:** FR-kiosk-registration-023 đến 029

```mermaid
sequenceDiagram
    actor NB as Người bệnh
    participant WEB as Cổng web
    participant NH as Ngân hàng
    participant KI as Ki-ốt
    participant GD as Cổng giám định BHYT

    NB->>WEB: Đăng nhập bằng số định danh
    NB->>WEB: Chọn hồ sơ người khám
    opt Hồ sơ người thân dưới 16 tuổi
        WEB-->>NB: Yêu cầu xác nhận đồng ý của người giám hộ
    end
    NB->>WEB: Chọn chuyên khoa, ngày khám và khung giờ

    alt Vượt hạn mức đặt lịch trong ngày
        WEB-->>NB: Từ chối (E-kiosk-registration-004)
    else Trong hạn mức
        WEB->>WEB: Tạo lịch hẹn tạm
        alt Khám dịch vụ
            WEB-->>NB: Hiện mã QR thanh toán, giữ chỗ 10 phút
            alt Thanh toán trong 10 phút
                NB->>NH: Chuyển khoản
                NH-->>WEB: Báo thành công
                WEB-->>NB: Cấp mã QR lịch hẹn
            else Quá 10 phút
                WEB->>WEB: Hủy lịch tạm, nhả lại khung giờ
            end
        else Khám bảo hiểm
            WEB-->>NB: Xác nhận giữ chỗ, xác thực thẻ tại viện
        end
    end

    Note over NB,KI: Tới ngày khám, người bệnh đến sảnh

    NB->>KI: Chạm "Đã đặt lịch", đưa mã QR vào đầu đọc
    KI->>GD: Tra cứu lại giá trị sử dụng thẻ tại thời điểm khám
    GD-->>KI: Trả tình trạng thẻ hiện tại

    alt Đến đúng giờ hoặc trễ không quá 20 phút
        KI-->>NB: In ngay phiếu số thứ tự đã cấp sẵn
    else Trễ quá 20 phút
        KI->>KI: Hủy quyền ưu tiên giờ, bảo lưu tiền đã đóng
        KI-->>NB: Cấp số vãng lai mới (E-kiosk-registration-002)
    end
```

## Flow: Luồng C — Đối chiếu nơi đăng ký ban đầu và phiếu chuyển

**Use case liên quan:** UC-doi-chieu-phieu-chuyen · **FR:** FR-kiosk-registration-007 đến 010

> Luồng này chạy chèn vào giữa Luồng A sau bước tra cứu thẻ, và chạy lại khi check-in ở Luồng B. Mục đích là **ghi đúng diện hưởng vào hồ sơ giám định**, không phải để chặn người bệnh.

```mermaid
sequenceDiagram
    actor NB as Người bệnh
    participant KI as Ki-ốt
    participant BHXH as Kênh tra phiếu chuyển BHXH
    actor NV as Nhân viên tiếp đón

    Note over KI: Đã có mã nơi đăng ký ban đầu từ bước tra cứu thẻ
    KI->>KI: So mã nơi đăng ký ban đầu với mã cơ sở bệnh viện

    alt Trùng mã
        KI->>KI: Ghi diện "Đúng nơi đăng ký ban đầu"
        Note over KI: Quay lại Luồng A, tiếp tục chọn triệu chứng
    else Khác mã
        KI->>BHXH: Tra phiếu chuyển điện tử theo số định danh

        alt C1 - Có phiếu còn hiệu lực 10 ngày làm việc
            BHXH-->>KI: Trả mã phiếu chuyển
            KI->>KI: Ghi mã phiếu vào hồ sơ khám
            KI-->>NB: Báo đã nhận giấy chuyển tuyến từ cơ sở chuyển
        else C2 - Không có phiếu điện tử, người bệnh có bản giấy
            BHXH--xKI: Không tìm thấy (E-kiosk-registration-008)
            KI-->>NB: Hỏi có mang giấy chuyển tuyến bản giấy không
            NB->>KI: Trả lời có
            KI-->>NB: In phiếu dãy ưu tiên CT, hướng dẫn tới quầy
            NB->>NV: Đưa bản gốc để đối chiếu
            NV->>KI: Nhập mã phiếu sau khi đối chiếu xong
        else C3 - Không có phiếu nào
            NB->>KI: Trả lời không có
            KI->>KI: Ghi diện "Thông cấp"
            KI-->>NB: Hiện quyền lợi được hưởng trước khi in phiếu
            Note over KI,NB: Vẫn cấp số bình thường, không từ chối tiếp nhận
        end
    end
```

## Ghi chú

| Điểm | Nội dung |
|---|---|
| Mất mạng giữa lúc tra phiếu chuyển | Xử lý như nhánh C2: in phiếu dãy ưu tiên CT và chuyển quầy, nhân viên tra lại khi có mạng |
| Nhánh C1 phụ thuộc bên ngoài | Chưa xác nhận BHXH có mở kênh tra cứu cho cơ sở tiếp nhận hay không — xem OQ-9 trong spec. Chưa có thì mọi ca khác nơi đăng ký rơi hết về C2 |
| Vì sao C3 vẫn cấp số | Chính sách thông cấp theo Nghị định 188/2025. Chặn người bệnh ở đây là áp nhầm quy định "trái tuyến" đã bỏ, dẫn tới thu sai tiền và bị xuất toán khi giám định |
