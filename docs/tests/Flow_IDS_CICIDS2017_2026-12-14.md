# Kiểm thử Random Forest trên CICIDS2017 — 14/12/2026

Random Forest đạt **99,85% tỷ lệ phát hiện tấn công** và **99,68% tỷ lệ cảnh báo đúng** ở cùng một ngưỡng trên **333.996 dòng kiểm thử CICIDS2017**. Kết quả dùng cho phần đánh giá Flow IDS trong Chương 5.

## Dữ liệu và phương pháp

Dữ liệu gồm tám CSV của CICIDS2017. Mô hình dùng 64 cây và 48 đặc trưng luồng CICFlowMeter. Nhãn `BENIGN` biểu thị lưu lượng bình thường. Các nhãn còn lại là các nhóm tấn công.

Mỗi CSV được chia thành khối 2.048 dòng theo thứ tự gốc, bỏ 64 dòng ở mỗi đầu khối. Các khối được giữ riêng cho huấn luyện, xác thực và kiểm thử. Các bản ghi có cùng 48 đặc trưng được phân bổ theo mã băm vào một tập duy nhất. Tập kiểm thử chính giữ số lần lặp của các bản ghi trong tập đó. Ngưỡng **0,5244761778** và cấu hình mô hình được chọn trên tập xác thực. Mã phân bổ theo mã băm được bổ sung sau khi phân tích lỗi của lượt thử đầu.

## Kết quả để đưa vào báo cáo

| Chỉ số | Số lượng hoặc tỷ lệ |
| --- | ---: |
| Luồng kiểm thử | 333.996 |
| Phát hiện đúng tấn công (TP) | 58.862 |
| Luồng tấn công bị bỏ sót (FN) | 87 |
| Luồng bình thường bị báo nhầm (FP) | 187 |
| Nhận đúng luồng bình thường (TN) | 274.860 |
| Tỷ lệ phát hiện, TP / (TP + FN) | **99,85%** |
| Tỷ lệ cảnh báo đúng, TP / (TP + FP) | **99,68%** |
| Tỷ lệ luồng bình thường bị báo nhầm, FP / (FP + TN) | 0,068% |

| Nhóm tấn công | Phát hiện / tổng số | Tỷ lệ phát hiện |
| --- | ---: | ---: |
| DDoS | 19.269 / 19.284 | 99,92% |
| DoS Hulk | 24.919 / 24.923 | 99,98% |
| PortScan | 10.964 / 10.964 | 100,00% |
| Bot | 184 / 217 | 84,79% |

Bot chiếm **0,37%** số luồng tấn công nhưng chiếm **33/87 lượt bỏ sót (37,93%)**. Khi tính riêng các nhóm tấn công còn lại, tỷ lệ phát hiện là **99,91%**, cao hơn khoảng **0,06 điểm phần trăm** so với kết quả chung.

## Phạm vi áp dụng

Kết quả đo trên các khối giữ riêng trong cùng bộ CICIDS2017. Một số khối có thể thuộc cùng phiên thu gốc vì CSV thiếu mã phiên thu và dấu thời gian. Các khối kiểm thử thiếu mẫu Heartbleed và DoS Slowhttptest. Tỷ lệ trên phiên thu EVE-NG độc lập chưa được đo. Bản Flow IDS đã thử trên SERVER-ZABBIX dùng năm đặc trưng, còn mô hình trong phép đo này cần 48 đặc trưng. [Biên bản ngày 25/11](Flow_IDS_CICIDS2017_2026-11-25.md) · [Nguồn CICIDS2017](https://www.unb.ca/cic/datasets/ids-2017.html)

## Tái lập và đối chiếu

- [Tải gói mã, mô hình và hướng dẫn chạy lại](Random_Forest_CICIDS2017_Kiem_Thu_Theo_Khoi.zip).
- [Xem số liệu gốc theo từng nhóm tấn công](Flow_IDS_CICIDS2017_2026-12-14.json).
