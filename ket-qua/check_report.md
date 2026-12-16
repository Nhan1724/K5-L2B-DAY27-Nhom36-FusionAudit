# Bảng đúng/sai của bộ kiểm tra — Day 27

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | sequence_01 | 1 | 0 | 0 | 0 | chưa kiểm | Cần mở `cam03`, frame 8–19 trên CVAT |
| moving_only | sequence_03 | 1 | 0 | 0 | 0 | chưa kiểm | Cần xác nhận `cam05`, frame 0–9; chênh lệch trung vị 9.7 px |
| size_plausible | sequence_04 | 1 | 2 | 2 | 0 | 2/2 | Track 5 đã được P4 xác nhận trên CVAT |
| size_drift | sequence_01 | 1 | 0 | 0 | 0 | chưa kiểm | Cần kiểm track 3, frame 10–19 |
| implied_speed | sequence_03 | 2 | 0 | 0 | 0 | chưa kiểm | Cần kiểm track 4 và 6, frame 11–12 |
| no_support | sequence_04 | 1 | 2 | 2 | 0 | 2/2 | Track 90 đã được P4 xác nhận là box ma |

Sequence sạch: `sequence_02` không có cờ; `flags_02.csv` hiện chỉ có dòng tiêu đề. Không điều chỉnh ngưỡng chỉ vì sequence sạch.

Phân biệt đồng bộ và calibration: xe đỗ và xe chạy cùng lệch ổn định gợi ý calibration; xe đỗ khớp nhưng xe chạy lệch tăng theo vận tốc gợi ý đồng bộ thời gian. Với `sequence_03 cam05`, nhóm ghi nhận moving-static khoảng 9.7 px trong frame 0–9, cần xác nhận trực quan trên CVAT.

Nhánh A: không thực hiện CUSUM hoặc ước lượng recall vì nhóm không chọn nhánh C.

Trạng thái: các cờ chưa có bằng chứng CVAT trong workspace được giữ `chưa kiểm`, không tự suy đoán đúng/sai.
