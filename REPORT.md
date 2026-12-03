# Báo cáo Day 19 · Active learning

## 1. Dữ liệu

- **Weight khởi tạo:** `yolo26n.pt` (COCO). Cả ba vòng train dùng 50 epoch, ảnh đầu vào 640, `freeze=23` và `val=False`.
- **Bộ test:** 30 ảnh đã chốt, gồm 85 box `car`, 14 `truck` và 10 `pedestrian`.
- **Chọn 20 ảnh round0:** Giữ gợi ý từ `al.py init --seed 42` để trải ảnh qua cả bảy đoạn ghi của pool. Sáu đoạn có 3 ảnh mỗi đoạn, đoạn R10 có 2 ảnh. Ảnh từ cùng đoạn cách nhau ít nhất 3 giây.
- **Quy ước bổ sung:** N/A. Các trường hợp pickup thùng thấp và rơ-moóc khung lưới đã có quy tắc trong guideline.

## 2. Kết quả từng phase

Bảng từ `results/summary.md`. AP50 dùng ngưỡng IoU 0,50. Precision, Recall và F1 dùng ngưỡng confidence 0,25.

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.581 | 0.776 | 0.697 | 0.734 | 0.823 | 0.227 | 0.692 |
| round0 | 20 | 0.564 | 0.817 | 0.697 | 0.752 | 0.863 | 0.271 | 0.559 |
| round1 | 35 | 0.687 | 0.822 | 0.761 | 0.790 | 0.893 | 0.469 | 0.699 |
| round2 | 50 | 0.617 | 0.798 | 0.761 | 0.779 | 0.884 | 0.318 | 0.649 |

## 3. Từng vòng active learning

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu |
|---|---:|---|---|
| round1 | 15/15 | 57 / 7 / 1 / 14 / 10 | `d19_129.jpg`, điểm 0,9783 với 10 box từ ngưỡng 0,05 trong `results/round0/scores.csv`. Điểm gần 1 cho thấy ba box đóng góp chính có confidence gần 0,50. |
| round2 | 15/15 | 37 / 3 / 0 / 6 / 2 | `d19_012.jpg`, điểm 0,7740 với 7 box từ ngưỡng 0,05 trong `results/round1/scores.csv`. Theo công thức chọn ảnh, điểm này phản ánh độ bất định trung bình của ba box có điểm cao nhất. |

Round0 đã duyệt 20/20 ảnh. Mẫu số ở round1 và round2 lấy từ danh sách model chọn. Số box lấy từ `labels/round1.edits.json` và `labels/round2.edits.json`.

## 4. Phân tích

- **So với baseline COCO:** Round0 giảm mAP50 từ 0,581 xuống 0,564, trong đó AP50 `pedestrian` giảm từ 0,692 xuống 0,559. Round1 đạt 0,687 và cao hơn baseline ở cả ba lớp. Round2 đạt 0,617, vẫn cao hơn baseline nhưng thấp hơn round1. Cùng Recall tổng 0,761 ở hai vòng cuối, Precision giảm từ 0,822 xuống 0,798.
- **Thay đổi theo lớp:** Từ baseline đến round2, `truck` tăng khoảng 0,092, mức tăng lớn nhất, song vẫn có AP50 thấp nhất (0,318). `car` tăng khoảng 0,061 và `pedestrian` giảm khoảng 0,043. So với round1, cả ba lớp giảm ở round2 và `truck` giảm nhiều nhất, khoảng 0,151. Round2 bổ sung 41 box `car`, 1 `truck` và 4 `pedestrian`. Phân bố này và số box test nhỏ của hai lớp hiếm là những yếu tố có thể ảnh hưởng đến kết quả. Các lượt chạy chưa đủ để xác định nguyên nhân.
- **Một FN ở round2:** Trong `d19_096.jpg`, có box test `truck` kích thước 19 × 16 px. CSV không có dự đoán `truck` khớp ở ngưỡng confidence 0,25 và IoU 0,50. Giả thuyết là vật sát ngưỡng kích thước tối thiểu nên có ít chi tiết phân biệt.
- **Một FP ở round2:** Trong `d19_024.jpg`, dự đoán `truck` có confidence 0,8665, IoU khoảng 0,92 với box test `car` và không giao với box test `truck`. Giả thuyết là đặc trưng hình dáng khiến model nhầm hai lớp. `metrics.json` ghi tổng cộng 10 FN và 3 FP cho lớp `truck`. CSV chỉ chứa dự đoán từ confidence 0,25, còn AP50 cũng dùng dự đoán dưới ngưỡng đó.
- **Khác biệt khi chọn ảnh:** Round0 trải đều theo đoạn ghi bằng seed cố định. Các vòng sau ưu tiên độ bất định của model trên pool, đồng thời lọc ảnh quá gần theo thời gian hoặc quá giống ảnh đã chọn. Chênh lệch giữa các vòng phản ánh kết quả trên bộ test này. Bài lab chưa có một nhánh lấy mẫu ngẫu nhiên cùng ngân sách qua nhiều seed để đo riêng hiệu quả của cách chọn ảnh.

## 5. Giới hạn

- Bộ test chỉ có 30 ảnh từ ba đoạn R04, R05 và R06. Các ảnh cùng đoạn có thể chia sẻ góc nhìn và bối cảnh. Với 14 box `truck` và 10 box `pedestrian`, một vài lỗi đủ làm thay đổi đáng kể kết quả theo lớp. Số liệu mô tả bộ test đã chốt và còn thiếu bằng chứng về khả năng khái quát sang đoạn ghi khác.
- Dừng sau round2 vì đã hoàn thành ba vòng train theo yêu cầu. `models/final.pt` là checkpoint round2, vòng cuối đã train và unpack. Nếu có thêm hai giờ, có thể rà tính nhất quán của nhãn train và chạy một đối chứng riêng cùng ngân sách ảnh để kiểm tra ảnh hưởng của cách chọn mẫu, đồng thời giữ nguyên bộ test đã chốt.
