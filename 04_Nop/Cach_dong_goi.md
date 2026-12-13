# Chuẩn bị và kiểm tra gói nộp

## 1. Kiểm nội dung trước khi nén

- [ ] Tên thư mục dùng ba MSSV thật đúng thứ tự trên trang đầu báo cáo, nối bằng dấu gạch dưới.
- [ ] `Lab.pkt` là bản TV2 đã hoàn tất Part 2. Mở lại kiểm 6 PC dùng DHCP, nhãn khớp địa chỉ thực tế, ping đến server được và mở Web bằng tên.
- [ ] `R1.txt`, `R2.txt`, `R3.txt` chứa `show running-config` của đúng bản `Lab.pkt`. Kiểm hostname, ba cổng đang dùng, bốn route mỗi router và helper trên R1/R3.
- [ ] `Report.pdf` mở được. Trang đầu đủ MSSV, họ tên và tỷ lệ đóng góp, khớp Web và tổng 100%.
- [ ] Báo cáo có đủ bảng VLSM, sơ đồ, kiểm thử Part 2, năm câu Part 2, số đo ba kịch bản và bảy câu Part 3. Các trường dùng làm bằng chứng được đánh dấu trên ảnh. Mọi địa chỉ và kết luận khớp bản lab nộp.

## 2. Cấu trúc cần thấy khi mở ZIP

```text
MSSV1_MSSV2_MSSV3.zip
└── MSSV1_MSSV2_MSSV3/
    ├── Config/
    │   ├── Lab.pkt
    │   ├── R1.txt
    │   ├── R2.txt
    │   └── R3.txt
    └── Report.pdf
```

Đặt `Report.pdf` cùng cấp với thư mục `Config/`. Ảnh, CSV làm việc và bản `Lab_PhanTich.pkt` nằm trong thư mục thành viên. ZIP nộp chứa đúng cây ở trên.

## 3. Nén và kiểm tra

1. Trong `04_Nop`, đổi thư mục `MSSV1_MSSV2_MSSV3` sang tên theo MSSV thật.
2. Với File Explorer, chọn chính thư mục đó và dùng chức năng nén ZIP. Với PowerShell, chạy lệnh sau từ `04_Nop` sau khi thay tên mẫu bằng ba MSSV thật.

   ```powershell
   $groupFolder = 'MSSV1_MSSV2_MSSV3'
   Compress-Archive -LiteralPath $groupFolder -DestinationPath "${groupFolder}.zip"
   ```

3. Mở ZIP. Lớp ngoài cùng phải có một thư mục mang tên nhóm và bên trong có đúng năm file như sơ đồ. Mở thử PDF và kiểm các cấu hình TXT. Có thể giải nén vào một thư mục kiểm riêng để mở thử `Lab.pkt`.
4. Nộp một file `.zip` có tên trùng với thư mục gốc bên trong.
