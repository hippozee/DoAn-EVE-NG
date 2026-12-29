# RF48 trên SERVER-HQ · Kiểm thử ngày 29/12/2026

**100.000 là số mẫu có nhãn chấm trên Windows. 1.379 là số bản ghi tích lũy của bộ thu v4 trên SERVER-HQ tại thời điểm đối chiếu.** Hai con số đến từ hai phép thử riêng.

[Biên bản HTML](Bien_ban_RF48_100000.html) · [Kết quả mô hình](summary.json) · [Số đo tại HQ](live_v4.json) · [Kết quả theo nhánh](priority.json)

## Vì sao trang 04 của Zabbix ghi 1.379?

Thẻ **Luồng đã phân tích** đếm bản ghi TCP và UDP từ khi bộ thu khởi động. Bộ lọc 5 phút chỉ giới hạn khoảng hiển thị của biểu đồ. Các mẫu CICIDS2017 được chấm riêng trên Windows nên không đi qua giao diện thu tại HQ.

| Giai đoạn | Kết nối thử | Bản ghi tăng | Bộ đếm cuối |
| --- | ---: | ---: | ---: |
| Mốc trước khi đo | — | — | 18 |
| Tải 4 ảnh tĩnh, mỗi ảnh 250 lần | 1.000 | 1.340 | 1.358 |
| Đối chiếu quá trình đóng TCP | 16 | 21 | 1.379 |

Cả 1.000 yêu cầu đều trả HTTP 200, mỗi yêu cầu mở một kết nối. Thời gian phản hồi HTTP ở phân vị 95 là 2,502 ms. Bộ thu báo 0 gói rơi tại socket. Cảnh báo duy nhất có từ trước đợt đo và chưa được xác nhận là tấn công.

Bộ thu v4 ghi dư 345 bản ghi so với 1.016 kết nối thử. Trong đợt chẩn đoán, 5 phiên có hai gói ACK không mang dữ liệu sau cặp FIN. Bộ thu tạo thêm 5 bản ghi. Phép thử tái hiện cơ chế đếm dư, chưa xác định nguyên nhân riêng từng bản ghi trong đợt đầu.

**Bản sửa v5 đã qua 13 kiểm thử cục bộ.** Tại thời điểm lập biên bản, bản sửa chưa chạy trên SERVER-HQ. Cần đối chiếu lại 1.000 kết nối sau khi triển khai trước khi tăng tải. Chưa có phép thử 100.000 kết nối trực tiếp trên mạng lab.

## Mô hình phát hiện được bao nhiêu luồng tấn công?

| Cấu hình | Phát hiện đúng | Bỏ sót | Báo nhầm | Recall | Precision | F1 | FPR |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| RF48 gốc | 9.979 | 21 | 54 | 99,79% | 99,46% | 99,63% | 0,06% |
| RF48 + Web + 5 nhánh | 9.993 | 7 | 108 | 99,93% | 98,93% | 99,43% | 0,12% |

Mẫu gồm 90.000 luồng thường và 10.000 luồng tấn công từ tập kiểm thử CICIDS2017 từng dùng trong đồ án. Lô thử đầu tiên gồm 1.000 mẫu nằm trong tổng 100.000. Kết quả này chưa cho biết độ chính xác trên lưu lượng trực tiếp. Bảy mẫu SQL Injection đều kích hoạt cảnh báo, nhưng cỡ mẫu còn quá nhỏ để kết luận tỷ lệ thực tế vượt 99%.

## Kiểm chứng độc lập

1. [Tải ZIP minh chứng](https://github.com/hippozee/DoAn-EVE-NG/raw/refs/heads/main/docs/tests/RF48_2026-12-29/Minh_chung_RF48_100000_public.zip) và giải nén. Mở biên bản HTML bằng trình duyệt để xem bảng biểu.
2. Từ thư mục đã giải nén, chạy `python -B verify.py` với Python 3.12 để chấm lại 100.000 vector và so sánh với từng dự đoán đã lưu. Không cần kết nối lab.
3. Trong thư mục `v5`, chạy `python -B -m unittest test_live48 test_send` để kiểm tra bộ gom luồng và bộ gửi chỉ số với kết nối giả lập.

Bản ZIP công khai đã thay IP quản trị bằng địa chỉ ví dụ, bỏ đường dẫn nhật ký riêng và tập lệnh cập nhật máy chủ. SHA-256 của ZIP là `049d07ea204b15110ba02ab768eeec0bac36ca15002789604c3646713eb8765f`.

## Nguồn dữ liệu

[Canadian Institute for Cybersecurity, University of New Brunswick · CICIDS2017](https://www.unb.ca/cic/datasets/ids-2017.html). Iman Sharafaldin, Arash Habibi Lashkari và Ali A. Ghorbani (2018). *Toward Generating a New Intrusion Detection Dataset and Intrusion Traffic Characterization*. ICISSP.
