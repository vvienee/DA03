# HƯỚNG DẪN CÁC BƯỚC CÒN LẠI TRONG PACKET TRACER CHO THÀNH VIÊN 2
**Người thực hiện:** Thành viên 02 — **Ma Thị Ngọc Diễm (`25120258`)**
**Phạm vi còn lại (~15 phút trên Cisco Packet Tracer):**
1. Cập nhật sạch file `02_TV2_Dinh_tuyen_Dich_vu/Lab.pkt` chính thức, chụp **4 ảnh `Web Browser`** và copy `Lab.pkt` sang thư mục nộp `04_Nop/25120267_25120258_25120270/Config/`.
2. Tạo bản sao nháp `Lab_Nhap_CauHoi.pkt` để chụp **7 ảnh bằng chứng (có khoanh đỏ)** cho 5 câu hỏi cuối Part 02.

> **LƯU Ý QUAN TRỌNG ĐỂ GIỮ KHỚP 100% DỮ LIỆU PART 3:**
> - Thực hiện đúng thứ tự: **Xong trọn vẹn Phần I trên `Lab.pkt` chính thức và lưu lại trước**, sau đó mới **`Save As...` ra file nháp `Lab_Nhap_CauHoi.pkt` để làm Phần II**.
> - Trên `Lab.pkt` chính thức, **TUYỆT ĐỐI KHÔNG xóa hay kéo lại Router / PC** và giữ nguyên 6 địa chỉ IP DHCP hiện tại (`PC-S1: .2`, `PC-S2: .3`, `PC-IT1: .194`, `PC-M1: .130`, `PC-M2: .131`, `PC-HR1: .226`).
> - Mọi ảnh chụp mới **BẮT BUỘC khoanh khung đỏ** đúng thông tin cần chứng minh và đặt **đúng chính xác tên file** bên dưới để `Report_Ban_Ghep_Day_Du.html` tự động hiển thị hình ngay lập tức.

---

## PHẦN I · Cập nhật `Lab.pkt` chính thức & Chụp 4 ảnh Web Browser

Mở file **`d:\Project3\DA03\02_TV2_Dinh_tuyen_Dich_vu\Lab.pkt`** bằng Cisco Packet Tracer, để ở chế độ **`Realtime`**, bấm **`Alt + D`** 2 lần cho mọi đèn cổng xanh hết rồi làm tuần tự 5 bước sau:

### Bước 1: Xóa cấu hình `router rip` trong `R1`, `R2` & Lưu Startup-Config

1. Mở **`R1` → tab `CLI`** → nhấn `Enter` → dán khối lệnh:
   ```text
   enable
   configure terminal
   no router rip
   end
   copy running-config startup-config
   ```
   *(Khi được hỏi `Destination filename [startup-config]?`, nhấn `Enter` xác nhận).*

2. Mở **`R2` → tab `CLI`** → nhấn `Enter` → dán khối lệnh:
   ```text
   enable
   configure terminal
   no router rip
   end
   copy running-config startup-config
   ```
   *(Nhấn `Enter` xác nhận).*

3. Mở **`R3` → tab `CLI`** → lưu cấu hình khởi động:
   ```text
   enable
   copy running-config startup-config
   ```
   *(Nhấn `Enter` xác nhận).*

4. Kiểm tra nhanh **5 Switch (`SW1`..`SW5`)**: mở tab `CLI` từng switch, nhấn `Enter`:
   - Nếu dấu nhắc đã hiện đúng `SW1#`..`SW5#` (hoặc `SW1>`..`SW5>`): gõ `enable` → `copy running-config startup-config` (`Enter`).
   - Nếu switch nào còn tên mặc định `Switch>`: đổi tên và lưu lại bằng:
     ```text
     enable
     configure terminal
     hostname SW1
     end
     copy running-config startup-config
     ```
     *(Thay `SW1` bằng đúng tên `SW1`..`SW5`).*

---

### Bước 2: Tắt dịch vụ thừa trên 2 Server

1. Mở máy chủ **`DHCP-DNS` → tab `Services`**:
   - Mục **`HTTP`**: chuyển cả **`HTTP`** và **`HTTPS`** sang **`Off`**.
   - Kiểm tra **`DHCP = On`** và **`DNS = On`** (có bản ghi `www.nhom15.lab` trỏ tới `192.168.15.243`). Đóng cửa sổ `DHCP-DNS`.
2. Mở máy chủ **`WEB` → tab `Services`**:
   - Kiểm tra **`DHCP = Off`** và **`DNS = Off`**.
   - Mục **`HTTP`**: để **`HTTP = On`** (tắt `HTTPS = Off`).

---

### Bước 3: Dán mã HTML chuẩn vào server `WEB`

1. Mở file đã tạo sẵn **`d:\Project3\DA03\02_TV2_Dinh_tuyen_Dich_vu\index_packet_tracer.html`** bằng Notepad → bấm `Ctrl + A` → `Ctrl + C` để copy toàn bộ mã HTML.
2. Trong cửa sổ **`WEB` → `Services` → `HTTP`**:
   - Bấm nút **`(edit)`** ở dòng **`index.html`**.
   - Xóa hết nội dung cũ (`Ctrl + A` → `Delete`), dán mã HTML vừa copy (`Ctrl + V`) → bấm **`Save`** → chọn **`Yes`** ghi đè → đóng cửa sổ `WEB`.

---

### Bước 4: Chụp 4 ảnh `Web Browser` trên đại diện 4 mạng LAN

Lần lượt thực hiện trên 4 máy **`PC-S1`** (Sales), **`PC-IT1`** (IT), **`PC-M1`** (Marketing) và **`PC-HR1`** (HR):

1. Mở PC → tab **`Desktop`** → **`Web Browser`**.
2. Nhập vào ô **URL**:
   ```text
   http://www.nhom15.lab
   ```
   rồi bấm **`Go`**.
3. Khi bảng 3 thành viên (tổng `100%`) hiển thị, bấm **`Win + Shift + S`** chụp cả tiêu đề cửa sổ tên PC, thanh URL và bảng thành viên.
4. Dùng bút đỏ **khoanh đỏ 2 vị trí**:
   - Thanh địa chỉ **`http://www.nhom15.lab`**
   - **Bảng thông tin 3 thành viên (tổng 100%)**
5. Lưu đủ 4 ảnh vào thư mục **`d:\Project3\DA03\02_TV2_Dinh_tuyen_Dich_vu\hinh anh\`** với đúng tên:
   - `Web_PC-S1_browser.png`
   - `Web_PC-IT1_browser.png`
   - `Web_PC-M1_browser.png`
   - `Web_PC-HR1_browser.png`

---

### Bước 5: Lưu `Lab.pkt` chính thức & Copy sang thư mục nộp `Config/`

1. Lướt chuột kiểm tra nhanh 6 PC vẫn giữ nguyên IP DHCP: `PC-S1` (`.2`), `PC-S2` (`.3`), `PC-IT1` (`.194`), `PC-M1` (`.130`), `PC-M2` (`.131`), `PC-HR1` (`.226`).
2. Nhấn **`Ctrl + S`** để lưu file **`Lab.pkt`** chính thức.
3. Copy đè file `Lab.pkt` vừa lưu vào thư mục nộp `04_Nop/25120267_25120258_25120270/Config/` *(3 file `R1.txt`, `R2.txt`, `R3.txt` sạch đã được chuẩn bị sẵn trong đó)* bằng lệnh PowerShell:
   ```powershell
   Copy-Item "d:\Project3\DA03\02_TV2_Dinh_tuyen_Dich_vu\Lab.pkt" -Destination "d:\Project3\DA03\04_Nop\25120267_25120258_25120270\Config\Lab.pkt" -Force
   ```

---

## PHẦN II · Chụp 7 ảnh bằng chứng cho 5 câu hỏi Part 02 (Làm trên BẢN SAO NHÁP!)

> **CẢNH BÁO:** Trước khi làm Phần II, trong Packet Tracer vào **`File → Save As...`** lưu thành một file nháp riêng tên **`Lab_Nhap_CauHoi.pkt`**. Mọi thao tác thử nghiệm dưới đây **chỉ làm trên `Lab_Nhap_CauHoi.pkt`**, tuyệt đối không sửa vào `Lab.pkt` chính thức đã chốt ở Phần I!

---

### 1. Ảnh Câu 01 (`Cau1_Ping_Truoc_Sau.png`)
1. Ở chế độ **`Realtime`** trên `Lab_Nhap_CauHoi.pkt`, mở **`PC-S1` → `Desktop` → `Command Prompt`**, gõ:
   ```text
   ping 192.168.15.254
   ```
   *(Thấy `Reply from 192.168.15.254...` thành công; giữ nguyên cửa sổ Command Prompt này).*
2. Mở **`R1` → `CLI`**, xóa route tới liên kết `R2–R3`:
   ```text
   enable
   configure terminal
   no ip route 192.168.15.252 255.255.255.252 192.168.15.250
   end
   ```
3. Quay lại **Command Prompt của `PC-S1`**, gõ tiếp:
   ```text
   ping 192.168.15.254
   ```
   *(Thấy `Reply from 192.168.15.1: Destination host unreachable.` hoặc `Request timed out.`).*
4. Chụp màn hình Command Prompt thấy rõ **cả lần ping trước (thành công) và lần ping sau (thất bại)** → **khoanh đỏ** 2 kết quả → lưu thành **`hinh anh/Cau1_Ping_Truoc_Sau.png`**.
5. Khôi phục lại route trên `R1 → CLI` để làm tiếp Câu 2:
   ```text
   configure terminal
   ip route 192.168.15.252 255.255.255.252 192.168.15.250
   end
   ```

---

### 2. Hai ảnh Câu 02 (`Cau2_R2_Route_24.png` và `Cau2_Tracert_Marketing.png`)
1. Mở **`R2` → `CLI`**, gõ:
   ```text
   enable
   configure terminal
   no ip route 192.168.15.0 255.255.255.128 192.168.15.249
   no ip route 192.168.15.192 255.255.255.224 192.168.15.249
   ip route 192.168.15.0 255.255.255.0 192.168.15.249
   end
   show ip route
   ```
2. **Chụp ảnh 1 (`hinh anh/Cau2_R2_Route_24.png`):** Chụp bảng `show ip route` trên `R2`, **khoanh đỏ** dòng tuyến gộp `S 192.168.15.0/24 [1/0] via 192.168.15.249` và 2 dòng tuyến chi tiết `192.168.15.128/26`, `192.168.15.224/28` qua `192.168.15.254`.
3. Mở **`PC-S1` → `Command Prompt`**, gõ:
   ```text
   tracert 192.168.15.130
   ```
4. **Chụp ảnh 2 (`hinh anh/Cau2_Tracert_Marketing.png`):** **Khoanh đỏ** dòng hop đi qua **`192.168.15.254`** (`R3`) tới `192.168.15.130`.

---

### 3. Ảnh Câu 03 (`Cau3_R1_Overlap.png`)
1. Mở **`R1` → `CLI`**, thử gán địa chỉ cùng subnet Sales cho cổng `Fa1/0`:
   ```text
   enable
   configure terminal
   interface FastEthernet1/0
   ip address 192.168.15.2 255.255.255.128
   ```
2. **Chụp ảnh (`hinh anh/Cau3_R1_Overlap.png`):** Chụp lệnh vừa gõ kèm thông báo lỗi, **khoanh đỏ** dòng `% 192.168.15.0 overlaps with FastEthernet0/0` → gõ `end`.

---

### 4. Hai ảnh Câu 04 (`Cau4_DHCP_Truoc_R1.png` và `Cau4_DHCP_Sau_R1.png`)
1. Chuyển sang **`Simulation`** (góc dưới bên phải):
   - Bấm **`Edit Filters`** → bấm **`Show All/None`** bỏ tích tất cả → tab **`IPv4`** chỉ tích chọn **`DHCP`**.
   - Kiểm tra `Visible Events` chỉ hiện **`DHCP`** → bấm **`Reset Simulation`**.
2. Mở **`PC-S1` → `Desktop` → `IP Configuration`**: chọn **`Static`**, đợi 1 giây rồi chọn lại **`DHCP`** *(để phát sinh gói `DHCP Discover`)*.
3. Bấm **`Capture / Forward` (`Alt + C`, nút `▶|`)** **2 lần** cho gói `DHCP` đi qua `SW1` tới **`R1`** (dòng **`SW1 | R1 | DHCP`**).
4. Nhấp mở ô màu của dòng **`SW1 | R1 | DHCP`** (`PDU Information at Device: R1`):
   - **Chụp ảnh 1 (`hinh anh/Cau4_DHCP_Truoc_R1.png`):** Chọn tab **`Inbound PDU Details`**, kéo thấy khung `IP` và `DHCP`, **khoanh đỏ 3 ô:** `SRC IP: 0.0.0.0`, `DST IP: 255.255.255.255`, và `RELAY AGENT IP: 0.0.0.0`.
   - **Chụp ảnh 2 (`hinh anh/Cau4_DHCP_Sau_R1.png`):** Chọn tab **`Outbound PDU Details`**, **khoanh đỏ 3 ô:** `SRC IP`, `DST IP: 192.168.15.242`, và `RELAY AGENT IP: 192.168.15.1`.
5. Bấm về **`Realtime`** để `PC-S1` hoàn tất nhận lại IP.

---

### 5. Ảnh Câu 05 (`Cau5_Web_EventList.png`)
1. Đóng `Lab_Nhap_CauHoi.pkt` (**chọn `No` không lưu**), mở lại `Lab.pkt` đã chốt ở Phần I rồi `File → Save As... → Lab_Nhap_CauHoi.pkt` lần nữa (để có bảng định tuyến sạch và Web HTML chuẩn), bấm `Alt + D` 2 lần ở **`Realtime`**.
2. Mở **`PC-S1` → `Desktop` → `Command Prompt`**, xóa cache DNS:
   ```text
   ipconfig /flushdns
   ```
   *(Đóng Command Prompt).*
3. Bấm sang **`Simulation`** → **`Edit Filters`**:
   - Bấm **`Show All/None`** bỏ tích tất cả.
   - Tab **`IPv4`**: tích chọn **`DNS`** và **`TCP`**.
   - Tab **`Misc`**: tích chọn **`HTTP`**.
   - Kiểm tra `Visible Events` hiện **`DNS, HTTP, TCP`** → bấm **`Reset Simulation`**.
4. Mở **`PC-S1` → `Desktop` → `Web Browser`** → nhập `http://www.nhom15.lab` → bấm **`Go`**.
5. Bấm **`Alt + C`** (nút `▶|`) liên tục từng bước (~30–40 lần) cho tới khi trên `Event List` xuất hiện đủ cả 3 đợt gói tin **`DNS`** → **`TCP`** → **`HTTP`**.
6. Kéo rộng bảng **`Event List`**, chụp màn hình và **khoanh đỏ 3 cụm giao thức theo đúng thứ tự `1. DNS` → `2. TCP` → `3. HTTP`**, lưu thành **`hinh anh/Cau5_Web_EventList.png`**.
7. Đóng Packet Tracer và **xóa bỏ file nháp `Lab_Nhap_CauHoi.pkt`**.

---

## PHẦN III · Kiểm tra tự động lên hình & Chốt nộp

1. Mở file **`d:\Project3\DA03\Report_Ban_Ghep_Day_Du.html`** bằng trình duyệt Chrome / Edge và cuộn kiểm tra mục **2.3** và **2.4**: toàn bộ **11 ảnh vừa lưu** vào `02_TV2_Dinh_tuyen_Dich_vu/hinh anh/` sẽ tự động hiển thị đầy đủ (không còn bất kỳ khung cảnh báo đỏ nào).
2. Báo TV1 (`25120267` — Văn Thành Phát) bấm `Ctrl + P → Save as PDF` từ `Report_Ban_Ghep_Day_Du.html` để lưu thành **`d:\Project3\DA03\04_Nop\25120267_25120258_25120270\Report.pdf`**, sau đó nén thư mục `25120267_25120258_25120270` thành `25120267_25120258_25120270.zip` là hoàn tất 100%.
