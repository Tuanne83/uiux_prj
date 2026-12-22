---
type: srs
feature: kiosk-registration
status: draft
updated: 2026-12-19
links:
  - docs/kiosk-registration/kiosk-registration-urd.md
  - docs/kiosk-registration/brainstorms/kiosk-web-registration.md
  - docs/_shared/project-profile.md
---

# kiosk-registration — Software Requirements Specification

## 1. Scope

Đặc tả hệ thống tiếp đón và đăng ký khám bệnh tự phục vụ tại Bệnh viện Đa khoa Huyện miền núi phía Bắc, gồm ba giao diện: ki-ốt cảm ứng đặt tại sảnh, cổng web đặt lịch trước, và màn hình tiếp nhận ngoại lệ của nhân viên tiếp đón.

Hệ thống dùng **một lớp hàng đợi duy nhất** — số thứ tự ki-ốt cấp ra chính là số khám tại phòng khám, không có số tiếp đón riêng.

**Trong phạm vi:** nhận diện người bệnh qua ba loại giấy tờ · tra cứu thẻ bảo hiểm y tế · đối chiếu nơi đăng ký khám ban đầu và phiếu chuyển cơ sở · nhận diện diện ưu tiên · định tuyến phòng khám theo triệu chứng · thu tiền công khám đầu buổi · cấp số và in phiếu · đặt lịch và check-in qua web · chế độ hoạt động khi mất mạng · màn hình xử lý ngoại lệ của nhân viên · liên thông hồ sơ bệnh án điện tử.

**Ngoài phạm vi:** luồng cấp cứu (người bệnh đi thẳng khoa Cấp cứu, ki-ốt chỉ hiển thị biển chỉ dẫn tĩnh) · khám sức khỏe định kỳ, khám tuyển dụng, tiêm chủng · thu viện phí nội trú và quyết toán ra viện · cấp và ký phiếu chuyển cơ sở đi cấp trên (việc của bác sĩ trên hệ thống quản lý bệnh viện) · màn hình nghiệp vụ của bác sĩ trong phòng khám.

## 2. Actors & Stakeholders

| Actor | Loại | Mục tiêu | Trong scope? |
|---|---|---|---|
| Người bệnh | người | Lấy được số khám đúng phòng, đúng quyền lợi bảo hiểm, trong một lần thao tác | Có |
| Người nhà đăng ký hộ | người | Đăng ký cho nhiều người thân trong một phiên, kể cả người đang vắng mặt | Có |
| Nhân viên tiếp đón | người | Xử lý ca ki-ốt không giải quyết được, tiếp tục từ dữ liệu ki-ốt đã đọc | Có |
| Điều dưỡng hướng dẫn sảnh | người | Gỡ ca kẹt tại ki-ốt, phân luồng người bệnh | Có |
| Ki-ốt tự phục vụ | hệ thống | Đọc giấy tờ, tra cứu, cấp số, in phiếu | Có |
| Cổng web đặt lịch | hệ thống | Nhận đặt lịch trước và cấp mã hẹn | Có |
| Cổng tiếp nhận dữ liệu giám định BHYT | ngoài | Trả thông tin thẻ, nơi đăng ký ban đầu, giá trị sử dụng, mức hưởng | Có |
| Kênh tra cứu phiếu chuyển của BHXH | ngoài | Trả mã phiếu chuyển điện tử còn hiệu lực | Có — phụ thuộc OQ-9 |
| Hệ thống quản lý bệnh viện và hồ sơ bệnh án điện tử | ngoài | Nhận hồ sơ đăng ký, xuất dữ liệu giám định | Có |
| Phần mềm quản lý viện phí và hóa đơn điện tử | ngoài | Nhận dữ liệu thu tiền, phát hành hóa đơn | Có |
| Ngân hàng cung cấp mã QR động | ngoài | Xử lý và đối soát thanh toán | Có |
| Hệ thống loa gọi số tại khu chờ | ngoài | Phát số thứ tự | Có |
| Lãnh đạo bệnh viện | người | Xem số liệu phân luồng và thời gian chờ | Không — thuộc P2 báo cáo |
| Phòng Tài chính kế toán | người | Duyệt yêu cầu hoàn tiền | Có |

## 3. Functional Requirements (FR)

> Ký hiệu nguồn: `BS` = brainstorm `kiosk-web-registration.md` · `URD` = `kiosk-registration-urd.md`.

### 3.1 Nhận diện và tra cứu thẻ

| ID | Title | Description | Priority | Verify by | Source |
|---|---|---|---|---|---|
| FR-kiosk-registration-001 | Đọc chip thẻ căn cước | Khi người bệnh đặt thẻ căn cước vào đầu đọc, hệ thống phải đọc số định danh cá nhân, họ tên, ngày sinh và giới tính từ chip | P0 | demo | BS Mục 4 P0 · URD UN-02 |
| FR-kiosk-registration-002 | Quét mã QR thẻ bảo hiểm điện tử | Khi người bệnh đưa mã QR trên VssID hoặc VNeID vào máy quét, hệ thống phải đọc được mã thẻ bảo hiểm y tế | P0 | demo | BS Mục 4 P0 · CV 168/BHXH-QLT |
| FR-kiosk-registration-003 | Quét mã vạch thẻ bảo hiểm bản giấy | Khi người bệnh đưa mặt có mã vạch của thẻ bảo hiểm giấy vào máy quét, hệ thống phải đọc được mã thẻ | P0 | demo | BS Mục 4 P0 · URD UN-02 |
| FR-kiosk-registration-004 | Nhập tay mã số bảo hiểm | Nếu cả ba cách đọc tự động đều không thành công, thì hệ thống phải cho phép nhập tay mã số bảo hiểm y tế | P0 | test | BS Mục 4 P0 |
| FR-kiosk-registration-005 | Tra cứu Cổng giám định bảo hiểm | Sau khi nhận diện được người bệnh, hệ thống phải tra cứu Cổng tiếp nhận dữ liệu giám định để lấy mã thẻ, họ tên, ngày sinh, giới tính, mã nơi đăng ký khám ban đầu, giá trị sử dụng và mức hưởng | P0 | test | BS Mục 4 P0 |
| FR-kiosk-registration-006 | Phân loại tình trạng giá trị thẻ | Hệ thống phải phân tình trạng thẻ thành ba nhóm: đang có giá trị · chưa tới ngày có giá trị · hết hạn hoặc tạm dừng, mỗi nhóm đi một hướng xử lý riêng | P0 | test | BS D11 |

### 3.2 Đối chiếu nơi đăng ký ban đầu và phiếu chuyển

| ID | Title | Description | Priority | Verify by | Source |
|---|---|---|---|---|---|
| FR-kiosk-registration-007 | So mã nơi đăng ký ban đầu | Sau khi tra cứu thẻ, hệ thống phải so mã nơi đăng ký khám ban đầu với mã cơ sở của bệnh viện và ghi nhận diện tương ứng | P0 | test | BS D9 · TT 01/2025/TT-BYT |
| FR-kiosk-registration-008 | Tra cứu phiếu chuyển điện tử | Khi mã nơi đăng ký ban đầu khác mã cơ sở, hệ thống phải tra cứu phiếu chuyển điện tử trên kênh của BHXH theo số định danh cá nhân và ghi mã phiếu còn hiệu lực vào hồ sơ khám | P0 | test | BS Luồng C1 — **phụ thuộc OQ-9** |
| FR-kiosk-registration-009 | Xử lý phiếu chuyển bản giấy | Nếu không tra được phiếu điện tử, thì hệ thống phải hỏi người bệnh có bản giấy không; có thì in phiếu thuộc dãy ưu tiên `CT-xxx` và hướng dẫn tới quầy đối chiếu bản gốc | P0 | demo | BS Luồng C2 |
| FR-kiosk-registration-010 | Cấp số theo diện thông cấp | Nếu không có phiếu chuyển dưới bất kỳ dạng nào, thì hệ thống phải vẫn cấp số khám theo diện thông cấp, hiển thị quyền lợi được hưởng trước khi in phiếu, và ghi diện "Thông cấp" vào hồ sơ giám định | P0 | test | BS Luồng C3 · NĐ 188/2025/NĐ-CP |

### 3.3 Nhận diện diện ưu tiên

| ID | Title | Description | Priority | Verify by | Source |
|---|---|---|---|---|---|
| FR-kiosk-registration-011 | Nhận diện ưu tiên theo tuổi | Hệ thống phải tự nhận diện người dưới 6 tuổi và người từ đủ 75 tuổi từ ngày sinh trả về, rồi cấp số thuộc dãy `UT-xxx` mà không yêu cầu khai thêm | P0 | test | BS D12 · Luật 15/2023/QH15 · URD UN-03 |
| FR-kiosk-registration-012 | Tự khai diện ưu tiên | Hệ thống phải cho người bệnh tự khai diện thai sản, khuyết tật nặng, khuyết tật đặc biệt nặng, người có công; cấp `UT-xxx` kèm cờ chờ xác minh tại quầy | P0 | demo | BS D12 |

### 3.4 Định tuyến phòng khám

| ID | Title | Description | Priority | Verify by | Source |
|---|---|---|---|---|---|
| FR-kiosk-registration-013 | Chọn triệu chứng bằng hình ảnh | Hệ thống phải cho người bệnh chạm chọn vùng cơ thể hoặc triệu chứng qua hình minh họa, không bắt đọc hay chọn tên khoa chuyên môn | P0 | demo | BS Mục 4 P0 · URD UN-01 |
| FR-kiosk-registration-014 | Gợi ý phòng khám | Khi người bệnh chọn xong triệu chứng, hệ thống phải gợi ý phòng khám tương ứng và cho người bệnh xác nhận | P0 | test | BS Luồng A bước 5 |
| FR-kiosk-registration-015 | Gọi điều dưỡng hỗ trợ | Hệ thống phải có nút gọi điều dưỡng hỗ trợ hiển thị ở mọi bước thao tác | P1 | demo | BS Mục 6.5 · URD UN-12 |

### 3.5 Thu tiền công khám đầu buổi

| ID | Title | Description | Priority | Verify by | Source |
|---|---|---|---|---|---|
| FR-kiosk-registration-016 | Xác định diện thu phí | Hệ thống phải xác định có thu tiền công khám đầu buổi hay không theo tình trạng thẻ và hình thức khám, lấy giá từ bảng giá của bệnh viện chứ không gán cứng | P0 | test | BS D3 · TT 21/2024/TT-BYT |
| FR-kiosk-registration-017 | Thanh toán bằng mã QR động | Khi người bệnh chọn trả bằng mã QR, hệ thống phải hiển thị mã QR động và chờ đối soát tối đa 3 phút | P0 | test | BS D4 |
| FR-kiosk-registration-018 | Chọn đóng tiền mặt tại quầy | Khi người bệnh chọn đóng tiền mặt, hệ thống phải in phiếu giữ số ở trạng thái "Chờ thu ngân kích hoạt" để người bệnh không phải khai lại thông tin tại quầy | P0 | demo | BS D4 · URD UN-13 |
| FR-kiosk-registration-019 | Ghi nhận thời điểm thu tiền | Khi đối soát thanh toán thành công, hệ thống phải ghi thời điểm thu tiền và đẩy dữ liệu sang phần mềm quản lý viện phí để phát hành hóa đơn điện tử | P0 | test | BS Mục 4 P0 · NĐ 70/2025/NĐ-CP |

### 3.6 Cấp số và in phiếu

| ID | Title | Description | Priority | Verify by | Source |
|---|---|---|---|---|---|
| FR-kiosk-registration-020 | Cấp số một lớp hàng đợi | Hệ thống phải cấp số thứ tự chính là số khám tại phòng khám đó, không sinh thêm số tiếp đón riêng | P0 | test | BS Mục 5 |
| FR-kiosk-registration-021 | Bố cục và nội dung phiếu in | Hệ thống phải in phiếu theo hai vùng tách bằng một đường gấp. Vùng công khai phía trên chỉ gồm số thứ tự, in ở cỡ chữ lớn nhất tờ phiếu. Vùng riêng phía dưới in ở cỡ chữ nhỏ, gồm mã vạch mã người bệnh, mã vạch mã viện phí, họ tên, ngày sinh, giới tính, số phòng, tầng và thời gian đăng ký; số thẻ BHYT chỉ hiển thị 4 ký tự cuối. Hệ thống KHÔNG in lý do khám, khoa chỉ định, mức hưởng và số điện thoại — bốn thông tin này đã được hiển thị trên màn hình ki-ốt trước khi in và không phục vụ ai trên giấy | P0 | kiểm tra | BS Mục 6.5 · Luật 91/2025/QH15 · URD USC-06a, USC-06c |
| FR-kiosk-registration-022 | Đăng ký tiếp cho người nhà | Sau khi in phiếu, hệ thống phải cho chọn đăng ký tiếp cho người thân trong cùng phiên, tối đa 4 người | P1 | demo | BS Mục 4 P1 · URD UN-05 |

### 3.7 Cổng web đặt lịch

| ID | Title | Description | Priority | Verify by | Source |
|---|---|---|---|---|---|
| FR-kiosk-registration-023 | Đăng ký tài khoản web | Hệ thống phải cho đăng ký tài khoản bằng số định danh cá nhân, kèm xác nhận đồng ý xử lý dữ liệu cá nhân và đường dẫn rút lại đồng ý | P0 | demo | BS Mục 4 P0 · Luật 91/2025/QH15 |
| FR-kiosk-registration-024 | Thêm hồ sơ người thân | Hệ thống phải cho thêm hồ sơ người thân; hồ sơ người dưới 16 tuổi bắt buộc có xác nhận đồng ý của cha mẹ hoặc người giám hộ trước khi lưu | P0 | test | BS D13 |
| FR-kiosk-registration-025 | Đặt lịch theo khung giờ | Hệ thống phải cho chọn hồ sơ người khám, chuyên khoa hoặc triệu chứng, ngày khám và khung giờ còn trống | P0 | demo | BS Luồng B |
| FR-kiosk-registration-026 | Giữ chỗ và thanh toán trước | Khám dịch vụ thì hệ thống phải hiển thị mã QR thanh toán giữ chỗ trong 10 phút; khám bảo hiểm thì xác nhận giữ chỗ và xác thực thẻ tại viện | P0 | test | BS Luồng B bước 4 · D8 |
| FR-kiosk-registration-027 | Hủy lịch và yêu cầu hoàn tiền | Khi người bệnh hủy lịch trước giờ hẹn từ 12 tiếng trở lên, hệ thống phải chuyển yêu cầu sang trạng thái "Chờ duyệt hoàn" để phòng Tài chính kế toán duyệt | P1 | test | BS Mục 4 P1 · Mục 6.3 |

### 3.8 Check-in tại ki-ốt

| ID | Title | Description | Priority | Verify by | Source |
|---|---|---|---|---|---|
| FR-kiosk-registration-028 | Check-in bằng mã hẹn | Khi người bệnh đưa mã QR lịch hẹn vào đầu đọc, hệ thống phải kiểm tra hợp lệ, tra cứu lại giá trị sử dụng thẻ tại thời điểm khám và in ngay phiếu số thứ tự đã cấp sẵn | P0 | test | BS Luồng B bước 7 · URD UN-07 |
| FR-kiosk-registration-029 | Xử lý đến trễ quá hẹn | Nếu người bệnh check-in trễ quá 20 phút so với giờ hẹn, thì hệ thống phải hủy quyền ưu tiên giờ hẹn, bảo lưu khoản tiền đã đóng và cấp số thứ tự vãng lai mới | P1 | test | BS D6 |

### 3.9 Chế độ hoạt động khi mất mạng

| ID | Title | Description | Priority | Verify by | Source |
|---|---|---|---|---|---|
| FR-kiosk-registration-030 | Chuyển chế độ ngoại tuyến | Nếu mất kết nối mạng giữa phiên, thì hệ thống phải chuyển sang chế độ ngoại tuyến, in phiếu tạm ghi "Thanh toán và xác minh tại quầy", và lưu đệm cục bộ ở dạng mã hóa | P0 | test | BS D7 · URD UN-09 |
| FR-kiosk-registration-031 | Đồng bộ và xóa bản đệm | Khi có mạng trở lại, hệ thống phải tự gửi gói đồng bộ lên máy chủ và xóa bản đệm cục bộ ngay sau khi đồng bộ thành công | P0 | test | BS Mục 6.4 · Luật 91/2025/QH15 |

### 3.10 Màn hình tiếp nhận của nhân viên

| ID | Title | Description | Priority | Verify by | Source |
|---|---|---|---|---|---|
| FR-kiosk-registration-032 | Danh sách ca ki-ốt chuyển về | Hệ thống phải hiển thị cho nhân viên tiếp đón danh sách ca mà ki-ốt chuyển sang, kèm dữ liệu thẻ ki-ốt đã đọc được | P1 | demo | BS Mục 4 P1 · URD UN-08 |
| FR-kiosk-registration-033 | Đối chiếu phiếu chuyển bản giấy | Hệ thống phải cho nhân viên nhập mã phiếu chuyển sau khi đối chiếu bản gốc, rồi ghi diện hưởng tương ứng vào hồ sơ | P1 | test | BS Luồng C2 |
| FR-kiosk-registration-034 | Kích hoạt phiếu sau thu tiền mặt | Khi nhân viên thu ngân xác nhận đã nhận tiền mặt, hệ thống phải chuyển phiếu từ "Chờ thu ngân kích hoạt" sang trạng thái hợp lệ vào khám | P1 | test | BS Mục 6.3 |

### 3.11 Bảo vệ dữ liệu cá nhân

| ID | Title | Description | Priority | Verify by | Source |
|---|---|---|---|---|---|
| FR-kiosk-registration-035 | Che một phần thông tin trên màn hình | Hệ thống phải che bớt chữ số giữa của số định danh và số điện thoại khi hiển thị trên màn hình ki-ốt | P0 | kiểm tra | BS Mục 6.5 · Luật 91/2025/QH15 |
| FR-kiosk-registration-036 | Loa và màn hình chờ chỉ phát số | Hệ thống phải chỉ phát số thứ tự qua loa và màn hình hàng chờ, không đọc hay hiển thị họ tên đầy đủ | P0 | kiểm tra | BS Mục 6.5 · Luật 91/2025/QH15 |
| FR-kiosk-registration-037 | Thu thập và rút lại đồng ý | Hệ thống phải hiển thị thông báo xử lý dữ liệu và thu thập đồng ý tại cả ki-ốt lẫn cổng web, kèm đường dẫn rút lại đồng ý trên web | P0 | demo | BS Mục 4 P0 · Luật 91/2025/QH15 |

### 3.12 Liên thông hệ thống bệnh viện

| ID | Title | Description | Priority | Verify by | Source |
|---|---|---|---|---|---|
| FR-kiosk-registration-038 | Tạo hồ sơ theo định danh duy nhất | Mỗi lượt đăng ký phải tạo đúng một hồ sơ trong hệ thống quản lý bệnh viện theo định danh người bệnh duy nhất, không sinh hồ sơ trùng | P0 | test | BS Mục 4 P0 · TT 13/2025/TT-BYT |
| FR-kiosk-registration-039 | Xuất dữ liệu giám định | Hệ thống phải xuất dữ liệu phục vụ giám định theo chuẩn dữ liệu đầu ra hiện hành | P0 | phân tích | BS Mục 4 P0 · QĐ 130/QĐ-BYT |

## 4. Non-Functional Requirements (NFR)

> Phần lớn mục khả dụng rút trực tiếp từ tiêu chí `USC-*` của URD; giữ nguyên con số và tính chất đã chốt ở đó.

| ID | Category | Requirement | Priority | Acceptance |
|---|---|---|---|---|
| NFR-kiosk-registration-001 | availability | Ki-ốt và màn hình nhân viên khả dụng trong giờ khám 7h00–16h30 các ngày làm việc | P0 | Khung cao điểm 7h00–9h30 đạt 99,5%; ngoài cao điểm đạt 99%, đo theo tháng |
| NFR-kiosk-registration-002 | availability | Cổng web đặt lịch khả dụng cả ngày để người dân đặt lịch ngoài giờ hành chính | P1 | Đạt 99% tính theo tháng |
| NFR-kiosk-registration-003 | usability | Người bệnh cao tuổi hoặc đọc tiếng Việt hạn chế tự hoàn tất lấy số mà không cần ai chạm màn hình thay | P0 | ≥ 80% người tham gia nhóm UG-01; có điều kiện sàn 50% theo URD Mục 4.6 (URD USC-01) |
| NFR-kiosk-registration-004 | usability | Người bệnh tới đúng phòng khám được gợi ý mà không phải quay lại hỏi quầy | P0 | ≥ 90% người tham gia, đối chiếu đáp án phòng của ca mẫu (URD USC-02) |
| NFR-kiosk-registration-005 | performance | Thời gian từ lần chạm đầu đến khi cầm phiếu, diện bảo hiểm không phải thanh toán | P0 | Trung vị ≤ 90 giây (URD USC-03) |
| NFR-kiosk-registration-006 | data integrity | Không gán nhầm hồ sơ giữa các thành viên khi đăng ký hộ nhiều người | P0 | 0 hồ sơ sai trên 32 hồ sơ kiểm thử (URD USC-05) |
| NFR-kiosk-registration-007 | privacy | Người đứng sau không đọc được tên khoa nhạy cảm từ phiếu in hoặc từ màn hình ki-ốt | P0 | 0 lần trên 8 phiên, quan sát từ khoảng cách 1,5 m chếch 45 độ (URD USC-06a, USC-06b) |
| NFR-kiosk-registration-008 | correctness | Nhân viên ghi đúng diện hưởng cho ca khác nơi đăng ký ban đầu | P0 | 0 ca sai trên 12 ca mẫu (URD USC-12) |
| NFR-kiosk-registration-009 | correctness | Không người bệnh nào bị từ chối cấp số vì lý do khác nơi đăng ký ban đầu | P0 | 0 ca trên toàn bộ ca kiểm thử (URD USC-18) |
| NFR-kiosk-registration-010 | resilience | Không người bệnh nào rời ki-ốt mà không có phiếu nào trong tay khi hệ thống gặp sự cố | P0 | 0 ca trên 12 ca kiểm thử sự cố (URD USC-22) |
| NFR-kiosk-registration-011 | accessibility | Giao diện dùng được bởi người thị lực kém, người nghe kém, người không đọc được chữ và người ngồi xe lăn | P0 | WCAG 2.2 mức AA · tương phản ≥ 4,5:1 · vùng chạm ≥ 12 × 12 mm · mọi thao tác trong tầm với người ngồi xe lăn · mọi thông tin âm thanh có bản hiển thị song song (URD Mục 2.1.7) |
| NFR-kiosk-registration-012 | performance | Tra cứu Cổng giám định không làm người bệnh chờ quá lâu | P0 | Quá 10 giây thì chuyển chế độ ngoại tuyến và in phiếu tạm |
| NFR-kiosk-registration-013 | performance | Đối soát thanh toán qua mã QR phản hồi đủ nhanh để người bệnh chờ tại chỗ | P0 | Có kết quả đối soát trong 3 phút; quá hạn thì hủy giao dịch |
| NFR-kiosk-registration-014 | capacity | Phục vụ được lượng người bệnh của bệnh viện trong khung giờ cao điểm | P0 | 300–500 lượt mỗi ngày, phần lớn dồn vào 7h00–9h30 (BS Mục 2) |

## 5. Business Rules

| ID | Rule | Trigger | Implements FR | Source |
|---|---|---|---|---|
| BR-kiosk-registration-001 | Số thứ tự ki-ốt cấp ra chính là số khám tại phòng khám; không sinh số tiếp đón riêng rồi lấy số lần hai | Mọi lượt cấp số | FR-kiosk-registration-020 | BS Mục 5 |
| BR-kiosk-registration-002 | Người có thẻ đang giá trị được hưởng quyền lợi tại bệnh viện cấp cơ bản kể cả khi đăng ký ban đầu ở cơ sở khác | Sau khi tra cứu thẻ | FR-kiosk-registration-010 | NĐ 188/2025/NĐ-CP |
| BR-kiosk-registration-003 | Phiếu chuyển cơ sở có giá trị 10 ngày làm việc kể từ ngày ký; quá hạn xử lý như không có phiếu | Khi tra được phiếu chuyển | FR-kiosk-registration-008 | TT 01/2025/TT-BYT |
| BR-kiosk-registration-004 | Không có phiếu chuyển dưới bất kỳ dạng nào thì **vẫn cấp số** theo diện thông cấp, tuyệt đối không từ chối tiếp nhận | Nhánh C3 | FR-kiosk-registration-010 | BS Mục 9 Risks · NĐ 188/2025 |
| BR-kiosk-registration-005 | Thẻ chưa tới ngày có giá trị sử dụng thì báo ngày bắt đầu hưởng và chuyển sang diện thu phí | Kiểm tra giá trị thẻ | FR-kiosk-registration-006 | BS D11 |
| BR-kiosk-registration-006 | Thẻ hết hạn hoặc tạm dừng thì chuyển diện thu phí và ghi chú cần xác minh tại quầy | Kiểm tra giá trị thẻ | FR-kiosk-registration-006 | BS D11 |
| BR-kiosk-registration-007 | Thông tin nhân thân trên thẻ không khớp thì chuyển thẳng quầy tiếp đón, không tự xử lý tại ki-ốt | Kiểm tra giá trị thẻ | FR-kiosk-registration-006 | BS D11 |
| BR-kiosk-registration-008 | Người dưới 6 tuổi và người từ đủ 75 tuổi được tự động xếp dãy ưu tiên `UT-xxx` | Sau khi có ngày sinh | FR-kiosk-registration-011 | Luật 15/2023/QH15 |
| BR-kiosk-registration-009 | Diện thai sản, khuyết tật nặng, khuyết tật đặc biệt nặng và người có công do người bệnh tự khai, cấp `UT-xxx` kèm cờ chờ xác minh tại quầy | Khi người bệnh tự khai | FR-kiosk-registration-012 | Luật 15/2023/QH15 |
| BR-kiosk-registration-010 | Quá 3 phút không có tín hiệu tiền về thì hủy giao dịch, không in phiếu, quay về màn hình chờ | Đang chờ đối soát QR | FR-kiosk-registration-017 | BS Mục 7.2 |
| BR-kiosk-registration-011 | Quá 10 phút chưa thanh toán trên web thì tự hủy lịch hẹn tạm và nhả lại khung giờ | Lịch hẹn tạm trên web | FR-kiosk-registration-026 | BS D8 |
| BR-kiosk-registration-012 | Trễ hẹn quá 20 phút thì hủy quyền ưu tiên giờ nhưng bảo lưu tiền đã đóng, cấp số vãng lai mới | Check-in tại ki-ốt | FR-kiosk-registration-029 | BS D6 |
| BR-kiosk-registration-013 | Chỉ hoàn tiền khi hủy lịch trước giờ hẹn từ 12 tiếng trở lên | Yêu cầu hủy lịch | FR-kiosk-registration-027 | BS Mục 7.2 |
| BR-kiosk-registration-014 | Hồ sơ người thân dưới 16 tuổi bắt buộc có xác nhận đồng ý của cha mẹ hoặc người giám hộ trước khi lưu | Thêm hồ sơ người thân | FR-kiosk-registration-024 | Luật 91/2025/QH15 |
| BR-kiosk-registration-015 | Mỗi phiên thao tác tại ki-ốt đăng ký tối đa 4 người | Đăng ký tiếp người nhà | FR-kiosk-registration-022 | BS Mục 7.1 |
| BR-kiosk-registration-016 | Khám bảo hiểm tối đa 1 chuyên khoa ban đầu mỗi người mỗi ngày; khám dịch vụ tối đa 1 lịch cùng chuyên khoa và 2 lịch khác chuyên khoa mỗi ngày | Đặt lịch trên web | FR-kiosk-registration-025 | BS Mục 7.1 · TT 21/2024/TT-BYT |
| BR-kiosk-registration-017 | Đăng ký hộ người vắng mặt vẫn tra triệu chứng và tra cứu quyền lợi BHYT đầy đủ (người đăng ký hộ trả lời thay), được xếp phòng khám và cấp số thứ tự ngay tại ki-ốt như người có mặt; không yêu cầu xác minh danh tính bổ sung khi người đó tới khu chờ. Nếu bị gọi "Qua lượt" do chưa có mặt lúc loa gọi thì xử lý như mọi bệnh nhân khác (`BR-018`) | Đăng ký hộ người vắng mặt | FR-kiosk-registration-022 | BS Mục 6.5 |
| BR-kiosk-registration-018 | Loa gọi tối đa 2 lần cách nhau 60 giây; không có mặt thì chuyển phiếu sang trạng thái "Qua lượt", phải ra quầy để dời lượt | Gọi số tại khu chờ | FR-kiosk-registration-036 | BS Mục 6.5 · Mục 7.2 |
| BR-kiosk-registration-019 | Phiếu in không được chứa lý do khám, tên khoa chỉ định, mức hưởng, số điện thoại hoặc số thẻ BHYT đầy đủ. Số thứ tự là thông tin duy nhất được in ở cỡ chữ đọc được từ xa | Mọi lần in phiếu, gồm cả phiếu tạm cấp ngoại tuyến và phiếu in lại tại quầy | FR-kiosk-registration-021 | Luật 91/2025/QH15 |
| BR-kiosk-registration-020 | Số định danh cá nhân đúng 12 chữ số; mã thẻ bảo hiểm đúng 10 số hoặc 15 ký tự chữ và số | Nhập tay hoặc đọc giấy tờ | FR-kiosk-registration-004 | BS Mục 7.1 |
| BR-kiosk-registration-021 | Phiên thao tác không chạm bị xóa dữ liệu và quay về màn hình chào; **phải có cảnh báo và cho gia hạn trước khi xóa**, vì mốc 60 giây trong brainstorm xung đột với nhóm người dùng thao tác chậm | Không có tương tác trên ki-ốt | FR-kiosk-registration-035 | BS Mục 7.2 · URD Mục 2.1.7 — **xem OQ-13** |
| BR-kiosk-registration-022 | Thời điểm lập hóa đơn là thời điểm thu tiền; người không lấy hóa đơn thì tổng hợp hóa đơn điện tử cuối ngày | Thu tiền công khám | FR-kiosk-registration-019 | NĐ 70/2025/NĐ-CP |

## 6. Error Matrix

> Tám mã đầu giữ nguyên wording đã chốt trong brainstorm Mục 7.3. Bốn mã cuối do rà soát bổ sung.

| Error ID | Title | Trigger | Severity | Related FR | Screen state | Recovery |
|---|---|---|---|---|---|---|
| E-kiosk-registration-001 | Quá hạn thanh toán QR | Quá 3 phút không có tín hiệu tiền về | major | FR-kiosk-registration-017 | Màn thanh toán, hiện thông báo | "Giao dịch chưa hoàn tất sau 3 phút chờ. Mời cô/bác thử lại hoặc bấm chọn 'Đóng tiền mặt tại quầy' để lấy phiếu." |
| E-kiosk-registration-002 | Trễ giờ hẹn quá 20 phút | Check-in muộn hơn 20 phút so với giờ hẹn | minor | FR-kiosk-registration-029 | Màn check-in | "Lịch hẹn của cô/bác đã quá giờ hơn 20 phút. Hệ thống đã giữ lại tiền khám cô/bác đã đóng và chuyển sang cấp số thứ tự mới." |
| E-kiosk-registration-003 | Sai định dạng số định danh hoặc thẻ | Nhập tay không đúng độ dài quy định | minor | FR-kiosk-registration-004 | Màn nhập tay | "Số thẻ hoặc số căn cước chưa đúng. Mời cô/bác kiểm tra và nhập lại, hoặc bấm nút Gọi nhân viên." |
| E-kiosk-registration-004 | Vượt hạn mức đặt lịch | Đặt quá số lịch cho phép trong ngày | minor | FR-kiosk-registration-025 | Màn chọn khung giờ trên web | "Mỗi tài khoản chỉ được đặt tối đa 1 lịch/ngày cho cùng chuyên khoa (tối đa 2 lịch/ngày khác chuyên khoa)." |
| E-kiosk-registration-005 | Thẻ chưa tới ngày có giá trị | Ngày khám sớm hơn ngày bắt đầu giá trị sử dụng | major | FR-kiosk-registration-006 | Màn kết quả tra cứu thẻ | "Thẻ bảo hiểm y tế của cô/bác bắt đầu có giá trị từ ngày {ngay_bat_dau}. Hôm nay cô/bác khám theo diện dịch vụ, hoặc mời ra quầy để được tư vấn thêm." |
| E-kiosk-registration-006 | Thẻ hết hạn hoặc tạm dừng | Cổng giám định trả về thẻ không còn giá trị | major | FR-kiosk-registration-006 | Màn kết quả tra cứu thẻ | "Thẻ bảo hiểm y tế của cô/bác hiện không còn giá trị sử dụng. Mời cô/bác ra quầy tiếp đón để được hướng dẫn." |
| E-kiosk-registration-007 | Thông tin nhân thân không khớp | Dữ liệu trên thẻ lệch với giấy tờ | major | FR-kiosk-registration-006 | Màn kết quả tra cứu thẻ | "Thông tin trên thẻ chưa khớp với giấy tờ. Mời cô/bác ra quầy tiếp đón để nhân viên kiểm tra giúp." |
| E-kiosk-registration-008 | Không tra được phiếu chuyển điện tử | Kênh tra cứu của BHXH không trả kết quả | major | FR-kiosk-registration-008 | Màn hỏi phiếu chuyển | "Máy chưa tra được giấy chuyển tuyến điện tử. Nếu cô/bác có giấy chuyển bản giấy, mời bấm 'Có' để được ưu tiên tại quầy." |
| E-kiosk-registration-009 | Không tra cứu được Cổng giám định | Quá 10 giây không có phản hồi, hoặc cổng báo lỗi | critical | FR-kiosk-registration-005 | Màn tra cứu, chuyển chế độ ngoại tuyến | In phiếu tạm "Thanh toán và xác minh tại quầy"; dữ liệu đã đọc lưu đệm mã hóa chờ đồng bộ |
| E-kiosk-registration-010 | Kẹt giấy sau khi đã thu tiền | Máy in lỗi trong khi giao dịch thanh toán đã thành công | critical | FR-kiosk-registration-019 | Màn báo lỗi in | Điều phối người bệnh sang quầy; nhân viên tra mã giao dịch và in lại phiếu; hóa đơn vẫn lập theo thời điểm thu tiền |
| E-kiosk-registration-011 | Mất điện giữa phiên thao tác | Mất điện lưới khi đang nhập liệu | critical | FR-kiosk-registration-030 | Màn tắt, bộ lưu điện duy trì | Người bệnh sang quầy nhận phiếu giấy dự phòng; ki-ốt khởi động lại xóa toàn bộ dữ liệu phiên |
| E-kiosk-registration-012 | Vượt giới hạn người trong một phiên | Đăng ký người thứ 5 trong cùng phiên | minor | FR-kiosk-registration-022 | Màn hỏi đăng ký tiếp | Thông báo đã đạt tối đa 4 người và mời bắt đầu phiên mới |

## 7. Success Criteria

| ID | Outcome nghiệp vụ | Đo bằng | Mốc đạt |
|---|---|---|---|
| SC-kiosk-registration-01 | Giảm tải hàng chờ tại quầy tiếp đón tập trung | Đếm lượt phải xếp hàng lấy số tại quầy, so với trước khi triển khai | Giảm tối thiểu 40% |
| SC-kiosk-registration-02 | Người bệnh hoàn tất lấy số nhanh tại ki-ốt | Thời gian trung bình từ lúc chạm máy tới lúc cầm phiếu | Dưới 90 giây |
| SC-kiosk-registration-03 | Giao dịch tại ki-ốt chạy trơn | Tỷ lệ thanh toán QR và in số thành công, không tính sự cố mất điện | Trên 90% |
| SC-kiosk-registration-04 | Người dân chuyển dần sang đặt lịch trước | Tỷ lệ lượt đặt lịch web có check-in đúng hẹn | Trên 30% sau 3 tháng triển khai |
| SC-kiosk-registration-05 | Không ai bị thiệt quyền lợi do áp nhầm quy định nơi đăng ký ban đầu | Số ca bị từ chối cấp số hoặc bị thu sai tiền vì lý do này | 0 ca |

## 8. Data Entities (tóm tắt — chi tiết ở erd.md)

| Thực thể | Thông tin nghiệp vụ chính | Ghi chú |
|---|---|---|
| Người bệnh | Số định danh cá nhân, họ tên, ngày sinh, giới tính, diện ưu tiên | Định danh duy nhất để không sinh hồ sơ trùng |
| Thẻ bảo hiểm y tế | Mã thẻ, mã nơi đăng ký ban đầu, giá trị sử dụng từ ngày đến ngày, mức hưởng | Dữ liệu lấy từ Cổng giám định, không tự lưu lâu dài |
| Phiếu khám | Số thứ tự, dãy số, phòng khám, vị trí, diện hưởng, trạng thái | **Nhiều trạng thái** — xem states.md |
| Lịch hẹn | Hồ sơ người khám, chuyên khoa, ngày và khung giờ, mã hẹn, trạng thái | **Nhiều trạng thái** — xem states.md |
| Phiếu chuyển cơ sở | Mã phiếu, cơ sở chuyển, ngày ký, hình thức điện tử hay giấy | Hiệu lực 10 ngày làm việc |
| Giao dịch thanh toán | Số tiền, hình thức, thời điểm thu tiền, trạng thái đối soát | **Nhiều trạng thái** — xem states.md |
| Tài khoản web | Số định danh đăng nhập, danh sách hồ sơ người thân, trạng thái đồng ý xử lý dữ liệu | Có chức năng rút lại đồng ý |
| Phòng khám | Mã phòng, chuyên khoa, vị trí tầng và khu nhà, nhóm triệu chứng phục vụ | Tên khoa không in lên phiếu |

## 9. Flows (tóm tắt — chi tiết ở flows.md)

| Luồng | Mô tả | FR liên quan |
|---|---|---|
| Luồng A — Tiếp đón và lấy số tại ki-ốt | Người bệnh khám vãng lai: nhận diện, tra cứu thẻ, đối chiếu nơi đăng ký, chọn triệu chứng, thu phí nếu có, cấp số và in phiếu | FR-001 đến FR-022 |
| Luồng B — Đặt lịch trên web và check-in | Đăng nhập, chọn hồ sơ và khung giờ, giữ chỗ hoặc thanh toán trước, ngày khám quét mã hẹn tại ki-ốt | FR-023 đến FR-029 |
| Luồng C — Đối chiếu nơi đăng ký ban đầu và phiếu chuyển | Chạy chèn giữa Luồng A sau bước tra cứu thẻ, và chạy lại khi check-in ở Luồng B; ba nhánh C1 phiếu điện tử, C2 phiếu giấy, C3 thông cấp | FR-007 đến FR-010 |

## 10. Screens (tóm tắt — chi tiết ở ascii-wireframe/)

TBD — chưa chạy Tầng 3 UX trong lượt này. Danh sách màn hình sẽ được chốt khi chạy `/user-flow` và `/wireframe-html`.

## 11. Constraints, Dependencies & Assumptions

__Constraints (ràng buộc áp đặt — có source/owner):__

| Ràng buộc | Source / Owner |
|---|---|
| Giai đoạn 1 chỉ trang bị 01 ki-ốt cảm ứng tại sảnh | Ngân sách thiết bị — lãnh đạo bệnh viện |
| Đầu đọc chip thẻ căn cước phải có tem chứng nhận RAR của C06 | Bộ Công an |
| Dữ liệu sức khỏe và số định danh là dữ liệu cá nhân nhạy cảm; bắt buộc lập hồ sơ đánh giá tác động trước khi vận hành | Luật 91/2025/QH15 và NĐ 356/2025/NĐ-CP |
| Giá dịch vụ khám lấy từ bảng giá của bệnh viện do HĐND cấp tỉnh quyết, không gán cứng trong hệ thống | TT 21/2024/TT-BYT |
| Bệnh viện thuộc cấp cơ bản; mức hưởng ngoại trú có mốc thay đổi 01/7/2026 | NĐ 188/2025/NĐ-CP |
| Thẻ bảo hiểm bản giấy đã dừng cấp từ 01/6/2025, thẻ cũ dùng đến hết hạn | CV 168/BHXH-QLT |

__Dependencies (deliverable do bên khác sở hữu):__

| Phụ thuộc | Owner | Blocks nếu chưa sẵn |
|---|---|---|
| Kênh tra cứu phiếu chuyển cơ sở điện tử cho cơ sở tiếp nhận | BHXH Việt Nam | **Chặn FR-kiosk-registration-008 và toàn bộ nhánh C1** — chưa có thì mọi ca khác nơi đăng ký rơi về nhánh C2 và dồn lên quầy. Xem OQ-9 |
| Chức năng tra cứu thẻ trên Cổng tiếp nhận dữ liệu giám định | BHXH Việt Nam | Chặn FR-005, kéo theo FR-006 đến FR-010 |
| Giao diện tiếp nhận hồ sơ đăng ký từ ki-ốt trên hệ thống quản lý bệnh viện | Bệnh viện và đơn vị cung cấp phần mềm | Chặn FR-038, FR-039 |
| Phần mềm quản lý viện phí phát hành hóa đơn điện tử | Bệnh viện | Chặn FR-019 |
| Giải pháp mã QR động có đối soát tự động | Ngân hàng đối tác | Chặn FR-017 |
| Danh mục nhóm triệu chứng hình ảnh được hội đồng chuyên môn phê duyệt | Bệnh viện | Chặn FR-013, FR-014 |

__Assumptions (tin là đúng — nêu hệ quả nếu sai):__

| Giả định | Invalidate gì nếu sai |
|---|---|
| Bệnh viện đã triển khai hồ sơ bệnh án điện tử theo TT 13/2025/TT-BYT | FR-038 và FR-039 phải làm lại theo cách khác; xem OQ-7 |
| Ki-ốt có bộ lưu điện duy trì tối thiểu 30 phút khi mất điện lưới | E-kiosk-registration-011 mất phương án xử lý, phải quay hẳn về phiếu giấy |
| Phần cứng ki-ốt có tấm chắn góc nhìn chống nhìn trộm | NFR-007 không đạt được bằng thiết kế phần mềm đơn thuần |
| Đối soát thanh toán phản hồi trong 3 giây | BR-010 phải nới thời gian chờ, ảnh hưởng NFR-005 |

## 12. Open Questions

> Mười một câu đầu thừa kế từ brainstorm Mục 11; ba câu cuối phát sinh từ URD và từ rà soát lần này.

- [ ] OQ-1: Màn hình thao tác riêng của nhân viên tiếp đón gồm những chức năng nghiệp vụ chi tiết nào, ngoài duyệt danh sách và in lại phiếu lỗi?
- [ ] OQ-2: Người bị "Qua lượt" do vắng mặt khi loa gọi, khi nhân viên tiếp nhận lại thì xếp sau bao nhiêu ca?
- [ ] OQ-3: Danh mục nhóm triệu chứng hình ảnh được hội đồng chuyên môn của bệnh viện rà soát và phê duyệt theo quy trình nào, để phù hợp nhận thức của đồng bào vùng cao?
- [ ] OQ-4: Khảo sát đo chính xác lượng người bệnh dồn vào khung 7h00–8h30 để tính thời điểm đề xuất đầu tư ki-ốt thứ hai.
- [ ] OQ-5: Bệnh viện được xếp cấp chuyên môn kỹ thuật nào và đạt bao nhiêu điểm? Quyết định mức hưởng ngoại trú áp dụng, đặc biệt sau mốc 01/7/2026.
- [ ] OQ-6: Mức tham chiếu đang áp dụng tại thời điểm triển khai là bao nhiêu, để tính đúng ngưỡng miễn cùng chi trả?
- [ ] OQ-7: Bệnh viện đang dùng hệ thống quản lý nào, đã hoàn tất hồ sơ bệnh án điện tử chưa, và có sẵn giao diện tiếp nhận hồ sơ từ ki-ốt không?
- [ ] OQ-8: Quy trình phát hành hóa đơn điện tử hiện tại khi thu tiền khám là xuất ngay từng lượt hay tổng hợp cuối ngày?
- [ ] OQ-9: BHXH có cung cấp kênh tra cứu phiếu chuyển cơ sở điện tử cho cơ sở tiếp nhận không, qua kênh nào và cần thủ tục gì? **Quyết định tính khả thi của FR-kiosk-registration-008 và nhánh C1.**
- [ ] OQ-10: Tỷ trọng người bệnh đến từ trạm y tế xã có phiếu chuyển, và tỷ trọng tái khám theo giấy hẹn, chiếm bao nhiêu phần trăm lượt khám mỗi sáng?
- [ ] OQ-11: Ai duyệt lệnh hoàn tiền tại phòng Tài chính kế toán và thời hạn duyệt nội bộ là bao lâu?
- [ ] OQ-12: Ai có thẩm quyền nghiệp vụ xác nhận bộ đáp án của các ca mẫu dùng để nghiệm thu NFR-008 và NFR-009 (diện hưởng đúng) cùng NFR-004 (phòng khám đúng)?
- [ ] OQ-13: Thời gian chờ không thao tác trước khi ki-ốt xóa phiên là bao nhiêu, và cảnh báo gia hạn hiện ở giây thứ mấy? Mốc 60 giây trong brainstorm xung đột với yêu cầu trợ năng cho người thao tác chậm ở NFR-kiosk-registration-011.



Tài liệu thuộc bộ AI4BA BA-Kit — bản quyền hoangphan.blog
