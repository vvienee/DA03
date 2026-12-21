# ĐẠI HỌC QUỐC GIA THÀNH PHỐ HỒ CHÍ MINH
## TRƯỜNG ĐẠI HỌC KHOA HỌC TỰ NHIÊN — KHOA CÔNG NGHỆ THÔNG TIN

### MÔN HỌC: MẠNG MÁY TÍNH
# BÁO CÁO ĐỒ ÁN PROJECT 3: STATIC ROUTING, VLSM AND IP/MAC ANALYSIS

- **Giảng viên hướng dẫn:** Chung Thùy Linh
- **Lớp:** 25CTT4
- **Nhóm:** Nhóm 15 (XX = 7 + 8 + 0 = 15 · Block: 192.168.15.0/24 · Domain: www.nhom15.lab)

| Vai trò | Mã số sinh viên (Student ID) | Họ và tên (Full name) | Nhiệm vụ phụ trách | Tỉ lệ đóng góp (Contribution %) |
|---|---|---|---|---:|
| Thành viên 01 | **25120267** | **Văn Thành Phát** | Part 01 (VLSM, Sơ đồ mạng) & Tổng hợp báo cáo | **34%** |
| Thành viên 02 | **25120258** | **Ma Thị Ngọc Diễm** | Part 02 (Addressing, Static Routing, DHCP/DNS/Web) | **33%** |
| Thành viên 03 | **25120270** | **Huỳnh Thị Ngọc Quyên** | Part 03 (Phân tích IP, MAC, TTL) & Kiểm định gói nộp | **33%** |
| **Tổng cộng** | | | | **100%** |

---

# PART 01: VLSM ADDRESS DESIGN AND LOGICAL NETWORK DIAGRAM

**Nhóm 15 (`XX = 7 + 8 + 0 = 15`)** · Address Block: `192.168.15.0/24` · Thực hiện: Văn Thành Phát (`25120267`)

---

## 1.1. Xác định khối địa chỉ của nhóm (`XX`) và Thiết kế chia mạng con VLSM (Requirement 1)

### 1. Phép tính xác định `XX`:
Dựa trên chữ số cuối cùng trong Mã số sinh viên của ba thành viên trong nhóm:
- Thành viên 01: `25120267` (Văn Thành Phát) → chữ số cuối là **`7`**
- Thành viên 02: `25120258` (Ma Thị Ngọc Diễm) → chữ số cuối là **`8`**
- Thành viên 03: `25120270` (Huỳnh Thị Ngọc Quyên) → chữ số cuối là **`0`**
- Suy ra: **`XX = 7 + 8 + 0 = 15`** (nằm trong khoảng hợp lệ `0..27`).
- Khối địa chỉ IPv4 của toàn công ty là **`192.168.15.0/24`** (256 địa chỉ từ `192.168.15.0` đến `192.168.15.255`) và tên miền nội bộ là **`www.nhom15.lab`**.

### 2. Tính toán số bit phần host (`h`) cho từng subnet theo thứ tự giảm dần số lượng host:
Áp dụng công thức tìm số bit host nhỏ nhất `h` sao cho `2^h - 2 >= Hosts needed`, độ dài tiền tố mạng là `Prefix = /(32 - h)` và kích thước khối là `2^h` địa chỉ:
1. **Sales (cần 100 hosts, R1 Fa0/0):** Với `h = 6` thì `2^6 - 2 = 62 < 100` (không đủ); với **`h = 7`** thì `2^7 - 2 = 126 >= 100` → chọn **`/25`** (`255.255.255.128`, kích thước 128 địa chỉ: `.0` đến `.127`).
2. **Marketing (cần 50 hosts, R3 Fa0/0):** Với `h = 5` thì `2^5 - 2 = 30 < 50`; với **`h = 6`** thì `2^6 - 2 = 62 >= 50` → chọn **`/26`** (`255.255.255.192`, kích thước 64 địa chỉ: `.128` đến `.191`).
3. **IT (cần 25 hosts, R1 Fa1/0):** Với `h = 4` thì `2^4 - 2 = 14 < 25`; với **`h = 5`** thì `2^5 - 2 = 30 >= 25` → chọn **`/27`** (`255.255.255.224`, kích thước 32 địa chỉ: `.192` đến `.223`).
4. **HR (cần 12 hosts, R3 Fa1/0):** Với `h = 3` thì `2^3 - 2 = 6 < 12`; với **`h = 4`** thì `2^4 - 2 = 14 >= 12` → chọn **`/28`** (`255.255.255.240`, kích thước 16 địa chỉ: `.224` đến `.239`).
5. **Server (cần 5 hosts, R2 Fa1/0):** Với `h = 2` thì `2^2 - 2 = 2 < 5`; với **`h = 3`** thì `2^3 - 2 = 6 >= 5` → chọn **`/29`** (`255.255.255.248`, kích thước 8 địa chỉ: `.240` đến `.247`).
6. **Link R1–R2 (cần 2 hosts, Point-to-point):** Với **`h = 2`** thì `2^2 - 2 = 2 >= 2` → chọn **`/30`** (`255.255.255.252`, kích thước 4 địa chỉ: `.248` đến `.251`).
7. **Link R2–R3 (cần 2 hosts, Point-to-point):** Với **`h = 2`** thì `2^2 - 2 = 2 >= 2` → chọn **`/30`** (`255.255.255.252`, kích thước 4 địa chỉ: `.252` đến `.255`).

### 3. Bảng thông tin quy hoạch 7 Subnet (Subnet Information Table):

| Subnet | Hosts needed | Phép tính bit host `h` | Prefix / Mask | Network Address | Host range | Broadcast Address | Gateway |
|---|---:|---|---|---|---|---|---|
| **Sales** | 100 | `2^7 - 2 = 126 >= 100` (`h = 7`) | `/25` (`255.255.255.128`) | `192.168.15.0` | `192.168.15.1 – 192.168.15.126` | `192.168.15.127` | `192.168.15.1` |
| **Marketing** | 50 | `2^6 - 2 = 62 >= 50` (`h = 6`) | `/26` (`255.255.255.192`) | `192.168.15.128` | `192.168.15.129 – 192.168.15.190` | `192.168.15.191` | `192.168.15.129` |
| **IT** | 25 | `2^5 - 2 = 30 >= 25` (`h = 5`) | `/27` (`255.255.255.224`) | `192.168.15.192` | `192.168.15.193 – 192.168.15.222` | `192.168.15.223` | `192.168.15.193` |
| **HR** | 12 | `2^4 - 2 = 14 >= 12` (`h = 4`) | `/28` (`255.255.255.240`) | `192.168.15.224` | `192.168.15.225 – 192.168.15.238` | `192.168.15.239` | `192.168.15.225` |
| **Server** | 5 | `2^3 - 2 = 6 >= 5` (`h = 3`) | `/29` (`255.255.255.248`) | `192.168.15.240` | `192.168.15.241 – 192.168.15.246` | `192.168.15.247` | `192.168.15.241` |
| **Link R1–R2** | 2 | `2^2 - 2 = 2 >= 2` (`h = 2`) | `/30` (`255.255.255.252`) | `192.168.15.248` | `192.168.15.249 – 192.168.15.250` | `192.168.15.251` | — |
| **Link R2–R3** | 2 | `2^2 - 2 = 2 >= 2` (`h = 2`) | `/30` (`255.255.255.252`) | `192.168.15.252` | `192.168.15.253 – 192.168.15.254` | `192.168.15.255` | — |

### 4. Chứng minh các subnet không chồng lấn (Proof of Non-Overlapping Subnets):
- Mọi địa chỉ mạng (Network Address) đều bắt đầu tại bội số chẵn của kích thước khối (`0` chia hết cho `128`; `128` chia hết cho `64`; `192` chia hết cho `32`; `224` chia hết cho `16`; `240` chia hết cho `8`; `248` và `252` chia hết cho `4`).
- Các dải địa chỉ nối tiếp khít nhau và rời nhau từng đôi một: `[0..127]`, `[128..191]`, `[192..223]`, `[224..239]`, `[240..247]`, `[248..251]`, `[252..255]`, địa chỉ mạng của subnet sau luôn bằng `Broadcast của subnet liền trước + 1`.
- Tổng dung lượng cấp phát vừa khít `128 + 64 + 32 + 16 + 8 + 4 + 4 = 256` địa chỉ của khối `192.168.15.0/24`, hoàn toàn **không có bất kỳ hai subnet nào giao nhau**.

---

## 1.2. Gắn module `NM-1FE-TX` và Sơ đồ mạng Logic hoàn chỉnh (Requirement 2)

### 1. Bổ sung cổng `FastEthernet1/0` cho 3 Router Cisco 2811:
Mỗi router Cisco 2811 mặc định chỉ có 2 cổng `FastEthernet0/0` và `FastEthernet0/1`. Nhóm mở tab **Physical** trên `R1`, `R2`, `R3`, tắt nguồn, lắp thêm module **`NM-1FE-TX`** vào khe mở rộng, bật nguồn trở lại và xác nhận cổng **`FastEthernet1/0`** qua lệnh `show ip interface brief`:

![Gắn module NM-1FE-TX xuất hiện cổng FastEthernet1/0 trên R1](01_TV1_VLSM_So_do/Anh/R1-FastEthernet.png)

![Gắn module NM-1FE-TX xuất hiện cổng FastEthernet1/0 trên R2](01_TV1_VLSM_So_do/Anh/R2-FastEthernet.png)

![Gắn module NM-1FE-TX xuất hiện cổng FastEthernet1/0 trên R3](01_TV1_VLSM_So_do/Anh/R3-FastEthernet.png)

### 2. Sơ đồ mạng Logic hoàn chỉnh (Logical Network Diagram):
Sơ đồ mạng gồm 3 router `R1–R3`, 5 switch Cisco 2960 `SW1–SW5`, 6 máy PC và 2 máy chủ `DHCP-DNS`, `WEB`, đấu nối đúng cổng theo bảng kết nối (dùng cáp chéo Crossover cho hai liên kết `/30` giữa các router và cáp thẳng Straight-through cho các mạng LAN), kèm đầy đủ ghi chú địa chỉ 7 subnet, 9 cổng router, 2 server và địa chỉ IP thực tế do DHCP cấp trên 6 PC:

![Sơ đồ mạng Logic tổng thể của Nhóm 15](02_TV2_Dinh_tuyen_Dich_vu/hinh%20anh/So_do_cuoi.png)

#### Ảnh phóng to rõ nét từng phân khu trên sơ đồ:

![Phóng to Khu vực Headquarters (R1: Sales LAN & IT LAN)](02_TV2_Dinh_tuyen_Dich_vu/hinh%20anh/So_do_zoom_1_HQ_R1.png)

![Phóng to Khu vực Server Room & hai liên kết /30 (R2: DHCP-DNS & WEB)](02_TV2_Dinh_tuyen_Dich_vu/hinh%20anh/So_do_zoom_2_Server_R2.png)

![Phóng to Khu vực Branch Office (R3: Marketing LAN & HR LAN)](02_TV2_Dinh_tuyen_Dich_vu/hinh%20anh/So_do_zoom_3_Branch_R3.png)


---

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

![Trạng thái cổng show ip interface brief trên R1](02_TV2_Dinh_tuyen_Dich_vu/hinh%20anh/R1_interface.png)

![Trạng thái cổng show ip interface brief trên R2](02_TV2_Dinh_tuyen_Dich_vu/hinh%20anh/R2_interface.png)

![Trạng thái cổng show ip interface brief trên R3](02_TV2_Dinh_tuyen_Dich_vu/hinh%20anh/R3_interface.png)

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

![Kiểm tra các lệnh ip route trong running-config của R1](02_TV2_Dinh_tuyen_Dich_vu/hinh%20anh/R1_config_route.png)

![Kiểm tra các lệnh ip route trong running-config của R2](02_TV2_Dinh_tuyen_Dich_vu/hinh%20anh/R2_config_route.png)

![Kiểm tra các lệnh ip route trong running-config của R3](02_TV2_Dinh_tuyen_Dich_vu/hinh%20anh/R3_config_route.png)

### 2. Bảng định tuyến `show ip route` trên cả 3 Router (hội tụ đủ 7/7 subnet trên mỗi router: `3 C` + `4 S`):

![Bảng định tuyến show ip route trên R1](02_TV2_Dinh_tuyen_Dich_vu/hinh%20anh/R1_route.png)

![Bảng định tuyến show ip route trên R2](02_TV2_Dinh_tuyen_Dich_vu/hinh%20anh/R2_route.png)

![Bảng định tuyến show ip route trên R3](02_TV2_Dinh_tuyen_Dich_vu/hinh%20anh/R3_route.png)

### 3. Bảng kết quả kiểm thử `ping` hội tụ toàn mạng:

| Ping from \ to | PC-S2 | PC-IT1 | PC-M1 | PC-HR1 | DHCP-DNS | WEB |
|---|---|---|---|---|---|---|
| **PC-S1** | OK | OK | OK | OK | OK | OK |
| **PC-IT1** | — | — | OK | OK | OK | OK |
| **PC-M2** | — | — | — | OK | OK | OK |
| **PC-HR1** | — | — | — | — | OK | OK |

![Minh chứng kết quả ping thành công từ PC-S1 tới nhánh xa và hai Server](02_TV2_Dinh_tuyen_Dich_vu/hinh%20anh/Ping_Static_PC-S1.png)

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

![Cấu hình 4 DHCP Pool trên server DHCP-DNS](02_TV2_Dinh_tuyen_Dich_vu/hinh%20anh/DHCP_pool.png)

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

![Xác nhận cấu hình ip helper-address trên 2 cổng LAN của R1](02_TV2_Dinh_tuyen_Dich_vu/hinh%20anh/R1_helper.png)

![Xác nhận cấu hình ip helper-address trên 2 cổng LAN của R3](02_TV2_Dinh_tuyen_Dich_vu/hinh%20anh/R3_helper.png)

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
![Kiểm thử DHCP ipconfig /all trên PC-S1](02_TV2_Dinh_tuyen_Dich_vu/hinh%20anh/Web_PC-S1_ipconfig.png)
![Kiểm thử DNS nslookup www.nhom15.lab trên PC-S1](02_TV2_Dinh_tuyen_Dich_vu/hinh%20anh/Web_PC-S1_nslookup.png)
![Kiểm thử Web Browser http://www.nhom15.lab trên PC-S1](02_TV2_Dinh_tuyen_Dich_vu/hinh%20anh/Web_PC-S1_browser.png)

#### b) Kiểm thử dịch vụ tại LAN IT (`PC-IT1`):
![Kiểm thử DHCP ipconfig /all trên PC-IT1](02_TV2_Dinh_tuyen_Dich_vu/hinh%20anh/Web_PC-IT1_ipconfig.png)
![Kiểm thử DNS nslookup www.nhom15.lab trên PC-IT1](02_TV2_Dinh_tuyen_Dich_vu/hinh%20anh/Web_PC-IT1_nslookup.png)
![Kiểm thử Web Browser http://www.nhom15.lab trên PC-IT1](02_TV2_Dinh_tuyen_Dich_vu/hinh%20anh/Web_PC-IT1_browser.png)

#### c) Kiểm thử dịch vụ tại LAN Marketing (`PC-M1`):
![Kiểm thử DHCP ipconfig /all trên PC-M1](02_TV2_Dinh_tuyen_Dich_vu/hinh%20anh/Web_PC-M1_ipconfig.png)
![Kiểm thử DNS nslookup www.nhom15.lab trên PC-M1](02_TV2_Dinh_tuyen_Dich_vu/hinh%20anh/Web_PC-M1_nslookup.png)
![Kiểm thử Web Browser http://www.nhom15.lab trên PC-M1](02_TV2_Dinh_tuyen_Dich_vu/hinh%20anh/Web_PC-M1_browser.png)

#### d) Kiểm thử dịch vụ tại LAN HR (`PC-HR1`):
![Kiểm thử DHCP ipconfig /all trên PC-HR1](02_TV2_Dinh_tuyen_Dich_vu/hinh%20anh/Web_PC-HR1_ipconfig.png)
![Kiểm thử DNS nslookup www.nhom15.lab trên PC-HR1](02_TV2_Dinh_tuyen_Dich_vu/hinh%20anh/Web_PC-HR1_nslookup.png)
![Kiểm thử Web Browser http://www.nhom15.lab trên PC-HR1](02_TV2_Dinh_tuyen_Dich_vu/hinh%20anh/Web_PC-HR1_browser.png)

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

![Minh chứng Câu 01 — Ping 192.168.15.254 từ PC-S1 trước và sau khi xóa route trên R1](02_TV2_Dinh_tuyen_Dich_vu/hinh%20anh/Cau1_Ping_Truoc_Sau.png)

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

![Minh chứng Câu 02 — Bảng định tuyến R2 khi thay bằng tuyến /24](02_TV2_Dinh_tuyen_Dich_vu/hinh%20anh/Cau2_R2_Route_24.png)
![Minh chứng Câu 02 — Đường đi tracert tới Marketing vẫn qua R3 (192.168.15.254)](02_TV2_Dinh_tuyen_Dich_vu/hinh%20anh/Cau2_Tracert_Marketing.png)

---

### Câu 03 · Gán hai cổng của cùng một Router vào cùng một Subnet
* **Thao tác thử nghiệm trên `R1`:** Khi `FastEthernet0/0` đang dùng `192.168.15.1/25`, thử gán `ip address 192.168.15.2 255.255.255.128` cho cổng `FastEthernet1/0`.
* **Thông báo của Router (Cisco IOS):**
  ```text
  % 192.168.15.0 overlaps with FastEthernet0/0
  ```
* **Giải thích vì sao hai cổng của cùng một router phải thuộc hai subnet khác nhau:**
  Chức năng cốt lõi của router ở tầng mạng (Layer 3) là định tuyến gói tin **giữa các mạng con (subnets) khác nhau**, trong đó mỗi cổng vật lý của router xác lập một miền quảng bá riêng tương ứng với một mục mạng kết nối trực tiếp (`C`) duy nhất trong bảng định tuyến. Nếu hai cổng cùng thuộc một dải subnet `192.168.15.0/25`, bảng định tuyến sẽ bị mơ hồ (ambiguous routing) không thể quyết định phải đẩy gói tin có đích thuộc `192.168.15.0/25` ra cổng `Fa0/0` hay `Fa1/0`.

![Minh chứng Câu 03 — Thông báo lỗi overlaps with FastEthernet0/0 trên R1](02_TV2_Dinh_tuyen_Dich_vu/hinh%20anh/Cau3_R1_Overlap.png)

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

![Minh chứng Câu 04 — Gói DHCP Discover trước khi vào R1 (Inbound)](02_TV2_Dinh_tuyen_Dich_vu/hinh%20anh/Cau4_DHCP_Truoc_R1.png)
![Minh chứng Câu 04 — Gói DHCP Discover sau khi qua R1 (Outbound, giaddr = 192.168.15.1)](02_TV2_Dinh_tuyen_Dich_vu/hinh%20anh/Cau4_DHCP_Sau_R1.png)

---

### Câu 05 · Trình tự các giao thức, tầng và số hiệu cổng khi PC mở `http://www.nhom15.lab`
Khi một PC (chưa có cache DNS) mở trình duyệt truy cập `http://www.nhom15.lab`, các giao thức diễn ra theo đúng trình tự sau (Kurose & Ross Ch. 2 & Ch. 3):

| Thứ tự | Giao thức & Diễn biến | Tầng (TCP/IP – Kurose) | Giao thức vận chuyển & Cổng (Port) |
|---:|---|---|---|
| *(0)* | **ARP** *(nếu bảng ARP chưa có MAC của Default Gateway)*: PC hỏi ARP Request lấy MAC của Gateway để gửi gói IP ra ngoài LAN. | Link Layer (liên kết tầng 2/3) | Khung Ethernet trực tiếp (`EtherType 0x0806`), không dùng port |
| **1** | **DNS Query & DNS Response:** PC gửi truy vấn hỏi bản ghi `A` của `www.nhom15.lab` tới `192.168.15.242` và nhận lại IP `192.168.15.243`. | **Application Layer** (sử dụng dịch vụ **Transport Layer**) | **UDP**, cổng đích **`53`** (cổng nguồn ngẫu nhiên ephemeral port) |
| **2** | **TCP 3-Way Handshake:** PC thiết lập kết nối tin cậy với Web Server `192.168.15.243` qua 3 bước `SYN` → `SYN, ACK` → `ACK`. | **Transport Layer** | **TCP**, cổng đích **`80`** |
| **3** | **HTTP Request & HTTP Response:** PC gửi yêu cầu `GET / HTTP/1.1` và Web Server trả về `HTTP/1.1 200 OK` kèm mã HTML bảng thành viên; sau đó đóng kết nối TCP (`FIN/ACK`). | **Application Layer** (chạy trên kết nối **Transport Layer** vừa mở) | **TCP**, cổng đích **`80`** |

![Minh chứng Câu 05 — Chuỗi sự kiện DNS → TCP → HTTP trong Simulation mode](02_TV2_Dinh_tuyen_Dich_vu/hinh%20anh/Cau5_Web_EventList.png)


---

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

   ![Hình 3.1: Bản tin ARP Request của PC-S1 hỏi trực tiếp TARGET IP 192.168.15.3](03_TV3_Phan_tich_IP_MAC/Anh/A_ARP_Request.png)

2. **`Destination MAC` của khung ICMP là địa chỉ MAC của thiết bị nào?**
   - Sau khi `PC-S2` phản hồi ARP Reply, khung ICMP Echo Request (`TYPE: 0x08`) được đóng gói với **`Destination MAC = 0040.0BE9.D614`**, chính là địa chỉ MAC của **`PC-S2`**. Khi đi qua `SW1` (từ `A1` sang `A2`), cả 5 trường MAC, IP và `TTL = 128` đều giữ nguyên không đổi.

   ![Hình 3.2: Chi tiết PDU gói ICMP Echo Request đến PC-S2 có DEST ADDR là MAC của PC-S2](03_TV3_Phan_tich_IP_MAC/Anh/A_ICMP_Details.png)

3. **Gói tin ICMP có đi qua router `R1` không?**
   - **Không.** Quan sát danh sách sự kiện (**Event List**), gói tin **ICMP** (unicast) chỉ chuyển mạch trực tiếp ở tầng 2 qua `PC-S1 → SW1 → PC-S2` (và chiều về `PC-S2 → SW1 → PC-S1`), hoàn toàn **không đi qua `R1`**. *(Lưu ý: riêng gói ARP Request đầu tiên là broadcast `FFFF.FFFF.FFFF` nên `SW1` có phát tràn lên cổng `R1 Fa0/0`, nhưng `R1` thấy `Target IP = 192.168.15.3` không phải IP của mình nên loại bỏ gói ARP đó).*

   ![Hình 3.3: Event List chứng minh luồng gói tin ICMP chỉ đi qua SW1 và không đi qua R1](03_TV3_Phan_tich_IP_MAC/Anh/A_EventList.png)

---

## 3.3. Kịch bản B: Khác Subnet, Cùng một Router (`PC-S1` ping `PC-IT1`)

Từ `PC-S1` (`192.168.15.2`), chạy lệnh `ping 192.168.15.194` tới `PC-IT1` thuộc LAN IT (`192.168.15.192/27`). Quan sát cùng một gói ICMP Echo Request (`ID: 0x0013`, `TYPE: 0x08`) ở hai phía cổng vào `Fa0/0` (**Inbound**) và cổng ra `Fa1/0` (**Outbound**) của router `R1`:

| Mã đoạn | Segment | Source MAC | Destination MAC | Source IP | Destination IP | TTL |
|---|---|---|---|---|---|---|
| **B1** | `PC-S1 → R1 Fa0/0` | `000B.BE86.12A3` | `0001.96C5.5601` | `192.168.15.2` | `192.168.15.194` | `128` |
| **B2** | `R1 Fa1/0 → PC-IT1` | `00D0.D308.7E66` | `0002.4A9D.56AA` | `192.168.15.2` | `192.168.15.194` | `127` |

![Hình 3.4: Inbound PDU Details tại R1 (đoạn B1: PC-S1 → R1 Fa0/0, TTL = 128)](03_TV3_Phan_tich_IP_MAC/Anh/B1_R1_Inbound.png)

![Hình 3.5: Outbound PDU Details tại R1 (đoạn B2: R1 Fa1/0 → PC-IT1, TTL = 127)](03_TV3_Phan_tich_IP_MAC/Anh/B2_R1_Outbound.png)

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

![Hình 3.6: Chặng C1 — Inbound PDU Details tại R1 (PC-S1 → SW1 → R1 Fa0/0, TTL = 128)](03_TV3_Phan_tich_IP_MAC/Anh/C1_Hop1.png)

![Hình 3.7: Chặng C2 — Outbound PDU Details tại R1 (R1 Fa0/1 → R2 Fa0/0, TTL = 127)](03_TV3_Phan_tich_IP_MAC/Anh/C2_Hop2.png)

![Hình 3.8: Chặng C3 — Outbound PDU Details tại R2 (R2 Fa0/1 → R3 Fa0/1, TTL = 126)](03_TV3_Phan_tich_IP_MAC/Anh/C3_Hop3.png)

![Hình 3.9: Chặng C4 — Outbound PDU Details tại R3 (R3 Fa0/0 → SW3 → PC-M1, TTL = 125)](03_TV3_Phan_tich_IP_MAC/Anh/C4_Hop4.png)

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

![Hình 3.10: Bằng chứng Câu 1 — ARP Request đầu tiên từ PC-S1 có TARGET IP là 192.168.15.1 (Gateway)](03_TV3_Phan_tich_IP_MAC/Anh/C_ARP_PCS1.png)

---

### Câu 2: Có bao nhiêu cặp ARP Request/Reply xảy ra trong lần ping đầu tiên và trên những subnet nào? Vì sao gói đầu tiên thường báo `Request timed out` trong khi lần ping thứ hai thì không?
* **Số cặp ARP và các subnet:** Trong lần ping đầu tiên khi cache trống, có tổng cộng **4 cặp ARP Request/Reply** xảy ra trên **4 subnet** dọc theo đường đi của gói tin:
  1. Subnet **Sales** (`192.168.15.0/25`): `PC-S1` (`192.168.15.2`) hỏi `192.168.15.1` → `R1 Fa0/0` trả lời `0001.96C5.5601`.
  2. Subnet **Link R1–R2** (`192.168.15.248/30`): `R1 Fa0/1` (`192.168.15.249`) hỏi `192.168.15.250` → `R2 Fa0/0` trả lời `000A.F3D7.2001`.
  3. Subnet **Link R2–R3** (`192.168.15.252/30`): `R2 Fa0/1` (`192.168.15.253`) hỏi `192.168.15.254` → `R3 Fa0/1` trả lời `0060.3EB0.A202`.
  4. Subnet **Marketing** (`192.168.15.128/26`): `R3 Fa0/0` (`192.168.15.129`) hỏi `192.168.15.130` → `PC-M1` trả lời `0030.F24E.5D9C`.
* **Giải thích hiện tượng `Request timed out` ở lần ping đầu:**
  Khi một router nhận gói tin IP cần chuyển tiếp nhưng bảng ARP chưa có địa chỉ MAC của next-hop (hoặc của máy đích `PC-M1`), router chưa thể đóng gói khung Ethernet II nên hủy (drop) gói ICMP đang xử lý để phát bản tin ARP Request đi phân giải địa chỉ trước (đồng thời tổng thời gian phân giải ARP nối tiếp qua 4 subnet vượt thời gian chờ gói đầu). Vì vậy ở lần ping thứ nhất, gói đầu tiên báo `Request timed out.` (`Lost = 1 (25% loss)`), còn 3 gói tiếp theo nhận được Reply bình thường. Sang lần ping thứ hai, cả 4 thiết bị (`PC-S1`, `R1`, `R2`, `R3`) đều đã lưu sẵn ánh xạ IP–MAC trong **ARP cache**, nên cả 4/4 gói ICMP đều đi thông suốt ngay lập tức (`Lost = 0 (0% loss)`).

![Hình 3.11: Bằng chứng Câu 2 — Lần ping đầu tiên có gói đầu báo Request timed out (25% loss)](03_TV3_Phan_tich_IP_MAC/Anh/Cau2_Ping_Lan1.png)

---

### Câu 3: Chạy ping ở chế độ Realtime, ghi lại giá trị `TTL` trong dòng Reply và giải thích con số đó.
* **Giá trị ghi nhận:** Dòng phản hồi hiển thị `Reply from 192.168.15.130: bytes=32 time=1ms TTL=125` → **`TTL = 125`**.
* **Giải thích:** Con số `TTL=125` hiển thị ở dòng `Reply from...` là giá trị `TTL` của gói **ICMP Echo Reply** trên chiều quay về từ `PC-M1` tới `PC-S1`. Trong Cisco Packet Tracer, `PC-M1` khởi tạo gói ICMP Echo Reply với giá trị mặc định **`TTL = 128`**. Trên đường quay về (`PC-M1 → SW3 → R3 → R2 → R1 → SW1 → PC-S1`), gói tin đi qua đúng **3 router** (`R3`, `R2`, `R1`); mỗi router giảm `TTL` đi `1` đơn vị: `128 - 1 - 1 - 1 = 125` (hai switch `SW3` và `SW1` hoạt động ở tầng liên kết dữ liệu nên không giảm `TTL`).

![Hình 3.12: Bằng chứng Câu 2 & Câu 3 — Lần ping thứ hai đạt 0% loss với giá trị phản hồi TTL = 125](03_TV3_Phan_tich_IP_MAC/Anh/Cau3_Ping_Lan2_TTL.png)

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

![Hình 3.13: Bằng chứng Câu 4 — Kết quả lệnh tracert 192.168.15.130 hiển thị đủ 4 chặng](03_TV3_Phan_tich_IP_MAC/Anh/Cau4_Tracert.png)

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

![Hình 3.14: Bằng chứng Câu 5 — Bảng MAC của SW1 sau Kịch bản C](03_TV3_Phan_tich_IP_MAC/Anh/Cau5_SW1_MAC.png)

![Hình 3.15: Bằng chứng Câu 5 — Bảng ARP của R2 sau Kịch bản C (chỉ chứa các thiết bị nối trực tiếp)](03_TV3_Phan_tich_IP_MAC/Anh/Cau5_R2_ARP.png)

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
