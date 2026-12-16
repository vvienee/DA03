# Biên bản kiểm tra & Danh sách cần chỉnh sửa (TV1 & TV2)

**Thông tin nhóm đã kiểm tra (`XX = 15`):**
- **TV1:** `25120267` — Văn Thành Phát (`7`)
- **TV2:** `25120258` — Ma Thị Ngọc Diễm (`8`)
- **TV3:** `25120270` — Huỳnh Thị Ngọc Quyên (`0`)
- **`XX = 7 + 8 + 0 = 15`** · Block: `192.168.15.0/24` · Domain: `www.nhom15.lab`

---

## 1. Những phần đã làm ĐÚNG 100% (Giữ nguyên, không sửa)

- Phép tính `XX = 15`, toàn bộ 7 dòng chia mạng trong `00_Dung_chung/VLSM.csv` và bảng IP trong `00_Dung_chung/Dia_chi_thiet_bi.csv` chính xác tuyệt đối, không chồng lấn.
- 3 ảnh gắn module `NM-1FE-TX` (`R1-FastEthernet.png`, `R2-FastEthernet.png`, `R3-FastEthernet.png`) đúng cổng `FastEthernet1/0` và đã khoanh khung.
- Cấu hình IP 9 cổng Router đều `up/up` (3 ảnh `R*_interface.png` đã khoanh đỏ chuẩn).
- Cấu hình 12 tuyến `ip route` (4 tuyến/router), hội tụ đủ 7 mạng (`3 C + 4 S`), không dùng default route (3 ảnh `R*_route.png` đã khoanh đỏ chuẩn).
- Đặt `ip helper-address 192.168.15.242` đúng 4 cổng LAN có PC (`R1 Fa0/0`, `R1 Fa1/0`, `R3 Fa0/0`, `R3 Fa1/0`).
- 4 DHCP Pool (`Sales`, `Marketing`, `IT`, `HR`), IP DHCP cấp cho 6 PC (`.2`, `.3`, `.194`, `.130`, `.131`, `.226`) và bản ghi DNS `www.nhom15.lab -> 192.168.15.243` đều đúng 100%.

---

## 3. Danh sách chỉnh sửa của Thành viên 1 (`01_TV1_VLSM_So_do`)

- [ ] **1. Sửa nhãn IP của `PC-M1` bị che khuất trên ảnh sơ đồ (`So_do_cuoi.png`):**
  - *Hiện trạng:* Ở khung Marketing trên `So_do_cuoi.png`, hộp chữ `Fa0: 192.168.15.131` của `PC-M2` đè mất số `0` cuối của `PC-M1`, làm ảnh hiển thị thành **`Fa0: 192.168.15.13`** (sai IP thực tế là `192.168.15.130`).
  - *Cách sửa:* Phối hợp với TV2 trên file `Lab.pkt` cuối: kéo nhẹ hộp Note của `PC-M1` sang trái để hiện rõ `Fa0: 192.168.15.130` (nên vào thêm `Options → Preferences → tích Hide Device Model Labels` để chữ `2811` / `2960-24TT` không đè lên tên `R1..R3`, `SW1..SW5`), sau đó chụp lại `So_do_cuoi.png` ở độ phân giải đọc rõ mọi chữ.
- [ ] **2. Trình bày đầy đủ phép tính số bit host `h` khi ghép `Report.pdf` (1.0 điểm):**
  - *Hiện trạng:* Mới có file bảng `VLSM.csv`, chưa có phần diễn giải phép tính.
  - *Yêu cầu của Rubric (trang 9):* Phải ghi rõ phép tính `XX = 0 + 7 + 8 = 15` ở đầu báo cáo, viết phép tính tìm `h` nhỏ nhất sao cho `2^h - 2 >= hosts needed` và `prefix = /(32 - h)` cho **cả 7 subnet**, kèm nhận xét các dải địa chỉ nối tiếp liên tục từ `.0` đến `.255` không chồng lấn.
- [ ] **3. Định dạng bảng Ping đúng mẫu đề bài khi ghép `Report.pdf`:**
  - Dùng dữ liệu `OK` từ `Ping.csv` của TV2 để điền vào đúng mẫu bảng kiểm tra Ping 4 hàng (`PC-S1`, `PC-IT1`, `PC-M2`, `PC-HR1`) × 6 cột (`PC-S2`, `PC-IT1`, `PC-M1`, `PC-HR1`, `DHCP-DNS`, `WEB`) ở trang 5 đề bài.

---

## 4. Danh sách chỉnh sửa của Thành viên 2 (`02_TV2_Dinh_tuyen_Dich_vu`)

> **LƯU Ý QUAN TRỌNG KHI TV2 SỬA `Lab.pkt`:**
> TV3 đang dùng bản sao của `Lab.pkt` hiện tại để đo địa chỉ MAC và IP DHCP cho Part 3. Vì vậy khi mở `Lab.pkt` để sửa các mục bên dưới, TV2 **TUYỆT ĐỐI KHÔNG xóa hay kéo lại thiết bị Router / PC mới và không reset đổi IP DHCP của 6 PC** để giữ nguyên 100% địa chỉ MAC và IP!

- [ ] **1. Sửa `index.html` trên server `WEB` sang HTML cơ bản & Chụp bổ sung 4 ảnh Web Browser (`http://www.nhom15.lab`):**
  - *Hiện trạng:*
    1. Trong thư mục `hinh anh/` mới có ảnh `ipconfig /all` và `nslookup`, **đang thiếu hoàn toàn ảnh mở trình duyệt `Desktop → Web Browser → http://www.nhom15.lab`** trên 4 LAN (mục chấm 2.0 điểm).
    2. File `index_mau.html` (825 dòng) dùng Tailwind CDN online, Google Fonts, Canvas tuyết rơi và JS nhạc chuông — trình duyệt ảo trong Packet Tracer **không có Internet** và chỉ hỗ trợ thẻ HTML cơ bản (`<table>`, `<tr>`, `<td>`), ngoài ra cột đóng góp vẫn đang là `___%`.
  - *Cách sửa:* Mở `Lab.pkt` → chọn server **`WEB` → `Services` → `HTTP` → bật `HTTP: On` → bấm `edit` ở dòng `index.html`** → dán đoạn HTML cơ bản tương thích 100% với Packet Tracer dưới đây (nhớ điền số `%` đã chốt, tổng `100%`) rồi bấm **Save**:

    ```html
    <html>
    <head>
      <meta charset="utf-8">
      <title>Nhom 15 - Project 3</title>
    </head>
    <body>
      <center>
        <h2>PROJECT 3 - THONG TIN NHOM 15</h2>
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
        <p><b>Total Contribution: 100%</b></p>
      </center>
    </body>
    </html>
    ```
    *(Mẹo: Trình duyệt Packet Tracer đôi khi hiển thị lỗi font với dấu tiếng Việt Unicode tùy bản; kiểm tra trực tiếp trên `Web Browser` của PC trong Packet Tracer, nếu dấu tiếng Việt hiển thị đẹp thì dùng có dấu, nếu bị lỗi ký tự lạ thì dùng không dấu như mẫu trên nhưng giữ nhất quán).*
  - Sau khi Save, lần lượt mở **`PC-S1`, `PC-IT1`, `PC-M1`, `PC-HR1` → `Desktop` → `Web Browser`** → nhập `http://www.nhom15.lab` → bấm `Go` → chụp 4 ảnh `Web_PC-S1_browser.png`, `Web_PC-IT1_browser.png`, `Web_PC-M1_browser.png`, `Web_PC-HR1_browser.png` và **khoanh đỏ** thanh URL cùng bảng thành viên.

- [ ] **2. Xóa dòng `router rip` bị dư trong `R1` và `R2`, lưu cấu hình và xuất lại `R1.txt`, `R2.txt`:**
  - *Hiện trạng:* `R/R1.txt` (dòng 64) và `R/R2.txt` (dòng 62) đang có dòng `router rip`, vi phạm ràng buộc đề bài (*"no dynamic routing protocols (OSPF, RIP)"*).
  - *Cách sửa:* Mở CLI của **`R1`** và **`R2`** trong `Lab.pkt`, gõ chính xác:
    ```text
    enable
    configure terminal
    no router rip
    end
    copy running-config startup-config
    ```
    *(Nhấn `Enter` xác nhận `[startup-config]`).* Sau đó xuất lại `R1.txt` và `R2.txt`, mở file `.txt` kiểm tra đã mất hẳn dòng `router rip`.

- [ ] **3. Kiểm tra tắt dịch vụ thừa trên 2 Server:**
  - Đề trang 6 yêu cầu: *"Each server runs only its own services."*
  - Mở server **`DHCP-DNS` → `Services`**: chỉ bật `DHCP = On` và `DNS = On`; kiểm tra mục **`HTTP`** tắt cả HTTP và HTTPS sang **`Off`** (mặc định Packet Tracer bật sẵn HTTP).
  - Mở server **`WEB` → `Services`**: chỉ bật `HTTP = On`; kiểm tra `DHCP = Off` và `DNS = Off`.
  - Kéo lại nhãn Note của `PC-M1` trên sơ đồ không bị đè số `0`, bấm `Ctrl + S` lưu file `Lab.pkt` cuối và chụp lại `So_do_cuoi.png`.

- [ ] **4. Chụp bổ sung ảnh bằng chứng (đã khoanh đỏ) cho 5 câu hỏi trong `part2.md` (1.25 điểm):**
  Rubric trang 10 yêu cầu *"Answers to all 5 questions, **with evidence** (0.25 points each)"* và trang 9 quy định mọi ảnh bằng chứng phải được highlight. Thực hiện trên **bản sao nháp** (không lưu đè vào `Lab.pkt` chính):
  - **Câu 1:** Ảnh ping `192.168.15.254` từ `PC-S1` thành công trước khi xóa route, và ảnh ping thất bại sau khi gõ `no ip route 192.168.15.252 255.255.255.252 192.168.15.250` trên `R1` (khoanh đỏ lệnh/kết quả).
  - **Câu 2:** Ảnh `show ip route` trên `R2` sau khi thay 2 route Sales/IT bằng `ip route 192.168.15.0 255.255.255.0 192.168.15.249` và ảnh `tracert 192.168.15.130` (hoặc ping từ PC-S1 sang PC-M1) chứng minh gói đi Marketing/HR vẫn khớp `/26`, `/28` sang `R3` (`.254`).
  - **Câu 3:** Ảnh CLI trên `R1` khi gán `ip address 192.168.15.2 255.255.255.128` cho `Fa1/0` hiện thông báo `% 192.168.15.0 overlaps with FastEthernet0/0` (khoanh đỏ dòng thông báo lỗi).
  - **Câu 4:** Trong **Simulation** (chỉ lọc `DHCP`), chuyển `PC-S1` sang Static rồi bật lại DHCP, chụp 2 ảnh `PDU Details` của gói **DHCP Discover**:
    1. Trước khi vào `R1` (Inbound tại `R1`): khoanh đỏ `SRC IP: 0.0.0.0`, `DEST IP: 255.255.255.255`, `Client/Relay Agent IP (giaddr): 0.0.0.0`.
    2. Sau khi qua `R1` (Outbound tại `R1`): khoanh đỏ `SRC IP`, `DEST IP: 192.168.15.242` và `Relay Agent IP (giaddr): 192.168.15.1`. *(Lưu ý đối chiếu giá trị `SRC IP` thực tế trên ảnh Outbound xem là `192.168.15.1` hay `192.168.15.249` để ghi trong `part2.md` khớp 100% với ảnh!).*
  - **Câu 5:** Trong **Simulation** (lọc `ARP, DNS, TCP, HTTP`), mở `http://www.nhom15.lab` trên PC, chụp ảnh bảng **Event List** khoanh đỏ trình tự xuất hiện các gói `DNS` → `TCP` → `HTTP`.

- [ ] **5. Khoanh đỏ (highlight) bổ sung các ảnh cấu hình sẽ đưa vào báo cáo:**
  - Khoanh đỏ 4 dòng pool (`Marketing`, `HR`, `IT`, `Sales`) trong `DHCP_pool.png`.
  - Khoanh đỏ 2 dòng `ip helper-address 192.168.15.242` trong `R1_helper.png` và `R3_helper.png`.
  - Copy bộ 4 file sạch cuối cùng (`Lab.pkt`, `R1.txt`, `R2.txt`, `R3.txt`) vào thư mục nộp `04_Nop/25120267_25120258_25120270/Config/`.
