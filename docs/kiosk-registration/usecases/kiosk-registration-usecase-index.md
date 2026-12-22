---
type: usecase-index
feature: kiosk-registration
status: draft
updated: 2026-11-14
links:
  - docs/kiosk-registration/srs/kiosk-registration-spec.md
  - docs/kiosk-registration/kiosk-registration-urd.md
---

# Kiosk & Web Registration — Use Cases Index

## Use cases

> Bảng này là __ma trận truy vết per-feature__ (UC↔FR↔Screen↔Error↔OQ) đồng thời là metadata/lifecycle — 1 nguồn duy nhất, không tách file riêng.

| # | Slug | Level | Status | Actor primary | Covers FR | Screens | Errors (E-*) | OQ ref | Priority | Updated |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | [uc-lay-so-tai-kiot](uc-lay-so-tai-kiot.md) | sea | draft | Người bệnh | FR-001..006, 011..014, 016, 020..022, 035..038 | TBD | E-003, E-005, E-006, E-007, E-009, E-010 | — | P0 | 2026-11-14 |
| 2 | [uc-doi-chieu-phieu-chuyen](uc-doi-chieu-phieu-chuyen.md) | subfunction | draft | Người bệnh | FR-007..010 | TBD | E-008 | spec#OQ-9 | P0 | 2026-11-14 |
| 3 | [uc-dang-ky-ho-nhieu-nguoi](uc-dang-ky-ho-nhieu-nguoi.md) | sea | draft | Người nhà đăng ký hộ | FR-021, 022, 035 | TBD | E-012 | — | P1 | 2026-11-14 |
| 4 | [uc-thanh-toan-phi-kham](uc-thanh-toan-phi-kham.md) | subfunction | draft | Người bệnh | FR-016..019 | TBD | E-001, E-010 | spec#OQ-8 | P0 | 2026-11-14 |
| 5 | [uc-dat-lich-web](uc-dat-lich-web.md) | sea | draft | Người nhà hoặc người bệnh | FR-023..027 | TBD | E-004 | spec#OQ-11 | P0 | 2026-11-14 |
| 6 | [uc-checkin-lich-hen](uc-checkin-lich-hen.md) | sea | draft | Người bệnh | FR-028, 029, 005..010 | TBD | E-002, E-006 | — | P0 | 2026-11-14 |
| 7 | [uc-xu-ly-ca-ngoai-le](uc-xu-ly-ca-ngoai-le.md) | sea | draft | Nhân viên tiếp đón | FR-032..034, 009, 018 | TBD | E-006, E-007, E-010 | spec#OQ-1, spec#OQ-2 | P1 | 2026-11-14 |
| 8 | [uc-cap-so-ngoai-tuyen](uc-cap-so-ngoai-tuyen.md) | sea | draft | Người bệnh | FR-030, 031, 005, 032 | TBD | E-009, E-011 | — | P0 | 2026-11-14 |

> Cột **Screens** để `TBD` vì lượt chạy này bỏ Tầng 3 UX. Điền sau khi có `user-flow` và wireframe.
> Mã FR và mã lỗi viết tắt phần `kiosk-registration` cho gọn — dạng đầy đủ là `FR-kiosk-registration-001`, `E-kiosk-registration-001`.

## CRUD matrix

> Use case nào thao tác entity nào (C=Create, R=Read, U=Update, D=Delete). Ô trống là không đụng tới. Đối chiếu với `srs/kiosk-registration-erd.md`.

| UC \ Entity | NguoiBenh | TheBHYT | PhieuKham | LichHen | PhieuChuyen | GiaoDichThanhToan | TaiKhoanWeb | PhongKham |
|---|---|---|---|---|---|---|---|---|
| [uc-lay-so-tai-kiot](uc-lay-so-tai-kiot.md) | CR | R | CU | | R | | | R |
| [uc-doi-chieu-phieu-chuyen](uc-doi-chieu-phieu-chuyen.md) | R | R | U | | CR | | | |
| [uc-dang-ky-ho-nhieu-nguoi](uc-dang-ky-ho-nhieu-nguoi.md) | CR | R | CU | | R | | | R |
| [uc-thanh-toan-phi-kham](uc-thanh-toan-phi-kham.md) | R | R | U | | | CU | | |
| [uc-dat-lich-web](uc-dat-lich-web.md) | CRU | | | CRUD | | CU | CRU | R |
| [uc-checkin-lich-hen](uc-checkin-lich-hen.md) | R | R | CU | RU | R | | R | R |
| [uc-xu-ly-ca-ngoai-le](uc-xu-ly-ca-ngoai-le.md) | R | R | U | R | RU | U | | |
| [uc-cap-so-ngoai-tuyen](uc-cap-so-ngoai-tuyen.md) | CR | R | CU | | | | | |

## Actors

| Actor | Loại | Mô tả | Nguồn |
|---|---|---|---|
| Người bệnh | primary | Tự thao tác tại ki-ốt; phần lớn là người cao tuổi hoặc đồng bào dân tộc đọc tiếng Việt hạn chế | URD UG-01 |
| Người nhà đăng ký hộ | primary | Thao tác thay cho nhóm gia đình, gồm cả người đang vắng mặt | URD UG-02 |
| Nhân viên tiếp đón | secondary | Xử lý ca ki-ốt không giải quyết được, tiếp tục từ dữ liệu ki-ốt đã đọc | URD UG-03 |
| Điều dưỡng hướng dẫn sảnh | secondary | Gỡ ca kẹt tại ki-ốt, phân luồng người bệnh trong sảnh | URD UG-04 |
| Cổng tiếp nhận dữ liệu giám định BHYT | system | Trả thông tin thẻ, nơi đăng ký ban đầu, giá trị sử dụng, mức hưởng | SRS Mục 2 |
| Kênh tra cứu phiếu chuyển của BHXH | system | Trả mã phiếu chuyển điện tử còn hiệu lực — phụ thuộc OQ-9 | SRS Mục 2 |
| Hệ thống quản lý bệnh viện | system | Nhận hồ sơ đăng ký, xuất dữ liệu giám định | SRS Mục 2 |
| Phần mềm quản lý viện phí | system | Nhận dữ liệu thu tiền và phát hành hóa đơn điện tử | SRS Mục 2 |
| Ngân hàng cung cấp mã QR động | system | Xử lý và đối soát thanh toán | SRS Mục 2 |
| Phòng Tài chính kế toán | secondary | Duyệt yêu cầu hoàn tiền khi người bệnh hủy lịch | SRS Mục 2 |

## Relationships

| Type | From | To | Rationale |
|---|---|---|---|
| include | uc-lay-so-tai-kiot | uc-doi-chieu-phieu-chuyen | Mọi lượt lấy số đều phải xác định diện hưởng trước khi cấp số, không có ngoại lệ |
| include | uc-checkin-lich-hen | uc-doi-chieu-phieu-chuyen | Check-in cũng tra lại nơi đăng ký ban đầu tại thời điểm khám |
| extend | uc-thanh-toan-phi-kham | uc-lay-so-tai-kiot | Chỉ chạy khi người bệnh thuộc diện thu phí đầu buổi; diện bảo hiểm thì bỏ qua |
| extend | uc-thanh-toan-phi-kham | uc-dat-lich-web | Chỉ chạy khi đặt lịch khám dịch vụ; đặt lịch bảo hiểm thì chỉ giữ chỗ |
| extend | uc-dang-ky-ho-nhieu-nguoi | uc-lay-so-tai-kiot | Chỉ chạy khi người thao tác còn người thân cần đăng ký trong cùng phiên |
| extend | uc-cap-so-ngoai-tuyen | uc-lay-so-tai-kiot | Chỉ chạy khi mất mạng hoặc mất điện giữa phiên; luồng chính vẫn đủ nếu hạ tầng ổn |
| extend | uc-cap-so-ngoai-tuyen | uc-checkin-lich-hen | Như trên, áp cho cả luồng check-in |
| extend | uc-xu-ly-ca-ngoai-le | uc-doi-chieu-phieu-chuyen | Chỉ chạy ở nhánh C2 khi người bệnh có phiếu chuyển bản giấy cần đối chiếu |

## Nguồn dữ liệu

- FR + Error Matrix: [[docs/kiosk-registration/srs/kiosk-registration-spec.md|SRS spec]]
- Bối cảnh sử dụng + nhóm người dùng: [[docs/kiosk-registration/kiosk-registration-urd.md|URD]]
- Open Questions: `srs/kiosk-registration-spec.md` Mục 12 (canonical — bảng trên chỉ trỏ ref `spec#OQ-N`)
