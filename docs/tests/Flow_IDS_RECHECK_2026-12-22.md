# Đối chiếu Flow IDS ngày 22/12/2026

Mô hình Random Forest đã lưu ngày 14/12 cho đúng các số đếm trong [kết quả gốc](Flow_IDS_CICIDS2017_2026-12-14.json) trên cả hai cách tính. Đây là phép chấm lại CICIDS2017 bằng mô hình cố định. Chưa có kết quả đánh giá bản 48 đặc trưng trên một phiên EVE-NG độc lập.

| Phạm vi | Luồng | TP | FN | FP | TN | Recall | Precision | F1 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Giữ số lần lặp | 333.996 | 58.862 | 87 | 187 | 274.860 | 99,85% | 99,68% | 99,77% |
| Loại trùng và nhãn mâu thuẫn | 329.138 | 56.377 | 83 | 184 | 272.494 | 99,85% | 99,67% | 99,76% |

Trong phép đo chính, mô hình bỏ sót 87/58.949 luồng tấn công và báo nhầm 187/275.047 luồng bình thường (0,068%). Các nhóm ít mẫu cần đọc cùng mẫu số. Bot đạt 184/217 và Infiltration đạt 2/4. Không có mẫu Heartbleed hoặc DoS Slowhttptest trong phần kiểm thử này.

## Cách đối chiếu

- Dùng [gói ngày 14/12](Random_Forest_CICIDS2017_Kiem_Thu_Theo_Khoi.zip) và tám CSV, tổng cộng 2.830.743 dòng đầu vào. Kiểm tra số dòng trước và sau lọc của từng tệp. Giữ quy tắc chia khối 2.048 dòng, bỏ 64 dòng mỗi đầu và phân bổ các chữ ký trùng như [biên bản gốc](Flow_IDS_CICIDS2017_2026-12-14.md).
- Chấm bằng 64 cây có sẵn, không huấn luyện lại. Ngưỡng 0.5244761778444132. NumPy 2.3.5, pandas 3.0.1. Mã SHA-256 của tệp NPZ là `7aeb9f5c3e95a135958c6b66b5f05ee9b115067c14609413e72b4105804ec2cd`.
- So sánh từng số đếm tổng hợp và từng nhóm trong cả hai tập. Tất cả khớp. Các khối có thể cùng phiên thu nên phép chấm lại không đánh giá khả năng khái quát sang mạng khác.

## Điều kiện đưa vào lab

Tệp năm cột bị mô hình 48 đặc trưng từ chối. Tệp đủ cột nhưng đảo thứ tự được đọc lại theo tên. Cần kiểm tra thêm cách tạo luồng, chiều, đơn vị thời gian, độ dài gói và quy ước thiếu dữ liệu của bộ thu thực tế.

Bản chấm gốc coi mọi nhãn khác BENIGN là tấn công, kể cả UNKNOWN. Chỉ đánh giá trên các luồng đã có nhãn đối chiếu độc lập. Recall cần ít nhất một luồng tấn công. Precision cần ít nhất một cảnh báo. Khi mẫu số bằng 0, ghi chưa xác định.

Ngày 22/12, lịch sử 30 ngày của Flow IDS Live trên Zabbix cho thấy bản ghi gần nhất lúc 15 giờ 43 phút 59 giây ngày 10/12 có 3 luồng hợp lệ, 0 cảnh báo, ngưỡng 0,15. Không gộp số liệu đó với phép đo trên CICIDS2017. Chưa thay mô hình hay lịch chạy trên máy chủ.

## Đo trực tiếp trên SERVER-ZABBIX ngày 22/12

### Chấm lại mô hình 5 đặc trưng

Máy chủ có Random Forest 100 cây trong `model.joblib`, ngưỡng 0,15. Chạy bằng môi trường ảo của dự án với scikit-learn 1.9.1 và joblib 1.6.0. Dùng mã tách tập của `flow_ids.py` để xác định các chữ ký đã xuất hiện từ thứ Hai đến thứ Năm, rồi chấm tập thứ Sáu sau lọc. Không huấn luyện lại. Các số đếm và chỉ số đều khớp báo cáo lưu trong mô hình.

| Nguồn | TP | FN | FP | TN | Recall | Precision | F1 |
|---|---:|---:|---:|---:|---:|---:|---:|
| CICIDS2017, thứ Sáu, 399.485 luồng | 81.631 | 48.001 | 941 | 268.912 | 62,97% | 98,86% | 76,94% |

Mô hình phát hiện 81.203/127.092 luồng DDoS, 428/1.354 luồng PortScan và 0/1.186 luồng Bot. Tỷ lệ báo nhầm trên luồng bình thường là 941/269.853 (0,349%). Hai mô hình khác cả cách chia dữ liệu lẫn số đặc trưng. Không thể quy chênh lệch recall cho riêng số đặc trưng.

### Phiên HTTP mới tại máy chủ

Khoảng 17 giờ 08 phút 18 giây (UTC+7), sáu yêu cầu HTTP GET trên loopback đều trả HTTP 200, mỗi lần nhận 10.701 byte nội dung. TShark thu 60 gói theo bộ lọc dành riêng cho phép thử. Bộ tổng hợp AWK của lab nhóm theo TCP stream, kiểm tra khởi tạo và đóng kết nối hai chiều, tính thời lượng theo micro giây, đếm gói và cộng độ dài tải TCP theo chiều. Sau đây là CSV đầu vào đã đối chiếu SHA-256 với tệp trên máy chủ.

```csv
Flow Duration,Total Fwd Packets,Total Backward Packets,Total Length of Fwd Packets,Total Length of Bwd Packets
1193,5,5,92,10975
851,5,5,92,10975
865,5,5,92,10975
925,5,5,92,10975
885,5,5,92,10975
811,5,5,92,10975
```

SHA-256 của CSV (UTF-8, LF, có xuống dòng cuối) là `6f8b36ed1e66d4b8b6492d3aef153053db394dfbada367be46bcada01ce12be7`.

```json
{"source":"live","valid_flows":6,"invalid_flows":0,"suspicious_flows":0,"threshold":0.15}
```

Trong sáu kết nối bình thường có kiểm soát, số báo nhầm là 0/6. Không có mẫu dương hoặc cảnh báo để tính recall và precision. Phép thử chỉ đi qua loopback, không đo luồng liên chi nhánh. Chấm lại ba CSV HTTP cũ khác nhau cũng cho 3 luồng hợp lệ, 0 cảnh báo mỗi tệp. Không gộp các tệp này vào phiên mới.

### Trạng thái tích hợp

Bộ thu thử đã dừng. Dịch vụ Zabbix và timer giám sát mạng vẫn active. Không dùng `--publish`, không thay mô hình, không sửa lịch chạy. Chưa thấy lịch riêng của Flow IDS trong systemd và cron đã kiểm tra. Timer giám sát RTT chưa chứng minh Flow IDS thu liên tục.

Đầu ra hiện chỉ có 5 cột. Chưa thấy bộ sinh 48 đặc trưng tương thích trong môi trường ảo đã kiểm tra. Cần đối chiếu trường, đơn vị và chiều luồng trước khi chấm bản 48 đặc trưng trên tập lab độc lập. Không thay 43 cột còn thiếu bằng số 0.
