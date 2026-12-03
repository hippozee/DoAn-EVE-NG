# Danh mục minh chứng và nguồn

Mốc repo trước bổ sung docs: c04f55196230c5aff2c9e0d1dcb5845d40b3ef2f. Đã đọc các tệp text/topology dưới đây. Chưa đọc ba Word và chưa phân tích hai ảnh PNG trong lần bổ sung này.

## Nguồn trong repo

| Nguồn | Nội dung đã đọc / mức sử dụng |
|---|---|
| [Topology](../DoAn_HQ_BR1_BR2.unl) | Node, image, interface và network_id; không chứa đầy đủ cấu hình Linux của từng VM |
| [HQ FRR](../HQ_FRR.txt) | FRR 8.4.4, Router-ID 10.255.0.1, LAN passive, WAN cost 10 |
| [BR2 FRR](../BR2_FRR.txt) | Router-ID 10.255.0.3, wg0 NBMA cost 5, hello/dead 2/8, neighbor |
| [BR1 terminal](../BR1.txt) | Đầu tệp có FRR BR1; phần còn lại có NUL, escape terminal và lệnh lỗi. Chỉ trích phần hợp lệ; không thực thi nguyên tệp |
| [HQ snapshot](../HQ_CHECK.txt) | Interface, Linux route, OSPF Full, FRR route |
| [BR1 snapshot](../BR1_check.txt) | LAN/WAN/underlay/wg0; route tới LAN BR2 qua wg0 |
| [BR2 snapshot](../BR2_CHECK.txt) | LAN/WAN/underlay/wg0; route tới LAN BR1 qua wg0 |
| [Mã AI thực tế](../ai/README.md) | Bốn tệp Python, units, requirements từ gói VM ngày 10/11; gzip/tar đạt; không có credentials.json |
| [Manifest nguồn](../ai/backup_manifest.json) | SHA-256 gói và từng tệp; đường dẫn trong entries là đường dẫn gốc của gói |
| [Log T10 gốc](../evidence/ai/2026-11-10/test-RTT-BR1.log) | 12 báo cáo hoàn chỉnh và kết quả sender; chứng cứ trước/trong/sau tăng RTT |
| [CSV trích log](../evidence/ai/2026-11-10/observations.csv) | 36 dòng router/báo cáo; timestamp báo cáo, không phải lastclock ICMP |
| [Kiểm tra offline](../evidence/ai/2026-11-10/validation.json) | Biên dịch cú pháp bốn tệp; parser 8 ca tổng hợp + 36 khối log; không thực thi API hoặc sender |
| [Thư mục Word](../DoAn_EVE) | Ba tài liệu cũ: Cam_nang_trien_khai_do_an_Network_AI.docx, Mau_1_Hoan_thien_Network_AI.docx, Mau_2_Hoan_thien_Network_AI.docx; cần đọc trước khi dùng |
| [Ảnh 05/11](../Screenshot%202026-11-05%20153058.png) | Có tệp; chưa phân tích, chưa dùng làm bằng chứng nội dung |
| [Ảnh tên QoS](../screenshotsqos_test.png.png) | Có tệp; tên không đủ chứng minh QoS đạt |

Tệp chỉ có FRR/routing không đủ chứng minh nftables/iptables, NAT, QoS hoặc WireGuard private/peer configuration.

## Bằng chứng quan sát trong chat ngày 09/11

Các ảnh dưới đây chưa được sao chép vào repo. Mã E là mã chỉ mục tài liệu, không phải tên tệp hay ID ảnh. Muốn đưa vào báo cáo/slide cần lấy đúng ảnh người dùng cung cấp và kiểm tra nội dung.

| Mã | Quan sát trong ảnh/trao đổi | Kết luận được phép |
|---|---|---|
| E01 | systemctl thấy Zabbix Server/Agent running; /opt/network-ai có venv | Dịch vụ Zabbix và môi trường Python tồn tại |
| E02 | pip show NumPy/scikit-learn; chương trình import requests chạy | Có thư viện cho bước thử nghiệm |
| E03 | apiinfo.version trả 7.0.31 | API local hoạt động và phiên bản trả về |
| E04 | user.login và host/item listing thành công | Tài khoản dùng trong phiên có quyền đọc dữ liệu tương ứng |
| E05 | Templates có ICMP Ping ở cả ba router | Template đã liên kết |
| E06 | Ba router có ping=1, loss=0, RTT và lastclock mới | Có mẫu ICMP thực tại thời điểm ảnh |
| E07 | ai_check.py chạy không hỏi mật khẩu, in số mẫu dưới 30 | Đọc dữ liệu tự động được; chưa chứng minh mô hình đã học |
| E08 | Journal có nhiều lần Starting/Finished, đầu ra từng host | Có chạy định kỳ thành công ở mức tiến trình |
| E09 | Latest data có Network AI report; người dùng nói Last value trống | Item tồn tại; chưa nghiệm thu ingest dữ liệu |
| E10 | Journal lỗi Allowed hosts của history.push | Đã xác định nhóm lỗi; chưa xác định chính xác IP nguồn frontend |
| E11 | Sender thử và publisher thật đều processed: 1; failed: 0 | Đường gửi mới buộc nguồn/đích 127.0.0.1 hoạt động |
| E12 | Dashboard AI Network Analysis có report 17:22:44 với HQ 64, BR1 67, BR2 66 mẫu và score | Đã đủ mẫu, suy luận và hiển thị báo cáo thật; chưa chứng minh độ chính xác |
| E13 | Global view hiển thị server 7.0.31, frontend 7.0.32 sau cài sender | Phải phân biệt phiên bản thành phần; không mặc định server đã chạy 7.0.32 |

Không biến các dòng log Finished thành bằng chứng độ chính xác AI; chương trình có nhánh bắt lỗi vẫn có thể thoát mã 0.

## Gói minh chứng cần bổ sung trước bản nộp

- Ảnh topology hiện tại đủ nhãn và kết nối; cấu hình mới nếu khác snapshot.
- Cấu hình Linux networking, FRR, WireGuard đã che khóa; handshake/counters.
- Firewall/QoS đã che thông tin nhạy cảm, kèm test từ đúng LAN.
- Đã có mã AI thật, requirements và units thực tế. Còn cần cấu hình mạng/bảo mật hiện tại và kiểm tra dựng lại trên môi trường sạch.
- Export cấu hình Zabbix đã loại bí mật; bảng item và lịch sử có timestamp.
- Thu lại đúng ảnh báo cáo ai.report/widget/nhật ký gửi thành công đã có trong chat để lưu vào hồ sơ minh chứng; hiện chỉ mô tả và số đọc từ ảnh được lưu trong tài liệu.
- Đã có CSV trích log T10. Còn cần export lịch sử ICMP kèm lastclock và ảnh cho từng Test ID, gồm baseline/sự cố/phục hồi.
- Word bản thảo được người dùng chọn và hướng dẫn định dạng của trường.
- Thông tin bìa và tên đề tài chính thức do người dùng xác nhận.

## Cách đặt tên và chú thích

Ví dụ đường dẫn dự kiến: evidence/YYYYMMDD/T10/run01_rtt_before.png, run01_rtt_during.png, run01_ai.log, run01_metrics.csv. Đây là đề xuất đặt tên, chưa phải tệp đã tồn tại.

Mỗi ảnh cần caption: test/node/lệnh hoặc màn hình, thời điểm có múi giờ, điều ảnh chứng minh và nguồn gốc. Không đưa password/token/private key vào ảnh, code, Git hay slide. Nếu ảnh cắt mất Last value hoặc timestamp thì không dùng để khẳng định đã cập nhật.

## Bổ sung kiểm thử cuối ngày 10/11

| Nguồn | Phạm vi |
|---|---|
| [T12](tests/T12_ICMP_BR1_2026-11-10.md) | Bản ghi dựa ảnh: route/qdisc trước thử, bộ lọc ICMP đích BR1, drop counters, journal state 0→3→0; chưa có ảnh gốc hoặc raw T12 log trong repo |
| [T12 CSV chép từ ảnh](../evidence/ai/2026-11-10/T12_states_transcribed.csv) | 10 lần in trạng thái BR1 trong cửa sổ 09:50–10:02 UTC; không phải 10 mẫu ICMP độc lập được xác minh |
| [T15](tests/T15_REBOOT_2026-11-10.md) | Uptime/nhật ký sau reboot và timestamp mới trên ba thẻ; một lần reboot SERVER-ZABBIX, chưa reboot cả topology |

Các ảnh có thể chứa phần ứng dụng khác ngoài lab; chỉ dùng phần liên quan sau khi kiểm tra và che thông tin không cần thiết. Không đưa nguyên ảnh nền trò chuyện/giao dịch vào repo hoặc báo cáo.

## Đối chiếu ngoại tuyến 03/12/2026

Nguồn đối chiếu là commit `e86d05a4892dc88620b10f9652bc0714b67a2a4b`. Kết quả dưới đây áp dụng cho cấu trúc tệp và số liệu đã lưu.

| Minh chứng | Kết quả đối chiếu | Giới hạn |
| --- | --- | --- |
| [Topology Git](../DoAn_HQ_BR1_BR2.unl) | 3 router, 2 máy chủ, 3 VPCS, 0 switch. Các interface tham chiếu network ID có trong tệp. Tất cả node có cờ config 0. | Chưa bao phủ bản lab 7 VLAN. |
| [Biên bản VLAN/WAN](../Bien_ban_kiem_thu_EVE_NG.md) | HQ 11/12, BR1 21/22/23, BR2 31/32. Hai phép thử ngắt WAN ghi nhận chuyển qua nhánh kia và quay về đường chính. | Cần đo thời gian gián đoạn và số gói mất theo từng lượt từ máy trạm. |
| [Log xuất T10](../evidence/ai/2026-11-10/observations.csv) | 12 lượt ghi, 36 dòng theo router. RTT BR1 107,667 ms xuất hiện 3 dòng, có 2 trạng thái đầu vào/điểm phân biệt và cùng một lần tác động. | `report_time_utc` là giờ ghi báo cáo. Hai cờ trạng thái 1 lúc 07:32:36 UTC ở BR1/BR2 chưa có nhãn độc lập để phân loại báo đúng/báo nhầm. |
| [T12](tests/T12_ICMP_BR1_2026-11-10.md) và [T15](tests/T15_REBOOT_2026-11-10.md) | Một chuỗi mất ICMP rồi phục hồi. Một lần reboot SERVER-ZABBIX có dữ liệu mới. | Cần giữ tách biệt ca quy tắc ICMP và ca tự khởi động với đánh giá chất lượng Isolation Forest. |
| [Flow IDS](tests/Flow_IDS_CICIDS2017_2026-11-25.md) | Tính lại từ ma trận. Thứ Năm có 249.509 vector, precision 4,01%, recall 2,33%, F1 0,0295. Thứ Sáu có 399.485 vector, precision 98,86%, recall 62,97%, F1 0,7694. | Xác nhận số học của benchmark. 48.001 luồng tấn công bị bỏ sót thứ Sáu. Chưa tái huấn luyện và chưa có ma trận trên luồng lab. |

Khi gắn bằng chứng mới, ghi phiên bản EVE-NG topology và cấu hình, Test ID, thời gian lấy mẫu và thời gian ghi log riêng, nguồn/đích và đường dẫn tệp. Mỗi ca chỉ đóng khi kết quả khớp tiêu chí trong [ma trận kiểm thử](TEST_PLAN.md).
