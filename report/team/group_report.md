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
- `sequence_05`: Chưa có dữ liệu hold-out, chưa chạy và chưa được dùng sequence 01–04 thay thế.

## 5. Trạng thái nộp bài

Các phần còn chờ dữ liệu hoặc bằng chứng: `flags_holdout.csv`, `present.pdf`, tag `lock-d27`, và xác nhận CVAT cho các cờ còn lại. Không kết luận hoàn thành trước khi có sequence 05 và chạy `python -m labkit --checkpoint submit` thành công.

## 6. Đóng góp cá nhân

- P1 Nguyễn Hoàng Nhân: điều phối, phân tích sequence 01, tổng hợp ngưỡng và duyệt cuối.
- P2 Nguyễn Quốc Hưng: phân tích sequence 02, chạy checker và tích hợp kết quả.
- P3: phân tích sequence 03 và quản lý audit log.
- P4 Nguyễn Thế Anh: phân tích sequence 04, QC6 và quyết định bàn giao.
