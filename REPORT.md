# Báo cáo Day 19 · Active learning

## 1. Dữ liệu

- **Weight khởi tạo** `yolo26n.pt` (COCO) cho cả ba vòng. Mỗi vòng train 50 epoch với kích thước ảnh 640 và `freeze=23`.
- **Số ảnh test và số box theo từng lớp** 30 ảnh, gồm 85 box `car`, 10 box `truck` và 10 box `pedestrian`. Bộ test được chốt ở commit `14018ac` trước khi đo baseline và train.
- **Cách tôi chọn 20 ảnh vòng 0 và lý do** Dùng `tools/al.py init --seed 42` để lấy 20 ảnh trải đều qua các đoạn ghi. Cách này tạo tập train ban đầu có nhiều tình huống và giảm việc chọn các khung hình liền nhau trong cùng đoạn.
- **Quy ước tôi tự thêm khi gán nhãn** N/A vì không có quy ước bổ sung được ghi lại. Áp dụng hướng dẫn chung, gồm ngưỡng chiều cao 16 px và quy tắc bỏ qua rơ-moóc.

## 2. Kết quả từng phase

**AP50** đo chất lượng phát hiện của từng lớp ở ngưỡng [IoU](docs/GUIDELINE.md#2-cách-vẽ-box) 0,50. **mAP50** là trung bình AP50 của các lớp có nhãn trong bộ test.

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.627 | 0.796 | 0.743 | 0.768 | 0.838 | 0.387 | 0.656 |
| round0 | 20 | 0.654 | 0.806 | 0.790 | 0.798 | 0.868 | 0.418 | 0.677 |
| round1 | 35 | 0.712 | 0.798 | 0.829 | 0.813 | 0.867 | 0.504 | 0.766 |
| round2 | 50 | 0.681 | 0.802 | 0.810 | 0.806 | 0.844 | 0.418 | 0.782 |

## 3. Từng vòng active learning

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round1 | 15/15 | 70 / 2 / 1 / 2 / 2 | `d19_097.jpg` (0.9329). Pre-label có 6 box `car`. Điểm ảnh cao cho thấy các box bất định nhất có độ tin cậy gần 0,5. Một khả năng là các xe có độ rõ khác nhau trong cùng khung hình. |
| round2 | 15/15 | 41 / 1 / 1 / 6 / 0 | `d19_153.jpg` (0.8581). Model ghi nhận 11 box ở ngưỡng 0,05, còn pre-label có 6 box `car` và 1 box `pedestrian`. Nhiều dự đoán trong cùng ảnh có thể khiến một số vật khó được xác định chắc chắn. |

Điểm bất định lấy từ `results/round0/scores.csv` và `results/round1/scores.csv` tương ứng. Các nguyên nhân trên là giả thuyết từ số liệu, vì CSV chỉ lưu điểm theo ảnh.

## 4. Phân tích

- **So sánh với baseline COCO.** mAP50 tăng từ 0.627 lên 0.654 ở vòng 0, đạt 0.712 ở vòng 1 rồi giảm còn 0.681 ở vòng 2. So với baseline, AP50 vòng 2 tăng từ 0.838 lên 0.844 cho `car`, từ 0.387 lên 0.418 cho `truck` và từ 0.656 lên 0.782 cho `pedestrian`.
- **Khác biệt giữa các lớp.** `pedestrian` cải thiện nhiều nhất so với baseline (+0.126). `truck` có AP50 thấp nhất ở vòng 2 (0.418) và giảm từ 0.504 ở vòng 1. Bộ test chỉ có 10 box `truck`, nên vài lỗi có thể ảnh hưởng rõ đến điểm. Ở vòng 2, lớp này có 5 dự đoán đúng, 6 dự đoán sai và 5 vật bị bỏ sót tại ngưỡng ghi dự đoán.
- **Bỏ sót ở `d19_042.jpg`.** Nhãn test có một `truck` với box cao 21 px, nhưng CSV vòng 2 không có dự đoán `truck` từ ngưỡng 0,25 trên ảnh này. Kích thước nhỏ có thể làm giảm độ tin cậy của dự đoán.
- **Nhận nhầm ở `d19_037.jpg`.** CSV vòng 2 có một dự đoán `truck` với độ tin cậy 0.7205, trong khi nhãn test của ảnh không có `truck`. Box dự đoán rộng khoảng 232 px. Một khả năng là model gộp nhiều phần trong vùng ảnh vào cùng một box.
- **Cách chọn ảnh.** Vòng 0 lấy mẫu trải đều theo đoạn ghi. Hai vòng sau ưu tiên các ảnh model dự đoán kém chắc chắn. Rà ảnh vẫn cần thiết vì vòng 1 phải thêm 2 box và vòng 2 phải thêm 6 box so với pre-label.

Các ví dụ đối chiếu `labels/test.xml` với `results/round2/test_predictions.csv`. CSV chỉ ghi dự đoán từ ngưỡng 0,25. AP50 còn tính các dự đoán dưới ngưỡng này.

## 5. Giới hạn

- Bộ test có 30 ảnh từ ba đoạn ghi, nên kết quả phản ánh các cảnh trong những đoạn đó. Không thể suy rộng điểm số sang các tuyến đường, góc quay hoặc điều kiện ánh sáng khác. Chênh lệch số box giữa `car` (85) và hai lớp còn lại (mỗi lớp 10) cũng làm kết quả theo lớp có độ ổn định khác nhau.
- Dừng ở vòng 2 vì đã hoàn thành hai vòng active learning theo yêu cầu. Model nộp là model vòng 2. Nếu có thêm hai giờ, tôi sẽ rà nhãn trên danh sách vòng 3 do model sinh, train với cùng cấu hình và đối chiếu lỗi `truck` qua các vòng trên bộ test đã chốt.
