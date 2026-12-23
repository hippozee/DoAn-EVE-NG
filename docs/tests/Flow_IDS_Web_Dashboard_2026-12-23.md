# Dashboard AI IDS và thử nghiệm bổ sung tầng Web ngày 23/12/2026

Khi giữ nguyên RF5 và bổ sung bộ phát hiện cho cổng đích 80, hệ thống đánh dấu thêm 285 luồng tấn công, gồm 284 luồng Web Attack và 1 luồng DoS Hulk. Số cảnh báo nhầm giữ nguyên ở 262. Đây là thử nghiệm ngoại tuyến trên CICIDS2017, chưa triển khai lên SERVER-ZABBIX.

## Đối chiếu cùng 248.624 luồng chia theo khối

| Chỉ tiêu | RF5 | RF5 kết hợp tầng Web |
|---|---:|---:|
| Web Attack | 21/320 (6,56%) | 305/320 (95,31%) |
| Web Brute Force | 17/211 | 202/211 |
| XSS | 3/102 | 102/102 |
| SQL Injection | 1/7 | 1/7 |
| Phát hiện đúng (TP) | 47.026 | 47.311 |
| Bỏ sót (FN) | 341 | 56 |
| Cảnh báo nhầm (FP) | 262 | 262 |
| Bình thường nhận diện đúng (TN) | 200.995 | 200.995 |
| Recall toàn bộ | 99,28% | 99,88% |
| Precision toàn bộ | 99,45% | 99,45% |
| F1 toàn bộ | 99,36% | 99,67% |
| Tỷ lệ báo nhầm trên luồng bình thường | 0,130% | 0,130% |

Mỗi luồng là một dòng dữ liệu. RF5 phát 47.288 cảnh báo, tầng Web phát 304, hai tầng cùng báo 19 dòng. Hợp hai tập cảnh báo được 47.573 dòng. Tầng Web độc lập đánh dấu 303 luồng mang nhãn Web Attack và một luồng DoS Hulk. Các chỉ số theo nhóm phản ánh việc gắn cờ bất thường trên luồng có nhãn đó. Hệ thống chưa phân loại nguyên nhân cụ thể.

## Phương pháp

- Giữ RF5 gồm 48 cây, ngưỡng 0,4260868604954798. Tầng Web dùng 48 cây riêng, ngưỡng 0,72. Tầng này chỉ áp dụng cho cổng đích 80. Mỗi tầng có 5 đầu vào. Hai tầng dùng chung 4 cột, tổng cộng 6 cột cần thu thập.
- RF5 dùng Flow Duration, Total Length of Fwd Packets, Total Length of Bwd Packets, Init_Win_bytes_forward, Destination Port. Tầng Web dùng Fwd IAT Min thay cột cổng đích sau khi đã lọc cổng. Hai đại lượng thời gian tính bằng micro giây.
- Dữ liệu huấn luyện tầng Web gồm 1.332 luồng Web Attack và 144.399 luồng bình thường cùng cổng. Mỗi cây lấy mẫu có hoàn lại 1.332 luồng Web và 24.000 luồng bình thường. Không đưa nhãn vào đặc trưng.
- So sánh 8 tổ hợp và các ngưỡng từ 0,01 đến 0,99 trên tập xác thực riêng gồm 244.798 luồng, trong đó có 212 luồng Web. Ưu tiên precision chung và recall Web đạt ít nhất 99% trên tập xác thực, giảm báo nhầm và hạn chế số cột bổ sung. Chọn ngưỡng ở giữa dải đồng hạng. Chốt cấu hình trước khi chấm bản kết hợp trên tập kiểm thử.
- Loại các dòng có bộ 6 giá trị trùng tập học hoặc xác thực còn 248.422 dòng, recall Web vẫn là 305/320. Việc loại trùng chính xác chưa loại được các luồng tương tự trong cùng chiến dịch.

## Giới hạn khi trình bày kết quả

Tập kiểm thử đã được xem trong các lần phát triển RF5 trước. Đây là phép so sánh thăm dò dùng lại cùng cách chia khối. Chưa có bộ kiểm thử Web độc lập theo ngày, thiết bị hoặc chiến dịch khác. Không suy rộng số liệu này cho HTTPS, mạng thật hoặc EVE-NG.

Có 290/320 luồng Web có tổng độ dài bằng 0 ở cả hai chiều. Toàn bộ 284 luồng Web phát hiện thêm thuộc nhóm đó. Trên 30 luồng Web còn lại, cả hai cấu hình chỉ phát hiện 21/30 (70%). Mô hình có thể học đặc điểm thời gian của kịch bản thu thập. Chưa có căn cứ khẳng định khả năng đọc nội dung HTTP hay phát hiện SQL Injection tốt hơn. Mẫu SQL Injection chỉ có 7 luồng, trong đó 6 luồng bị bỏ sót.

## Kiểm tra dashboard

Dashboard HTML chạy cục bộ trên Chrome. Đã đối chiếu quyết định từng tầng với Python trên toàn bộ 248.624 dòng, kiểm tra xuất CSV và quay lại chế độ kiểm thử. Mục giám sát đọc bản ghi JSON của Network AI Zabbix, đã thử bằng dữ liệu mẫu. Các bất thường giám sát không được cộng vào số cảnh báo IDS. Chưa cài Suricata, thay mô hình đang chạy hoặc kết nối trực tiếp tới Zabbix.

Xem [kết quả RF5 trước khi bổ sung tầng Web](Flow_IDS_RF5_2026-12-23.md).
