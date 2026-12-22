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
