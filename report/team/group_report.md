# Báo cáo nhóm — Day 27

## 1. Thông tin nhóm

- Tên nhóm: Nhom36
- Nhánh thực hiện: A
- Thành viên và phân công: xem [TEAM.md](../../TEAM.md).

## 2. Tóm tắt ngưỡng và kết quả kiểm định

- Bộ ngưỡng chung đã được tổng hợp trong `ket-qua/thresholds.yaml`, dựa trên 41 track của sequence 01–04.
- Các ngưỡng đáng chú ý: `moving_px=6.0`, `moving_speed_ms=1.0`, `size_cv=0.05`, `yaw_jump_deg=120`, `v_max_car_ms=50`, `no_support_frames=3`.
- `sequence_02` không phát hiện cờ; `sequence_04` phát hiện và xác nhận hai vấn đề: cuboid track 5 quá dài và box ma track 90.
- `sequence_01` và `sequence_03` còn cờ cần xác nhận trực tiếp trên CVAT; trạng thái hiện tại là Hold/chưa kiểm.

## 3. Nhật ký xác nhận

Nhóm đã ghi 4 lượt spot-check vào `ket-qua/audit_log.csv`: 2 lượt cho sequence 02 do P2 thực hiện và 2 lượt cho sequence 04 do P4 thực hiện. Tổng số lượt hiện tại là `4 / 30`.

## 4. Quyết định bàn giao

- `sequence_02`: Release vì không có cờ và đã spot-check.
- `sequence_04`: Rework cục bộ cho track 5 và track 90; cam03 và các track bình thường có thể Release sau khi hoàn tất rework.
- `sequence_01`, `sequence_03`: Hold cho đến khi hoàn tất kiểm tra CVAT và cập nhật `checked/correct`.
- `sequence_05` (hold-out): Đã khóa ngưỡng tại tag `lock-d27` (`304b477`) và chạy **đúng 1 lần** `ket-qua/flags_holdout.csv` (không sửa ngưỡng), phát hiện **3 cờ**: `calib_step` `cam01` f12–19 (`0.75 deg`), `implied_speed` `track 3` f14–15 (`95 m/s`) và `implied_speed` `track 8` f14–15 (`91 m/s`). Tạm giữ `Hold` cho đến khi xác nhận trên CVAT (còn `26/30` lượt).

## 5. Trạng thái nộp bài

Đã hoàn tất khóa ngưỡng tại tag `lock-d27` (`304b477`) và chạy hold-out `ket-qua/flags_holdout.csv`. Các phần còn thiếu của nhóm trước khi nộp cuối: thông tin/MSSV & báo cáo cá nhân của **P3**, `ket-qua/present.pdf`, và xác nhận CVAT cho các cờ còn lại của `sequence_01`, `sequence_03`, `sequence_05` để cập nhật `qc6.csv`/`decision.md`.

## 6. Đóng góp cá nhân

- P1 Nguyễn Hoàng Nhân: điều phối, phân tích sequence 01, tổng hợp ngưỡng và duyệt cuối.
- P2 Nguyễn Quốc Hưng: phân tích sequence 02, chạy checker và tích hợp kết quả.
- P3: phân tích sequence 03 và quản lý audit log.
- P4 Nguyễn Thế Anh: phân tích sequence 04, QC6 và quyết định bàn giao.
