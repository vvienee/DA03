# PART 02: ADDRESSING, STATIC ROUTING AND NETWORK SERVICES

**Nhóm 15 (`XX = 7 + 8 + 0 = 15`)** · Address Block: `192.168.15.0/24` · Thực hiện: Ma Thị Ngọc Diễm (`25120258`)

---

## 2.1. Requirement 1: Cấu hình địa chỉ IP, Subnet Mask và Default Gateway

### 1. Các câu lệnh cấu hình trên 3 Router (`R1`, `R2`, `R3`) và 5 Switch (`SW1`–`SW5`):

* **Trên Router `R1` (Headquarters — Sales & IT):**
  ```text
  enable
  configure terminal
  hostname R1
  interface FastEthernet0/0
   ip address 192.168.15.1 255.255.255.128
   no shutdown
  exit
  interface FastEthernet1/0
   ip address 192.168.15.193 255.255.255.224
   no shutdown
  exit
  interface FastEthernet0/1
   ip address 192.168.15.249 255.255.255.252
   no shutdown
  exit
  end
  ```

* **Trên Router `R2` (Server Room & Transit Links):**
  ```text
  enable
  configure terminal
  hostname R2
  interface FastEthernet0/0
   ip address 192.168.15.250 255.255.255.252
   no shutdown
  exit
  interface FastEthernet0/1
   ip address 192.168.15.253 255.255.255.252
   no shutdown
  exit
  interface FastEthernet1/0
   ip address 192.168.15.241 255.255.255.248
   no shutdown
  exit
  end
  ```

* **Trên Router `R3` (Branch Office — Marketing & HR):**
  ```text
  enable
  configure terminal
  hostname R3
  interface FastEthernet0/0
   ip address 192.168.15.129 255.255.255.192
   no shutdown
  exit
  interface FastEthernet1/0
   ip address 192.168.15.225 255.255.255.240
   no shutdown
  exit
  interface FastEthernet0/1
   ip address 192.168.15.254 255.255.255.252
   no shutdown
  exit
  end
  ```

* **Trên 5 Switch (`SW1`, `SW2`, `SW3`, `SW4`, `SW5`):** Giữ cấu hình chuyển mạch tầng 2 mặc định và chỉ đặt hostname tương ứng:
  ```text
  enable
  configure terminal
  hostname SW1
  end
  ```
  *(Thực hiện tương tự cho `SW2`, `SW3`, `SW4`, `SW5`).*

### 2. Cấu hình địa chỉ IP tĩnh cho 2 Server và IP tĩnh tạm thời cho 6 PC (khi kiểm thử định tuyến):
- **`DHCP-DNS` Server:** IP `192.168.15.242` (`network + 2`), Mask `255.255.255.248`, Default Gateway `192.168.15.241`, DNS Server `192.168.15.242`.
- **`WEB` Server:** IP `192.168.15.243` (`network + 3`), Mask `255.255.255.248`, Default Gateway `192.168.15.241`, DNS Server `192.168.15.242`.
- **6 máy PC (giai đoạn kiểm thử Requirement 2):** Gán tạm IP tĩnh theo quy tắc `network + 10` và `network + 11` (`PC-S1`: `192.168.15.10`, `PC-S2`: `192.168.15.11`, `PC-IT1`: `192.168.15.202`, `PC-M1`: `192.168.15.138`, `PC-M2`: `192.168.15.139`, `PC-HR1`: `192.168.15.234`) cùng Subnet Mask và Default Gateway của từng LAN.

### 3. Kết quả kiểm tra `show ip interface brief` trên cả 3 Router (9/9 cổng đều đúng IP và `up/up`):

![Trạng thái cổng show ip interface brief trên R1](hinh%20anh/R1_interface.png)

![Trạng thái cổng show ip interface brief trên R2](hinh%20anh/R2_interface.png)

![Trạng thái cổng show ip interface brief trên R3](hinh%20anh/R3_interface.png)

---

## 2.2. Requirement 2: Định tuyến tĩnh (Static Routing) và Kiểm thử kết nối

### 1. Các lệnh định tuyến tĩnh đã cấu hình (không dùng default route, không dùng RIP/OSPF):

* **Trên `R1` (4 tuyến tĩnh qua next-hop `192.168.15.250`):**
  ```text
  configure terminal
  ip route 192.168.15.128 255.255.255.192 192.168.15.250
  ip route 192.168.15.224 255.255.255.240 192.168.15.250
  ip route 192.168.15.240 255.255.255.248 192.168.15.250
  ip route 192.168.15.252 255.255.255.252 192.168.15.250
  end
  ```
* **Trên `R2` (2 tuyến tĩnh qua `192.168.15.249` và 2 tuyến tĩnh qua `192.168.15.254`):**
  ```text
  configure terminal
  ip route 192.168.15.0   255.255.255.128 192.168.15.249
  ip route 192.168.15.192 255.255.255.224 192.168.15.249
  ip route 192.168.15.128 255.255.255.192 192.168.15.254
  ip route 192.168.15.224 255.255.255.240 192.168.15.254
  end
  ```
* **Trên `R3` (4 tuyến tĩnh qua next-hop `192.168.15.253`):**
  ```text
  configure terminal
  ip route 192.168.15.0   255.255.255.128 192.168.15.253
  ip route 192.168.15.192 255.255.255.224 192.168.15.253
  ip route 192.168.15.240 255.255.255.248 192.168.15.253
  ip route 192.168.15.248 255.255.255.252 192.168.15.253
  end
  ```

![Kiểm tra các lệnh ip route trong running-config của R1](hinh%20anh/R1_config_route.png)

![Kiểm tra các lệnh ip route trong running-config của R2](hinh%20anh/R2_config_route.png)

![Kiểm tra các lệnh ip route trong running-config của R3](hinh%20anh/R3_config_route.png)

### 2. Bảng định tuyến `show ip route` trên cả 3 Router (hội tụ đủ 7/7 subnet trên mỗi router: `3 C` + `4 S`):

![Bảng định tuyến show ip route trên R1](hinh%20anh/R1_route.png)

![Bảng định tuyến show ip route trên R2](hinh%20anh/R2_route.png)

![Bảng định tuyến show ip route trên R3](hinh%20anh/R3_route.png)

### 3. Bảng kết quả kiểm thử `ping` hội tụ toàn mạng:

| Ping from \ to | PC-S2 | PC-IT1 | PC-M1 | PC-HR1 | DHCP-DNS | WEB |
|---|---|---|---|---|---|---|
| **PC-S1** | OK | OK | OK | OK | OK | OK |
| **PC-IT1** | — | — | OK | OK | OK | OK |
| **PC-M2** | — | — | — | OK | OK | OK |
| **PC-HR1** | — | — | — | — | OK | OK |

![Minh chứng kết quả ping thành công từ PC-S1 tới nhánh xa và hai Server](hinh%20anh/Ping_Static_PC-S1.png)

---

## 2.3. Requirement 3: Cấu hình dịch vụ DHCP (qua Relay Agent), DNS và Web

### 1. Cấu hình 4 DHCP Pool trên máy chủ `DHCP-DNS` (`192.168.15.242`):
Mỗi pool bắt đầu cấp từ `network + 2` (ngay sau địa chỉ gateway) với số lượng người dùng tối đa bằng đúng nhu cầu host của LAN đó:

| Pool Name | Default Gateway | DNS Server | Start IP Address | Subnet Mask | Maximum Users |
|---|---|---|---|---|---:|
| **Sales** | `192.168.15.1` | `192.168.15.242` | `192.168.15.2` | `255.255.255.128` | `100` |
| **Marketing** | `192.168.15.129` | `192.168.15.242` | `192.168.15.130` | `255.255.255.192` | `50` |
| **IT** | `192.168.15.193` | `192.168.15.242` | `192.168.15.194` | `255.255.255.224` | `25` |
| **HR** | `192.168.15.225` | `192.168.15.242` | `192.168.15.226` | `255.255.255.240` | `12` |

![Cấu hình 4 DHCP Pool trên server DHCP-DNS](hinh%20anh/DHCP_pool.png)

### 2. Cấu hình DHCP Relay Agent (`ip helper-address`) trên 4 cổng LAN của `R1` và `R3`:
Vì gói tin `DHCP Discover` là quảng bá (`255.255.255.255`) không đi qua router, nhóm cấu hình `ip helper-address 192.168.15.242` trên cả 4 cổng router nối vào các LAN có PC (`R1 Fa0/0`, `R1 Fa1/0`, `R3 Fa0/0`, `R3 Fa1/0`):

```text
configure terminal
interface FastEthernet0/0
 ip helper-address 192.168.15.242
exit
interface FastEthernet1/0
 ip helper-address 192.168.15.242
exit
end
```

![Xác nhận cấu hình ip helper-address trên 2 cổng LAN của R1](hinh%20anh/R1_helper.png)

![Xác nhận cấu hình ip helper-address trên 2 cổng LAN của R3](hinh%20anh/R3_helper.png)

### 3. Bảng địa chỉ IP thực tế 6 máy PC nhận từ DHCP Server:

| Máy PC | Mạng LAN | IP nhận từ DHCP | Subnet Mask | Default Gateway | DNS Server |
|---|---|---|---|---|---|
| **PC-S1** | Sales | `192.168.15.2` | `255.255.255.128` | `192.168.15.1` | `192.168.15.242` |
| **PC-S2** | Sales | `192.168.15.3` | `255.255.255.128` | `192.168.15.1` | `192.168.15.242` |
| **PC-IT1** | IT | `192.168.15.194` | `255.255.255.224` | `192.168.15.193` | `192.168.15.242` |
| **PC-M1** | Marketing | `192.168.15.130` | `255.255.255.192` | `192.168.15.129` | `192.168.15.242` |
| **PC-M2** | Marketing | `192.168.15.131` | `255.255.255.192` | `192.168.15.129` | `192.168.15.242` |
| **PC-HR1** | HR | `192.168.15.226` | `255.255.255.240` | `192.168.15.225` | `192.168.15.242` |

### 4. Cấu hình DNS và Web Server & Kiểm thử trên cả 4 mạng LAN:
- **DNS (`DHCP-DNS` `192.168.15.242`):** Bật dịch vụ DNS (tắt HTTP trên máy này), thêm bản ghi **A Record** `www.nhom15.lab` → `192.168.15.243`.
- **Web (`WEB` `192.168.15.243`):** Chỉ bật dịch vụ HTTP, biên tập `index.html` hiển thị bảng thông tin 3 thành viên (`25120267` Văn Thành Phát `34%`, `25120258` Ma Thị Ngọc Diễm `33%`, `25120270` Huỳnh Thị Ngọc Quyên `33%`, tổng cộng `100%`).

#### a) Kiểm thử dịch vụ tại LAN Sales (`PC-S1`):
![Kiểm thử DHCP ipconfig /all trên PC-S1](hinh%20anh/Web_PC-S1_ipconfig.png)
![Kiểm thử DNS nslookup www.nhom15.lab trên PC-S1](hinh%20anh/Web_PC-S1_nslookup.png)
![Kiểm thử Web Browser http://www.nhom15.lab trên PC-S1](hinh%20anh/Web_PC-S1_browser.png)

#### b) Kiểm thử dịch vụ tại LAN IT (`PC-IT1`):
![Kiểm thử DHCP ipconfig /all trên PC-IT1](hinh%20anh/Web_PC-IT1_ipconfig.png)
![Kiểm thử DNS nslookup www.nhom15.lab trên PC-IT1](hinh%20anh/Web_PC-IT1_nslookup.png)
![Kiểm thử Web Browser http://www.nhom15.lab trên PC-IT1](hinh%20anh/Web_PC-IT1_browser.png)

#### c) Kiểm thử dịch vụ tại LAN Marketing (`PC-M1`):
![Kiểm thử DHCP ipconfig /all trên PC-M1](hinh%20anh/Web_PC-M1_ipconfig.png)
![Kiểm thử DNS nslookup www.nhom15.lab trên PC-M1](hinh%20anh/Web_PC-M1_nslookup.png)
![Kiểm thử Web Browser http://www.nhom15.lab trên PC-M1](hinh%20anh/Web_PC-M1_browser.png)

#### d) Kiểm thử dịch vụ tại LAN HR (`PC-HR1`):
![Kiểm thử DHCP ipconfig /all trên PC-HR1](hinh%20anh/Web_PC-HR1_ipconfig.png)
![Kiểm thử DNS nslookup www.nhom15.lab trên PC-HR1](hinh%20anh/Web_PC-HR1_nslookup.png)
![Kiểm thử Web Browser http://www.nhom15.lab trên PC-HR1](hinh%20anh/Web_PC-HR1_browser.png)

---

## 2.4. Trả lời 5 câu hỏi Part 02

### Câu 01 · Số lượng static route và vai trò tuyến tới liên kết `R2–R3`
* **Số tuyến tĩnh (`S`) trên mỗi router để mạng hội tụ:**
  Toàn mạng có **7 subnet**, trong đó mỗi router kết nối trực tiếp với **3 subnet (`C`)**, nên mỗi router cần cấu hình chính xác **4 tuyến tĩnh (`S`)** cho 4 subnet ở xa (tổng cộng **12 tuyến tĩnh** trên cả 3 router):
  * **R1:** 4 tuyến `S` (tới `192.168.15.128/26`, `192.168.15.224/28`, `192.168.15.240/29`, `192.168.15.252/30` qua next-hop `192.168.15.250`).
  * **R2:** 4 tuyến `S` (tới `192.168.15.0/25` và `192.168.15.192/27` qua `192.168.15.249`; tới `192.168.15.128/26` và `192.168.15.224/28` qua `192.168.15.254`).
  * **R3:** 4 tuyến `S` (tới `192.168.15.0/25`, `192.168.15.192/27`, `192.168.15.240/29`, `192.168.15.248/30` qua next-hop `192.168.15.253`).
* **Thử nghiệm xóa route tới `192.168.15.252/30` trên `R1` (`no ip route 192.168.15.252 255.255.255.252 192.168.15.250`) và `ping 192.168.15.254` từ `PC-S1`:**
  * **Trước khi xóa:** Ping `192.168.15.254` thành công (`Reply from 192.168.15.254...`).
  * **Sau khi xóa:** Ping thất bại (`Destination host unreachable` từ `192.168.15.1`).
* **Giải thích:** Dù trên liên kết `R2–R3` (`192.168.15.252/30`) không có máy PC người dùng nào, các cổng `R2 Fa0/1` (`.253`) và `R3 Fa0/1` (`.254`) vẫn là các giao diện IP cần quản trị, giám sát (`ping`, `traceroute`, `SSH/SNMP`) và là nguồn phát các bản tin điều khiển ICMP (như `ICMP Time Exceeded` khi chạy `tracert`). Nếu thiếu tuyến tới `192.168.15.252/30`, `R1` (không dùng default route) sẽ không có mục khớp trong bảng định tuyến và hủy mọi gói tin gửi tới `.253` hoặc `.254`.

![Minh chứng Câu 01 — Ping 192.168.15.254 từ PC-S1 trước và sau khi xóa route trên R1](hinh%20anh/Cau1_Ping_Truoc_Sau.png)

---

### Câu 02 · Quy tắc Longest Prefix Match khi gộp tuyến trên `R2`
* **Thao tác thử nghiệm trên bản sao của `R2`:**
  ```text
  no ip route 192.168.15.0 255.255.255.128 192.168.15.249
  no ip route 192.168.15.192 255.255.255.224 192.168.15.249
  ip route 192.168.15.0 255.255.255.0 192.168.15.249
  ```
* **Kết quả & Giải thích theo quy tắc Longest Prefix Match:**
  * **Mạng vẫn hoạt động ĐÚNG cho các gói đi Sales, IT, Marketing và HR.**
  * **Với gói tin đi tới Sales (`192.168.15.0/25`) hoặc IT (`192.168.15.192/27`):** Trên `R2` chỉ khớp duy nhất với tuyến tổng hợp **`192.168.15.0/24`** nên được chuyển sang **`R1` (`192.168.15.249`)** tới đúng đích.
  * **Với gói tin đi tới Marketing (`192.168.15.128/26`) hoặc HR (`192.168.15.224/28`):** Địa chỉ đích vừa khớp với tuyến tổng hợp `192.168.15.0/24` (next-hop `R1` `.249`), vừa khớp với tuyến cụ thể `192.168.15.128/26` hoặc `192.168.15.224/28` (next-hop `R3` `.254`). Theo quy tắc **Longest Prefix Match**, router luôn chọn mục có độ dài tiền tố dài nhất (**`26 > 24`** và **`28 > 24`**), do đó gói tin tới Marketing và HR **vẫn đi theo tuyến `/26`, `/28` qua `R3` (`192.168.15.254`)** chứ không bị chuyển nhầm sang `R1`.

![Minh chứng Câu 02 — Bảng định tuyến R2 khi thay bằng tuyến /24](hinh%20anh/Cau2_R2_Route_24.png)
![Minh chứng Câu 02 — Đường đi tracert tới Marketing vẫn qua R3 (192.168.15.254)](hinh%20anh/Cau2_Tracert_Marketing.png)

---

### Câu 03 · Gán hai cổng của cùng một Router vào cùng một Subnet
* **Thao tác thử nghiệm trên `R1`:** Khi `FastEthernet0/0` đang dùng `192.168.15.1/25`, thử gán `ip address 192.168.15.2 255.255.255.128` cho cổng `FastEthernet1/0`.
* **Thông báo của Router (Cisco IOS):**
  ```text
  % 192.168.15.0 overlaps with FastEthernet0/0
  ```
* **Giải thích vì sao hai cổng của cùng một router phải thuộc hai subnet khác nhau:**
  Chức năng cốt lõi của router ở tầng mạng (Layer 3) là định tuyến gói tin **giữa các mạng con (subnets) khác nhau**, trong đó mỗi cổng vật lý của router xác lập một miền quảng bá riêng tương ứng với một mục mạng kết nối trực tiếp (`C`) duy nhất trong bảng định tuyến. Nếu hai cổng cùng thuộc một dải subnet `192.168.15.0/25`, bảng định tuyến sẽ bị mơ hồ (ambiguous routing) không thể quyết định phải đẩy gói tin có đích thuộc `192.168.15.0/25` ra cổng `Fa0/0` hay `Fa1/0`.

![Minh chứng Câu 03 — Thông báo lỗi overlaps with FastEthernet0/0 trên R1](hinh%20anh/Cau3_R1_Overlap.png)

---

### Câu 04 · Biến đổi bản tin `DHCP Discover` trước và sau khi đi qua Relay Agent `R1`
* **Sự thay đổi của 3 trường khi qua `R1` (quan sát từ `PC-S1` tại LAN Sales):**
  * **Trước khi vào `R1` (`Inbound PDU Details` tại `R1`):**
    * `Source IP`: **`0.0.0.0`** (PC chưa được cấp địa chỉ IP).
    * `Destination IP`: **`255.255.255.255`** (gói quảng bá nội bộ LAN).
    * `Relay Agent IP (giaddr)`: **`0.0.0.0`**.
  * **Sau khi ra khỏi `R1` (`Outbound PDU Details` tại `R1` hướng về server):**
    * `Source IP`: **`192.168.15.1`** (IP giao diện cổng LAN `Fa0/0` của relay agent `R1` khi phát gói unicast tới server).
    * `Destination IP`: **`192.168.15.242`** (đổi thành gói unicast gửi thẳng tới `DHCP-DNS` nhờ `ip helper-address`).
    * `Relay Agent Address (giaddr)`: **`192.168.15.1`** (`R1` ghi địa chỉ IP của cổng nhận gói Discover là `Fa0/0` vào trường `giaddr`).
* **Cách DHCP Server chọn đúng Pool:** Khi nhận bản tin unicast, `DHCP-DNS` đọc trường **`giaddr = 192.168.15.1`**, đối chiếu thấy khớp với subnet `192.168.15.0/25` (Default Gateway `192.168.15.1` của pool **Sales**), từ đó chọn chính xác **Sales pool** để cấp địa chỉ `192.168.15.2/25` cho client.

![Minh chứng Câu 04 — Gói DHCP Discover trước khi vào R1 (Inbound)](hinh%20anh/Cau4_DHCP_Truoc_R1.png)
![Minh chứng Câu 04 — Gói DHCP Discover sau khi qua R1 (Outbound, giaddr = 192.168.15.1)](hinh%20anh/Cau4_DHCP_Sau_R1.png)

---

### Câu 05 · Trình tự các giao thức, tầng và số hiệu cổng khi PC mở `http://www.nhom15.lab`
Khi một PC (chưa có cache DNS) mở trình duyệt truy cập `http://www.nhom15.lab`, các giao thức diễn ra theo đúng trình tự sau (Kurose & Ross Ch. 2 & Ch. 3):

| Thứ tự | Giao thức & Diễn biến | Tầng (TCP/IP – Kurose) | Giao thức vận chuyển & Cổng (Port) |
|---:|---|---|---|
| *(0)* | **ARP** *(nếu bảng ARP chưa có MAC của Default Gateway)*: PC hỏi ARP Request lấy MAC của Gateway để gửi gói IP ra ngoài LAN. | Link Layer (liên kết tầng 2/3) | Khung Ethernet trực tiếp (`EtherType 0x0806`), không dùng port |
| **1** | **DNS Query & DNS Response:** PC gửi truy vấn hỏi bản ghi `A` của `www.nhom15.lab` tới `192.168.15.242` và nhận lại IP `192.168.15.243`. | **Application Layer** (sử dụng dịch vụ **Transport Layer**) | **UDP**, cổng đích **`53`** (cổng nguồn ngẫu nhiên ephemeral port) |
| **2** | **TCP 3-Way Handshake:** PC thiết lập kết nối tin cậy với Web Server `192.168.15.243` qua 3 bước `SYN` → `SYN, ACK` → `ACK`. | **Transport Layer** | **TCP**, cổng đích **`80`** |
| **3** | **HTTP Request & HTTP Response:** PC gửi yêu cầu `GET / HTTP/1.1` và Web Server trả về `HTTP/1.1 200 OK` kèm mã HTML bảng thành viên; sau đó đóng kết nối TCP (`FIN/ACK`). | **Application Layer** (chạy trên kết nối **Transport Layer** vừa mở) | **TCP**, cổng đích **`80`** |

![Minh chứng Câu 05 — Chuỗi sự kiện DNS → TCP → HTTP trong Simulation mode](hinh%20anh/Cau5_Web_EventList.png)
