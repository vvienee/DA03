# TV2 · Định tuyến tĩnh, DHCP, DNS và Web

**Đầu ra** gồm `Lab.pkt`, `R1.txt`–`R3.txt`, bảng ping và DHCP, ảnh sơ đồ cuối, bộ ảnh Part 2 và lời giải năm câu hỏi.

## 1. Cấu hình địa chỉ tĩnh

1. Mở `Lab_Khung.pkt` do TV1 bàn giao. Dùng **File → Save As** để tạo `Lab_CauHinh.pkt` trong thư mục TV2.
2. Thay `X` trong các lệnh mẫu bằng XX thật. Dùng [bảng địa chỉ thiết bị](../00_Dung_chung/Dia_chi_thiet_bi.csv) làm đối chiếu trước khi nhập lệnh.
3. Trên từng router, mở **CLI**. Nếu được hỏi có dùng hộp thoại thiết lập ban đầu, chọn `no`. Nhập khối lệnh tương ứng.

### R1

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
show ip interface brief
```

### R2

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
show ip interface brief
```

### R3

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
show ip interface brief
```

Trên SW1–SW5 vào CLI, chạy `enable`, `configure terminal`, `hostname SW1` (đổi tên theo switch), `end`. Đề dùng switch mặc định và chỉ đổi hostname; bài lab dùng cổng FastEthernet và mỗi LAN đi vào một cổng router riêng.

Với từng PC và server, vào **Desktop → IP Configuration → Static**, điền IP Address, Subnet Mask và Default Gateway theo CSV. Hai server có DNS Server là `192.168.X.242`. Ví dụ PC-IT1 nhập IP `192.168.X.202`, mask `255.255.255.224`, gateway `192.168.X.193`.

Chụp `show ip interface brief` trên cả ba router, đánh dấu ba dòng `up/up` và IP của cổng đang dùng. Nếu hiện `administratively down`, kiểm `no shutdown`. Nếu hiện `down/down`, đối chiếu cáp, đầu nối, nguồn và trạng thái cổng hai đầu.

## 2. Thêm static routes và kiểm IP tĩnh

Trên từng router, vào `configure terminal`, nhập nhóm lệnh tương ứng rồi chạy `end`. Đề yêu cầu các route đích cụ thể qua next-hop, kể cả link `/30` ở xa.

```text
R1
ip route 192.168.X.128 255.255.255.192 192.168.X.250
ip route 192.168.X.224 255.255.255.240 192.168.X.250
ip route 192.168.X.240 255.255.255.248 192.168.X.250
ip route 192.168.X.252 255.255.255.252 192.168.X.250

R2
ip route 192.168.X.0   255.255.255.128 192.168.X.249
ip route 192.168.X.192 255.255.255.224 192.168.X.249
ip route 192.168.X.128 255.255.255.192 192.168.X.254
ip route 192.168.X.224 255.255.255.240 192.168.X.254

R3
ip route 192.168.X.0   255.255.255.128 192.168.X.253
ip route 192.168.X.192 255.255.255.224 192.168.X.253
ip route 192.168.X.240 255.255.255.248 192.168.X.253
ip route 192.168.X.248 255.255.255.252 192.168.X.253
```

Các dòng `R1`, `R2`, `R3` là nhãn nhóm lệnh. Chạy `show ip route` và `show running-config | include ip route` trên ba router. Mỗi router cần ba mạng `C` và bốn mạng `S`, có thể kèm dòng `L` cho IP cổng. Chụp ba bảng route, đánh dấu các dòng `C`, `S` và route đến link xa. Đối chiếu với ràng buộc của đề về static routing và default route.

Mở **Desktop → Command Prompt** trên mỗi PC, ping năm PC còn lại và hai server, điền hàng **Static** trong [Ping.csv](Ping.csv) bằng `OK` hoặc `FAIL`. Nếu lần đầu mất một gói, kiểm ARP và chạy lại. Khi lỗi lặp lại, kiểm theo thứ tự: IP/mask → ping gateway → link router → route tới mạng đích và route quay về → IP/gateway máy đích. Chuyển sang DHCP sau khi bảng static đạt.

## 3. Cấu hình DHCP và relay

Vào **DHCP-DNS → Services → DHCP**, chọn **On**. Điền từng pool dưới đây, nhấn **Add** hoặc **Save** theo giao diện, chọn lại pool để kiểm các trường. Các địa chỉ dạng `.y` thuộc `192.168.X.y`.

| Pool | Default Gateway | DNS Server | Start IP Address | Subnet Mask | Maximum Users | IP cấp cuối |
|---|---|---|---|---|---:|---|
| Sales | .1 | .242 | .2 | 255.255.255.128 | 100 | .101 |
| IT | .193 | .242 | .194 | 255.255.255.224 | 25 | .218 |
| Marketing | .129 | .242 | .130 | 255.255.255.192 | 50 | .179 |
| HR | .225 | .242 | .226 | 255.255.255.240 | 12 | .237 |

Đối chiếu IP cấp cuối bằng `start + số user − 1`. Mỗi dải bắt đầu sau gateway và kết thúc trước broadcast của LAN.

Trên **R1** và **R3**, cấu hình cùng khối dưới đây. Xác nhận bốn cổng tương ứng là cổng đi vào LAN có PC.

```text
configure terminal
interface FastEthernet0/0
 ip helper-address 192.168.X.242
exit
interface FastEthernet1/0
 ip helper-address 192.168.X.242
exit
end
show running-config | include helper
```

Mở **Desktop → IP Configuration** trên từng PC, chọn **DHCP**. Kiểm bằng `ipconfig /all` và dùng `ipconfig /renew` nếu chưa cấp được. Xem lần lượt relay trên cổng LAN, địa chỉ gateway trong pool, route giữa LAN và Server LAN, và trạng thái dịch vụ nếu PC nhận IP sai. Điền [DHCP_thuc_te.csv](DHCP_thuc_te.csv) bằng địa chỉ quan sát được. Sửa nhãn cạnh cả sáu PC trong sơ đồ theo bảng vừa ghi.

## 4. Cấu hình DNS và Web

1. Mở **DHCP-DNS → Services → DNS → On**. Thêm record kiểu **A** với tên `www.nhomXX.lab` và địa chỉ `192.168.X.243`, nhấn **Add**. Giữ DHCP và DNS trên máy này.
2. Mở **WEB → Services → HTTP**, bật **HTTP**. Chọn `index.html`, dán nội dung từ [index_mau.html](index_mau.html) sau khi thay MSSV, họ tên và tỷ lệ đóng góp thật, rồi **Save**. WEB chỉ chạy HTTP phục vụ bài.
3. Trên ít nhất một PC mỗi LAN (Sales, IT, Marketing, HR), chạy `ipconfig /all`, `nslookup www.nhomXX.lab` và mở **Desktop → Web Browser** với URL `http://www.nhomXX.lab`. Chụp ba kết quả trên mỗi LAN. Đánh dấu IP/gateway/DNS, địa chỉ `.243` trả về và bảng thành viên trên Web.
4. Kiểm cả sáu PC mở Web bằng tên, ping hai server và các PC còn lại. Điền các hàng **DHCP** trong bảng ping. Nếu mở được Web theo IP nhưng lỗi theo tên, kiểm trường DNS của client và A record trước.

## 5. Làm năm câu hỏi Part 2

Dùng một bản sao để thử xóa route hoặc đổi IP cổng. Quay về bản làm việc chính để xuất cấu hình cuối.

| Câu | Thao tác | Bằng chứng và cách giải thích |
|---|---|---|
| 1 · Số route | Đếm `S` trên ba router. Từ PC-S1 ping `192.168.X.254`. Trên bản sao, dùng tiền tố `no` trước lệnh route của R1 đến `192.168.X.252/30`, ping lại. | Ghi kết quả trước/sau và dòng route bị bỏ. Giải thích IP cổng R3 nằm trong subnet link xa. |
| 2 · Longest prefix match | Trên bản sao ở R2, dùng `no` trước hai route Sales/IT, rồi thêm `ip route 192.168.X.0 255.255.255.0 192.168.X.249`. Kiểm ping và bảng route. | Với đích Sales/IT, so khớp route /24 qua R1. Với Marketing/HR, đối chiếu /26 hoặc /28 qua R3 với /24. Ghi đường đi và kết quả thử. |
| 3 · IP trùng subnet | Trên bản sao, vào `interface FastEthernet1/0` của R1, thử `ip address 192.168.X.2 255.255.255.128` khi Fa0/0 đang dùng Sales. | Chụp thông báo IOS trả về, chỉ rõ hai cổng và phần subnet chồng lấn. |
| 4 · DHCP relay | Simulation → **Edit Filters** → giữ **DHCP**. Dùng PC phía R1 bắt đầu một lần cấp mới; nếu renew chỉ thấy DHCP Request, chuyển PC sang Static rồi chọn lại DHCP. Theo sự kiện Discover vào và ra R1. | Ghi Source IP, Destination IP và `giaddr` trước/sau relay từ PDU Details. Đối chiếu `giaddr` với gateway của pool. |
| 5 · Mở Web | Dùng PC truy cập tên Web, quan sát các sự kiện DNS, TCP, HTTP khi cần. | Với lần chưa cache DNS, trình bày truy vấn DNS (application, UDP đích 53), TCP handshake (transport, TCP đích 80), HTTP (application, qua TCP 80). Ghi thêm ARP nếu quan sát được. |

## 6. Xuất và bàn giao

1. Trên file chính, dùng `copy running-config startup-config` cho ba router, xác nhận khi được hỏi tên đích. Lưu lại file bằng **Save As** với tên `Lab.pkt` trong thư mục **Config** của bài nộp.
2. Trên từng router chọn **Config → GLOBAL → Settings → Running Config → Export** và đặt tên `R1.txt`, `R2.txt`, `R3.txt`. Nếu thiếu nút export, thử `terminal length 0` rồi `show running-config`, sao chép toàn bộ output vào TXT UTF-8. Nếu CLI vẫn phân trang, đi hết các trang.
3. Kiểm hostname, ba cổng, bốn static routes và relay đúng router. Mở lại `Lab.pkt` để kiểm IP DHCP, sơ đồ và Web. Chụp sơ đồ cuối, thêm ảnh zoom nếu cần.
4. Giao TV1 bảng ping, bảng DHCP, ảnh cấu hình và kiểm thử, ảnh sơ đồ cuối, lệnh đã dùng và nội dung năm câu hỏi. Báo TV3 vị trí `Lab.pkt` để sao chép và bắt đầu Part 3.
