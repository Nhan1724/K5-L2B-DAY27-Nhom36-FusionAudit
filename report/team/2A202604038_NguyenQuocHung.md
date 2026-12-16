# Báo cáo cá nhân — NguyenQuocHung-2A202604038

## 1. Thông tin thành viên

- Họ tên: Nguyễn Quốc Hưng
- MSSV: 2A202604038
- Email: hungcui710@gmail.com
- Bí danh & vai trò trong nhóm: P2 — Phụ trách phân tích `sequence_02`; chạy bộ kiểm tra `labkit` / `fusion_checks_l2.py` và tích hợp `track_health_01..04.csv`, `flags_01..04.csv`; chuẩn bị lệnh chạy hold-out `sequence_05` sau tag `lock-d27`; giữ đúng quy ước tên tệp.

## 2. Phần việc phụ trách và đóng góp cụ thể

- **Ngưỡng đã đề xuất và con số làm căn cứ:** Đề xuất bộ ngưỡng tách nhiễu nền của `sequence_02` và đuôi phân bố trên toàn bộ 41 track của `sequence_01..04`, cụ thể:
  - `moving_px: 6.0` và `calib_min_frames: 3` vì trên 11/12 camera sạch (gồm cả 3 camera của `sequence_02`), hiệu `moving - parked` tối đa theo từng frame chỉ đạt `4.48 px` (`sequence_02 cam03` frame 1) và `4.32 px` (`sequence_02 cam05` frame 1) trong 1 frame đơn lẻ; thử siết xuống `moving_px = 4.0`, `calib_min_frames = 1` lập tức sinh 2 cờ giả, trong khi lỗi đồng bộ thật ở `sequence_03 cam05` đạt trung vị `9.7 px` suốt 10 frame liên tiếp (`f0..9`, cực đại `13.8 px`).
  - `moving_speed_ms: 1.0` vì 25/41 track xe đỗ nằm trong `[0.0, 0.75] m/s` và 16/41 track xe chạy nằm trong `[6.77, 13.36] m/s`.
  - `size_cv: 0.05` vì 38/41 track có `size_cv = 0.0`, 2 track bị đổi ID nhẹ ở `sequence_03` đạt `0.0208–0.0210`, tách rõ với `sequence_01 track 3` (`0.1111`).
  - `v_max_car_ms: 50` vì tốc độ bước nhảy lớn nhất của xe bình thường là `13.63 m/s` (`sequence_02 track 7`), còn lỗi ID swap đạt `84.4–84.5 m/s` (`sequence_03 track 4 & 6`).
  - `yaw_jump_deg: 120` (40/41 track `0.0°`, 1 track lật `180.0°`) và `no_support_frames: 3` (mọi track thật `>= 336` điểm LiDAR/frame, box ma `sequence_04 track 90` dưới 10 điểm suốt 8 frame `f4..11`).
- **Một cờ / lượt kiểm tra đã xem trên CVAT:** Khởi tạo và nạp sẵn cuboid cho task `D27-NHOM36-seq01` (Job 67) và `D27-NHOM36-seq02` (Job 68) trên CVAT `v2.85.0`. Với `sequence_02` (0 cờ từ bộ kiểm tra), thực hiện đúng 2 lượt spot-check bằng mắt trên CVAT để xác minh sequence sạch và gửi kết quả cho P3 ghi vào `ket-qua/audit_log.csv`:
  1. `sequence_02 / frame 10 / track 8 / cam03` (điểm có độ lệch số lớn nhất `18.7 px` do xe đi sát ego ở `x = 4.08 m`, kích thước chiếu rộng `946 px`): kết quả nhìn mắt thấy khung cuboid chiếu lên ảnh ôm khít thân xe, không bị lệch calibration hay đồng bộ; chỉ có một số điểm LiDAR nằm sát ranh giới hoặc tràn nhẹ ra mép cuboid (nhiễu bề mặt LiDAR trong dung sai biên `0.1 m`).
  2. `sequence_02 / frame 1 / track 7 / cam05` (frame có hiệu `moving - parked` cao nhất `4.3 px`): khung cuboid chiếu lên ảnh ôm khít thân xe chạy và các xe đỗ cùng khung, chỉ có vài điểm LiDAR sát mép box, xác nhận không có lỗi đồng bộ.
- **Một lần đổi ý khi thấy số liệu mới:** Khi kiểm tra trực tiếp trên CVAT 3D, tôi phát hiện `track 7` và `track 9` ở `sequence_02` (frame 0–17, `dx` từ `1.28 m` đến `4.43 m`) cũng như `track 8` và `track 10` ở `sequence_01` (frame 11–19) bị chồng đè lên nhau, đồng thời `track 8` (`sequence_02 cam03` frame 10) có độ lệch số `18.7 px` nên ban đầu nghi ngờ có lỗi nhãn hoặc ngưỡng bị lỏng. Tuy nhiên, khi kiểm tra đối chiếu số liệu: (1) cả `track 7` và `track 9` đều khớp 3 nhân chứng (độ lệch trung vị `2.27 px` và `1.95 px` trên 60/60 khung camera, >350 điểm LiDAR/box) và hiện tượng 2 xe cùng làn chạy xuyên qua nhau lặp lại ở `sequence_01 (8 & 10)` và `sequence_04 (8 & 10)` → xác định là đặc tính sinh dữ liệu mô phỏng chứ không phải lỗi gieo `LBL`; (2) dấu `dx` của `track 8` đảo chiều ngẫu nhiên (`f8: -8.2 px`, `f9: +4.1 px`, `f10: -12.2 px`) do xe áp sát camera (`x = 4.08 m`) và khi mở ảnh CVAT khung vẫn ôm khít thân xe; (3) thử siết `moving_px` xuống `4.0 px` chỉ tạo cờ giả đơn frame ở frame 1 (`4.5 px`). Từ đó tôi đổi sang kết luận `sequence_02` là sequence sạch (`Release`) và giữ ngưỡng `moving_px = 6.0`, `calib_min_frames = 3`.
- **Dấu hiệu tin nhất để phân biệt calibration và đồng bộ:** So sánh đồng thời độ lệch hình chiếu (px) của **nhóm xe đỗ** và **nhóm xe chạy** trên cùng camera theo chuỗi thời gian. Nếu cả xe đỗ lẫn xe chạy đều lệch cùng biên độ và nhảy bậc giữ ổn định từ một frame trở đi (như `sequence_01 cam03` từ frame 8: xe đỗ `15.84 px`, xe chạy `13.28 px`, góc `1.10°`) thì là lỗi calibration; nếu xe đỗ vẫn khớp (`~2 px`) còn xe chạy lệch rõ và tỷ lệ với vận tốc (như `sequence_03 cam05` frame 0–9: xe đỗ `2.08 px`, xe chạy `9.59 px`, hiệu trung vị `9.7 px`) thì là lỗi đồng bộ thời gian.

## 3. Bằng chứng

- Nâng cấp CVAT local lên `v2.85.0`, đóng gói zip ngoài repo (`../d27-cvat/seq01.zip`, `seq02.zip`) và tạo task `D27-NHOM36-seq01` (Task 61), `D27-NHOM36-seq02` (Task 62) kèm 10 track cuboid mỗi sequence.
- Xuất và kiểm tra 4 bảng sức khỏe track: `ket-qua/track_health_01.csv`, `ket-qua/track_health_02.csv`, `ket-qua/track_health_03.csv`, `ket-qua/track_health_04.csv`.
- Chạy `scripts/fusion_checks_l2.py` trên `sequence_02` xuất `ket-qua/flags_02.csv` (0 cờ), thực hiện kiểm tra độ nhạy ngưỡng trên sequence sạch, tổng hợp phân bố 41 track gửi P1 chốt `ket-qua/thresholds.yaml` và đề xuất `Release` cho cả 3 camera `sequence_02` gửi P4 cho `ket-qua/qc6.csv` và `ket-qua/decision.md`.
- Rà soát chéo tích hợp T3–T5: đối chiếu `ket-qua/flags_04.csv`, `ket-qua/qc6.csv`, `ket-qua/decision.md` của P4; khôi phục `checked=yes, correct=yes` trong `ket-qua/flags_04.csv`, sửa bảng precision `1/1` và bổ sung dòng `yaw_flip`, thử siết ngưỡng `sequence_02` cùng bảng số liệu xe đỗ/xe chạy trong `ket-qua/check_report.md`.
- Khóa ngưỡng tại tag `lock-d27` (commit `304b477`) và chạy **đúng 1 lần** `scripts/fusion_checks_l2.py` trên `sequence_05` xuất `ket-qua/flags_holdout.csv` (phát hiện 3 cờ: `calib_step` `cam01` f12–19 `0.75 deg`, `implied_speed` `track 3` f14–15 `95 m/s`, `implied_speed` `track 8` f14–15 `91 m/s`), sau đó cập nhật kết quả vào `qc6.csv`, `decision.md` và `group_report.md`.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi nhiều khả năng là **lệch đồng bộ thời gian (time-sync offset)** giữa camera và LiDAR/nhãn cuboid, vì vật đứng yên không đổi vị trí trong khoảng lệch `Δt` nên vẫn khớp, còn xe chạy đã dịch chuyển một đoạn `v · Δt` khiến hình chiếu bị trượt khỏi thân xe tỷ lệ với vận tốc. Mã nguyên nhân gốc là **`SNS`** (lỗi đồng bộ từ hệ thống cảm biến) hoặc **`PRC`** (lỗi quy trình ghép dấu thời gian/xử lý dữ liệu).
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để giữ tính khách quan của tập kiểm tra độc lập (**hold-out**), tránh việc nhìn kết quả trên `sequence_05` rồi quay lại tinh chỉnh ngưỡng cho khớp (`data leakage` / overfit ngưỡng). Chỉ khi chạy đúng một lần với bộ ngưỡng đã khóa tại tag `lock-d27`, kết quả mới phản ánh trung thực khả năng tổng quát hóa (tỷ lệ bắt lỗi và cờ giả) của bộ kiểm tra trên dữ liệu mới.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Hai nguyên nhân có thể là: (a) **Nhầm/đổi ID track (ID switch / ID swap)** giữa hai xe khác nhau ở hai frame liên tiếp khiến tâm track nhảy xa tức thời; hoặc (b) **Lỗi đặt/kéo nhầm vị trí cuboid (bad box / teleport)** ở một frame đơn lẻ khiến cùng một track bị dịch chuyển bất thường khỏi đám mây điểm của chiếc xe thật. Với **1 lượt mở ảnh** trên CVAT tại đúng cặp frame bị gắn cờ (`frame_from` → `frame_to`, chọn camera nhìn thấy rõ khu vực đó), quan sát xem cuboid mang `track_id` đó có nhảy sang ôm khớp một chiếc xe khác (→ **ID switch**) hay bị đặt trật ra ngoài/lệch hẳn khỏi thân xe và đám mây điểm LiDAR của chính nó (→ **bad box**).
