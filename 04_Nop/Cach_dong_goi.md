# Chuẩn bị và kiểm tra gói nộp — Nhóm 15 (`25120267_25120258_25120270`)

## 1. Kiểm nội dung trước khi nén (Checklist QA của TV3)

- [ ] Thư mục gốc của bài nộp mang đúng tên **`25120267_25120258_25120270`** (khớp thứ tự TV1 – TV2 – TV3 trên trang đầu `Report.pdf` và bảng Web `http://www.nhom15.lab`).
- [ ] `Config/Lab.pkt` là bản TV2 đã hoàn tất chỉnh sửa theo `Chinh_sua_TV1_TV2.md` (6 PC nhận DHCP `.2, .3, .194, .130, .131, .226`, nhãn `PC-M1` hiện đủ `.130`, `index.html` là HTML cơ bản đủ `%` đóng góp tổng `100%`, `DHCP-DNS` đã tắt HTTP).
- [ ] `Config/R1.txt`, `Config/R2.txt`, `Config/R3.txt` đã xóa sạch dòng `router rip`, đủ hostname, 3 cổng, 4 static routes mỗi router và `ip helper-address 192.168.15.242` trên 4 cổng LAN của R1, R3.
- [ ] `Report.pdf` mở đọc tốt, trang đầu đủ MSSV, họ tên, tỷ lệ đóng góp tổng `100%`, đủ cả 3 phần (Part 1, Part 2, Part 3) với mọi ảnh bằng chứng đều có khung khoanh đỏ.

## 2. Cấu trúc bắt buộc khi mở file ZIP

```text
25120267_25120258_25120270.zip
└── 25120267_25120258_25120270/
    ├── Config/
    │   ├── Lab.pkt
    │   ├── R1.txt
    │   ├── R2.txt
    │   └── R3.txt
    └── Report.pdf
```

*(Không đưa các file CSV làm việc, thư mục ảnh rời hay `Lab_PhanTich.pkt` vào file `.zip` nộp bài).*

## 3. Lệnh PowerShell gom 5 file chuẩn và nén thành `.zip`

Sau khi TV2 cập nhật xong `Lab.pkt`, `R1.txt`–`R3.txt` và TV1 xuất `Report.pdf` đặt vào `d:\Project3\DA03\04_Nop\25120267_25120258_25120270\Report.pdf`, chạy khối lệnh sau trong **Windows PowerShell**:

```powershell
$nopDir = "d:\Project3\DA03\04_Nop\25120267_25120258_25120270"
New-Item -ItemType Directory -Force -Path "$nopDir\Config" | Out-Null

Copy-Item "d:\Project3\DA03\02_TV2_Dinh_tuyen_Dich_vu\Lab.pkt" -Destination "$nopDir\Config\Lab.pkt" -Force
Copy-Item "d:\Project3\DA03\02_TV2_Dinh_tuyen_Dich_vu\R\R1.txt" -Destination "$nopDir\Config\R1.txt" -Force
Copy-Item "d:\Project3\DA03\02_TV2_Dinh_tuyen_Dich_vu\R\R2.txt" -Destination "$nopDir\Config\R2.txt" -Force
Copy-Item "d:\Project3\DA03\02_TV2_Dinh_tuyen_Dich_vu\R\R3.txt" -Destination "$nopDir\Config\R3.txt" -Force

# Kiểm tra phải hiện đúng 5 file (Lab.pkt, R1.txt, R2.txt, R3.txt, Report.pdf):
Get-ChildItem -Path $nopDir -Recurse -File | Select-Object FullName, Length

# Nén thành 25120267_25120258_25120270.zip:
Compress-Archive -LiteralPath $nopDir -DestinationPath "$nopDir.zip" -Force
```
