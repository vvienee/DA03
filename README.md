# Project 3 · Hướng dẫn làm việc nhóm

## Bắt đầu trong 5 phút

1. Cả nhóm chọn người phụ trách **TV1**, **TV2** và **TV3** theo bảng bên dưới.
2. Điền MSSV, họ tên và tỷ lệ đóng góp vào [Thông tin nhóm](00_Dung_chung/Thong_tin_nhom.txt). Tổng đóng góp bằng 100%. Giữ cùng thứ tự thành viên trên trang đầu báo cáo, trang Web và tên gói nộp.
3. Tính **XX = tổng chữ số cuối của ba MSSV**. Các địa chỉ mẫu dùng `192.168.X.y`. Thay riêng `X` bằng giá trị XX thật, kể cả khi XX bằng 0. Tên DNS dùng `www.nhomXX.lab`, thay `XX` bằng cùng giá trị.
4. Mở [bảng VLSM](00_Dung_chung/VLSM.csv), [bảng IP thiết bị](00_Dung_chung/Dia_chi_thiet_bi.csv) và hướng dẫn của mình. Dùng Cisco Packet Tracer 8.2 trở lên.

## Phân công để làm song song

| Người | Có thể bắt đầu ngay | Khi nhận bàn giao | Đầu ra |
|---|---|---|---|
| [TV1 · VLSM và sơ đồ](01_TV1_VLSM_So_do/Huong_dan.md) | Tính XX, kiểm địa chỉ, dựng topology | Nhận ảnh và nội dung Part 2, Part 3 để ghép báo cáo | Hai bảng địa chỉ, `Lab_Khung.pkt`, `Report.pdf` |
| [TV2 · Định tuyến và dịch vụ](02_TV2_Dinh_tuyen_Dich_vu/Huong_dan.md) | Soạn lệnh router, các DHCP pool và nội dung Web theo địa chỉ mẫu | Cấu hình trên bản nhận từ TV1, kiểm định tuyến bằng IP tĩnh rồi chuyển sang DHCP | `Lab.pkt`, ba cấu hình TXT, ảnh sơ đồ cuối và bằng chứng Part 2 |
| [TV3 · Phân tích IP/MAC](03_TV3_Phan_tich_IP_MAC/Huong_dan.md) | Chuẩn bị bảng hop, bảng MAC và mẫu ghi ARP; làm quen với PDU Details trên mạng thử nếu có | Đo A, B, C trên bản sao của `Lab.pkt`; trả lời 7 câu Part 3 và đối chiếu ZIP | Bảng đo, ảnh có đánh dấu và nội dung Part 3 |

Mốc tham khảo của đề là 50 phút cho Part 1, 90 phút cho Part 2 và 40 phút cho Part 3. TV2 và TV3 có thể chuẩn bị song song ngay khi TV1 bắt đầu.

## Hai mốc bàn giao file Packet Tracer

| Mốc | Người gửi → người nhận | Điều kiện bàn giao |
|---|---|---|
| 1 · Sơ đồ khung | TV1 → TV2 | `00_Dung_chung/Lab_Khung.pkt` mở được, đúng thiết bị, cổng và loại cáp. Hai bảng địa chỉ đã có XX thật. |
| 2 · Mạng hoàn chỉnh | TV2 → TV3 và TV1 | `Lab.pkt` đã qua kiểm thử, 6 PC nhận DHCP, nhãn sơ đồ khớp IP thật. Gửi kèm bảng DHCP, ảnh sơ đồ và vị trí ba file cấu hình. |

TV2 dùng **File → Save As** để tạo bản làm việc từ sơ đồ của TV1. Từ mốc 1, TV2 giữ quyền chỉnh file mạng chính. Sau mốc 2, TV3 đặt tên `Lab_PhanTich.pkt` cho bản sao dùng đo. Nếu TV2 phải cập nhật mạng sau mốc 2, hai bên đối chiếu IP DHCP, sơ đồ và các kết quả liên quan trước khi chốt báo cáo.

## Chốt bài nộp

- TV1 ghép `Report.pdf` từ nội dung ba phần. Dùng nhất quán tiếng Việt hoặc tiếng Anh, giữ nguyên các thuật ngữ kỹ thuật như subnet mask, next-hop và TTL.
- TV2 đối chiếu ba file `show running-config` với `Lab.pkt` đưa vào gói nộp.
- TV3 mở ZIP để kiểm tên thư mục và đủ năm file theo [hướng dẫn đóng gói](04_Nop/Cach_dong_goi.md).
- Cả ba dùng bản `Lab.pkt` cuối để ôn vấn đáp. Mỗi người tự giải thích một phép tính VLSM, đọc một route, chỉ bốn cổng relay và giải thích một dòng trong bảng hop.
