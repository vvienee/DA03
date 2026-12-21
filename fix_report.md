# HƯỚNG DẪN CHỈNH SỬA & BỔ SUNG ĐỂ HOÀN THIỆN `Report.pdf` VÀ GÓI NỘP (`DA03`)

**Đánh giá hiện trạng `DA03/Report.pdf` (20 trang):**
- **Part 03 (2.75 / 2.75 điểm — Trang 7–20):** Đã đạt tuyệt đối 100%, không cần chỉnh sửa thêm.
- **Part 01 & Part 02 (7.25 điểm — Trang 4–7):** Hiện mới chỉ ghép Bảng VLSM + 5 câu hỏi lý thuyết cuối Part 02, **đang thiếu hình sơ đồ Part 01 và toàn bộ 3 yêu cầu thực hành của Part 02 (tương ứng ~5.5 điểm)** dù phần lớn hình ảnh đã chụp sẵn ngoài thư mục!

Dưới đây gồm **Phần A (Checklist 5 mục cần sửa ngay)** và **Phần B (Nội dung văn bản + lệnh CLI + bảng biểu + ảnh nhúng sẵn để copy ghép thẳng vào `Report.pdf`)**.

---

## PHẦN A · Checklist 5 việc cần làm trước khi nén nộp

### 1. Trang bìa (Trang 1 của `Report.pdf`)
- [ ] Đề trang 9 yêu cầu: *"The **first page** of the report lists the student ID, full name and contribution percentage of each member (total 100%), matching the table on the web page in Part 2."*
- Sửa lại 3 dòng thành viên ngay trên **Trang 1 (bìa)** để có đủ MSSV và `%` đóng góp (vẫn giữ bảng phân công ở trang trong):
  - **Thành viên 01:** `25120267` – Văn Thành Phát (`34%`)
  - **Thành viên 02:** `25120258` – Ma Thị Ngọc Diễm (`33%`)
  - **Thành viên 03:** `25120270` – Huỳnh Thị Ngọc Quyên (`33%`)
  - **Tổng đóng góp:** `100%`

### 2. Bổ sung hình ảnh vào cuối Part 01 trong `Report.pdf` (1.00 điểm)
- [ ] Ở bảng VLSM (Trang 4 PDF), sửa cột `Subnet mask` ghi đủ cả Prefix và Mask thập phân (ví dụ `/25 (255.255.255.128)`) theo đúng tiêu đề `Prefix / Mask` của đề.
- [ ] Chèn **3 ảnh gắn module `NM-1FE-TX`** có sẵn tại `01_TV1_VLSM_So_do/Anh/`: `R1-FastEthernet.png`, `R2-FastEthernet.png`, `R3-FastEthernet.png`.
- [ ] Chèn **ảnh sơ đồ mạng Logic hoàn chỉnh** `02_TV2_Dinh_tuyen_Dich_vu/hinh anh/So_do_cuoi.png` *(nếu đặt trên khổ dọc A4 chữ IP nhỏ thì quay ngang trang đó sang Landscape hoặc cắt thêm 2 ảnh zoom cụm trái – phải để giảng viên đọc rõ mọi nhãn IP)*.

### 3. Bổ sung toàn bộ Mục 2.1, 2.2, 2.3 vào đầu Part 02 trong `Report.pdf` (4.50 điểm)
- [ ] Copy toàn bộ nội dung **Phần B** bên dưới dán vào ngay dưới tiêu đề `Part 02: Addressing, static routing and network services` (trước `Câu 01: Số route`), gồm:
  - **Requirement 1 (1.00đ):** Lệnh cấu hình Router/Switch + 3 ảnh `R1_interface.png`, `R2_interface.png`, `R3_interface.png`.
  - **Requirement 2 (1.50đ):** 12 lệnh `ip route` + 3 ảnh `R1_route.png`, `R2_route.png`, `R3_route.png` + Bảng kiểm thử Ping 4×6 chuẩn đề bài + ảnh `Ping_Static_PC-S1.png`.
  - **Requirement 3 (2.00đ):** Lệnh `ip helper-address`, bảng 4 DHCP Pool, bảng IP DHCP thực tế 6 PC + ảnh `DHCP_pool.png`, `R1_helper.png`, `R3_helper.png` *(nhớ khoanh khung đỏ trên 3 ảnh này)* + ảnh kiểm thử `ipconfig /all`, `nslookup` và **`Web Browser`** trên 4 LAN (`PC-S1`, `PC-IT1`, `PC-M1`, `PC-HR1`).
- [ ] **Chụp bổ sung 4 ảnh `Web Browser` (`http://www.nhom15.lab`) đang còn thiếu:**
  - Mở `02_TV2_Dinh_tuyen_Dich_vu/Lab.pkt` → chọn server **`WEB` → `Services` → `HTTP` (`On`) → `edit` file `index.html`**, dán bảng HTML cơ bản sau (trình duyệt trong Packet Tracer không tải được Tailwind CDN online):
    ```html
    <html>
    <head><meta charset="utf-8"><title>Nhom 15 - Project 3</title></head>
    <body>
      <center>
        <h2>PROJECT 3 - GROUP 15 INFORMATION</h2>
        <p>Address Block: 192.168.15.0/24 | Domain: www.nhom15.lab</p>
        <table border="1" cellpadding="8" cellspacing="0">
          <tr>
            <th>Student ID</th>
            <th>Full name</th>
            <th>Contribution (%)</th>
          </tr>
          <tr>
            <td>25120267</td>
            <td>Van Thanh Phat</td>
            <td align="center">34%</td>
          </tr>
          <tr>
            <td>25120258</td>
            <td>Ma Thi Ngoc Diem</td>
            <td align="center">33%</td>
          </tr>
          <tr>
            <td>25120270</td>
            <td>Huynh Thi Ngoc Quyen</td>
            <td align="center">33%</td>
          </tr>
        </table>
        <p><b>Total: 100%</b></p>
      </center>
    </body>
    </html>
    ```
  - Kiểm tra trên server **`DHCP-DNS` → `Services` → `HTTP`**: tắt cả HTTP và HTTPS về **`Off`** (để mỗi server chỉ chạy đúng dịch vụ của mình).
  - Mở `Desktop → Web Browser → http://www.nhom15.lab` trên **`PC-S1`, `PC-IT1`, `PC-M1`, `PC-HR1`**, chụp ảnh và **khoanh đỏ** thanh địa chỉ URL + bảng thành viên `34% - 33% - 33%`, chèn vào Mục 2.3 trong `Report.pdf`.

### 4. Bổ sung ảnh bằng chứng (đã khoanh đỏ) cho 5 câu hỏi Part 02 (1.25 điểm)
- [ ] Rubric trang 10 yêu cầu: *"Answers to all 5 questions, **with evidence** (0.25 points each)"*. Trên bản sao nháp của `Lab.pkt`, chụp bổ sung ảnh có khoanh đỏ chèn vào dưới từng câu 1–5 (Trang 5–7 PDF):
  - **Câu 01:** Ảnh ping `192.168.15.254` từ `PC-S1` thành công trước khi xóa route và thất bại sau khi `no ip route 192.168.15.252 255.255.255.252 192.168.15.250`.
  - **Câu 02:** Ảnh `show ip route` trên `R2` khi thay bằng `192.168.15.0/24` qua `.249` và ảnh `tracert 192.168.15.130` vẫn đi qua `R3` (`.254`).
  - **Câu 03:** Ảnh CLI của `R1` hiện dòng lỗi `% 192.168.15.0 overlaps with FastEthernet0/0`.
  - **Câu 04:** 2 ảnh `PDU Details` của gói **DHCP Discover** trước và sau khi qua `R1` (khoanh đỏ `SRC IP`, `DEST IP` và trường `giaddr: 192.168.15.1` — đối chiếu lại `SRC IP` thực tế trên ảnh Outbound để ghi chữ khớp 100% với ảnh).
  - **Câu 05:** Ảnh `Event List` trong Simulation khi mở `http://www.nhom15.lab` hiển thị thứ tự `DNS → TCP → HTTP`.

### 5. Xóa `router rip` trong cấu hình Router, xuất mới `R1..R3.txt` và nén gói nộp `.zip`
- [ ] Hiện tại `02_TV2_Dinh_tuyen_Dich_vu/R/R1.txt` (dòng 64) và `R2.txt` (dòng 62) vẫn là bản cũ ngày `16/12` và **còn dính dòng `router rip`** (vi phạm ràng buộc cấm giao thức định tuyến động).
- [ ] Mở `Lab.pkt` chính thức, vào CLI của **`R1`** và **`R2`** chạy:
  ```text
  enable
  configure terminal
  no router rip
  end
  copy running-config startup-config
  ```
  *(Trên `R3` cũng chạy `copy running-config startup-config`, rồi bấm `Ctrl + S` lưu `Lab.pkt`)*.
- [ ] Xuất mới lại cả 3 file `R1.txt`, `R2.txt`, `R3.txt` (kiểm tra đã mất hẳn dòng `router rip`).
- [ ] Sau khi xuất bản `Report.pdf` hoàn chỉnh mới, đặt vào `04_Nop/25120267_25120258_25120270/Report.pdf` và chạy lệnh PowerShell trong `04_Nop/Cach_dong_goi.md` để tạo file nộp **`25120267_25120258_25120270.zip`**.

---
---

## PHẦN B · Nội dung soạn sẵn để TV1 ghép bổ sung vào `Report.pdf`

*(TV1 có thể copy trực tiếp các phần dưới đây đưa vào file Word của `Report.pdf`)*

---

### [Bổ sung vào cuối Part 01 — Ngay sau bảng VLSM ở Trang 5 PDF]

#### Bảng VLSM chuẩn (đầy đủ cả Prefix và Subnet Mask thập phân):

| Subnet | Hosts needed | Tìm số bit host `h` | Prefix / Mask | Network Address | Host range | Broadcast Address | Default Gateway |
|---|---:|---|---|---|---|---|---|
| **Sales** | 100 | `2^7 - 2 = 126 >= 100` (`h = 7`) | `/25` (`255.255.255.128`) | `192.168.15.0` | `192.168.15.1 – 192.168.15.126` | `192.168.15.127` | `192.168.15.1` |
| **Marketing** | 50 | `2^6 - 2 = 62 >= 50` (`h = 6`) | `/26` (`255.255.255.192`) | `192.168.15.128` | `192.168.15.129 – 192.168.15.190` | `192.168.15.191` | `192.168.15.129` |
| **IT** | 25 | `2^5 - 2 = 30 >= 25` (`h = 5`) | `/27` (`255.255.255.224`) | `192.168.15.192` | `192.168.15.193 – 192.168.15.222` | `192.168.15.223` | `192.168.15.193` |
| **HR** | 12 | `2^4 - 2 = 14 >= 12` (`h = 4`) | `/28` (`255.255.255.240`) | `192.168.15.224` | `192.168.15.225 – 192.168.15.238` | `192.168.15.239` | `192.168.15.225` |
| **Server** | 5 | `2^3 - 2 = 6 >= 5` (`h = 3`) | `/29` (`255.255.255.248`) | `192.168.15.240` | `192.168.15.241 – 192.168.15.246` | `192.168.15.247` | `192.168.15.241` |
| **Link R1–R2** | 2 | `2^2 - 2 = 2 >= 2` (`h = 2`) | `/30` (`255.255.255.252`) | `192.168.15.248` | `192.168.15.249 – 192.168.15.250` | `192.168.15.251` | — |
| **Link R2–R3** | 2 | `2^2 - 2 = 2 >= 2` (`h = 2`) | `/30` (`255.255.255.252`) | `192.168.15.252` | `192.168.15.253 – 192.168.15.254` | `192.168.15.255` | — |

#### Gắn thêm module `NM-1FE-TX` mở rộng cổng `FastEthernet1/0` trên 3 Router:
Trên cả ba router Cisco 2811 (`R1`, `R2`, `R3`), nhóm tắt nguồn thiết bị trong tab **Physical**, gắn module **`NM-1FE-TX`** (1 cổng FastEthernet) vào khe NM trống, bật lại nguồn và kiểm tra bằng lệnh `show ip interface brief` để xác nhận cổng `FastEthernet1/0` đã xuất hiện:

![Kết quả gắn module NM-1FE-TX xuất hiện cổng FastEthernet1/0 trên R1](01_TV1_VLSM_So_do/Anh/R1-FastEthernet.png)

![Kết quả gắn module NM-1FE-TX xuất hiện cổng FastEthernet1/0 trên R2](01_TV1_VLSM_So_do/Anh/R2-FastEthernet.png)

![Kết quả gắn module NM-1FE-TX xuất hiện cổng FastEthernet1/0 trên R3](01_TV1_VLSM_So_do/Anh/R3-FastEthernet.png)

#### Requirement 2 (Part 01): Sơ đồ mạng Logic hoàn chỉnh trong Cisco Packet Tracer
Sơ đồ mạng được lắp đặt đúng thiết bị, cổng kết nối, loại cáp (cáp chéo Crossover cho hai liên kết `/30` giữa các router, cáp thẳng Straight-through cho các kết nối LAN) và chú thích đầy đủ tên thiết bị, địa chỉ 7 subnet, tên cổng kèm IP của 3 router, IP tĩnh của 2 server và IP thực tế do DHCP cấp trên 6 máy PC:

![Sơ đồ mạng Logic hoàn chỉnh của Nhóm 15 (192.168.15.0/24)](<02_TV2_Dinh_tuyen_Dich_vu/hinh anh/So_do_cuoi.png>)

---

### [Bổ sung vào đầu Part 02 — Ngay trước phần "Câu 01: Số route"]

#### 2.1. Requirement 1: Cấu hình địa chỉ IP, Subnet Mask và Default Gateway

* **1. Các lệnh cấu hình trên 3 Router (`R1`, `R2`, `R3`) và 5 Switch (`SW1`–`SW5`):**

  * **Trên `R1`:**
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
  * **Trên `R2`:**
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
  * **Trên `R3`:**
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
  * **Trên 5 Switch (`SW1` đến `SW5`):** Giữ cấu hình mặc định ở tầng 2 và chỉ đặt hostname tương ứng:
    ```text
    enable
    configure terminal
    hostname SW1
    end
    ```
    *(Thực hiện tương tự với `SW2`, `SW3`, `SW4`, `SW5`).*

* **2. Cấu hình IP tĩnh trên 2 Server và cấu hình tĩnh tạm thời trên 6 PC (giai đoạn kiểm thử định tuyến):**
  * Server **`DHCP-DNS`**: IP `192.168.15.242`, Mask `255.255.255.248`, Gateway `192.168.15.241`, DNS `192.168.15.242`.
  * Server **`WEB`**: IP `192.168.15.243`, Mask `255.255.255.248`, Gateway `192.168.15.241`, DNS `192.168.15.242`.
  * Các PC đặt IP tĩnh tạm thời theo quy tắc `network + 10` và `network + 11` (`PC-S1`: `.10`, `PC-S2`: `.11`, `PC-IT1`: `.202`, `PC-M1`: `.138`, `PC-M2`: `.139`, `PC-HR1`: `.234`) để kiểm tra định tuyến trước khi chuyển sang DHCP ở Requirement 3.

* **3. Kiểm tra trạng thái cổng bằng lệnh `show ip interface brief` trên cả 3 Router (tất cả cổng sử dụng đều `up/up`):**

![Kết quả show ip interface brief trên R1](<02_TV2_Dinh_tuyen_Dich_vu/hinh anh/R1_interface.png>)

![Kết quả show ip interface brief trên R2](<02_TV2_Dinh_tuyen_Dich_vu/hinh anh/R2_interface.png>)

![Kết quả show ip interface brief trên R3](<02_TV2_Dinh_tuyen_Dich_vu/hinh anh/R3_interface.png>)

---

#### 2.2. Requirement 2: Cấu hình định tuyến tĩnh (Static Routing) và Kiểm thử hội tụ

* **1. Các lệnh cấu hình định tuyến tĩnh trên 3 Router (không sử dụng default route và không sử dụng giao thức định tuyến động):**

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

* **2. Bảng định tuyến `show ip route` trên cả 3 Router (mỗi router đều xuất hiện đủ 7 subnet gồm `3 C` và `4 S`):**

![Bảng định tuyến show ip route trên R1 (3 mạng C và 4 mạng S)](<02_TV2_Dinh_tuyen_Dich_vu/hinh anh/R1_route.png>)

![Bảng định tuyến show ip route trên R2 (3 mạng C và 4 mạng S)](<02_TV2_Dinh_tuyen_Dich_vu/hinh anh/R2_route.png>)

![Bảng định tuyến show ip route trên R3 (3 mạng C và 4 mạng S)](<02_TV2_Dinh_tuyen_Dich_vu/hinh anh/R3_route.png>)

* **3. Bảng kết quả kiểm thử kết nối `ping` toàn mạng (theo mẫu đề bài):**

| Ping from \ to | PC-S2 | PC-IT1 | PC-M1 | PC-HR1 | DHCP-DNS | WEB |
|---|---|---|---|---|---|---|
| **PC-S1** | OK | OK | OK | OK | OK | OK |
| **PC-IT1** | — | — | OK | OK | OK | OK |
| **PC-M2** | — | — | — | OK | OK | OK |
| **PC-HR1** | — | — | — | — | OK | OK |

![Minh chứng kết quả ping thông suốt từ PC-S1 tới các mạng xa và hai Server](<02_TV2_Dinh_tuyen_Dich_vu/hinh anh/Ping_Static_PC-S1.png>)

---

#### 2.3. Requirement 3: Cấu hình và Kiểm thử dịch vụ DHCP (qua Relay Agent), DNS và Web

* **1. Cấu hình 4 DHCP Pool trên server `DHCP-DNS` (`192.168.15.242`):**

| Tên Pool | Default Gateway | DNS Server | Start IP Address | Subnet Mask | Maximum Users |
|---|---|---|---|---|---:|
| **Sales** | `192.168.15.1` | `192.168.15.242` | `192.168.15.2` | `255.255.255.128` | `100` |
| **Marketing** | `192.168.15.129` | `192.168.15.242` | `192.168.15.130` | `255.255.255.192` | `50` |
| **IT** | `192.168.15.193` | `192.168.15.242` | `192.168.15.194` | `255.255.255.224` | `25` |
| **HR** | `192.168.15.225` | `192.168.15.242` | `192.168.15.226` | `255.255.255.240` | `12` |

![Danh sách 4 DHCP Pool trên máy chủ DHCP-DNS](<02_TV2_Dinh_tuyen_Dich_vu/hinh anh/DHCP_pool.png>)

* **2. Cấu hình DHCP Relay Agent (`ip helper-address`) trên 4 cổng LAN của `R1` và `R3`:**
  Chạy cùng khối lệnh sau trên cả **`R1`** (`Fa0/0` Sales, `Fa1/0` IT) và **`R3`** (`Fa0/0` Marketing, `Fa1/0` HR):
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

![Cấu hình ip helper-address trên 2 cổng LAN của R1](<02_TV2_Dinh_tuyen_Dich_vu/hinh anh/R1_helper.png>)

![Cấu hình ip helper-address trên 2 cổng LAN của R3](<02_TV2_Dinh_tuyen_Dich_vu/hinh anh/R3_helper.png>)

* **3. Bảng địa chỉ IP thực tế do DHCP cấp phát cho cả 6 máy PC (và đã cập nhật lên sơ đồ Logic):**

| Máy PC | Mạng LAN | Địa chỉ IP nhận từ DHCP | Subnet Mask | Default Gateway | DNS Server |
|---|---|---|---|---|---|
| **PC-S1** | Sales | `192.168.15.2` | `255.255.255.128` | `192.168.15.1` | `192.168.15.242` |
| **PC-S2** | Sales | `192.168.15.3` | `255.255.255.128` | `192.168.15.1` | `192.168.15.242` |
| **PC-IT1** | IT | `192.168.15.194` | `255.255.255.224` | `192.168.15.193` | `192.168.15.242` |
| **PC-M1** | Marketing | `192.168.15.130` | `255.255.255.192` | `192.168.15.129` | `192.168.15.242` |
| **PC-M2** | Marketing | `192.168.15.131` | `255.255.255.192` | `192.168.15.129` | `192.168.15.242` |
| **PC-HR1** | HR | `192.168.15.226` | `255.255.255.240` | `192.168.15.225` | `192.168.15.242` |

* **4. Cấu hình dịch vụ DNS và Web:**
  * Trên **`DHCP-DNS` (`192.168.15.242`)**: Bật dịch vụ `DNS = On` (chỉ chạy DHCP và DNS), tạo bản ghi loại **A** cho tên miền `www.nhom15.lab` trỏ về địa chỉ `192.168.15.243`.
  * Trên **`WEB` (`192.168.15.243`)**: Chỉ bật dịch vụ `HTTP = On`, chỉnh sửa trang `index.html` hiển thị bảng thông tin thành viên (MSSV – Họ và tên – Tỷ lệ đóng góp tổng 100%, trùng khớp trang đầu báo cáo).

* **5. Minh chứng kiểm thử cả 3 dịch vụ (DHCP, DNS, Web) trên đại diện cả 4 mạng LAN:**

  * **Tại LAN Sales (`PC-S1`):**
    ![Kiểm thử DHCP qua ipconfig /all trên PC-S1](<02_TV2_Dinh_tuyen_Dich_vu/hinh anh/Web_PC-S1_ipconfig.png>)
    ![Kiểm thử DNS qua nslookup www.nhom15.lab trên PC-S1](<02_TV2_Dinh_tuyen_Dich_vu/hinh anh/Web_PC-S1_nslookup.png>)
    *(→ Chèn thêm ảnh chụp `Web Browser` truy cập `http://www.nhom15.lab` trên `PC-S1` đã khoanh đỏ tại đây)*

  * **Tại LAN IT (`PC-IT1`):**
    ![Kiểm thử DHCP qua ipconfig /all trên PC-IT1](<02_TV2_Dinh_tuyen_Dich_vu/hinh anh/Web_PC-IT1_ipconfig.png>)
    ![Kiểm thử DNS qua nslookup www.nhom15.lab trên PC-IT1](<02_TV2_Dinh_tuyen_Dich_vu/hinh anh/Web_PC-IT1_nslookup.png>)
    *(→ Chèn thêm ảnh chụp `Web Browser` truy cập `http://www.nhom15.lab` trên `PC-IT1` đã khoanh đỏ tại đây)*

  * **Tại LAN Marketing (`PC-M1`):**
    ![Kiểm thử DHCP qua ipconfig /all trên PC-M1](<02_TV2_Dinh_tuyen_Dich_vu/hinh anh/Web_PC-M1_ipconfig.png>)
    ![Kiểm thử DNS qua nslookup www.nhom15.lab trên PC-M1](<02_TV2_Dinh_tuyen_Dich_vu/hinh anh/Web_PC-M1_nslookup.png>)
    *(→ Chèn thêm ảnh chụp `Web Browser` truy cập `http://www.nhom15.lab` trên `PC-M1` đã khoanh đỏ tại đây)*

  * **Tại LAN HR (`PC-HR1`):**
    ![Kiểm thử DHCP qua ipconfig /all trên PC-HR1](<02_TV2_Dinh_tuyen_Dich_vu/hinh anh/Web_PC-HR1_ipconfig.png>)
    ![Kiểm thử DNS qua nslookup www.nhom15.lab trên PC-HR1](<02_TV2_Dinh_tuyen_Dich_vu/hinh anh/Web_PC-HR1_nslookup.png>)
    *(→ Chèn thêm ảnh chụp `Web Browser` truy cập `http://www.nhom15.lab` trên `PC-HR1` đã khoanh đỏ tại đây)*
