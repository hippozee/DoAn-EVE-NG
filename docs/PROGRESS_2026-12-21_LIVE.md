# Tiến độ kiểm thử thực tế — EVE-NG

**Run ID:** LIVE-2026-12-21-01 · **Ngày:** 21/12/2026, khoảng 17 giờ (UTC+7)  
**Phạm vi:** lab đang chạy, console trực tiếp qua Chrome. Đọc cấu hình, ping ngắn và thử rồi sửa route VLAN IT tại SERVER-HQ theo xác nhận của người vận hành; không sửa firewall/default route, không gây lỗi WAN, không reboot.  
Checklist gốc: [Markdown](CHECKLIST_BAN_GIAO_2026-12-21.md) · [Word](Checklist_ban_giao_DoAn_EVE_NG.docx).

## Kết quả đã quan sát

| Mục | Kết quả màn hình console | Trạng thái |
|---|---|---|
| B2 — IP/gateway và VLAN | HQ-IT-01 dùng .11/24, gateway .1; máy thứ hai của cả 7 VLAN dùng .51/24, gateway .1. Ba router có các subinterface phòng ban UP. Ba switch Linux bridge xác nhận các VLAN tagged và PVID/untagged như bảng dưới. | PASS cấu hình VLAN đã quan sát; lỗi route hồi đáp VLAN IT tại SERVER-HQ đã sửa |
| B3 — cùng VLAN | Từ máy .51 sang .11 tại VLAN 11, 12, 21, 22, 23, 31, 32: từng ca 2/2 gói nhận, tổng 14/14, RTT quan sát 0,133–0,927 ms. | PASS phạm vi 7 VLAN |
| B3 — từ R-HQ | Nguồn 10.10.11.1 tới 14 máy .11/.51 trong 7 VLAN: mỗi đích 2/2, tổng 28/28 gói, 0% loss. | PASS phạm vi thử |
| B3 — gateway/liên VLAN/liên site | HQ-IT-01 → gateway: 3/3; → BR1-KD-01, BR2-KHO-01, HQ-NV-01: mỗi ca 2/2; BR1-KD-02 → BR2-KHO-02: 2/2. | PASS ICMP các ca thử; không thay thế ma trận firewall |
| B4 — OSPF và WireGuard | Mỗi router có 2 neighbor FULL (3 liên kết adjacency); BR1 và BR2 chọn wg0 cho mạng đối diện; handshake mới 28–29 giây; BR1 ping BR2 5/5, RTT trung bình 2,441 ms, bộ đếm RX/TX wg0 tăng 992 byte mỗi chiều trong khoảng đo. | PASS baseline; failover là ca riêng |
| C1 — QoS | hq-qos.service active; HTB tổng 10 Mbit/s, hai lớp 7 và 3 Mbit/s, ceil 10 Mbit/s. | MỘT PHẦN; chưa đo iPerf đồng thời và counters theo lớp |
| D1 — Zabbix/AI | Zabbix Server, MariaDB, Apache2 active; agent chạy; network-ai-check.timer enabled, thực thi gần nhất thành công (oneshot service inactive là bình thường sau khi chạy xong); publisher processed 10, failed 0, total 10; log HQ/BR1/BR2 state=0, loss=0%, RTT 1,086 ms, score 0,0879. | PASS dashboard/publisher hiện tại; tiếp tục đối chiếu chi tiết host/item/history độc lập |
| E1 — Flow IDS | Thư mục triển khai có flow_ids.py và model.joblib; mã hiện tại khai báo 5 đặc trưng: duration, fwd/bwd packets, fwd/bwd bytes. | MỘT PHẦN; chưa xác nhận pipeline tích hợp 48 đặc trưng |

Ghi chú địa chỉ: mạng VLAN v dùng 10.10.v.0/24, gateway .1, hai máy thử .11 và .51. Các địa chỉ .12 từng được thăm dò không phải đích hợp lệ theo cách đặt IP đã xác nhận; không tính vào chỉ số mất gói thiết bị thật. Các lượt ping ngắn chỉ chứng minh reachability, không chứng minh SLA hoặc hiệu năng dài hạn. Các kết quả trên là ghi nhận từ console, chưa có bộ ảnh/log thô lưu kèm.

## VLAN và firewall, lỗi phát hiện

| Switch | Uplink (PVID untagged / VLAN tagged) | Access PVID untagged |
|---|---|---|
| SW-HQ | ens3: 10 / 11,12 | ens4,ens5: 10; ens6,ens7: 11; ens8,ens9: 12 |
| SW-BR1 | ens3: 20 / 21,22,23 | ens4: 21; ens5: 22; ens6: 23 |
| SW-BR2 | ens3: 30 / 31,32 | ens4: 31; ens5: 32 |

- B7: ca BR2-KHO-02 → BR1-KT-01 timeout 2/2, DROP counter 0→2 (168 byte); HQ-NV-02 → HQ-IT-01 nhận ICMP administratively prohibited 2/2, REJECT counter 0→2 (168 byte). BR1-KD-02 và BR2-KHO-02 → SERVER-HQ 10.10.10.101 timeout 2/2 mỗi nguồn, DROP counter tương ứng 0→2 mỗi quy tắc. Các ca chặn được xác nhận; chưa kiểm thử toàn bộ dịch vụ.
- Phát hiện ban đầu (đã xử lý VLAN IT): HQ-IT-01 → SERVER-HQ 10.10.10.101 timeout 2/2. SERVER-HQ ping gateway lab 10.10.10.1 2/2, ICMP không bị tắt, INPUT policy ACCEPT; `ip route get` xác nhận thiếu route VLAN11 (và các mạng phòng ban BR1/BR2 đã thăm dò), trả lời đi qua default route ngoài lab. Đã xử lý route VLAN IT sau thử nghiệm xác nhận nguyên nhân. Không thêm các tuyến VLAN khác khi chưa đối chiếu ma trận quyền. Không công bố địa chỉ quản trị hoặc gateway mạng ngoài lab.

## Xác minh và sửa route SERVER-HQ (17:26–17:31 UTC+7)

- Baseline: SERVER-HQ → gateway lab 2/2; HQ-IT-01 → SERVER-HQ 0/2. Đã thêm route tạm VLAN11 qua router HQ, kiểm tra hai chiều đều 2/2 rồi tự động xóa tuyến. Bảng tuyến trước/sau khớp (`ROUTE_BASELINE_RESTORED`).
- Sau khi người vận hành đồng ý sửa lâu dài: sao lưu tệp 10-ens3.network, drop-in hiện hữu và bảng route trên chính SERVER-HQ; bổ sung riêng tệp `/etc/systemd/network/10-ens3.network.d/60-vlan11-route.conf`:
  ```ini
  [Route]
  Destination=10.10.11.0/24
  Gateway=10.10.10.1
  ```
  Áp dụng runtime tuyến tương ứng qua ens3, proto static; diff bảng route chỉ thêm đúng route VLAN11, file cấu hình gốc không đổi. Chưa reboot để nghiệm thu tự nạp route từ drop-in.
- Kiểm thử sau sửa: HQ-IT-01 → SERVER-HQ 5/5 (RTT 1,092–1,798 ms); SERVER-HQ → HQ-IT-01 3/3 (RTT trung bình 1,932 ms), → HQ-IT-02 2/2 (RTT trung bình 2,478 ms). Tổng 10/10 gói; 0% loss.
- Kiểm thử hồi quy chính sách: HQ-NV-02 → SERVER-HQ bị REJECT 2/2, counter 0→2; BR1-KD-02 và BR2-KHO-02 → SERVER-HQ timeout 2/2 mỗi nguồn và counter DROP từng quy tắc 2→4. Không thay đổi firewall, default route hay cấu hình gốc. PASS phạm vi ICMP.
- Rollback nếu cần: di chuyển tệp drop-in mới ra khỏi thư mục cấu hình đến thư mục backup đã tạo, xóa tuyến runtime duy nhất `ip route del 10.10.11.0/24 via 10.10.10.1 dev ens3`; đối chiếu bảng tuyến với bản sao lưu. Không thực hiện rollback khi nghiệm thu đang đạt.

## Dashboard Zabbix (17:26 UTC+7)

- AI Network Analysis hiển thị báo cáo 17:26:14 và graph lịch sử 15 phút. HQ: ping=1, loss=0%, RTT 0,585 ms, score 0,0946, bình thường. BR1: ping=1, loss=0%, RTT 1,183 ms, score 0,0691, bình thường. BR2: ping=1, loss=0%, RTT 2,143 ms, score -0,2650, nghi ngờ bất thường RTT. Đây là quan sát tự nhiên, không có nhãn tham chiếu độc lập, không tính là đánh giá độ chính xác.
- Flow IDS dashboard mở thành công nhưng ô benchmark/lab hiển thị No data/No data found trong khung thời gian hiện tại. Mã triển khai vẫn có 5 đặc trưng; chưa chứng minh bản 48 đặc trưng chạy trực tiếp hoặc pipeline gửi liên tục.

## Tiếp tục từ đây

- [ ] B1: xuất lab 24 node, sao lưu cấu hình loại bỏ bí mật; đối chiếu UNL cũ.
- [x] B2/B4: đã đăng nhập R-BR1, R-BR2, SW-HQ, SW-BR1, SW-BR2, SERVER-HQ; xác nhận interface/bridge/VLAN, route, neighbor OSPF và wg counters. Đã xử lý lỗi route hồi đáp VLAN IT trên SERVER-HQ; kiểm tra đầy đủ IP/mask từng máy nếu làm bộ hồ sơ cấu hình.
- [ ] B3/B7: đã thử ICMP cùng VLAN, liên VLAN và liên site; đã xác nhận bốn ca chặn có counter. Ca IT→SERVER-HQ PASS sau sửa route, ba ca chặn hồi quy PASS; kiểm tra tiếp phân quyền dịch vụ; ping không tự chứng minh mọi truy cập được phép.
- [ ] B5/B6 và C1: baseline, backup, phương án rollback và xác nhận người vận hành trước khi tạo lỗi/đổi cấu hình; đo failover và iPerf.
- [ ] D1–D4: dashboard, lịch sử host/item, ca mất gói, dữ liệu cũ, đánh giá độc lập và baseline ngưỡng.
- [ ] E1–E3: kiểm tra pipeline 48 đặc trưng; giữ 5 đặc trưng hiện tại; chỉ triển khai sau khi kiểm chứng và có rollback.
- [ ] F1–F4: cập nhật báo cáo, repo, minh chứng và bảo vệ sau khi đủ dữ liệu.

Không lưu credentials, session token, private key, ảnh có bí mật hoặc địa chỉ quản trị EVE-NG lên repo công khai.
