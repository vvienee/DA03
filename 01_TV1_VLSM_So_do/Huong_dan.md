# TV1 · VLSM, sơ đồ và báo cáo

**Đầu ra** gồm hai bảng địa chỉ đã điền XX, `Lab_Khung.pkt`, ảnh cổng module trên ba router, phần Part 1 và báo cáo PDF tổng hợp.

## 1. Chốt địa chỉ và giải thích VLSM

1. Lấy ba chữ số cuối từ [Thông tin nhóm](../00_Dung_chung/Thong_tin_nhom.txt), mỗi MSSV lấy một chữ số. Ghi phép cộng và block `192.168.XX.0/24` ở đầu báo cáo.
2. Trong [VLSM.csv](../00_Dung_chung/VLSM.csv) và [Dia_chi_thiet_bi.csv](../00_Dung_chung/Dia_chi_thiet_bi.csv), thay chuỗi `192.168.X.` bằng tiền tố thật của nhóm.
3. Xác định số bit host nhỏ nhất `h` sao cho `2^h − 2 ≥ N`. Đổi sang prefix bằng `32 − h` và cấp block theo thứ tự giảm dần của nhu cầu host.
4. Kiểm từng block. Octet cuối của network phải chia hết cho kích thước block. Broadcast bằng network cộng kích thước block trừ 1. Network kế tiếp phải nằm sau broadcast đã cấp.

| Subnet | Host cần | Với ít hơn 1 bit host | Host dùng được | Prefix | Octet cuối network–broadcast |
|---|---:|---:|---:|---|---|
| Sales | 100 | 62 | 126 | /25 | 0–127 |
| Marketing | 50 | 30 | 62 | /26 | 128–191 |
| IT | 25 | 14 | 30 | /27 | 192–223 |
| HR | 12 | 6 | 14 | /28 | 224–239 |
| Server | 5 | 2 | 6 | /29 | 240–247 |
| R1–R2 | 2 | 0 | 2 | /30 | 248–251 |
| R2–R3 | 2 | 0 | 2 | /30 | 252–255 |

Ví dụ cách trình bày Sales. Sáu bit host chỉ cho `2^6 − 2 = 62` host. Bảy bit cho `2^7 − 2 = 126` host, nên chọn `/25` với mask `255.255.255.128`. Dải host kết thúc ở octet 126, broadcast là 127 và block Marketing bắt đầu ở 128. Viết phép tính tương tự cho các dòng còn lại, ghi địa chỉ đủ bốn octet trong bảng báo cáo. Tổng kích thước bảy block là 256 địa chỉ.

### Kiểm địa chỉ thiết bị

- Gateway LAN dùng `network + 1`. PC tĩnh dùng `network + 10` hoặc `network + 11` theo thứ tự. Hai server dùng `network + 2` và `network + 3`.
- Trên mỗi link `/30`, router có số nhỏ hơn nhận IP host nhỏ hơn. Cột gateway của link point-to-point để trống hoặc ghi dấu gạch.
- So hai bảng theo từng subnet. Mọi IP thiết bị phải thuộc dải host và các IP trên cùng subnet phải duy nhất.

## 2. Tạo sơ đồ trong Packet Tracer

1. Vào **Logical Workspace**. Kéo vào 3 router Cisco 2811, 5 switch Cisco 2960, 6 PC và 2 server. Bố trí R1 bên trái với Sales/IT, R2 ở giữa với Server LAN, R3 bên phải với Marketing/HR.
2. Trên mỗi router, mở **Physical**, tắt nguồn, gắn **NM-1FE-TX** vào khe NM, bật nguồn và chờ router khởi động. Mở **CLI**, vào chế độ `enable`, chạy `show ip interface brief`; chụp dòng có `FastEthernet1/0`. Lưu ảnh vào `Anh/` theo từng router.
3. Đặt tên hiển thị theo bảng nối. TV2 sẽ cấu hình hostname IOS cùng tên trên router và switch. Nếu phải dùng module khác loại được đề cho phép, ghi tên module và cổng thực tế vào báo cáo, báo TV2 trước khi cấu hình.
4. Mở **Connections**. Chọn đúng loại cáp ở cột cuối. Nhấp lần lượt thiết bị đầu và thiết bị cuối, chọn đúng cổng ở mỗi đầu.

| Khu vực | Đầu 1 | Đầu 2 | Cáp |
|---|---|---|---|
| Sales | R1 Fa0/0 | SW1 Fa0/24 | Copper Straight-Through |
| IT | R1 Fa1/0 | SW2 Fa0/24 | Copper Straight-Through |
| Link R1–R2 | R1 Fa0/1 | R2 Fa0/0 | Copper Cross-Over |
| Link R2–R3 | R2 Fa0/1 | R3 Fa0/1 | Copper Cross-Over |
| Server | R2 Fa1/0 | SW5 Fa0/24 | Copper Straight-Through |
| Marketing | R3 Fa0/0 | SW3 Fa0/24 | Copper Straight-Through |
| HR | R3 Fa1/0 | SW4 Fa0/24 | Copper Straight-Through |
| Sales | SW1 Fa0/1 | PC-S1 Fa0 | Copper Straight-Through |
| Sales | SW1 Fa0/2 | PC-S2 Fa0 | Copper Straight-Through |
| IT | SW2 Fa0/1 | PC-IT1 Fa0 | Copper Straight-Through |
| Marketing | SW3 Fa0/1 | PC-M1 Fa0 | Copper Straight-Through |
| Marketing | SW3 Fa0/2 | PC-M2 Fa0 | Copper Straight-Through |
| HR | SW4 Fa0/1 | PC-HR1 Fa0 | Copper Straight-Through |
| Server | SW5 Fa0/1 | DHCP-DNS Fa0 | Copper Straight-Through |
| Server | SW5 Fa0/2 | WEB Fa0 | Copper Straight-Through |

## 3. Gắn nhãn và bàn giao sơ đồ

- Dùng **Place Note** (phím **N**) để đặt bảy nhãn network/prefix gần đúng vùng. Ví dụ `Sales · 192.168.X.0/25`. Có thể dùng **Draw Rectangle** để khoanh từng LAN.
- Cạnh mỗi đầu nối router, ghi tên cổng và IP. Ví dụ `R1 Fa0/0 · 192.168.X.1`. Kiểm đủ 9 cổng.
- Ghi IP tĩnh ban đầu cạnh 6 PC và IP tĩnh của 2 server. TV2 cập nhật sáu nhãn PC bằng IP DHCP thực tế sau Part 2.
- Lưu [thư mục dùng chung](../00_Dung_chung/) với tên `Lab_Khung.pkt`. Đóng rồi mở lại file để kiểm đủ nhãn và thiết bị. Gửi TV2 vị trí file và hai bảng CSV đã chốt.
- Khi nhận ảnh cuối từ TV2, dùng ảnh toàn sơ đồ trong báo cáo. Thêm ảnh zoom từng vùng nếu chữ nhỏ; khoanh vùng hoặc đánh dấu đúng nhãn cần kiểm.

## 4. Ghép và kiểm báo cáo

| Vị trí | Nội dung cần ghép |
|---|---|
| Trang đầu | MSSV, họ tên, đóng góp từng người; tổng 100%; khớp với `index.html` trong mạng cuối |
| Part 1 | Phép tính XX, phép tính số bit host cho bảy subnet, bảng network/mask/host range/broadcast/gateway, chứng minh không chồng lấn, sơ đồ cuối và ảnh cổng module |
| Part 2 | Lệnh đã dùng, 3 ảnh cổng router, 3 ảnh bảng route, bảng ping, cấu hình và kiểm thử ba dịch vụ trên bốn LAN, 5 câu hỏi có bằng chứng |
| Part 3 | Bảng IP/MAC đã ghi, kịch bản A và các bảng B/C, 7 câu hỏi; kết luận dẫn đến ô cụ thể trong bảng |

Đặt tên ảnh và chú thích theo mục báo cáo. Mỗi ảnh có đánh dấu trường chứng minh nhận xét, ví dụ cột `Status/Protocol`, route đến `/30`, `giaddr`, `Destination MAC` hoặc `TTL`. Xuất `Report.pdf`, mở PDF kiểm chữ và ảnh ở kích thước đọc thực tế, sau đó lưu theo [quy cách nộp](../04_Nop/Cach_dong_goi.md).
