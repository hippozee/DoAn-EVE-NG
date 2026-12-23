# CHECKLIST BÀN GIAO ĐỒ ÁN EVE-NG

Cập nhật: 23/12/2026 (giờ Việt Nam)

Đề tài: Thiết kế và mô phỏng hệ thống mạng đa chi nhánh tích hợp giám sát và đảm bảo khả năng dự phòng.

Mục đích: cho phép tiếp tục đồ án bằng tài khoản ChatGPT/Codex khác. Các trạng thái dưới đây là mốc bàn giao; cập nhật lại sau mỗi phiên kiểm thử.

**Tiến độ sau lần kiểm thử trực tiếp ngày 21/12:** [PROGRESS_2026-12-21_LIVE.md](PROGRESS_2026-12-21_LIVE.md). Đọc tệp này để xem kết quả mới, các mục đạt một phần và lỗi phát hiện; bản Word là mốc bàn giao ban đầu.

## A. Tóm tắt tình trạng
- [x] Đã truy cập trực tiếp giao diện Chrome và topology EVE-NG đang mở: HQ, BR1, BR2; 24 node; 7 mạng được đặt tên VLAN phòng ban (11, 12, 21, 22, 23, 31, 32).
- [x] Báo cáo hiện có bản Word 83 trang gồm 5 chương, kết luận và phụ lục kiểm thử.
- [x] Đã mở bảng Configured Nodes trên lab thực: router và các SW dùng Linux Debian 12 FRR; máy trạm VPCS; SERVER-ZABBIX có image Debian 12 Zabbix. Đây là cấu hình khai báo, chưa chứng minh forwarding.
- [x] Người vận hành đã đăng nhập console ba router, ba switch và hai server. Đã đọc cấu hình hiệu lực và thử ping/firewall trong phạm vi ghi tại biên bản tiến độ; không coi topology hiển thị là chứng minh mọi chức năng.
- [ ] Bản UNL trong repo ghi 8 node, khác lab đang mở. Commit 48efc3a cập nhật ảnh topology, không phải UNL mới.

## B. Hạ tầng, định tuyến và dự phòng (ưu tiên cao)
- [ ] B1 — Xuất và sao lưu UNL/ZIP lab mới, kiểm tra 24 node, 7 VLAN phòng ban, image/template, network và mapping cổng; lưu cấu hình khởi động đã loại bỏ bí mật. (TOPO-03)
- [ ] B2 — Đọc trạng thái node, IP/mask/gateway, interface/MAC và bảng tuyến; xác minh cấu hình VLAN, access/trunk hoặc cơ chế bridge thực tế tại 3 site. (T01–T02)
- [ ] B3 — Ping cùng phòng ban, gateway, liên VLAN và liên site theo quyền cho phép; lưu nguồn/đích và kết quả. (T01–T02, T07)
- [x] B4 — Xác nhận OSPF neighbor FULL, next-hop và tuyến hiệu lực; đối chiếu tuyến BR1–BR2 qua wg0, handshake và bộ đếm tăng khi có lưu lượng. (T01, T03–T04; PASS baseline, không phải failover)
- [x] B5 — Mất WAN BR1 và BR2 riêng rẽ, chuyển qua wg0, nhận 248/248 và 247/247 gói, khôi phục OSPF và tuyến chính. Xem [biên bản 22/12](tests/FAILOVER_2026-12-22.md).
- [x] B6 — Ngắt wg0 BR1, đi qua HQ, nhận 244/244 gói giữa gateway VLAN, sau đó trở lại wg0. Xem [biên bản 22/12](tests/FAILOVER_2026-12-22.md) (T05–T06).
- [ ] B7 — Kiểm tra firewall theo ma trận nguồn, đích, dịch vụ cho phép/chặn; ghi bộ đếm quy tắc. Có biên bản ca chặn BR2→BR1 và BR1→Server HQ; thiếu ma trận đầy đủ. (T07)

## C. QoS
- [x] Biên bản 13/11 ghi HTB tổng 10 Mbit/s, thử 5/5 (4,792/4,786) và 7/3 (6,761/2,897 Mbit/s) chiều BR1/BR2 về HQ.
- [ ] C1 — Kiểm tra hq-qos.service và bộ đếm HTB hiện tại; tái đo hai luồng cạnh tranh đồng thời, lưu log iPerf và bộ đếm theo lớp. (T08)

## D. Zabbix và Isolation Forest
- [x] Hồ sơ lưu xác nhận 3 router có dữ liệu ICMP; AI Network Analysis có thẻ trạng thái/graph RTT và publisher.
- [x] T10 tăng RTT BR1 và phục hồi; T12 mất ICMP và phục hồi; T14 gửi Zabbix; T15 tự chạy sau reboot. Đây là kết quả chức năng trong phiên đã ghi, không phải nghiệm thu hiện tại.
- [ ] D1 — Xác nhận host/item, thời gian lấy mẫu, lịch sử ICMP/RTT, timer/service, publisher và dashboard hiện tại. (T02, T09, T14–T15)
- [ ] D2 — Kiểm thử mất gói một phần (T11), dữ liệu cũ/thiếu item/API lỗi (T13); phân biệt nhánh quy tắc với Isolation Forest.
- [ ] D3 — Thu tập phiên có nhãn tham chiếu độc lập, tách thời gian học/đánh giá, chốt ngưỡng trước; đo độ trễ phát hiện và phục hồi, TP/FP/TN/FN, precision, recall, F1 và tỷ lệ báo nhầm.
- [ ] D4 — So sánh Isolation Forest với ngưỡng cố định trên cùng tập độc lập (TC08); không kết luận vượt trội từ sáu mốc thăm dò cũ.

## E. Random Forest — Flow IDS (ưu tiên cao)
- [x] Benchmark CICIDS2017 bản 48 đặc trưng: 333.996 bản ghi kiểm thử giữ riêng theo khối; recall 99,85%, precision 99,68%, FPR 0,068%. Đây là benchmark, không phải điểm trên EVE-NG.
- [x] Bản 5 đặc trưng đã thử tích hợp 3 luồng HTTP bình thường tại HQ, Zabbix nhận số liệu. Chưa có mẫu lớp tấn công nên không tính được recall.
- [x] Ngày 22/12 đã [chấm lại hai mô hình và thử 6 luồng HTTP cục bộ](tests/Flow_IDS_RECHECK_2026-12-22.md). Bản 5 đặc trưng trên SERVER-ZABBIX đạt recall 62,97% và precision 98,86% trên tập thứ Sáu. Phiên HTTP mới có 0/6 báo nhầm, chưa gửi Zabbix.
- [x] [Tối ưu RF 5 cột ngày 23/12](tests/Flow_IDS_RF5_2026-12-23.md). Thay hai cột, đạt recall/precision 99,28%/99,45% theo khối và 93,69%/94,16% khi huấn luyện theo ngày. Còn yếu ở nhóm Web Attack (21/320). Chưa thay bản chạy trên máy chủ.
- [ ] Bản 5 cột mới cần xuất đúng cửa sổ TCP ban đầu chiều đi và cổng đích. Kiểm tra trên phiên lab độc lập trước khi cân nhắc triển khai.
- [ ] E1 — Đã kiểm tra thứ tự cột và ngưỡng hai bản. Đầu ra hiện có 5 cột. Còn cần bộ trích xuất 48 đặc trưng và xác minh đơn vị, chiều, cách phân luồng trên dữ liệu lab.
- [ ] E2 — Thu phiên lab độc lập có nhãn bình thường và bất thường/tấn công trong môi trường mô phỏng được phép; đánh giá với mô hình/ngưỡng cố định, báo cáo số mẫu, ma trận nhầm lẫn, chỉ số theo nhóm và giới hạn.
- [ ] E3 — Chỉ sau khi kiểm chứng tương thích, nghiệm thu chuỗi thu–tạo đặc trưng–suy luận–công bố Zabbix bằng bản 48 đặc trưng. Sao lưu trước thay đổi và có phương án quay lại.

## F. Báo cáo, repo và bảo vệ
- [x] F1 — Đã cập nhật Chương 5, Bảng 5.1 và Phụ lục A trong bản Word riêng ngày 22/12, tách kết quả thực nghiệm khỏi benchmark. Xem [minh chứng](tests/FAILOVER_2026-12-22.md). Phần rà soát dàn trang còn ở F2.
- [ ] F2 — Bổ sung sơ đồ mới, ảnh dashboard, bảng địa chỉ và cấu hình; rà soát định dạng theo mẫu trường.
- [ ] F3 — Đồng bộ repo với bản lab, cấu hình đã làm sạch, mã mô-đun, hướng dẫn dựng lại và minh chứng; thử nhập lại lab trong môi trường sạch nếu khả thi.
- [ ] F4 — Hoàn thiện slide bảo vệ, kịch bản demo và câu hỏi phản biện.

## G. Cách tiếp tục bằng tài khoản khác
1. Đọc README.md, docs/CODEX_CONTEXT.md, docs/TEST_PLAN.md và Bien_ban_kiem_thu_EVE_NG.md trong repo hippozee/DoAn-EVE-NG. Đọc thêm bản báo cáo mới nhất nếu có quyền truy cập.
2. Bắt đầu từ B1–B4 (sao lưu và kiểm tra chỉ đọc); sau đó B7, C1, D1–D4, E1–E3 và F1–F4. Không tự cho rằng mục chưa kiểm thử là đã đạt.
3. Trước khi tạo lỗi hoặc sửa cấu hình: chốt đúng interface/path, lưu baseline, phương án phục hồi và console quản trị độc lập; xác nhận với người vận hành trước khi làm gián đoạn. Không thử hai lỗi đồng thời trong một ca lỗi đơn.
4. Mỗi test lưu Run ID, Test ID, giờ UTC+7, phiên bản, nguồn/đích, baseline, tác động, kỳ vọng, kết quả, phục hồi, log/ảnh và PASS/FAIL/PENDING. Chỉ đổi dấu kiểm khi có minh chứng.
5. Không commit mật khẩu, API token, private key WireGuard, session token, credentials.json hoặc bản log chứa bí mật. Tài khoản khác cần quyền GitHub và quyền truy cập lab riêng nếu muốn thao tác; repo không tự cấp quyền đó.

Nguồn: https://github.com/hippozee/DoAn-EVE-NG ; docs/TEST_PLAN.md (đối chiếu 21/12), biên bản 13/11, báo cáo hoàn thiện Chương 5 và Phụ lục A.
