# Bảng đúng/sai của bộ kiểm tra — Day 27

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | sequence_01 | 1 | 0 | 0 | 0 | chưa kiểm | `cam03`, frame 8–19 (`1.10 deg`); cần P1 xác nhận trên CVAT |
| moving_only | sequence_03 | 1 | 0 | 0 | 0 | chưa kiểm | `cam05`, frame 0–9 (`moving-static 9.7 px`); cần xác nhận trên CVAT |
| size_plausible | sequence_04 | 1 | 1 | 1 | 0 | 1/1 | `track 5`, frame 0–19 (`l=9.50 m`); P4 đã xác nhận trên CVAT (`audit_log.csv` dòng 4) |
| size_drift | sequence_01 | 1 | 0 | 0 | 0 | chưa kiểm | `track 3`, frame 10–19 (`25% vs first frames`); cần P1 xác nhận trên CVAT |
| yaw_flip | sequence_03 | 1 | 0 | 0 | 0 | chưa kiểm | `track 2`, frame 6–9 (nhảy hướng `180°`); cần xác nhận trên CVAT |
| implied_speed | sequence_03 | 2 | 0 | 0 | 0 | chưa kiểm | `track 4` và `track 6`, frame 11–12 (`84 m/s`); cần xác nhận trên CVAT |
| no_support | sequence_04 | 1 | 1 | 1 | 0 | 1/1 | `track 90`, frame 4–11 (`< 10 pts`, `pts_above=0`); P4 đã xác nhận box ma (`audit_log.csv` dòng 5) |

*Lưu ý tổng hợp `sequence_04`: 2 cờ báo (1 `size_plausible`, 1 `no_support`), P4 đã xem 2/2 lượt và đúng 2/2 (tức `1/1` cho mỗi luật).*

## Sequence sạch (`sequence_02`) và kiểm tra độ chặt ngưỡng

- `sequence_02` không có cờ nào trên cả 6 luật (`ket-qua/flags_02.csv` chỉ có dòng tiêu đề; 10/10 track có `size_cv = 0.0`, `max_yaw_jump_deg = 0.0°`, `min_points = 336`, `calib_log.json` không đổi; góc lệch lớn nhất theo frame trên `cam01/03/05` là `0.18° / 0.21° / 0.24° < 0.5°`).
- **Kiểm tra thử siết ngưỡng trên `sequence_02`** (để xác minh không phải ngưỡng quá lỏng):
  - Giữ `moving_px = 6.0` (hoặc `5.0`), `calib_min_frames = 3` (thậm chí `1`): vẫn **0 cờ**.
  - Siết xuống `moving_px = 4.0`, `calib_min_frames = 1`: phát sinh **2 cờ giả đơn frame** (`cam03` f1 `+4.5 px`, `cam05` f1 `+4.3 px`).
  - Siết xuống `moving_px = 3.0`, `calib_min_frames = 2`: phát sinh **1 cờ giả 2 frame** (`cam03` f1–2 `+4.1 px`); với `calib_min_frames = 3` vẫn **0 cờ**.
- **Quyết định điều chỉnh:** không siết `moving_px` xuống dưới `5.0 px` hay giảm `calib_min_frames` xuống dưới `3` vì sẽ tạo cờ giả do nhiễu nền; giữ nguyên `moving_px = 6.0`, `calib_min_frames = 3` (cách biệt rõ giữa nhiễu nền `≤ 4.5 px` và lỗi đồng bộ `9.7 px`). P2 đã spot-check 2 lượt trên CVAT (`audit_log.csv` dòng 2–3), khung chiếu ôm khít thân xe.

## Phân biệt đồng bộ thời gian và calibration (số liệu px xe đỗ vs xe chạy)

| Sequence · Camera | Khoảng frame | Trung vị xe đỗ (px) | Trung vị xe chạy (px) | Chữ ký số liệu (so với 0,5° ≈ 9 px) |
| --- | --- | ---: | ---: | --- |
| `sequence_01 · cam03` | f0–7 (trước) | 1.37 (n=32) | 2.89 (n=32) | Khớp bình thường |
| `sequence_01 · cam03` | f8–19 (lỗi) | **18.71** (n=48) | **20.53** (n=37) | Cả xe đỗ và xe chạy cùng nhảy bậc ~19–20 px (`1.10°`) → chữ ký **calibration (`SNS`)** |
| `sequence_03 · cam05` | f0–9 (lỗi) | **1.93** (n=50) | **12.48** (n=35) | Xe đỗ khớp, xe chạy lệch mạnh (`moving - static` trung vị `9.7 px`, max `13.8 px`) → chữ ký **đồng bộ (`SNS`/`PRC`)** |
| `sequence_03 · cam05` | f10–19 (sau) | 2.13 (n=50) | 4.98 (n=26) | Giảm về mức nền |
| `sequence_02 · cam01/03/05` | f0–19 (sạch) | 1.70 / 1.60 / 2.07 | 2.31 / 3.06 / 2.50 | Cả hai nhóm đều khớp, không lệch |

*(Toàn chuỗi f0–19: `sequence_01 cam03` xe đỗ `15.84 px` vs xe chạy `13.28 px`; `sequence_03 cam05` xe đỗ `2.08 px` vs xe chạy `9.59 px`.)*

Nhánh A: không thực hiện CUSUM hoặc ước lượng recall có mẫu số.

Trạng thái: các cờ của `sequence_01` và `sequence_03` chưa có bằng chứng mở ảnh CVAT được giữ trung thực là `chưa kiểm`, không tự suy đoán đúng/sai.
