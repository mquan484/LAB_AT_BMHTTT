# LAB 4: Trao đổi khóa Diffie-Hellman và TCP Socket

- **Họ tên:** Phạm Minh Quân
- **MSSV:** 1150080154
- **Lớp:** 11THMT

## Nội dung thực hiện

- **Bài 4.1 - Trao đổi khóa Diffie-Hellman & Mã hóa DES:**
  - Mô phỏng quy trình trao đổi khóa Diffie-Hellman 2048-bit giữa Alice (`frm_Alice`) và Bob (`frm_Bob`) qua thư mục cục bộ `data_lab4/` (`A.pub`, `B.pub` lưu khóa công khai Base64 X.509; `A.txt`, `B.txt` lưu khóa DES 8 byte dạng HEX).
  - Hai bên tự tính bí mật chung (`KeyAgreement`), đối chiếu dấu vân tay (`fingerprint` — 16 ký tự HEX đầu của SHA-256) và dẫn xuất khóa DES 8 byte (8 byte đầu của `SHA-256("LAB4-DES" || secret)`).
  - Form `frm_DESCS` dùng khóa DES 8 byte (16 ký tự HEX) của Alice hoặc Bob để mã hóa/giải mã văn bản bằng `DES/CBC/PKCS5Padding` (bản mã dạng `Base64(IV 8 byte || dữ liệu)`) và lưu/đọc bản mã qua tệp `descs_ciphertext.txt`.
- **Bài 4.2 - Kênh truyền TCP Socket bảo mật:**
  - Hiện thực giao thức bắt tay `SocketProtocol` trên cổng mặc định `12345`: Server gửi khóa công khai DH 2048-bit (Base64), Client sinh cặp khóa DH dùng chung tham số `(p, g)` và gửi lại khóa công khai.
  - Hai bên tính bí mật chung và dẫn xuất khóa phiên AES 128-bit (`16 byte` đầu của `SHA-256("LAB4-AES" || secret)`).
  - Hỗ trợ cả phiên bản dòng lệnh (`socket_Server`, `socket_Client`) và giao diện Swing (`frm_socket_Server` kết hợp `ServerWorker`, `frm_socket_Client`).
- **Cơ sở dữ liệu & Nhật ký thao tác:** Kết nối Microsoft SQL Server qua JDBC (`DbConfig`, `frm_KetNoiSQL`) để ghi nhận lịch sử sự kiện (`actor`, `action_name`, `result_status`) vào bảng `dbo.EventHistory` (`HistoryDao`) và hiển thị trên `frm_LichSu`.
- **Giao diện điều hướng:** Tích hợp menu chính `frm_Menu` mở trực tiếp các form của Bài 4.1, Bài 4.2, kết nối SQL Server và xem lịch sử.

## Môi trường và cách chạy

1. Cài đặt JDK 17 (hoặc mới hơn), Maven và Microsoft SQL Server (nếu dùng chức năng lưu lịch sử); mở dự án `LAB4_DHSocket` bằng Apache NetBeans hoặc IDE hỗ trợ Maven.
2. Cập nhật thư viện Maven (`mssql-jdbc`) và chạy lớp chính `week_04.frm_Menu` (phím `F6`).
3. Đối với Bài 4.2 chế độ dòng lệnh (CLI), chạy `week_04.socket_Server` trước, sau đó chạy `week_04.socket_Client` (mặc định kết nối `127.0.0.1:12345`, nhập `exit` để thoát). Với giao diện Swing, mở `4.2 Socket Server` rồi `4.2 Socket Client` từ `frm_Menu`.
4. Để lưu lịch sử thao tác, mở form **Kết nối SQL Server** (`frm_KetNoiSQL`), nhập thông tin kết nối tới database chứa bảng `dbo.EventHistory` và bấm **Test Connection** trước khi thực hiện các chức năng.

## Tệp bài làm

- `LAB4_DHSocket/`: mã nguồn ứng dụng Java Swing & CLI (Maven Project), thư mục `data_lab4/` (`A.pub`, `B.pub`, `A.txt`, `B.txt`) và tệp `descs_ciphertext.txt`.
- [Báo cáo thực hành](LAB4_11THMT_1150080154_PhamMinhQuan.docx).

## Lưu ý

- Bài 4.1 sử dụng `DES/CBC/PKCS5Padding` để minh họa trao đổi khóa cục bộ; kênh TCP Socket ở Bài 4.2 sử dụng `AES/GCM/NoPadding` để đảm bảo cả tính bí mật và tính toàn vẹn dữ liệu.
