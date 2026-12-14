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
|   1 | Nguyễn Hoàng Nhân | Chưa cung cấp | Chưa cung cấp | P1 | Điều phối/guideline; phân tích `sequence_01`, chốt ngưỡng từ cả 4 sequence, duyệt cuối |
|   2 | Nguyễn Quốc Hưng | 2A202604038 | hungcui710@gmail.com | P2 | Phân tích `sequence_02`; chạy checker và tích hợp flags/health của 4 sequence; giữ tên tệp |
|   3 | Chưa cung cấp (Git: damtranminhquang125-oss) | Chưa cung cấp | Chưa cung cấp | P3 | Phân tích `sequence_03`; chủ trì `audit_log.csv`, quỹ 30 lượt; đối chiếu `checked/correct` |
|   4 | Chưa cung cấp (Git: ntha291) | Chưa cung cấp | Chưa cung cấp | P4 | Phân tích `sequence_04`; chủ trì `qc6.csv`, `decision.md`; kiểm nguyên nhân và điều kiện Hold/Rework |

*(Nếu nhóm 5 người, thêm dòng `5` với bí danh `P5`, vai trò `Điều phối (giữ giờ, 5 slide)`.)*

## Phân công và bàn giao

| Giai đoạn | Người phụ trách chính | Tệp/bằng chứng bàn giao | Người kiểm tra chéo |
| --- | --- | --- | --- |
| T1 · Khởi tạo CVAT và ba nhân chứng (sequence 01) | P1 + P2 | `TEAM.md`, checkpoint `team`; ghi track xe đỗ/xe chạy và bất đồng ở frame 0 | P3 ghi nhận bất đồng, P4 kiểm đủ thông tin |
| T2 · Sức khỏe track và ngưỡng | P1 điều phối; P1–P4 mỗi người phụ trách một sequence (01–04) | `ket-qua/track_health_01..04.csv`, `ket-qua/thresholds.yaml`; mỗi người gửi nhận xét phân bố track của sequence mình | P2 kiểm lệnh/tệp; P4 rà lý do ngưỡng; P1 tổng hợp và khóa |
| T3 · Cờ và xác nhận | P2 tích hợp; P1–P4 rà flags theo sequence được giao; P3 quản lý lượt xem | `ket-qua/flags_01..04.csv`, `ket-qua/audit_log.csv`, `ket-qua/check_report.md` | P1 duyệt precision; P4 kiểm mã nguyên nhân; người rà chéo khác chủ sequence |
| T4 · Hold-out sequence 05 (chờ dữ liệu) | P2 chuẩn bị lệnh; P1 khóa ngưỡng/tag `lock-d27` | `ket-qua/flags_holdout.csv` và checkpoint `holdout` chỉ khi sequence 05 được cung cấp | P1 xác nhận chạy sau tag; P3 ghi lượt xem nếu có; không lấy 01–04 giả làm hold-out |
| T5 · QC và quyết định | P4 | `ket-qua/qc6.csv`, `ket-qua/decision.md` | P1 duyệt đơn vị quyết định; P2 đối chiếu với flags |
| T6 · Báo cáo và nộp | P1 điều phối | `report/team/group_report.md`, báo cáo cá nhân, `ket-qua/present.pdf`, checkpoint `submit` | Cả nhóm review trước commit/push |

### Quy ước làm việc

- **Phạm vi dữ liệu hiện có:** workspace có `sequence_01`–`sequence_04`; mỗi sequence có `labels.json`, `detections_2d.json`, `calib_log.json`, 20 frame LiDAR và 20 frame cho mỗi camera `cam01`, `cam03`, `cam05`. Chưa thấy `sequence_05`, nên chưa thể làm hold-out hoặc hoàn tất checkpoint `holdout`.
- **Chia dữ liệu:** P1 → `sequence_01`, P2 → `sequence_02`, P3 → `sequence_03`, P4 → `sequence_04`. Mỗi người kiểm tra health/flags của sequence mình và báo nhận xét cho P1/P2; không tự sửa ngưỡng chung hoặc đầu ra của sequence khác.
- P3 là người duy nhất ghi `ket-qua/audit_log.csv` để không vượt quỹ 30 lượt; giữ giới hạn tối đa 3 lượt/track và 10 lượt/sequence. Mỗi người gửi P3 thông tin lượt xem, không ghi trực tiếp vào sổ.
- P1 khóa ngưỡng và tạo tag `lock-d27` trước khi chạy sequence hold-out nếu/ khi được cung cấp; không sửa ngưỡng sau tag. Sequence 01–04 là tập phân tích hiện có, không dùng thay cho hold-out.
- Mỗi thành viên cần bổ sung **họ tên thật, MSSV, email** vào bảng trên và tạo báo cáo riêng theo mẫu trong `report/team/`.
- Không commit `data/`, ảnh, PCD/BIN, zip CVAT, mật khẩu hoặc API key.

Chia sequence 01–04 cho các máy: một sequence chỉ nằm trên một máy CVAT; ai mở ảnh của sequence nào thì sang máy đó. Trưởng nhật ký là người duy nhất ghi `audit_log.csv` để quỹ 30 lượt không bị đếm trùng.

## Ghi nhận T1 · Ba nhân chứng (frame 0, sequence 01)

- Xe đỗ track: track 1–6 (`speed` 0.36–0.58 m/s; ví dụ `track 4` và `track 5` thấy trên cả 3 camera, độ lệch 0.62–2.94 px, 372–379 điểm LiDAR)
- Xe chạy track: track 7–10 (`speed` 6.77–13.36 m/s; ví dụ `track 7` và `track 8` thấy trên cả 3 camera, độ lệch 0.34–2.95 px, 376–380 điểm LiDAR)
- Nhân chứng đang bất đồng (nếu có): Không có ở frame 0 — ba nhân chứng (điểm LiDAR, ảnh `cam01/cam03/cam05` và cuboid 3D) đồng ý; khung chiếu ôm khít thân xe trên ảnh camera, chỉ có một số điểm LiDAR nhiễu nằm sát ranh giới hoặc tràn nhẹ ra mép cuboid.

## Cá nhân

Mỗi thành viên tạo một báo cáo riêng trong `report/team/` theo dạng:

```text
report/team/MSSV_HoTen.md
```

Ví dụ: `report/team/2A20260001_NguyenVanAn.md`.
