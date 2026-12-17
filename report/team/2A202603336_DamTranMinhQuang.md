# Báo cáo cá nhân — Đàm Trần Minh Quang — 2A202603336

## 1. Thông tin thành viên

- Họ tên: Đàm Trần Minh Quang
- MSSV: `2A202603336`
- Email: `damtranminhquang125@gmail.com`
- Bí danh & vai trò trong nhóm: `P3` — Trưởng nhật ký mở ảnh & Kiểm định viên `sequence_03` (phân tích `ket-qua/track_health_03.csv` và `ket-qua/flags_03.csv`, chủ trì sổ `ket-qua/audit_log.csv` quản lý quỹ 30 lượt, đối chiếu `checked/correct`, tổng hợp/cập nhật bảng đúng-sai trong `ket-qua/check_report.md`).

## 2. Phần việc phụ trách và đóng góp cụ thể

- **Ngưỡng đã đề xuất và con số làm căn cứ (khớp `ket-qua/thresholds.yaml` đã khóa tại tag `lock-d27`):**
  - Đề xuất và đối chứng cho **`moving_px: 6.0`** (kèm `moving_speed_ms: 1.0` và `calib_min_frames: 3`): Trên toàn bộ 41 track của 4 sequence (`ket-qua/track_health_01..04.csv`), 25 xe đỗ nằm trong `[0.0, 0.75] m/s` (riêng `sequence_03`: 6 xe đỗ `track 1–6` từ `0.42–0.59 m/s`) còn 16 xe chạy nằm trong `[6.77, 13.36] m/s` (riêng `sequence_03`: 4 xe chạy `track 7–10` từ `10.60–12.88 m/s`). Trên `sequence_02` sạch, nhiễu nền `moving - static` tối đa đơn frame chỉ đạt `4.5 px` (`cam03` f1) và `4.3 px` (`cam05` f1) — siết xuống `4.0 px` / `1` frame sẽ tạo 2 cờ giả. Trái lại, trên `sequence_03 cam05` đoạn `frame 0–9`, nhóm xe đỗ có trung vị **`1.93 px` (`n=50`)** còn nhóm xe chạy vọt lên **`12.48 px` (`n=35`)**, tạo hiệu `moving - static` trung vị **`9.7 px`** (cực đại `13.8 px`). Đặt `moving_px: 6.0` và `calib_min_frames: 3` tách gọn lỗi đồng bộ thật khỏi nhiễu nền.
  - Đóng góp căn cứ từ `ket-qua/track_health_03.csv` cho hai ngưỡng nhãn đã khóa trong `ket-qua/thresholds.yaml`: **`yaw_jump_deg: 120`** (40/41 track có `max_yaw_jump_deg = 0.0°`, riêng `sequence_03 track 2` nhảy `180.0°`) và **`v_max_car_ms: 50`** (tốc độ xe chạy hợp lệ cao nhất trên `sequence_03` là `12.88 m/s` ở `track 10`, trên cả 4 sequence là `13.36 m/s`, còn cặp hoán đổi ID `track 4` và `track 6` ở `sequence_03` frame `11–12` nhảy tới `84 m/s`; đồng thời `size_cv` của `track 4` và `track 6` chỉ là `0.0208` và `0.021`, nằm dưới `size_cv: 0.05` nên không nhầm sang `size_drift`).
- **Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao):**
  - Cờ đã kiểm: `sequence_03` / `frame 0` / `track_id = 7` (đối chiếu đồng thời với xe đỗ `track_id = 3` và `track_id = 1` trong cùng khung ảnh) / `cam05` — luật `moving_only` báo `moving-static 9.7 px` (`frame 0–9`).
  - Kết luận: **Cờ ĐÚNG (`checked = yes`, `correct = yes`)**.
  - Lý do: Tại frame `0` trên `cam05`, xe chạy `track 7` (`11.52 m/s`, hướng `+x`) có hình chiếu cuboid tụt lại phía sau thân xe trên ảnh khoảng **`18.4 px`**, trong khi xe đỗ `track 3` cùng cự ly `x ≈ 18.1 m` khớp với sai số **`1.5 px`** và xe đỗ `track 1` khớp **`3.5 px`**. Khi đối chiếu chéo chính `track 7` tại frame `0` trên `cam01`, hình chiếu khớp sát ảnh (`~1.8 px`) và cuboid 3D ôm khít đám mây điểm LiDAR. Điều này khẳng định lỗi nằm riêng ở lệch đồng bộ thời gian luồng `cam05` (`SNS` hoặc `PRC`), không phải lỗi calibration hay lỗi gán nhãn 3D.
- **Một lần đổi ý khi thấy số liệu mới:**
  - Khi nhìn khoảng cờ `moving_only` trong `ket-qua/flags_03.csv` chỉ ghi **`frame_from = 0, frame_to = 9`** và bảng `f10–19` của `cam05` cho trung vị xe chạy giảm về **`4.98 px`** (`n=26`) so với xe đỗ `2.13 px` (`n=50`), tôi ban đầu tưởng luồng `cam05` tự đồng bộ lại từ frame `10`.
  - Tuy nhiên, khi kiểm tra phân bố theo từng track (`track 10` có `median_residual_px = 6.6 px`, cao nhất `sequence_03`) và mở rộng kiểm tra trên `track 8` (xe chạy ngược chiều `-x` với tốc độ `10.60 m/s`, đang tiến gần `x = 13.09 m`) tại **`frame 12` trên `cam05`**, tôi thấy hình chiếu `track 8` vẫn lệch **`> 80 px`** trong khi xe đỗ cùng khung vẫn khớp **`~1.6 px`**. Nguyên nhân cờ dừng sau frame `9` là `track 10` đã ra khỏi mép trái ảnh từ frame `5`, còn hai xe chạy `track 7` và `track 9` đi xa `30–45 m` gần trục quang học nên độ trễ `~0.2 s` chỉ còn chiếu thành vài pixel, kéo trung vị nhóm xe chạy xuống dưới ngưỡng `6.0 px`. Vì vậy tôi đổi kết luận: **lỗi đồng bộ `cam05` của `sequence_03` kéo dài toàn bộ `frame 0–19`** và đề xuất P4 chuyển sang **`Rework` (`SNS`/`PRC`) toàn chuỗi `cam05` `frame 0–19`** khi cập nhật `qc6.csv` và `decision.md`.
- **Dấu hiệu tin nhất để phân biệt calibration và đồng bộ:**
  - So sánh đồng thời sai số hình chiếu (px) của **nhóm xe đỗ (`speed < 1 m/s`)** và **nhóm xe chạy (`speed > 1 m/s`)** trên **cùng một camera và cùng đoạn frame**:
    - Nếu **cả xe đỗ lẫn xe chạy cùng lệch một biên độ tương đương** và giữ ổn định dạng bậc thang từ một frame trở đi (như `sequence_01 cam03` từ frame `8`: xe đỗ **`18.71 px`**, xe chạy **`20.53 px`**, góc **`1.10°`**; toàn chuỗi f0–19: `15.84 px` vs `13.28 px`) → dấu hiệu **calibration (`SNS`)**.
    - Nếu **xe đỗ khớp sát ảnh (`~2 px`) còn chỉ xe chạy lệch mạnh theo phương chuyển động** và đổi chiều lệch khi xe chạy ngược hướng (như `sequence_03 cam05` f0–9: xe đỗ **`1.93 px`**, xe chạy **`12.48 px`**, `moving - static = 9.7 px`; toàn chuỗi f0–19: `2.08 px` vs `9.59 px`) → dấu hiệu **lệch đồng bộ thời gian (`SNS`/`PRC`)**.
- **Quy trình kiểm chứng công cụ hỗ trợ (tuân thủ `RULES.md`):**
  - Chỉ xử lý trên dữ liệu số (`labels.json`, `calib_log.json`, `detections_2d.json`, `track_health_01..04.csv`, `flags_01..04.csv`, `flags_holdout.csv`), tuyệt đối không đưa ảnh camera vào AI. Các lượt kiểm định của `sequence_03` được đối chiếu bằng mắt trên CVAT 3D local (`http://localhost:8080`) trước khi cập nhật `flags_03.csv`, `audit_log.csv` và `check_report.md`.

## 3. Bằng chứng

- [TEAM.md](../../TEAM.md): Hoàn thiện thông tin thành viên `P3` (`Đàm Trần Minh Quang`, MSSV `2A202603336`, email `damtranminhquang125@gmail.com`) và đối chiếu thống nhất mục **T1 · Ba nhân chứng (frame 0, sequence 01)**.
- [ket-qua/track_health_03.csv](../../ket-qua/track_health_03.csv) & [ket-qua/thresholds.yaml](../../ket-qua/thresholds.yaml): Đối chiếu 10 track của `sequence_03` (`track 2` `max_yaw_jump_deg = 180.0`, `track 4 & 6` `size_cv = 0.0208 & 0.021`, `track 10` `median_residual_px = 6.6`) góp phần chốt 6 ngưỡng có lý do trong `thresholds.yaml` (đã khóa tại tag `lock-d27`, commit `304b477`).
- [ket-qua/flags_03.csv](../../ket-qua/flags_03.csv): Khớp 4 cờ của `sequence_03` và điền đầy đủ `checked = yes, correct = yes` cho cả 4 dòng (precision **`4/4`**):
  - `moving_only` trên `cam05` (`frame 0–9`, `moving-static 9.7 px`, thực tế kéo dài `frame 0–19`, mã `SNS`/`PRC`).
  - `yaw_flip` ở `track 2` (`frame 6–9`, lật `180°`, mã `LBL`).
  - `implied_speed` ở `track 4` và `track 6` (`frame 11–12`, `84 m/s` do hoán đổi ID kéo dài `frame 12–19`, mã `LBL`).
- [ket-qua/audit_log.csv](../../ket-qua/audit_log.csv): Chủ trì hợp nhất sổ nhật ký mở ảnh với tổng hiện tại **`15 / 30` lượt** cho đủ cả 4 sequence thực hành (còn **`15 / 30` lượt** cho hold-out `sequence_05` sau `flags_holdout.csv`; mọi sequence `<= 10` lượt, mọi track `<= 3` lượt, đủ `track_id`, `reason`, `finding`):
  - Dòng `2–3` (`reviewer = P2`, `sequence_02`): 2 lượt spot-check chuỗi sạch.
  - Dòng `4–5` (`reviewer = P4`, `sequence_04`): 2 lượt xác nhận `track 5` (`size_plausible`) và `track 90` (`no_support`).
  - Dòng `6–12` (`reviewer = P3`, `sequence_03`): 7 lượt xác nhận đủ `4/4` cờ của `sequence_03` (`track 7`: 2, `track 8`: 2, `track 2`: 1, `track 4`: 1, `track 6`: 1).
  - Dòng `13–16` (`reviewer = P1`, `sequence_01`): 4 lượt xác nhận `calib_step` (`cam03`, `track 2` f7–8 và `track 10` f8) và `size_drift` (`track 3` f10 `cam01`).
- [ket-qua/check_report.md](../../ket-qua/check_report.md): Cập nhật bảng đúng/sai cho đủ 4 sequence thực hành (**`8/8`**: `sequence_01` `2/2`, `sequence_02` `0` cờ sạch, `sequence_03` `4/4`, `sequence_04` `2/2`), đối chiếu thử nghiệm siết ngưỡng từ `sequence_02` sạch, bảng px xe đỗ/xe chạy và trạng thái quỹ `15 / 30` lượt (còn `15 / 30` lượt cho `sequence_05`).
- Bàn giao kết quả xác nhận `sequence_03` cho P4 cập nhật trạng thái từ `Hold (chua_kiem)` sang `Rework` theo đơn vị nhỏ nhất trong `ket-qua/qc6.csv` và `ket-qua/decision.md` (`cam05` `frame 0–19` `Rework` do lỗi đồng bộ `SNS`/`PRC`; `cam01` & `cam03` sạch về cảm biến, chỉ `Rework` nhãn 3D `LBL` cho `track 2` `f6–9` và `track 4, 6` `f12–19`), đồng thời sẵn sàng tiếp nhận lượt kiểm CVAT cho 3 cờ của `ket-qua/flags_holdout.csv` (`sequence_05`).

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi nhiều khả năng là **lệch đồng bộ thời gian (time-sync / lệch timestamp)** giữa thời điểm chụp của camera và mốc thời gian của LiDAR / nhãn cuboid 3D. Xe đỗ có vận tốc `v ≈ 0` nên trong khoảng trễ `Δt` không dịch chuyển và vẫn khớp ảnh; ngược lại xe đang chạy đã đi được quãng `v · Δt`, làm hình chiếu bị trượt khỏi thân xe `10 px` dọc theo phương chuyển động. Mã nguyên nhân gốc là **`SNS`** (đồng bộ phần cứng/cảm biến) hoặc **`PRC`** (quy trình ghép timestamp khi đóng gói dữ liệu).
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Vì `sequence_05` là **tập kiểm tra giữ lại (hold-out)** dùng để đánh giá khách quan bộ quy tắc auto-QC trên dữ liệu mới. Nếu xem kết quả của `sequence_05` rồi mới điều chỉnh lại `thresholds.yaml` cho khớp, ta sẽ phạm **rò rỉ dữ liệu kiểm tra (data leakage)** và **tinh chỉnh quá khớp (overfitting ngưỡng)**, làm sai lệch đánh giá thực tế. Khóa ngưỡng bằng tag `lock-d27` và chạy đúng một lần đảm bảo tính trung thực khoa học của kết quả hold-out.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời:
     - **Hai nguyên nhân có thể:** (1) **Lỗi gán nhãn (`LBL` — hoán đổi/nhầm ID hoặc đặt nhầm box):** Hai xe khác nhau cách nhau `~8 m` bị tráo hoặc nối nhầm chung một `track_id` trong `0.1 s` (`Δs/Δt ≈ 80 m/s`, như cặp `track 4 & 6` nhảy `84 m/s` ở `sequence_03` frame `11–12`), hoặc người gán nhãn kéo nhầm cuboid sang vị trí sai; (2) **Lỗi quy trình dữ liệu (`PRC` — mất đoạn frame / sai timestamp):** Chuỗi thu bị rớt khoảng `0.8–1.0 s` dữ liệu ở giữa nhưng timestamp vẫn ghi cách nhau `0.1 s`.
     - **Một lượt mở ảnh để phân biệt:** Mở **1 lượt trên CVAT tại frame ngay sau bước nhảy (`frame_to`, chọn camera nhìn rõ vùng đó kèm khung 3D)**: nếu các xe khác và bối cảnh chỉ nhích bình thường sau `0.1 s` nhưng `track_id` lại nhảy sang ôm một chiếc xe khác (hoặc lệch ra khỏi xe thật) thì là **lỗi ID / box (`LBL`)**; ngược lại nếu **toàn cảnh và mọi xe đang chạy khác cùng đồng loạt nhảy vọt tương ứng ~1 giây** trong khi vẫn là đúng chiếc xe đó thì là **lỗi mất frame / sai `timestamp` (`PRC`)**.
