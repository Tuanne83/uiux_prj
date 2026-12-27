---
type: srs-userflow
feature: kiosk-registration
updated: 2026-12-20
primary_device: desktop
stage: flow-approved
flow_approved_at: 2026-11-26
flow_hash: 432ec568
---

# kiosk-registration — User Flow

> Thiết bị chính: **desktop 1024** (ki-ốt 32-inch đặt đứng và màn hình nhân viên tiếp đón). Riêng flow `web-booking` chạy trên **mobile 375** — người nhà đặt lịch bằng điện thoại ở nhà.
>
> Ba điều dưới đây mang ý nghĩa nghiệp vụ, không phải lựa chọn vẽ hình: **T9 quay lại đúng bước đang dở là đường chính** (khoảng 90% số ca), đi tới quầy chỉ là nhánh thiểu số. **T10 quay lại T8** — phiếu được kích hoạt thì người bệnh nhập lại luồng bình thường, quầy là đường vòng chứ không phải ngõ cụt. **"Được khám" nằm ngoài phạm vi hệ thống**, không phải một màn hình.

## 1. User Flow (tổng)

### Tổng quan — ba tuyến hội tụ

```mermaid
flowchart TD
    s0(["Ở nhà, trước ngày khám"]) --> f6["Flow: web-booking"]
    f6 --> s1(["Người bệnh tới viện"])
    s1 --> d0{"Đã đặt lịch<br/>trước chưa?"}
    d0 -->|"đã đặt lịch"| f7["Flow: appointment-checkin"]
    d0 -->|"chưa đặt, đi một mình"| f1["Flow: walk-in-registration"]
    d0 -->|"chưa đặt, đi cả nhà"| f5["Flow: family-registration"]
    f1 --> f10["Flow: wayfinding-and-call"]
    f5 --> f10
    f7 --> f10
    f10 --> e1(["Được khám — ngoài phạm vi hệ thống"])
    f1 -.->|"người bệnh kẹt hoặc ki-ốt lỗi"| f8["Flow: help-and-resume"]
    f5 -.->|"người bệnh kẹt hoặc ki-ốt lỗi"| f8
    f7 -.->|"người bệnh kẹt hoặc ki-ốt lỗi"| f8
    f8 -->|"khoảng 90 phần trăm"| r1["Quay về đúng bước đang dở<br/>của chính flow đã chọn"]
    f8 -->|"khoảng 10 phần trăm"| f11["Flow: desk-exceptions"]
    r1 -.-> f1
    r1 -.-> f5
    r1 -.-> f7
    f1 -.->|"mất mạng hoặc mất điện"| f9["Flow: offline-fallback"]
    f5 -.->|"mất mạng hoặc mất điện"| f9
    f7 -.->|"mất mạng hoặc mất điện"| f9
    f9 --> f11
    f11 --> f10

    classDef happy fill:#d4edda,stroke:#28a745
    classDef error fill:#f8d7da,stroke:#dc3545
    classDef edge fill:#fff3cd,stroke:#ffc107

    class f1,f5,f6,f7,f10,r1 happy
    class f9 error
    class f8,f11 edge
```

> Ba flow con **symptom-routing**, **hi-entitlement** và **payment** không xuất hiện ở sơ đồ tổng vì chúng không phải hành trình riêng — chúng mở ra giữa chừng rồi trả về đúng chỗ gọi, và được bốn flow khác dùng chung (`walk-in-registration`, `family-registration`, `web-booking`, `appointment-checkin`).

### Flow: walk-in-registration

> **Mục tiêu nghiệp vụ:** Lấy số khám vãng lai cho người đi một mình, không đặt lịch trước (T1).

```mermaid
flowchart TD
    n1["[1] kiosk-welcome<br/>Chạm để bắt đầu, chọn ngôn ngữ, bật giọng nói, đồng ý xử lý dữ liệu"] --> n2["[2] kiosk-identify<br/>Đưa giấy tờ vào đầu đọc"]
    n1 -.->|"không đồng ý xử lý dữ liệu cá nhân"| nc1["Hệ thống không xử lý được khi chưa đồng ý<br/>mời đăng ký trực tiếp tại quầy tiếp đón"]
    n2 --> d1{"Đọc được<br/>giấy tờ không?"}
    d1 -->|"đọc được"| n4["[4] kiosk-confirm-identity<br/>Xác nhận đúng người"]
    d1 -->|"không đọc được, lần thứ nhất"| n2
    d1 -->|"không đọc được, lần thứ hai"| n3["[3] kiosk-identify-manual<br/>Nhập tay mã số, bàn phím cỡ lớn"]
    n3 --> d1a{"Đúng định dạng<br/>10, 12 hoặc 15 ký tự?"}
    d1a -->|"sai định dạng - E-003"| n3
    d1a -->|"đúng định dạng"| d2{"Tìm thấy<br/>hồ sơ không?"}
    d2 -->|"tìm thấy"| n4
    d2 -->|"không tìm thấy"| x1["Flow: help-and-resume"]
    n4 -->|"đúng là tôi"| n5["[5] kiosk-priority<br/>Diện ưu tiên, tự hiện hoặc tự khai"]
    n4 -.->|"không phải tôi"| n2
    n5 -.->|"quay lại"| n4
    n5 --> s6["Flow con: symptom-routing"]
    s6 --> s5["Flow con: hi-entitlement"]
    s5 --> d3{"Có phải<br/>đóng phí đầu buổi không?"}
    d3 -->|"bảo hiểm chi trả, thẻ còn hạn"| d3p{"Máy in hoạt động<br/>bình thường?"}
    d3 -->|"khám dịch vụ, không BHYT hoặc thẻ chưa hưởng"| s7["Flow con: payment"]
    s7 --> n6["[6] ticket-printed<br/>Phiếu đã in 2 vùng kèm sơ đồ chỉ đường trên màn hình"]
    d3p -->|"in thành công"| n6
    d3p -->|"máy in hỏng"| x4["Flow: offline-fallback"]
    n6 -->|"còn người thân cần đăng ký, chưa đủ 4 người"| x2["Flow: family-registration"]
    n6 -->|"đã xong"| x3["Flow: wayfinding-and-call"]

    classDef happy fill:#d4edda,stroke:#28a745
    classDef error fill:#f8d7da,stroke:#dc3545
    classDef edge fill:#fff3cd,stroke:#ffc107

    class n1,n2,n4,n5,n6 happy
    class x4 error
    class n3,x1,x2,nc1 edge
```

### Flow: symptom-routing

> **Mục tiêu nghiệp vụ:** Chọn phòng khám theo triệu chứng, không bắt người bệnh phải tự biết tên khoa chuyên môn (T6). Flow con, được 4 flow khác gọi chung.

```mermaid
flowchart TD
    m1["[7] symptom-who<br/>Khám cho ai: người lớn, trẻ em, phụ nữ mang thai"] --> m2["[8] symptom-body<br/>Chạm vùng cơ thể đang đau"]
    m2 -.->|"quay lại"| m1
    m2 --> m3["[9] symptom-pick<br/>Chọn triệu chứng chính, có hình và đọc to"]
    m3 -.->|"quay lại"| m2
    m3 --> d4{"Triệu chứng<br/>đã rõ chưa?"}
    d4 -->|"đã rõ"| d5{"Có dấu hiệu<br/>nguy hiểm không?"}
    d4 -->|"còn mơ hồ"| m4["[10] symptom-followup<br/>Câu hỏi có hoặc không"]
    m4 -.->|"quay lại"| m3
    m4 --> d5
    d5 -->|"có dấu hiệu nguy hiểm"| m5["[11] symptom-emergency<br/>Dừng luồng, chỉ đường khoa Cấp cứu, báo điều dưỡng"]
    d5 -->|"không có"| m6["[12] room-suggested<br/>Phòng được gợi ý, số phòng và tầng"]
    m3 -.->|"không triệu chứng nào khớp, mặc định Nội tổng hợp"| m6
    m6 -->|"xác nhận phòng"| b1["Trả về bước đang dở của flow gọi nó"]
    m6 -.->|"chọn lại"| m2
    m5 -.->|"chạm nhầm, không phải trường hợp cấp cứu"| m3
    m5 --> e2(["Điều dưỡng dẫn sang khoa Cấp cứu — ngoài phạm vi hệ thống"])

    classDef happy fill:#d4edda,stroke:#28a745
    classDef error fill:#f8d7da,stroke:#dc3545
    classDef edge fill:#fff3cd,stroke:#ffc107

    class m1,m2,m3,m6,b1 happy
    class m5 error
    class m4 edge
```

### Flow: hi-entitlement

> **Mục tiêu nghiệp vụ:** Tra cứu quyền lợi BHYT và phiếu chuyển tuyến, xác định có phải đóng phí đầu buổi không (T5). Flow con, được 4 flow khác gọi chung.

```mermaid
flowchart TD
    h1["[13] hi-checking<br/>Đang tra cứu, có hình tiến trình và lời nhắc chờ"] --> d6{"Cổng giám định<br/>có trả lời trong 10 giây?"}
    d6 -->|"quá 10 giây không trả lời - E-009"| h4["[16] hi-gateway-timeout<br/>Nói rõ lý do, vẫn cấp số, xác minh tại quầy"]
    d6 -->|"có trả lời"| d6a{"Tình trạng<br/>giá trị thẻ?"}
    d6a -->|"thẻ chưa tới ngày có giá trị - E-005"| h6["[44] hi-card-not-yet-valid<br/>Báo ngày bắt đầu hưởng, chọn khám dịch vụ hoặc ra quầy"]
    d6a -->|"thẻ hết hạn hoặc tạm dừng - E-006"| h7["[45] hi-card-expired<br/>Báo thẻ hết giá trị, chuyển thu phí hoặc ra quầy"]
    d6a -->|"thông tin nhân thân không khớp - E-007"| h8["[46] hi-identity-mismatch<br/>Báo lệch thông tin giấy tờ, mời ra quầy kiểm tra"]
    d6a -->|"thẻ đang có giá trị"| d7{"Đúng nơi đăng ký<br/>ban đầu không?"}
    d7 -->|"đúng nơi"| h3["[15] hi-entitlement<br/>Kết quả quyền lợi bằng lời thường, kèm hình và nhãn chữ"]
    d7 -->|"khác nơi đăng ký"| d7a{"Tự động tra phiếu chuyển<br/>điện tử trên kênh BHXH?"}
    d7a -->|"C1: có phiếu điện tử còn hạn trong 10 ngày làm việc"| h3
    d7a -->|"không tra được hoặc quá hạn - E-008"| h2["[14] hi-referral-ask<br/>Báo chưa tra được bản điện tử, hỏi có bản giấy không"]
    h2 -->|"C3: không có bản giấy"| hp["[16b] Chờ xác minh BHYT tại quầy"]
    hp --> b2
    h2 -->|"C2: có bản giấy"| hd1["[53] kiosk-handoff-to-desk<br/>Báo lý do, in phiếu chuyển quầy kèm mã vạch, chỉ đường"]
    h6 -->|"chọn khám dịch vụ"| b2["Trả về bước đang dở của flow gọi nó"]
    h6 -->|"ra quầy tư vấn"| hd1
    h7 -->|"chọn khám dịch vụ kèm cờ xác minh"| b2
    h7 -->|"ra quầy hướng dẫn"| hd1
    h8 --> hd1
    hd1 -->|"cấp dãy ưu tiên CT-xxx hoặc theo thứ tự"| h5["Flow: desk-exceptions"]
    h3 --> b2
    h4 --> b2

    classDef happy fill:#d4edda,stroke:#28a745
    classDef error fill:#f8d7da,stroke:#dc3545
    classDef edge fill:#fff3cd,stroke:#ffc107

    class h1,h3,b2 happy
    class h4,h7,h8 error
    class h2,h6,hd1,h5 edge
```

### Flow: payment

> **Mục tiêu nghiệp vụ:** Thu phí công khám đầu buổi cho người không được BHYT chi trả hoặc khám dịch vụ (T7). Flow con, được 2 flow khác gọi chung.

```mermaid
flowchart TD
    p1["[17] pay-method<br/>Tổng tiền, phần bảo hiểm trả, phần người bệnh trả, chọn cách trả"] -->|"quét mã QR ngân hàng"| p2["[18] pay-qr<br/>Quét mã QR động, chờ xác nhận 3 phút"]
    p1 -->|"trả tiền mặt tại quầy"| p7["[53] kiosk-handoff-to-desk<br/>Báo lý do cần đóng tiền mặt, in phiếu chuyển quầy"]
    p2 -.->|"mất mạng, mã QR không hiện được"| p6["Flow: offline-fallback"]
    p2 --> d8{"Có xác nhận<br/>trong 3 phút không?"}
    d8 -->|"đã nhận tiền"| d8p{"Máy in phiếu<br/>hoạt động tốt?"}
    d8p -->|"in thành công"| b3["Trả về bước đang dở của flow gọi nó"]
    d8p -->|"kẹt giấy sau khi đã thu tiền - E-010"| p5["[47] print-error-paid<br/>Báo tiền đã thu không mất, hiện mã giao dịch để ra quầy in lại"]
    p5 --> p7
    d8 -->|"quá 3 phút - E-001"| p3["[19] pay-timeout<br/>Mã hết hạn sau 3 phút, đăng ký vẫn còn nguyên"]
    p3 -->|"xin mã mới"| p2
    p3 -->|"chuyển sang trả tiền mặt tại quầy"| p7
    p7 --> p4["In phiếu giữ số chờ thu ngân kích hoạt<br/>Flow: desk-exceptions"]
    p4 --> b3

    classDef happy fill:#d4edda,stroke:#28a745
    classDef error fill:#f8d7da,stroke:#dc3545
    classDef edge fill:#fff3cd,stroke:#ffc107

    class p1,p2,b3 happy
    class p3,p5 error
    class p4,p6 edge
```

### Flow: family-registration

> **Mục tiêu nghiệp vụ:** Đăng ký liên tiếp cho cả nhóm gia đình (2-4 người) trong 1 phiên, gộp thanh toán và in phiếu (T2).

```mermaid
flowchart TD
    g0["[2] kiosk-identify<br/>Quét hoặc nhập giấy tờ của từng người thân"] --> g1["[20] family-person-confirm<br/>Đây là ai, tên và năm sinh cỡ lớn, có thể ghi chú nếu người thân đang vắng mặt"]
    g1 --> d9{"Đúng người<br/>cần đăng ký?"}
    d9 -->|"quét nhầm, quét lại"| g0
    d9 -->|"đúng người (có mặt hoặc vắng mặt) - BR-017"| sub1["Flow con: symptom-routing rồi hi-entitlement<br/>người đăng ký hộ trả lời thay nếu vắng mặt"]
    sub1 --> g2["[21] family-add-or-finish<br/>Thêm người nữa hay kết thúc"]
    g2 -->|"thêm người, chưa đủ 4"| g0
    g2 -->|"đã đủ 4 người, chặn thêm người thứ 5 - E-012"| g3["[22] family-summary<br/>Mỗi người một dòng, tên và số phòng, sửa được trước khi in"]
    g2 -->|"kết thúc"| g3
    g3 -.->|"sửa một dòng"| g1
    g3 -->|"xác nhận danh sách"| d9p{"Trong nhóm có người<br/>phải đóng phí đầu buổi?"}
    d9p -->|"có người phải đóng phí"| subp["Flow con: payment"]
    d9p -->|"tất cả được bảo hiểm chi trả"| g4["[23] family-tickets-printed<br/>Các phiếu 2 vùng đã in, xếp theo thứ tự được gọi"]
    subp --> g4
    g4 --> x4["Flow: wayfinding-and-call"]

    classDef happy fill:#d4edda,stroke:#28a745
    classDef error fill:#f8d7da,stroke:#dc3545
    classDef edge fill:#fff3cd,stroke:#ffc107

    class g0,g1,g2,g3,g4 happy
    class sub1,subp,g1b edge
```

### Flow: web-booking

> **Mục tiêu nghiệp vụ:** Đặt lịch khám từ xa trên web trước ngày khám, cho người nhà chủ động chọn triệu chứng/phòng, ngày giờ và hình thức khám (T3).

```mermaid
flowchart TD
    w1["[24] web-login<br/>Đăng nhập bằng số định danh, khóa 15 phút nếu sai 5 lần"] -->|"chưa có tài khoản"| w0["[48] web-register<br/>Đăng ký bằng số định danh, tích đồng ý xử lý dữ liệu cá nhân"]
    w1 -->|"sai mật khẩu lần thứ 5 liên tiếp"| w12["[54] web-login-locked<br/>Khóa đăng nhập 15 phút, hiện thời gian còn lại"]
    w12 -->|"hết 15 phút"| w1
    w0 -->|"đăng ký thành công"| w2["[25] web-patient-pick<br/>Chọn người khám"]
    w1 -->|"đăng nhập thành công"| w2
    w2 -->|"người thân đã lưu"| sub2["Flow con: symptom-routing rồi hi-entitlement"]
    w2 -->|"thêm người mới"| w3["[26] web-relative-add<br/>Thêm hồ sơ người thân, có đồng ý của người giám hộ nếu dưới 16 tuổi"]
    w3 -.->|"quay lại"| w2
    w3 --> sub2
    sub2 --> w4["[27] web-slot-pick<br/>Chọn ngày, khung giờ còn trống của phòng đã gợi ý, và hình thức khám BHYT hoặc dịch vụ"]
    w4 -->|"ngày đã chọn không còn khung giờ trống"| w4
    w4 -.->|"quay lại"| w2
    w4 --> d10{"Đã có lịch cùng ngày<br/>hoặc vượt hạn mức - E-004?"}
    d10 -->|"trùng lịch hoặc vượt 1 lịch BHYT hay 2 lịch dịch vụ - E-004"| w6["[29] web-booking-conflict<br/>Báo vượt hạn mức hoặc trùng lịch, mời đổi giờ"]
    d10 -->|"hợp lệ trong hạn mức"| d11{"Hình thức<br/>đặt lịch khám?"}
    d11 -->|"khám bảo hiểm: giữ chỗ, xác thực tại viện"| w5["[28] web-booking-confirm<br/>Mã hẹn và mã QR"]
    d11 -->|"khám dịch vụ: phải thanh toán giữ chỗ"| w9["[50] web-pay-qr<br/>Quét QR thanh toán phí khám trên web, giữ chỗ 10 phút"]
    w9 --> d11p{"Thanh toán xong<br/>trong 10 phút?"}
    d11p -->|"thành công trong 10 phút"| w5
    d11p -->|"quá 10 phút chưa thanh toán"| w10["[51] web-pay-timeout<br/>Hết hạn 10 phút, tự hủy lịch tạm và nhả khung giờ"]
    w10 -->|"chọn lại khung giờ"| w4
    w6 -->|"chọn giờ khác"| w4
    w6 -->|"xem lịch đã có"| w7["[30] web-booking-list<br/>Lịch hẹn của tôi"]
    w5 --> w7
    w5 -.->|"quay về trang chủ"| w2
    w7 -.->|"quay về trang chủ"| w2
    w7 -->|"hủy lịch"| w8["[31] web-cancel-refund<br/>Xác nhận hủy: hoàn tiền nếu trước 12 tiếng, không hoàn nếu dưới 12 tiếng"]
    w8 --> w7
    w7 -->|"rút lại đồng ý dữ liệu cá nhân"| w11["[49] web-privacy-withdraw<br/>Xác nhận rút lại đồng ý xử lý dữ liệu cá nhân"]
    w11 --> w1
    w7 -->|"tới ngày khám"| x5["Flow: appointment-checkin"]

    classDef happy fill:#d4edda,stroke:#28a745
    classDef error fill:#f8d7da,stroke:#dc3545
    classDef edge fill:#fff3cd,stroke:#ffc107

    class w0,w1,w2,w4,w5,w7,w9 happy
    class w6,w10,w12 error
    class w3,w8,w11 edge
```

### Flow: appointment-checkin

> **Mục tiêu nghiệp vụ:** Check-in tại ki-ốt cho người đã đặt lịch trước, tra lại BHYT tại thời điểm khám và in số (T4).

```mermaid
flowchart TD
    c1["[32] checkin-scan<br/>Quét mã hẹn hoặc nhập mã bằng tay"] --> d12{"Tìm thấy<br/>lịch hẹn không?"}
    d12 -->|"không tìm thấy hoặc đã hủy"| c4["[35] checkin-notfound<br/>Mời đăng ký vãng lai hoặc gọi hỗ trợ"]
    d12 -->|"tìm thấy"| c2["[33] checkin-confirm<br/>Xác nhận tên và giờ hẹn"]
    c2 --> sub3["Flow con: hi-entitlement<br/>tra lại thẻ tại thời điểm khám"]
    sub3 --> d13{"Đến đúng giờ hoặc<br/>trễ không quá 20 phút?"}
    d13 -->|"đúng giờ hoặc trễ từ 20 phút trở xuống"| c5["[6] ticket-printed<br/>In ngay phiếu số thứ tự ưu tiên đã cấp sẵn"]
    d13 -->|"trễ quá 20 phút - E-002"| c3["[34] checkin-late<br/>Hủy ưu tiên giờ hẹn, bảo lưu tiền đã đóng, cấp số vãng lai mới"]
    c3 --> c5
    c4 -->|"đăng ký vãng lai"| x6["Flow: walk-in-registration"]
    c4 -->|"gọi hỗ trợ"| x7["Flow: help-and-resume"]
    c5 --> x8["Flow: wayfinding-and-call"]

    classDef happy fill:#d4edda,stroke:#28a745
    classDef error fill:#f8d7da,stroke:#dc3545
    classDef edge fill:#fff3cd,stroke:#ffc107

    class c1,c2,c5 happy
    class c4 error
    class c3,sub3 edge
```

### Flow: help-and-resume

> **Mục tiêu nghiệp vụ:** Gọi điều dưỡng hỗ trợ khi người bệnh kẹt hoặc ki-ốt lỗi, giữ phiên và quay về đúng bước đang dở (T9).

```mermaid
flowchart TD
    k0["[52] kiosk-idle-warning<br/>Hỏi: Cô bác có cần thêm thời gian không?"] -->|"chạm Cần thêm thời gian"| b4["Quay về đúng bước đang dở của flow gọi nó — khoảng 90 phần trăm số ca"]
    k0 -->|"không phản hồi sau cảnh báo"| x0["Xóa dữ liệu phiên, về màn hình chào kiosk-welcome"]
    k0 -->|"chạm Gọi điều dưỡng"| k1["[36] help-requested<br/>Điều dưỡng đang tới, mời đứng đây, dữ liệu giữ nguyên"]
    kAny(["Chạm nút Gọi điều dưỡng — có ở mọi màn ki-ốt"]) --> k1
    k1 --> d14{"Nguyên nhân<br/>là gì?"}
    d14 -->|"người bệnh lúng túng"| k3["Điều dưỡng hướng dẫn tại chỗ"]
    d14 -->|"ki-ốt lỗi"| k2["[37] help-staff-mode<br/>Chế độ nhân viên, mở bằng mã PIN"]
    d14 -->|"không có giấy tờ hoặc không tìm thấy hồ sơ"| hd2["[53] kiosk-handoff-to-desk<br/>Báo lý do, in phiếu chuyển quầy kèm mã vạch, chỉ đường"]
    k3 --> b4
    k2 -->|"gỡ được tại ki-ốt"| b4
    k2 -->|"không gỡ được"| hd2
    hd2 --> x9["Flow: desk-exceptions — khoảng 10 phần trăm số ca"]

    classDef happy fill:#d4edda,stroke:#28a745
    classDef error fill:#f8d7da,stroke:#dc3545
    classDef edge fill:#fff3cd,stroke:#ffc107

    class b4,k3 happy
    class x0 error
    class k0,k1,k2,hd2,x9 edge
```

### Flow: offline-fallback

> **Mục tiêu nghiệp vụ:** Cấp phiếu tạm hoặc mã tra cứu dự phòng khi mất mạng, mất điện hoặc máy in lỗi giữa phiên đăng ký (TS-07).

```mermaid
flowchart TD
    o0(["Sự cố xảy ra giữa phiên đăng ký - E-009 hoặc E-011"]) --> d15{"Sự cố gì?"}
    d15 -->|"mất mạng hoặc mất điện lưới còn UPS và máy in còn chạy - E-011"| o1["[38] ticket-provisional<br/>In phiếu tạm hoặc hiện mã tra cứu cỡ lớn, nói rõ không phải lỗi người dùng"]
    d15 -->|"máy in hỏng hoặc hết giấy"| o1
    o1 --> x10["Mang phiếu tạm hoặc mã tra cứu tới quầy<br/>Flow: desk-exceptions"]

    classDef happy fill:#d4edda,stroke:#28a745
    classDef error fill:#f8d7da,stroke:#dc3545
    classDef edge fill:#fff3cd,stroke:#ffc107

    class o1 error
    class x10 edge
```

### Flow: wayfinding-and-call

> **Mục tiêu nghiệp vụ:** Hiển thị số thứ tự và chỉ đường tại khu chờ, gọi số qua loa tối đa 2 lần trước khi chuyển "Qua lượt" (T8).

```mermaid
flowchart TD
    y1["[39] lobby-display<br/>Số thứ tự và phòng hiện bằng chữ, loa gọi tối đa 2 lần cách nhau 60 giây"] --> d16{"Có mặt sau<br/>2 lần gọi không?"}
    d16 -->|"có mặt"| e3(["Vào phòng khám — ngoài phạm vi hệ thống"])
    d16 -->|"vắng mặt cả 2 lần gọi: Qua lượt"| y3["Tới quầy xin dời lượt<br/>Flow: desk-exceptions"]
    y3 --> y1

    classDef happy fill:#d4edda,stroke:#28a745
    classDef error fill:#f8d7da,stroke:#dc3545
    classDef edge fill:#fff3cd,stroke:#ffc107

    class y1,e3 happy
    class y3 edge
```

### Flow: desk-exceptions

> **Mục tiêu nghiệp vụ:** Xử lý các ca ngoại lệ mà ki-ốt chuyển về quầy tiếp đón (thẻ lỗi, phiếu chuyển giấy, tiền mặt, phiếu tạm, Qua lượt), kiểm trùng hồ sơ và kích hoạt phiếu (T10).

```mermaid
flowchart TD
    z1["[40] desk-case-queue<br/>Hàng ca mà ki-ốt chuyển về"] --> z2["[41] desk-case-detail<br/>Ki-ốt đã đọc được gì và vì sao chuyển về, một vùng xử lý cho cả 6 loại ca"]
    z2 -->|"đối chiếu phiếu chuyển giấy, thu tiền mặt, xác minh thẻ, đồng bộ phiếu tạm hoặc dời lượt"| z3["[42] desk-duplicate-check<br/>Kiểm trùng hồ sơ 1:1 — chạy bắt buộc cho mọi loại ca"]
    z3 -->|"phát hiện trùng: gộp hoặc chọn hồ sơ đúng"| z4["[43] desk-activated<br/>Phiếu đã kích hoạt, báo bước tiếp theo cho người bệnh"]
    z3 -->|"không trùng"| z4
    z4 --> x11["Flow: wayfinding-and-call"]

    classDef happy fill:#d4edda,stroke:#28a745
    classDef error fill:#f8d7da,stroke:#dc3545
    classDef edge fill:#fff3cd,stroke:#ffc107

    class z1,z2,z3,z4 happy
    class x11 edge
```

## 2. Danh sách màn hình (54 màn)

> Cột `Slug` là định danh máy-đọc duy nhất của màn hình. Cột `Thuộc flow` chỉ rõ flow sở hữu và các flow dùng chung.

| [#] | Slug | Màn hình | Mục đích | Thuộc flow |
|---|---|---|---|---|
| 1 | `kiosk-welcome` | Màn hình chào ki-ốt | Mời chạm để bắt đầu, chọn ngôn ngữ, bật giọng nói, thu thập đồng ý xử lý dữ liệu cá nhân, chỉ lối cấp cứu, và chia ba đường: chưa đặt lịch, đã đặt lịch, đăng ký cho người thân | `walk-in-registration` |
| 2 | `kiosk-identify` | Nhận diện giấy tờ | Nhận dạng người bệnh bằng bốn cách: căn cước gắn chip, mã QR trên ứng dụng VssID/VNeID, mã vạch thẻ bảo hiểm giấy, hoặc chuyển sang nhập tay | `walk-in-registration`, `family-registration` |
| 3 | `kiosk-identify-manual` | Nhập tay mã số | Nhập tay số định danh (12 số) hoặc mã thẻ bảo hiểm (10 số hoặc 15 ký tự) bằng bàn phím cỡ lớn, báo lỗi `E-003` nếu sai định dạng | `walk-in-registration` |
| 4 | `kiosk-confirm-identity` | Xác nhận nhân thân | Hiện họ tên, năm sinh và số định danh đã che bớt chữ số giữa (`0123****8901`) để người bệnh xác nhận đúng mình | `walk-in-registration` |
| 5 | `kiosk-priority` | Diện ưu tiên khám | Hiện diện ưu tiên hệ thống tự nhận ra theo tuổi (< 6 tuổi, ≥ 75 tuổi), hoặc cho người bệnh tự khai (thai sản, khuyết tật nặng, người có công) | `walk-in-registration` |
| 6 | `ticket-printed` | Đã in phiếu khám | Báo phiếu 2 vùng đã in (số thứ tự chữ lớn ở vùng trên, thông tin phòng và tầng ở vùng dưới, ẩn tên khoa) kèm sơ đồ chỉ đường tới phòng khám | `walk-in-registration`, `appointment-checkin` |
| 7 | `symptom-who` | Chọn đối tượng khám | Hỏi khám cho ai — người lớn, trẻ em, hay phụ nữ mang thai — để nạp bộ triệu chứng phù hợp | `symptom-routing` |
| 8 | `symptom-body` | Chạm vùng cơ thể đau | Cho chạm vào vùng cơ thể đang đau trên hình minh họa thay cho việc đọc tên khoa chuyên môn | `symptom-routing` |
| 9 | `symptom-pick` | Chọn triệu chứng chính | Chọn triệu chứng chính từ bộ hình kèm nhãn ngắn, mỗi mục được đọc to khi chạm | `symptom-routing` |
| 10 | `symptom-followup` | Câu hỏi làm rõ triệu chứng | Hỏi thêm câu có hoặc không khi triệu chứng còn mơ hồ chưa đủ để chọn phòng | `symptom-routing` |
| 11 | `symptom-emergency` | Cảnh báo dấu hiệu cấp cứu | Dừng luồng đăng ký khi phát hiện dấu hiệu nguy hiểm, chỉ đường thẳng tới khoa Cấp cứu và báo điều dưỡng sảnh | `symptom-routing` |
| 12 | `room-suggested` | Gợi ý phòng khám | Hiện phòng khám được gợi ý kèm số phòng và tầng (không hiện tên khoa nhạy cảm), cho xác nhận hoặc chọn lại | `symptom-routing` |
| 13 | `hi-checking` | Đang tra cứu bảo hiểm | Báo đang tra cứu Cổng giám định BHYT bằng hình tiến trình và lời nhắc chờ (tối đa 10 giây) | `hi-entitlement` |
| 14 | `hi-referral-ask` | Hỏi phiếu chuyển bản giấy | Báo chưa tra được phiếu chuyển điện tử (`E-008`) và hỏi người bệnh có mang phiếu chuyển bản giấy không | `hi-entitlement` |
| 15 | `hi-entitlement` | Kết quả quyền lợi bảo hiểm | Nói rõ bằng lời thường người bệnh được hưởng mức nào (đúng nơi đăng ký, hoặc có phiếu chuyển điện tử C1), kèm biểu tượng và nhãn chữ | `hi-entitlement` |
| 16b | `hi-pending` | Chờ xác minh BHYT | Tiếp tục đăng ký, cấp số khám và hướng dẫn đến quầy kiểm tra BHYT | `hi-entitlement` |
| 16 | `hi-gateway-timeout` | Cổng giám định quá hạn | Báo Cổng giám định không phản hồi sau 10 giây (`E-009`), khẳng định vẫn cấp số và hẹn xác minh quyền lợi tại quầy | `hi-entitlement` |
| 17 | `pay-method` | Chọn phương thức đóng phí | Hiện tổng tiền công khám, phần bảo hiểm trả, phần người bệnh trả, và cho chọn quét mã QR tại máy hoặc đóng tiền mặt tại quầy | `payment` |
| 18 | `pay-qr` | Quét mã QR tại ki-ốt | Hiện mã QR ngân hàng động kèm đồng hồ chờ đối soát 3 phút | `payment` |
| 19 | `pay-timeout` | Quá hạn chờ thanh toán QR | Báo mã QR đã hết hạn sau 3 phút (`E-001`), khẳng định đăng ký vẫn còn nguyên, cho xin mã mới hoặc chuyển sang đóng tiền mặt tại quầy | `payment` |
| 20 | `family-person-confirm` | Xác nhận từng người thân | Hiện họ tên và năm sinh cỡ lớn của người thân vừa quét để tránh nhầm hồ sơ, kèm tùy chọn ghi chú nếu người thân đang chờ ngoài xe/vắng mặt — chỉ để lưu thông tin, KHÔNG đổi quy trình: vẫn tra triệu chứng/BHYT và xếp phòng/STT đầy đủ ngay tại ki-ốt (`BR-017`) | `family-registration` |
| 21 | `family-add-or-finish` | Thêm người thân hoặc kết thúc | Hỏi đăng ký thêm người thân tiếp theo (tối đa 4 người/phiên; báo `E-012` nếu chạm thêm người thứ 5) hay kết thúc phiên | `family-registration` |
| 22 | `family-summary` | Tổng hợp danh sách gia đình | Liệt kê cả nhóm gia đình, mỗi người một dòng kèm số phòng và vị trí, cho phép sửa từng dòng trước khi thanh toán và in phiếu | `family-registration` |
| 23 | `family-tickets-printed` | Đã in phiếu cho cả nhóm | Báo toàn bộ phiếu 2 vùng của nhóm đã in (có chữ viết tắt tên để phân biệt) và xếp theo thứ tự sẽ được gọi | `family-registration` |
| 24 | `web-login` | Đăng nhập cổng web | Đăng nhập cổng đặt lịch bằng số định danh cá nhân (12 số) và mật khẩu; khóa tạm 15 phút nếu nhập sai 5 lần liên tiếp | `web-booking` |
| 25 | `web-patient-pick` | Chọn hồ sơ người khám | Chọn người khám từ danh sách người thân đã lưu trong tài khoản, hoặc bấm thêm hồ sơ người thân mới | `web-booking` |
| 26 | `web-relative-add` | Thêm hồ sơ người thân | Nhập thông tin người thân mới; bắt buộc có ô xác nhận đồng ý của cha mẹ/người giám hộ nếu người khám dưới 16 tuổi (`BR-014`) | `web-booking` |
| 27 | `web-slot-pick` | Chọn ngày, khung giờ và hình thức khám | Hiện sau khi đã chọn triệu chứng/phòng khám; chọn ngày, khung giờ còn trống của đúng phòng đó, và chọn hình thức khám BHYT (giữ chỗ, xác thực tại viện) hoặc dịch vụ (phải thanh toán giữ chỗ) | `web-booking` |
| 28 | `web-booking-confirm` | Xác nhận đặt lịch thành công | Hiện mã hẹn, số thứ tự giữ chỗ, số phòng và mã QR để chụp màn hình mang tới ki-ốt | `web-booking` |
| 29 | `web-booking-conflict` | Trùng lịch hoặc vượt hạn mức | Báo đã có lịch cùng ngày hoặc vượt hạn mức đặt lịch trong ngày (`E-004`: tối đa 1 lịch BHYT, tối đa 2 lịch dịch vụ khác khoa), mời đổi giờ | `web-booking` |
| 30 | `web-booking-list` | Danh sách lịch hẹn của tôi | Xem các lịch hẹn của tài khoản kèm trạng thái hiện tại (Đã xác nhận, Chờ duyệt hoàn, Đang hoàn tiền, Đã hoàn tiền, Từ chối hoàn) | `web-booking` |
| 31 | `web-cancel-refund` | Xác nhận hủy lịch hẹn | Xác nhận hủy lịch; thông báo rõ hủy trước ≥ 12 tiếng được chuyển sang "Chờ duyệt hoàn" (hoàn tiền trong 5–7 ngày làm việc), hủy < 12 tiếng không hoàn tiền (`BR-013`) | `web-booking` |
| 32 | `checkin-scan` | Quét mã hẹn tại ki-ốt | Quét mã QR lịch hẹn từ điện thoại/bản in, hoặc nhập mã hẹn bằng tay nếu màn hình điện thoại khó quét | `appointment-checkin` |
| 33 | `checkin-confirm` | Xác nhận thông tin lịch hẹn | Hiện họ tên người khám và khung giờ đã hẹn để xác nhận trước khi tra lại thẻ và in số | `appointment-checkin` |
| 34 | `checkin-late` | Thông báo đến trễ quá 20 phút | Báo lịch hẹn đã trễ quá 20 phút (`E-002`), hủy quyền ưu tiên khung giờ nhưng bảo lưu tiền khám đã đóng trên web và cấp số thứ tự vãng lai mới | `appointment-checkin` |
| 35 | `checkin-notfound` | Không tìm thấy lịch hẹn | Báo không tìm thấy mã hẹn hoặc lịch đã hủy; mời chuyển sang đăng ký vãng lai hoặc gọi điều dưỡng hỗ trợ | `appointment-checkin` |
| 36 | `help-requested` | Đã gọi điều dưỡng hỗ trợ | Báo điều dưỡng đang tới, mời người bệnh đứng yên tại chỗ, khẳng định mọi dữ liệu đã nhập được giữ nguyên | `help-and-resume` |
| 37 | `help-staff-mode` | Chế độ nhân viên tại ki-ốt | Giao diện kỹ thuật mở bằng mã PIN dành cho điều dưỡng gỡ lỗi tại chỗ hoặc chuyển ca về quầy tiếp đón | `help-and-resume` |
| 38 | `ticket-provisional` | Cấp phiếu tạm ngoại tuyến | In phiếu tạm "Thanh toán và xác minh tại quầy" (hoặc hiển thị mã tra cứu cỡ lớn trên màn hình nếu máy in hỏng) khi mất mạng/mất điện (`E-009`, `E-011`) | `offline-fallback` |
| 39 | `lobby-display` | Màn hình gọi số tại khu chờ | Hiển thị số thứ tự và số phòng bằng chữ cỡ lớn song song với loa gọi số (không hiển thị họ tên đầy đủ theo `FR-036`) | `wayfinding-and-call` |
| 40 | `desk-case-queue` | Hàng đợi ca ngoại lệ tại quầy | Danh sách các ca mà ki-ốt chuyển về cho nhân viên tiếp đón kèm trạng thái và loại nguyên nhân | `desk-exceptions` |
| 41 | `desk-case-detail` | Xử lý chi tiết ca ngoại lệ | Hiển thị dữ liệu thẻ ki-ốt đã đọc và 1 vùng xử lý thống nhất cho cả 6 loại ca (đối chiếu phiếu chuyển giấy, thu tiền mặt, xác minh thẻ lỗi, đồng bộ phiếu tạm, dời lượt gọi nhỡ, xác minh nhân thân/tạo hồ sơ khi không có giấy tờ hoặc không tìm thấy hồ sơ) | `desk-exceptions` |
| 42 | `desk-duplicate-check` | Kiểm tra và gộp hồ sơ trùng | Kiểm tra bắt buộc quan hệ 1:1 giữa người bệnh và hồ sơ đăng ký trên cả 3 kênh (ki-ốt, web, quầy); cho phép gộp nếu phát hiện hồ sơ trùng | `desk-exceptions` |
| 43 | `desk-activated` | Đã kích hoạt phiếu tại quầy | Xác nhận phiếu khám đã được kích hoạt hợp lệ (hoặc in lại phiếu) và chỉ dẫn bước tiếp theo cho người bệnh | `desk-exceptions` |
| 44 | `hi-card-not-yet-valid` | Thẻ BHYT chưa tới ngày hưởng | Báo thẻ chưa tới ngày có giá trị sử dụng (`E-005`), hiển thị ngày bắt đầu hưởng và cho chọn khám dịch vụ hoặc ra quầy tư vấn | `hi-entitlement` |
| 45 | `hi-card-expired` | Thẻ BHYT hết hạn hoặc tạm dừng | Báo thẻ hiện không còn giá trị sử dụng (`E-006`), cho phép chuyển diện thu phí kèm cờ xác minh hoặc mời ra quầy tiếp đón | `hi-entitlement` |
| 46 | `hi-identity-mismatch` | Lệch thông tin nhân thân BHYT | Báo thông tin trên thẻ không khớp với giấy tờ tùy thân (`E-007`), hướng dẫn người bệnh ra thẳng quầy tiếp đón để nhân viên kiểm tra | `hi-entitlement` |
| 47 | `print-error-paid` | Lỗi kẹt giấy sau khi đã thu tiền | Báo máy in gặp sự cố nhưng khẳng định tiền đã thanh toán không bị mất (`E-010`), hiển thị mã giao dịch để người bệnh ra quầy nhận bản in lại | `payment` |
| 48 | `web-register` | Đăng ký tài khoản web | Tạo tài khoản mới bằng số định danh cá nhân (12 số), số điện thoại, mật khẩu, kèm ô tích đồng ý xử lý dữ liệu cá nhân (`FR-023`, `FR-037`) | `web-booking` |
| 49 | `web-privacy-withdraw` | Rút lại đồng ý dữ liệu cá nhân | Cho phép người dùng xem nội dung đã đồng ý và bấm rút lại sự đồng ý xử lý dữ liệu cá nhân trên cổng web (`FR-023`, `FR-037`) | `web-booking` |
| 50 | `web-pay-qr` | Thanh toán QR giữ chỗ trên web | Hiển thị mã QR thanh toán tiền công khám khi đặt lịch khám dịch vụ trên web kèm thời hạn giữ chỗ 10 phút (`FR-026`, `BR-011`) | `web-booking` |
| 51 | `web-pay-timeout` | Hết hạn 10 phút giữ chỗ web | Báo đã quá 10 phút chưa thanh toán nên lịch hẹn tạm tự động hủy và nhả lại khung giờ (`BR-011`), mời chọn lại khung giờ | `web-booking` |
| 52 | `kiosk-idle-warning` | Cảnh báo phiên chờ không thao tác | Hỏi "Cô/bác có cần thêm thời gian không?" trước khi xóa phiên không chạm (`BR-021`, `URD 2.1.7`); cho chạm gia hạn hoặc gọi điều dưỡng. KHÔNG áp dụng cho các màn hệ thống tự chờ xử lý (`pay-qr` đang đếm 3 phút, `hi-checking` đang đếm 10 giây) — các màn này có đồng hồ chờ riêng, không bị tính là "không thao tác" | `help-and-resume` |
| 53 | `kiosk-handoff-to-desk` | Chuyển ca sang quầy tiếp đón | Báo ngắn gọn lý do bằng ngôn ngữ nghiệp vụ (KHÔNG dùng mã lỗi kỹ thuật), in phiếu chuyển quầy kèm mã vạch tra cứu, chỉ đường tới quầy; dùng cho thẻ chưa tới hạn, thẻ hết hạn, lệch nhân thân, phiếu chuyển giấy, đóng tiền mặt tại quầy, lỗi in sau khi đã thu tiền, và ki-ốt lỗi không gỡ được | `hi-entitlement`, `payment`, `help-and-resume` |
| 54 | `web-login-locked` | Đã khóa đăng nhập tạm thời | Báo đã khóa đăng nhập 15 phút do nhập sai mật khẩu 5 lần liên tiếp, hiện thời gian còn lại, không cho nhập tiếp trong lúc khóa; wording trung lập, không xác nhận số định danh có tồn tại hay không (chống dò tài khoản) | `web-booking` |

## 3. Chia flow (11 flow)

| Flow-slug | Tên flow | Màn hình gồm | Cases phủ | Thiết bị |
|---|---|---|---|---|
| `walk-in-registration` | Lấy số khám vãng lai (T1) | `kiosk-welcome` → `kiosk-identify` → `kiosk-identify-manual` → `kiosk-confirm-identity` → `kiosk-priority` → `ticket-printed` | happy (quét thẻ lấy số), error (`E-003` nhập sai định dạng, không tìm thấy hồ sơ), edge (quét lỗi 2 lần chuyển nhập tay, tự khai ưu tiên) | desktop 1024 |
| `symptom-routing` | Chọn phòng theo triệu chứng (T6) | `symptom-who` → `symptom-body` → `symptom-pick` → `symptom-followup` → `symptom-emergency` → `room-suggested` | happy (chọn vùng đau → gợi ý phòng), error (`symptom-emergency` chặn dấu hiệu nguy hiểm), edge (triệu chứng mơ hồ hỏi thêm, không khớp mặc định Nội tổng hợp) | desktop 1024 |
| `hi-entitlement` | Tra cứu quyền lợi BHYT & phiếu chuyển (T5) | `hi-checking` → `hi-referral-ask` → `hi-entitlement` → `hi-gateway-timeout` → `hi-card-not-yet-valid` → `hi-card-expired` → `hi-identity-mismatch` → `kiosk-handoff-to-desk` | happy (đúng nơi ĐK, hoặc C1 phiếu chuyển điện tử ≤ 10 ngày), error (`E-005` chưa tới hạn, `E-006` hết hạn, `E-007` lệch nhân thân, `E-008` không tra được phiếu điện tử, `E-009` cổng timeout 10s vẫn cấp số kèm cờ xác minh), edge (C3 không mang bản giấy, cấp số chờ xác minh BHYT; C2 có phiếu chuyển giấy cấp dãy `CT-xxx`, mọi ca ra quầy đều qua màn báo lý do `kiosk-handoff-to-desk` trước) | desktop 1024 |
| `payment` | Thu phí công khám đầu buổi (T7) | `pay-method` → `pay-qr` → `pay-timeout` → `print-error-paid` → `kiosk-handoff-to-desk` | happy (quét QR đối soát trong 3 phút), error (`E-001` quá 3 phút chờ QR, `E-010` kẹt giấy sau khi đã thu tiền), edge (chọn đóng tiền mặt tại quầy, hết hạn QR chuyển quầy, hoặc lỗi in sau khi đã thu tiền — cả 3 đều qua màn báo lý do `kiosk-handoff-to-desk` dùng chung trước khi vào hàng đợi quầy) | desktop 1024 |
| `family-registration` | Đăng ký hộ nhóm gia đình (T2) | `kiosk-identify` [chung] → `family-person-confirm` → `family-add-or-finish` → `family-summary` → `family-tickets-printed` | happy (đăng ký liên tiếp 2–4 người, gộp thanh toán và in phiếu), error (`E-012` chặn đăng ký người thứ 5), edge (quét nhầm người quét lại, sửa 1 dòng ở bảng tổng hợp, người thân vắng mặt vẫn được tra triệu chứng/BHYT và xếp phòng/STT đầy đủ ngay tại ki-ốt do người đăng ký hộ trả lời thay `BR-017`; nếu bị gọi "Qua lượt" lúc ở khu chờ thì xử lý như mọi bệnh nhân khác `BR-018`) | desktop 1024 |
| `web-booking` | Đặt lịch khám từ xa trên web (T3) | `web-login` → `web-login-locked` → `web-register` → `web-patient-pick` → `web-relative-add` → (chọn triệu chứng/phòng trước) → `web-slot-pick` → `web-pay-qr` → `web-pay-timeout` → `web-booking-confirm` → `web-booking-conflict` → `web-booking-list` → `web-cancel-refund` → `web-privacy-withdraw` | happy (chọn triệu chứng/phòng → tra BHYT → chọn ngày giờ và hình thức khám → đặt lịch BHYT giữ chỗ hoặc dịch vụ thanh toán QR 10 phút), error (`E-004` trùng lịch/vượt hạn mức, quá 10 phút hủy lịch tạm, sai mật khẩu 5 lần khóa 15 phút có màn `web-login-locked` riêng), edge (thêm người thân < 16 tuổi cần giám hộ, hủy lịch ≥ 12h hoàn tiền vs < 12h, rút lại đồng ý DLCN) | mobile 375 |
| `appointment-checkin` | Check-in lịch hẹn tại ki-ốt (T4) | `checkin-scan` → `checkin-confirm` → `checkin-late` → `checkin-notfound` → `ticket-printed` [chung] | happy (quét QR đúng giờ hoặc trễ ≤ 20 phút → in ngay số đã cấp), error (`checkin-notfound` không tìm thấy mã hẹn), edge (`E-002` trễ > 20 phút hủy giờ ưu tiên nhưng bảo lưu phí và cấp số vãng lai, thẻ BHYT hết hạn tại ngày khám) | desktop 1024 |
| `help-and-resume` | Gọi điều dưỡng hỗ trợ & giữ phiên (T9) | `kiosk-idle-warning` → `help-requested` → `help-staff-mode` → `kiosk-handoff-to-desk` | happy (điều dưỡng chỉ dẫn tại chỗ → 90% quay về ĐÚNG bước đang dở của flow đang chạy, không ép về 1 màn cố định), error (hết thời gian cảnh báo không chạm → xóa phiên về màn chào), edge (nút Gọi điều dưỡng có ở mọi màn ki-ốt; mở PIN nhân viên gỡ lỗi hoặc chuyển 10% ca khó về quầy qua màn báo lý do `kiosk-handoff-to-desk`) | desktop 1024 |
| `offline-fallback` | Cấp số dự phòng khi mất mạng/điện (TS-07) | `ticket-provisional` | error (`E-009` rớt mạng, `E-011` mất điện lưới chạy UPS in phiếu tạm), edge (máy in hỏng hiển thị mã tra cứu cỡ lớn trên màn hình) | desktop 1024 |
| `wayfinding-and-call` | Xem sơ đồ & chờ gọi số vào khám (T8) | `lobby-display` | happy (hiển thị số bằng chữ song song loa gọi → vào khám), edge (gọi 2 lần cách 60s vắng mặt → Qua lượt → ra quầy xin dời lượt) | màn hình sảnh (desktop 1024) |
| `desk-exceptions` | Xử lý ca ngoại lệ tại quầy tiếp đón (T10) | `desk-case-queue` → `desk-case-detail` → `desk-duplicate-check` → `desk-activated` | happy (xử lý 6 loại ca từ dữ liệu ki-ốt đã đọc → kiểm trùng → kích hoạt phiếu), error (phát hiện hồ sơ trùng cần gộp), edge (phiếu chuyển bản giấy quá hạn 10 ngày chuyển sang diện Thông cấp không từ chối; không giấy tờ/không tìm thấy hồ sơ cần nhân viên xác minh thủ công; người thân vắng mặt khi đăng ký hộ nếu bị gọi "Qua lượt" cũng xử lý qua đây như mọi bệnh nhân khác `BR-018`) | màn hình nhân viên (desktop 1024) |

**Vì sao ba flow con tách riêng:** `symptom-routing`, `hi-entitlement` và `payment` được bốn flow khác gọi chung (`walk-in-registration`, `family-registration`, `web-booking`, `appointment-checkin`). Nhúng vào từng flow gọi nó sẽ phải vẽ lại bốn lần và bốn bản đó sẽ lệch nhau.

## 3.5. Chuyển màn (transitions)

> Mỗi mũi tên trong Mục 1 là một dòng ở đây. Đây là nguồn DUY NHẤT để `/wireframe-html` nối điều hướng — không tự suy lại từ sơ đồ.

### walk-in-registration

| Từ màn [#] | Đến màn [#] | Trigger | Điều kiện |
|---|---|---|---|
| `kiosk-welcome` [1] | `kiosk-identify` [2] | Chạm "Lấy số khám (Chưa đặt lịch)" | Đã xác nhận đồng ý xử lý dữ liệu cá nhân |
| `kiosk-welcome` [1] | `checkin-scan` [32] | Chạm "Đã đặt lịch hẹn trước" | — |
| `kiosk-welcome` [1] | `kiosk-identify` [2] | Chạm "Đăng ký cho nhóm gia đình" | Khởi tạo phiên `family-registration` |
| `kiosk-identify` [2] | `kiosk-confirm-identity` [4] | Đầu đọc nhận được giấy tờ | Tìm thấy thông tin từ chip/QR/mã vạch |
| `kiosk-identify` [2] | `kiosk-identify` [2] | Đọc giấy tờ thất bại | Lần thất bại thứ nhất — nhắc thử lại |
| `kiosk-identify` [2] | `kiosk-identify-manual` [3] | Đọc giấy tờ thất bại hoặc chạm "Nhập tay" | Lần thất bại thứ hai |
| `kiosk-identify` [2] | `kiosk-welcome` [1] | Chạm "Quay lại" | — |
| `kiosk-identify-manual` [3] | `kiosk-identify-manual` [3] | Bấm "Tiếp tục" | Sai định dạng 10/12/15 ký tự → hiện lỗi `E-003` |
| `kiosk-identify-manual` [3] | `kiosk-confirm-identity` [4] | Bấm "Tiếp tục" | Đúng định dạng và tìm thấy hồ sơ |
| `kiosk-identify-manual` [3] | `help-requested` [36] | Bấm "Tiếp tục" hoặc "Gọi nhân viên" | Không tìm thấy hồ sơ |
| `kiosk-identify-manual` [3] | `kiosk-identify` [2] | Chạm "Quay lại" | — |
| `kiosk-confirm-identity` [4] | `kiosk-priority` [5] | Chạm "Đúng là tôi" | — |
| `kiosk-confirm-identity` [4] | `kiosk-identify` [2] | Chạm "Không phải tôi (Quét lại)" | — |
| `kiosk-priority` [5] | `symptom-who` [7] | Chạm "Tiếp tục" | Xác nhận diện ưu tiên (tự động hoặc tự khai) |
| `kiosk-priority` [5] | `kiosk-confirm-identity` [4] | Chạm "Quay lại" | — |
| `room-suggested` [12] | `hi-checking` [13] | Chạm "Đúng phòng này" | Quay về từ `symptom-routing`, chuyển sang `hi-entitlement` |
| `hi-entitlement` [15] | `ticket-printed` [6] | Chạm "Tôi đã hiểu (In phiếu)" | Diện BHYT còn hạn (không thu phí đầu buổi) và máy in tốt |
| `hi-entitlement` [15] | `ticket-provisional` [38] | Tự động khi lệnh in thất bại | Máy in hỏng ở ca không thu phí |
| `hi-entitlement` [15] | `pay-method` [17] | Tự động sau khi chạm "Tiếp tục" | Thuộc diện phải đóng phí đầu buổi (khám dịch vụ/không BHYT) |
| `pay-qr` [18] | `ticket-printed` [6] | Ngân hàng báo đối soát thành công | Trong 3 phút và máy in hoạt động tốt |
| `ticket-printed` [6] | `kiosk-identify` [2] | Chạm "Đăng ký thêm cho người thân" | Chưa đủ 4 người trong phiên → chuyển sang `family-registration` |
| `ticket-printed` [6] | `lobby-display` [39] | Chạm "Hoàn tất" hoặc hết thời gian hiển thị | Người bệnh cầm phiếu đi theo sơ đồ tới phòng khám |

### symptom-routing

| Từ màn [#] | Đến màn [#] | Trigger | Điều kiện |
|---|---|---|---|
| `symptom-who` [7] | `symptom-body` [8] | Chọn nhóm đối tượng khám | Người lớn / Trẻ em / Phụ nữ mang thai |
| `symptom-who` [7] | `kiosk-priority` [5] | Chạm "Quay lại" | Khi gọi từ `walk-in-registration` |
| `symptom-body` [8] | `symptom-pick` [9] | Chạm vùng cơ thể đang đau | — |
| `symptom-body` [8] | `symptom-who` [7] | Chạm "Quay lại" | — |
| `symptom-pick` [9] | `room-suggested` [12] | Chọn triệu chứng chính | Triệu chứng đã rõ, không có dấu hiệu nguy hiểm |
| `symptom-pick` [9] | `symptom-followup` [10] | Chọn triệu chứng chính | Triệu chứng còn mơ hồ, cần hỏi thêm Có/Không |
| `symptom-pick` [9] | `room-suggested` [12] | Chạm "Không có mục nào khớp" | Mặc định gợi ý phòng Nội tổng hợp |
| `symptom-pick` [9] | `symptom-emergency` [11] | Chọn triệu chứng thuộc danh mục nguy hiểm | Chặn cấp số, báo điều dưỡng dẫn đi Cấp cứu |
| `symptom-pick` [9] | `symptom-body` [8] | Chạm "Quay lại" | — |
| `symptom-followup` [10] | `room-suggested` [12] | Trả lời xong câu hỏi Có/Không | Không có dấu hiệu nguy hiểm |
| `symptom-followup` [10] | `symptom-emergency` [11] | Trả lời xong câu hỏi Có/Không | Phát hiện dấu hiệu nguy hiểm cấp cứu |
| `symptom-followup` [10] | `symptom-pick` [9] | Chạm "Quay lại" | — |
| `room-suggested` [12] | `symptom-body` [8] | Chạm "Chọn lại triệu chứng" | — |
| `room-suggested` [12] | `hi-checking` [13] | Chạm "Đúng phòng này" | Trả về flow gọi để sang bước tra cứu BHYT |

### hi-entitlement

| Từ màn [#] | Đến màn [#] | Trigger | Điều kiện |
|---|---|---|---|
| `hi-checking` [13] | `hi-gateway-timeout` [16] | Quá 10 giây chờ phản hồi | Cổng giám định không trả lời hoặc lỗi mạng (`E-009`) |
| `hi-checking` [13] | `hi-card-not-yet-valid` [44] | Cổng giám định trả kết quả | Thẻ chưa tới ngày có giá trị sử dụng (`E-005`) |
| `hi-checking` [13] | `hi-card-expired` [45] | Cổng giám định trả kết quả | Thẻ hết hạn hoặc tạm dừng giá trị (`E-006`) |
| `hi-checking` [13] | `hi-identity-mismatch` [46] | Cổng giám định trả kết quả | Thông tin nhân thân trên thẻ không khớp giấy tờ (`E-007`) |
| `hi-checking` [13] | `hi-entitlement` [15] | Cổng giám định trả kết quả | Thẻ còn hạn và đúng nơi đăng ký KCB ban đầu |
| `hi-checking` [13] | `hi-entitlement` [15] | Kênh BHXH trả mã phiếu chuyển điện tử | Khác nơi ĐK ban đầu nhưng có phiếu chuyển điện tử ≤ 10 ngày làm việc (Nhánh C1) |
| `hi-checking` [13] | `hi-referral-ask` [14] | Kênh BHXH không trả kết quả | Khác nơi ĐK ban đầu và không tra được phiếu chuyển điện tử (`E-008`) |
| `hi-referral-ask` [14] | `hi-pending` [16b] | Chạm "Không có bản giấy" | Tiếp tục đăng ký và xác minh BHYT tại quầy (C3) |
| `hi-referral-ask` [14] | `kiosk-handoff-to-desk` [53] | Chạm "Có giấy chuyển bản giấy" | In phiếu dãy ưu tiên `CT-xxx`, báo lý do chuyển quầy đối chiếu bản gốc (Nhánh C2) |
| `kiosk-handoff-to-desk` [53] | `desk-case-queue` [40] | Tự động sau khi hiện xong màn báo lý do | Áp dụng cho mọi ca chuyển quầy từ `hi-entitlement` |
| `hi-card-not-yet-valid` [44] | `pay-method` [17] | Chạm "Khám theo diện dịch vụ" | Chuyển sang diện thu phí đầu buổi |
| `hi-card-not-yet-valid` [44] | `kiosk-handoff-to-desk` [53] | Chạm "Ra quầy để được tư vấn" | Báo lý do thẻ chưa tới ngày hưởng, chuyển ca về quầy tiếp đón |
| `hi-card-expired` [45] | `pay-method` [17] | Chạm "Khám dịch vụ (Xác minh thẻ sau)" | Chuyển sang diện thu phí kèm cờ xác minh |
| `hi-card-expired` [45] | `kiosk-handoff-to-desk` [53] | Chạm "Ra quầy tiếp đón" | Báo lý do thẻ hết hạn, chuyển ca về quầy tiếp đón hướng dẫn |
| `hi-identity-mismatch` [46] | `kiosk-handoff-to-desk` [53] | Chạm "Đã hiểu, ra quầy tiếp đón" | Báo lý do lệch nhân thân, bắt buộc nhân viên kiểm tra giấy tờ gốc (`BR-007`) |
| `hi-entitlement` [15] | `ticket-printed` [6] | Chạm "Tôi đã hiểu" | Khi gọi từ `walk-in-registration` (diện BHYT không thu phí đầu buổi) |
| `hi-entitlement` [15] | `family-add-or-finish` [21] | Chạm "Tôi đã hiểu" | Khi gọi từ `family-registration` |
| `hi-entitlement` [15] | `web-slot-pick` [27] | Chạm "Tiếp tục" | Khi gọi từ `web-booking`; chuyển sang chọn ngày/giờ theo phòng vừa xác định |
| `hi-gateway-timeout` [16] | `(màn in phiếu của flow gọi nó)` | Chạm "Tôi đã hiểu" | Vẫn cấp số bình thường kèm cờ "cần xác minh lại quyền lợi BHYT tại quầy" — KHÔNG phải phiếu tạm `ticket-provisional` |

### payment

| Từ màn [#] | Đến màn [#] | Trigger | Điều kiện |
|---|---|---|---|
| `pay-method` [17] | `pay-qr` [18] | Chạm "Quét mã QR ngân hàng" | Sinh mã QR động theo bảng giá bệnh viện |
| `pay-method` [17] | `kiosk-handoff-to-desk` [53] | Chạm "Đóng tiền mặt tại quầy" | Báo lý do "Cần đóng tiền mặt tại quầy thu ngân", in phiếu chuyển quầy kèm mã vạch (mang trạng thái "Chờ thu ngân kích hoạt" — `FR-018`) |
| `pay-method` [17] | `hi-entitlement` [15] | Chạm "Quay lại" | — |
| `pay-qr` [18] | `ticket-printed` [6] | Ngân hàng báo đã nhận tiền | Trong vòng 3 phút và máy in hoạt động tốt (luồng đơn) |
| `pay-qr` [18] | `family-tickets-printed` [23] | Ngân hàng báo đã nhận tiền | Trong vòng 3 phút và máy in hoạt động tốt (luồng gia đình) |
| `pay-qr` [18] | `print-error-paid` [47] | Máy in báo lỗi/kẹt giấy sau khi tiền đã về | Đã thu tiền thành công nhưng không in được phiếu (`E-010`) |
| `pay-qr` [18] | `pay-timeout` [19] | Hết 3 phút đếm ngược | Chưa nhận được tín hiệu đối soát từ ngân hàng (`E-001`) |
| `pay-qr` [18] | `pay-method` [17] | Chạm "Đổi cách thanh toán" | — |
| `pay-qr` [18] | `ticket-provisional` [38] | Mã QR không hiện được do mất mạng | Chuyển sang offline-fallback, in phiếu tạm hoặc hiện mã tra cứu |
| `pay-timeout` [19] | `pay-qr` [18] | Chạm "Tạo mã QR mới" | Giữ nguyên dữ liệu đăng ký, thử thanh toán lại |
| `pay-timeout` [19] | `kiosk-handoff-to-desk` [53] | Chạm "Chuyển sang đóng tiền mặt tại quầy" | Báo lý do "Cần đóng tiền mặt tại quầy thu ngân", in phiếu chuyển quầy kèm mã vạch (mang trạng thái chờ thu ngân kích hoạt) |
| `print-error-paid` [47] | `kiosk-handoff-to-desk` [53] | Chạm "Ra quầy nhận phiếu in lại" | Báo lý do "Máy in lỗi, tiền đã thu không mất", in phiếu chuyển quầy kèm mã vạch + mã giao dịch để nhân viên in lại (`E-010`) |
| `kiosk-handoff-to-desk` [53] | `desk-case-queue` [40] | Tự động sau khi hiện xong màn báo lý do | Áp dụng cho mọi ca ra quầy từ `payment` (đóng tiền mặt, chuyển từ timeout, lỗi in sau khi đã thu tiền) |

### family-registration

| Từ màn [#] | Đến màn [#] | Trigger | Điều kiện |
|---|---|---|---|
| `kiosk-identify` [2] | `family-person-confirm` [20] | Quét hoặc nhập xong giấy tờ người thân | Đọc được thông tin người thân thứ N |
| `family-person-confirm` [20] | `symptom-who` [7] | Chạm "Đúng người này" | Dù có tích "Người bệnh đang chờ ngoài xe/vắng mặt" hay không — người đăng ký hộ vẫn trả lời triệu chứng/BHYT thay, được xếp phòng và cấp STT đầy đủ ngay (`BR-017`) |
| `family-person-confirm` [20] | `kiosk-identify` [2] | Chạm "Quét nhầm, quét lại" | Không làm mất danh sách người thân đã nhập trước đó |
| `hi-entitlement` [15] | `family-add-or-finish` [21] | Xác nhận xong quyền lợi của người hiện tại | Quay về từ flow con `hi-entitlement` (chỉ áp dụng người có mặt) |
| `family-add-or-finish` [21] | `kiosk-identify` [2] | Chạm "Thêm người thân nữa" | Số người trong phiên < 4 |
| `family-add-or-finish` [21] | `family-summary` [22] | Chạm "Thêm người thân nữa" khi đã đủ 4 người | Hiện thông báo `E-012` (tối đa 4 người/phiên) và chuyển sang tổng hợp |
| `family-add-or-finish` [21] | `family-summary` [22] | Chạm "Kết thúc thêm người" | — |
| `family-summary` [22] | `family-person-confirm` [20] | Chạm "Sửa" tại một dòng thành viên | Cho phép chỉnh lại triệu chứng/phòng của thành viên đó |
| `family-summary` [22] | `pay-method` [17] | Chạm "Xác nhận và In tất cả" | Trong nhóm có ít nhất 1 người thuộc diện thu phí đầu buổi |
| `family-summary` [22] | `family-tickets-printed` [23] | Chạm "Xác nhận và In tất cả" | Tất cả thành viên đều thuộc diện BHYT chi trả đầu buổi |
| `family-tickets-printed` [23] | `lobby-display` [39] | Chạm "Hoàn tất" hoặc hết thời gian chờ | Nhận đủ các phiếu riêng biệt cho từng người, kể cả người đăng ký hộ vắng mặt lúc đăng ký — phiếu của người đó không khác gì phiếu người có mặt |

### web-booking

| Từ màn [#] | Đến màn [#] | Trigger | Điều kiện |
|---|---|---|---|
| `web-login` [24] | `web-patient-pick` [25] | Bấm "Đăng nhập" | Đúng số định danh và mật khẩu |
| `web-login` [24] | `web-login` [24] | Bấm "Đăng nhập" | Sai mật khẩu, còn dưới 5 lần liên tiếp |
| `web-login` [24] | `web-login-locked` [54] | Bấm "Đăng nhập" | Sai mật khẩu đúng lần thứ 5 liên tiếp |
| `web-login-locked` [54] | `web-login` [24] | Hết 15 phút khóa | Tự động mở lại, cho nhập lại |
| `web-login` [24] | `web-register` [48] | Bấm "Đăng ký tài khoản mới" | Chưa có tài khoản trên cổng web |
| `web-register` [48] | `web-patient-pick` [25] | Bấm "Hoàn tất đăng ký" | Số định danh 12 số hợp lệ và đã tích ô đồng ý xử lý DLCN (`FR-023`) |
| `web-register` [48] | `web-login` [24] | Bấm "Đã có tài khoản? Đăng nhập" | — |
| `web-patient-pick` [25] | `symptom-who` [7] | Chọn một hồ sơ người khám đã lưu | Chuyển sang chọn triệu chứng/chuyên khoa và kiểm tra BHYT TRƯỚC khi chọn ngày giờ |
| `web-patient-pick` [25] | `web-relative-add` [26] | Bấm "Thêm hồ sơ người thân" | — |
| `web-patient-pick` [25] | `web-booking-list` [30] | Bấm "Lịch hẹn của tôi" | — |
| `web-relative-add` [26] | `symptom-who` [7] | Bấm "Lưu hồ sơ" | Hợp lệ; nếu < 16 tuổi phải tích xác nhận của cha mẹ/người giám hộ (`BR-014`) |
| `web-relative-add` [26] | `web-patient-pick` [25] | Bấm "Quay lại" | — |
| `web-slot-pick` [27] | `web-patient-pick` [25] | Bấm "Quay lại" | — |
| `web-slot-pick` [27] | `web-booking-conflict` [29] | Chọn ngày, khung giờ và hình thức khám | Trùng lịch cùng ngày hoặc vượt hạn mức (`E-004`: >1 lịch BHYT hoặc >2 lịch dịch vụ) |
| `web-slot-pick` [27] | `web-booking-confirm` [28] | Chọn ngày, khung giờ và hình thức khám | Trong hạn mức và chọn diện Khám BHYT (giữ chỗ, quyết toán tại viện) |
| `web-slot-pick` [27] | `web-pay-qr` [50] | Chọn ngày, khung giờ và hình thức khám | Trong hạn mức và chọn diện Khám dịch vụ (cần thanh toán giữ chỗ 10 phút) |
| `web-pay-qr` [50] | `web-booking-confirm` [28] | Ngân hàng báo thanh toán thành công | Trong thời hạn 10 phút giữ chỗ (`FR-026`) |
| `web-pay-qr` [50] | `web-pay-timeout` [51] | Hết 10 phút đếm ngược | Chưa hoàn tất thanh toán → tự động hủy lịch tạm, nhả khung giờ (`BR-011`) |
| `web-pay-timeout` [51] | `web-slot-pick` [27] | Bấm "Chọn lại khung giờ" | — |
| `web-booking-conflict` [29] | `web-slot-pick` [27] | Bấm "Đổi sang khung giờ khác" | Không tạo bản ghi lịch hẹn trùng |
| `web-booking-conflict` [29] | `web-booking-list` [30] | Bấm "Xem lịch hẹn đã đặt" | — |
| `web-booking-confirm` [28] | `web-booking-list` [30] | Bấm "Xem danh sách lịch hẹn" | — |
| `web-booking-confirm` [28] | `web-patient-pick` [25] | Bấm "Quay về trang chủ" | — |
| `web-booking-list` [30] | `web-cancel-refund` [31] | Bấm "Hủy lịch hẹn" | Trên một lịch hẹn đang ở trạng thái "Đã xác nhận" |
| `web-booking-list` [30] | `web-privacy-withdraw` [49] | Bấm "Quyền riêng tư & Rút lại đồng ý dữ liệu" | Theo `FR-023` và `FR-037` |
| `web-booking-list` [30] | `web-patient-pick` [25] | Bấm "Quay về trang chủ" | — |
| `web-cancel-refund` [31] | `web-booking-list` [30] | Bấm "Xác nhận hủy lịch" | Nếu trước giờ hẹn ≥ 12h → chuyển sang "Chờ duyệt hoàn"; nếu < 12h → hủy không hoàn phí |
| `web-cancel-refund` [31] | `web-booking-list` [30] | Bấm "Quay lại (Không hủy)" | — |
| `web-privacy-withdraw` [49] | `web-login` [24] | Bấm "Xác nhận rút lại đồng ý" | Thu hồi quyền xử lý dữ liệu và đăng xuất tài khoản |
| `web-privacy-withdraw` [49] | `web-booking-list` [30] | Bấm "Quay lại" | — |
| `web-booking-list` [30] | `checkin-scan` [32] | Tới ngày khám, mang mã QR ra ki-ốt sảnh viện | Chuyển tiếp từ điện thoại sang ki-ốt |

### appointment-checkin

| Từ màn [#] | Đến màn [#] | Trigger | Điều kiện |
|---|---|---|---|
| `checkin-scan` [32] | `checkin-confirm` [33] | Quét mã QR lịch hẹn hoặc nhập mã hẹn | Tìm thấy lịch hẹn đang ở trạng thái "Đã xác nhận" |
| `checkin-scan` [32] | `checkin-notfound` [35] | Quét mã QR hoặc nhập mã hẹn | Không tìm thấy mã hẹn hoặc lịch hẹn đã bị hủy |
| `checkin-scan` [32] | `kiosk-welcome` [1] | Chạm "Quay lại" | — |
| `checkin-confirm` [33] | `hi-checking` [13] | Chạm "Đúng thông tin, Check-in" | Tra cứu lại giá trị sử dụng thẻ BHYT tại thời điểm khám (`FR-028`) |
| `checkin-confirm` [33] | `checkin-scan` [32] | Chạm "Quay lại" | — |
| `hi-entitlement` [15] | `ticket-printed` [6] | Hoàn tất kiểm tra thẻ hợp lệ | Đến sớm, đúng giờ hoặc trễ ≤ 20 phút so với giờ hẹn |
| `hi-entitlement` [15] | `checkin-late` [34] | Hoàn tất kiểm tra thẻ hợp lệ | Đến trễ > 20 phút so với giờ hẹn (`E-002`, `BR-012`) |
| `checkin-late` [34] | `ticket-printed` [6] | Chạm "Tôi đã hiểu, Nhận số khám mới" | Hủy ưu tiên giờ hẹn, bảo lưu tiền đã đóng, in số thứ tự vãng lai mới |
| `checkin-notfound` [35] | `kiosk-identify` [2] | Chạm "Chuyển sang đăng ký khám vãng lai" | — |
| `checkin-notfound` [35] | `help-requested` [36] | Chạm "Gọi điều dưỡng hỗ trợ" | — |
| `ticket-printed` [6] | `lobby-display` [39] | Chạm "Hoàn tất" | — |

### help-and-resume

| Từ màn [#] | Đến màn [#] | Trigger | Điều kiện |
|---|---|---|---|
| `(bất kỳ màn ki-ốt)` | `kiosk-idle-warning` [52] | Dừng lâu không có thao tác tại bất kỳ bước ki-ốt nào | Cảnh báo trước khi xóa phiên (`BR-021`, `URD 2.1.7`) |
| `kiosk-idle-warning` [52] | `(màn đang thao tác dở)` | Chạm "Cần thêm thời gian" | Gia hạn phiên, quay về ĐÚNG màn đang thao tác dở của flow đang chạy — KHÔNG ép về `kiosk-identify` |
| `kiosk-idle-warning` [52] | `kiosk-welcome` [1] | Không có phản hồi sau cảnh báo gia hạn | Xóa sạch dữ liệu tạm của phiên, quay về màn hình chào |
| `kiosk-idle-warning` [52] | `help-requested` [36] | Chạm "Gọi điều dưỡng hỗ trợ" | — |
| `(bất kỳ màn ki-ốt)` | `help-requested` [36] | Chạm nút "Gọi điều dưỡng hỗ trợ" (có mặt ở mọi màn ki-ốt) | Giữ nguyên toàn bộ dữ liệu đã nhập trong phiên |
| `help-requested` [36] | `(màn đang thao tác dở)` | Điều dưỡng hướng dẫn xong, chạm "Tiếp tục" | Quay lại đúng bước đang dở của flow đang chạy (~90% số ca theo `USC-15`) — KHÔNG ép về `kiosk-identify` |
| `help-requested` [36] | `help-staff-mode` [37] | Điều dưỡng nhập mã PIN nhân viên | Ki-ốt gặp lỗi hoặc thẻ không đọc được |
| `help-requested` [36] | `kiosk-handoff-to-desk` [53] | Điều dưỡng xác định không có giấy tờ hoặc không tìm thấy hồ sơ | Khác bản chất với lỗi kỹ thuật ki-ốt — cần nhân viên quầy xác minh thủ công hoặc tạo hồ sơ mới |
| `help-staff-mode` [37] | `(màn đang thao tác dở)` | Điều dưỡng gỡ xong lỗi tại ki-ốt | Quay lại bước đang dở để người bệnh tiếp tục |
| `help-staff-mode` [37] | `kiosk-handoff-to-desk` [53] | Điều dưỡng bấm "Chuyển ca về quầy tiếp đón" | Không gỡ được tại ki-ốt (~10% số ca); báo lý do + in phiếu chuyển quầy kèm mã vạch trước khi vào `desk-case-queue` |
| `kiosk-handoff-to-desk` [53] | `desk-case-queue` [40] | Tự động sau khi hiện xong màn báo lý do | Đẩy kèm dữ liệu ki-ốt đã đọc |

### offline-fallback

| Từ màn [#] | Đến màn [#] | Trigger | Điều kiện |
|---|---|---|---|
| `hi-checking` [13] | `ticket-provisional` [38] | Mất mạng Internet hoặc mất điện lưới (UPS chạy) | Ki-ốt lưu đệm cục bộ mã hóa và in phiếu tạm (hoặc hiện mã tra cứu nếu máy in hỏng) (`E-009`, `E-011`) |
| `ticket-provisional` [38] | `desk-case-queue` [40] | Người bệnh cầm phiếu tạm/mã tra cứu sang quầy | Đồng bộ tự động về quầy ngay khi có mạng trở lại (`FR-030`, `FR-031`) |

### wayfinding-and-call

| Từ màn [#] | Đến màn [#] | Trigger | Điều kiện |
|---|---|---|---|
| `lobby-display` [39] | `desk-case-queue` [40] | Loa và màn hình gọi 2 lần (cách nhau 60s) nhưng người bệnh vắng mặt | Phiếu chuyển sang trạng thái "Qua lượt" (`BR-018`); người bệnh tới quầy xin dời lượt |

### desk-exceptions

| Từ màn [#] | Đến màn [#] | Trigger | Điều kiện |
|---|---|---|---|
| `desk-case-queue` [40] | `desk-case-detail` [41] | Nhân viên chọn mở một ca hoặc quét mã vạch trên phiếu | Hiển thị dữ liệu thẻ ki-ốt đã đọc được (`FR-032`) |
| `desk-case-detail` [41] | `desk-duplicate-check` [42] | Nhân viên hoàn tất xử lý nghiệp vụ và bấm "Kiểm trùng & Kích hoạt" | Áp dụng cho cả 6 loại ca: (1) nhập mã phiếu chuyển giấy hợp lệ hoặc chuyển sang Thông cấp nếu phiếu quá hạn 10 ngày, (2) thu tiền mặt, (3) xác minh thẻ lỗi `E-005..007`, (4) khớp phiếu tạm ngoại tuyến, (5) dời lượt gọi nhỡ (áp dụng cho mọi bệnh nhân bị "Qua lượt", kể cả người thân đăng ký hộ vắng mặt — `BR-018`), (6) không có giấy tờ hoặc không tìm thấy hồ sơ — nhân viên xác minh thủ công hoặc tạo hồ sơ mới |
| `desk-case-detail` [41] | `desk-case-queue` [40] | Nhân viên bấm "Quay lại danh sách" | — |
| `desk-duplicate-check` [42] | `desk-activated` [43] | Bấm "Xác nhận kích hoạt phiếu" | Không có hồ sơ trùng, hoặc đã gộp/chọn đúng hồ sơ duy nhất (`FR-038`, `US-018`) |
| `desk-duplicate-check` [42] | `desk-case-detail` [41] | Bấm "Quay lại" | — |
| `desk-activated` [43] | `lobby-display` [39] | Giao phiếu đã kích hoạt cho người bệnh | Người bệnh quay lại khu chờ phòng khám (`T10` hội tụ về `T8`) |
| `desk-activated` [43] | `desk-case-queue` [40] | Nhân viên bấm "Xử lý ca tiếp theo" | — |

## 4. Câu hỏi mở

- [ ] OQ-1 (tham chiếu `spec#OQ-13`): Ngưỡng thời gian cụ thể để ki-ốt hiện màn cảnh báo `kiosk-idle-warning [52]` ("Cô/bác có cần thêm thời gian không?") và tự gợi ý trợ giúp `help-requested [36]` là bao nhiêu giây sau vòng đánh giá thử nghiệm đầu tiên? Task Analysis và URD Mục 2.1.7 đã bác bỏ mốc 60 giây cứng vì nhóm `UG-01` thao tác chậm.
- [ ] OQ-2: Tập yêu cầu **N-01 đến N-14** mà `B1_Task_Analysis_v1.1 (1).md` truy vết tới chưa có bảng định nghĩa riêng trong `docs/` — cần xác nhận ánh xạ 1:1 giữa `N-01..N-14` và `UN-01..UN-14` trong `kiosk-registration-urd.md`.
- [ ] OQ-3: `B1_Task_Analysis_v1.1 (1).md` có tham chiếu tới "Section 7.1" và "Section 7.2" trong khi mục lục chỉ đánh số tới Section 6.
- [ ] OQ-4 (tham chiếu `spec#OQ-1` đến `spec#OQ-12`): Nội dung phiếu in 2 vùng (`FR-kiosk-registration-021`, `BR-019` — không in lý do khám, tên khoa chỉ định, mức hưởng, số điện thoại) cần được phòng Tài chính kế toán bệnh viện xác nhận lần cuối xem có vướng quy định mẫu chứng từ viện phí nội bộ nào không.
- [ ] OQ-5: Luồng "Quên mật khẩu" tại `web-login [24]` chưa có trong bất kỳ tài liệu nguồn nào (brainstorm/URD/SRS) — cần xác nhận có bổ sung kênh đặt lại mật khẩu (SMS OTP hay email) hay giữ nguyên chỉ liên hệ tổng đài/quầy khi quên.
- [ ] OQ-6: Khi UPS cạn hoàn toàn (ki-ốt tắt máy), người bệnh không còn cách nào dùng ki-ốt để lấy phiếu tạm hay mã tra cứu — đây là tình huống ngoài phạm vi hệ thống (cần quy trình giấy viết tay tại quầy do nhân viên xử lý). Cần xác nhận quy trình dự phòng thủ công này đã có ở đâu ngoài hệ thống hay chưa.
- [ ] OQ-7: Trường hợp ngân hàng xác nhận thanh toán **sau khi** mã QR đã hết hạn (`pay-timeout [19]` hoặc `web-pay-timeout [51]`) hoặc phiên đã bị xóa — tiền đã trừ của người bệnh nhưng đăng ký/lịch hẹn đã bị coi là hủy. Cần xác nhận quy trình đối soát và hoàn tiền cho ca này (ai phát hiện, hoàn trong bao lâu) — chưa có trong brainstorm/SRS.

## Nguồn

- [[docs/kiosk-registration/srs/kiosk-registration-spec.md|SRS spec]] — 39 FR, 14 NFR, 22 BR, 12 mã lỗi Error Matrix
- [[docs/kiosk-registration/srs/kiosk-registration-states.md|SRS states]] — sơ đồ trạng thái Lịch hẹn, Phiếu khám, Giao dịch thanh toán
- [[docs/kiosk-registration/srs/kiosk-registration-flows.md|SRS flows]] — 3 sequence diagrams Luồng A, B, C
- [[docs/kiosk-registration/kiosk-registration-urd.md|URD]] — nhóm người dùng, kịch bản tác vụ, tiêu chí khả dụng
- [[docs/kiosk-registration/usecases/kiosk-registration-usecase-index.md|Use case index]] — 8 use case và ma trận truy vết
- `B1_Task_Analysis_v1.1 (1).md` — phân tích tác vụ T1 đến T10
- `B1_User_scenarios.md` — 7 kịch bản người dùng
