# Báo cáo cá nhân — NguyenTheAnh-2A202603242

## 1. Thông tin thành viên

- Họ tên: Nguyễn Thế Anh
- MSSV: 2A202603242
- Email: ntheanh291@gmail.com
- Bí danh & vai trò trong nhóm: P4 — Phụ trách phân tích `sequence_04`; chủ trì `ket-qua/qc6.csv` và `ket-qua/decision.md`; kiểm tra chéo lý do ngưỡng T2, mã nguyên nhân gốc và điều kiện Hold/Rework.

## 2. Phần việc phụ trách và đóng góp cụ thể

- **Ngưỡng đã đề xuất và con số làm căn cứ:** Rà soát phân bố 11 track của `sequence_04` trong `ket-qua/track_health_04.csv` kết hợp toàn bộ 41 track của `sequence_01..04`:
  - `calib_deg: 0.5` giữ nguyên theo tiêu chí lô; trong `sequence_04`, độ lệch trung vị cả 3 camera đều nằm dưới ngưỡng (`cam01 = 2.45 px / 0.14°`, `cam03 = 2.24 px / 0.13°`, `cam05 = 2.77 px / 0.16°`).
  - `moving_speed_ms: 1.0` tách sạch nhóm xe đỗ (`0.0–0.75 m/s`, riêng `sequence_04` từ `0.42–0.75 m/s`) khỏi nhóm xe chạy (`6.77–13.36 m/s`, riêng `sequence_04` từ `8.37–13.14 m/s`).
  - `size_cv: 0.05` giữ nguyên (trong `sequence_04`, cả 11/11 track có `size_cv = 0.0`, giúp phân biệt với `sequence_01 track 3` đạt `0.1111`); giữ `car_size_range.l = [3.0, 6.0] m` để bắt dứt điểm `sequence_04 track 5` (`l_mean = 9.50 m`).
  - `yaw_jump_deg: 120` (11/11 track của `sequence_04` có `max_yaw_jump_deg = 0.0°`, tách biệt với `sequence_03 track 2` lật `180.0°`).
  - `v_max_car_ms: 50` an toàn phía trên tốc độ xe chạy cao nhất (`13.14 m/s` ở `sequence_04 track 9`, `13.36 m/s` trên toàn bộ 4 sequence).
  - `no_support_frames: 3` (và `min_points: 10`) bắt gọn `sequence_04 track 90` tồn tại 8 frame (`f4–11`) với `0` điểm LiDAR trên mặt đường (`32–40` điểm toàn hộp đều là mặt đường).
  - `moving_px: 6.0` và `calib_min_frames: 3` phù hợp với độ lệch `moving - parked` trên `sequence_04` (`gap_med` chỉ từ `-0.95 px` đến `+1.09 px`, tối đa `4.03 px` đơn lẻ ở `cam01 f16`), không sinh cờ giả.
- **Các cờ đã xem trên CVAT (`D27-NHOM36-seq04`, Task 1 trên CVAT `v2.85.0`):** Precision `2/2`, gửi 2 lượt mở ảnh dưới bí danh `P4` cho P3 ghi vào `ket-qua/audit_log.csv`:
  1. `sequence_04 / frame 8 / track 5 / cam01` (`size_plausible`, `l=9.50 w=1.77 h=1.50`): **đúng (`yes`)** — hộp cuboid bị kéo dài bất thường (~`9.50 m`, gần gấp đôi chiều dài thân xe thật), mã nguyên nhân gốc `LBL`.
  2. `sequence_04 / frame 4 / track 90 / cam01` (`no_support`, `< 10 pts`): **đúng (`yes`)** — khung chiếu lên ảnh không có xe thật tương ứng, chỉ chứa điểm LiDAR mặt đường (`pts_above = 0`), xác nhận là box ma, mã nguyên nhân gốc `LBL` (hoặc `MDL`).
- **Một lần đổi ý khi thấy số liệu mới:** Ban đầu khi đọc `ket-qua/track_health_04.csv`, thấy `track 5` có `median_residual_px = 8.5 px` (cao nhất trong toàn bộ 41 track và tiệm cận ngưỡng `9 px ≈ 0.5°`), tôi nghi ngờ `cam01` hoặc `cam05` của `sequence_04` bị lệch calibration nhẹ. Tuy nhiên, khi kiểm tra phân bố theo từng camera (`cam01 = 2.45 px`, `cam03 = 2.24 px`, `cam05 = 2.77 px`), kiểm tra `calib_log.json` không đổi qua 20 frame (`max_diff = 0.0`), và đối chiếu 9 track sạch còn lại (`1.5–4.4 px`) cùng ảnh CVAT, tôi nhận ra độ lệch tâm chiếu `8.5 px` ở `track 5` chỉ là hệ quả của việc kéo dài hộp lên `9.50 m` chứ camera không lệch calibration. Từ đó tôi đổi sang kết luận `Release` cho `cam03` và `Rework` cục bộ cho `track 5` và `track 90`.
- **Dấu hiệu tin nhất để phân biệt calibration và đồng bộ:** So sánh đồng thời độ lệch hình chiếu (px) của **nhóm xe đỗ** và **nhóm xe chạy** trên cùng một camera theo chuỗi frame: nếu cả xe đỗ lẫn xe chạy cùng lệch một khoảng tương đương và giữ ổn định từ một frame trở đi thì là **lệch calibration** (`SNS`); nếu xe đỗ vẫn khớp ảnh còn xe chạy lệch rõ và tăng theo vận tốc (hiệu `moving - parked` vượt ngưỡng liên tiếp) thì là **lệch đồng bộ thời gian** (`SNS`/`PRC`). Trên `sequence_04`, cả hai nhóm đều khớp (`cam01`: xe đỗ `2.58 px`, xe chạy `2.09 px`; `cam03`: `1.79 px` vs `2.92 px`; `cam05`: `3.08 px` vs `2.31 px`) nên loại trừ được cả hai loại lỗi hệ thống này.

## 3. Bằng chứng

- Nâng cấp CVAT local lên `v2.85.0` (và `cvat-sdk 2.86.0`), đóng gói `../d27-cvat/seq04.zip` (`20 frames x 3 cameras`) và tạo Task 1 `D27-NHOM36-seq04` nạp sẵn 11 track cuboid từ `data/sequence_04/labels.json`.
- Chạy `scripts/fusion_checks_l2.py` xuất `ket-qua/flags_04.csv` và xác nhận đúng `2/2` cờ (`track 5` `size_plausible`, `track 90` `no_support`, điền `checked=yes`, `correct=yes`).
- Chủ trì tạo và cập nhật `ket-qua/qc6.csv` (12 dòng `camera × sequence`) và `ket-qua/decision.md` (chia quyết định ở đơn vị nhỏ nhất: `Rework` riêng cho `track 5` và `track 90`, `Release` cho `cam03` và các track bình thường của `sequence_04`, giữ `Hold` cho các sequence chưa hoàn tất T3/T4).
- Gửi nhận xét phân bố `sequence_04` và kết quả rà soát 6 ngưỡng T2 cho P1/P2; gửi 2 dòng log `P4` cho P3 ghi vào `ket-qua/audit_log.csv`.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi nhiều khả năng là **lệch đồng bộ thời gian (time-sync offset)** giữa camera và LiDAR/nhãn 3D, vì xe đỗ đứng yên không dịch chuyển trong khoảng lệch `Δt` nên vẫn khớp, còn xe chạy đã di chuyển quãng đường `v · Δt` khiến hộp chiếu lệch tỷ lệ với vận tốc. Mã nguyên nhân gốc là **`SNS`** (cảm biến/đồng bộ phần cứng) hoặc **`PRC`** (quy trình xử lý, ghép dấu thời gian).
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để giữ tính độc lập, khách quan của tập kiểm tra (**hold-out**), ngăn việc nhìn kết quả trên `sequence_05` rồi chỉnh lại ngưỡng cho đẹp số (`overfitting` / `data leakage`). Khi chạy đúng một lần với bộ ngưỡng đã khóa tại tag `lock-d27`, kết quả mới đánh giá trung thực hiệu quả của bộ kiểm tra trên dữ liệu mới.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Hai nguyên nhân có thể là: (a) **Đổi/nhầm ID track (ID swap / ID switch)** khiến `track_id` nhảy sang một xe khác ở frame kế tiếp; hoặc (b) **Lỗi đặt/kéo nhầm vị trí cuboid (bad box / teleport)** ở một frame làm tâm hộp nhảy vọt bất thường. Dùng **1 lượt mở ảnh** trên CVAT tại đúng cặp frame bị gắn cờ trên camera nhìn thấy xe đó: nếu cuboid mang `track_id` đó ôm khớp một chiếc xe khác → **ID swap**; nếu cuboid bị đặt lệch hẳn ra khỏi thân xe và đám mây điểm LiDAR của chính nó → **bad box**.
