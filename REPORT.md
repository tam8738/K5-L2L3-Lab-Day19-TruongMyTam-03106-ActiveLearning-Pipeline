# Báo cáo Day 19 · Active learning

## 1. Dữ liệu

- **Weight khởi tạo** `yolo26n.pt` với trọng số COCO. Ba lượt train dùng cùng cấu hình 50 epoch, kích thước ảnh 640 và `freeze=23`.
- **Số ảnh test và số box theo từng lớp** 30 ảnh với 75 box `car`, 7 box `truck` và 8 box `pedestrian`. Tất cả các phase dùng cùng bộ test đã chốt.
- **Cách tôi chọn 20 ảnh vòng 0 và lý do** Tôi dùng `tools/al.py init --seed 42` để lấy ảnh trải đều qua 7 đoạn ghi. Sáu đoạn đóng góp 3 ảnh mỗi đoạn và một đoạn đóng góp 2 ảnh. Hai ảnh trong cùng đoạn ghi cách nhau ít nhất 3 giây. Cách lấy mẫu này giúp vòng đầu có ảnh từ nhiều đoạn ghi.
- **Quy ước tôi tự thêm khi gán nhãn** Tôi áp dụng guideline của lab và không thêm quy ước riêng.

## 2. Kết quả từng phase

**AP50** đo chất lượng phát hiện của từng lớp ở ngưỡng [IoU](docs/GUIDELINE.md#2-cách-vẽ-box) 0,50. **mAP50** là trung bình AP50 của các lớp có nhãn trong bộ test.

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.762 | 0.776 | 0.844 | 0.809 | 0.873 | 0.665 | 0.748 |
| round0 | 20 | 0.796 | 0.848 | 0.867 | 0.857 | 0.899 | 0.845 | 0.645 |
| round1 | 35 | 0.758 | 0.784 | 0.844 | 0.813 | 0.888 | 0.738 | 0.648 |
| round2 | 50 | 0.783 | 0.796 | 0.867 | 0.830 | 0.910 | 0.738 | 0.700 |

## 3. Từng vòng active learning

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round1 | 15 / 15 | 39 / 11 / 0 / 9 / 10 | `d19_085.jpg`, điểm bất định 0,9670. Tôi thêm một box xe nhỏ bên trái và sửa các box xe bên phải. Một khả năng là các xe nhỏ và gần nhau làm model khó xác định ranh giới từng xe. |
| round2 | 15 / 15 | 36 / 5 / 1 / 6 / 5 | `d19_093.jpg`, điểm bất định 0,7784. Model gợi ý cả box `car` và box `truck` chồng lên vùng sát mép trái. Khi rà ảnh, tôi không thấy xe tải đạt tiêu chí ở vùng đó nên xóa box `truck`. Xe sát mép ảnh chỉ hiện một phần, có thể làm model khó phân lớp. |

## 4. Phân tích

- **So sánh model sau train với baseline COCO** Vòng 2 đạt mAP50 78,26%, cao hơn baseline 76,21% khoảng 2,05 điểm phần trăm. Điểm giảm từ 79,64% ở vòng 0 xuống 75,80% ở vòng 1 rồi tăng lại ở vòng 2.
- **Thay đổi theo lớp** Từ baseline đến vòng 2, AP50 của `car` tăng từ 87,30% lên 90,96%, `truck` tăng từ 66,52% lên 73,81%, còn `pedestrian` giảm từ 74,81% xuống 70,01%. `truck` cải thiện nhiều nhất so với baseline. Một khả năng là nhãn trong pool giúp model thích nghi với hình dạng xe tải trong ảnh đường phố của bài lab. Tuy vậy, AP50 của lớp này giảm từ 84,52% ở vòng 0 xuống 73,81% ở vòng 1 và giữ nguyên ở vòng 2. Đây là mức giảm AP50 lớn nhất theo lớp khi chuyển từ vòng 0 sang vòng 1. `pedestrian` có AP50 thấp nhất ở vòng 2. Hai ví dụ dưới đây cho thấy model có thể gặp khó với người ở xa, trong vùng tối, hoặc người đang đi xe đạp ở sát mép ảnh.
- **Bỏ sót** Trong `d19_042.jpg`, vòng 2 bỏ sót box `pedestrian` ở bên phải ảnh ở ngưỡng confidence 0,25. Box chuẩn rộng 12 px và cao 29 px. Người trong ảnh ở xa và đứng trong vùng tối, nên model có thể khó phân biệt họ với nền.
- **Nhận nhầm** Trong `d19_253.jpg`, vòng 2 dự đoán một box `pedestrian` sát mép phải với confidence 0,7297. Box này không khớp với nhãn test. Vùng dự đoán trông như có người đang đi xe đạp. Model có thể đã nhận ra dáng người trong khi phần xe đạp bị cắt ở mép ảnh hoặc khó thấy. Theo guideline của lab, người đang đạp xe được bỏ qua.
- **Ảnh vòng 0 và ảnh model chọn** Vòng 0 lấy ảnh trải đều qua 7 đoạn ghi. Mỗi vòng active learning chọn ảnh từ 5 đoạn và ưu tiên ảnh có điểm bất định cao. Vòng 1 có 6/15 ảnh từ đoạn R07, vòng 2 có 5/15 ảnh từ đoạn R08.

Hai ví dụ lỗi được đối chiếu giữa `labels/test.xml` và `results/round2/test_predictions.csv`. CSV chỉ hiện dự đoán có độ tin cậy từ 0,25. AP50 còn tính dự đoán dưới ngưỡng này.

## 5. Giới hạn

- **Giới hạn của bộ test** Ba đoạn ghi chỉ đại diện cho một số bối cảnh giao thông. Các ảnh trong cùng đoạn có thể chia sẻ bối cảnh và điều kiện ánh sáng. Bộ test chỉ có 7 box `truck` và 8 box `pedestrian`, nên kết quả của hai lớp này dễ thay đổi khi model xử lý khác đi ở một vài vật thể.
- **Điểm dừng và việc sẽ làm tiếp** Tôi dừng vì đã hoàn thành hai vòng bắt buộc. Nếu có thêm hai giờ, tôi sẽ rà 15 ảnh vòng 3, train thêm một vòng rồi kiểm tra model còn mắc lỗi tương tự với `pedestrian` hay không.
