# Kế hoạch kiểm thử và thu minh chứng

Đây là kế hoạch kèm trạng thái minh chứng. T10, T12 và T15 đã có kết quả chức năng được liên kết trong bảng; các hàng còn chờ không được coi là đã đạt. Snapshot route và một giá trị ping không thay thế phép thử có thời gian, điều kiện và log.

## Chuẩn bị

- Đối chiếu interface thực tế bằng ip -br a, ip route, OSPF và topology hiện tại.
- Dùng console EVE-NG sẵn sàng để phục hồi trước thử nghiệm làm gián đoạn.
- Lưu bản cấu hình trước thử, đánh dấu thời gian và múi giờ.
- Chỉ thay đổi một yếu tố mỗi lần. Không làm gián đoạn phiên truy cập quản trị duy nhất.
- Thu baseline khỏe; với kiểm thử AI cần mô hình đã học và tập đánh giá tách thời gian.
- Không giảm MIN_SAMPLES chỉ để hiển thị nhãn AI.

## Đối chiếu topology HQ–BR1–BR2 (21/12/2026)

- **Nguồn thiết kế:** [DoAn_HQ_BR1_BR2.unl](../DoAn_HQ_BR1_BR2.unl) trên nhánh `main` (blob `f71135a561fb27bb4e619f079211948b963e6f31`). Kiểm tra cây thư mục nhánh `main` tại thời điểm đối chiếu chỉ thấy một file `.unl` này.
- **Minh chứng thực tế:** ảnh toàn cảnh EVE-NG Legacy do người vận hành cung cấp ngày 21/12/2026 (đồng hồ trong ảnh 16:04, giờ Việt Nam), có tên thiết bị, network và nhãn cổng; ảnh được cung cấp trong phiên trao đổi, chưa lưu trong repo. Chưa truy cập trực tiếp được console hoặc export XML của lab hiện tại.
- **Kết luận:** TOPO-01 = MISMATCH (bản lab mở rộng so với XML); TOPO-02 = PARTIAL MATCH (WAN và kết nối server khớp về endpoint, LAN khác); TOPO-03 = PARTIAL/PENDING (đã có ảnh topology; còn thiếu export và kết quả đọc trạng thái runtime). Không coi thay đổi thiết kế LAN là lỗi chức năng khi chưa kiểm thử.

### TOPO-01 — Danh sách thiết bị

| Thiết bị theo XML | Loại / image trong XML | Số cổng Ethernet khai báo | Cổng nối mạng trong XML | Quan sát trên ảnh 21/12 |
|---|---|---:|---|---|
| VPC | VPCS (HQ) | 1 | eth0 | Không thấy node tên VPC; HQ có SW-HQ và máy phòng ban |
| R-HQ | QEMU / linux-debian12-frr | 5 | e0, e1, e3 | MATCH tên và cổng nối mạng e0/e1/e3 |
| R-BR1 | QEMU / linux-debian12-frr | 4 | e0, e1, e3 | MATCH tên và cổng nối mạng e0/e1/e3 |
| R-BR2 | QEMU / linux-debian12-frr | 4 | e0, e1, e3 | MATCH tên và cổng nối mạng e0/e1/e3 |
| VPC-BR1 | VPCS | 1 | eth0 | Không thấy tên cũ; thấy BR1-TEST-01:eth0 nối Net-BR1 |
| VPC-BR2 | VPCS | 1 | eth0 | Không thấy tên cũ; thấy BR2-TEST-01:eth0 nối Net-BR2 |
| SERVER-HQ | QEMU / linux-debian12-frr | 2 | e0, e1 | MATCH tên và cổng nối mạng e0/e1 |
| SERVER-ZABBIX | QEMU / linux-debian12-zabbix | 2 | e0, e1 | MATCH tên và cổng nối mạng e0/e1 |

**Tổng theo XML:** 8 node (3 router, 3 VPCS, 2 server), 7 network, 16 interface có `network_id`. R-HQ có e2/e4 và R-BR1/R-BR2 có e2 không xuất hiện trong interface nối mạng của XML. **Tổng quan sát trên ảnh:** 24 node (3 router, 2 server, 3 node tên SW, 2 máy TEST và 14 máy phòng ban), 39 cổng endpoint có đường nối, 12 cloud network hiển thị và 2 đường nối router trực tiếp. Tăng 16 node và 23 cổng có kết nối quan sát được. Không thể xác nhận template/image, số NIC cấp phát hoặc danh tính node (ID/UUID) bằng ảnh; không khẳng định các máy TEST là VPC cũ đã đổi tên.

| Thiết bị chỉ thấy trong ảnh | Cổng nối quan sát được |
|---|---|
| SW-HQ | e0, e3, e5 |
| SW-BR1 | e0, e1, e2, e3 |
| SW-BR2 | e0, e1, e2 |
| BR1-TEST-01, BR2-TEST-01 | eth0 trên mỗi máy |
| HQ-IT-01, HQ-IT-02, HQ-NV-01, HQ-NV-02 | eth0 trên mỗi máy |
| BR1-KD-01, BR1-KD-02, BR1-KT-01, BR1-KT-02, BR1-KTH-01, BR1-KTH-02 | eth0 trên mỗi máy |
| BR2-KD-01, BR2-KD-02, BR2-KHO-01, BR2-KHO-02 | eth0 trên mỗi máy |

### TOPO-02 — Đối chiếu liên kết và cổng

| Network ID trong XML | Tên / loại trong XML | Endpoint theo XML | Endpoint quan sát trên ảnh | Kết quả |
|---|---|---|---|---|
| 1 | Net-R-BR1iface_1 / bridge (ẩn) | R-HQ:e1 ↔ R-BR1:e1 | R-HQ:e1 ↔ R-BR1:e1 | MATCH endpoint |
| 3 | Net-R-HQiface_3 / bridge (ẩn) | R-HQ:e3 ↔ R-BR2:e1 | R-HQ:e3 ↔ R-BR2:e1 | MATCH endpoint |
| 5 | Net- HQ / bridge | R-HQ:e0; VPC:eth0; SERVER-HQ:e0; SERVER-ZABBIX:e0 | Net-HQ: R-HQ:e0; SERVER-HQ:e0; SERVER-ZABBIX:e0; SW-HQ:e0 | MISMATCH: SW-HQ thay vị trí kết nối VPC |
| 6 | Net- BR1 / bridge | R-BR1:e0; VPC-BR1:eth0 | Net-BR1: R-BR1:e0; BR1-TEST-01:eth0; SW-BR1:e0 | MISMATCH: tên máy test và bổ sung SW |
| 7 | Net -BR2 / bridge | R-BR2:e0; VPC-BR2:eth0 | Net-BR2: R-BR2:e0; BR2-TEST-01:eth0; SW-BR2:e0 | MISMATCH: tên máy test và bổ sung SW |
| 8 | Net-Internet / pnet0 | SERVER-HQ:e1; SERVER-ZABBIX:e1 | Net-Internet: SERVER-HQ:e1; SERVER-ZABBIX:e1 | MATCH endpoint |
| 9 | Net-ISP / bridge | R-BR1:e3 ↔ R-BR2:e3 | Net-ISP: R-BR1:e3; R-BR2:e3 | MATCH endpoint |

Các ID network, loại bridge/pnet0 hiện tại chỉ có thể xác nhận sau khi export lab. Các kết luận MATCH ở trên chỉ áp dụng cho nhãn cổng và endpoint trong sơ đồ; không chứng minh link đang up, OSPF, WireGuard hoặc forwarding.

#### LAN phòng ban bổ sung — chưa có trong XML

| Site | Network label quan sát | Cổng node SW | Hai máy trạm và cổng |
|---|---|---|---|
| HQ | VLAN11-IT | SW-HQ:e3 | HQ-IT-01:eth0; HQ-IT-02:eth0 |
| HQ | VLAN12-NV | SW-HQ:e5 | HQ-NV-01:eth0; HQ-NV-02:eth0 |
| BR1 | VLAN21-KD | SW-BR1:e1 | BR1-KD-01:eth0; BR1-KD-02:eth0 |
| BR1 | VLAN22-KT | SW-BR1:e2 | BR1-KT-01:eth0; BR1-KT-02:eth0 |
| BR1 | VLAN23-KTH | SW-BR1:e3 | BR1-KTH-01:eth0; BR1-KTH-02:eth0 |
| BR2 | VLAN31-KD | SW-BR2:e1 | BR2-KD-01:eth0; BR2-KD-02:eth0 |
| BR2 | VLAN32-KHO | SW-BR2:e2 | BR2-KHO-01:eth0; BR2-KHO-02:eth0 |

Tên network gợi ý phân đoạn VLAN, nhưng chưa chứng minh VLAN tagging, access/trunk, PVID, gateway, subnet hay cách định tuyến liên VLAN.

### TOPO-03 — Minh chứng cần thu và đồng bộ

- [x] Quan sát ảnh toàn cảnh topology có nhãn thiết bị và cổng (21/12/2026); so sánh endpoint nhìn thấy và ghi MATCH/MISMATCH.
- [ ] Export lab hiện tại (.unl hoặc ZIP) để xác minh ID/UUID, image, template, cấu hình NIC, loại và ID network (kể cả network ẩn); đồng bộ file nguồn sau khi kiểm tra và có bản backup.
- [ ] Kiểm tra trạng thái node và mapping cổng EVE sang interface Linux bằng thông tin NIC/MAC, `ip -br link`, `ip -br a`; không suy đoán tên ensX từ thứ tự EVE.
- [ ] Trên các node SW, xác minh cơ chế chuyển mạch thực tế (nếu Linux bridge, dùng `bridge link`, `bridge vlan show`; nếu router/L3 thì thu địa chỉ và bảng định tuyến). Đối chiếu gateway/subnet, VLAN/tagged/untagged và chính sách liên phòng ban theo cấu hình.
- [ ] Thu `ip route`, `vtysh -c "show ip ospf neighbor"` và `wg show` ở node liên quan; chưa thay đổi cấu hình trong bước đối chiếu.
- [ ] Bổ sung test ping giữa 2 máy cùng phòng ban, ping gateway, kiểm tra cho phép/chặn liên phòng ban và liên site từ đúng máy trạm, ghi địa chỉ nguồn/đích và kết quả thực tế. Chỉ đánh dấu PASS khi có bằng chứng và ma trận quyền.
- [ ] Gắn minh chứng export/log/screenshot đã loại bỏ thông tin cá nhân vào repo; cập nhật T01–T04 và T07 nếu đủ dữ liệu theo từng tiêu chí.

Không thay đổi trạng thái các lần thử T01–T15 đã ghi nhận trước đó khi chưa thu được minh chứng mới.

## Ma trận

| ID | Tình huống | Cách quan sát và tiêu chí | Trạng thái |
|---|---|---|---|
| T01 | OSPF bình thường | Neighbor Full; tuyến và next-hop phù hợp từng node | Có snapshot cũ; cần tái kiểm tra |
| T02 | ICMP HQ/BR1/BR2 | Giá trị mới, ping=1; ghi loss và RTT | Đã thấy ảnh 09/11; chưa có chuỗi CSV |
| T03 | BR1↔BR2 ưu tiên wg0 | ip route get và traceroute/traffic tại hai đầu; route qua wg0 | Có route snapshot; chưa đủ phép đo lưu lượng |
| T04 | Xác nhận tunnel | wg show có handshake mới và counters tăng khi truyền thử | Chưa có minh chứng trong bộ docs |
| T05 | Mất đường trực tiếp BR1–BR2 | Tạo lỗi có kiểm soát sau khi xác định interface; ghi next-hop trước/sau, packet loss, thời gian phục hồi qua HQ | Đạt giữa hai gateway qua HQ, 244/244 phản hồi. Xem [biên bản 22/12](tests/FAILOVER_2026-12-22.md). |
| T06 | Phục hồi đường trực tiếp | Hoàn tác chính thay đổi T05; route quay lại như thiết kế, traffic ổn định | Đạt, tuyến trở lại wg0 và mỗi router có 2 láng giềng Full. Xem [biên bản 22/12](tests/FAILOVER_2026-12-22.md). |
| T07 | Chính sách BR→HQ | Từ máy thuộc LAN chi nhánh, thử đúng dịch vụ cho phép/bị chặn; ghi firewall counters | Chờ ruleset và ma trận quyền |
| T08 | QoS khi có tải | Hai luồng cạnh tranh có nhãn/DSCP rõ; đo throughput, RTT, loss trước/sau | [Đã đo UDP 5/5 và 7/3 ngày 13/11](../Bien_ban_kiem_thu_EVE_NG.md). Còn thiếu lần đo lại kèm log iPerf và bộ đếm từng lớp |
| T09 | AI đủ mẫu bình thường | Mỗi host đủ mẫu, có điểm mô hình, ghi tỷ lệ cảnh báo nhầm trên tập khỏe | Đã đủ mẫu/có score; chưa đo cảnh báo nhầm |
| T10 | RTT tăng có kiểm soát | Gây độ trễ trên đúng đường Zabbix đo; lưu thời điểm, RTT và score trước/trong/sau | Đạt chức năng trong một lần thử BR1 ngày 10/11; xem [kết quả](tests/T10_RTT_BR1_2026-11-10.md), chưa đánh giá độ chính xác |
| T11 | Mất gói | Gây loss có kiểm soát trên đường đo; kiểm tra nhánh quy tắc, không gọi là phát hiện ML | Chờ |
| T12 | Mất kết nối | Ping mới bằng 0 và báo quy tắc mất kết nối; phân biệt lỗi thu thập | Đạt nhánh ICMP và chuỗi 0→3→0 trong một lần thử BR1 10/11; [kết quả](tests/T12_ICMP_BR1_2026-11-10.md), không phải phát hiện ML hoặc OSPF failover |
| T13 | Dữ liệu cũ/API lỗi | Phải báo lỗi hoặc dữ liệu cũ, không hiển thị kết luận khỏe | Chờ |
| T14 | Gửi báo cáo/dashboard | zabbix_sender nhận đủ một giá trị; widget có timestamp/nội dung mới | Đã xác nhận gửi thật và widget AI Network Analysis |
| T15 | Tự khởi động | Sau reboot có timer và báo cáo mới; không nhập mật khẩu thủ công | Đạt chức năng sau một lần reboot SERVER-ZABBIX ngày 10/11; [kết quả và giới hạn](tests/T15_REBOOT_2026-11-10.md) |

## Lệnh đọc cấu hình và trạng thái

Trên router Linux/FRR:

```bash
ip -br a
ip route
vtysh -c "show ip ospf neighbor"
vtysh -c "show ip route"
vtysh -c "show running-config"
```

Trên BR1/BR2 khi có WireGuard:

```bash
wg show
```

Xuất ip route get cho một đích LAN phù hợp để biết đường đi thực tế. Muốn kết luận lưu lượng máy trạm đi đường nào phải đo từ đúng máy/địa chỉ nguồn, không chỉ từ router.

Chỉ bổ sung lệnh gây lỗi sau khi đã chốt interface, chiều lưu lượng và lệnh phục hồi tương ứng. Không dùng tên ens4/ens6 từ snapshot để tắt ngay một cổng đang quản trị.

## Mẫu ghi kết quả cho mỗi lần thử

| Trường | Nội dung cần ghi |
|---|---|
| Run ID / Test ID | Ví dụ RUN-YYYYMMDD-01 / T10 |
| Topology và cấu hình | Commit nguồn, khác biệt so với lab, phiên bản |
| Thời gian | Thời điểm bắt đầu/kết thúc, UTC hoặc +07:00 nhất quán |
| Điểm đo | Máy nguồn, máy đích, đường Zabbix thực sự đi qua |
| Baseline | Khoảng thời gian, số mẫu, phân bố RTT/loss |
| Tác động | Thay đổi chính xác, thời điểm áp dụng |
| Kỳ vọng | Viết trước khi quan sát kết quả |
| Kết quả | Route, ping/loss, score, trạng thái, timestamp |
| Phục hồi | Thay đổi hoàn tác, kiểm tra sau phục hồi |
| Bằng chứng | Đường dẫn ảnh/log/CSV và mô tả |
| Đạt/không đạt | Nêu tiêu chí và hạn chế |

Cột CSV đề xuất: run_id,test_id,timestamp,host,ping,loss_pct,rtt_ms,ai_label,decision_score,ground_truth,phase,model_id.

## Đánh giá AI

Gắn nhãn thực nghiệm độc lập với kết quả mô hình. Tách dữ liệu học và đánh giá theo thời gian, không để sự cố đánh giá lọt vào baseline. Với mẫu đủ căn cứ, báo cáo TP/FP/TN/FN, precision/recall/F1, tỷ lệ cảnh báo nhầm và độ trễ phát hiện. Khi mẫu ít, trình bày số đếm và phạm vi thí nghiệm; không tuyên bố tổng quát hóa cho mạng doanh nghiệp.

Không gộp T11/T12 là bằng chứng độ chính xác Isolation Forest vì hai nhánh đó sử dụng quy tắc.
