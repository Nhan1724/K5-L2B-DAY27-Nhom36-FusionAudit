# Bảng đúng/sai của bộ kiểm tra — Day 27

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | sequence_01 | 1 | 1 | 1 | 0 | 1/1 | `cam03`, frame 8–19 (`1.10 deg`, mã `SNS`); P1 đã xác nhận trên CVAT qua 3 lượt (`audit_log.csv` dòng 13–15), cả xe đỗ lẫn xe chạy nhảy bậc ~19–20 px từ f8 |
| moving_only | sequence_03 | 1 | 1 | 1 | 0 | 1/1 | `cam05`, frame 0–9 (`moving-static 9.7 px`, mã `SNS`/`PRC`); P3 đã xác nhận qua 4 lượt CVAT (`audit_log.csv` dòng 6–9), kiểm mở rộng tại frame 12 thấy lỗi kéo dài toàn chuỗi `0–19` |
| size_plausible | sequence_04 | 1 | 1 | 1 | 0 | 1/1 | `track 5`, frame 0–19 (`l=9.50 m`); P4 đã xác nhận trên CVAT (`audit_log.csv` dòng 4) |
| size_drift | sequence_01 | 1 | 1 | 1 | 0 | 1/1 | `track 3`, frame 10–19 (`25% vs first frames`, `size_cv=0.1111`, mã `LBL`); P1 đã xác nhận trên CVAT (`audit_log.csv` dòng 16) |
| yaw_flip | sequence_03 | 1 | 1 | 1 | 0 | 1/1 | `track 2`, frame 6–9 (nhảy hướng `180°`, mã `LBL`); P3 đã xác nhận trên CVAT (`audit_log.csv` dòng 10) |
| implied_speed | sequence_03 | 2 | 2 | 2 | 0 | 2/2 | `track 4` và `track 6`, frame 11–12 (`84 m/s`, ID swap kéo dài frame 12–19, mã `LBL`); P3 đã xác nhận trên CVAT (`audit_log.csv` dòng 11–12) |
| no_support | sequence_04 | 1 | 1 | 1 | 0 | 1/1 | `track 90`, frame 4–11 (`< 10 pts`, `pts_above=0`); P4 đã xác nhận box ma (`audit_log.csv` dòng 5) |
| **Tổng (sequence_01–04)** | **sequence_01–04** | **8** | **8** | **8** | **0** | **8/8** | `sequence_01`: `2/2` (P1), `sequence_02`: `0` cờ sạch (P2 spot-check 2 lượt), `sequence_03`: `4/4` (P3), `sequence_04`: `2/2` (P4) |

*Lưu ý tổng hợp theo sequence đã kiểm:*
- *`sequence_01` (P1): 2 cờ báo (`1 calib_step`, `1 size_drift`), P1 đã xem `2/2` qua 4 lượt trong `audit_log.csv` (dòng 13–16) và đúng `2/2` (`1/1` cho mỗi luật).*
- *`sequence_03` (P3): 4 cờ báo (`1 moving_only`, `1 yaw_flip`, `2 implied_speed`), P3 đã xem `4/4` qua 7 lượt trong `audit_log.csv` (dòng 6–12) và đúng `4/4` (`1/1` cho `moving_only` và `yaw_flip`, `2/2` cho `implied_speed`).*
- *`sequence_04` (P4): 2 cờ báo (`1 size_plausible`, `1 no_support`), P4 đã xem `2/2` (dòng 4–5) và đúng `2/2` (`1/1` cho mỗi luật).*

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
| `sequence_03 · cam05` | f10–19 (sau) | 2.13 (n=50) | 4.98 (n=26) | Trung vị nhóm giảm về `< 6 px` do `track 10` rời khung ảnh từ f5 và `track 7, 9` ra xa `30–45 m`, nhưng kiểm riêng `track 8` ở gần (`x=13.09 m`, f12) vẫn lệch `> 80 px` → lỗi đồng bộ kéo dài hết `f0–19` |
| `sequence_02 · cam01/03/05` | f0–19 (sạch) | 1.70 / 1.60 / 2.07 | 2.31 / 3.06 / 2.50 | Cả hai nhóm đều khớp, không lệch |

*(Toàn chuỗi f0–19: `sequence_01 cam03` xe đỗ `15.84 px` vs xe chạy `13.28 px`; `sequence_03 cam05` xe đỗ `2.08 px` vs xe chạy `9.59 px`. Đối chiếu trực quan trên `sequence_03 cam05`: ở f0, xe đỗ `track 3` lệch `1.5 px` và `track 1` lệch `3.5 px`, trong khi xe chạy `track 7` hướng `+x` lệch `18.4 px` trên `cam05` nhưng khớp `1.8 px` trên `cam01`; ở f4, xe chạy ngược chiều `track 8` hướng `-x` lệch `20.1 px` theo chiều ngược lại trong khi xe đỗ `track 5` khớp `1.6 px`.)*

## Quỹ lượt mở ảnh CVAT (`ket-qua/audit_log.csv`)

- **Đã sử dụng: `15 / 30` lượt** (`<= 30` tổng, `<= 10` lượt/sequence, `<= 3` lượt/track, đủ `track_id`, `reason`, `finding`):
  - `sequence_02` (`P2`, dòng 2–3): **2 lượt** (`track 8`: 1, `track 7`: 1).
  - `sequence_04` (`P4`, dòng 4–5): **2 lượt** (`track 5`: 1, `track 90`: 1).
  - `sequence_03` (`P3`, dòng 6–12): **7 lượt** (`track 7`: 2, `track 8`: 2, `track 2`: 1, `track 4`: 1, `track 6`: 1).
  - `sequence_01` (`P1`, dòng 13–16): **4 lượt** (`track 2`: 2, `track 10`: 1, `track 3`: 1).
- **Còn lại: `15 / 30` lượt** dành cho hold-out `sequence_05` (`flags_holdout.csv`: 3 cờ chưa kiểm).

Nhánh A: không thực hiện CUSUM hoặc ước lượng recall có mẫu số.

Trạng thái: cả 4 sequence thực hành `sequence_01–04` (`8/8` cờ) đã có lượt đối chiếu CVAT trong `audit_log.csv`; `sequence_05` hold-out (`flags_holdout.csv`) chưa có bằng chứng mở ảnh CVAT được giữ trung thực là `chưa kiểm`, chờ kiểm tra CVAT bổ sung.
