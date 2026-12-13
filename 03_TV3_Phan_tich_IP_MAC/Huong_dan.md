# TV3 · Quan sát IP, MAC và TTL

**Đầu ra** gồm bảng IP/MAC thiết bị, dữ liệu kịch bản A/B/C, ảnh PDU Details, lời giải bảy câu Part 3 và kiểm tra gói nộp.

## 1. Chuẩn bị môi trường đo

1. Sao chép `Lab.pkt` đã chốt Part 2 vào thư mục TV3, đặt tên `Lab_PhanTich.pkt`. Mở bản sao. Lấy [bảng DHCP thực tế](../02_TV2_Dinh_tuyen_Dich_vu/DHCP_thuc_te.csv) để đối chiếu.
2. Trên 6 PC dùng **Desktop → Command Prompt → ipconfig /all**. Ghi IP và MAC vào [Dia_chi_do.csv](Dia_chi_do.csv). Trên ba router, chạy `show interfaces fa0/0 | include address` và lặp với `fa0/1`, `fa1/0`; ghi MAC đang sử dụng của từng cổng. IP lấy từ `show ip interface brief`.
3. Trước mỗi kịch bản, chuẩn bị trạng thái cache sạch. Trên PC thử `arp -d` (nếu không hỗ trợ, lưu rồi mở lại bản sao theo đề). Trên router ở chế độ privileged EXEC chạy `clear arp-cache`; trên switch chạy `clear mac address-table dynamic`. Kiểm qua `arp -a`, `show arp` hoặc `show mac address-table` tương ứng nếu lệnh có hỗ trợ.
4. Chọn **Simulation → Edit Filters** và chỉ giữ **ARP** cùng **ICMP**. Xóa danh sách sự kiện cũ trước khi tạo ping. Chuẩn bị [Bang_hop.csv](Bang_hop.csv) để ghi ngay khi mở gói.

### Cách đọc PDU

Từ PC nguồn, mở **Desktop → Command Prompt** và chạy `ping <IP DHCP của PC đích>`. Nhấn **Capture/Forward** từng bước. Trong **Event List**, chọn phong bì của sự kiện cần xem và mở:

- **Inbound PDU Details** để xem frame ở đầu nhận.
- **Outbound PDU Details** để xem frame ở đầu gửi.
- **Ethernet II** để đọc Source MAC và Destination MAC.
- **IP** để đọc Source IP, Destination IP và TTL. Với ARP, đọc địa chỉ được hỏi trong mục ARP.

Đối chiếu loại gói ICMP **Echo Request** (type 8) trước khi điền bảng. Dùng cùng một Echo Request cho các dòng thuộc một kịch bản; nếu PDU hiển thị identifier hoặc sequence number, dùng chúng để đối chiếu. Lưu ảnh trong `Anh/` với tên gắn dòng đo, ví dụ `B1_R1_in.png`. Khoanh hoặc tô đúng trường đang chứng minh và giữ lại tên thiết bị/cổng trong ảnh hoặc chú thích.

## 2. Kịch bản A · PC-S1 ping PC-S2

1. Lấy IP DHCP của PC-S2, chạy ping từ PC-S1 khi ARP đã được làm sạch.
2. Theo ARP Request từ PC-S1. Ghi **Target IP** và đối chiếu với IP DHCP của PC-S2. Mở ARP Reply để xác nhận MAC trả lời.
3. Theo Echo Request từ PC-S1 qua SW1 tới PC-S2. Ghi dữ liệu ở hai đoạn A1 và A2. Đối chiếu Destination MAC với MAC PC-S2 và so sánh các trường qua SW1.
4. Ghi R1 có chuyển tiếp Echo Request hay không. Dùng danh sách sự kiện của gói ICMP để chứng minh; ARP broadcast có thể được switch gửi đến các cổng khác.

## 3. Kịch bản B · PC-S1 ping PC-IT1

Làm sạch cache, mở Simulation và ping IP DHCP của PC-IT1. Chọn sự kiện **ICMP tại R1** của Echo Request. Điền năm trường MAC/IP/TTL cho hai dòng:

| Dòng | Quan sát | Tab ưu tiên |
|---|---|---|
| B1 | PC-S1 → R1 Fa0/0, qua SW1 | **Inbound PDU Details** tại R1 |
| B2 | R1 Fa1/0 → PC-IT1, qua SW2 | **Outbound PDU Details** tại R1 |

So B1 Destination MAC với MAC R1 Fa0/0 và B2 Source MAC với MAC R1 Fa1/0 để làm câu 6. Chụp cả hai mặt của cùng gói tại R1.

## 4. Kịch bản C · PC-S1 ping PC-M1

1. Làm sạch cache và bắt đầu một lần ping từ PC-S1 tới IP DHCP của PC-M1. Ghi các ARP Request/Reply trong lượt đầu theo từng subnet. Gộp các bản sao flood của cùng một ARP Request khi đếm.
2. Theo một Echo Request qua bốn đoạn bên dưới. Ghi địa chỉ thực từ PDU, gồm hai MAC, hai IP và TTL. Nếu gói đầu timeout, lưu bằng chứng rồi theo một Echo Request đi đủ bốn đoạn và ghi rõ lượt đo của bảng.
3. Chụp các ảnh C1–C4. Khi so TTL trước/sau router, lấy giá trị trên hai đoạn liền kề ở hai phía của router.

| Dòng | Đoạn | Vị trí đọc PDU |
|---|---|---|
| C1 | PC-S1 → SW1 → R1 Fa0/0 | Inbound tại R1 |
| C2 | R1 Fa0/1 → R2 Fa0/0 | Outbound tại R1 hoặc Inbound tại R2 |
| C3 | R2 Fa0/1 → R3 Fa0/1 | Outbound tại R2 hoặc Inbound tại R3 |
| C4 | R3 Fa0/0 → SW3 → PC-M1 | Outbound tại R3 hoặc Inbound tại PC-M1 |

### Mẫu ghi ARP lượt đầu

| Subnet quan sát | Thiết bị hỏi | Target IP | Thiết bị trả lời | Ảnh hoặc vị trí sự kiện |
|---|---|---|---|---|
| Sales |  |  |  |  |
| R1–R2 |  |  |  |  |
| R2–R3 |  |  |  |  |
| Marketing |  |  |  |  |

Chỉ điền các cặp quan sát được và mô tả trạng thái cache nếu lượt đầu thiếu một cặp dự kiến. Sau kịch bản C, trước khi thử thêm, chạy `show mac address-table` trên SW1 và `show arp` trên R2. Lưu ảnh và đánh dấu mục liên quan.

## 5. Viết bảy câu hỏi Part 3

| Câu | Cách lấy bằng chứng | Nội dung cần giải thích |
|---|---|---|
| 1 · PC-S1 hỏi MAC của ai? | So `IP PC-S1 AND mask Sales` với `IP PC-M1 AND mask Sales`; chụp ARP Target IP ở C. | Dựa trên phép AND để xác định đích ở xa và chọn cổng gateway làm next hop. |
| 2 · Bao nhiêu cặp ARP? | Dùng bảng ARP lượt đầu và kết quả ping lần đầu/lần sau. | Nêu số cặp thực tế, subnet tương ứng và vì sao thời gian phân giải ARP có thể làm lần đầu timeout. |
| 3 · Reply TTL | Chuyển **Realtime**, chạy lại ping và chụp dòng Reply có TTL. | Đây là TTL của Echo Reply. Đếm router chiều về, lấy TTL khởi tạo từ PDU Echo Reply ở đầu phát nếu quan sát được. |
| 4 · Tracert | Từ PC-S1, chạy `tracert <IP DHCP PC-M1>`, chụp danh sách hop. | Giải thích TTL lần lượt tăng và router phản hồi ICMP Time Exceeded khi TTL hết. |
| 5 · Bảng MAC và ARP | Dùng ảnh SW1 và R2 chụp ngay sau C. | Ghi các dòng MAC/port của SW1 và IP/MAC/interface của R2. Giải thích phạm vi của từng Ethernet link và vì sao R2 không học MAC PC-S1 qua R1. |
| 6 · MAC ở hai cổng R1 | Dẫn `B1.Destination MAC` và `B2.Source MAC`, đối chiếu với bảng MAC cổng. | Giải thích vai trò MAC của Fa0/0 khi nhận và của Fa1/0 khi phát frame mới. |
| 7 · Kết luận | Dẫn ô A1/A2, B1/B2 hoặc C1–C4 cho từng trường. | Tách hành vi của switch và router. Trình bày Source IP, Destination IP, Source MAC, Destination MAC và TTL dựa trên đúng dữ liệu của nhóm. |

Ví dụ cách dẫn bằng chứng cho TTL: “Giữa đoạn C1 và C2, TTL từ ___ xuống ___ khi qua R1 (ô C1.TTL và C2.TTL, ảnh C1 và C2).” Dùng số đo của nhóm cho các chỗ trống.

## 6. Bàn giao

Gửi TV1 hai bảng CSV đã điền, bảng ARP lượt đầu, phần trả lời bảy câu, thư mục ảnh và danh sách ảnh dùng cho từng nhận xét. Sau khi TV1 xuất PDF, kiểm các địa chỉ DHCP và MAC/TTL được trích dẫn, rồi đối chiếu ZIP theo [hướng dẫn nộp](../04_Nop/Cach_dong_goi.md).
