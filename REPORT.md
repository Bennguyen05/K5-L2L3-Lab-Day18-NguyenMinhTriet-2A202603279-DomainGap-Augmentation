Mã số: 2A202603279
Link fork GitHub: https://github.com/Bennguyen05/K5-L2L3-Lab-Day18-NguyenMinhTriet-2A202603279-DomainGap-Augmentation.git 
Nơi train và thiết bị (CPU/GPU): Kaggle, loại GPU T4x2

## 1. Dữ liệu và rà nhãn
test_real: giữ 91, chỉnh 9, thêm 0, xóa 43. real_train: giữ 124, chỉnh 4, thêm 4, xóa 49.
Box bị xóa nhiều nhất thuộc lớp car (33 ở test, 43 ở train; person lần lượt là 10 và 5). Lý do chủ yếu là xe ở xa có box quá nhỏ và box gán trùng hoặc gán thừa ở những chỗ nhiều xe đứng sát nhau.
Ở r019 (10 box còn 5), một box thừa nằm sát mép dưới ảnh, bao phần xe gắn camera, và bốn box xe ở xa có một cạnh chỉ khoảng 9–11 pixel. Ở r059 (8 box còn 6), hai box bị xóa có cỡ 19×9 và 16×11 pixel.
Ca khó r029: dãy xe cạnh biển Google ở góc phải chỉ lộ nóc, nhãn gán sẵn có 3 box. Tôi quyết định xóa cả 3 vì cho rằng hình mờ, không đủ thông tin để xác định đó là class car.

## 2. Baseline và domain gap
Domain gap (điểm AP50): 55.0

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 56.8 | 74.6 | 39.0 | 94.2 |
| synth_only | 40.5 | 50.8 | 30.3 | 95.5 |

synth_only đạt 95.5 trên ảnh mô phỏng nhưng chỉ 40.5 trên ảnh thật. Trên ảnh thật, precision là 81.0 còn recall chỉ 34.0, nghĩa là model đoán ra ít vật, lỗi chính là bỏ sót.

Trong synth_only_misses.jpg, ảnh r028 bị sót cả chiếc xe trắng rất lớn ở bên phải, các xe đỗ che nhau phía sau và người đứng trong vùng tối. Ở r020, nhiều xe nhỏ ở xa hai bên đường cũng bị sót. Các ảnh mô phỏng trong synth_only_batch.jpg thường có đường vắng, một người đứng rõ ở gần và rất ít xe che nhau; ảnh thật có dãy xe đỗ dày, che khuất và ở xa. Khác biệt này có thể là một nguyên nhân gây bỏ sót, nhưng tôi chưa làm thí nghiệm riêng để kiểm chứng.

## 3. Quá trình thử nghiệm
Không lọc ảnh synthetic (không dùng exclude).
Cả bốn lượt dùng 30 ảnh thật đã rà, 400 iterations, imgsz 480, freeze 10, seed 0. Không lọc ảnh mô phỏng.

thu1 (200 synth). Giả thuyết: thêm ảnh mô phỏng sẽ tăng AP50 trên ảnh thật. Kết quả 65.0, cao hơn real_only 8.2 điểm; car từ 74.6 lên 81.7, person từ 39.0 lên 48.2. Tuy vậy recall của person giảm từ 31.8 xuống 27.3. Tiếp theo: thử đổi số lượng synth.

thu2 (100 synth). Giả thuyết: số lượng synth ảnh hưởng đến AP50. Kết quả 63.2, thấp hơn thu1 1.8 điểm, chủ yếu ở car (78.4 so với 81.7). Quyết định giữ 200 ảnh.

thu3 (thu1 + fliplr 0.5, augmentation đơn giản). Giả thuyết: lật ngang tăng đa dạng hướng nhìn. Kết quả 64.0, thấp hơn thu1 1.0 điểm, nên chưa thấy lợi ích. Trong thu3_batch.jpg, ảnh bị lật (chữ CARLA bị ngược) vẫn có box ôm đúng vật. Tiếp theo: thử thêm ghép ảnh.

thu4 (thu3 + mosaic 1.0, augmentation nâng cao). Giả thuyết: ghép ảnh giúp phát hiện vật nhỏ. Kết quả 61.4, thấp hơn thu3 2.6 điểm, car giảm còn 75.7. Trong thu4_batch.jpg, phần lớn box vẫn đúng, nhưng ở rìa mảnh ghép có những box person bị cắt chỉ còn một mẩu rất nhỏ, khó nhận ra vật. Đây có thể là nhiễu khi train, nhưng tôi chưa kiểm chứng. Quyết định không dùng mosaic.

## 4. Kết quả và kết luận
| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 56.8 | 74.6 | 39.0 | 64.0 | 69.6 | 94.2 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 40.5 | 50.8 | 30.3 | 34.0 | 81.0 | 95.5 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 65.0 | 81.7 | 48.2 | 66.0 | 75.0 | 99.8 |
| thu3 | 30+200+0 | 400 | 480 | 10 | 64.0 | 80.1 | 48.0 | 66.0 | 75.0 | 99.6 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 63.2 | 78.4 | 48.0 | 61.0 | 76.2 | 99.8 |
| thu4 | 30+200+0 | 400 | 480 | 10 | 61.4 | 75.7 | 47.1 | 61.0 | 75.3 | 97.7 |

Cấu hình đã chọn: thu1 (AP50 thật 65.0, +8.2 so với real_only).
Giới hạn: sáu lượt được so và chọn trên cùng 24 ảnh test_real, nên con số của thu1 có thể lạc quan hơn so với ảnh mới. Tập này chỉ có 22 box person, mỗi lượt chỉ chạy một seed, và các lượt trộn chỉ chênh nhau 1–4 điểm, nên chưa đủ để kết luận cấu hình nào thật sự tốt hơn. Nhãn do một người rà và còn trường hợp chưa chắc như r029. Cần thêm seed và một tập ảnh thật riêng để xác nhận.