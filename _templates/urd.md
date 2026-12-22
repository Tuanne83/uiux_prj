---
type: urd
feature: {{feature}}
status: draft
updated: {{date}}
conformance_level: {{conformance_level}}
links: {{links}}
---

# {{feature}} — Tài liệu Yêu cầu Khả dụng (Usability Requirements Document)

> Tuân theo CISU-R v0.88 — Common Industry Specification for Usability: Requirements (NIST IR 7432)
> Mức conformance tuyên bố: **{{conformance_level}}**

## 0. Thông tin tài liệu (Document information)

| Hạng mục | Nội dung |
|---|---|
| Tên sản phẩm và phiên bản | {{product_name_version}} |
| Phần sản phẩm được đặc tả | {{product_parts}} |
| Tổ chức | {{company}} |
| Người biên soạn | {{authors}} |
| Đầu mối liên hệ | {{contact}} |
| Ngày lập | {{date}} |

### Xác nhận bởi người dùng hoặc đại diện (Confirmed by users or their representatives)

| Người xác nhận | Vai trò / Nhóm người dùng | Hình thức xác nhận | Ngày |
|---|---|---|---|
| {{confirmer}} | {{confirmer_role}} | {{confirm_method}} | {{confirm_date}} |

## 1. Tóm tắt cho lãnh đạo (Executive summary)

### 1.1 Mục đích của bộ yêu cầu

{{requirements_purpose}}

### 1.2 Mức conformance

{{conformance_statement}}

### 1.3 Tổng quan sản phẩm

{{product_overview}}

### 1.4 Người dùng, tác vụ, thiết bị và môi trường sử dụng

{{usage_overview}}

### 1.5 Các kịch bản tác vụ và tiêu chí

| Kịch bản | Nhóm người dùng | Hiệu quả (Effectiveness) | Hiệu suất (Efficiency) | Hài lòng (Satisfaction) |
|---|---|---|---|---|
| {{ts_id}} — {{ts_name}} | {{ts_user_group}} | {{ts_effectiveness}} | {{ts_efficiency}} | {{ts_satisfaction}} |

### 1.6 Lý do và tính chất của bộ yêu cầu

{{requirements_rationale}}

## 2. Chi tiết sản phẩm (Product details)

### 2.1 Mô tả sản phẩm (Product description)

#### 2.1.1 Tên chính thức và phiên bản

{{formal_product_name}}

#### 2.1.2 Phần sản phẩm được đặc tả trong tài liệu này

{{parts_in_scope}}

#### 2.1.3 Nhóm người dùng mục tiêu

| ID | Nhóm người dùng | Mô tả ngắn |
|---|---|---|
| {{ug_id}} | {{ug_name}} | {{ug_short}} |

#### 2.1.4 Kiểu sử dụng (Type of use)

{{type_of_use}}

#### 2.1.5 Loại công việc được sản phẩm hỗ trợ

{{user_work_supported}}

#### 2.1.6 Môi trường sử dụng dự kiến

{{intended_environment}}

#### 2.1.7 Hỗ trợ nhóm có nhu cầu đặc biệt

{{special_needs_support}}

### 2.2 Mục tiêu sản phẩm (Product objectives)

#### 2.2.1 Mục tiêu tổng thể

{{overall_objectives}}

#### 2.2.2 Mục tiêu cho từng phạm vi sử dụng cụ thể

| Phạm vi sử dụng | Mục tiêu | Nhóm người dùng liên quan |
|---|---|---|
| {{subset_scope}} | {{subset_objective}} | {{subset_user_group}} |

#### 2.2.3 Chức năng và thành phần hỗ trợ mục tiêu chính

| Chức năng / Thành phần | Mục tiêu được hỗ trợ |
|---|---|
| {{function_name}} | {{supported_objective}} |

### 2.3 Bối cảnh sử dụng và kịch bản (Context of use and scenarios)

#### 2.3.1 Các bên liên quan (Stakeholders)

| Bên liên quan | Quan tâm tới điều gì ở tính khả dụng |
|---|---|
| {{stakeholder}} | {{stakeholder_interest}} |

#### 2.3.2 Nhóm người dùng (User groups)

| ID | Nhóm người dùng | Đặc điểm | Kinh nghiệm và kỹ năng liên quan | Tần suất sử dụng | Tỷ trọng |
|---|---|---|---|---|---|
| {{ug_id}} | {{ug_name}} | {{ug_characteristics}} | {{ug_experience}} | {{ug_frequency}} | {{ug_share}} |

#### 2.3.3 Mục tiêu và tác vụ (Goals and tasks)

| ID | Nhóm người dùng | Mục tiêu người dùng | Các tác vụ để đạt mục tiêu | Tần suất | Cơ sở |
|---|---|---|---|---|---|
| {{un_id}} | {{un_user_group}} | {{un_goal}} | {{un_tasks}} | {{un_frequency}} | {{un_evidence}} |

#### 2.3.4 Môi trường kỹ thuật (Technical environment)

| Hạng mục | Mô tả |
|---|---|
| {{tech_item}} | {{tech_detail}} |

#### 2.3.5 Môi trường vật lý và xã hội (Physical and social environments)

| Yếu tố | Mô tả | Ảnh hưởng tới tính khả dụng |
|---|---|---|
| {{env_factor}} | {{env_detail}} | {{env_usability_impact}} |

#### 2.3.6 Kịch bản sử dụng cho các mục tiêu quan trọng nhất (Scenarios of use)

##### {{ts_id}} — {{ts_name}}

- **Nhóm người dùng:** {{ts_user_group}}
- **Mục tiêu liên quan:** {{ts_related_goals}}
- **Điểm bắt đầu:** {{ts_trigger}}
- **Môi trường và thiết bị:** {{ts_environment}}
- **Kết quả coi là hoàn thành:** {{ts_success_state}}

{{ts_narrative}}

## 3. Tiêu chí và giá trị mục tiêu về hiệu năng và hài lòng (Usability performance and satisfaction criteria and values)

### 3.1 Mục tiêu làm cơ sở cho yêu cầu và lý do lựa chọn

| Mục tiêu | Kịch bản tương ứng | Lý do được chọn làm cơ sở yêu cầu |
|---|---|---|
| {{basis_goal}} | {{basis_scenario}} | {{basis_rationale}} |

### 3.2 Mức quan trọng tương đối của các mục tiêu

| Mục tiêu | Mức quan trọng | Căn cứ xếp mức |
|---|---|---|
| {{goal_ref}} | {{goal_importance}} | {{goal_importance_basis}} |

### 3.3 Tiêu chí và giá trị mục tiêu

> Tính chất giá trị mục tiêu: **Bắt buộc** — yêu cầu đã chốt · **Tạm thời** — còn phải thương lượng · **Định hướng** — chỉ để tham khảo khi thiết kế.

| ID | Kịch bản | Loại tiêu chí | Cách đo | Giá trị mục tiêu | Tính chất | Cơ sở |
|---|---|---|---|---|---|---|
| {{usc_id}} | {{usc_scenario}} | {{usc_criterion_type}} | {{usc_measurement}} | {{usc_target}} | {{usc_nature}} | {{usc_basis}} |

### 3.4 Tiêu chí khả dụng cho tài liệu và khoá đào tạo

| ID | Kịch bản đào tạo | Loại tiêu chí | Cách đo | Giá trị mục tiêu | Tính chất |
|---|---|---|---|---|---|
| {{training_usc_id}} | {{training_scenario}} | {{training_criterion_type}} | {{training_measurement}} | {{training_target}} | {{training_nature}} |

## 4. Yêu cầu cho việc kiểm thử (Requirements for testing)

### 4.1 Phạm vi và mục đích đánh giá

{{evaluation_purpose}}

### 4.2 Người tham gia

| Nhóm người dùng | Số người tham gia | Tiêu chí tuyển chọn | Tiêu chí loại trừ |
|---|---|---|---|
| {{participant_group}} | {{participant_count}} | {{participant_inclusion}} | {{participant_exclusion}} |

### 4.3 Nhiệm vụ giao cho người tham gia

| Kịch bản | Nhiệm vụ giao | Dữ liệu và trạng thái đầu vào | Điều kiện kết thúc |
|---|---|---|---|
| {{test_scenario}} | {{test_task}} | {{test_preconditions}} | {{test_stop_condition}} |

### 4.4 Môi trường và thiết bị kiểm thử

{{test_environment}}

### 4.5 Dữ liệu thu thập và cách đo

| Tiêu chí | Dữ liệu thu thập | Công cụ hoặc cách đo | Người đo |
|---|---|---|---|
| {{metric_ref}} | {{metric_data}} | {{metric_instrument}} | {{metric_owner}} |

### 4.6 Điều kiện đạt và không đạt

{{pass_fail_conditions}}

## Phụ lục A. Giả định và xác thực (Assumptions & Validation)

| Giả định | Ảnh hưởng nếu sai | Trạng thái xác thực | Hành động tiếp theo |
|---|---|---|---|
| {{assumption}} | {{assumption_impact}} | {{assumption_status}} | {{assumption_next_action}} |

## Phụ lục B. Câu hỏi mở (Open Questions)

- [ ] OQ-1: {{open_question}}


<!-- wm:77bf0d90362cf44a1b59d1e814cc52c6 -->
<sub>Tài liệu thuộc bộ AI4BA BA-Kit — bản quyền ai4ba.com</sub>
