# Kế hoạch kiểm thử và thu minh chứng

Trạng thái áp dụng cho từng phạm vi và nguồn bằng chứng. Với ca chưa có log định lượng hoặc có kết quả từ bản lab cũ, giữ đúng giới hạn ghi ở từng dòng.

## Chuẩn bị

- Đối chiếu interface thực tế bằng ip -br a, ip route, OSPF và topology hiện tại.
- Dùng console EVE-NG sẵn sàng để phục hồi trước thử nghiệm làm gián đoạn.
- Lưu bản cấu hình trước thử, đánh dấu thời gian và múi giờ.
- Chỉ thay đổi một yếu tố mỗi lần. Không làm gián đoạn phiên truy cập quản trị duy nhất.
- Thu baseline khỏe; với kiểm thử AI cần mô hình đã học và tập đánh giá tách thời gian.
- Không giảm MIN_SAMPLES chỉ để hiển thị nhãn AI.

## Ma trận

| ID | Tình huống | Cách quan sát và tiêu chí | Trạng thái |
|---|---|---|---|
| T01 | OSPF bình thường | Neighbor Full; tuyến và next-hop phù hợp từng node | Có snapshot cũ; cần tái kiểm tra |
| T02 | ICMP HQ/BR1/BR2 | Giá trị mới, ping=1; ghi loss và RTT | Đã thấy ảnh 09/11; chưa có chuỗi CSV |
| T03 | BR1↔BR2 ưu tiên wg0 | ip route get và traceroute/traffic tại hai đầu; route qua wg0 | Có route snapshot; chưa đủ phép đo lưu lượng |
| T04 | Xác nhận tunnel | wg show có handshake mới và counters tăng khi truyền thử | Chưa có minh chứng trong bộ docs |
| T05 | Mất đường hầm WireGuard BR1–BR2 | Giữ hai WAN tới HQ. Từ đầu cuối BR1↔BR2 ghi next-hop, gói mất và thời gian phục hồi qua HQ | Chờ phép thử có log riêng |
| T06 | Khôi phục đường hầm BR1–BR2 | Phục hồi thay đổi T05. Kiểm tra peer, tuyến qua wg0 và kết nối đầu cuối | Chờ phép thử có log riêng |
| T07 | Phân quyền mở kết nối mới | Trên cùng dịch vụ đang chạy, thử từ nguồn được phép và nguồn bị hạn chế. Lưu nguồn/đích/cổng, phản hồi và bộ đếm trước/sau | [Biên bản 13/11](../Bien_ban_kiem_thu_EVE_NG.md) ghi bộ đếm tăng cho BR2→BR1 và BR1→SERVER-HQ. Chờ ruleset, ma trận và ca đối chứng được phép. |
| T08 | QoS theo IP nguồn về LAN HQ | Giữ hai luồng UDP đồng thời, chung điểm nghẽn HQ. So 5/5 với 7/3 theo cùng chiều, thời lượng và tải gửi. Ghi throughput đầu nhận và bộ đếm lớp | [Biên bản 13/11](../Bien_ban_kiem_thu_EVE_NG.md) có tải hữu ích BR1/BR2 4,792/4,786 và 6,761/2,897 Mbit/s. Chờ script/unit và log gốc để lặp. |
| T09 | AI đủ mẫu bình thường | Mỗi host đủ mẫu, có điểm mô hình, ghi tỷ lệ cảnh báo nhầm trên tập khỏe | Đã đủ mẫu/có score; chưa đo cảnh báo nhầm |
| T10 | RTT tăng có kiểm soát | Gây độ trễ trên đúng đường Zabbix đo; lưu thời điểm, RTT và score trước/trong/sau | Đạt chức năng trong một lần thử BR1 ngày 10/11; xem [kết quả](tests/T10_RTT_BR1_2026-11-10.md), chưa đánh giá độ chính xác |
| T11 | Mất gói một phần | Thử trên đường Zabbix đo, đối chiếu loss, trạng thái 2 và trở về trạng thái nền | Ca cục bộ giả lập 25% loss đã có kết quả. Chờ log từ lab tới dashboard. |
| T12 | Mất kết nối | Ping mới bằng 0 và báo quy tắc mất kết nối; phân biệt lỗi thu thập | Đạt nhánh ICMP và chuỗi 0→3→0 trong một lần thử BR1 10/11; [kết quả](tests/T12_ICMP_BR1_2026-11-10.md), không phải phát hiện ML hoặc OSPF failover |
| T13 | Dữ liệu cũ, thiếu item hoặc lỗi truy vấn | So trạng thái lỗi của bộ phân tích với giá trị mới trên dashboard, rồi xác nhận phục hồi | Ca cục bộ kiểm tra logic đầu ra. Chờ xác minh từ SERVER-ZABBIX tới dashboard trong lab. |
| T14 | Gửi báo cáo/dashboard RTT | Đối chiếu sender, ai.report và ai.state/ai.rtt/ai.loss theo ba router, kiểm timestamp trên widget | Nhật ký phiên T10 ghi 10 giá trị mỗi batch. So log/dashboard sau nhập bản lab chốt. |
| T15 | Tự khởi động | Sau reboot có timer và báo cáo mới; không nhập mật khẩu thủ công | Đạt chức năng sau một lần reboot SERVER-ZABBIX ngày 10/11; [kết quả và giới hạn](tests/T15_REBOOT_2026-11-10.md) |

| WAN-BR1 | Ngắt rồi khôi phục WAN trực tiếp BR1–HQ | Từ máy trạm BR1 tới đích HQ được cấp quyền, xác nhận đi qua BR2 khi lỗi và trở lại đường chính sau phục hồi | [Biên bản](../Bien_ban_kiem_thu_EVE_NG.md) xác nhận định tính. Chờ số đo từng lượt. |
| WAN-BR2 | Ngắt rồi khôi phục WAN trực tiếp BR2–HQ | Cùng phép đo từ máy trạm BR2, tuyến dự phòng qua BR1 | [Biên bản](../Bien_ban_kiem_thu_EVE_NG.md) xác nhận định tính. Chờ số đo từng lượt. |
| IDS-CSV | Random Forest từ CSV CICIDS2017 | Giữ thứ Sáu cho kiểm thử. Đối chiếu ma trận theo ngày và hai chỉ số gửi Zabbix | [Biên bản 25/11](tests/Flow_IDS_CICIDS2017_2026-11-25.md) có kết quả. Chờ mã, CSV và log để huấn luyện lại. |
| IDS-LAB | Luồng phòng lab có nhãn tới dashboard | Kiểm tra đủ năm đặc trưng, đơn vị và chiều, số luồng tương thích, ma trận nhầm lẫn và thời điểm hiển thị | Chờ nguồn luồng và kiểm thử đầu cuối. |

### Cách tính gián đoạn WAN

Lấy timestamp trên cùng đồng hồ của máy đo cho gói thành công cuối trước gián đoạn và gói thành công đầu trong chuỗi ổn định sau chuyển tuyến. Chênh lệch hai mốc là khoảng trống quan sát theo chu kỳ phát gói. Ghi riêng số sequence không có phản hồi trong cửa sổ mất WAN. Nếu không mất gói trong lượt đo, ghi 0 và độ phân giải của chu kỳ phát. Đối chiếu next-hop trước, trong và sau với log thời điểm ngắt/gắn lại. Tách kết quả failover và failback, ghi từng lượt trước khi tổng hợp.

`run_id,test_id,src,dst,interval_ms,event_at,last_ok_at,first_stable_ok_at,lost_packets,gap_ms,next_hop_before,next_hop_during,next_hop_after,evidence_path`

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
