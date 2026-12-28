# Tương tác & nhánh điều kiện lấy từ prototype Figma

> Nguồn: Figma `Pj30o3IkGS2p7bxzQ01Haa` — "UIUX - 2026.1", đọc bằng `get_interaction_context`
> (overview cho section `2:2`, detail cho từng nút có `CONDITIONAL`). Mọi thứ trong file này là
> **dữ liệu đọc từ Figma**, không phải suy đoán. Ngày đọc: 2026-12-21.

## 1. Bản đồ 11 section trong file Figma

Bản HTML hiện có **71 màn + 6 overlay**, phủ đủ cả 11 section.

| Section | Node | Màn (frame) | Màn HTML |
|---|---|---|---|
| 01 · Đăng ký vãng lai | `2:2` | 15 màn (01a → 06) | ✅ 15 · `s01a-off` → `s06` |
| 02 · Định tuyến triệu chứng | `28:32` | 07 Khám cho ai · 08 Vùng cơ thể · 09 Triệu chứng · 10 Hỏi thêm · 11 Cảnh báo cấp cứu · 12 Phòng khám gợi ý | ✅ 6 · `s07`–`s12` |
| 03 · Bảo hiểm y tế | `117:63` | 13 hi-checking · 14 hi-referral-ask · 15 hi-entitlement · 16 hi-gateway-timeout · 44 thẻ chưa hiệu lực · 45 thẻ hết hạn · 46 sai danh tính · 53 chuyển quầy | ✅ 8 · `s13`–`s16`, `s44`–`s46`, `s53` |
| 04 · Thanh toán | `117:64` | 17 pay-method · 18 pay-qr · 19 pay-timeout · 47 print-error-paid | ✅ 4 · `s17`–`s19`, `s47` |
| 05 · Đăng ký gia đình | `117:65` | 20 family-person-confirm · 21 family-add-or-finish · 22 family-summary · 23 family-tickets-printed | ✅ 4 · `s20`–`s23` |
| 06 · Web đặt lịch | `117:66` | **30 frame**: đăng nhập / khóa / đăng ký / chọn người / thêm người thân · 6 màn triệu chứng web · chọn giờ (3 biến thể) · trùng lịch · xác nhận (2) · QR giữ chỗ (2) · hết giờ · danh sách + sheet hủy (3 biến thể) · quyền riêng tư · overlay xem QR | ✅ 19 + 1 overlay · `s54`–`s71`, `ov30qr` |
| 07 · Check-in lịch hẹn | `154:207` | 32 checkin-scan · 32b checkin-manual · 33 checkin-confirm · 34 checkin-late · 35 checkin-notfound | ✅ 5 · `s32`, `s32b`, `s33`–`s35` |
| 08 · Hỗ trợ và tiếp tục | `94:102` | 36 help-requested · 52 kiosk-idle-warning · 52b cảnh báo đã thanh toán · 37 help-staff-mode (PIN / chẩn đoán) | ✅ 5 overlay · `ov36`, `ov52`, `ov52b`, `ov37pin`, `ov37diag` |
| 09 · Dự phòng offline | `160:555` | 38 ticket-provisional A (in được) · B (không in được) | ✅ 2 · `s38a`, `s38b` |
| 10 · Màn gọi số | `160:556` | 39 lobby-display · gọi lần 1 / lần 2 / qua lượt (1920×1080) | ✅ 3 · `s39a`–`s39c` |
| 11 · Xử lý ngoại lệ tại quầy | `161:286` | 40 desk-case-queue · 41 desk-case-detail (7 biến thể) · 42 desk-duplicate-check (2) · 43 desk-activated (1440×900) | ✅ 6 · `s40`, `s41`, `s42a`, `s42b`, `s43`, `s40off` |

Màn HTML ít hơn frame Figma ở chỗ **các frame chỉ khác nhau một trạng thái đã được gộp** và render
động (7 biến thể ca ở quầy gộp vào `s41`, ba biến thể danh sách lịch hẹn gộp vào `s64`…). Không có
frame nào bị bỏ: mọi `nodeId` đích đều có trong bảng `FIGMA_NODE` hoặc `FIGMA_OV` của prototype.

## 2. Biến prototype (Figma variables) và ý nghĩa

Figma chỉ trả `VariableID`, không trả tên; ý nghĩa dưới đây suy ra từ **cách dùng trong biểu thức**
và đã được kiểm chéo ở nhiều nút khác nhau.

| VariableID | Kiểu | Ý nghĩa | Tên dùng trong HTML |
|---|---|---|---|
| `94:162` | số | Nhu cầu chọn ở 01b: **1** = Lấy số khám · **2** = Nhóm gia đình · (3 = đã đặt lịch, đi Flow 07) | `FV.need` |
| `94:164` | số | Số người **đã đăng ký xong** trong nhóm (0–4) | `FV.doneCount` |
| `117:215` | số | Chỉ số người **đang** đăng ký (1–4) | `FV.memberIdx` |
| `117:217` | bool | Đang quay lại tiếp tục nhóm dở (`resume`) | `FV.resumeFamily` |
| `117:216` | bool | Đang trong một lượt đăng ký | `FV.inFlow` |
| `18:857` | chuỗi | Nội dung ô nhập tay | `MV` |
| `18:862` | bool | Ô nhập **đã hợp lệ** (đủ ký tự) | `mOK(MV)` |
| `117:212` / `117:213` | chuỗi | Họ tên / năm sinh hiện ra ở màn 04 | `FV.name` / `FV.birth` |
| `18:863` / `18:864` | màu | Nền + chữ nút "Tiếp tục" khi disabled (`#e2e8f0` / `#94a3b8`) | class `btn-disabled` |
| `117:231`–`117:234` | chuỗi | Số tiền + diễn giải phí (50.000 đ · "Phí công khám đầu buổi") | *(Flow 04)* |
| `48:39`–`48:83` | hỗn hợp | 15 ô ký tự của bàn phím (giá trị · thứ tự · đã nhập) | gộp vào `MV` |

**Dữ liệu mẫu 4 thành viên nhóm** (gán theo `117:215`):

| idx | Họ tên | Năm sinh |
|---|---|---|
| 1 | NGUYỄN VĂN AN | 1948 |
| 2 | HOÀNG THỊ HOA | 1987 |
| 3 | LÒ VĂN BÌNH | 1979 |
| 4 | LÒ THỊ LAN | 1985 |

## 3. Chuyển màn đơn giản (NAVIGATE_TO, không điều kiện)

Chuyển cảnh Figma dùng **SMART_ANIMATE · EASE_OUT · 0.25s** (overlay là 0.20s) — HTML đã tái hiện
bằng animation `figSmart` 0.25s ease-out.

| Màn | Thao tác | Đi đến |
|---|---|---|
| 01a chưa đồng ý | chạm ô đồng ý | 01a đã đồng ý |
| 01a đã đồng ý | chạm ô đồng ý (bỏ tích) | 01a chưa đồng ý |
| 01a đã đồng ý | Tiếp tục | 01b |
| 01b | "Xem lại thông tin đồng ý" | 01a đã đồng ý |
| 02a / 02b | Nhập tay | 03a |
| 02b | *sau một khoảng chờ* | 02a |
| 03a | phím **ABC** | 03d |
| 03d | phím **123** | 03a |
| 03b / 03c | bất kỳ phím số nào | 03a (ghi ký tự rồi quay lại màn nhập) |
| 03b / 03c / 03d | Quay lại | 02a |
| 04 | Quay lại · "Không phải tôi" | 02a |
| 04 | "Đúng là tôi" | 05a |
| 05a / 05a2 / 05b / 05c | Quay lại | 04 |
| 05a / 05a2 | "Sửa diện ưu tiên" | 05b |
| 05b | chọn 1 trong 4 diện | 05c |
| 05c | chạm từng diện | *ở lại, chỉ đổi biến* |
| 05a / 05a2 / 05c | Xác nhận ưu tiên · Tiếp tục | **07 · Khám cho ai** (Flow 02) |
| 06 | Hoàn tất | 01a chưa đồng ý |
| mọi màn | "Gọi điều dưỡng hỗ trợ" | overlay **36 · help-requested** |
| mọi màn | *không thao tác lâu* | overlay **52 · kiosk-idle-warning** |
| mọi màn | phím tắt bàn phím | overlay **37 · help-staff-mode · nhập PIN** |

> Lưu ý đã sửa trong HTML: trước đây 05a/05c nối thẳng sang 06 — **sai**. Figma nối sang
> *07 · Khám cho ai*; màn 06 chỉ tới sau khi đi hết nhánh triệu chứng / thanh toán.

## 4. Các nhánh ĐIỀU KIỆN (CONDITIONAL) — phần cốt lõi

### 4.1 Nút "Tiếp tục" ở màn nhập tay (03a `18:1470`, 03c `18:1527`, 03d `18:1500`)

```
nếu KHÔNG hợp lệ            → không làm gì (nút disabled)
nếu input == "000000000000" → mở overlay 36 · help-requested      ← mã test
nếu nhu cầu KHÔNG ∈ {1,2}   → sang 04 · Xác nhận danh tính
ngược lại (nhu cầu ∈ {1,2}):
    nếu doneCount < 4 và KHÔNG resume:
        inFlow = true; resume = false; memberIdx = doneCount + 1
    gán tên/năm sinh theo memberIdx (bảng 4 thành viên ở Mục 2)
    nếu doneCount < 4 HOẶC resume → 20 · family-person-confirm
    ngược lại                     → 21 · family-add-or-finish (4/4 người)
```

### 4.2 Nút "Quay lại" ở màn nhận diện (02a `18:1451`, 02b `18:1453`)

```
nếu nhu cầu ∈ {1,2} và resume                      → 20 · family-person-confirm
nếu nhu cầu ∈ {1,2} và !resume và doneCount > 0    → inFlow = false → 21 · family-add-or-finish
nếu !resume và (nhu cầu ∉ {1,2} hoặc doneCount==0) → inFlow = false → 01b · Chọn nhu cầu
```

### 4.3 Ba thẻ nhu cầu ở 01b

```
"Lấy số khám"             (18:1456) → need = 1 · reset 20 biến nhập → 02a
"Đã đặt lịch hẹn trước"   (94:200)  → 32 · checkin-scan (Flow 07)
"Đăng ký cho nhóm gia đình"(94:201) → need = 2 · reset ~85 biến (nhập, phí, 4 hồ sơ) → 02a
```

### 4.4 Nút "Đăng ký thêm cho người thân" ở màn 06 (`94:208`)

```
nếu doneCount < 4:
    reset toàn bộ biến nhập + phí + trạng thái 4 hồ sơ
    need = 2 · resume = false · inFlow = false
    phí = "50.000 đ" · "Phí công khám đầu buổi" · phòng mặc định "Phòng 03 · Tầng 1"
    → 02a · Nhận diện
ngược lại → không làm gì (đã đủ 4/4)
```

### 4.5 Từng phím số/chữ (03a `18:1458`…, 03d `18:1472`…)

Mỗi phím là một chuỗi 17 khối `CONDITIONAL`: tìm ô trống đầu tiên trong 15 ô
(`48:39`…`48:83`), ghi ký tự vào ô đó, tăng bộ đếm, rồi bật `18:862` khi đủ ký tự —
tức là **mô phỏng một ô nhập thật bằng biến**. Bản HTML thay 15 ô biến đó bằng một chuỗi `MV`
và tính `mOK(MV)`; hành vi nhìn thấy được là như nhau.

Phím **Xoá từng ký tự** (`18:1469`): xoá ô cuối cùng đang có ký tự, tắt `18:862`.
Nút **"× Xoá toàn bộ"** (`48:84`): xoá cả 15 ô + đưa về **03a**.

## 4bis. Flow 02 · Định tuyến triệu chứng (section `28:32`, 55 tương tác)

Sáu màn: `18:693` (07 · Khám cho ai) · `18:719` (08 · Chọn vùng cơ thể) · `18:771` (09 · Chọn
triệu chứng) · `30:26` (10 · Hỏi thêm) · `30:52` (11 · Cảnh báo cấp cứu) · `40:26` (12 · Chỉ đường).

**Chuyển màn đơn giản**

| Màn | Thao tác | Đi đến |
|---|---|---|
| 07 | chọn 1 trong 3 đối tượng (người lớn / trẻ em / phụ nữ mang thai) | 08 |
| 07 | Quay lại | 05a (hoặc 05c nếu vào từ đó) |
| 08 | chạm 1 trong 5 vùng (đầu-mặt-cổ · ngực · bụng · tay-chân · da) | 09 |
| 08 | Quay lại | 07 |
| 09 | "Không có mục nào khớp" | 12 · Chỉ đường (khám tổng quát) |
| 09 | Quay lại | 08 |
| 10 | trả lời Có / Không | 11 (nếu Có, dấu hiệu nặng) · 12 (nếu Không) |
| 11 | "Đi tới phòng cấp cứu" | 12 |
| dải cấp cứu mọi màn Flow 02 | chạm dải đỏ | **11 · Cảnh báo cấp cứu** |

**Nhánh điều kiện: ma trận triệu chứng**

Bốn thẻ triệu chứng ở màn 09 **không cố định** — Figma dùng 4 biến (`18:867`–`18:870`) và mỗi nút
vùng cơ thể ở màn 08 gán lại cả 4 theo cặp *(đối tượng khám × vùng cơ thể)*:

| Vùng | Người lớn | Trẻ em | Phụ nữ mang thai |
|---|---|---|---|
| Đầu, mặt, cổ | Đau đầu · Chóng mặt · Sốt · Đau họng | Sốt · Đau tai · Đau họng · Đau đầu | Đau đầu · Chóng mặt · Sốt · Đau họng |
| Ngực | Ho · Khó thở · Đau ngực · Hồi hộp | Ho · Thở khò khè · Sốt · Đau ngực | Ho · Khó thở · Đau ngực · Hồi hộp |
| Bụng | Đau bụng · Buồn nôn · Tiêu chảy · Đầy bụng | Đau bụng · Nôn · Tiêu chảy · Táo bón | Đau bụng · Buồn nôn · Đầy bụng · Táo bón |
| Tay, chân | Đau tay chân · Đau khớp · Tê bì · Sưng tay chân | Đau tay chân · Sưng tay chân · Đau khớp · Tê bì | Đau tay chân · Tê bì · Sưng tay chân · Chuột rút |
| Da | Ngứa · Nổi mẩn · Sưng đỏ · Tổn thương da | Ngứa · Nổi mẩn · Mụn nước · Sưng đỏ | Ngứa · Nổi mẩn · Sưng đỏ · Tổn thương da |

```
chạm nút vùng cơ thể ở màn 08:
    nhãn vùng (18:866) = tên vùng vừa chọn
    bốn ô triệu chứng = tra bảng trên theo (đối tượng 18:865, vùng vừa chọn)
    → sang 09

chạm 1 thẻ triệu chứng ở màn 09:
    nếu triệu chứng == "Khó thở" → 10 · Hỏi thêm (sàng lọc dấu hiệu nặng)
    ngược lại                    → 12 · Chỉ đường
```

Bản HTML tái hiện đúng bảng này bằng đối tượng `SYMPTOMS[đối tượng][vùng]` và hàm
`pickWho` / `pickRegion` / `pickSymptom`.

## 4ter. Flow 03 · Bảo hiểm y tế (section `117:63`, 59 tương tác)

Tám màn: `62:26` (13 · đang tra cứu) · `62:45` (14 · hỏi phiếu chuyển tuyến) · `62:71`
(15 · quyền lợi) · `62:97` (16 · cổng BHYT chậm) · `62:123` (44 · thẻ chưa hiệu lực) ·
`62:149` (45 · thẻ hết hạn) · `62:175` (46 · thông tin chưa khớp) · `62:201` (53 · chuyển quầy).

**Hai biến mới chi phối toàn luồng**

| Biến Figma | Ý nghĩa suy ra | Giá trị |
|---|---|---|
| `117:68` | **kịch bản tra cứu BHYT** | 0 đủ quyền lợi · 1 cổng chậm · 2 mất mạng · 3 thẻ chưa hiệu lực · 4 thẻ hết hạn · 5 sai danh tính · 6 cần giấy chuyển tuyến · 7 ngoại tuyến |
| `117:69` | **ngữ cảnh gọi màn BHYT** | 0 vãng lai 1 người · 1 nhóm gia đình · 2 nhóm xem tổng hợp · 3 check-in lịch hẹn |
| `160:378` | còn kết nối mạng | đúng/sai |
| `154:206` | số phút tới giờ hẹn | dùng ở nhánh check-in |

Figma đặt `117:68` bằng **phím 1–7** ngay trên màn 13 (công cụ của người trình bày). Bản HTML
giữ đúng cơ chế đó, kèm một hàng nút bấm ngoài khung kiosk cho ai không dùng bàn phím.

**Nhánh điều kiện 1 — màn 13 chờ xong thì đi đâu (`94:212`, sau 10 giây)**

```
kịch bản = 0 → gán 3 dòng nội dung quyền lợi → 15 · quyền lợi
kịch bản = 1 → 16 · cổng BHYT phản hồi chậm
kịch bản = 2 và còn mạng    → 47 · offline-fallback (Flow 09)
kịch bản = 2 và mất mạng    → 48 · offline-ticket   (Flow 09)
kịch bản = 3 → 44 · thẻ chưa có hiệu lực
kịch bản = 4 → 45 · thẻ đã hết hiệu lực
kịch bản = 5 → 46 · thông tin chưa khớp
kịch bản = 6 → 14 · hỏi phiếu chuyển tuyến
```

> Bản HTML rút thời gian chờ xuống 2,2 giây để thử nhanh; mọi nhánh giữ nguyên.

**Nhánh điều kiện 2 — nút hội tụ lớn (`94:213` ở màn 15, và bản sao ở 16 / 44 / 45)**

Đây là chỗ bốn màn cùng gọi một khối điều kiện duy nhất:

```
ngữ cảnh = 0 (vãng lai một người):
    kịch bản = 7 → còn mạng ? 47 · offline-fallback : 48 · offline-ticket
    ngược lại    → đã xong 1 người → 06 · đã in phiếu khám
ngữ cảnh = 2 → 22 · family-summary
ngữ cảnh = 3 (check-in lịch hẹn):
    còn hơn 20 phút tới giờ hẹn → 34 · checkin-too-early
    ngược lại                   → đã xong 1 người → 06 · đã in phiếu khám
ngữ cảnh = 1 (nhóm gia đình):
    đang giữa luồng một người → đánh dấu người đó "Có mặt · Phòng 03 · Tầng 1",
                                cộng bộ đếm (tối đa 4), cập nhật dòng "n/4",
                                bật nút "Kết thúc" khi đã ≥2 người,
                                khoá nút "Thêm người" khi đủ 4 → 21 · family-add-or-finish
    không ở giữa luồng        → 21 · family-add-or-finish
```

**Nhánh điều kiện 3 — các lối ra quầy**

| Màn | Nút | Đi đến |
|---|---|---|
| 14 | Có, tôi có bản giấy | 53 · chuyển quầy |
| 14 | Không có bản giấy | 15 · quyền lợi (diện dịch vụ) |
| 44 | Ra quầy để được tư vấn | 53 · chuyển quầy |
| 45 | Ra quầy tiếp đón | 53 · chuyển quầy |
| 46 | Đã hiểu, ra quầy tiếp đón | 53 · chuyển quầy |
| 53 | Tôi đã hiểu | **01a · màn chờ** (kết thúc phiên, cả hai nhánh) |
| mọi màn Flow 03 trừ 13 | dải cấp cứu | 11 · cảnh báo cấp cứu |

> Màn 53 có cờ `366:208` ghi nhớ "đã in phiếu chuyển quầy lần đầu": lần đầu in phiếu đầy đủ,
> lần sau đổi nội dung sang "Hàng đợi xác minh". Hai nhánh đều quay về màn chờ nên bản HTML
> chỉ giữ hành vi quay về, không tái hiện cờ này.

> Màn 13 là màn **duy nhất** không có thanh ngôn ngữ, nút giọng nói và dải cấp cứu — đúng theo
> Figma (`62:27` chỉ có logo và tên bệnh viện), vì lúc đó máy đang chờ hệ thống trả lời.

## 4quater. Flow 04 · Thanh toán (section `117:64`, 31 tương tác)

Bốn màn: `63:26` (17 · chọn cách đóng phí) · `63:52` (18 · quét mã QR) · `63:78` (19 · mã QR hết
hạn) · `63:104` (47 · đã thu tiền nhưng in lỗi).

### Biến riêng của flow này

| Biến | Ý nghĩa suy ra | Giá trị |
|---|---|---|
| `117:166` | máy in đang hỏng | đúng/sai |
| `117:158` · `117:159` | phút và giây của đồng hồ mã QR | số |
| `117:160` | chuỗi hiển thị "m:ss" | chữ |
| `117:161` | số thứ tự phiên QR | số, tăng mỗi lần lấy mã |
| `117:162` | dòng "Phiên QR n · Minh họa, không dùng để chuyển tiền" | chữ |
| `117:208` | cờ lật để khởi động lại đồng hồ | đúng/sai |
| `117:167` | nhóm gia đình đã trả tiền chung | đúng/sai |

### Lối vào flow

Có hai lối, một thật và một là phím kịch bản:

1. **Lối thật** — nút "Xác nhận và In tất cả" ở màn 22 (`117:274`): nhóm còn người phải tự trả phí
   dịch vụ thì sang màn 17 (xem Mục 4quinquies).
2. **Phím kịch bản** — màn 15 (`62:71`) có `94:214` (ON_KEY_DOWN) dẫn thẳng sang màn 17. Figma không
   trả về phím nào được gán, nên bản HTML chọn phím **P** và ghi rõ đây là phím demo.

Các nút "Tôi đã hiểu" của Flow 03 **không** dẫn sang Flow 04 — đã đọc hết 18 nhánh của `94:213` và
15 nhánh của `117:156`, không nhánh nào trỏ `63:26`.

### Số tiền là BIẾN, không phải 50.000đ cứng

Màn 22 đặt `117:231` = (số người tự trả × 50).000 đ, `117:233` = "Số tiền cần đóng: …",
`117:234` = "Số tiền đã nhận: …", `117:232` = "Phí dịch vụ gộp của nhóm". Ba màn 17 / 18 / 47 đọc
các biến này. Nhóm 3 người tự trả thì màn 17 hiện 150.000 đ, không phải 50.000 đ.

### Nhánh ở màn 17 — nút "Quét mã QR ngân hàng" (`94:215`)

| Điều kiện | Hành động |
|---|---|
| `117:166` đúng (máy in hỏng) | sang thẳng màn 47 — không cho quét, vì in không ra phiếu |
| ngược lại | đặt đồng hồ 3:00, tăng số phiên QR, lật `117:208`, sang màn 18 |

Nút "Đóng tiền mặt tại quầy" đi thẳng sang màn 06 (đã in phiếu khám), đặt số người đã xong = 1.

### Đồng hồ mã QR (`117:192`, chạy mỗi 0,95 giây trên màn 18)

1. giây − 1; nếu giây về 0 thì phút − 1 và giây = 60.
2. ghép chuỗi "m:ss" — giây nhỏ hơn 10 thì chèn số 0 ở trước.
3. khi về 0:00 → sang màn 19 (mã hết hạn).

### Nhánh "thanh toán thành công" (`94:217`, AFTER_DELAY 4 giây trên màn 18)

| Điều kiện | Đi đâu |
|---|---|
| `117:167` đúng, HOẶC ngữ cảnh = nhóm gia đình, HOẶC nhu cầu = 1 hoặc 2 | 23 · family-tickets-printed (`63:276`, Flow 05) |
| còn lại | đặt số người đã xong = 1, sang màn 06 |

### Phím tắt kịch bản trên màn 18

| Phím (Figma / HTML) | Hành động |
|---|---|
| E | ép mã hết hạn ngay → màn 19 |
| phím khác (`117:206`) / HTML dùng **F** | đặt cờ máy in hỏng → màn 47 |

### Các lối ra

| Màn | Nút | Đi đâu |
|---|---|---|
| 17 | Quay lại | về 20 · family-person-confirm nếu đang trong luồng nhóm, còn lại về màn 06 |
| 18 | Đổi cách thanh toán | về màn 17 |
| 19 | Lấy mã QR mới | đặt lại đồng hồ, tăng phiên, về màn 18 |
| 19 | Chuyển sang đóng tiền mặt tại quầy | về màn 06 |
| 47 | Ra quầy nhận phiếu | 13 lệnh đặt biến rồi sang 53 · chuyển quầy (`62:201`) |

> Màn 19 và 47 đều **không** đặt lại trạng thái đăng ký — đúng tinh thần "đăng ký vẫn còn nguyên"
> và "quý khách không cần đóng tiền lại" ghi trên màn.

## 4quinquies. Flow 05 · Đăng ký gia đình (section `117:65`, 27 tương tác)

Bốn màn: `63:198` (20 · xác nhận người thân vừa quét) · `63:224` (21 · thêm người hay kết thúc) ·
`63:250` (22 · kiểm tra danh sách nhóm) · `63:276` (23 · đã in phiếu cho cả nhóm).

> Nhánh `ctx = 2` của màn 15/16 trỏ tới `63:430` chứ không phải `63:250`. Hai id này cùng dẫn tới
> màn tổng hợp, bản HTML gộp cả hai về một màn.

### Biến riêng của flow này

| Biến | Ý nghĩa suy ra |
|---|---|
| `117:214` | ô "đang chờ ngoài xe / vắng mặt" trên màn 20, **chưa lưu** |
| `478:208` … `478:211` | cờ vắng mặt **đã lưu** của người thứ 1 … 4 |
| `117:246` · `117:251` · `117:256` · `117:261` | cờ "người thứ n đã đăng ký xong" |
| `282:211` | số phiếu đếm được từ 4 cờ trên |
| `282:212` | chuỗi "Đã in n phiếu cho cả nhóm" |
| `117:230` | số người trong nhóm phải tự trả phí dịch vụ |

### Màn 20 — nút "Xác nhận" (`117:267`)

Lưu `117:214` vào ô của người thứ `117:215` (bốn nhánh, mỗi nhánh một người), đặt `117:216` (đang
trong luồng một người) = đúng, rồi sang **07 · khám cho ai** (`18:693`) — tức mỗi người thân đều đi
trọn vòng định tuyến triệu chứng rồi mới quay lại.

Nút "Quét nhầm, quét lại" (`94:209`) đặt lại hai biến và quay về **02a · chờ quét** (`18:407`).

### Màn 21 — hai nút

| Nút | Điều kiện | Hành động |
|---|---|---|
| Thêm người thân (`117:268`) | đã đăng ký < 4 **và** nút không bị khoá (`117:223`) | đặt nhu cầu = 2 (nhóm gia đình), về 02a quét người tiếp theo |
| Thêm người thân | đã đủ 4 | **không làm gì** — nút chuyển nền xám `#e2e8f0`, chữ `#94a3b8` |
| Kết thúc, xem tổng hợp (`117:269`) | — | Đếm lại ba con số rồi mới sang màn 22 — xem bảng ngay dưới |

19 lệnh đặt biến và điều kiện của `117:269` quy về ba phép đếm và bốn dòng chữ:

| Biến | Cách đếm | Hiện ở đâu |
|---|---|---|
| `94:164` số người trong danh sách | cộng 1 cho mỗi người đã đăng ký (`117:246` · `251` · `256` · `261`) | tiêu đề màn 22 "Kiểm tra danh sách {N} người" (`117:220`) |
| `117:229` số phiếu in được | cộng 1 khi người đó **đã đăng ký và có mặt** (`117:247` · `252` · `257` · `262`) | dòng ghi chú màn 22 (`117:222`) và tiêu đề màn 23 "Đã in {P} phiếu cho cả nhóm" (`117:221`) |
| `117:230` số người diện dịch vụ | cộng 1 khi người đó **đã đăng ký, có mặt và thuộc diện dịch vụ** (`117:248` · `253` · `258` · `263`) | số tiền phải đóng khi bấm "Xác nhận và In tất cả" |

Hai dòng chữ đổi theo số phiếu: còn người có mặt thì ghi chú là "In {P} phiếu cho {P} người có mặt."
và nhãn nút là "Xác nhận và In tất cả"; không ai có mặt thì ghi chú đổi thành "Chỉ giữ chỗ; không in
phiếu cho người vắng mặt." và nhãn nút thành "Xác nhận giữ chỗ" (`117:228`). Việc chuyển sang màn 22
còn phụ thuộc `117:226` — danh sách rỗng thì **nút không làm gì**.

Khối cảnh báo **E-012 · "Đã đủ 4 người trong phiên"** (vạch cam bên trái) chỉ hiện khi đủ 4. Dòng
nhắc dưới đổi theo số người: dưới 2 người là "Thêm ít nhất một người thân để đăng ký nhóm", từ 2
người trở lên là "Chạm *Kết thúc, xem tổng hợp* để kiểm tra cả nhóm".

### Màn 22 — nút "Xác nhận và In tất cả" (`117:274`) — ba nhánh

| Điều kiện | Đi đâu |
|---|---|
| số người đã đăng ký = 0 | 44 · màn chờ sảnh (`94:157`, Flow 10) |
| đã đăng ký > 0 **và** `117:230` = 0 (không ai phải trả tiền) | 23 · đã in phiếu nhóm (`63:276`) |
| `117:230` > 0 | tính tiền = `117:230` × 50.000 đ, đặt nhãn "Phí dịch vụ gộp của nhóm", bật cờ nhóm-đã-trả `117:167`, sang **17 · chọn cách đóng phí** (`63:26`) |

Bốn nút "Sửa" (`117:270`…`117:273`) đều đặt 6 biến rồi quay về màn 20 với đúng người đó.

### Màn 23 — đếm phiếu (`282:218`, AFTER_DELAY 0,001 giây)

Đặt bộ đếm về 0 rồi cộng 1 cho mỗi cờ `117:246` / `117:251` / `117:256` / `117:261` đang bật, sau đó
ghép tiêu đề "Đã in {n} phiếu cho cả nhóm". Nút "Hoàn tất" (`346:210`) về màn chờ `3:2`.

### Khác biệt hình thức

- Màn 22 và 23 **không có dải cấp cứu** (Figma không đặt node đó) — khác ba màn còn lại của flow.
- Badge **"Vắng mặt"** (nền `#fef3c7`, chữ `#78350f`) chỉ hiện ở thẻ người được đánh dấu vắng.
- Màn 23 dùng dấu tích xanh **128px** (`63:376`), khác badge 96px của Flow 03 — và file SVG cũng
  khác bản ở `flow01/`, đã kiểm bằng `cmp` nên tải riêng vào `assets/flow05/`.

### Phím demo của bản HTML (KHÔNG có trong Figma)

Phím **G** trên màn 21/22/23 nạp sẵn nhóm 4 người (người thứ 4 vắng mặt) để xem trạng thái đầy mà
không phải quét lần lượt bốn lượt.

## 4sexies. Flow 07 · Check-in lịch hẹn (section `154:207`, 38 tương tác)

Năm màn: `94:119` (32 · quét mã hẹn) · `154:224` (32b · nhập mã bằng tay) · `154:289` (33 · xác nhận
lịch hẹn) · `154:331` (34 · trễ hơn 20 phút) · `154:368` (35 · không tìm thấy lịch hẹn).

### Biến riêng của flow này

| Biến | Ý nghĩa |
|---|---|
| `154:200` | Sáu chữ số đang nhập (chuỗi) |
| `154:201` | Số ký tự đã nhập (0–6) |
| `154:203` / `154:204` / `154:205` | Mã hẹn · họ tên · khung giờ hiển thị ở màn 33 |
| `154:206` | Số phút lệch so với giờ hẹn — quyết định đi màn 33 hay 34 |
| `126:29` / `126:31` | Đã đặt lịch qua web · lịch web còn hiệu lực (đặt ở Flow 06) |
| `126:33` / `126:35` | Có sẵn lịch mẫu mã `001236` · `001237` |
| `126:639` / `126:640` / `126:641` | Họ tên · ngày · khung giờ lấy từ đặt lịch web |

### Quét mã QR lịch hẹn (`154:406`, trên vùng quét màn 32)

| Điều kiện | Kết quả |
|---|---|
| `126:29` bật **và** `126:31` bật | Nạp dữ liệu web (`126:639/640/641`), lệch giờ 20 phút → màn 33 |
| `126:29` tắt | Nạp mẫu `HEN-001234` · Nguyễn Văn An · 09/12/2026 09:00–09:30 → màn 33 |
| `126:29` bật nhưng `126:31` tắt (lịch đã huỷ) | → màn 35 |

### Tra cứu bằng mã 6 số (`154:422`, nút "Tra cứu lịch hẹn" màn 32b)

| Mã nhập | Kết quả |
|---|---|
| `001234`, chưa đặt web | `HEN-001234` · Nguyễn Văn An · 09/12/2026 09:00–09:30, lệch 20 phút → màn 33 |
| `001234`, đã đặt web còn hiệu lực | Lấy tên/ngày/giờ từ biến web → màn 33 |
| `001236` | `HEN-001236` · Nguyễn Văn An · 09/12/2026 08:00–08:30, lệch 20 phút → màn 33 |
| `001237` | `HEN-001237` · Lò Thị Lan · 07/12/2026 14:00–14:30, **lệch 21 phút** → màn 33 rồi sang 34 |
| Đủ 6 số nhưng không khớp | → màn 35 |

Ngưỡng **20 phút** là mốc phân nhánh: lệch đúng 20 thì vào được, lệch 21 thì rơi sang màn 34.

### Các lối ra

| Nút | Node | Đi đâu |
|---|---|---|
| Xác nhận, Check-in (màn 33) | `154:425` | Đặt ngữ cảnh `117:69`=3, kịch bản BHYT `117:68`=0 → màn 13 (Flow 03) |
| Tôi đã hiểu, Nhận số mới (màn 34) | `154:426` | → màn 06 (đã in phiếu khám) |
| Chuyển sang đăng ký khám vãng lai (màn 35) | `154:427` | 6 lệnh đặt biến đưa về trạng thái vãng lai → màn 02a |
| Nhập mã bằng tay (màn 32) | `154:410` | → màn 32b |
| Quay lại | `94:199` / `154:423` / `154:424` | → màn 01b · màn 32 · màn 32 |

### Khác biệt hình thức

- Header của Flow 07 dùng **ô "Việt" nền xanh đặc chữ trắng**, dòng phụ cỡ 24px — khác Flow 01–05
  (ô "Việt" nền xám `#e2e8f0`, viền 2px xanh, chữ đen). Bản HTML tách bằng lớp `.hdr.solid`.
- Flow 07 xếp nội dung bằng **auto-layout dọc** chứ không phải toạ độ tuyệt đối như các flow khác,
  nên bản HTML tái hiện bằng `flex-direction:column` thay vì `position:absolute`.
- Bốn ảnh SVG (`qr-appointment`, `scan-corners`, `clock-late`, `warn-notfound`) đã đối chiếu `cmp`
  với bản ở `flow03/`: khác file nên tải riêng vào `assets/flow07/`.

## 4septies. Flow 09 · Dự phòng offline (section `160:555`, 6 tương tác)

Hai màn: `117:90` (38A · phiếu tạm, máy in chạy được) · `160:200` (38B · phiếu tạm, máy in hỏng).

### Không có nhánh điều hướng riêng

Cả 6 tương tác của section đều là **trigger toàn cục**, lặp y hệt trên hai màn:

| Trigger | Hành động |
|---|---|
| `AFTER_DELAY` (`117:152`) | Mở overlay nhắc không thao tác `158:297` |
| `ON_KEY_DOWN` (`158:408`) | 4 lệnh đặt biến rồi mở overlay chế độ nhân viên `158:156` |
| Nhấn "Gọi điều dưỡng hỗ trợ" (`94:165`) | Mở overlay `94:103` (Flow 08) |

Nghĩa là **đây là điểm cuối của luồng** — người bệnh không bấm đi đâu được nữa, phải cầm mã ra quầy
tiếp đón. Hai màn chỉ khác nhau ở cách trao mã, không khác ở điều hướng.

### Lối vào từ Flow 03

Flow 03 chọn một trong hai màn theo biến `160:378` (còn mạng): còn mạng thì `117:90`, mất mạng thì
`160:200`. Bản HTML giữ nguyên nhánh này ở hai chỗ gọi (`HI.online ? '117:90' : '160:200'`).

### Khác nhau giữa 38A và 38B

| | 38A · in được | 38B · không in được |
|---|---|---|
| Câu dẫn | "Mời mang **phiếu này** tới quầy tiếp đón." | "Mời mang **mã này** tới quầy tiếp đón." |
| Câu phụ | "Nhận phiếu tạm tại khe in bên dưới." | "Quý khách có thể đọc hoặc chụp lại mã." |
| Khối mã | Hình tờ phiếu 716×438, nền trắng, có nhãn "PHIẾU TẠM", đường xé và hai khuyết giấy hai bên | Khối phẳng 936×426 nền `#f8fafc`, chỉ có vạch cam 84×8 ở đỉnh |
| Cỡ mã tra cứu | 104px | **180px** — to hơn để đọc hoặc chụp từ xa |

### Khác biệt hình thức

- Header của Flow 09 **không có ô ngôn ngữ và nút Giọng nói** — chỉ còn logo và tên bệnh viện.
  Bản HTML dùng `data-bare-hdr`.
- Hai màn **không có dải cấp cứu**, không có nút "Quay lại", không có thanh "Bước N/7".
- Nút "Gọi điều dưỡng hỗ trợ" nằm ở `top:176` như các flow khác.
- Màu cảnh báo riêng: nền khối `#fff8e8` (nhạt hơn `--warn-bg` của Flow 07), dải và viên nhãn `#f59e0b`.
- Hai ảnh SVG (`wifi-signal`, `off-slash`) tải vào `assets/flow09/`; bản `wifi-signal` của 38A và 38B
  đã đối chiếu `cmp` là **giống hệt** nên chỉ giữ một file.

## 4octies. Flow 08 · Hỗ trợ và tiếp tục (section `94:102`, 25 tương tác)

Năm **lớp phủ (overlay)**, không phải màn riêng: `94:103` (36 · điều dưỡng đang tới) · `94:110`
(52 · cảnh báo không thao tác) · `117:176` (52b · cảnh báo không thao tác khi đã thanh toán) ·
`158:156` (37 · chế độ điều dưỡng, nhập PIN) · `158:200` (37 · chế độ điều dưỡng, chẩn đoán).

### Biến riêng của flow này

| Biến | Ý nghĩa |
|---|---|
| `158:243` | Đang có giao dịch **đã thu tiền nhưng chưa nhận phiếu** |
| `158:239` | Giá trị số của mã PIN đang nhập (cộng dồn theo `giá trị × 10 + chữ số`) |
| `158:240` | Số chữ số đã nhập (0–4) |
| `158:241` | Chuỗi hiển thị ô PIN (`–   –   –   –` → `●   ●   ●   ●`) |
| `158:242` | Dòng nhắc dưới bàn phím |
| `158:236` / `158:237` / `158:238` | Nhãn lý do, mô tả và cờ dùng cho màn quầy khi chuyển ca |

### Cảnh báo không thao tác (`94:198`, AFTER_DELAY **20 giây**)

| Điều kiện | Kết quả |
|---|---|
| `158:243` bật (đã thu tiền) | Tắt cờ, bật máy-in-hỏng `117:166`, đặt nhãn hàng đợi "Hàng đợi nhận phiếu in lại" / "MÃ GIAO DỊCH" / "Đã thu tiền · Không thu lại" và mã `GD-001234` → sang màn quầy `117:107` |
| Ngược lại | **Đặt lại toàn bộ** (~100 biến: nhu cầu, nhóm gia đình, triệu chứng, 15 ô bàn phím, tiền, …) rồi về màn chờ `3:2` |

Hai nút của overlay này: "Cần thêm thời gian" (`94:196`) tắt cờ rồi đóng overlay; "Gọi điều dưỡng"
(`158:327`) tắt cờ rồi **đổi overlay** sang `94:103`.

### Cảnh báo khi đã thanh toán (`117:176`)

Cùng mốc 20 giây (`117:200`) nhưng **không đặt lại gì** — luôn sang màn quầy `117:107` kèm mã giao
dịch. "Tiếp tục xem mã giao dịch" (`94:196`) chỉ đóng overlay; "Ra quầy nhận phiếu" (`117:199`) sang
thẳng màn quầy. Thông điệp cốt lõi: **không cần đóng tiền lại**.

### Chế độ điều dưỡng — bàn phím PIN (`158:156`)

- Mười hai phím. Mỗi phím số chạy **6 lệnh có điều kiện** nối nhau: nếu `158:240 < 4` thì
  `158:239 = 158:239 × 10 + chữ số`; bốn lệnh kế đổi chuỗi hiển thị theo số chữ số đang có
  (0 → `●   –   –   –`, 1 → `●   ●   –   –`, 2 → `●   ●   ●   –`, 3 → `●   ●   ●   ●`); lệnh cuối
  tăng `158:240` lên 1.
- "Xóa" (`158:318`) đặt lại 4 biến. "Hủy" (`158:319`) đặt lại rồi đóng overlay.
- **"Mở khóa" (`158:317`)**: đúng khi `158:240 = 4` **và** `158:239 = 2580` → đổi overlay sang
  `158:200`. Sai → xóa sạch và đổi dòng nhắc thành "Mã PIN không đúng. Vui lòng nhập lại."

> Mã PIN thật trong prototype là **2580** — đọc được từ biểu thức, không phải đoán.

### Chế độ điều dưỡng — chẩn đoán (`158:200`)

Ba mục kiểm tra (đầu đọc thẻ · kết nối hệ thống · máy in phiếu) rồi hai lối ra: "Đã khắc phục ·
Tiếp tục phiên" (`158:320`) chỉ đóng overlay, trả người bệnh về đúng bước đang dở; "Chuyển ca về
quầy tiếp đón" (`158:321`) đặt 3 biến lý do rồi sang màn 53 (`62:201`).

### Trigger toàn cục

Cả ba overlay người bệnh thấy đều có `ON_KEY_DOWN` mã phím **119 (F8)** để nhân viên mở thẳng chế độ
điều dưỡng. Bản HTML gắn đúng F8, thêm `Esc` để đóng overlay, và **F9 / F10** để mở thử hai cảnh báo
không thao tác (hai phím này là công cụ xem thử của bản HTML, Figma không có).

### Khác biệt hình thức

- `94:103` phủ kín nền `#f8fafc` (không làm mờ màn sau); `94:110` dùng lớp mờ `#0f172a4d`, còn
  `117:176` dùng lớp mờ đậm hơn `#0f172a6b`.
- Hai overlay chế độ điều dưỡng có **viền ngoài 8px màu `#075985`** bao kín khung — dấu hiệu nhìn
  là đang ở chế độ nhân viên.
- Một ảnh SVG (`help-person`) tải vào `assets/flow08/`.

## 4nonies. Flow 10 · Màn gọi số tại sảnh (section `160:556`, 2 tương tác)

Ba màn **khổ ngang 1920×1080** (màn treo tường, không phải ki-ốt): `94:157` (39A · đang gọi lần 1) ·
`161:168` (39B · đang gọi lần 2) · `161:192` (39C · qua lượt).

### Chuỗi tự chạy, không ai bấm

| Tương tác | Từ | Sau | Tới |
|---|---|---|---|
| `161:216` | 39A | **60 giây** | 39B |
| `161:217` | 39B | **60 giây** | 39C |

Chuyển cảnh `SMART_ANIMATE · EASE_IN_AND_OUT · 0,28 giây` — chậm và mềm hơn ki-ốt (0,25 giây
`EASE_OUT`), hợp với màn nhìn từ xa. Không có nút nào trên cả ba màn: người bệnh chỉ đọc.

### Khác nhau giữa ba màn

| | 39A | 39B | 39C |
|---|---|---|---|
| Dải trạng thái | "ĐANG GỌI", nền `#eaf6fc` chữ `#075985` | như 39A | **"QUA LƯỢT"**, nền `#e2e8f0` chữ đen |
| Góc phải dải | "LẦN 1 / 2" | "LẦN 2 / 2" | "ĐÃ GỌI 2 LẦN" |
| Đi đến | Phòng khám 12 · Tầng 2 | như 39A | **Quầy tiếp đón · Xin dời lượt** |
| Vạch nhấn ô hướng dẫn | xanh `#0284c7` | xanh | **xám `#475569`** |
| Câu hướng dẫn | "Khi thấy số của mình, vui lòng đến phòng khám được chỉ định." | như 39A | "Vui lòng mang phiếu số đến quầy tiếp đón để xin dời lượt." |

Số thứ tự `0248` vẽ **từng chữ số một**, mỗi ô rộng 152px, cỡ chữ 232px — để các chữ số thẳng cột
dù đổi số, đọc được từ cuối sảnh.

### Ảnh hưởng tới bản HTML

Ba màn này không vừa khung ki-ốt dọc, nên bản prototype được bổ sung hàm `fitStage()`: mỗi màn khai
`data-w` / `data-h`, khung tự co theo hệ số `min(820/w, 818/h)`. Màn ki-ốt giữ nguyên hệ số cũ
(0,4259), màn sảnh dùng 0,427 — nhìn cùng cỡ trên trang. Màn khổ ngang cũng khai `data-bare` để
không bị thêm header, nút gọi điều dưỡng và dải cấp cứu của ki-ốt.

## 4decies. Flow 11 · Xử lý ngoại lệ tại quầy (section `161:286`, 69 tương tác)

Đây là màn **nhân viên tiếp đón**, không phải ki-ốt: khổ 1440×900, có thanh ứng dụng, thanh tiến độ
4 bước và chân trang phím tắt. Chuyển cảnh toàn bộ là `SMART_ANIMATE · EASE_IN_AND_OUT · 0.17s`.

### Bộ biến riêng của màn quầy

| Biến | Nghĩa |
|---|---|
| `161:1381` | Chỉ số ca đang xử lý (0..6) — mọi nhánh điều hướng đều so với biến này |
| `161:1382` / `161:1383` | Mã ca · số phiếu (chuỗi) |
| `161:1385`–`161:1391` | 7 cờ "loại ca đang mở" (chỉ 1 cờ true một lúc) |
| `161:1392`–`161:1398` | 7 cờ **"ca đã kích hoạt"** |
| `161:1399`–`161:1405` · `161:1406`–`161:1412` | Chuỗi trạng thái · chuỗi thao tác của 7 dòng bảng |
| `161:1413` | Đã đánh dấu đối chiếu (ô vuông) |
| `161:1418` · `161:1424` | Dòng nhắc màn xử lý ca · màn kiểm trùng |
| `161:1419` | Hồ sơ được chọn ở màn kiểm trùng: `-1` chưa chọn, `0` hồ sơ ki-ốt, `1` hồ sơ đã có |

### Dữ liệu 7 ca (lấy từ chính các nhánh Figma, **không suy từ mã ca**)

| # | Mã ca | Số phiếu | Loại ca | Giờ | Trạng thái | Màn chi tiết |
|---|---|---|---|---|---|---|
| 0 | CC-0121 | 0121 | Thẻ lỗi | 08:42 | Chờ xác minh | `161:291` |
| 1 | 0123 | 0123 | Phiếu chuyển giấy | 08:46 | Chờ tiếp nhận | `161:296` |
| 2 | GS-0023 | 0023 | Tiền mặt | 08:51 | Chờ thu tiền | `161:301` |
| 3 | T-023 | **0261** | Phiếu tạm | 08:54 | Đã đồng bộ | `161:306` |
| 4 | DL-0248 | 0248 | Dời lượt | 08:56 | Qua lượt | `161:311` |
| 5 | KG-0126 | 0126 | Không giấy tờ | 09:02 | Chờ bổ sung dữ liệu | `161:316` |
| 6 | GD-001234 | **0134** | Phiếu chuyển giấy | 09:05 | Đã thu · Chờ in lại | `161:321` |

Hai ô in đậm là chỗ dễ đoán sai: số phiếu **không** cắt ra từ mã ca (T-023 cho 0261, GD-001234 cho
0134). Giá trị lấy nguyên từ các hành động đặt biến trong Figma.

### Các nhánh

| Nút | Điều kiện | Khi đúng | Khi sai |
|---|---|---|---|
| 7 nút "Mở ca" trên `117:107` (node cha `161:829`) | `NOT` cờ kích hoạt của chính ca đó | Đặt 18 biến rồi sang màn chi tiết tương ứng | Không làm gì — ca đã kích hoạt thì không mở lại |
| "Xác nhận đối chiếu" (`161:967`, `1017`, `1067`, `1117`, `1167`, `1217`, `1267`) | — | Lật `161:1413` (`NOT` chính nó), đặt lại dòng nhắc | — |
| "Kiểm trùng & Kích hoạt" (`161:977`, `1027`, `1077`, `1127`, `1177`, `1227`, `1277`) | `161:1413` đã bật | Sang `161:331` (có trùng) nếu là **ca 0123**, còn lại sang `161:326` (không trùng) | **Không chuyển màn**, hiện "Cần đánh dấu xác nhận trước khi tiếp tục." |
| "Quay lại danh sách" (`161:975`, `1025`, …) | — | Về `117:107` | — |
| "Quay lại chi tiết" (`161:1285` · `161:1305`) | 7 nhánh theo `161:1381` | Về đúng màn chi tiết của ca đang mở | — |
| "Chọn hồ sơ 1 / 2" (`161:1328` · `161:1353`) | — | Đặt `161:1419` = 0 hoặc 1 | — |
| "Chọn hồ sơ đúng" (`161:1358`) | `161:1419 >= 0` | Đánh dấu ca đã kích hoạt (`161:1392+idx`, trạng thái "Đã kích hoạt", thao tác "Đã xong") rồi sang `161:336` | Hiện "Chọn bằng chuột hoặc phím ← / → trước khi xác nhận." |
| "Xác nhận kích hoạt phiếu" (`161:1297`) | — | Đánh dấu ca đã kích hoạt rồi sang `161:336` | — |
| "Xử lý ca tiếp theo" (`161:1376`) | — | Dọn biến rồi về `117:107` | — |

### Phím tắt (ON_KEY_DOWN)

| Màn | Phím |
|---|---|
| `117:107` | ↑ / ↓ chọn dòng · Enter mở ca đang chọn |
| 7 màn chi tiết | Tab đổi tiêu điểm · Enter xác nhận · Esc về hàng đợi |
| `161:326` | Enter kích hoạt · Esc quay lại |
| `161:331` | ← / → chọn hồ sơ · Enter xác nhận · Esc quay lại |
| `161:336` | Enter xử lý ca tiếp theo |

### Cách dựng trong prototype

Bảy màn chi tiết dùng **chung một khung** (`161:291` và các bản sao chỉ khác phần "Nội dung bước 2"),
nên bản HTML gộp lại thành một màn `s41` render động theo `DK.idx` từ bảng `DK_CASES`. Màn hàng đợi
`s40`, hai màn kiểm trùng `s42a` / `s42b`, màn đã kích hoạt `s43`, và màn hàng đợi offline `s40off`
(`160:340`, khổ 1360×704) là các màn riêng. Dòng chú thích "1 vùng xử lý thống nhất cho 6 loại ca…"
chỉ có ở `161:291`, nên chỉ hiện khi đang mở ca đầu tiên.

Lối vào từ Flow 08 đã nối đúng: nút ở màn điều dưỡng và nhánh "đã thu tiền nhưng chưa nhận phiếu"
dẫn tới `117:107`, nay mở ra màn hàng đợi thật thay vì báo "flow đó chưa dựng".

## 4undecies. Flow 06 · Ứng dụng web đặt lịch (section `117:66`, 130 tương tác)

Khổ **375×900**, xếp bằng auto-layout dọc (không toạ độ tuyệt đối). Chuyển cảnh chung
`SMART_ANIMATE · EASE_OUT · 0,25s`. Đầu trang xanh `#0284c7` cao 72px có mặt ở mọi màn.

### Bộ biến riêng của ứng dụng web

| Biến | Nghĩa |
|---|---|
| `126:24` · `126:1639` | nội dung ô mật khẩu · nhãn nút Hiện/Ẩn |
| `126:916` | mật khẩu đã đúng |
| `126:25` | số lần nhập sai |
| `126:41` · `126:42` · `126:43` | phút · giây · chuỗi đồng hồ khoá đăng nhập |
| `126:18` · `126:27` · `126:28` | người khám · ngày khám · khung giờ đang chọn |
| `126:26` | chọn khám dịch vụ (true) hay BHYT (false) |
| `126:29` · `126:30` · `126:31` | đã đặt lịch · chuỗi trạng thái · lịch còn hiệu lực |
| `126:33` | đang có lịch HEN-001236 |
| `126:639` · `126:640` · `126:641` | người · ngày · giờ của lịch đã đặt |
| `126:642` · `126:644` | nhãn hình thức khám · màu nền badge |
| `126:44` · `126:45` · `126:46` · `126:47` | phút · giây · chuỗi đồng hồ giữ chỗ · cờ đã thanh toán |
| `126:36`…`126:40` | loại hủy (`new`/`old`/`late`) · tên · ngày·giờ · mã hẹn · cờ dưới-12-giờ |
| `126:1061` · `126:1062` · `126:1063` | số giờ còn lại · chuỗi "{n} giờ" · dòng tiền trong sheet hủy |
| `126:32`/`33`/`643` · `126:34`/`35`/`645` | trạng thái + màu của HEN-001236 · của HEN-001237 |
| `154:449`…`154:454` | mã hẹn · tên · ngày·giờ · 3 cờ chọn ảnh QR cho overlay "Xem mã QR" |
| `126:917`…`126:919` | đã rút lại đồng ý · 2 màu nút đăng nhập sau khi rút |

### Các nhánh điều kiện

| Nơi bấm | Điều kiện | Kết quả |
|---|---|---|
| Đăng nhập (`126:121`) | `126:916` đúng | sang chọn người khám `63:418`; sai thì không đi đâu |
| Đăng nhập sai (`126:94`) | `126:25` tăng 1, nếu **> 5** | đặt đồng hồ 15:00, khoá `63:406` |
| Khoá (`126:323`, mỗi 0,75s) | đếm lùi; phút = 0 và giây = 0 | xoá bộ đếm sai, về đăng nhập `126:99`; chưa hết thì ở lại |
| Hiện mật khẩu (`126:116`) | ô đang là `••••••••` | hiện `MinhHoa123`, nhãn đổi thành "Ẩn"; ngược lại thì ẩn |
| Tiếp tục ở chọn giờ (`126:412`) | trùng người + ngày + giờ với lịch đã có | báo trùng `63:436` |
| | không trùng **và** chọn BHYT | ghi lịch, nhãn "Khám BHYT · Xác thực tại viện", sang `63:442` |
| | không trùng **và** chọn dịch vụ | đặt đồng hồ 10:00, sang QR `63:448` |
| Đồng hồ giữ chỗ (`126:1052`, mỗi 0,75s) | về 0:00 | hết giờ `63:454`; chưa hết thì `126:571` |
| Chạm QR (`126:1555`) hoặc phím **P** | — | ghi "Khám dịch vụ · Đã thanh toán", sang `126:526` |
| Hủy lịch vừa đặt (`126:1397`) | ngày 10/12 → 72 giờ; 12/12 → 120 giờ; mặc định 48 giờ. Khung 09:00–09:30 cộng 1; 09:30–10:00 cộng 1,5 | mở sheet hủy `126:1228` |
| Hủy HEN-001236 (`126:1395`) | cố định 48 giờ | sheet hủy sớm `126:1228` |
| Hủy HEN-001237 (`126:1396`) | cố định 6 giờ, cờ dưới-12-giờ | sheet hủy muộn `126:1311` |
| Xác nhận hủy (`126:1401`) | theo loại hủy | **cả ba nhánh đều ghi "Đã hủy, không hoàn phí"** + nền `#fef2f2` |
| Xác nhận phòng khám (`126:969`) | đang chọn dịch vụ | `126:416`; còn lại `63:430` — cùng là màn chọn giờ |
| Rút lại đồng ý (`126:1058`) | — | xoá mật khẩu đúng, ô về `••••••••`, về đăng nhập `126:99` |

### Điều đáng lưu ý khi đọc file Figma

- **Sheet hủy sớm và hủy muộn chỉ khác hai dòng**: số giờ còn lại và câu "Lịch này đủ điều kiện
  hoàn tiền." / "Lịch này không được hoàn phí.". Dòng chính sách bên trên giữ nguyên ở cả hai.
- **Kết quả hủy giống nhau ở mọi nhánh**: dù hủy trước 48 giờ hay chỉ còn 6 giờ, prototype đều ghi
  "Đã hủy, không hoàn phí". Đây là điều có thật trong file, không phải lỗi dựng lại — nếu nghiệp vụ
  muốn phân biệt "chờ duyệt hoàn" cho ca hủy sớm thì phải sửa ở Figma trước.
- Danh sách lịch hẹn là **một component ba biến thể** (`126:1145` đóng · `126:1228` sheet hủy sớm ·
  `126:1311` sheet hủy muộn), nối bằng `CHANGE_TO` chứ không phải `NAVIGATE_TO`.
- Ba mã QR là **ba ảnh khác nhau** (HEN-001234 / 001236 / 001237), chọn bằng ba cờ `154:452`-`454`.
- Sáu màn triệu chứng bản web dùng chung bộ triệu chứng với bản ki-ốt, nhưng **mọi triệu chứng đều
  sang màn hỏi thêm** (bản ki-ốt chỉ hỏi thêm khi chọn "Khó thở").

### Cách dựng trong prototype

18 màn `s54`…`s71` cộng overlay `ov30qr`. Các màn chỉ khác nhau ở trạng thái được gộp và render
động: đăng ký (`s56`, hai biến thể theo ô đồng ý), thêm người thân (`s58`, ba biến thể theo tuổi và
ô giám hộ), chọn ngày giờ (`s59`, gồm cả trạng thái ngày hết khung giờ), xác nhận đặt lịch (`s61`,
BHYT hoặc dịch vụ đã thanh toán), danh sách lịch hẹn (`s64`, kèm sheet hủy và thẻ lịch vừa đặt).

## 5. Những điều máy KHÔNG kiểm được (phải người soi)

- Tên biến ở bảng Mục 2 là **suy ra từ biểu thức**, Figma không trả tên — nếu trong file có tên
  khác (ví dụ `flow/need`), nên sửa lại cho khớp.
- **Mọi đích Figma trong 11 flow nay đều có màn tương ứng** trong bản HTML; bảng `FIGMA_NAME` đã rỗng.
- Ở Flow 11, thanh phím tắt dưới chân màn được xếp bằng flex căn phải thay vì toạ độ tuyệt đối từng
  phím như Figma — tổng bề rộng và mép phải khớp, nhưng khoảng cách giữa các ô có thể lệch vài px.
- Ở Flow 06, bản vẽ gốc trên Figma rộng **375** và cao **900** (23/26 frame là 375×900, ba frame lệch
  nhẹ 909/910/1038). Trong bản HTML, 19 màn web nay hiện trong **khung điện thoại dựng theo iPhone
  14 Pro Max**: màn hình **375 × 813**, đúng tỉ lệ 430 × 932 pt của máy thật; có đảo động (109 × 32,
  thu từ 125 × 37), vạch home (121, thu từ 139), nút tác vụ, hai nút âm lượng bên trái và nút nguồn
  bên phải đặt theo đúng vị trí tương đối. Trên cùng chừa **vùng an toàn 51** (thu từ 59 pt) nền xanh
  cho đảo động, nên nội dung 900 của Figma **cuộn trong khung** như khi mở web trên máy thật. Khung
  máy do bản HTML thêm, Figma không có. Trước đây mỗi màn khai một chiều cao riêng (430 đến 1700)
  nên khung và cỡ chữ nhảy mỗi lần đổi màn.
- Chuyển cảnh trong bản HTML nay đặt theo từng khu vực đúng như Figma: ki-ốt và web `0,25s ease-out`,
  màn sảnh `0,28s ease-in-out`, màn quầy `0,17s ease-in-out`, lớp phủ `0,20s`. Hiệu ứng là **mờ chồng**
  chứ không trượt ngang, vì `SMART_ANIMATE` giữ nguyên phần tử trùng nhau giữa hai màn (đầu trang,
  nút, khung) — trượt cả màn sẽ làm đầu trang chạy theo, sai với Figma. Figma **không có chuyển cảnh
  lùi riêng**: nút "Quay lại" dùng cùng một chuyển cảnh, nên bản HTML đã bỏ hiệu ứng lùi.
- Hệ số thu nhỏ bị chặn **không vượt quá 1** — màn nhỏ hơn khung xem (web 375 × 900) giữ đúng cỡ
  thật thay vì bị phóng to.
- Nhánh bối cảnh "đặt lịch qua web" (`117:69 == 2`) sang màn chọn khung giờ `63:430`: đã đối chiếu
  lại trên Figma, nhánh này **có thật** và lối vào duy nhất là **phím `W` ở màn 13** — không một nút
  bấm nào trong toàn bộ 11 luồng đặt giá trị này.
- Toàn bộ 71 màn dùng chung một khối CSS, nên **tên class trùng giữa hai flow sẽ làm màn này đè
  màn kia** (đã gặp hai lần: `.hall` của màn 12 bị khối sơ đồ nhỏ ở màn 06 đè; `.lb` của Flow 10
  đặt `position:absolute` làm các nhãn ở màn 33, phiếu tạm Flow 09 và lớp nhập PIN chồng lên nhau).
  Nay đã tách tên: màn 06 dùng `.tile-hall`, Flow 10 dùng `.lbx`. Khi thêm màn mới nên đặt tên class
  có tiền tố riêng cho flow.

## 5bis. Chỗ prototype HTML cố ý khác Figma (CR-20261228-001)

Các mục ở trên mô tả Figma. Bản HTML khác ở những điểm sau:

| Mã | Bản HTML |
|---|---|
| A1 | Người được chọn hoặc vừa thêm đi theo suốt luồng đặt lịch |
| A2 | Hủy từ 12 giờ: "Chờ duyệt hoàn"; dưới 12 giờ: "Đã hủy, không hoàn phí"; BHYT: "Đã hủy", sheet không nhắc hoàn tiền |
| A3 | Ki-ốt đọc đúng lịch của web; mã đã hủy sang màn 35. Quét QR = lịch vừa đặt hoặc vừa mở "Xem mã QR" |
| A4 | Báo trùng theo người + ngày. `HEN-001236` dời sang 10/12, còn 72 giờ |
| A5 | Khóa ở lần sai thứ 5 |
| A6 | Chưa chọn giờ thì nút "Tiếp tục" khóa |
| A7 | "Quay về trang chủ" về màn chọn người khám |
| A8 | Mỗi lịch một bản ghi: `HEN-001234`, rồi từ `HEN-001238` |
| A9 | "Khám BHYT · Giữ chỗ, xác thực tại viện" |

Nhóm B (bổ sung theo báo cáo, Figma chưa có):

| Mã | Màn | Bản HTML |
|---|---|---|
| B1 | [50] `s62` | Hộp "Quy định trước khi trả tiền": hoàn hủy và đến muộn |
| B2 | [28] `s61` | Nói rõ đến muộn quá 20 phút thì nhận số mới; lịch đã trả tiền thêm "Tiền đã đóng vẫn được giữ" |
| B3 | [28] `s61` | Nút "Lưu mã QR", tải ảnh PNG |
| B4 | [28] `s61`, `s06` | Số giữ trước `A005`, `A006`…; check-in đúng giờ thì ki-ốt in đúng số này, đến muộn in số mới |

CR-20261228-002 (trang chủ và diện ưu tiên):

- Đăng nhập, đăng ký và "Quay về trang chủ" về màn mới `s72` (web-home); Figma không có màn này. Thay cho dòng A7 ở trên.
- `s66` là "Diện ưu tiên" thay cho "Khám cho ai"; dưới 16 tuổi tự dùng triệu chứng trẻ em.
- `s60` đổi tiêu đề; nút xem lịch thay bằng "Quay về trang chủ".
- `s65` thêm quy định hoàn hủy và đến muộn.

Thống nhất nút trên web (HCI-L04 Consistency, HCI-L02 Similarity):

- "Quay lại" là nút ngắn ở đầu màn (`s58`, `s59`, `s65`–`s69`, `s71`); "Chọn lại" ở `s71` đổi thành nút này.
- "Quay về trang chủ" một kiểu; "Lưu hồ sơ" cùng cỡ chữ với nút chính khác.
- "Đặt lịch khám" là nút chính ở cả `s72` và `s64`.
- Lựa chọn trả lời (`s67`, `s68`, "Có"/"Không" ở `s69`) là thẻ xám có mũi tên, khác nút điều hướng.
- "Gọi 115" ở `s70` là nút đỏ đặc, khác nút hủy lịch.
- "Quay lại" ở `s59` về màn phòng được gợi ý `s71` (Figma về chọn người khám).
- Tên nút thống nhất: "Đổi khung giờ khác" (`s60`, `s63`), "Lịch hẹn của tôi" (`s72`, `s61`), "Thêm hồ sơ người thân" (`s72`, `s57`).

## 6. Phím tắt và điều kiện nhập liệu

Đã tách ra file riêng: [[docs/kiosk-registration/html-design/kiosk-registration-shortcuts.md|Phím tắt và điều kiện nhập liệu]]
— gồm phím có thật trong Figma, phím chỉ có trong bản HTML, và các giá trị gõ vào quyết định màn
tiếp theo (số định danh, mã PIN, mật khẩu web, mã ca ở quầy).
