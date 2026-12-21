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

![Gắn module NM-1FE-TX xuất hiện cổng FastEthernet1/0 trên R1](Anh/R1-FastEthernet.png)

![Gắn module NM-1FE-TX xuất hiện cổng FastEthernet1/0 trên R2](Anh/R2-FastEthernet.png)

![Gắn module NM-1FE-TX xuất hiện cổng FastEthernet1/0 trên R3](Anh/R3-FastEthernet.png)

### 2. Sơ đồ mạng Logic hoàn chỉnh (Logical Network Diagram):
Sơ đồ mạng gồm 3 router `R1–R3`, 5 switch Cisco 2960 `SW1–SW5`, 6 máy PC và 2 máy chủ `DHCP-DNS`, `WEB`, đấu nối đúng cổng theo bảng kết nối (dùng cáp chéo Crossover cho hai liên kết `/30` giữa các router và cáp thẳng Straight-through cho các mạng LAN), kèm đầy đủ ghi chú địa chỉ 7 subnet, 9 cổng router, 2 server và địa chỉ IP thực tế do DHCP cấp trên 6 PC:

![Sơ đồ mạng Logic tổng thể của Nhóm 15](../02_TV2_Dinh_tuyen_Dich_vu/hinh%20anh/So_do_cuoi.png)

#### Ảnh phóng to rõ nét từng phân khu trên sơ đồ:

![Phóng to Khu vực Headquarters (R1: Sales LAN & IT LAN)](../02_TV2_Dinh_tuyen_Dich_vu/hinh%20anh/So_do_zoom_1_HQ_R1.png)

![Phóng to Khu vực Server Room & hai liên kết /30 (R2: DHCP-DNS & WEB)](../02_TV2_Dinh_tuyen_Dich_vu/hinh%20anh/So_do_zoom_2_Server_R2.png)

![Phóng to Khu vực Branch Office (R3: Marketing LAN & HR LAN)](../02_TV2_Dinh_tuyen_Dich_vu/hinh%20anh/So_do_zoom_3_Branch_R3.png)
