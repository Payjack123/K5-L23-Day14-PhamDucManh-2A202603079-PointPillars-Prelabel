# Báo cáo Day 14 — Phạm Đức Mạnh — 2A202603079

- Mã học viên dùng với `--student`: `079` (giữ số 0 đầu).
- `seed_tag` trong `frames_A.txt`: `393590736f`.
- Trạng thái: đã hoàn thành tập A; tập B đã được kiểm tra lại trên CVAT, xuất `ref_B.json` và đối chiếu công sửa với pre-label đã nạp.

## 1. Dự đoán tham số (bước 5b) — bổ sung sau sweep

Phần dự đoán được bổ sung và commit ở giai đoạn hoàn thiện báo cáo, sau lượt chạy sweep. Nội dung dưới đây ghi lại hướng điều chỉnh đã trao đổi trước đó; chưa có commit/push lưu dự đoán trước lần chạy sweep đầu tiên.

Trước khi chạy sweep, hướng điều chỉnh được trao đổi là ưu tiên tăng `score_thr` từ `0.1` lên khoảng `0.3`. Cơ sở là kết quả đối chiếu cấu hình gốc với nhãn tham chiếu có 87 hộp cần xóa, 1 vật cần thêm và 4 hộp cần sửa. Khi rà ảnh, có nhiều hộp nhận nhầm cây, cột hoặc nền đường thành vật thể.

Các hộp không khớp nhãn tham chiếu có điểm tin cậy trung vị khoảng 0.335, còn các hộp khớp có trung vị khoảng 0.832. Từ đó, tăng ngưỡng tin cậy được xem là hướng thử nghiệm để lọc bớt hộp thừa. Tuy nhiên, điểm tin cậy cao vẫn có thể đi kèm dự đoán sai.

Điều cần theo dõi là số vật bị sót có tăng lên hay không. Theo công thức của bài, thêm một hộp bị sót có trọng số 1.0, trong khi xóa một hộp thừa có trọng số 0.3. Với `min_points`, cũng cần thận trọng vì cây hoặc hàng rào có thể chứa nhiều điểm LiDAR, còn vật thật ở xa lại ít điểm.

## 2. Tập A: quy trình thực tế, sửa nhãn và tune

### Chuẩn bị và sửa nhãn

Bài thực hành được thực hiện trên Windows bằng PowerShell, sử dụng môi trường `.venv` của repo cá nhân. Mô hình PointPillars chạy trên CPU, dùng mã upstream tại commit `620e6b0` và trọng số KITTI đã có. Selftest với Data-VF đã chạy thành công và in `TẤT CẢ OK`.

Dữ liệu được giải nén từ `Data-VF.zip`, gồm 5 sequence, mỗi sequence có 60 frame LiDAR, ảnh của 7 camera và file hiệu chuẩn. Sử dụng mã `079` cùng SEED được cung cấp để sinh `frames_A.txt` và `frames_B.txt`; tập A có 3 frame, tập B có 12 frame. Hai danh sách frame được giữ nguyên theo kết quả script sinh ra.

Quy trình tập A bắt đầu bằng việc chạy pre-label cấu hình gốc và đưa kết quả lên task `D14-079-A` trong CVAT local. Ba frame có tổng cộng 113 hộp dự đoán. Sau đó, rà từng frame, đối chiếu ảnh camera với LiDAR, xóa hộp thừa, bổ sung vật bị sót và chỉnh các hộp lệch hoặc sai lớp. Nhãn được kiểm tra lại và lưu trên CVAT trước khi xuất `ref_A.json`.

File tham chiếu đã xuất có 27 hộp: `s01f34` có 6 hộp, `s02f31` có 11 hộp và `s03f44` có 10 hộp. Khi đối chiếu với cấu hình gốc, script ghép được 26 hộp, tính 87 hộp cần xóa, 1 vật cần thêm và 4 hộp cần sửa. Chi phí là:

`0.3 × 87 + 1.0 × 1 + 0.5 × 4 = 29.1`.

Số “sửa” được tính theo ngưỡng của script, không phải tổng số lần kéo hoặc chỉnh hộp trong CVAT. File `pred_A.json` được giữ nguyên để đối chiếu với nhãn sau sửa.

### Kết quả sweep

Sweep gồm 15 cấu hình, kết hợp `score_thr = 0.1, 0.2, 0.3, 0.4, 0.5` với `min_points = 0, 5, 10`. Kết quả đầy đủ được lưu trong `d14_079/sweep.csv`. Một số cấu hình tiêu biểu là:

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc: `score_thr=0.1`, `min_points=0` | 87 | 1 | 4 | 29.1 |
| `score_thr=0.3`, `min_points=0` | 57 | 1 | 4 | 20.1 |
| `score_thr=0.4`, `min_points=0` | 29 | 5 | 4 | 15.7 |
| `best_config.json`: `score_thr=0.5`, `min_points=0` | 12 | 9 | 3 | 14.1 |

Trong lưới đã thử, chi phí thấp nhất là 14.1, tại `score_thr=0.5`. Ở ngưỡng này, cả ba mức `min_points=0,5,10` đều cho cùng kết quả; script lưu `min_points=0` trong `best_config.json`. Vì vậy, phần giảm chi phí trên tập A chủ yếu đến từ việc tăng ngưỡng tin cậy.

### Leave-one-out và độ ổn định

```text
s01f34: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 3.2 (tốt nhất có thể 3.2)
s02f31: cấu hình chọn {'score_thr': '0.4', 'min_points': '0'} → 6.4 (tốt nhất có thể 4.6)
s03f44: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 6.3 (tốt nhất có thể 5.8)
```

Kết quả cho thấy ngưỡng được chọn từ hai frame còn lại có thể là `0.4` hoặc `0.5`. Với `s02f31`, cấu hình chọn từ hai frame kia có chi phí 6.4, cao hơn mức tốt nhất trên riêng frame này là 4.6. Với `s03f44`, mức chênh tương ứng là 6.3 so với 5.8.

Do chỉ có 3 frame tune, `best_config.json` được chọn làm cấu hình khởi đầu cho tập B dựa trên tổng chi phí thấp nhất trong lưới đã thử. Kết quả này chưa đủ cơ sở để kết luận cấu hình sẽ tốt nhất trên dữ liệu khác.

## 3. Trước/sau (bước 8)

![So sánh cấu hình gốc và cấu hình được chọn trên s01f34](../../d14_079/compare/s01f34.jpg)

Trong ảnh, bên trái là cấu hình gốc và bên phải là cấu hình được chọn. Màu xanh lá biểu thị hộp giữ nguyên, vàng là hộp cần sửa, đỏ là hộp thừa và xanh dương là vật trong nhãn tham chiếu bị mô hình bỏ sót.

| Frame | Hộp dự đoán gốc | Hộp tham chiếu | Chi phí gốc | Chi phí cấu hình chọn |
|---|---:|---:|---:|---:|
| s01f34 | 40 | 6 | 11.5 | 3.2 |
| s02f31 | 33 | 11 | 8.1 | 4.6 |
| s03f44 | 40 | 10 | 9.5 | 6.3 |
| Tổng | 113 | 27 | 29.1 | 14.1 |

Tổng chi phí giảm từ 29.1 xuống 14.1, tương đương 51.55% (script làm tròn thành 52%). Số hộp cần xóa giảm từ 87 xuống 12 và số hộp cần sửa giảm từ 4 xuống 3. Tuy nhiên, số vật cần thêm tăng từ 1 lên 9.

Kết quả phù hợp với hướng tăng `score_thr` đã được trao đổi trước sweep: ở mức `0.3`, chi phí đã giảm còn 20.1, thấp hơn cấu hình gốc 30.93%. Trong lưới đã thử, mức `0.5` tiếp tục cho tổng chi phí thấp hơn. Như vậy, số hộp dự đoán ít đi cần được xem cùng số vật bị sót; khi dùng cấu hình mới, vẫn cần chủ động tìm và bổ sung vật thể trên CVAT.

Các kết quả trên được tính theo `ref_A.json` đã sửa, nên phản ánh độ khớp với nhãn tham chiếu này.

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
- Bước 5b chưa được ghi và commit/push đúng thời điểm trước sweep. Mục 1 ghi lại đúng trình tự thực tế của phần này.
