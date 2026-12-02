# Báo cáo Day 18

Mã số: 2A202603033
Link fork GitHub: https://github.com/Bui1234/K5-L2-DAY18-BuiAnhDung-2A202603033-DomainGapAugmentation
Nơi train và thiết bị (CPU/GPU): Google Colab, GPU NVIDIA Tesla T4 (CUDA:0), YOLO26n.

## 1. Dữ liệu và rà nhãn

Tập test_real gồm 24 ảnh thật, tập real_train gồm 30 ảnh thật. Hai lớp sử dụng là car và person. Kết quả lệnh `labels` sau khi rà nhãn và chuẩn hóa tên lớp:

| Tập dữ liệu | Số ảnh | Car | Person | Giữ nguyên | Chỉnh | Thêm | Xóa |
|---|---:|---:|---:|---:|---:|---:|---:|
| test_real | 24 | 112 | 37 | 132 | 6 | 11 | 5 |
| real_train | 30 | 142 | 16 | 143 | 2 | 13 | 32 |

Tổng số box dùng cho đánh giá là 149 và số box ảnh thật dùng cho train là 158. Các box có nhãn `Person` được chuẩn hóa về `person`. Hai ví dụ box nhỏ còn trong XML là r011.jpg (7×20 = 140 px²) và r051.jpg (7×17 = 119 px²); chúng nhỏ hơn ngưỡng diện tích 144 px² của lab.

## 2. Baseline và domain gap

Domain gap (điểm AP50): 65.0

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 56.0 | 57.9 | 54.1 | 89.1 |
| synth_only | 30.5 | 35.4 | 25.6 | 95.5 |

Số liệu từ synth_only: AP50 trên ảnh mô phỏng là 95.5, trên ảnh thật là 30.5; chênh lệch 65.0 điểm. Ở ngưỡng tin cậy của lab, synth_only tìm đúng 34/149 vật thể trên ảnh thật, recall 22.8% và precision 81.0%. AP50 của person chỉ đạt 25.6.



## 3. Quá trình thử nghiệm

Các lượt dùng cùng bộ nhãn (mã 8f633c480e1e), seed 0, iterations mục tiêu 400, imgsz 480 và freeze 10. Các cấu hình chọn synthetic theo số lượng với seed mặc định, không áp dụng lọc night/rain/fog, số vật thể tối thiểu hoặc danh sách loại ảnh (không có synth_exclude.txt).

| Lượt | Thay đổi | Giả thuyết trong cấu hình | AP50 thật | So với lượt đối chiếu |
|---|---|---|---:|---:|
| thu1 | 30 thật + 200 synth | Bổ sung synthetic để cải thiện AP50 thật | 63.0 | +7.0 so với real_only |
| thu2 | 30 thật + 100 synth | Tăng tỷ trọng ảnh thật bằng giảm synthetic | 62.8 | -0.2 so với thu1 |
| thu3 | Giữ dữ liệu thu2; fliplr=0.5 | Lật ngang để cải thiện phát hiện vật thể | 63.0 | +0.2 so với thu2 |
| thu4 | Giữ thu3; tạo 100 ảnh FDA từ synth | Điều chỉnh phong cách synthetic gần ảnh thật | 58.4 | -4.6 so với thu3 |

Các số liệu bổ sung: thu2 có precision 82.8% thay vì 75.5% ở thu1. Thu3 có AP50 person 58.6 thay vì 57.8 ở thu2. Thu4 tạo 100 bản sao synthetic bằng FDA, tổng 230 ảnh; AP50 synth là 100.0 nhưng AP50 thật thấp hơn thu3.


## 4. Kết quả và kết luận

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 56.0 | 57.9 | 54.1 | 53.0 | 76.0 | 89.1 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 30.5 | 35.4 | 25.6 | 22.8 | 81.0 | 95.5 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 63.0 | 66.3 | 59.8 | 53.7 | 75.5 | 99.8 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 62.8 | 67.8 | 57.8 | 51.7 | 82.8 | 99.8 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 63.0 | 67.4 | 58.6 | 52.3 | 79.6 | 99.8 |
| thu4 | 30+100+100 | 400 | 480 | 10 | 58.4 | 63.7 | 53.0 | 52.3 | 82.1 | 100.0 |

Cấu hình đề xuất chọn: thu3 (`experiments/thu3.json`). AP50 thật = 63.0, tăng 7.0 điểm so với real_only (56.0). Thu1 cũng đạt 63.0 theo bảng của lab; thu3 dùng 100 thay vì 200 ảnh synthetic, precision 79.6% so với 75.5%, FP 20 thay vì 26, nhưng recall 52.3% thấp hơn 53.7% của thu1. Cả hai đều chưa được đánh giá trên tập chấm riêng của Coach trong các kết quả này.

