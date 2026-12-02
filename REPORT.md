# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: 03048
Link fork GitHub: https://github.com/lamtrunghieu031002/K5-L2L3-Lab-Day18-LAMTRUNGHIEU-03048-DomainGap-Augmentation
Nơi train và thiết bị (CPU/GPU): Máy cá nhân, CPU Intel Core i5-12450H

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

Lệnh `labels` cho kết quả: tập `test_real` có 111 car và 32 person, tập `real_train` có 166 car và 11 person. So với nhãn YOLO26x gán sẵn, tôi giữ nguyên toàn bộ 320 box (143 test, 177 train), chỉnh 0, thêm 0, xóa 0. Tôi quyết định không sửa nhãn, nên mọi lượt train và đánh giá đều dùng nhãn tự động của YOLO26x.

Khi xem ảnh bỏ sót sau khi train, tôi thấy nhãn gán sẵn có lỗi. Ở ảnh `r019` có một box `car` rộng khoảng 182 pixel nằm sát mép dưới ảnh, nhiều khả năng là nắp capo của chính xe quay (ảnh thật nào cũng thấy capo ở đáy khung hình, ví dụ `r046`, `r059`). Theo quy tắc, box này phải xóa. Vì giữ lại, mọi model đều bị tính là bỏ sót nó, kéo AP50 car của tất cả các lượt xuống như nhau. Trường hợp khó quyết định là `r028`: có nhiều xe đỗ dọc lề đường, chồng lên nhau và nhỏ cỡ 11–17 pixel, sát ngưỡng loại khoảng 12×12 pixel, nên khó nói box nào nên giữ, box nào nên bỏ. Tập train cũng lệch lớp: chỉ có 11 person so với 166 car.

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 62.3

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 52.2 | 61.6 | 42.7 | 72.9 |
| synth_only | 37.3 | 45.7 | 28.9 | 99.6 |

Model `synth_only` đạt 99.6 AP50 trên ảnh mô phỏng nhưng chỉ đạt 37.3 trên ảnh thật, nên gap là 99.6 − 37.3 = 62.3 điểm. Recall trên ảnh thật chỉ 28.7%, trong khi precision là 91.1%: model ít báo nhầm nhưng bỏ sót rất nhiều. Theo `results/synth_only_misses.jpg`, ảnh bị sót nhiều nhất là `r028`: 15/17 vật bị sót, chủ yếu là xe đỗ ven đường bị che một phần và có bề rộng dưới 40 pixel. Ảnh `r020` sót 10/13 xe nhỏ ở xa. Ảnh `r011` sót 4 người đi bộ.

Khác biệt chính giữa hai nguồn ảnh là bố cục cảnh. Ảnh mô phỏng CARLA thường có một vật lớn rõ ràng ở giữa khung hình, như một người đi bộ đứng trước chiếc xe buýt CARLA (xem `results/thu3_batch.jpg`, ảnh `train-s-03-0009`). Ảnh thật là phố đông, có nhiều xe nhỏ đỗ san sát và bị cây che, có nắp capo ở đáy khung hình và ánh sáng tương phản mạnh. Model chỉ học từ ảnh mô phỏng nên không quen với vật nhỏ và bị che.

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

Tôi không lọc ảnh mô phỏng theo điều kiện thời tiết hay ngày/đêm, và không dùng `synth_exclude.txt`. Lab lấy ngẫu nhiên các ảnh mô phỏng theo seed 0 trong 448 ảnh. Mỗi lượt chỉ đổi một yếu tố so với lượt trước.

`thu1`. Giả thuyết: thêm ảnh mô phỏng giúp model học thêm hình dạng xe và người. Thay đổi: 30 ảnh thật cộng 200 ảnh mô phỏng. Kết quả: AP50 thật đạt 54.5 (+2.3 so với `real_only`). Car tăng từ 61.6 lên 66.4, còn person gần như không đổi (42.6). Quyết định: giảm lượng synthetic để ảnh thật chiếm tỷ lệ lớn hơn.

`thu2`. Giả thuyết: 200 ảnh mô phỏng lấn át 30 ảnh thật, nên dùng ít hơn sẽ tốt hơn. Thay đổi: 30 ảnh thật cộng 100 ảnh mô phỏng. Kết quả: AP50 thật đạt 56.4 (car 68.4, person 44.3), tốt hơn `thu1`. Quyết định: giữ mức 100 ảnh và thử augmentation đơn giản.

`thu3`. Giả thuyết: lật ngang tạo thêm biến thể hợp lý, vì cảnh đường phố lật trái phải vẫn thực tế. Thay đổi: `thu2` cộng `fliplr: 0.5`. Kết quả: AP50 thật đạt 65.8 (car 67.7, person 63.9), cao nhất trong các lượt. Person tăng gần 20 điểm, có lẽ vì tập train chỉ có 11 người và lật ngang làm tăng biến thể của lớp này. Box vẫn khớp vật sau khi lật (`results/thu3_batch.jpg`). Quyết định: giữ `fliplr` và thử augmentation nâng cao để thu hẹp gap màu sắc.

`thu4`. Giả thuyết: đổi phong cách bằng FDA, mượn phổ tần thấp của ảnh thật, làm ảnh mô phỏng giống ảnh thật hơn. Thay đổi: `thu3` cộng một bản sao FDA cho 100 ảnh mô phỏng (`offline.copies: 1`, `style: "fda"`, `apply_to: "synth"`). Kết quả: AP50 thật giảm còn 57.1, person giảm còn 49.2. Theo `results/thu4_augmented.jpg`, FDA giữ nguyên vị trí vật nên box vẫn đúng, nhưng tạo các mảng màu loang và quầng sáng lớn, ví dụ quầng trắng trên mặt đường đêm mưa. Các mảng này không giống ảnh thật, và các bản sao làm tỷ lệ ảnh mô phỏng tăng gấp đôi. Quyết định: không dùng FDA và chọn `thu3`.

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 52.2 | 61.6 | 42.7 | 52.4 | 74.3 | 72.9 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 37.3 | 45.7 | 28.9 | 28.7 | 91.1 | 99.6 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 65.8 | 67.7 | 63.9 | 55.2 | 78.2 | 99.8 |
| thu4 | 30+100+100 | 400 | 480 | 10 | 57.1 | 65.1 | 49.2 | 51.7 | 76.3 | 100.0 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 56.4 | 68.4 | 44.3 | 55.2 | 80.6 | 99.8 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 54.5 | 66.4 | 42.6 | 52.4 | 78.9 | 99.8 |

Cấu hình được chọn là `thu3`: 30 ảnh thật, 100 ảnh mô phỏng và lật ngang `fliplr: 0.5`. Cấu hình này đạt AP50 thật 65.8, cao hơn `real_only` 13.6 điểm. Trộn khoảng 100 ảnh mô phỏng có ích hơn 200 ảnh, và lật ngang là thay đổi có tác động lớn nhất, chủ yếu ở lớp person.

Giới hạn: tôi dùng chính 24 ảnh `test_real` để so và chọn trong 6 lượt, nên con số 65.8 có thiên lệch lạc quan và chưa phải ước lượng độc lập cho ảnh mới. Tập test chỉ có 32 person, nên vài người được tìm thêm hay bỏ sót đã làm AP50 person dao động hàng chục điểm. Mỗi lượt chỉ chạy một seed, vì vậy mức tăng của `thu3` có thể một phần do ngẫu nhiên. Ngoài ra, nhãn chưa được rà, như box capo ở `r019`, nên mọi con số đều bị kéo xuống bởi cùng các lỗi nhãn đó.
