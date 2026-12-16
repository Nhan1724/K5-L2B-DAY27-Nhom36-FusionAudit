# Báo cáo cá nhân — Nguyễn Hoàng Nhân (2A202603246)

## 1. Thông tin thành viên

- Họ tên: Nguyễn Hoàng Nhân
- MSSV: 2A202603246
- Email: anh359074@gmail.com
- Bí danh & vai trò: P1 — điều phối/guideline, phân tích `sequence_01`, tổng hợp và khóa ngưỡng, duyệt cuối.

## 2. Phần việc phụ trách và đóng góp cụ thể

- **T1:** Ghi nhận ở frame 0 của `sequence_01`: track 1–6 là xe đỗ, track 7–10 là xe chạy; ba nhân chứng LiDAR, ảnh `cam01/cam03/cam05` và cuboid 3D đồng ý, chưa ghi nhận bất đồng.
- **T2:** Tổng hợp phân bố từ `track_health_01.csv` đến `track_health_04.csv` và chốt ngưỡng chung trong `ket-qua/thresholds.yaml`. Các điểm đáng chú ý gồm `sequence_01` track 3 có `size_cv=0.1111`, `sequence_03` track 2 có yaw jump `180°`, và `sequence_04` track 5 có `l_mean=9.50 m`.
- **T3:** Rà soát các cờ của `sequence_01`: `calib_step` ở `cam03`, frame 8–19 và `size_drift` của track 3, frame 10–19. Hai cờ này cần được xác nhận trực tiếp trên CVAT trước khi kết luận cuối; hiện chưa tự ghi nhận là đúng/sai vì dữ liệu CVAT không có trong workspace.
- **Dấu hiệu phân biệt calibration và đồng bộ:** nếu xe đỗ và xe chạy cùng lệch một biên độ ổn định thì nghi calibration; nếu xe đỗ khớp nhưng xe chạy lệch tăng theo vận tốc thì nghi time-sync.

## 3. Bằng chứng

- `ket-qua/track_health_01.csv` đến `track_health_04.csv`.
- `ket-qua/thresholds.yaml` với lý do cho từng ngưỡng.
- `ket-qua/flags_01.csv` và các kết quả flags của nhóm.
- `ket-qua/qc6.csv` và `ket-qua/decision.md` do P4 tổng hợp, được giữ Hold cho các sequence chưa đủ bằng chứng.
- `sequence_05` chưa được cung cấp nên chưa thể xác nhận hold-out hoặc tạo `flags_holdout.csv`.

## 4. Exit ticket

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Nhiều khả năng là lệch đồng bộ thời gian giữa camera và LiDAR/cuboid. Xe đỗ không di chuyển nên vẫn khớp, còn xe chạy bị lệch theo `v × Δt`. Mã nguyên nhân có thể là `SNS` hoặc `PRC`.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để giữ sequence 05 là hold-out độc lập, tránh nhìn kết quả rồi chỉnh ngưỡng theo dữ liệu kiểm tra, gây data leakage hoặc overfitting. Vì vậy cần tag `lock-d27` trước khi chạy.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Hai khả năng là ID switch giữa hai xe hoặc cuboid bị đặt/kéo sai vị trí ở một frame. Mở đúng camera và khoảng frame của cờ trên CVAT: nếu cuboid nhảy sang xe khác là ID switch; nếu vẫn giữ ID nhưng nằm ngoài xe và đám mây LiDAR là bad box.
