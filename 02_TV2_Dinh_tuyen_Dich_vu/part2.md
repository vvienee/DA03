# ĐÁP ÁN PART 2 — BÀI LAB PACKET TRACER (X = 15)

> **Lưu ý:** Thực hiện các thao tác xóa/sửa cấu hình trên bản sao (`Lab_test.pkt`), sau đó quay về bản làm việc chính (`Lab.pkt`) để xuất cấu hình cuối cùng.

---

## Câu 1 · Số route
* **Số tuyến tĩnh (`S`) trên ba router:**
  * **R1:** 4 tuyến `S` (tới `192.168.15.128/26`, `192.168.15.224/28`, `192.168.15.240/29`, `192.168.15.252/30` qua next-hop `192.168.15.250`).
  * **R2:** 4 tuyến `S` (tới `192.168.15.0/25` và `192.168.15.192/27` qua `192.168.15.249`; tới `192.168.15.128/26` và `192.168.15.224/28` qua `192.168.15.254`).
  * **R3:** 4 tuyến `S` (tới `192.168.15.0/25`, `192.168.15.192/27`, `192.168.15.240/29`, `192.168.15.248/30` qua next-hop `192.168.15.253`).
  * **Tổng cộng:** Có **12 tuyến `S`** trên toàn bộ ba router.
* **Thao tác trên bản sao của R1:**
  ```ios
  no ip route 192.168.15.252 255.255.255.252 192.168.15.250
  ```
* **Kết quả `ping 192.168.15.254` từ PC-S1:**
  * **Trước khi xóa:** Thành công (`Reply from 192.168.15.254...`).
  * **Sau khi xóa:** Thất bại (`Destination host unreachable` hoặc `Request timed out`).
* **Giải thích:** Địa chỉ `192.168.15.254` là IP cổng kết nối của **R3** nằm trên đường liên kết điểm-điểm ở xa thuộc subnet **`192.168.15.252/30`** (địa chỉ mạng `.252`, hai host `.253` trên R2 và `.254` trên R3, broadcast `.255`). Vì đây là mạng ở xa không nối trực tiếp với **R1**, gói tin từ PC-S1 muốn tới `.254` bắt buộc phải dựa vào tuyến tĩnh tới `192.168.15.252/30`. Khi xóa dòng route này, R1 không tìm thấy đường đi phù hợp trong bảng định tuyến nên hủy gói tin.

---

## Câu 2 · Longest prefix match
* **Thao tác trên bản sao của R2:**
  * Gỡ hai tuyến riêng lẻ của Sales và IT:
    ```ios
    no ip route 192.168.15.0 255.255.255.128 192.168.15.249
    no ip route 192.168.15.192 255.255.255.224 192.168.15.249
    ```
  * Thêm tuyến tổng hợp `/24` qua R1:
    ```ios
    ip route 192.168.15.0 255.255.255.0 192.168.15.249
    ```
* **Phân tích so khớp, đường đi và kết quả:**
  * **Với đích thuộc Sales (`192.168.15.0/25`) hoặc IT (`192.168.15.192/27`):** Trên **R2** không còn tuyến `/25` hay `/27` riêng lẻ nên gói tin khớp với tuyến tổng hợp **`192.168.15.0/24`** trỏ về next-hop **`192.168.15.249`** (**R1**). Gói tin đi qua R1 tới đúng đích nên **ping/truy cập vẫn thành công**.
  * **Với đích thuộc Marketing (`192.168.15.128/26`) hoặc HR (`192.168.15.224/28`):** Địa chỉ đích vừa thuộc phạm vi của tuyến `/24` (qua R1) vừa khớp với tuyến chi tiết **`/26`** hoặc **`/28`** (qua R3 – `192.168.15.254`). Theo nguyên tắc **Longest Prefix Match**, router ưu tiên tuyến có độ dài tiền tố (subnet mask) lớn hơn (`/26 > /24` và `/28 > /24`), nên R2 vẫn chuyển gói tin sang **R3 (`192.168.15.254`)** và **ping/truy cập vẫn thành công**, không bị định tuyến nhầm sang R1.

---

## Câu 3 · IP trùng subnet
* **Thao tác trên bản sao của R1:** Vào `interface FastEthernet1/0` và cấu hình `ip address 192.168.15.2 255.255.255.128` trong khi `FastEthernet0/0` đang cấu hình `192.168.15.1 255.255.255.128`.
* **Thông báo IOS trả về:**
  ```text
  % 192.168.15.0 overlaps with FastEthernet0/0
  ```
* **Chỉ rõ hai cổng và phần subnet chồng lấn:**
  * Hai cổng xung đột: **`FastEthernet0/0`** (`192.168.15.1/25`) và **`FastEthernet1/0`** (`192.168.15.2/25`).
  * Phần subnet chồng lấn: Cả hai địa chỉ đều thuộc cùng dải mạng **`192.168.15.0/25`** (từ `192.168.15.0` đến `192.168.15.127`). Router dùng để định tuyến giữa các mạng con khác nhau nên Cisco IOS không cho phép hai giao diện Layer 3 hoạt động trong cùng một subnet chồng lấn.

---

## Câu 4 · DHCP relay
* **Thao tác kiểm tra:** Vào **Simulation → Edit Filters → DHCP**; chuyển một PC phía R1 sang **Static** rồi chọn lại **DHCP** để tạo phiên xin cấp mới; mở **PDU Details** của bản tin **DHCP Discover** trước và sau khi đi qua **R1**.
* **Thông số gói DHCP Discover trước và sau relay:**
  * **Trước khi vào R1 (từ PC gửi ra):**
    * `Source IP`: `0.0.0.0` (PC chưa có địa chỉ IP)
    * `Destination IP`: `255.255.255.255` (quảng bá broadcast trong LAN)
    * `giaddr`: `0.0.0.0`
  * **Sau khi ra khỏi R1 (chuyển tiếp tới DHCP Server):**
    * `Source IP`: IP cổng gửi ra của R1 trên đường tới server (ví dụ `192.168.15.249`)
    * `Destination IP`: `192.168.15.242` (unicast tới server DHCP-DNS nhờ lệnh `ip helper-address`)
    * `giaddr`: **`192.168.15.1`** (nếu PC ở LAN Sales) hoặc **`192.168.15.193`** (nếu PC ở LAN IT)
* **Đối chiếu `giaddr` với gateway của pool:** Giá trị **`giaddr`** (`192.168.15.1` cho Sales, `192.168.15.193` cho IT) trùng khớp hoàn toàn với **`Default Gateway`** của pool tương ứng trên server DHCP-DNS. Nhờ trường `giaddr` này, server xác định được client đang thuộc subnet nào để cấp địa chỉ IP, subnet mask, gateway và DNS đúng với pool đó.

---

## Câu 5 · Mở Web
* **Thao tác kiểm tra:** Đảm bảo PC chưa có cache DNS, bật **Simulation** (chọn các giao thức **DNS, TCP, HTTP**, kèm **ARP** nếu quan sát thấy) và mở **Web Browser** truy cập `http://www.nhom15.lab`.
* **Trình bày diễn biến các sự kiện khi chưa cache DNS:**
  1. **ARP (nếu bảng ARP chưa có MAC của gateway/next-hop):** PC phát **ARP Request** (broadcast) hỏi địa chỉ MAC của Default Gateway (`192.168.15.1`) và nhận **ARP Reply** (unicast) trước khi gửi gói tin IP ra ngoài LAN.
  2. **Truy vấn DNS (tầng Application, chạy trên Transport UDP cổng đích `53`):** PC gửi **DNS Query** hỏi bản ghi A của `www.nhom15.lab` tới DNS Server (`192.168.15.242`), sau đó nhận **DNS Response** trả về địa chỉ IP **`192.168.15.243`**.
  3. **Thiết lập kết nối TCP — 3-Way Handshake (tầng Transport, TCP cổng đích `80`):** PC và Web Server (`192.168.15.243`) thực hiện bắt tay ba bước gồm **`SYN`** → **`SYN, ACK`** → **`ACK`** trên cổng 80.
  4. **Trao đổi HTTP (tầng Application, truyền qua kết nối TCP cổng `80`):** PC gửi **HTTP Request** (`GET / HTTP/1.1`) tới `192.168.15.243` và nhận lại **HTTP Response** (`200 OK`) chứa nội dung trang web để hiển thị trên trình duyệt.