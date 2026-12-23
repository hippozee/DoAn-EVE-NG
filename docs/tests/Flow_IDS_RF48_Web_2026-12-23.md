# Kiểm thử Flow IDS · RF48 và nhánh Web · 23/12/2026

[Cấu hình bản đồ Zabbix 7.0](Flow_IDS_RF48_Web_2026-12-23.json) · [Số đếm CSV](Flow_IDS_RF48_Web_2026-12-23.csv) · [Phép thử RF5 trước đó](Flow_IDS_Web_Dashboard_2026-12-23.md)

**Phạm vi** — CICIDS2017, đánh giá ngoại tuyến. Hình bên dưới được dựng từ số đếm, không phải ảnh chụp phiên giám sát trực tiếp.

![Đối chiếu RF5 và RF48 có nhánh Web](Flow_IDS_RF48_Web_2026-12-23.svg)

## 1. So sánh bốn cấu hình Flow IDS

Trên cùng 248.624 luồng CICIDS2017, RF48 kết hợp nhánh Web phát hiện 47.320 trong 47.367 luồng tấn công. Trong 47.531 cảnh báo, 211 cảnh báo là báo nhầm. Cả recall và precision đều vượt 99% ở mức tổng thể.

### Số đếm trên tập chính

| Cấu hình | TP | FN | FP | TN | Web |
|---|---:|---:|---:|---:|---:|
| RF5 | 47.026 | 341 | 262 | 200.995 | 21/320 |
| RF5 + Web | 47.311 | 56 | 262 | 200.995 | 305/320 |
| RF48 | 47.317 | 50 | 115 | 201.142 | 317/320 |
| RF48 + Web | 47.320 | 47 | 211 | 201.046 | 320/320 |

TP là tấn công được phát hiện, FN là tấn công bị bỏ sót, FP là luồng bình thường bị báo nhầm và TN là luồng bình thường được nhận diện đúng. Cột Web là tập con của TP, tính trên 320 luồng có nhãn Web Attack.

### Chất lượng phát hiện

| Cấu hình | Recall | Precision | F1 | FPR |
|---|---:|---:|---:|---:|
| RF5 | 99,28% | 99,45% | 99,36% | 0,130% |
| RF5 + Web | 99,88% | 99,45% | 99,67% | 0,130% |
| RF48 | 99,89% | 99,76% | 99,83% | 0,057% |
| RF48 + Web | 99,90% | 99,56% | 99,73% | 0,105% |

Recall = TP / (TP + FN). Precision = TP / (TP + FP). F1 = 2TP / (2TP + FP + FN). FPR = FP / (FP + TN). Precision và FPR sử dụng hai mẫu số khác nhau.

### Chọn cấu hình theo chi phí xử lý

So với RF48 gốc, nhánh Web phát hiện thêm 3 luồng nhưng phát sinh 96 báo nhầm, tương đương 32 cảnh báo sai cho mỗi luồng phát hiện thêm. RF48 gốc có F1 cao nhất. Nếu ưu tiên giảm tải cho người trực, nên dùng RF48 gốc làm kênh chính và ghi riêng những dòng chỉ nhánh Web báo để rà soát.

## 2. Vì sao tỷ lệ Web từng chỉ đạt 6,56%?

RF5 phát hiện 21 trong 320 luồng Web dù recall toàn tập đạt 99,28%. DoS Hulk và DDoS chiếm 42.419 trong 47.367 luồng tấn công. Vì vậy chỉ số chung phản ánh hai nhóm lớn nhiều hơn khả năng phát hiện Web.

### Số luồng được gắn cờ theo nhãn gốc

| Nhãn Web | RF5 | RF5 + Web | RF48 | RF48 + Web |
|---|---:|---:|---:|---:|
| Web Brute Force | 17/211 | 202/211 | 208/211 | 211/211 |
| SQL Injection | 1/7 | 1/7 | 7/7 | 7/7 |
| XSS | 3/102 | 102/102 | 102/102 | 102/102 |

Ở RF5, cả 284 luồng Web phát hiện thêm đều thuộc nhóm 290 luồng có tổng độ dài ghi nhận bằng 0 ở cả hai chiều. Với 30 luồng còn lại, RF5 và RF5 có nhánh Web đều phát hiện 21/30. Các tỷ lệ này mô tả quyết định nhị phân trên từng luồng.

RF48 gốc đã phát hiện 7/7 SQL Injection và 102/102 XSS. Khi bổ sung nhánh Web vào RF48, cả ba luồng được phát hiện thêm đều là Web Brute Force. Khi so hai cấu hình mở rộng, tổng số luồng Web phát hiện thêm là 15, trong khi TP toàn tập tăng 9 và FP giảm 51.

Với 7/7 quan sát, cận dưới Wilson 95% chỉ khoảng 64,6% nếu các quan sát độc lập. Với 320/320, cận dưới là 98,8%. Số mẫu này chưa đủ để khẳng định tỷ lệ luôn trên 99% ở những đợt thu khác.

## 3. Những nhóm vẫn bị bỏ sót

Trên tập biên, RF48 kết hợp nhánh Web bỏ sót 57 luồng. Riêng Bot có 33 lần bỏ sót và DDoS có 19 lần. Hai nhóm chiếm 52/57 trường hợp, nên cần ưu tiên phân tích chúng khi thử nghiệm tiếp.

### RF48 + Web theo từng họ tấn công

| Nhãn gốc | Tập chính | Recall | Tập biên | Recall |
|---|---:|---:|---:|---:|
| Bot | 136/143 | 95,10% | 141/174 | 81,03% |
| DDoS | 19.132/19.143 | 99,94% | 8.161/8.180 | 99,77% |
| DoS GoldenEye | 1.218/1.227 | 99,27% | 674/675 | 99,85% |
| DoS Hulk | 23.273/23.276 | 99,99% | 13.048/13.049 | 99,99% |
| DoS slowloris | 460/460 | 100,00% | 254/254 | 100,00% |
| DoS Slowhttptest | — | — | 383/383 | 100,00% |
| FTP-Patator | 583/592 | 98,48% | 297/297 | 100,00% |
| Infiltration | 2/4 | 50,00% | — | — |
| PortScan | 1.692/1.692 | 100,00% | 8.484/8.484 | 100,00% |
| SSH-Patator | 504/510 | 98,82% | 356/358 | 99,44% |
| Web Brute Force | 211/211 | 100,00% | 70/70 | 100,00% |
| SQL Injection | 7/7 | 100,00% | — | — |
| XSS | 102/102 | 100,00% | 68/69 | 98,55% |

Dấu gạch ngang chỉ nhóm không có mẫu. Mỗi tỷ lệ là số luồng bị gắn cờ trên tổng số luồng có nhãn tương ứng. Mô hình đưa ra quyết định cảnh báo hoặc bình thường. Bảng không đo khả năng gọi đúng tên từng họ tấn công.

### Cách diễn giải khi trình bày

Trên tập chính, Bot, Infiltration, FTP và SSH còn dưới 99%. Trên tập biên, ba nhóm Web gộp đạt 138/139 (99,28%), nhưng XSS riêng đạt 68/69 (98,55%) và không có mẫu SQL Injection. Không thể dùng kết quả gộp để xác nhận từng nhóm đều đạt mục tiêu.

## 4. Kiểm tra bổ sung và khả năng áp dụng

### Đối chứng trên 153.777 dòng biên

| Cấu hình | TP | FN | FP | TN | Web |
|---|---:|---:|---:|---:|---:|
| RF48 | 31.932 | 61 | 212 | 121.572 | 134/139 |
| RF48 + Web | 31.936 | 57 | 258 | 121.526 | 138/139 |

| Cấu hình | Recall | Precision | F1 | FPR |
|---|---:|---:|---:|---:|
| RF48 | 99,81% | 99,34% | 99,57% | 0,174% |
| RF48 + Web | 99,82% | 99,20% | 99,51% | 0,212% |

Từ tám CSV, lấy 64 dòng đầu và cuối mỗi khối 2.048 dòng. Trong 176.887 dòng đủ điều kiện, loại 23.110 dòng trùng bộ sáu giá trị với các tập chung. Các trường đối chiếu gồm thời lượng, tổng độ dài hai chiều tách riêng, cửa sổ TCP ban đầu chiều đi, cổng đích và Fwd IAT Min.

Việc loại trùng theo sáu trường vẫn có thể giữ lại các luồng gần nhau cùng phiên thu. Kết quả trung gian đã được xem trong khi phát triển. Hai phép thử là đối chiếu thăm dò cùng nguồn, chưa phải kiểm định độc lập trên một mạng mới.

### Quy tắc ra quyết định

RF48 gồm 64 cây, ngưỡng xấp xỉ 0,524476. Với cổng đích 80, nếu cả hai tổng độ dài bằng 0, dùng rừng 64 cây trên 16 trường, ngưỡng 0,02. Với dữ liệu có độ dài dương, lấy trung bình ba rừng, mỗi rừng 48 cây dùng lần lượt 12, 16 và 47 trường, ngưỡng xấp xỉ 0,042002. Một luồng chỉ được tính một lần khi ít nhất một nhánh cảnh báo.

### Tách kết quả kiểm thử khỏi giám sát

Đã đối chiếu số đếm của chương trình chấm CSV trên 402.401 bản ghi của hai tập. Trang 03 trên Zabbix hiển thị phép so sánh RF5 ở chế độ ngoại tuyến. Bản đồ RF48 được cung cấp riêng để nhập thử. Chưa xác nhận cài bản đồ RF48 hoặc chạy RF48 trên luồng trực tiếp.

Để đánh giá tại EVE-NG, cần kiểm tra đủ 48 trường, đơn vị và chiều luồng, chốt ngưỡng trước phiên thu, đối chiếu nhãn độc lập rồi tính lại TP, FN, FP, TN. Dữ liệu trống ở Flow IDS Live chưa cho biết mạng an toàn hay có sự cố.

### Cách dùng bản đồ so sánh

Tải tệp JSON ở đầu trang, vào **Monitoring → Maps → Import** trên Zabbix 7.0. Chọn tạo bản đồ mới, kiểm tra tên trước khi nhập. Trong dashboard, thêm một trang ngoại tuyến và chọn widget **Map** trỏ đến bản đồ vừa nhập. Kích thước thiết kế 1.400 × 560 px. Bản đồ lưu số liệu tĩnh, không tạo item hoặc thay đổi cách thu dữ liệu.
