# PART 3: QUAN SÁT ĐỊA CHỈ IP, MAC VÀ TTL KHI GÓI TIN ĐI QUA CÁC SUBNET

**Nhóm 15 (`XX = 7 + 8 + 0 = 15`)** · Address Block: `192.168.15.0/24` · Thực hiện: Huỳnh Thị Ngọc Quyên (`25120270`)

---

## 3.1. Chuẩn bị & Bảng địa chỉ IP / MAC thực tế của thiết bị

Sau khi hoàn thành Part 2 (6 máy PC đã nhận địa chỉ IP động từ DHCP-DNS Server `192.168.15.242`), trước mỗi kịch bản khảo sát nhóm thực hiện làm sạch bộ nhớ đệm bằng các lệnh:
- Trên các máy PC: `arp -d` (kiểm tra lại qua `arp -a` báo `No ARP Entries Found`).
- Trên 3 Router (`R1`, `R2`, `R3`): `clear arp-cache`.
- Trên 5 Switch (`SW1`–`SW5`): `clear mac address-table dynamic`.
- Chuyển sang chế độ **Simulation**, trong **Edit Filters** chỉ giữ hai giao thức **ARP** và **ICMP**.

Bảng tổng hợp địa chỉ IP thực tế và địa chỉ MAC (đo bằng `ipconfig /all` trên PC và `show interfaces <port> | include address` trên Router):

| Thiết bị | Cổng | Subnet | Địa chỉ IP thực tế | Địa chỉ MAC |
|---|---|---|---|---|
| **PC-S1** | Fa0 | Sales (`192.168.15.0/25`) | `192.168.15.2` (DHCP) | `000B.BE86.12A3` |
| **PC-S2** | Fa0 | Sales (`192.168.15.0/25`) | `192.168.15.3` (DHCP) | `0040.0BE9.D614` |
| **PC-IT1** | Fa0 | IT (`192.168.15.192/27`) | `192.168.15.194` (DHCP) | `0002.4A9D.56AA` |
| **PC-M1** | Fa0 | Marketing (`192.168.15.128/26`) | `192.168.15.130` (DHCP) | `0030.F24E.5D9C` |
| **PC-M2** | Fa0 | Marketing (`192.168.15.128/26`) | `192.168.15.131` (DHCP) | `0010.11EA.05D8` |
| **PC-HR1** | Fa0 | HR (`192.168.15.224/28`) | `192.168.15.226` (DHCP) | `0060.7048.EC4A` |
| **R1** | Fa0/0 | Sales (`192.168.15.0/25`) | `192.168.15.1` | `0001.96C5.5601` |
| **R1** | Fa0/1 | Link R1–R2 (`192.168.15.248/30`) | `192.168.15.249` | `0001.96C5.5602` |
| **R1** | Fa1/0 | IT (`192.168.15.192/27`) | `192.168.15.193` | `00D0.D308.7E66` |
| **R2** | Fa0/0 | Link R1–R2 (`192.168.15.248/30`) | `192.168.15.250` | `000A.F3D7.2001` |
| **R2** | Fa0/1 | Link R2–R3 (`192.168.15.252/30`) | `192.168.15.253` | `000A.F3D7.2002` |
| **R2** | Fa1/0 | Server (`192.168.15.240/29`) | `192.168.15.241` | `0000.0CEE.81B0` |
| **R3** | Fa0/0 | Marketing (`192.168.15.128/26`) | `192.168.15.129` | `0060.3EB0.A201` |
| **R3** | Fa0/1 | Link R2–R3 (`192.168.15.252/30`) | `192.168.15.254` | `0060.3EB0.A202` |
| **R3** | Fa1/0 | HR (`192.168.15.224/28`) | `192.168.15.225` | `0002.17AD.EA29` |

---

## 3.2. Kịch bản A: Cùng một Subnet (`PC-S1` ping `PC-S2`)

Từ `PC-S1` (`192.168.15.2`), chạy lệnh `ping 192.168.15.3` tới `PC-S2` trong cùng LAN Sales (`192.168.15.0/25`) và theo dõi từng bước qua **Capture/Forward**:

| Mã đoạn | Segment | Source MAC | Destination MAC | Source IP | Destination IP | TTL |
|---|---|---|---|---|---|---|
| **A1** | `PC-S1 → SW1` | `000B.BE86.12A3` | `0040.0BE9.D614` | `192.168.15.2` | `192.168.15.3` | `128` |
| **A2** | `SW1 → PC-S2` | `000B.BE86.12A3` | `0040.0BE9.D614` | `192.168.15.2` | `192.168.15.3` | `128` |

1. **Trong bản tin ARP Request, `PC-S1` hỏi địa chỉ IP nào?**
   - `PC-S1` gửi ARP Request (`OPCODE: 0x0001`, broadcast `FFFF.FFFF.FFFF`) hỏi trực tiếp địa chỉ IP của **`PC-S2` (`TARGET IP: 192.168.15.3`)**, vì `PC-S1` và `PC-S2` nằm trong cùng subnet `192.168.15.0/25`.

   ![Hình 3.1: Bản tin ARP Request của PC-S1 hỏi trực tiếp TARGET IP 192.168.15.3](Anh/A_ARP_Request.png)

2. **`Destination MAC` của khung ICMP là địa chỉ MAC của thiết bị nào?**
   - Sau khi `PC-S2` phản hồi ARP Reply, khung ICMP Echo Request (`TYPE: 0x08`) được đóng gói với **`Destination MAC = 0040.0BE9.D614`**, chính là địa chỉ MAC của **`PC-S2`**. Khi đi qua `SW1` (từ `A1` sang `A2`), cả 5 trường MAC, IP và `TTL = 128` đều giữ nguyên không đổi.

   ![Hình 3.2: Chi tiết PDU gói ICMP Echo Request đến PC-S2 có DEST ADDR là MAC của PC-S2](Anh/A_ICMP_Details.png)

3. **Gói tin ICMP có đi qua router `R1` không?**
   - **Không.** Quan sát danh sách sự kiện (**Event List**), gói tin **ICMP** (unicast) chỉ chuyển mạch trực tiếp ở tầng 2 qua `PC-S1 → SW1 → PC-S2` (và chiều về `PC-S2 → SW1 → PC-S1`), hoàn toàn **không đi qua `R1`**. *(Lưu ý: riêng gói ARP Request đầu tiên là broadcast `FFFF.FFFF.FFFF` nên `SW1` có phát tràn lên cổng `R1 Fa0/0`, nhưng `R1` thấy `Target IP = 192.168.15.3` không phải IP của mình nên loại bỏ gói ARP đó).*

   ![Hình 3.3: Event List chứng minh luồng gói tin ICMP chỉ đi qua SW1 và không đi qua R1](Anh/A_EventList.png)

---

## 3.3. Kịch bản B: Khác Subnet, Cùng một Router (`PC-S1` ping `PC-IT1`)

Từ `PC-S1` (`192.168.15.2`), chạy lệnh `ping 192.168.15.194` tới `PC-IT1` thuộc LAN IT (`192.168.15.192/27`). Quan sát cùng một gói ICMP Echo Request (`ID: 0x0013`, `TYPE: 0x08`) ở hai phía cổng vào `Fa0/0` (**Inbound**) và cổng ra `Fa1/0` (**Outbound**) của router `R1`:

| Mã đoạn | Segment | Source MAC | Destination MAC | Source IP | Destination IP | TTL |
|---|---|---|---|---|---|---|
| **B1** | `PC-S1 → R1 Fa0/0` | `000B.BE86.12A3` | `0001.96C5.5601` | `192.168.15.2` | `192.168.15.194` | `128` |
| **B2** | `R1 Fa1/0 → PC-IT1` | `00D0.D308.7E66` | `0002.4A9D.56AA` | `192.168.15.2` | `192.168.15.194` | `127` |

![Hình 3.4: Inbound PDU Details tại R1 (đoạn B1: PC-S1 → R1 Fa0/0, TTL = 128)](Anh/B1_R1_Inbound.png)

![Hình 3.5: Outbound PDU Details tại R1 (đoạn B2: R1 Fa1/0 → PC-IT1, TTL = 127)](Anh/B2_R1_Outbound.png)

---

## 3.4. Kịch bản C: Đi qua 3 Router (`PC-S1` ping `PC-M1`)

Sau khi làm sạch toàn bộ bảng ARP và MAC trên cả mạng, từ `PC-S1` (`192.168.15.2`) chạy lệnh `ping 192.168.15.130` tới `PC-M1` thuộc LAN Marketing (`192.168.15.128/26`).

### Bảng các cặp ARP Request / Reply xảy ra trong lần ping đầu tiên:

| STT | Subnet quan sát | Thiết bị gửi ARP Request | Target IP được hỏi | Thiết bị trả lời ARP Reply (MAC trả về) |
|---|---|---|---|---|
| 1 | **Sales** (`192.168.15.0/25`) | `PC-S1` (`192.168.15.2`) | `192.168.15.1` | `R1 Fa0/0` (`0001.96C5.5601`) |
| 2 | **Link R1–R2** (`192.168.15.248/30`) | `R1 Fa0/1` (`192.168.15.249`) | `192.168.15.250` | `R2 Fa0/0` (`000A.F3D7.2001`) |
| 3 | **Link R2–R3** (`192.168.15.252/30`) | `R2 Fa0/1` (`192.168.15.253`) | `192.168.15.254` | `R3 Fa0/1` (`0060.3EB0.A202`) |
| 4 | **Marketing** (`192.168.15.128/26`) | `R3 Fa0/0` (`192.168.15.129`) | `192.168.15.130` | `PC-M1` (`0030.F24E.5D9C`) |

### Bảng thông số gói tin ICMP Echo Request qua 4 chặng (Hop Table):
*(Ghi chú: Gói Echo Request đầu tiên bị hủy tạm thời tại router trong lúc chờ phân giải ARP trên đường đi; bảng dưới ghi nhận giá trị thực tế từ `PDU Details` của gói ICMP Echo Request `ID: 0x0027`, `TYPE: 0x08` đi thông suốt trọn vẹn cả 4 chặng từ `PC-S1` tới `PC-M1`).*

| Mã dòng | Hop | Source MAC | Destination MAC | Source IP | Destination IP | TTL |
|---|---|---|---|---|---|---|
| **C1** | 1. `PC-S1 → SW1 → R1 Fa0/0` | `000B.BE86.12A3` | `0001.96C5.5601` | `192.168.15.2` | `192.168.15.130` | `128` |
| **C2** | 2. `R1 Fa0/1 → R2 Fa0/0` | `0001.96C5.5602` | `000A.F3D7.2001` | `192.168.15.2` | `192.168.15.130` | `127` |
| **C3** | 3. `R2 Fa0/1 → R3 Fa0/1` | `000A.F3D7.2002` | `0060.3EB0.A202` | `192.168.15.2` | `192.168.15.130` | `126` |
| **C4** | 4. `R3 Fa0/0 → SW3 → PC-M1` | `0060.3EB0.A201` | `0030.F24E.5D9C` | `192.168.15.2` | `192.168.15.130` | `125` |

![Hình 3.6: Chặng C1 — Inbound PDU Details tại R1 (PC-S1 → SW1 → R1 Fa0/0, TTL = 128)](Anh/C1_Hop1.png)

![Hình 3.7: Chặng C2 — Outbound PDU Details tại R1 (R1 Fa0/1 → R2 Fa0/0, TTL = 127)](Anh/C2_Hop2.png)

![Hình 3.8: Chặng C3 — Outbound PDU Details tại R2 (R2 Fa0/1 → R3 Fa0/1, TTL = 126)](Anh/C3_Hop3.png)

![Hình 3.9: Chặng C4 — Outbound PDU Details tại R3 (R3 Fa0/0 → SW3 → PC-M1, TTL = 125)](Anh/C4_Hop4.png)

---

## 3.5. Trả lời 7 câu hỏi Part 3

### Câu 1: Trong Kịch bản C, `PC-S1` gửi ARP Request hỏi IP của `PC-M1` hay hỏi IP của Gateway? `PC-S1` quyết định dựa trên cơ sở nào?
* **Trả lời:** `PC-S1` gửi ARP Request cho **địa chỉ IP của Default Gateway là `192.168.15.1`** (cổng `R1 Fa0/0`), **không** hỏi IP của `PC-M1` (`192.168.15.130`).
* **Cơ sở quyết định (Phép toán bit `AND` với Subnet Mask):**
  Trước khi đóng gói khung Ethernet, `PC-S1` lấy Subnet Mask của chính nó là `255.255.255.128` (`/25`, octet thứ 4 ở dạng nhị phân là `10000000`) thực hiện phép `AND` nhị phân với IP nguồn và IP đích:
  * Địa chỉ mạng của `PC-S1` (`192.168.15.2`, octet thứ 4 là `00000010`):
    `192.168.15.2 AND 255.255.255.128 = 192.168.15.0`
  * Phép thử cùng mask với `PC-M1` (`192.168.15.130`, octet thứ 4 là `10000010`):
    `192.168.15.130 AND 255.255.255.128 = 192.168.15.128`
  * Vì `192.168.15.128 ≠ 192.168.15.0`, `PC-S1` xác định máy đích `PC-M1` nằm ở **khác subnet**, nên gói tin bắt buộc phải chuyển qua Default Gateway `192.168.15.1`. Khi bảng ARP trống, `PC-S1` phát ARP Request với `TARGET IP: 192.168.15.1` để tìm địa chỉ MAC của Gateway.

![Hình 3.10: Bằng chứng Câu 1 — ARP Request đầu tiên từ PC-S1 có TARGET IP là 192.168.15.1 (Gateway)](Anh/C_ARP_PCS1.png)

---

### Câu 2: Có bao nhiêu cặp ARP Request/Reply xảy ra trong lần ping đầu tiên và trên những subnet nào? Vì sao gói đầu tiên thường báo `Request timed out` trong khi lần ping thứ hai thì không?
* **Số cặp ARP và các subnet:** Trong lần ping đầu tiên khi cache trống, có tổng cộng **4 cặp ARP Request/Reply** xảy ra trên **4 subnet** dọc theo đường đi của gói tin:
  1. Subnet **Sales** (`192.168.15.0/25`): `PC-S1` (`192.168.15.2`) hỏi `192.168.15.1` → `R1 Fa0/0` trả lời `0001.96C5.5601`.
  2. Subnet **Link R1–R2** (`192.168.15.248/30`): `R1 Fa0/1` (`192.168.15.249`) hỏi `192.168.15.250` → `R2 Fa0/0` trả lời `000A.F3D7.2001`.
  3. Subnet **Link R2–R3** (`192.168.15.252/30`): `R2 Fa0/1` (`192.168.15.253`) hỏi `192.168.15.254` → `R3 Fa0/1` trả lời `0060.3EB0.A202`.
  4. Subnet **Marketing** (`192.168.15.128/26`): `R3 Fa0/0` (`192.168.15.129`) hỏi `192.168.15.130` → `PC-M1` trả lời `0030.F24E.5D9C`.
* **Giải thích hiện tượng `Request timed out` ở lần ping đầu:**
  Khi một router nhận gói tin IP cần chuyển tiếp nhưng bảng ARP chưa có địa chỉ MAC của next-hop (hoặc của máy đích `PC-M1`), router chưa thể đóng gói khung Ethernet II nên hủy (drop) gói ICMP đang xử lý để phát bản tin ARP Request đi phân giải địa chỉ trước (đồng thời tổng thời gian phân giải ARP nối tiếp qua 4 subnet vượt thời gian chờ gói đầu). Vì vậy ở lần ping thứ nhất, gói đầu tiên báo `Request timed out.` (`Lost = 1 (25% loss)`), còn 3 gói tiếp theo nhận được Reply bình thường. Sang lần ping thứ hai, cả 4 thiết bị (`PC-S1`, `R1`, `R2`, `R3`) đều đã lưu sẵn ánh xạ IP–MAC trong **ARP cache**, nên cả 4/4 gói ICMP đều đi thông suốt ngay lập tức (`Lost = 0 (0% loss)`).

![Hình 3.11: Bằng chứng Câu 2 — Lần ping đầu tiên có gói đầu báo Request timed out (25% loss)](Anh/Cau2_Ping_Lan1.png)

---

### Câu 3: Chạy ping ở chế độ Realtime, ghi lại giá trị `TTL` trong dòng Reply và giải thích con số đó.
* **Giá trị ghi nhận:** Dòng phản hồi hiển thị `Reply from 192.168.15.130: bytes=32 time=1ms TTL=125` → **`TTL = 125`**.
* **Giải thích:** Con số `TTL=125` hiển thị ở dòng `Reply from...` là giá trị `TTL` của gói **ICMP Echo Reply** trên chiều quay về từ `PC-M1` tới `PC-S1`. Trong Cisco Packet Tracer, `PC-M1` khởi tạo gói ICMP Echo Reply với giá trị mặc định **`TTL = 128`**. Trên đường quay về (`PC-M1 → SW3 → R3 → R2 → R1 → SW1 → PC-S1`), gói tin đi qua đúng **3 router** (`R3`, `R2`, `R1`); mỗi router giảm `TTL` đi `1` đơn vị: `128 - 1 - 1 - 1 = 125` (hai switch `SW3` và `SW1` hoạt động ở tầng liên kết dữ liệu nên không giảm `TTL`).

![Hình 3.12: Bằng chứng Câu 2 & Câu 3 — Lần ping thứ hai đạt 0% loss với giá trị phản hồi TTL = 125](Anh/Cau3_Ping_Lan2_TTL.png)

---

### Câu 4: Chạy `tracert` từ `PC-S1` tới `PC-M1`. Giải thích cách `tracert` sử dụng `TTL` và bản tin `ICMP Time Exceeded` để khám phá từng hop (Kurose Ch. 5).
* **Kết quả `tracert 192.168.15.130` trên `PC-S1`:** Khám phá tuần tự đúng 4 hop:
  1. `192.168.15.1` (`R1 Fa0/0`)
  2. `192.168.15.250` (`R2 Fa0/0`)
  3. `192.168.15.254` (`R3 Fa0/1`)
  4. `192.168.15.130` (`PC-M1`)
* **Giải thích cơ chế hoạt động (Kurose & Ross Ch. 5):** Lệnh `tracert` gửi liên tiếp các đợt gói thăm dò (3 gói ICMP Echo Request mỗi đợt trên Windows/Packet Tracer) hướng tới đích `192.168.15.130` với giá trị `TTL` khởi tạo tăng dần `1, 2, 3, ...`:
  * **Đợt 1 (`TTL = 1`):** Gói tin vừa đến `R1` thì bị `R1` giảm `TTL` từ `1` xuống `0`. `R1` hủy gói tin và gửi ngược về cho `PC-S1` bản tin báo lỗi **ICMP Time Exceeded** (Type 11, Code 0) có `Source IP = 192.168.15.1`. Nhờ đó `PC-S1` ghi nhận được địa chỉ IP và RTT của chặng 1 (`192.168.15.1`).
  * **Đợt 2 (`TTL = 2`):** Gói tin qua `R1` (`TTL` còn `1`), đến `R2` bị giảm về `0`. `R2` hủy gói và gửi trả bản tin **ICMP Time Exceeded** từ `192.168.15.250` → xác định được chặng 2.
  * **Đợt 3 (`TTL = 3`):** Gói tin qua `R1`, `R2` và hết hạn tại `R3` (`TTL = 0`) → `R3` gửi trả **ICMP Time Exceeded** từ `192.168.15.254` → xác định được chặng 3.
  * **Đợt 4 (`TTL = 4`):** Gói tin đi qua cả 3 router và chạm tới đích `PC-M1` với `TTL = 1 > 0`. Vì đã tới đúng máy đích, `PC-M1` không gửi Time Exceeded mà phản hồi bằng **ICMP Echo Reply** (Type 0), báo hiệu cho `PC-S1` biết đã tới đích và kết thúc quá trình `tracert`.

![Hình 3.13: Bằng chứng Câu 4 — Kết quả lệnh tracert 192.168.15.130 hiển thị đủ 4 chặng](Anh/Cau4_Tracert.png)

---

### Câu 5: Sau Kịch bản C, chạy `show mac address-table` trên `SW1` và `show arp` trên `R2`. Mỗi bảng chứa những mục nào, và vì sao bảng ARP của `R2` không chứa địa chỉ MAC của `PC-S1`?
* **Các mục trong bảng MAC của `SW1` (`show mac address-table`):**
  * VLAN `1`, MAC `0001.96c5.5601`, kiểu `DYNAMIC`, cổng **`Fa0/24`** (cổng nối lên `R1 Fa0/0`).
  * VLAN `1`, MAC `000b.be86.12a3`, kiểu `DYNAMIC`, cổng **`Fa0/1`** (cổng nối xuống `PC-S1`).
  *(Switch `SW1` tự động học hai địa chỉ này bằng cách đọc trường `Source MAC` của các khung Ethernet đi vào `Fa0/1` và `Fa0/24`).*
* **Các mục trong bảng ARP của `R2` (`show arp`):**
  Bảng ARP của `R2` chỉ chứa ánh xạ IP–MAC của các giao diện thuộc chính `R2` (`Age = -`) và các thiết bị kết nối trực tiếp ở tầng 2 với `R2`:
  * Trên **`FastEthernet0/0`** (Link `R1–R2`): `192.168.15.249` → `0001.96C5.5602` (láng giềng `R1 Fa0/1`) và `192.168.15.250` → `000A.F3D7.2001` (cổng của `R2`).
  * Trên **`FastEthernet0/1`** (Link `R2–R3`): `192.168.15.253` → `000A.F3D7.2002` (cổng của `R2`) và `192.168.15.254` → `0060.3EB0.A202` (láng giềng `R3 Fa0/1`).
  * Trên **`FastEthernet1/0`** (Server LAN): `192.168.15.241` → `0000.0CEE.81B0` (cổng của `R2`) và `192.168.15.242` → `0001.6441.5893` (server `DHCP-DNS` từ phiên cấp phát DHCP).
* **Vì sao bảng ARP của `R2` KHÔNG chứa địa chỉ MAC của `PC-S1` (`000B.BE86.12A3`)?**
  Giao thức ARP và địa chỉ MAC chỉ có ý nghĩa cục bộ trong phạm vi một liên kết tầng 2 (một broadcast domain). Router `R1` ngăn miền quảng bá của LAN Sales không cho gói ARP broadcast lan sang liên kết `R1–R2`. Đồng thời, khi `R1` định tuyến gói tin IP từ `PC-S1` sang `R2` (chặng `C2`), `R1` đã bóc bỏ hoàn toàn Ethernet header cũ (chứa `Source MAC = 000B.BE86.12A3`) và đóng gói Ethernet header mới với `Source MAC = 0001.96C5.5602` (`R1 Fa0/1`). Vì `R2` chỉ nhận khung Ethernet trực tiếp từ `R1 Fa0/1` trên liên kết `192.168.15.248/30`, `R2` chỉ lưu MAC của `R1 Fa0/1` và không bao giờ nhìn thấy MAC của `PC-S1`.

![Hình 3.14: Bằng chứng Câu 5 — Bảng MAC của SW1 sau Kịch bản C](Anh/Cau5_SW1_MAC.png)

![Hình 3.15: Bằng chứng Câu 5 — Bảng ARP của R2 sau Kịch bản C (chỉ chứa các thiết bị nối trực tiếp)](Anh/Cau5_R2_ARP.png)

---

### Câu 6: Trong Kịch bản B, `Destination MAC` của frame do `PC-S1` gửi đi và `Source MAC` của frame chuyển tới `PC-IT1` có giống nhau không? Điều này cho biết gì về địa chỉ MAC của các cổng router?
* **Trả lời:** **Không giống nhau.**
  * Tại dòng **`B1`** (`PC-S1 → R1 Fa0/0`), `Destination MAC` của frame do `PC-S1` gửi vào `R1` là **`0001.96C5.5601`** (MAC cổng `R1 Fa0/0`).
  * Tại dòng **`B2`** (`R1 Fa1/0 → PC-IT1`), `Source MAC` của frame do `R1` gửi ra tới `PC-IT1` là **`00D0.D308.7E66`** (MAC cổng `R1 Fa1/0`, thuộc module `NM-1FE-TX` gắn thêm).
* **Nhận xét về địa chỉ MAC của các cổng router:** Một router kết nối đồng thời nhiều subnet/miền quảng bá khác nhau; **mỗi cổng giao tiếp vật lý (interface) của router là một giao diện mạng độc lập và sở hữu một địa chỉ MAC vật lý (burned-in address) riêng biệt duy nhất** (ví dụ trên `R1`: `Fa0/0` là `0001.96C5.5601`, `Fa0/1` là `0001.96C5.5602`, `Fa1/0` là `00D0.D308.7E66`), chứ không phải cả router dùng chung một địa chỉ MAC.
* **Bằng chứng:** Ô `B1.Destination MAC` (`0001.96C5.5601`) và ô `B2.Source MAC` (`00D0.D308.7E66`) trong bảng Mục 3.3 cùng Hình 3.4 và Hình 3.5.

---

### Câu 7: Kết luận tổng hợp (Dựa trên dữ liệu thực nghiệm của cả 3 kịch bản A, B, C)

Dựa trên số liệu thực tế thu thập ở các bảng Mục 3.2 (Kịch bản A), Mục 3.3 (Kịch bản B) và Mục 3.4 (Kịch bản C), nhóm rút ra kết luận về quy luật biến đổi của 5 trường header khi gói tin đi qua **Switch** và qua **Router** như sau:

1. **Khi gói tin đi qua Switch (thiết bị tầng 2 — Link Layer):**
   * **Cả 5 trường `Source IP`, `Destination IP`, `Source MAC`, `Destination MAC` và `TTL` đều GIỮ NGUYÊN không thay đổi.**
   * *Bằng chứng trong bảng:* Trong bảng Kịch bản A khi khung đi qua `SW1`, toàn bộ 5 ô tương ứng giữa dòng **`A1`** (`PC-S1 → SW1`) và dòng **`A2`** (`SW1 → PC-S2`) đều trùng khít tuyệt đối: `A1.Source MAC = A2.Source MAC = 000B.BE86.12A3`, `A1.Destination MAC = A2.Destination MAC = 0040.0BE9.D614`, `A1.Source IP = A2.Source IP = 192.168.15.2`, `A1.Destination IP = A2.Destination IP = 192.168.15.3`, và `A1.TTL = A2.TTL = 128` (tương tự khi đi qua `SW1` trên đoạn `C1` và qua `SW3` trên đoạn `C4`).
   * *Giải thích:* Switch hoạt động ở tầng liên kết dữ liệu (Layer 2); nó chỉ đọc `Destination MAC` trong Ethernet header để tra bảng MAC và chuyển tiếp nguyên vẹn khung Ethernet ra cổng đích trong cùng một LAN, không bóc tách hay viết lại Ethernet header và không can thiệp vào IP header tầng 3.

2. **Khi gói tin đi qua Router (thiết bị tầng 3 — Network Layer):**
   * **`Source IP` và `Destination IP`: GIỮ NGUYÊN không đổi xuyên suốt từ nguồn tới đích cuối cùng (end-to-end).**
     * *Bằng chứng trong bảng:* Ở Kịch bản B khi đi qua `R1`, `B1.Source IP = B2.Source IP = 192.168.15.2` và `B1.Destination IP = B2.Destination IP = 192.168.15.194`. Ở Kịch bản C khi đi qua cả 3 router `R1, R2, R3`, cả 4 ô `C1.Source IP`, `C2.Source IP`, `C3.Source IP`, `C4.Source IP` đều giữ nguyên `192.168.15.2`, và cả 4 ô `C1.Destination IP`..`C4.Destination IP` đều giữ nguyên `192.168.15.130`.
     * *Giải thích:* Địa chỉ IP định danh logic cho host gửi gốc và host nhận cuối cùng trên toàn liên mạng (khi mạng nội bộ không dùng NAT); các router trung gian chỉ đọc `Destination IP` để tra bảng định tuyến tìm next-hop.
   * **`Source MAC` và `Destination MAC`: THAY ĐỔI hoàn toàn tại mỗi Router theo từng chặng (hop-by-hop).**
     * *Bằng chứng trong bảng:*
       * Ở Kịch bản B khi qua `R1`, cặp `(Source MAC → Destination MAC)` đổi từ `(B1.Source MAC = 000B.BE86.12A3 → B1.Destination MAC = 0001.96C5.5601)` sang `(B2.Source MAC = 00D0.D308.7E66 → B2.Destination MAC = 0002.4A9D.56AA)`.
       * Ở Kịch bản C, cặp `(Source MAC → Destination MAC)` thay đổi sau mỗi router qua cả 4 dòng:
         * Dòng `C1` (Sales): `000B.BE86.12A3 → 0001.96C5.5601`
         * Qua `R1` sang dòng `C2` (Link R1–R2): `0001.96C5.5602 → 000A.F3D7.2001`
         * Qua `R2` sang dòng `C3` (Link R2–R3): `000A.F3D7.2002 → 0060.3EB0.A202`
         * Qua `R3` sang dòng `C4` (Marketing): `0060.3EB0.A201 → 0030.F24E.5D9C`
     * *Giải thích:* Địa chỉ MAC chỉ có phạm vi định danh trên từng liên kết vật lý tầng 2. Tại mỗi router, khung Ethernet của chặng trước bị gỡ bỏ (decapsulation) ở cổng nhận; sau khi định tuyến gói IP sang cổng xuất và tra bảng ARP của liên kết mới, router đóng gói khung Ethernet mới (encapsulation) với `Source MAC` là MAC cổng xuất của chính router đó và `Destination MAC` là MAC cổng nhận của router kế tiếp (hoặc MAC của host đích ở chặng cuối cùng).
   * **`TTL` (Time To Live): GIẢM ĐI 1 ĐƠN VỊ mỗi khi đi qua một Router.**
     * *Bằng chứng trong bảng:* Ở Kịch bản B khi qua `R1`, `TTL` giảm từ `B1.TTL = 128` xuống `B2.TTL = 127`. Ở Kịch bản C khi lần lượt đi qua `R1`, `R2` và `R3`, `TTL` giảm đều từng nấc 1 đơn vị: `C1.TTL = 128` → `C2.TTL = 127` → `C3.TTL = 126` → `C4.TTL = 125`.
     * *Giải thích:* Mỗi router chuyển tiếp gói IP ở tầng 3 bắt buộc phải trừ `TTL` đi `1` (và cập nhật lại IP Header Checksum) để ngăn gói tin lưu chuyển vô tận nếu mạng xảy ra vòng lặp định tuyến (routing loop); khi `TTL` giảm về `0`, router hủy gói tin và gửi thông báo `ICMP Time Exceeded`.
