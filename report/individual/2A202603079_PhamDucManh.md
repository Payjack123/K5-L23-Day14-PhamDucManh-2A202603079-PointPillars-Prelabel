# Báo cáo Day 14 — Phạm Đức Mạnh — 2A202603079

- Mã học viên dùng với `--student`: `079` (giữ số 0 đầu).
- `seed_tag` trong `frames_A.txt`: `393590736f`.
- Trạng thái: đã hoàn thành tập A; tập B đã được kiểm tra lại trên CVAT, xuất `ref_B.json` và đối chiếu công sửa với pre-label đã nạp.

## 1. Giả thuyết điều chỉnh tham số (bước 5b)

*Ghi chú về trình tự: nội dung giả thuyết được bổ sung và commit sau lượt chạy sweep, dựa trên hướng điều chỉnh đã trao đổi trước đó.*

Tham số được ưu tiên xem xét là `score_thr`. Hướng thử nghiệm là tăng ngưỡng từ `0.1` lên khoảng `0.3` để loại bớt các hộp có độ tin cậy thấp.

Cơ sở của hướng điều chỉnh này là kết quả rà tập A: cấu hình gốc có 87 hộp cần xóa, 1 vật cần thêm và 4 hộp cần sửa. Nhiều hộp thừa nằm ở cây, cột hoặc nền đường. Điểm tin cậy trung vị của nhóm hộp không khớp nhãn tham chiếu khoảng 0.335, thấp hơn nhóm khớp là 0.832. Vì vậy, tăng `score_thr` được kỳ vọng sẽ giảm số hộp thừa và tổng công sửa.

Rủi ro cần theo dõi là số vật bị sót có thể tăng khi nâng ngưỡng. Theo công thức của bài, thêm một hộp bị sót có trọng số 1.0, cao hơn trọng số 0.3 của việc xóa một hộp thừa. Hướng điều chỉnh chỉ có lợi khi phần công sửa giảm được lớn hơn phần công bổ sung vật bị sót.

Với `min_points`, giả thuyết là tăng ngưỡng số điểm chưa chắc giảm công sửa: cây và hàng rào có thể tạo cụm điểm dày, trong khi người, xe hai bánh hoặc xe ở xa lại ít điểm. Vì vậy, cần thử đồng thời các mức `0`, `5`, `10` và chọn theo tổng chi phí thực tế trên tập A.

## 2. Tập A: quy trình thực tế, sửa nhãn và tune

### Chuẩn bị và sửa nhãn

Bài thực hành được thực hiện trên Windows bằng PowerShell, sử dụng môi trường `.venv` của repo cá nhân. Mô hình PointPillars chạy trên CPU, dùng mã upstream tại commit `620e6b0` và trọng số KITTI đã có. Selftest với Data-VF đã chạy thành công và in `TẤT CẢ OK`.

Dữ liệu được giải nén từ `Data-VF.zip`, gồm 5 sequence, mỗi sequence có 60 frame LiDAR, ảnh của 7 camera và file hiệu chuẩn. Sử dụng mã `079` cùng SEED được cung cấp để sinh `frames_A.txt` và `frames_B.txt`; tập A có 3 frame, tập B có 12 frame. Hai danh sách frame được giữ nguyên theo kết quả script sinh ra.

Quy trình tập A bắt đầu bằng việc chạy pre-label cấu hình gốc và đưa kết quả lên task `D14-079-A` trong CVAT local. Ba frame có tổng cộng 113 hộp dự đoán. Sau đó, rà từng frame, đối chiếu ảnh camera với LiDAR, xóa hộp thừa, bổ sung vật bị sót và chỉnh các hộp lệch hoặc sai lớp. Nhãn được kiểm tra lại và lưu trên CVAT trước khi xuất `ref_A.json`.

File tham chiếu đã xuất có 27 hộp: `s01f34` có 6 hộp, `s02f31` có 11 hộp và `s03f44` có 10 hộp. Khi đối chiếu với cấu hình gốc, script ghép được 26 hộp, tính 87 hộp cần xóa, 1 vật cần thêm và 4 hộp cần sửa. Chi phí là:

`0.3 × 87 + 1.0 × 1 + 0.5 × 4 = 29.1`.

Số “sửa” được tính theo ngưỡng của script, không phải tổng số lần kéo hoặc chỉnh hộp trong CVAT. File `pred_A.json` được giữ nguyên để đối chiếu với nhãn sau sửa.

### Kết quả sweep

Sweep thử 15 cấu hình trên cùng 3 frame tập A, kết hợp `score_thr = 0.1, 0.2, 0.3, 0.4, 0.5` với `min_points = 0, 5, 10`. Mỗi cấu hình được đối chiếu với cùng bộ nhãn `ref_A.json`, rồi tính chi phí `0.3 × xóa + 1.0 × thêm + 0.5 × sửa`. Kết quả đầy đủ được lưu trong `d14_079/sweep.csv`.

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc: `score_thr=0.1`, `min_points=0` | 87 | 1 | 4 | 29.1 |
| `score_thr=0.3`, `min_points=0` | 57 | 1 | 4 | 20.1 |
| `score_thr=0.4`, `min_points=0` | 29 | 5 | 4 | 15.7 |
| `best_config.json`: `score_thr=0.5`, `min_points=0` | 12 | 9 | 3 | 14.1 |

Khi tăng `score_thr` từ `0.1` lên `0.3` và giữ `min_points=0`, số hộp cần xóa giảm từ 87 xuống 57; số vật cần thêm và số hộp cần sửa vẫn là 1 và 4. Chi phí giảm từ 29.1 xuống 20.1, cho thấy hướng tăng ngưỡng tin cậy có hiệu quả trên tập A.

Ở mức `score_thr=0.5`, tổng chi phí còn 14.1, thấp nhất trong lưới đã thử. Cả ba mức `min_points=0,5,10` đều đạt kết quả này. Script lưu cấu hình `score_thr=0.5`, `min_points=0` vào `best_config.json`.

Ảnh hưởng của `min_points` thể hiện rõ hơn tại `score_thr=0.3`: khi tăng từ `0` lên `5` rồi `10`, số vật cần thêm tăng từ 1 lên 2 rồi 3, còn số hộp cần xóa và sửa giữ nguyên. Chi phí tương ứng tăng từ 20.1 lên 21.1 rồi 22.1. Trong trường hợp này, lọc theo số điểm làm tăng số vật bị sót. Với kết quả đang có, `min_points=0` là lựa chọn phù hợp trong nhóm cấu hình cùng đạt chi phí thấp nhất.

### Leave-one-out và độ ổn định

Leave-one-out dùng hai frame để chọn cấu hình, sau đó tính chi phí trên frame còn lại. Kết quả được ghi lại như sau:

```text
s01f34: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 3.2 (tốt nhất có thể 3.2)
s02f31: cấu hình chọn {'score_thr': '0.4', 'min_points': '0'} → 6.4 (tốt nhất có thể 4.6)
s03f44: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 6.3 (tốt nhất có thể 5.8)
```

Ngưỡng được chọn thay đổi giữa `0.4` và `0.5`. Với `s02f31`, cấu hình chọn từ hai frame còn lại có chi phí 6.4, cao hơn mức tốt nhất trên riêng frame này là 4.6. Với `s03f44`, mức chênh là 6.3 so với 5.8. Điều này cho thấy cấu hình phù hợp nhất còn phụ thuộc vào từng cảnh.

`best_config.json` được chọn cho tập B vì đạt tổng chi phí thấp nhất trên toàn bộ 3 frame tập A. Kết quả leave-one-out vẫn cần được xem cùng lựa chọn này, do số frame tune còn ít và chưa đủ để bảo đảm hiệu quả tương tự trên dữ liệu khác.

## 3. So sánh trước và sau khi thay đổi cấu hình (bước 8)

![So sánh cấu hình gốc và cấu hình được chọn trên s01f34](../../d14_079/compare/s01f34.jpg)

Hai cấu hình được so sánh trên cùng tập A và bộ nhãn `ref_A.json`. Trong ảnh, bên trái là cấu hình gốc và bên phải là cấu hình được chọn. Màu xanh lá biểu thị hộp giữ nguyên, vàng là hộp cần sửa, đỏ là hộp thừa và xanh dương là vật trong nhãn tham chiếu bị mô hình bỏ sót.

| Frame | Hộp dự đoán gốc | Hộp tham chiếu | Chi phí gốc | Chi phí cấu hình chọn |
|---|---:|---:|---:|---:|
| s01f34 | 40 | 6 | 11.5 | 3.2 |
| s02f31 | 33 | 11 | 8.1 | 4.6 |
| s03f44 | 40 | 10 | 9.5 | 6.3 |
| Tổng | 113 | 27 | 29.1 | 14.1 |

Tổng chi phí giảm từ 29.1 xuống 14.1, tương đương 51.55% (script làm tròn thành 52%). Cả ba frame đều có chi phí thấp hơn sau khi thay đổi cấu hình, dù mức cải thiện khác nhau giữa các cảnh.

Kết quả ở mức `score_thr=0.3`, `min_points=0` phù hợp với giả thuyết ở mục 1: số hộp cần xóa giảm 30, còn số vật cần thêm và số hộp cần sửa giữ nguyên. Vì vậy, chi phí giảm 9.0, tương đương 30.93% so với cấu hình gốc.

Cấu hình được chọn ở mức `score_thr=0.5`, `min_points=0` tiếp tục giảm số hộp cần xóa từ 87 xuống 12 và số hộp cần sửa từ 4 xuống 3, nhưng số vật cần thêm tăng từ 1 lên 9. Theo trọng số của bài, giảm 75 hộp cần xóa giúp giảm 22.5 chi phí; giảm 1 hộp cần sửa giúp giảm thêm 0.5; tăng 8 vật cần bổ sung làm tăng 8.0. Phần giảm ròng là `22.5 + 0.5 - 8.0 = 15.0`, đúng bằng mức giảm từ 29.1 xuống 14.1.

Như vậy, hướng tăng `score_thr` giúp giảm công sửa trên tập A, đồng thời làm rõ sự đánh đổi giữa hộp thừa và vật bị sót. Khi dùng cấu hình được chọn trên tập B, vẫn cần rà đủ từng frame và tìm vật chưa được mô hình dự đoán. Mức cải thiện 51.55% phản ánh công thức chi phí trên bộ nhãn tham chiếu này và cần được xem cùng giới hạn chỉ có 3 frame tune.

## 4. Tập B — kiểm tra lại, xuất nhãn và đo công sửa

Sử dụng `best_config.json` đã chọn trên tập A (`score_thr=0.5`, `min_points=0`) để tạo 164 hộp dự đoán cho 12 frame, rồi nạp lên task `D14-079-B` (task ID 24). Tiếp theo, rà từng frame bằng ảnh camera và LiDAR, kiểm tra các hộp thừa, thiếu, sai lớp hoặc lệch hình học, rồi lưu kết quả trên CVAT.

Ở lượt kiểm tra cuối, so với bản lưu trước đó có 2 hộp được thêm, 5 hộp bị xóa và 11 hộp có thay đổi; trong đó 4 hộp được chỉnh hình học. Bản nhãn cuối đọc từ CVAT có 142 cuboid trên đủ 12 frame, gồm 119 Car, 5 Truck, 3 Pedestrian, 12 Cyclist và 3 Bus. Các hộp đều là Shape, có kích thước hợp lệ và tâm nằm trong phạm vi 50 m.

Bản đã lưu được xuất thành `d14_079/ref_B.json`, sau đó đối chiếu với bản chụp dữ liệu CVAT để xác nhận đúng frame, lớp, tọa độ, kích thước, hướng và thuộc tính occluded. Các thuộc tính `warn`/`note` được dùng để ghi chú khi rà nhãn; công sửa được tính từ lớp và hình học của hộp.

| Dự đoán | Nhãn tham chiếu | Khớp | Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|---:|---:|---:|
| 164 | 142 | 120 | 44 | 22 | 10 | 40.2 |

Số liệu trên được tính bằng hàm `vf_pp.core.correction_cost` của bài lab, đối chiếu đúng file `pred_B.json` đã dùng để tạo task với `ref_B.json` vừa xuất. Cấu hình và mã băm của file dự đoán được kiểm tra khớp bản đã nạp; các tham số chọn từ tập A được giữ nguyên khi đánh giá B.

Chi phí tổng trên 12 frame là `0.3 × 44 + 1.0 × 22 + 0.5 × 10 = 40.2`. Số xóa, thêm, sửa trong bảng là kết quả ghép hộp theo quy tắc của script, nên khác với số thao tác ở lượt sửa cuối trên CVAT. Kết quả này cho thấy vẫn cần chủ động tìm vật bị sót, nhất là người, xe hai bánh, van và xe buýt. Những hộp được sửa lớp hoặc căn lại kích thước cũng có thể được tính là vật thêm và hộp xóa nếu độ chồng lấp không đạt ngưỡng ghép.

## 5. Giới hạn

- Tập A chỉ có 3 frame. Leave-one-out đã cho thấy cấu hình chọn từ các frame khác chưa đạt chi phí thấp nhất ở mọi frame được giữ lại để kiểm tra.
- Mô hình học trên KITTI và không học trực tiếp hai lớp Truck/Bus của VF. Việc chạy nhiều lượt xoay và dùng luật kích thước giúp áp dụng mô hình cho VF, nhưng vẫn cần kiểm tra lớp và vật bị sót.
- `ref_A.json` và `ref_B.json` là nhãn tham chiếu đã kiểm tra trên CVAT, không phải bộ ground-truth độc lập do giảng viên cung cấp. Nếu nhãn tham chiếu còn sai hoặc thiếu, kết quả sweep và đối chiếu công sửa cũng bị ảnh hưởng.
- Chi phí `0.3 × xóa + 1.0 × thêm + 0.5 × sửa` là chỉ số quy ước, không phải thời gian làm việc thực tế. Chỉ số này cũng chưa phản ánh đầy đủ mọi thao tác chỉnh hộp trên CVAT.
