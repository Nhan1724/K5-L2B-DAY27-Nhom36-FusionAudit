# Team · Day 27

## Thông tin nhóm

- Tên nhóm (mã nhóm): Nhom36
- Lớp / Level: L2B
- Nhánh thực hiện: A (có thể nâng lên B/C sau khi hoàn thành phần lõi)
- Repo nhóm: `K5-L2B-DAY27-Nhom36-FusionAudit`

## Thành viên

Điền đầy đủ thành viên (4–5 người). Dùng cột `Bí danh` (`P1` … `P5`) khi ghi cột `reviewer` trong `ket-qua/audit_log.csv`.

| STT | Họ tên | MSSV | Email | Bí danh | Vai trò |
| --: | ------ | ---- | ----- | ------- | ------- |
|   1 | Nguyễn Hoàng Nhân | Chưa cung cấp | Chưa cung cấp | P1 | Trưởng nhóm; trưởng guideline: chốt nhánh, `thresholds.yaml`, lý do từ phân bố; duyệt cuối |
|   2 | Chưa cung cấp (Git: Hungcui) | Chưa cung cấp | Chưa cung cấp | P2 | Người chạy lệnh: `labkit`, `fusion_checks_l2.py`, tạo flags và hold-out, giữ tên tệp |
|   3 | Chưa cung cấp (Git: damtranminhquang125-oss) | Chưa cung cấp | Chưa cung cấp | P3 | Trưởng nhật ký: `audit_log.csv`, quỹ 30 lượt; đối chiếu `checked/correct` |
|   4 | Chưa cung cấp (Git: ntha291) | Chưa cung cấp | Chưa cung cấp | P4 | Trưởng QC: `qc6.csv`, `decision.md`; kiểm nguyên nhân và điều kiện Hold/Rework |

*(Nếu nhóm 5 người, thêm dòng `5` với bí danh `P5`, vai trò `Điều phối (giữ giờ, 5 slide)`.)*

## Phân công và bàn giao

| Giai đoạn | Người phụ trách chính | Tệp/bằng chứng bàn giao | Người kiểm tra chéo |
| --- | --- | --- | --- |
| T1 · Khởi tạo CVAT và ba nhân chứng | P1 + P2 | `TEAM.md`, checkpoint `team` | P3 ghi nhận bất đồng, P4 kiểm đủ thông tin |
| T2 · Sức khỏe track và ngưỡng | P1 | `ket-qua/track_health_01..04.csv`, `ket-qua/thresholds.yaml` | P2 kiểm lệnh/chữ ký tệp; P4 kiểm mỗi ngưỡng có số liệu và lý do |
| T3 · Cờ và xác nhận | P2 + P3 | `ket-qua/flags_01..04.csv`, `ket-qua/audit_log.csv`, `ket-qua/check_report.md` | P1 duyệt precision; P4 kiểm mã nguyên nhân |
| T4 · Hold-out sequence 05 | P2 | `ket-qua/flags_holdout.csv`, checkpoint `holdout` | P1 xác nhận chạy sau tag `lock-d27`; P3 ghi lượt xem nếu có |
| T5 · QC và quyết định | P4 | `ket-qua/qc6.csv`, `ket-qua/decision.md` | P1 duyệt đơn vị quyết định; P2 đối chiếu với flags |
| T6 · Báo cáo và nộp | P1 điều phối | `report/team/group_report.md`, báo cáo cá nhân, `ket-qua/present.pdf`, checkpoint `submit` | Cả nhóm review trước commit/push |

### Quy ước làm việc

- P3 là người duy nhất ghi `ket-qua/audit_log.csv` để không vượt quỹ 30 lượt, tối đa 3 lượt/track và 10 lượt/sequence.
- P1 khóa ngưỡng và tạo tag `lock-d27` trước khi chạy sequence 05; không sửa ngưỡng sau tag.
- Mỗi thành viên cần bổ sung **họ tên thật, MSSV, email** vào bảng trên và tạo báo cáo riêng theo mẫu trong `report/team/`.
- Không commit `data/`, ảnh, PCD/BIN, zip CVAT, mật khẩu hoặc API key.

Chia sequence 01–04 cho các máy: một sequence chỉ nằm trên một máy CVAT; ai mở ảnh của sequence nào thì sang máy đó. Trưởng nhật ký là người duy nhất ghi `audit_log.csv` để quỹ 30 lượt không bị đếm trùng.

## Ghi nhận T1 · Ba nhân chứng (frame 0, sequence 01)

- Xe đỗ track: ...
- Xe chạy track: ...
- Nhân chứng đang bất đồng (nếu có): ...

## Cá nhân

Mỗi thành viên tạo một báo cáo riêng trong `report/team/` theo dạng:

```text
report/team/MSSV_HoTen.md
```

Ví dụ: `report/team/2A20260001_NguyenVanAn.md`.
