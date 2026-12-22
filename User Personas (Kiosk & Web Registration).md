# **USER PERSONAS — HỆ THỐNG ĐĂNG KÝ KI-ỐT & CỔNG WEB**

**Dự án:** Y tế trong bối cảnh nhiều ràng buộc — Đăng ký khám Ki-ốt & Web cho Bệnh viện Đa khoa Huyện**Môn học:** IT4441E (Thiết kế UI/UX \- ĐHBK Hà Nội)**Tài liệu:** Hồ sơ Người dùng mục tiêu (Bản Tiếng Việt)

### 

### 📌 Ghi chú Phương pháp & Phạm vi (Căn cứ Lý thuyết HCI)

* **Phân biệt Bên liên quan (Stakeholder) vs. Người dùng (User) — Mô hình USTM (Slide HCI-L06):** Dựa trên mô hình USTM, dự án phân tách rõ giữa *Primary Stakeholders* (Người dùng cuối trực tiếp tương tác với giao diện), *Secondary Stakeholders* (Nhân sự gián tiếp cung cấp dữ liệu hoặc tiếp nhận đầu ra của hệ thống) và *Tertiary Stakeholders* (Bên bị ảnh hưởng về mặt quản lý/chi phí như Ban Giám đốc viện \- Bác Tùng).  
* **Đối tượng của User Persona — Quy trình UCD (Slide HCI-L05) & Tiêu chuẩn ISO 9241-11 (Slide HCI-L01):** Theo quy chuẩn thiết kế lấy người dùng làm trung tâm (UCD), User Persona là hình mẫu đại diện cho các **User Groups** trực tiếp thực hiện các tác vụ tương tác (Tasks) trên thiết bị/giao diện (Equipment). Do đó, yêu cầu của Lãnh đạo bệnh viện (Tertiary Stakeholder) đã được tổng hợp trong mô hình SSM Rich Picture & Mục tiêu kinh doanh, còn tài liệu Persona này tập trung hoàn toàn vào **Primary Personas** (Bệnh nhân & Đại diện gia đình) và **Secondary Personas** (Nhân viên tiếp đón & Điều dưỡng sảnh) để định hướng thiết kế giao diện UI/UX.

## 

## **1\. Bảng tóm tắt nhanh (Simple User Persona Table)**

| Phân loại & Nhân vật | Họ là ai? (Who are they?) | Mục tiêu chính là gì? (Main goal) | Rào cản / Lo lắng lớn nhất? (Main barrier) |
| :---- | :---- | :---- | :---- |
| **\[Primary Persona\]Bà Sùng Thị Mỷ***(Bệnh nhân cao tuổi)* | Cụ bà 68 tuổi, người Mông, sống tại bản vùng cao xa trung tâm, được con dâu đưa đến viện khám. | Muốn lấy số khám BHYT nhanh chóng bằng thẻ giấy cũ, vào đúng phòng khám bệnh đau bụng mà không phải chen lấn, mệt mỏi. | Khả năng đọc chữ tiếng Việt hạn chế; không hiểu tên các khoa phòng chuyên môn; sợ chạm vào máy móc hiện đại làm hỏng màn hình. |
| **\[Primary Persona\]Anh Lò Văn Vàng***(Trụ cột gia đình)* | Nam giới 35 tuổi, người Dao, thợ mộc, trụ cột kinh tế đưa cả nhà 4 người đi khám bằng xe máy từ sáng sớm. | Đăng ký nhanh gọn cho cả 4 người trong một lần thao tác; giữ kín thông tin khám chuyên khoa nhạy cảm của vợ; xong sớm để về đi làm. | Ki-ốt thông thường chỉ cho đăng ký 1 người/lần; màn hình sảnh lớn dễ lộ tên bệnh phụ khoa tế nhị; mạng 4G/Wifi chập chờn làm treo thanh toán QR. |
| **\[Secondary Persona\]Chị Nguyễn Thu Hà***(Nhân viên quầy tiếp đón)* | Nhân viên hành chính 42 tuổi với 15 năm kinh nghiệm làm việc tại quầy tiếp đón, kiểm tra thẻ BHYT và thu viện phí. | Hoàn thành ca làm việc chính xác, không sai lệch số liệu BHYT, giảm bớt cảnh chen chúc quá tải và giữ vững vị trí công việc của mình. | Tâm lý e ngại ki-ốt tự phục vụ sẽ khiến công việc của mình bị cắt giảm; áp lực phải xử lý các ca lỗi kỹ thuật, kẹt giấy, rớt mạng hoặc thẻ giấy cũ rách. |
| **\[Secondary Persona\]Chị Hoàng Lệ Quyên***(Điều dưỡng hướng dẫn sảnh)* | Điều dưỡng viên trẻ 26 tuổi, túc trực cơ động tại sảnh bệnh viện để đón tiếp, hướng dẫn và phân luồng người bệnh. | Giữ sảnh chờ trật tự, thông thoáng; giúp người già/yếu thế tự bấm máy dễ dàng; không phải giải thích lặp đi lặp lại những câu hỏi đơn giản. | Người bệnh không biết mình cần khám khoa nào mà chỉ kể triệu chứng mơ hồ, dẫn đến việc đứng lúng túng trước ki-ốt làm tắc nghẽn cả hàng dài phía sau. |

## 

## **2\. Hồ sơ chi tiết từng Persona**

### Persona 1: Bà Sùng Thị Mỷ — \[Primary Persona — Người dùng cuối trực tiếp (Yếu thế / Casual User)\]

* **Trạng thái (Status):** Bệnh nhân BHYT thường trú xã vùng cao, thuộc nhóm đối tượng người cao tuổi được ưu tiên  
* **Hình mẫu (Archetype):** The Vulnerable Elder (Người cao tuổi yếu thế trước công nghệ số)  
* **Tính cách (Personality):** Rụt rè, chất phác, kiên nhẫn, e ngại làm phiền người khác, bối rối ở chốn đông người  
* **Động lực (Motivations):** Khám khỏi bệnh đau bụng để về chăm sóc cháu nhỏ và làm nương rẫy; được hưởng trọn vẹn quyền lợi BHYT của nhà nước  
* **Mục tiêu (Goals):**  
  * Lấy được phiếu số thứ tự vào phòng khám đúng bác sĩ mà không phải chen lấn xô đẩy.  
  * Được nhân viên y tế thăm khám và hướng dẫn ân cần bằng ngôn ngữ dễ hiểu.  
  * Sử dụng được tờ thẻ BHYT bản giấy cũ vì bà không có điện thoại thông minh hay CCCD gắn chip.  
* **Khó khăn / Rào cản (Frustrations):**  
  * Mắt kém, đọc chữ tiếng Việt khó khăn, không hiểu các từ ngữ như "Khoa Tiêu hóa" hay "Nội tổng hợp".  
  * Rất sợ chạm tay vào màn hình cảm ứng điện tử vì sợ bấm nhầm làm hỏng máy.  
  * Đứng chờ quá lâu ở sảnh ồn ào khiến bà dễ bị chóng mặt, mệt mỏi.  
* **Bối cảnh sử dụng tương tác (Context of Use — ISO 9241-11):** Đứng trước ki-ốt cảm ứng thẳng đứng 32-inch tại sảnh lớn lúc 7h sáng; môi trường rất ồn ào, đông đúc, ánh sáng sảnh nhiều hướng phản chiếu; mắt đeo kính lão.  
* **Tiểu sử (Bio):** Bà Mỷ 68 tuổi, là người dân tộc Mông, sống tại một xã cách bệnh viện huyện hơn 25 km. Bà bị đau bụng âm ỉ cả tháng nay. Sáng sớm, con dâu đưa bà ra viện bằng xe máy. Cầm trên tay túi vải đựng thẻ BHYT giấy đã sờn mép, bước vào sảnh bệnh viện thấy hàng trăm người chen chúc và bảng điện tử nhấp nháy liên tục, bà thấy rất hoang mang. Bà không biết mình phải đi đâu và chỉ mong có một điều dưỡng đến chỉ đường cho mình.  
* **Hàm ý thiết kế (Khớp luồng hệ thống):**  
  * *Giao diện màn hình:* Nút bấm kích thước lớn (\>= 60px), hỗ trợ chọn triệu chứng bệnh bằng hình ảnh giải phẫu trực quan (chạm vào hình bụng đau) thay vì ép chọn tên khoa; hỗ trợ giọng nói hướng dẫn ngắn gọn.  
  * *Đầu đọc thẻ:* Hỗ trợ quét mã vạch 1D/2D trực tiếp từ thẻ BHYT giấy cũ.  
  * *Quyền lợi ưu tiên:* Tự động nhận diện độ tuổi hoặc cho phép chọn diện người già để cấp số thứ tự ưu tiên (UT-xxx).

### 

### Persona 2: Anh Lò Văn Vàng — \[Primary Persona — Người dùng cuối trực tiếp (Đại diện gia đình)\]

* **Trạng thái (Status):** Trụ cột kinh tế gia đình, lao động tự do (thợ mộc), đại diện đăng ký cho cả nhà  
* **Hình mẫu (Archetype):** The Rushed Family Provider (Người bảo hộ gia đình tất bật)  
* **Tính cách (Personality):** Nhanh nhẹn, tháo vát, chu đáo với gia đình, sốt ruột khi gặp quy trình rườm rà, có lòng tự trọng cao  
* **Động lực (Motivations):** Đưa cả gia đình khám xong sớm trong buổi sáng để kịp trở về tiếp tục công việc thợ mộc, tránh bị mất ngày công lao động  
* **Mục tiêu (Goals):**  
  * Đăng ký khám cho cả 4 thành viên (mẹ, vợ, con nhỏ và bản thân) trong một lần thao tác tại ki-ốt.  
  * Lấy số hộ cho mẹ già trong khi mẹ đang ngồi nghỉ tránh gió lạnh ở ghế đá bên ngoài.  
  * Giữ kín thông tin khám phụ khoa của vợ, tránh để người quen cùng bản ở sảnh nhìn thấy.  
* **Khó khăn / Rào cản (Frustrations):**  
  * Phải xếp hàng bấm máy 4 lần từ đầu nếu hệ thống chỉ cho đăng ký từng người một.  
  * Màn hình lớn hoặc phiếu in hiển thị to rõ tên khoa khám nhạy cảm khiến vợ anh e ngại, xấu hổ.  
  * Mạng 4G/Wifi bệnh viện chập chờn khiến giao dịch quét mã QR ngân hàng bị treo hoặc chờ lâu.  
* **Bối cảnh sử dụng tương tác (Context of Use — ISO 9241-11):** Thao tác vội vã lúc 7h15 sáng thứ Hai; điện thoại bắt 4G chập chờn; một tay cầm tập giấy tờ 4 người, một tay bấm màn hình cảm ứng; cần xong trong vòng dưới 2 phút.  
* **Tiểu sử (Bio):** Anh Vàng 35 tuổi, người dân tộc Dao. Sáng nay anh xin nghỉ làm thợ mộc một buổi để chở cả nhà 4 người ra viện khám: mẹ bị đau khớp, vợ khám phụ khoa định kỳ, con trai bị phát ban. Đối với anh thời gian là tiền bạc, nếu thủ tục kéo dài cả ngày thì gia đình sẽ rất vất vả. Đến sảnh thấy quá đông, anh bảo mẹ và vợ ngồi ngoài xe chờ, còn mình chạy vào ki-ốt lấy số trước. Anh dùng điện thoại thành thạo nhưng rất ghét các thủ tục hành chính phức tạp.  
* **Hàm ý thiết kế (Khớp luồng hệ thống):**  
  * *Đăng ký nhóm:* Tính năng "Đăng ký cho người thân" cho phép quét liên tục tối đa 4 hồ sơ/phiên, in ra 4 phiếu số thứ tự riêng biệt mà không bắt buộc người bệnh phải có mặt trước camera.  
  * *Bảo mật thông tin:* Phiếu in chỉ hiển thị Số thứ tự \+ Số phòng \+ Tầng/Khu (Ví dụ: Số 105 \- P.203 \- Tầng 2), không in tên khoa nhạy cảm. Màn hình có tấm lọc chống nhìn trộm.  
  * *Thanh toán linh hoạt:* Hỗ trợ nút chọn "Thanh toán tiền mặt tại quầy" khi mạng thanh toán QR gặp sự cố.

### 

### Persona 3: Chị Nguyễn Thu Hà — \[Secondary Persona — Nhân sự vận hành / Xử lý ngoại lệ\]

* **Trạng thái (Status):** Nhân viên chính thức, 15 năm công tác tại bộ phận tiếp đón Bệnh viện Huyện  
* **Hình mẫu (Archetype):** The Traditional Gatekeeper (Người gác cổng thủ tục truyền thống)  
* **Tính cách (Personality):** Cẩn trọng, nguyên tắc, quen với quy trình cũ, e dè trước công nghệ tự động hóa  
* **Động lực (Motivations):** Đảm bảo tính pháp lý và tính chính xác tuyệt đối của hồ sơ bảo hiểm y tế; giữ vững vị trí việc làm ổn định  
* **Mục tiêu (Goals):**  
  * Giải tỏa áp lực cảnh người bệnh vây kín quầy lớn tiếng giục lấy số vào đầu giờ sáng.  
  * Dữ liệu bệnh nhân từ ki-ốt tự động đồng bộ chuẩn xác sang phần mềm HIS của bệnh viện.  
  * Có vai trò chuyên môn quan trọng trong quy trình mới chứ không bị hệ thống máy móc gạt ra ngoài lề.  
* **Khó khăn / Rào cản (Frustrations):**  
  * Nỗi lo âm thầm rằng ki-ốt tự phục vụ sẽ khiến bệnh viện cắt giảm nhân sự tại quầy tiếp đón.  
  * Căng thẳng khi phải đứng ra xử lý các sự cố máy móc: ki-ốt rớt mạng, kẹt giấy in phiếu, thẻ giấy rách hỏng máy không đọc được.  
  * Khó chịu khi người bệnh bấm nhầm khoa phòng rồi quay lại quầy thắc mắc.  
* **Bối cảnh sử dụng tương tác (Context of Use — ISO 9241-11):** Ngồi sau vách kính quầy tiếp đón; thao tác trên máy tính để bàn mở phần mềm HIS; chịu áp lực âm thanh lớn từ dòng người xếp hàng trước mặt; liên tục xử lý các ca lỗi phát sinh từ ki-ốt.  
* **Tiểu sử (Bio):** Chị Hà đã gắn bó với quầy tiếp đón của viện suốt 15 năm. Chị thuộc lòng các chính sách BHYT và nhớ mặt nhiều người dân địa phương. Khi bệnh viện triển khai ki-ốt, chị lo ngại vị trí của mình sẽ bị đe dọa. Mỗi khi thấy người bệnh lúng túng trước ki-ốt, phản xạ tự nhiên của chị là muốn bảo họ mang giấy tờ vào quầy để chị làm bằng tay cho nhanh.  
* **Hàm ý thiết kế (Khớp luồng hệ thống):**  
  * *Tái định vị vai trò nhân viên:* Nâng cấp quầy thành "Quầy Tiếp nhận Ngoại lệ & Hỗ trợ Chuyên sâu". Ki-ốt sẽ tự động phân luồng các ca phức tạp (lỗi BHYT, ca chuyển tuyến giấy, ca thu tiền mặt) về quầy của chị Hà.  
  * *Chế độ ngoại tuyến (Offline):* Khi mất mạng, ki-ốt cấp "Phiếu tạm" hướng dẫn bệnh nhân ra quầy. Màn hình của chị Hà hiển thị danh sách hồ sơ đệm để chị xác minh nhanh, phát huy vai trò không thể thiếu của chị.

### 

### Persona 4: Chị Hoàng Lệ Quyên — \[Secondary Persona — Nhân sự hỗ trợ / Điều phối sảnh\]

* **Trạng thái (Status):** Điều dưỡng viên cơ động tại sảnh, 3 năm kinh nghiệm công tác  
* **Hình mẫu (Archetype):** The Bridge Facilitator (Cầu nối hướng dẫn tại hiện trường)  
* **Tính cách (Personality):** Nhanh nhẹn, nhiệt huyết, thấu hiểu bà con địa phương, kiên nhẫn chỉ dẫn  
* **Động lực (Motivations):** Giúp bà con bản địa đi khám bệnh dễ dàng, sảnh bệnh viện trật tự, thông thoáng và văn minh  
* **Mục tiêu (Goals):**  
  * Có giao diện ki-ốt đủ đơn giản để có thể hướng dẫn bà con tự làm được chỉ trong 30 giây.  
  * Nhanh chóng nhận diện và đưa các ca cấp cứu hoặc bệnh nhân quá yếu vào thẳng khu cấp cứu.  
  * Giảm bớt việc phải trả lời hàng trăm lần mỗi sáng câu hỏi: "Tôi bị đau bụng thì bấm vào đâu?".  
* **Khó khăn / Rào cản (Frustrations):**  
  * Quá tải khi cùng lúc có hàng chục người vây quanh hỏi đường và hỏi thủ tục.  
  * Người bệnh đứng đắn đo quá lâu trước màn hình vì không biết chọn khoa nào, gây ùn tắc phía sau.  
  * Rào cản ngôn ngữ khi giải thích thủ tục cho đồng bào lớn tuổi không thạo tiếng phổ thông.  
* **Bối cảnh sử dụng tương tác (Context of Use — ISO 9241-11):** Đứng liên tục suốt ca trực tại sảnh trung tâm cạnh ki-ốt; di chuyển cơ động trong đám đông; vừa quan sát màn hình ki-ốt vừa chỉ dẫn bằng cử chỉ và lời nói.  
* **Tiểu sử (Bio):** Quyên 26 tuổi, tốt nghiệp trường y và làm việc tại bệnh viện huyện được 3 năm. Công việc của cô mỗi sáng là đứng tại sảnh đón tiếp, hướng dẫn người bệnh bấm máy và chỉ đường lên các phòng khám. Nhờ biết một số câu giao tiếp tiếng Mông và tiếng Dao, Quyên được bà con rất quý. Quyên nhận thấy người dân không hề ghét máy móc, họ chỉ e sợ khi thấy màn hình có quá nhiều chữ và thuật ngữ y khoa phức tạp.  
* **Hàm ý thiết kế (Khớp luồng hệ thống):**  
  * *Định tuyến theo triệu chứng trực quan:* Sơ đồ cơ thể trực quan giúp Quyên chỉ cần bảo người bệnh: "Bác đau ở đâu bác chạm vào hình chỗ đó", máy sẽ tự gợi ý phòng khám.  
  * *Nút gọi hỗ trợ:* Nút "Cần điều dưỡng hỗ trợ" trên màn hình ki-ốt giúp phát tín hiệu khi người dùng đứng phân vân quá 45 giây.  
  * *Chế độ hỗ trợ nhanh:* Phím tắt dành riêng cho nhân viên y tế để Quyên thao tác giải cứu nhanh các ca bị nghẽn flow.

  