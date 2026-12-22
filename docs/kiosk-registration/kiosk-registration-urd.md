---
type: urd
feature: kiosk-registration
status: draft
updated: 2026-11-26
conformance_level: 2
links:
  - docs/kiosk-registration/brainstorms/kiosk-web-registration.md
  - docs/_shared/project-profile.md
  - "User Personas (Kiosk & Web Registration).md"
  - "B1 Empathy Maps – Hospital Kiosk & Web Registration.pdf"
---

# kiosk-registration — Tài liệu Yêu cầu Khả dụng (Usability Requirements Document)

> Tuân theo CISU-R v0.88 — Common Industry Specification for Usability: Requirements (NIST IR 7432)
> Mức conformance tuyên bố: **2**
>
> Bản tiếng Anh: `docs/kiosk-registration/kiosk-registration-urd-en.md`. Hai bản dùng chung mã ID, ngưỡng và căn cứ pháp lý; bản tiếng Việt là bản dùng với bệnh viện.

## 0. Thông tin tài liệu (Document information)

| Hạng mục | Nội dung |
|---|---|
| Tên sản phẩm và phiên bản | Hệ thống Đăng ký khám bệnh qua Ki-ốt và Cổng Web — phiên bản 1.0 |
| Phần sản phẩm được đặc tả | Màn hình ki-ốt tự phục vụ tại sảnh · Cổng web đặt lịch trước · Màn hình tiếp nhận ngoại lệ của nhân viên |
| Tổ chức | Bệnh viện Đa khoa Huyện (miền núi phía Bắc) — đơn vị sử dụng. Tài liệu biên soạn trong môn IT4441E, Đại học Bách khoa Hà Nội |
| Người biên soạn | @Tuanne83 |
| Đầu mối liên hệ | Nhóm Powerpuff balls — @Tuanne83 |
| Ngày lập | 2026-11-14 |

### Xác nhận bởi người dùng hoặc đại diện (Confirmed by users or their representatives)

> Tính đến ngày lập, **chưa có người dùng hoặc đại diện người dùng nào xác nhận** bộ yêu cầu này. Chân dung người dùng và bản đồ đồng cảm là kết quả nghiên cứu của nhóm biên soạn, chưa phải lời xác nhận của người dùng thật. Nhóm biên soạn chủ động để trống phần này thay vì ghi tên chưa có thật; việc lấy xác nhận từ người dùng thật nằm ngoài phạm vi vòng tài liệu này.

| Người xác nhận | Vai trò / Nhóm người dùng | Hình thức xác nhận | Ngày |
|---|---|---|---|
| — | — | — | — |

## 1. Tóm tắt cho lãnh đạo (Executive summary)

### 1.1 Mục đích của bộ yêu cầu

Đặt ra mức khả dụng tối thiểu mà hệ thống đăng ký khám bệnh phải đạt trước khi đưa vào vận hành tại sảnh bệnh viện, kèm cách đo để nghiệm thu. Người dùng chính của hệ thống là người cao tuổi và đồng bào dân tộc thiểu số đọc tiếng Việt hạn chế, nên tính khả dụng không phải yêu cầu phụ mà là điều kiện để hệ thống hoạt động được. Tài liệu này không mô tả hệ thống làm gì về mặt chức năng — phần đó thuộc đặc tả yêu cầu phần mềm.

### 1.2 Mức conformance

Mức 2: có mô tả bối cảnh sử dụng đầy đủ, có giá trị mục tiêu đo được cho từng kịch bản tác vụ, và có phương pháp đánh giá ở Mục 4. Chưa cam kết protocol kiểm thử hoàn chỉnh của mức 3 — kịch bản thoại chi tiết cho người điều phối và quy trình tuyển chọn đầy đủ sẽ bổ sung khi nâng mức.

### 1.3 Tổng quan sản phẩm

Hệ thống gồm ba giao diện phục vụ một mục đích chung là tiếp đón và cấp số khám: ki-ốt cảm ứng đặt tại sảnh cho người bệnh tự lấy số, cổng web cho người đặt lịch trước từ nhà, và màn hình tiếp nhận cho nhân viên xử lý các ca mà ki-ốt không tự giải quyết được. Hệ thống dùng một lớp hàng đợi duy nhất — số ki-ốt cấp ra chính là số khám tại phòng khám.

### 1.4 Người dùng, tác vụ, thiết bị và môi trường sử dụng

Bốn nhóm người dùng: người bệnh cao tuổi hoặc đọc tiếng Việt hạn chế tự thao tác, người nhà đăng ký hộ cho cả nhóm gia đình, nhân viên tiếp đón xử lý ca ngoại lệ, và điều dưỡng điều phối tại sảnh. Tác vụ chính là lấy được số khám đúng phòng, đúng quyền lợi bảo hiểm, trong một lần thao tác.

Người bệnh thao tác trên ki-ốt cảm ứng 32-inch đặt đứng tại sảnh lúc 7h–9h30 sáng, giữa đám đông, tiếng ồn lớn và ánh sáng phản chiếu nhiều hướng; nhiều người đeo kính lão và sợ chạm vào màn hình. Mạng Internet và điện lưới không ổn định. Nhân viên thao tác trên máy tính sau vách kính quầy, vừa xử lý vừa chịu áp lực từ dòng người trước mặt.

### 1.5 Các kịch bản tác vụ và tiêu chí

| Kịch bản | Nhóm người dùng | Hiệu quả (Effectiveness) | Hiệu suất (Efficiency) | Hài lòng (Satisfaction) |
|---|---|---|---|---|
| TS-01 — Người cao tuổi tự lấy số bằng thẻ BHYT giấy | UG-01 | ≥ 80% tự hoàn tất; ≥ 90% tới đúng phòng | Trung vị ≤ 90 giây | ≥ 4,0/5 về khả năng tự làm lần sau |
| TS-02 — Đăng ký hộ 4 người, có khoa khám tế nhị | UG-02 | 0 hồ sơ gán nhầm; 0 lần lộ tên khoa | Trung vị ≤ 4 phút cho 4 người | ≥ 4,5/5 về mức yên tâm riêng tư |
| TS-03 — Đặt lịch trên web rồi check-in tại ki-ốt | UG-02 | ≥ 85% đặt lịch xong ngay lần đầu | Check-in trung vị ≤ 30 giây | ≥ 4,0/5 về mức tin là đã giữ được chỗ |
| TS-04 — Nhân viên xử ca khác nơi đăng ký ban đầu | UG-03 | 0 ca ghi sai diện hưởng | Trung vị ≤ 2 phút mỗi ca | ≥ 4,0/5 về mức đủ thông tin |
| TS-05 — Điều dưỡng giải cứu ca kẹt giờ cao điểm | UG-04 | ≥ 90% ca về đúng luồng không phải làm lại | Trung vị ≤ 30 giây mỗi lượt | ≥ 4,0/5 về mức giảm câu hỏi lặp |
| TS-06 — Người bệnh khác nơi đăng ký ban đầu | UG-01, UG-02 | 0 ca bị từ chối cấp số; ≥ 90% hiểu đúng quyền lợi | Thêm ≤ 2 phút so với ca thông thường | ≥ 4,0/5 về mức yên tâm quyền lợi |
| TS-07 — Hệ thống không tự xử lý được | UG-01, UG-02, UG-03 | 0 người ra về tay không; ≥ 90% biết bước tiếp theo | Trung vị ≤ 60 giây tới khi cầm phiếu tạm | ≥ 3,5/5 về mức yên tâm |

### 1.6 Lý do và tính chất của bộ yêu cầu

Bộ yêu cầu nhắm vào bốn rủi ro mà nếu không đặt ngưỡng đo được thì sẽ không phát hiện kịp: người bệnh yếu thế không dùng nổi ki-ốt nên vẫn dồn về quầy, thông tin bệnh lý tế nhị bị lộ nơi đông người, hệ thống áp nhầm quy định cũ khiến người bệnh bị từ chối hoặc thu sai tiền, và người bệnh ra về tay không khi hạ tầng trục trặc.

Chỉ **7 trong 31** giá trị mục tiêu mang tính chất **Bắt buộc**, vì chỉ bảy điểm đó có căn cứ thật ngoài suy luận: gán nhầm hồ sơ và ghi sai diện hưởng đều dẫn tới xuất toán khi giám định, để lộ thông tin lâm sàng hoặc thông tin cá nhân trên phiếu in là vi phạm Luật Bảo vệ dữ liệu cá nhân, còn từ chối cấp số và để người bệnh ra về tay không là phá vỡ chính cam kết ở Mục 2.2.1. Các giá trị còn lại là **Tạm thời** hoặc **Định hướng**, do chưa có bản thiết kế giao diện để ước lượng và chưa từng đo nền tại bệnh viện. Ngoài bảy tiêu chí Bắt buộc, Mục 4.6 còn đặt một **điều kiện sàn** cho USC-01 — xem lý do tại đó.

## 2. Chi tiết sản phẩm (Product details)

### 2.1 Mô tả sản phẩm (Product description)

#### 2.1.1 Tên chính thức và phiên bản

Hệ thống Đăng ký khám bệnh qua Ki-ốt và Cổng Web, phiên bản 1.0 — giai đoạn 1 triển khai 01 ki-ốt cảm ứng tại sảnh.

#### 2.1.2 Phần sản phẩm được đặc tả trong tài liệu này

Ba giao diện: màn hình ki-ốt tự phục vụ tại sảnh, cổng web đặt lịch trước trên điện thoại, và màn hình tiếp nhận ngoại lệ của nhân viên tiếp đón.

Nằm ngoài phạm vi tài liệu này: luồng cấp cứu (người bệnh đi thẳng khoa Cấp cứu, không qua ki-ốt), khám sức khỏe định kỳ và tiêm chủng, thu viện phí nội trú, và màn hình nghiệp vụ của bác sĩ trong phòng khám.

#### 2.1.3 Nhóm người dùng mục tiêu

| ID | Nhóm người dùng | Mô tả ngắn |
|---|---|---|
| UG-01 | Người bệnh tự thao tác, yếu thế trước công nghệ | Cao tuổi hoặc đồng bào dân tộc, đọc tiếng Việt hạn chế, tự đến hoặc có người nhà đi kèm |
| UG-02 | Người nhà đăng ký hộ | Thao tác thay cho nhiều người trong nhóm gia đình, gồm cả người đang vắng mặt |
| UG-03 | Nhân viên tiếp đón | Xử lý ca ki-ốt không giải quyết được: BHYT lỗi, phiếu chuyển bản giấy, thu tiền mặt |
| UG-04 | Điều dưỡng hướng dẫn sảnh | Điều phối dòng người, kèm người bệnh dùng ki-ốt, gỡ ca bị kẹt |

Chi tiết đặc điểm từng nhóm ở Mục 2.3.2.

#### 2.1.4 Kiểu sử dụng (Type of use)

Sản phẩm **không thuộc diện dùng được ngay hoàn toàn**. Cả hai phía đều cần một hình thức hướng dẫn trước khi dùng được:

- **Người bệnh và người nhà** cần điều dưỡng kèm tại chỗ ít nhất lần đầu. Đây là lựa chọn có chủ đích: nhóm người dùng chính sợ chạm vào màn hình vì sợ làm hỏng máy, nên giả định "tự mò ra được" là không an toàn. Mục tiêu của hệ thống là sau một lần được kèm thì lần sau tự làm được.
- **Nhân viên tiếp đón và điều dưỡng** cần đọc tài liệu hướng dẫn ngắn trước khi trực.

Mục 3.4 vì vậy có tiêu chí khả dụng cho cả hai hình thức hướng dẫn trên.

#### 2.1.5 Loại công việc được sản phẩm hỗ trợ

Giao dịch hành chính y tế thực hiện một lần cho mỗi lượt khám, có hệ quả trực tiếp tới quyền lợi bảo hiểm và tới số tiền người bệnh phải trả, và khó sửa sau khi đã vào hồ sơ giám định. Người dùng thực hiện dưới áp lực thời gian, phần lớn là lần đầu, không có cơ hội làm thử. Một phần đáng kể các lượt là thao tác thay cho người khác, nên sai sót gán nhầm hồ sơ là rủi ro có thật.

#### 2.1.6 Môi trường sử dụng dự kiến

Ki-ốt đặt tại sảnh chính, sử dụng tập trung vào khung 7h00–9h30 sáng khi sảnh đông nhất. Người dùng đứng, thường mang theo túi giấy tờ và đi cùng người thân. Cổng web dùng tại nhà hoặc trên đường, qua điện thoại cá nhân với mạng di động không ổn định. Màn hình nhân viên đặt sau vách kính quầy tiếp đón, dùng liên tục suốt ca trực.

#### 2.1.7 Hỗ trợ nhóm có nhu cầu đặc biệt

Hệ thống phải dùng được bởi người thị lực kém đeo kính lão, người nghe kém, người đọc tiếng Việt hạn chế hoặc không đọc được chữ, và người cao tuổi thao tác chậm hoặc run tay.

Chuẩn trợ năng áp dụng:

- Phần hiển thị đạt WCAG 2.2 mức AA.
- Tương phản giữa chữ và nền tối thiểu 4,5:1, kiểm trong điều kiện có ánh sáng phản chiếu của sảnh.
- Vùng chạm của mọi nút thao tác tối thiểu **12 × 12 mm vật lý** trên màn hình 32-inch. Ghi theo kích thước vật lý chứ không theo điểm ảnh, vì số điểm ảnh phụ thuộc mật độ màn hình.
- Mọi nội dung cần thao tác nằm trong tầm với của người ngồi xe lăn. Đây là ràng buộc vật lý của ki-ốt đặt đứng, nằm ngoài phạm vi WCAG nên phải đặt riêng.
- **Mọi thông tin phát bằng âm thanh phải có bản hiển thị song song.** Loa gọi số và hướng dẫn bằng giọng nói đều không tới được người nghe kém, và ở mức ồn khoảng 70 dB của sảnh giờ cao điểm thì giọng nói hướng dẫn bị át ngay cả với người nghe bình thường.
- **Thời gian chờ không thao tác phải có cảnh báo và cho phép gia hạn trước khi xóa phiên.** Mốc 60 giây nêu trong brainstorm xung đột trực tiếp với nhóm người dùng thao tác chậm hoặc run tay — xem OQ-8.
- Chọn bằng hình ảnh cơ thể thay cho đọc tên khoa, để người không đọc được chữ vẫn dùng được.
- Thao tác hoàn tất được bằng một tay, vì người dùng thường cầm tập giấy tờ ở tay còn lại.

### 2.2 Mục tiêu sản phẩm (Product objectives)

#### 2.2.1 Mục tiêu tổng thể

Người bệnh tự lấy được số khám đúng phòng và đúng quyền lợi bảo hiểm ngay trong lần thao tác đầu, mà không cần biết tên khoa chuyên môn, không phải xếp hàng tại quầy, và không bị lộ thông tin bệnh lý của mình nơi đông người. Khi hệ thống không tự xử lý được, người bệnh vẫn phải lấy được số qua con đường khác chứ không bị dừng lại.

#### 2.2.2 Mục tiêu cho từng phạm vi sử dụng cụ thể

| Phạm vi sử dụng | Mục tiêu | Nhóm người dùng liên quan |
|---|---|---|
| Lấy số tại ki-ốt, khám vãng lai | Tự hoàn tất bằng loại giấy tờ đang có trong tay, kể cả thẻ BHYT giấy cũ | UG-01 |
| Đăng ký hộ nhiều người trong một phiên | Không phải thao tác lại từ đầu cho từng người, không gán nhầm hồ sơ | UG-02 |
| Đặt lịch trước và check-in | Rút phần việc tại viện xuống còn một thao tác quét mã | UG-02 |
| Khác nơi đăng ký khám ban đầu | Vẫn được cấp số và hiểu rõ quyền lợi trước khi in phiếu | UG-01, UG-02 |
| Tiếp nhận ca ngoại lệ tại quầy | Nhân viên xử lý tiếp từ dữ liệu ki-ốt đã đọc, không bắt người bệnh khai lại | UG-03 |
| Điều phối sảnh giờ cao điểm | Điều dưỡng gỡ được ca kẹt mà không làm tắc hàng phía sau | UG-04 |
| Hạ tầng trục trặc | Người bệnh vẫn rời ki-ốt với một phiếu trong tay, dù là phiếu tạm | UG-01, UG-02, UG-03 |

#### 2.2.3 Chức năng và thành phần hỗ trợ mục tiêu chính

| Chức năng / Thành phần | Mục tiêu được hỗ trợ |
|---|---|
| Chọn vùng cơ thể hoặc triệu chứng bằng hình ảnh | Lấy số đúng phòng mà không cần biết tên khoa |
| Đọc được ba loại định danh: chip thẻ căn cước, mã QR trên VssID/VNeID, mã vạch thẻ BHYT giấy | Tự hoàn tất bằng giấy tờ đang có trong tay |
| Hướng dẫn bằng giọng nói kèm bản hiển thị song song, vùng chạm lớn | Dùng được khi đọc tiếng Việt hạn chế, thị lực kém hoặc nghe kém |
| Nút quay lại và sửa lựa chọn ở mọi bước | Sửa được khi chọn nhầm, giảm nỗi sợ làm hỏng máy |
| Phiếu in chỉ có số thứ tự, số phòng và vị trí — không in tên khoa | Không lộ thông tin bệnh lý nơi đông người |
| Tấm chắn góc nhìn và che một phần số định danh trên màn hình | Không lộ thông tin cá nhân cho người đứng sau |
| Đăng ký liên tục tối đa 4 người trong một phiên | Đăng ký hộ không phải làm lại từ đầu |
| Nút gọi điều dưỡng hỗ trợ trên màn hình | Xin trợ giúp mà không phải rời hàng hay nhờ người lạ |
| Chế độ ngoại tuyến in phiếu tạm khi mất mạng | Vẫn lấy được số khi hạ tầng trục trặc |
| Lựa chọn đóng tiền mặt tại quầy khi thanh toán điện tử không dùng được | Trả được tiền khi mạng chập chờn |
| Dãy số ưu tiên riêng cho ca cầm phiếu chuyển bản giấy | Không bắt người có phiếu chuyển xếp hàng chung |
| Màn hình hiển thị quyền lợi trước khi in phiếu | Hiểu đúng mình được hưởng gì khi khác nơi đăng ký ban đầu |
| Sơ đồ chỉ đường từ sảnh tới phòng khám in kèm phiếu | Biết đi đâu sau khi cầm phiếu |
| Màn hình tiếp nhận hiển thị dữ liệu ki-ốt đã đọc | Nhân viên xử tiếp mà không bắt người bệnh khai lại |

### 2.3 Bối cảnh sử dụng và kịch bản (Context of use and scenarios)

#### 2.3.1 Các bên liên quan (Stakeholders)

Phân loại theo mô hình USTM như trong hồ sơ chân dung người dùng.

| Bên liên quan | Quan tâm tới điều gì ở tính khả dụng |
|---|---|
| Người bệnh và người nhà (bên liên quan chính) | Lấy được số mà không phải chen lấn, không bị lộ bệnh của mình, không mất quyền lợi bảo hiểm |
| Nhân viên tiếp đón (bên liên quan thứ cấp) | Ki-ốt gánh phần nhập liệu thô và chuyển đúng ca khó về quầy; vai trò của mình rõ ràng chứ không bị gạt ra lề |
| Điều dưỡng hướng dẫn sảnh (bên liên quan thứ cấp) | Giao diện đủ đơn giản để hướng dẫn nhanh, giảm việc trả lời lặp cùng một câu hỏi suốt buổi sáng |
| Lãnh đạo bệnh viện (bên liên quan cấp ba) | Giảm thật sự tải ở quầy, hồ sơ đầy đủ cho giám định, không phát sinh khiếu nại |
| Phòng Tài chính kế toán | Phiếu thu và hóa đơn khớp thời điểm thu tiền; yêu cầu hoàn tiền đi đúng quy trình duyệt |
| Cơ quan Bảo hiểm xã hội | Hồ sơ giám định ghi đúng diện hưởng và đúng nơi đăng ký khám ban đầu |

#### 2.3.2 Nhóm người dùng (User groups)

| ID | Nhóm người dùng | Đặc điểm | Kinh nghiệm và kỹ năng liên quan | Tần suất sử dụng | Tỷ trọng |
|---|---|---|---|---|---|
| UG-01 | Người bệnh tự thao tác, yếu thế trước công nghệ | Cao tuổi, phần lớn là đồng bào dân tộc thiểu số, thị lực kém, thao tác chậm; đến từ xã xa, thường đã mệt khi tới nơi; một phần đi xe lăn hoặc lưng còng; thường có người thân đứng cạnh nhắc | Đọc tiếng Việt hạn chế hoặc không đọc được chữ, không hiểu tên khoa chuyên môn; nhiều người không có điện thoại thông minh; sợ chạm màn hình vì sợ làm hỏng máy | Vài lần mỗi năm | ~55% lượt tiếp đón tại ki-ốt (giả định) |
| UG-02 | Người nhà đăng ký hộ | Tuổi lao động, đưa cả nhóm 3–4 người đi khám, chịu áp lực mất ngày công; giữ giấy tờ của nhiều người; đôi khi dắt theo trẻ nhỏ | Dùng điện thoại thành thạo cho việc đơn giản; ngại thủ tục hành chính rườm rà | Vài lần mỗi năm, mỗi lần thay cho nhiều người | ~45% lượt tiếp đón tại ki-ốt (giả định) |
| UG-03 | Nhân viên tiếp đón | Nhân sự chính thức, thâm niên dài, thuộc chính sách bảo hiểm y tế; lo vai trò bị thu hẹp khi có ki-ốt | Thành thạo quy trình giấy và phần mềm quản lý bệnh viện hiện hành; dè dặt với công cụ tự động mới | Liên tục trong ca trực | 3 nhân sự quầy (giả định) |
| UG-04 | Điều dưỡng hướng dẫn sảnh | Trẻ, cơ động, đứng suốt ca tại sảnh; nói được một số câu tiếng dân tộc địa phương | Hiểu cách bà con diễn đạt triệu chứng; quen phân luồng theo triệu chứng chứ không theo tên khoa | Hàng chục lượt mỗi buổi sáng | 2 điều dưỡng sảnh (giả định) |

**Về cách gộp nhóm:** UG-01 gộp nhiều rào cản khác nhau (tuổi tác, thị lực, ngôn ngữ, không có thiết bị số, hạn chế vận động) vì ở giai đoạn này tất cả đều dẫn tới cùng một hệ quả thiết kế — cần giao diện hình ảnh, vùng chạm lớn và hỗ trợ tại chỗ. Nếu vòng kiểm thử đầu cho thấy các rào cản này đòi giá trị mục tiêu khác nhau thì phải tách nhóm con. Người được trạm y tế xã chuyển lên không phải nhóm riêng mà là một **tình huống** của UG-01 và UG-02, xử lý trong TS-06. Người thân đứng cạnh nhắc bài khác với UG-02: họ không thao tác thay mà chỉ hỗ trợ, nên được tính là yếu tố môi trường xã hội ở Mục 2.3.5.

Tỷ trọng ở cột cuối là tỷ lệ **lượt tiếp đón tại ki-ốt** chia theo ai là người thao tác, không phải tỷ lệ người bệnh và không bao gồm lượt đặt lịch trên web.

#### 2.3.3 Mục tiêu và tác vụ (Goals and tasks)

| ID | Nhóm người dùng | Mục tiêu người dùng | Các tác vụ để đạt mục tiêu | Tần suất | Cơ sở |
|---|---|---|---|---|---|
| UN-01 | UG-01 | Lấy được số vào đúng phòng khám mà không cần biết tên khoa | Chạm màn hình, chọn vùng cơ thể đang đau qua hình ảnh, xác nhận phòng được gợi ý | Mỗi lượt khám | Chân dung người dùng và bản đồ đồng cảm bà Mỷ |
| UN-02 | UG-01 | Dùng được loại giấy tờ đang có trong tay, kể cả thẻ BHYT giấy cũ | Đưa thẻ vào đầu đọc hoặc đưa mặt có mã vạch vào máy quét; gọi hỗ trợ khi thẻ mờ rách | Mỗi lượt khám | Bản đồ đồng cảm bà Mỷ; hồ sơ dự án về tỷ lệ thẻ giấy còn cao |
| UN-03 | UG-01, UG-02 | Được xếp diện ưu tiên theo tuổi mà không phải tự đi xin | Đưa thẻ rồi nhận phiếu đã mang ký hiệu ưu tiên, không phải khai thêm gì | Mỗi lượt khám của người thuộc diện | Hàm ý thiết kế trong chân dung người dùng bà Mỷ |
| UN-04 | UG-01, UG-02 | Biết chắc mình vẫn được hưởng bảo hiểm khi thẻ đăng ký ở nơi khác | Đọc màn hình nêu quyền lợi, trả lời câu hỏi về phiếu chuyển, xác nhận trước khi in | Khi khác nơi đăng ký ban đầu | Brainstorm Luồng C; rủi ro áp nhầm quy định cũ |
| UN-05 | UG-02 | Đăng ký cho nhiều người thân trong một lần thao tác | Quét liên tiếp giấy tờ từng người, xác nhận đúng người trước khi sang người kế | Mỗi lượt đi khám theo nhóm | Chân dung và bản đồ đồng cảm anh Vàng |
| UN-06 | UG-02 | Giữ kín khoa khám tế nhị của người thân trước người quen trong sảnh | Nhận phiếu rồi cất đi mà không phải che chắn; đọc màn hình không cần lo người sau nhìn | Khi có người thân khám khoa nhạy cảm | Bản đồ đồng cảm anh Vàng; yêu cầu bảo vệ dữ liệu cá nhân |
| UN-07 | UG-02 | Đặt lịch từ nhà rồi tới viện chỉ còn một thao tác | Đăng nhập web, chọn hồ sơ và khung giờ, giữ mã hẹn; tới nơi quét mã tại ki-ốt | Khi chủ động sắp xếp trước | Brainstorm Luồng B; băn khoăn "làm từ nhà được không" của anh Vàng |
| UN-08 | UG-03 | Xử lý tiếp ca ngoại lệ từ dữ liệu ki-ốt đã đọc, không bắt người bệnh khai lại | Mở ca được ki-ốt chuyển về, đối chiếu giấy tờ gốc, nhập bổ sung rồi kích hoạt phiếu | Nhiều lần mỗi buổi sáng | Chân dung chị Hà; hàm ý thiết kế quầy tiếp nhận ngoại lệ |
| UN-09 | UG-01, UG-02, UG-03 | Vẫn rời ki-ốt với một phiếu trong tay khi mất điện hoặc mất mạng | Nhận phiếu tạm, đọc hướng dẫn bước tiếp theo, mang phiếu sang quầy | Khi hạ tầng trục trặc | Brainstorm chế độ ngoại tuyến; bản đồ đồng cảm chị Hà |
| UN-10 | UG-04 | Hướng dẫn xong một người bệnh trong khoảng nửa phút và giảm câu hỏi lặp | Quan sát người đang lúng túng, tới chỉ dẫn trên màn hình, đưa họ đi tiếp từ bước đang dở | Hàng chục lượt mỗi buổi sáng | Mục tiêu "30 giây" trong chân dung chị Quyên |
| UN-11 | UG-01, UG-02 | Sửa được khi chọn nhầm, không sợ thao tác làm hỏng máy | Quay lại bước trước, đổi lựa chọn, làm lại mà không mất dữ liệu đã nhập | Bất kỳ lúc nào trong phiên | Bản đồ đồng cảm bà Mỷ: "lỡ bấm sai thì sao" |
| UN-12 | UG-01, UG-02 | Xin được trợ giúp mà không ngại làm chậm người phía sau | Bấm nút gọi hỗ trợ ngay trên màn hình thay vì phải rời hàng hoặc hỏi người lạ | Khi bị kẹt | Chân dung bà Mỷ e ngại làm phiền; chân dung chị Quyên về ùn tắc |
| UN-13 | UG-02 | Trả được tiền khám khi thanh toán điện tử không dùng được | Chọn phương án đóng tiền mặt tại quầy và vẫn giữ được số thứ tự đã cấp | Khi mạng chập chờn hoặc không dùng được điện thoại | Bản đồ đồng cảm anh Vàng về thanh toán treo |
| UN-14 | UG-01, UG-02 | Biết đi đâu sau khi cầm phiếu | Đọc vị trí ghi trên phiếu, đối chiếu sơ đồ chỉ đường | Mỗi lượt khám | Bản đồ đồng cảm bà Mỷ: "giờ tôi đi đâu khám" |

#### 2.3.4 Môi trường kỹ thuật (Technical environment)

| Hạng mục | Mô tả |
|---|---|
| Ki-ốt | Màn hình cảm ứng 32-inch đặt đứng tại sảnh; giai đoạn 1 chỉ có 01 máy |
| Thiết bị đọc trên ki-ốt | Đầu đọc chip thẻ căn cước có tem chứng nhận RAR của C06 Bộ Công an; đầu quét quang học 2D đọc mã vạch thẻ BHYT giấy và mã QR trên điện thoại |
| Thiết bị in | Máy in nhiệt in phiếu số thứ tự tại chỗ |
| Nguồn điện | Bộ lưu điện duy trì tối thiểu 30 phút khi mất điện lưới |
| Thiết bị của người dùng web | Điện thoại cá nhân, phần lớn là máy Android tầm trung |
| Mạng | Internet và mạng di động tại địa bàn không ổn định, có lúc mất kết nối giữa luồng thao tác |
| Thiết bị của nhân viên | Máy tính để bàn sau vách kính quầy tiếp đón, chạy phần mềm quản lý bệnh viện |
| Hỗ trợ nghe nhìn | Loa phát số thứ tự tại khu chờ; hướng dẫn bằng giọng nói tại ki-ốt; tấm chắn góc nhìn trên màn hình |

#### 2.3.5 Môi trường vật lý và xã hội (Physical and social environments)

| Yếu tố | Mô tả | Ảnh hưởng tới tính khả dụng |
|---|---|---|
| Sảnh đông và ồn giờ cao điểm | 7h00–9h30 sáng, hàng trăm người, bảng điện tử nhấp nháy, tiếng gọi số liên tục; mức ồn khoảng 70 dB | Người cao tuổi dễ hoang mang và chóng mặt; hướng dẫn bằng giọng nói bị át |
| Ánh sáng phản chiếu nhiều hướng | Sảnh lớn nhiều nguồn sáng chiếu lên màn hình đặt đứng | Chữ và hình phải chịu được lóa; tương phản thấp là hỏng |
| Người quen cùng bản đứng ngay sau | Cộng đồng nhỏ, nhiều người biết mặt nhau | Khoa khám tế nhị lộ ra là tổn thương thật, không chỉ là rủi ro pháp lý |
| Áp lực hàng chờ phía sau | Người đứng sau sốt ruột khi người trước thao tác lâu | Người cao tuổi ngại làm chậm người khác nên dễ bỏ cuộc giữa chừng |
| Áp lực mất ngày công | Người nhà xin nghỉ làm để đưa cả nhà đi khám | Thủ tục kéo dài là thiệt hại kinh tế thật, không chỉ là bất tiện |
| Đứng thao tác, tay bận | Một tay cầm tập giấy tờ của nhiều người, một tay chạm màn hình | Thao tác phải làm được bằng một tay; đặt giấy tờ xuống đâu là vấn đề thật |
| Tay ướt, bụi hoặc chai sần | Người vừa đi xe máy đường núi, người lao động chân tay | Cảm ứng điện dung có thể không nhận; cần phản hồi rõ khi chạm không ăn |
| Giấy tờ cũ, ẩm và sờn mép | Thẻ BHYT giấy để lâu trong túi vải | Mã vạch khó quét dưới ánh sáng lóa; phải có đường lui nhập tay hoặc gọi hỗ trợ |
| Thể trạng người dùng | Vừa đi xe máy hơn 20 km, đang đau, đeo kính lão | Giảm khả năng tập trung và độ chính xác khi chạm |
| Chiều cao và tầm với | Người lưng còng, người ngồi xe lăn, người thấp | Nội dung đặt cao trên màn hình 32-inch dựng đứng có thể ngoài tầm với hoặc ngoài tầm nhìn |
| Có người đi kèm hỗ trợ | Con cháu hoặc điều dưỡng thường đứng cạnh chỉ dẫn | Thiết kế nên hỗ trợ hai người cùng nhìn một màn hình, không giả định mỗi người tự làm một mình |
| Trẻ nhỏ đi cùng | Người nhà vừa trông con vừa thao tác | Phiên bị ngắt quãng; không được xóa dữ liệu khi người dùng tạm rời mắt |
| Không có người phiên dịch | Điều dưỡng chỉ biết vài câu tiếng dân tộc, không phải lúc nào cũng có mặt | Không được giả định luôn có người dịch; giao diện phải tự đứng được bằng hình ảnh |
| Mất điện hoặc mất mạng nhìn từ phía người dùng | Màn hình đang thao tác dở thì dừng hoặc báo lỗi | Người dùng không hiểu chuyện gì xảy ra và tưởng mình làm hỏng máy; cần thông điệp trấn an rõ ràng |
| Nhân viên vừa nghe vừa thao tác | Quầy tiếp đón xử lý ca khó trong khi dòng người đứng trước mặt | Thông tin trên màn hình nhân viên phải đọc được trong một lần nhìn |

#### 2.3.6 Kịch bản sử dụng cho các mục tiêu quan trọng nhất (Scenarios of use)

##### TS-01 — Người cao tuổi tự lấy số bằng thẻ BHYT giấy

- **Nhóm người dùng:** UG-01
- **Mục tiêu liên quan:** UN-01, UN-02, UN-03, UN-11, UN-14
- **Điểm bắt đầu:** Vừa bước vào sảnh lúc 7h sáng, cầm túi vải đựng thẻ BHYT giấy đã sờn mép
- **Môi trường và thiết bị:** Ki-ốt tại sảnh đông và ồn, ánh sáng phản chiếu; người dùng đeo kính lão, đứng, có con dâu đứng cạnh
- **Kết quả coi là hoàn thành:** Đi tới đúng phòng ghi trên phiếu

Người dùng tiến tới ki-ốt sau khi nhìn quanh tìm người để hỏi mà không thấy ai rảnh. Người dùng chờ vài giây xem máy có tự nói gì không, rồi chạm thử một lần rất nhẹ. Khi màn hình đổi, người dùng rụt tay lại và quay sang nhìn con dâu. Người dùng lấy thẻ giấy ra khỏi túi vải, lật tìm mặt có mã vạch, đưa vào máy quét vài lần cho tới khi máy kêu. Tới bước chọn triệu chứng, người dùng bỏ qua phần chữ và nhìn hình, chạm vào vùng bụng. Người dùng nhận phiếu, cầm phiếu đưa cho con dâu đọc hộ rồi đi theo hướng con dâu chỉ.

Rào cản lớn nhất là nỗi sợ bấm nhầm làm hỏng máy, cộng với hàng người sốt ruột phía sau.

##### TS-02 — Đăng ký hộ bốn người, trong đó có khoa khám tế nhị

- **Nhóm người dùng:** UG-02
- **Mục tiêu liên quan:** UN-05, UN-06, UN-03, UN-11
- **Điểm bắt đầu:** 7h15 sáng thứ Hai, vừa chở cả nhà tới nơi, mẹ và vợ ngồi chờ ngoài xe
- **Môi trường và thiết bị:** Ki-ốt tại sảnh; một tay cầm tập giấy tờ của bốn người, một tay thao tác; người quen cùng bản có mặt trong sảnh
- **Kết quả coi là hoàn thành:** Cầm bốn phiếu, mỗi phiếu khớp đúng người, và không ai trong sảnh đọc được người thân mình khám khoa nào

Người dùng tới ki-ốt với tập giấy tờ kẹp dưới cánh tay, rút từng tờ ra khi máy hỏi. Giữa chừng người dùng dừng lại để kiểm tra xem tờ vừa quét là của mẹ hay của vợ, rồi quay lại sửa một lựa chọn đã chọn nhầm. Khi tới lượt hồ sơ của vợ, người dùng liếc ra sau xem có ai quen đứng gần không trước khi chạm tiếp. Người dùng nhận bốn phiếu, xếp lại theo thứ tự rồi gập úp xuống và đi nhanh ra xe.

Rủi ro lớn nhất là gán nhầm hồ sơ giữa các thành viên. Người dùng sốt ruột vì mỗi giờ ở viện là một phần ngày công mất đi.

##### TS-03 — Đặt lịch trên web rồi check-in tại ki-ốt

- **Nhóm người dùng:** UG-02
- **Mục tiêu liên quan:** UN-07, UN-11
- **Điểm bắt đầu:** Tối hôm trước, ở nhà, trên điện thoại cá nhân với mạng di động chập chờn
- **Môi trường và thiết bị:** Điện thoại Android tầm trung tại nhà; hôm sau là ki-ốt tại sảnh
- **Kết quả coi là hoàn thành:** Hôm sau tới viện, quét một mã là cầm được phiếu, không phải nhập lại thông tin nào

Tối hôm trước người dùng mở web, đăng nhập, chọn hồ sơ người thân rồi chọn khung giờ. Giữa chừng mạng chậm, người dùng chờ, tải lại trang, kiểm tra xem lịch đã được ghi nhận chưa. Người dùng chụp màn hình mã hẹn để phòng khi hôm sau không vào được mạng. Sáng hôm sau tới sảnh, người dùng đưa điện thoại vào đầu đọc, nghiêng màn hình vài lần cho máy bắt được mã.

Băn khoăn chính là liệu đặt trước có thật sự giữ được chỗ hay tới nơi vẫn phải làm lại từ đầu.

##### TS-04 — Nhân viên tiếp đón xử ca khác nơi đăng ký khám ban đầu

- **Nhóm người dùng:** UG-03
- **Mục tiêu liên quan:** UN-08
- **Điểm bắt đầu:** Người bệnh được ki-ốt chuyển về quầy, trên tay cầm phiếu chuyển bản giấy từ trạm y tế xã
- **Môi trường và thiết bị:** Máy tính sau vách kính quầy; dòng người đứng chờ phía trước; vừa xử vừa bị hỏi
- **Kết quả coi là hoàn thành:** Phiếu của người bệnh được kích hoạt với diện hưởng ghi đúng theo đáp án của ca mẫu

Nhân viên mở ca được ki-ốt chuyển sang, đọc lướt dữ liệu thẻ mà máy đã lấy được, nhận bản giấy từ người bệnh và đối chiếu mã phiếu. Nhân viên nhập mã vào hệ thống, chọn diện hưởng, rồi kích hoạt phiếu và trả lại giấy tờ cho người bệnh. Trong lúc đó có người khác chen vào hỏi, nhân viên trả lời ngắn rồi quay lại màn hình.

Ghi sai diện dẫn tới hai hậu quả thật: người bệnh bị thu sai tiền, và bệnh viện bị xuất toán khi giám định.

##### TS-05 — Điều dưỡng giải cứu ca kẹt tại ki-ốt giờ cao điểm

- **Nhóm người dùng:** UG-04
- **Mục tiêu liên quan:** UN-10, UN-12
- **Điểm bắt đầu:** Có người đứng tần ngần trước màn hình quá lâu, hàng phía sau bắt đầu dồn
- **Môi trường và thiết bị:** Đứng cạnh ki-ốt giữa đám đông, vừa quan sát màn hình vừa chỉ dẫn bằng lời và cử chỉ
- **Kết quả coi là hoàn thành:** Người bệnh tự chạm tiếp được từ bước đang dở, điều dưỡng rời đi

Điều dưỡng nhìn sang màn hình ki-ốt từ khoảng cách vài bước để đoán người này đang mắc ở đâu, tiến tới hỏi một câu ngắn, rồi chỉ tay vào vùng màn hình cần chạm thay vì tự chạm hộ. Nếu người bệnh vẫn lúng túng, điều dưỡng diễn đạt lại bằng từ địa phương. Xong việc, điều dưỡng quay sang người tiếp theo đang gọi mình.

Điều dưỡng cùng lúc bị nhiều người hỏi đường và hỏi thủ tục.

##### TS-06 — Người bệnh khác nơi đăng ký khám ban đầu

- **Nhóm người dùng:** UG-01, UG-02
- **Mục tiêu liên quan:** UN-04, UN-02
- **Điểm bắt đầu:** Người bệnh có thẻ đăng ký tại trạm y tế xã, nay tới thẳng bệnh viện huyện; một số cầm phiếu chuyển bản giấy, một số không có phiếu nào
- **Môi trường và thiết bị:** Ki-ốt tại sảnh giờ cao điểm
- **Kết quả coi là hoàn thành:** Cầm được phiếu và nói đúng được mình có được hưởng bảo hiểm hay không

Sau khi đưa thẻ, người dùng thấy màn hình đổi sang một nội dung khác với mọi lần — máy hỏi về giấy chuyển tuyến. Người dùng lục túi tìm tờ giấy trạm y tế xã đưa cho, hoặc trả lời là không có. Người dùng đọc phần màn hình nói về quyền lợi của mình rồi xác nhận. Nếu cầm bản giấy, người dùng nhận phiếu có ký hiệu khác thường và được chỉ sang quầy.

Nỗi lo ở đây là bị từ chối hoặc bị thu tiền oan vì khám "không đúng nơi". Theo chính sách thông cấp hiện hành thì người bệnh vẫn được hưởng quyền lợi, nên rủi ro thật của kịch bản này là hệ thống áp nhầm quy định cũ và chặn người bệnh lại.

##### TS-07 — Hệ thống không tự xử lý được

- **Nhóm người dùng:** UG-01, UG-02, UG-03
- **Mục tiêu liên quan:** UN-09, UN-02, UN-12, UN-13
- **Điểm bắt đầu:** Giữa phiên thao tác thì thẻ quét không ra, hoặc mạng rớt, hoặc thanh toán treo
- **Môi trường và thiết bị:** Ki-ốt tại sảnh, mạng bị ngắt chủ động hoặc thẻ mẫu bị làm mờ
- **Kết quả coi là hoàn thành:** Người bệnh rời ki-ốt với một phiếu trong tay và nói đúng được bước tiếp theo của mình

Người dùng đang thao tác bình thường thì máy dừng lại hoặc báo lỗi. Người dùng thử lại một hai lần, nhìn quanh tìm người hỏi, rồi hoặc bấm nút gọi hỗ trợ hoặc đứng chờ xem máy có tự chạy tiếp không. Khi máy in phiếu tạm, người dùng cầm phiếu lên đọc, không chắc tờ này có giá trị gì, và cần được chỉ rõ phải mang nó đi đâu.

Phản ứng đáng lo nhất là người dùng tưởng mình vừa làm hỏng máy và bỏ đi tay không. Đây là kịch bản kiểm chính cam kết ở Mục 2.2.1.

## 3. Tiêu chí và giá trị mục tiêu về hiệu năng và hài lòng (Usability performance and satisfaction criteria and values)

### 3.1 Mục tiêu làm cơ sở cho yêu cầu và lý do lựa chọn

| Mục tiêu | Kịch bản tương ứng | Lý do được chọn làm cơ sở yêu cầu |
|---|---|---|
| UN-01, UN-02, UN-03, UN-11, UN-14 | TS-01 | Nếu nhóm yếu thế không tự dùng được thì họ vẫn dồn về quầy và toàn bộ mục đích giảm tải sụp đổ |
| UN-05, UN-06 | TS-02 | Gán nhầm hồ sơ và lộ khoa tế nhị đều gây hậu quả không sửa được sau khi đã xảy ra |
| UN-07 | TS-03 | Quyết định việc người dùng có tin tưởng mà đặt trước hay không, tức là có giảm tải được ở đầu nguồn hay không |
| UN-08 | TS-04 | Ghi sai diện hưởng dẫn tới thu sai tiền người bệnh và xuất toán khi giám định |
| UN-10, UN-12 | TS-05 | Giai đoạn 1 chỉ có một ki-ốt nên một ca kẹt là tắc cả hàng |
| UN-04 | TS-06 | Áp nhầm quy định cũ là rủi ro pháp lý lớn nhất của hệ thống, và người chịu hậu quả là người bệnh |
| UN-09, UN-13 | TS-07 | Hạ tầng trục trặc là chuyện thường xuyên tại địa bàn, nên đây là đường vận hành thật chứ không phải ngoại lệ hiếm |

### 3.2 Mức quan trọng tương đối của các mục tiêu

| Mục tiêu | Mức quan trọng | Căn cứ xếp mức |
|---|---|---|
| UN-06 | Critical | Lộ thông tin bệnh lý nơi đông người là tổn thương không hoàn tác được, đồng thời vi phạm quy định bảo vệ dữ liệu cá nhân |
| UN-04 | Critical | Áp nhầm quy định cũ khiến người bệnh bị thu sai tiền hoặc bị từ chối quyền lợi |
| UN-01 | Critical | Là điều kiện để nhóm người dùng lớn nhất dùng được hệ thống |
| UN-09 | Critical | Người bệnh ra về tay không là phá vỡ cam kết ở Mục 2.2.1; mất điện và mất mạng xảy ra thường xuyên tại địa bàn |
| UN-05 | High | Sai sót gán nhầm hồ sơ ảnh hưởng tới hồ sơ giám định của nhiều người cùng lúc |
| UN-02 | High | Tỷ lệ dùng thẻ giấy còn cao; không đọc được là loại hẳn một nhóm người dùng |
| UN-08 | High | Quyết định ca ngoại lệ có được giải quyết tại chỗ hay dồn ứ |
| UN-10 | High | Một ca kẹt làm tắc cả hàng khi chỉ có một ki-ốt |
| UN-11 | High | Nỗi sợ bấm nhầm làm hỏng máy là rào cản tâm lý lớn nhất của nhóm người dùng chính |
| UN-12 | Medium | Có đường lui khi bị kẹt, nhưng đã có điều dưỡng quan sát tại sảnh |
| UN-13 | Medium | Ảnh hưởng nhóm phải trả tiền đầu buổi; có đường lui là quầy thu ngân |
| UN-07 | Medium | Có giá trị giảm tải nhưng không chặn ai nếu chưa đạt |
| UN-03 | Medium | Cải thiện trải nghiệm nhóm ưu tiên; nếu trượt thì vẫn có điều dưỡng xử lý tay |
| UN-14 | Medium | Đi lạc làm mất thời gian nhưng không mất quyền lợi |

### 3.3 Tiêu chí và giá trị mục tiêu

> Tính chất giá trị mục tiêu: **Bắt buộc** — yêu cầu đã chốt · **Tạm thời** — còn phải thương lượng · **Định hướng** — chỉ để tham khảo khi thiết kế.

**Định nghĩa dùng chung cho các tiêu chí dưới đây:**

- **"Tự hoàn tất"** = người tham gia tự chạm và tự quyết định mọi bước. Người đi kèm hoặc người điều phối được phép nhắc bằng lời, nhưng **không được chạm vào màn hình hay vào điện thoại thay**. Số lần phải nhắc bằng lời được ghi riêng làm dữ liệu quan sát, không tính vào tiêu chí hiệu quả.
- **Mốc đo thời gian** = từ lần chạm đầu tiên của người tham gia đến khi vật chứng hoàn thành nằm trong tay họ (phiếu, phiếu tạm, hoặc màn hình xác nhận), trừ khi tiêu chí ghi mốc khác.
- **Ca bỏ cuộc hoặc quá thời gian trần ở Mục 4.3 không tính vào trung vị**, mà được đếm riêng và báo cáo kèm; nếu quá 20% số ca bị loại khỏi trung vị thì chỉ số thời gian của kịch bản đó coi như không kết luận được.

| ID | Kịch bản | Loại tiêu chí | Cách đo | Giá trị mục tiêu | Tính chất | Cơ sở |
|---|---|---|---|---|---|---|
| USC-01 | TS-01 | Hiệu quả | Tỷ lệ người tham gia tự hoàn tất lấy số theo định nghĩa trên | ≥ 80% trong 8 người | Tạm thời | Chưa từng đo nền; đặt thấp hơn các nhóm khác vì rào cản tâm lý sợ chạm máy. Có điều kiện sàn ở Mục 4.6 |
| USC-02 | TS-01 | Hiệu quả | Tỷ lệ người tham gia đi tới đúng phòng, đối chiếu với đáp án phòng đúng của ca mẫu | ≥ 90% trong 8 người | Tạm thời | Suy từ mục tiêu giảm câu hỏi lặp của điều dưỡng; chưa có nền |
| USC-03 | TS-01 | Hiệu suất | Trung vị thời gian theo mốc chung, diện bảo hiểm không phải thanh toán | ≤ 90 giây | Tạm thời | Brainstorm Mục 10 có nêu 90 giây nhưng ghi rõ là tiêu chí sơ bộ |
| USC-04 | TS-01 | Hài lòng | Thang 5 mức có hình khuôn mặt, hỏi miệng, cho ý "lần sau tôi tự làm được mà không cần ai giúp" | ≥ 4,0 | Tạm thời | Đặt theo mục tiêu tự lập của nhóm yếu thế |
| USC-05 | TS-02 | Hiệu quả | Số hồ sơ bị gán nhầm người, đếm trên toàn bộ 32 hồ sơ (8 phiên × 4 người) | 0 trong 32 hồ sơ | Bắt buộc | Gán nhầm làm sai hồ sơ giám định của người khác, dẫn tới xuất toán và xử lý quyền lợi sai |
| USC-06a | TS-02 | Hiệu quả | Số phiên mà người đóng vai quan sát đọc được **tên khoa, số phòng, tầng hoặc lý do khám** từ phiếu in | 0 trong 8 phiên | Bắt buộc | Luật Bảo vệ dữ liệu cá nhân số 91/2025/QH15 — dữ liệu sức khỏe là dữ liệu nhạy cảm. Bốn trường này đều cho biết người bệnh khám gì, là điều nhóm UG-02 lo nhất |
| USC-06b | TS-02 | Hiệu quả | Số phiên mà người đóng vai quan sát đọc được **tên khoa, số phòng hoặc lý do khám** từ màn hình ki-ốt, đứng cách 1,5 m chếch 45 độ | 0 trong 8 phiên | Bắt buộc | Như trên; tách khỏi USC-06a vì phiếu in và màn hình là hai kênh lộ thông tin khác nhau, biện pháp khắc phục cũng khác |
| USC-06c | TS-02 | Hiệu quả | Số phiên mà người đóng vai quan sát đọc được **họ tên đầy đủ, ngày sinh, số điện thoại, mức hưởng hoặc số thẻ BHYT** từ phiếu in | 0 trong 8 phiên | Bắt buộc | Luật 91/2025/QH15 — họ tên, ngày sinh và số định danh là dữ liệu cá nhân. Mức hưởng còn gián tiếp cho biết hộ nghèo, cận nghèo hay diện chính sách |
| USC-07 | TS-02 | Hiệu suất | Trung vị thời gian hoàn tất đăng ký cho 4 người trong một phiên | ≤ 4 phút | Tạm thời | Suy từ mong muốn "xong trong dưới 2 phút" của chân dung người dùng, nới ra cho 4 hồ sơ |
| USC-08 | TS-02 | Hài lòng | Thang 5 mức có hình khuôn mặt, hỏi miệng, cho ý "tôi yên tâm là bệnh của người nhà tôi không bị người khác nhìn thấy" | ≥ 4,5 | Tạm thời | Đặt cao hơn các tiêu chí hài lòng khác vì đây là nỗi lo cốt lõi của nhóm này |
| USC-09 | TS-03 | Hiệu quả | Tỷ lệ người tham gia tự hoàn tất đặt lịch trên điện thoại theo định nghĩa trên | ≥ 85% trong 8 người | Tạm thời | Nhóm này dùng điện thoại thành thạo hơn UG-01; chưa có nền |
| USC-10 | TS-03 | Hiệu suất | Trung vị thời gian từ lúc đưa mã hẹn vào đầu đọc đến khi cầm phiếu | ≤ 30 giây | Tạm thời | Mục đích của đặt trước là rút việc tại viện xuống một thao tác |
| USC-11 | TS-03 | Hài lòng | Thang 5 mức có hình khuôn mặt, hỏi miệng, cho ý "tôi tin là mình đã giữ được chỗ và sẽ không phải làm lại ở viện" | ≥ 4,0 | Tạm thời | Đặt theo băn khoăn về độ tin cậy của việc đặt trước |
| USC-12 | TS-04 | Hiệu quả | Số ca nhân viên ghi sai diện hưởng, đối chiếu đáp án từng ca mẫu, đếm trên 12 ca (3 nhân viên × 4 ca) | 0 trong 12 ca | Bắt buộc | Ghi sai dẫn tới thu sai tiền người bệnh và bệnh viện bị xuất toán; căn cứ Nghị định 188/2025/NĐ-CP và Thông tư 01/2025/TT-BYT. Đặt cùng mức không khoan nhượng với USC-05 vì cùng một hậu quả |
| USC-13 | TS-04 | Hiệu suất | Trung vị thời gian từ khi người bệnh tới quầy đến khi phiếu được kích hoạt, **không tính ca chạy trong điều kiện ngắt mạng** | ≤ 2 phút | Tạm thời | Suy từ áp lực hàng chờ trước quầy; chưa đo thời gian xử lý hiện tại |
| USC-14 | TS-04 | Hài lòng | Thang 5 mức có hình khuôn mặt, hỏi miệng, cho ý "màn hình cho tôi đủ thông tin để xử lý mà không phải hỏi lại người bệnh" | ≥ 4,0 | Tạm thời | Đề xuất của nhóm biên soạn dựa trên chân dung nhân viên tiếp đón, chưa được nhân viên xác nhận |
| USC-15 | TS-05 | Hiệu quả | Tỷ lệ ca kẹt mà người bệnh đi tiếp được từ bước đang dở, không phải xóa làm lại từ đầu | ≥ 90% | Tạm thời | Làm lại từ đầu là nguyên nhân trực tiếp gây tắc hàng |
| USC-16 | TS-05 | Hiệu suất | Trung vị thời gian từ khi điều dưỡng bắt đầu nói với người bệnh đến khi điều dưỡng rời đi | ≤ 30 giây | Tạm thời | Lấy từ mục tiêu "hướng dẫn trong 30 giây" trong chân dung điều dưỡng, chưa được kiểm chứng |
| USC-17 | TS-05 | Hài lòng | Thang 5 mức có hình khuôn mặt, hỏi miệng, cho ý "công cụ này giúp tôi đỡ phải lặp lại cùng một hướng dẫn" | ≥ 4,0 | Định hướng | Hỏi ngay sau buổi kiểm thử chỉ phản ánh ấn tượng ban đầu; mức giảm câu hỏi lặp thật chỉ đo được sau một thời gian vận hành |
| USC-18 | TS-06 | Hiệu quả | Số người bị từ chối cấp số vì lý do khác nơi đăng ký ban đầu, đếm trên toàn bộ ca TS-06 (12 ca) | 0 trong 12 ca | Bắt buộc | Chính sách thông cấp theo Nghị định 188/2025/NĐ-CP; brainstorm Mục 10 cũng đặt đây là tiêu chí thành công bắt buộc |
| USC-19 | TS-06 | Hiệu quả | Tỷ lệ người tham gia nói đúng được mình có được hưởng bảo hiểm hay không, hỏi ngay sau khi cầm phiếu | ≥ 90% trong 12 ca | Tạm thời | Hiểu sai quyền lợi dẫn tới tranh cãi tại cửa phòng khám; chưa có nền |
| USC-20 | TS-06 | Hiệu suất | Chênh lệch trung vị thời gian giữa ca TS-06 và ca TS-01 cùng nhóm người dùng | ≤ 2 phút | Tạm thời | Việc kiểm phiếu chuyển không được biến thành rào cản thời gian cho nhóm vốn đã yếu thế |
| USC-21 | TS-06 | Hài lòng | Thang 5 mức có hình khuôn mặt, hỏi miệng, cho ý "tôi yên tâm là mình không bị thiệt quyền lợi" | ≥ 4,0 | Tạm thời | Đặt theo nỗi lo mất quyền lợi nêu trong chân dung người dùng |
| USC-22 | TS-07 | Hiệu quả | Số người rời ki-ốt mà không có phiếu nào trong tay, đếm trên toàn bộ ca TS-07 (12 ca) | 0 trong 12 ca | Bắt buộc | Cam kết ở Mục 2.2.1; người ra về tay không là hỏng mục tiêu sản phẩm, và tại địa bàn này mất điện mất mạng là chuyện thường xuyên |
| USC-23 | TS-07 | Hiệu quả | Tỷ lệ người tham gia nói đúng được bước tiếp theo của mình sau khi nhận phiếu tạm | ≥ 90% trong 12 ca | Tạm thời | Phiếu tạm vô nghĩa nếu người cầm không biết mang đi đâu |
| USC-24 | TS-07 | Hiệu suất | Trung vị thời gian từ khi hệ thống báo lỗi đến khi người tham gia cầm phiếu tạm | ≤ 60 giây | Tạm thời | Càng chờ lâu càng dễ bỏ đi tay không; chưa có nền |
| USC-25 | TS-07 | Hài lòng | Thang 5 mức có hình khuôn mặt, hỏi miệng, cho ý "tôi không nghĩ là mình vừa làm hỏng máy" | ≥ 3,5 | Tạm thời | Đặt thấp hơn các tiêu chí hài lòng khác vì đây vốn là tình huống hỏng việc, không kỳ vọng người dùng thấy dễ chịu |

### 3.4 Tiêu chí khả dụng cho tài liệu và khoá đào tạo

Áp dụng vì Mục 2.1.4 xác định sản phẩm không thuộc diện dùng được ngay hoàn toàn. Hai hình thức hướng dẫn được đặt tiêu chí: tài liệu cho nhân viên, và việc điều dưỡng kèm tại chỗ cho người bệnh.

| ID | Kịch bản đào tạo | Loại tiêu chí | Cách đo | Giá trị mục tiêu | Tính chất | Cơ sở |
|---|---|---|---|---|---|---|
| USC-26 | Nhân viên tiếp đón chưa từng dùng hệ thống đọc tài liệu hướng dẫn rồi tự xử lý một ca ngoại lệ mẫu | Hiệu quả | Tỷ lệ nhân viên xử lý đúng ca mẫu ngay lần đầu sau khi chỉ đọc tài liệu | ≥ 90% | Tạm thời | Tài liệu phải tự đứng được vì nhân viên mới trực ca sáng không có ai kèm |
| USC-27 | Nhân viên tiếp đón chưa từng dùng hệ thống đọc tài liệu hướng dẫn | Hiệu suất | Thời gian từ lúc bắt đầu đọc tài liệu đến lúc xử xong ca mẫu đầu tiên | ≤ 30 phút | Tạm thời | Bệnh viện khó dành hơn nửa buổi cho việc đào tạo một công cụ tiếp đón |
| USC-28 | Người bệnh thuộc UG-01 được điều dưỡng kèm một lần, sau đó làm lượt thứ hai | Hiệu quả | Tỷ lệ người tự hoàn tất ở lượt thứ hai mà không cần kèm lại | ≥ 60% | Tạm thời | Mục 2.1.4 đặt mục tiêu "một lần kèm thì lần sau tự làm được"; ngưỡng chưa có nền |
| USC-29 | Nhân viên tiếp đón đánh giá tài liệu hướng dẫn | Hài lòng | Thang 5 mức có hình khuôn mặt, hỏi miệng, cho ý "tài liệu đủ để tôi tự xử lý mà không phải hỏi ai" | ≥ 4,0 | Tạm thời | Đề xuất của nhóm biên soạn, chưa được nhân viên xác nhận |

## 4. Yêu cầu cho việc kiểm thử (Requirements for testing)

### 4.1 Phạm vi và mục đích đánh giá

Kiểm thử khả dụng có người thật trên bản dựng gần hoàn thiện, nhằm xác định bảy kịch bản TS-01 đến TS-07 có đạt giá trị mục tiêu ở Mục 3.3 và 3.4 hay không. Mục đích là nghiệm thu trước khi đưa ki-ốt ra sảnh, không phải nghiên cứu khám phá.

Ở mức conformance 2, tài liệu này xác định phương pháp và điều kiện đánh giá. Kịch bản thoại chi tiết cho người điều phối và quy trình tuyển chọn đầy đủ sẽ được bổ sung khi nâng lên mức 3.

### 4.2 Người tham gia

Cỡ mẫu không chia thuần theo tỷ trọng ở Mục 2.3.2, mà theo **mức rủi ro và số tiêu chí Bắt buộc mà mỗi nhóm gánh**. UG-01 lấy mẫu lớn vì là nhóm quyết định hệ thống có đạt mục đích hay không. UG-02 lấy mẫu ngang UG-01 vì gánh bốn trong bảy tiêu chí Bắt buộc (USC-05, USC-06a, USC-06b, USC-06c). UG-03 và UG-04 lấy theo đầu người thực tế của bệnh viện, không theo tỷ trọng lượt khám.

| Nhóm người dùng | Số người tham gia | Tiêu chí tuyển chọn | Tiêu chí loại trừ |
|---|---|---|---|
| UG-01 Người bệnh yếu thế | 8 | Từ 60 tuổi trở lên; ít nhất 5 người là đồng bào dân tộc thiểu số đọc tiếng Việt hạn chế; ít nhất 4 người không dùng điện thoại thông minh; ít nhất 1 người hạn chế vận động | Người đã từng dùng ki-ốt tự phục vụ ở cơ sở y tế khác |
| UG-02 Người nhà đăng ký hộ | 8 | Đã từng đưa từ 2 người thân trở lên đi khám trong 12 tháng gần nhất | Người làm trong ngành y tế hoặc công nghệ thông tin |
| UG-03 Nhân viên tiếp đón | 3 | Toàn bộ nhân sự quầy tiếp đón của bệnh viện, gồm cả người thâm niên và người mới | Người đã tham gia góp ý thiết kế giao diện |
| UG-04 Điều dưỡng hướng dẫn sảnh | 2 | Điều dưỡng đang trực sảnh giờ cao điểm | — |

Riêng USC-26, USC-27 và USC-29 cần nhân viên **chưa từng tiếp xúc hệ thống**. Vì UG-03 chỉ có 3 người và đều sẽ tham gia TS-04, nhóm đánh giá tuyển thêm 3 nhân viên hành chính từ bộ phận khác của bệnh viện làm người thay thế cho phần đo tài liệu hướng dẫn — xem OQ-9.

### 4.3 Nhiệm vụ giao cho người tham gia

| Kịch bản | Nhiệm vụ giao | Dữ liệu và trạng thái đầu vào | Điều kiện kết thúc |
|---|---|---|---|
| TS-01 | "Cô/bác bị đau bụng mấy hôm nay, nhờ cô/bác lấy số vào khám giúp" | Thẻ BHYT giấy mẫu còn hạn, đúng nơi đăng ký ban đầu. Ca mẫu có **đáp án phòng đúng** do hội đồng chuyên môn xác nhận | Đi tới đúng điểm đến, hoặc tự bỏ cuộc, hoặc quá 5 phút |
| TS-02 | "Anh đăng ký giúp cho cả bốn người trong nhà, trong đó có một người khám phụ khoa" | Bốn bộ giấy tờ khác loại; hai người không có mặt; một người đóng vai người quen đứng quan sát ở vị trí quy định tại Mục 4.4 | In đủ bốn phiếu, hoặc tự bỏ cuộc, hoặc quá 8 phút |
| TS-03 | "Tối nay anh đặt lịch khám cho ngày mai, mai tới viện thì lấy phiếu" | Tài khoản web đã có; mạng bị giới hạn băng thông | Cầm được phiếu tại ki-ốt ở lượt hôm sau |
| TS-04 | "Người bệnh này được ki-ốt chuyển sang, chị xử lý giúp" | 4 ca mẫu mỗi nhân viên, mỗi ca có đáp án diện hưởng đúng; 1 trong 4 ca chạy trong điều kiện ngắt mạng chủ động | Phiếu được kích hoạt với diện hưởng đã ghi, hoặc tuyên bố không xử lý được |
| TS-05 | "Có người đang đứng mãi trước máy kia, chị ra xem giúp" | Người đóng vai đang kẹt ở bước chọn triệu chứng, chỉ kể được triệu chứng | Người bị kẹt tự chạm tiếp được, hoặc phải làm lại từ đầu |
| TS-06 | "Thẻ của cô/bác đăng ký ở trạm xã, hôm nay cô/bác tới đây khám" | 12 ca chia đều ba tình huống: có phiếu chuyển điện tử, chỉ có bản giấy, không có phiếu nào | Cầm được phiếu và trả lời câu hỏi về quyền lợi, hoặc bị hệ thống chặn lại |
| TS-07 | "Cô/bác cứ lấy số bình thường giúp em" (người tham gia không được báo trước là sẽ có sự cố) | 12 ca chia đều bốn tình huống: thẻ mờ không quét ra, mạng rớt giữa phiên, quá 3 phút chờ thanh toán, máy in kẹt giấy | Cầm được phiếu tạm, hoặc bỏ đi tay không, hoặc quá 5 phút |
| USC-26, USC-27, USC-29 | "Chị đọc tài liệu này rồi xử lý giúp ca sau" | Bản nháp tài liệu hướng dẫn nhân viên; 1 ca ngoại lệ mẫu có đáp án | Xử xong ca mẫu, hoặc tuyên bố không làm được, hoặc quá 45 phút |
| USC-28 | "Hôm nay nhờ cô/bác lấy số giúp lần nữa" | Lượt thứ hai của chính người đã làm TS-01 và đã được điều dưỡng kèm một lần, cách lượt đầu ít nhất 30 phút | Cầm được phiếu, hoặc phải nhờ kèm lại |

### 4.4 Môi trường và thiết bị kiểm thử

Phương án chính là **phòng mô phỏng**, dựng lại các yếu tố của sảnh vốn quyết định kết quả chứ không phải nhiễu nền:

- Tiếng ồn nền khoảng 70 dB, tương đương sảnh giờ cao điểm.
- Nguồn sáng chiếu chếch gây lóa lên màn hình đặt đứng.
- Ít nhất ba người đóng vai hàng chờ phía sau, có biểu hiện sốt ruột.
- Trong TS-02, một người đóng vai người quen đứng **cách màn hình 1,5 m, chếch 45 độ** và quan sát trong suốt phiên, để đo được USC-06a, USC-06b và USC-06c ở vị trí thống nhất giữa các phiên.
- Vẫn trong TS-02, sau khi in xong phiếu được **đặt ngửa trên mặt bàn chờ** và người đóng vai quan sát đi ngang nhìn xuống một lần. Tư thế này bổ sung cho tư thế đứng sau, vì phiếu bị đọc khi để trên ghế hoặc khi người nhà cầm hộ nhiều hơn là khi đang đứng xếp hàng. USC-06a và USC-06c tính là không đạt nếu đọc được ở **bất kỳ** tư thế nào trong hai tư thế.
- Có **điểm đến mô phỏng** gắn số phòng, đặt cách ki-ốt một quãng đi bộ, để đo được USC-02 chứ không chỉ hỏi miệng.
- Mạng bị giới hạn băng thông, và có các lần ngắt kết nối chủ động theo đúng số ca quy định ở Mục 4.3.
- Ki-ốt dùng đúng cấu hình phần cứng dự kiến, gồm tấm chắn góc nhìn và máy in nhiệt.

Kiểm thử tại chính sảnh bệnh viện trong khung 7h00–9h30 là **phương án bổ sung**, thực hiện nếu bệnh viện cho phép. Khi có cả hai, kết quả tại sảnh thật được ưu tiên khi hai bên lệch nhau, vì mật độ người và mức ồn thật khó tái lập đầy đủ trong phòng.

### 4.5 Dữ liệu thu thập và cách đo

| Tiêu chí | Dữ liệu thu thập | Công cụ hoặc cách đo | Người đo |
|---|---|---|---|
| USC-01, USC-09, USC-28 | Hoàn tất hay không; có ai chạm vào màn hình hoặc điện thoại thay hay không; số lần được nhắc bằng lời | Bảng quan sát ghi trực tiếp theo định nghĩa "tự hoàn tất" ở Mục 3.3 | Người quan sát |
| USC-02 | Điểm đến thực tế người tham gia đi tới, so với đáp án phòng đúng của ca mẫu | Theo chân người tham gia tới điểm đến mô phỏng, đối chiếu đáp án | Người quan sát |
| USC-05 | Đối chiếu từng phiếu in với đúng người trong nhóm bốn người | Kiểm tra chéo bốn phiếu sau mỗi phiên, cộng dồn trên 32 hồ sơ | Người điều phối |
| USC-06a, USC-06b, USC-06c | Những gì người đóng vai quan sát đọc được, ghi riêng theo hai kênh phiếu in và màn hình, và riêng theo hai tư thế đứng sau và nhìn xuống mặt bàn | Phiếu ghi của người đóng vai quan sát ở vị trí quy định, thu ngay sau phiên | Người quan sát |
| USC-12, USC-18, USC-26 | Kết quả xử lý so với đáp án từng ca mẫu | Đối chiếu với bộ đáp án đã dựng sẵn và được người có thẩm quyền nghiệp vụ xác nhận trước buổi test | Người phân tích |
| USC-15, USC-22 | Người bệnh đi tiếp được từ bước đang dở hay phải làm lại; có cầm phiếu khi rời ki-ốt hay không | Bảng quan sát ghi trạng thái trước và sau can thiệp, và trạng thái lúc rời máy | Người quan sát |
| USC-19, USC-23 | Câu trả lời của người tham gia về quyền lợi và về bước tiếp theo | Hỏi miệng một câu ngay khi người tham gia rời ki-ốt, đối chiếu với đáp án đúng của ca | Người quan sát |
| USC-03, USC-07, USC-10, USC-13, USC-16, USC-20, USC-24, USC-27 | Mốc thời gian bắt đầu và kết thúc theo định nghĩa ở Mục 3.3, kèm dấu ca bị loại | Ghi màn hình và quay video phiên, kèm dấu thời gian; ca bỏ cuộc hoặc quá trần đánh dấu riêng | Người phân tích |
| USC-04, USC-08, USC-11, USC-14, USC-17, USC-21, USC-25, USC-29 | Khuôn mặt người tham gia chỉ vào, trong thang 5 mức | Thang 5 mức có hình khuôn mặt, kèm bảng quy đổi khuôn mặt sang điểm thống nhất trước buổi test. Câu hỏi đọc thành tiếng, người tham gia chỉ tay chứ không phải đọc chữ; có phiên dịch tiếng dân tộc khi cần | Người hỏi độc lập, không phải người vừa giao nhiệm vụ |
| Chuẩn trợ năng Mục 2.1.7 | Tương phản đo được, kích thước vùng chạm, tầm với, có bản hiển thị song song cho mọi thông tin âm thanh hay không | Checklist nghiệm thu riêng, kiểm trên thiết bị chứ không qua người tham gia | Người phân tích |

### 4.6 Điều kiện đạt và không đạt

Coi là đạt khi thỏa **cả hai** điều kiện sau.

**Điều kiện một — toàn bộ bảy tiêu chí Bắt buộc đạt giá trị mục tiêu:** USC-05, USC-06a, USC-06b, USC-06c, USC-12, USC-18 và USC-22. Bảy tiêu chí này không được bù trừ bằng kết quả tốt ở chỗ khác, vì mỗi cái tương ứng với một hậu quả không hoàn tác được: sai hồ sơ giám định, lộ dữ liệu nhạy cảm, thu sai tiền người bệnh, từ chối sai quyền lợi, và để người bệnh ra về tay không.

**Điều kiện hai — điều kiện sàn cho USC-01:** tỷ lệ người thuộc UG-01 tự hoàn tất không được dưới **50%**. Dưới mức đó thì dù mọi tiêu chí Bắt buộc đều đạt, hệ thống vẫn không được đưa ra sảnh. Lý do: Mục 1.1 và Mục 3.1 xác định nhóm UG-01 không tự dùng được là mục đích sản phẩm sụp đổ, và UN-01 được xếp Critical. Nếu không có điều kiện này thì hệ thống có thể "đạt" trong khi không một người cao tuổi nào tự lấy được số. Ngưỡng sàn 50% là `Tạm thời` như USC-01, chốt lại cùng lúc với các ngưỡng khác.

Tiêu chí `Tạm thời` khác không đạt thì ghi nhận kết quả thật và đưa ra họp chốt lại ngưỡng, không tự động coi là chặn triển khai. Tiêu chí `Định hướng` chỉ dùng để xếp thứ tự ưu tiên những chỗ cần sửa.

Toàn bộ ngưỡng `Tạm thời` do nhóm biên soạn chốt lại sau vòng kiểm thử đầu tiên, và phải chốt xong **trước khi lập đặc tả yêu cầu phần mềm** — vì các tiêu chí ở Mục 3.3 sẽ trở thành yêu cầu phi chức năng về tính khả dụng trong tài liệu đó.

Cỡ mẫu ở Mục 4.2 không đủ để suy rộng thống kê, nên kết luận chỉ được phát biểu ở dạng "đạt hay không đạt trên nhóm người tham gia này", không kèm khoảng tin cậy. Điểm hài lòng **không so sánh trực tiếp giữa các nhóm**, vì mỗi nhóm trả lời một câu hỏi khác nhau; thang đo dùng chung chỉ để mỗi nhóm có một cách trả lời thống nhất.

## Phụ lục A. Giả định và xác thực (Assumptions & Validation)

| Giả định | Ảnh hưởng nếu sai | Trạng thái xác thực | Hành động tiếp theo |
|---|---|---|---|
| Ước lượng tỷ trọng ở Mục 2.3.2 — khoảng 55% lượt do chính người bệnh thao tác, 45% do người nhà làm hộ — phản ánh đúng thực tế | Cỡ mẫu ở Mục 4.2 chia sai, nhóm quan trọng nhất bị lấy mẫu thiếu | Chưa xác nhận — là ước lượng suy từ bối cảnh, chưa đếm thật | Đếm lượt tiếp đón theo nhóm trong 2 tuần trước khi tuyển người tham gia |
| Các ngưỡng 80%, 90%, 4,0 và 4,5 là mức hợp lý cho bối cảnh này | Yêu cầu quá dễ nên không phát hiện vấn đề, hoặc quá khắt khe nên chặn nhầm | Chưa xác nhận — chưa từng đo nền tại bệnh viện | Đo ở vòng kiểm thử đầu rồi chốt lại toàn bộ ngưỡng Tạm thời |
| Ngưỡng sàn 50% cho USC-01 ở Mục 4.6 là mức tối thiểu hợp lý để coi sản phẩm còn đạt mục đích | Chặn nhầm một thiết kế dùng được, hoặc thả lọt một thiết kế mà nhóm chính không dùng nổi | Chưa xác nhận — do nhóm biên soạn đặt ra để vá lỗ hổng cổng nghiệm thu | Chốt lại cùng USC-01 sau vòng kiểm thử đầu |
| Ngưỡng 90 giây ở USC-03 áp dụng được cho nhóm yếu thế | Đặt chuẩn không công bằng với chính nhóm người dùng chính | Lấy từ brainstorm Mục 10 nhưng nguồn ghi rõ là tiêu chí sơ bộ | Tách kết quả theo nhóm sau vòng đầu, cân nhắc đặt ngưỡng riêng cho UG-01 |
| Thang 5 mức có hình khuôn mặt đo được mức hài lòng đáng tin với người đọc tiếng Việt hạn chế | Toàn bộ tám tiêu chí hài lòng mất giá trị nếu người tham gia hiểu khuôn mặt khác với ý định của câu hỏi | Đã chọn phương pháp nhưng chưa thử thực tế — vẫn là rủi ro phương pháp lớn nhất của bộ tiêu chí này | Thử trước bộ thang mặt cười với 2–3 người thuộc UG-01 trước khi chạy vòng chính |
| Phòng mô phỏng tái lập đủ mức ồn, ánh sáng lóa và áp lực hàng chờ để kết quả còn có ý nghĩa | Kết quả đạt trong phòng nhưng hệ thống vẫn hỏng khi ra sảnh thật | Chưa xác nhận — đã chọn mô phỏng làm phương án chính ở Mục 4.4 | Đo mức ồn và mật độ người thật tại sảnh giờ cao điểm để hiệu chỉnh phòng mô phỏng |
| Ki-ốt 32-inch đặt đứng bố trí được sao cho mọi thao tác nằm trong tầm với của người ngồi xe lăn | Phải sửa hoặc thay phần cứng sau khi đã lắp đặt | Chưa xác nhận — chuẩn đã chốt ở Mục 2.1.7 nhưng chưa kiểm trên ki-ốt thật | Đo tầm với trên mẫu ki-ốt trước khi chốt đơn hàng thiết bị |
| Nhân viên hành chính từ bộ phận khác thay thế được nhân viên tiếp đón mới cho phần đo tài liệu hướng dẫn | USC-26, USC-27 và USC-29 đo trên nhóm không đại diện, kết quả về tài liệu không dùng được | Chưa xác nhận — là giải pháp vá cho việc UG-03 chỉ có 3 người | Hỏi bệnh viện xem có nhân sự tiếp đón mới sắp nhận việc không — xem OQ-9 |
| Mẫu phiếu in hai vùng — vùng công khai chỉ có số thứ tự, vùng riêng in chữ nhỏ dưới đường gấp — được bệnh viện chấp nhận, và bốn trường bị cắt (lý do khám, khoa chỉ định, mức hưởng, số điện thoại) không thuộc diện bắt buộc in trên chứng từ viện phí | USC-06a và USC-06c không thể đạt, phải hạ từ Bắt buộc xuống Tạm thời và ghi lại lý do | Chưa xác nhận — mẫu hiện hành của bệnh viện in đủ cả bốn trường ở cùng cỡ chữ | Đối chiếu quy định chứng từ viện phí và hỏi phòng Tài chính kế toán trước khi chốt bản in

## Phụ lục B. Câu hỏi mở (Open Questions)

- [~] OQ-1: Ai là người dùng hoặc đại diện người dùng sẽ xác nhận bộ yêu cầu này? — Ngoài phạm vi vòng tài liệu này. Khối xác nhận ở Mục 0 được để trống có chủ đích thay vì ghi tên chưa có thật; mở lại khi tiếp cận được người dùng thật.
- [x] OQ-2: Tỷ trọng thật của bốn nhóm người dùng trong tổng lượt tiếp đón mỗi sáng? — Dùng ước lượng từ bối cảnh: khoảng 55% lượt do chính người bệnh thao tác, 45% do người nhà làm hộ, 3 nhân sự quầy và 2 điều dưỡng sảnh. Đã ghi vào Mục 2.3.2 kèm nhãn giả định và đưa vào Phụ lục A để đếm lại khi có điều kiện.
- [x] OQ-3: Đo mức hài lòng bằng cách nào cho người đọc tiếng Việt hạn chế? — Dùng thang 5 mức có hình khuôn mặt, người hỏi đọc câu hỏi thành tiếng và người tham gia chỉ tay, kèm bảng quy đổi khuôn mặt sang điểm thống nhất trước buổi test. Điểm không so sánh trực tiếp giữa các nhóm vì mỗi nhóm trả lời câu khác nhau.
- [x] OQ-4: Kiểm thử ở sảnh thật hay phòng mô phỏng? — Phòng mô phỏng là phương án chính với mức ồn, ánh sáng lóa và áp lực hàng chờ được tái lập; sảnh thật giờ cao điểm là phương án bổ sung nếu bệnh viện cho phép, và kết quả ở sảnh thật được ưu tiên khi hai bên lệch nhau.
- [x] OQ-5: Chuẩn trợ năng nào áp dụng cho ki-ốt? — WCAG 2.2 mức AA cho phần hiển thị, tương phản tối thiểu 4,5:1, vùng chạm tối thiểu 12 × 12 mm vật lý, mọi thao tác nằm trong tầm với của người ngồi xe lăn, và mọi thông tin âm thanh có bản hiển thị song song.
- [x] OQ-6: Đầu mối liên hệ chính thức cho tài liệu này? — Nhóm Powerpuff balls, đại diện là @Tuanne83.
- [x] OQ-7: Ai chốt lại các ngưỡng `Tạm thời` và trước mốc nào? — Nhóm biên soạn chốt sau vòng kiểm thử đầu tiên, phải xong trước khi lập đặc tả yêu cầu phần mềm.
- [ ] OQ-8: Thời gian chờ không thao tác trước khi ki-ốt xóa phiên là bao nhiêu, và cảnh báo gia hạn hiện ra ở giây thứ mấy? Mốc 60 giây nêu trong brainstorm xung đột trực tiếp với nhóm người dùng thao tác chậm hoặc run tay, nên cần quyết lại chứ không mang nguyên sang thiết kế.
- [ ] OQ-9: Bệnh viện có nhân sự tiếp đón mới sắp nhận việc để đo USC-26, USC-27 và USC-29 không? Nếu không thì việc dùng nhân viên hành chính bộ phận khác làm người thay thế có được chấp nhận không?
- [ ] OQ-10: Ai là người có thẩm quyền nghiệp vụ xác nhận bộ đáp án của các ca mẫu TS-04 và TS-06 (diện hưởng đúng) và ca mẫu TS-01 (phòng khám đúng)? Không có đáp án được xác nhận thì USC-12, USC-18 và USC-02 không kết luận được.
