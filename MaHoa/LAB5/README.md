# LAB 5: Hàm băm, chứng chỉ số và BCrypt

- **Họ tên:** Phạm Minh Quân
- **MSSV:** 1150080154
- **Lớp:** 11THMT

## Nội dung thực hiện

- **Bài 5.1 - Hàm băm MD5 (`frm_MD5`, `MD5Util`):** Triển khai hàm băm MD5 (128-bit = 32 ký tự HEX), kiểm chứng giá trị chuẩn của `"abc"`, chuỗi rỗng `""`, hiệu ứng tuyết lở (`"abc"` → `"abd"`) và tính cố định độ dài đầu ra với văn bản tiếng Việt dài.
- **Bài 5.2 - Họ hàm băm SHA (`frm_SHA`, `SHAUtil`):** Tính đồng thời giá trị băm SHA-1 (40 HEX), SHA-256 (64 HEX) và SHA-512 (128 HEX) qua `MessageDigest` chuẩn UTF-8 (`HashUtil`) và tự động ghi nhật ký vào SQL Server.
- **Bài 5.3 - Kiểm tra tính toàn vẹn tệp tin (`frm_FileHash`, `FileHashUtil`):** Đọc luồng tệp theo từng khối 8 KB để tính mã băm SHA-256 cho `hopdong.txt`, lưu tệp đối chiếu `hopdong.txt.sha256` theo định dạng `sha256sum`, xác minh trạng thái `MATCH` / `MISMATCH` khi nội dung tệp bị sửa đổi hoặc khôi phục.
- **Bài 5.4 - Chứng chỉ số X.509 tự ký (`frm_SSL`, `SSLUtil`):** Sinh cặp khóa RSA 2048-bit và chứng chỉ X.509 v3 tự ký (`Issuer = Subject`, chữ ký `SHA256withRSA`, hạn 365 ngày) bằng thư viện BouncyCastle (`bcpkix`), xuất tệp PEM (`lab5_certificate.crt`), kiểm chứng bằng Windows Certificate Viewer và lệnh `certutil -dump`.
- **Bài 5.5 - Băm mật khẩu bằng BCrypt (`frm_BCrypt`, `BCryptUtil`, `UserDao`):** Băm mật khẩu bằng thư viện `jBCrypt` (`cost = 12`, tự sinh salt ngẫu nhiên 128-bit, chuỗi kết quả 60 ký tự dạng `$2a$12$...`), kiểm tra ràng buộc độ dài tối thiểu 8 ký tự, xác minh mật khẩu đúng/sai và tích hợp đăng ký / đăng nhập qua bảng `dbo.PasswordUsers`.
- **Cơ sở dữ liệu & Nhật ký thao tác:** Kết nối Microsoft SQL Server qua JDBC (`DbConfig`, `frm_KetNoiSQL`) để lưu lịch sử băm (`dbo.HashHistory`), tài khoản BCrypt (`dbo.PasswordUsers`), thông tin chứng chỉ (`dbo.CertificateHistory`) qua `HistoryDao` và hiển thị trên `frm_LichSu`.
- **Giao diện điều hướng:** Tích hợp menu chính `frm_Menu` mở trực tiếp các bài 5.1 – 5.5, form kết nối SQL Server và xem lịch sử băm.

## Môi trường và cách chạy

1. Cài đặt JDK 17 (hoặc mới hơn), Maven và Microsoft SQL Server (cổng `14333`, bật TCP/IP và Mixed Mode); mở dự án Maven `LAB5_HamBam` bằng Apache NetBeans hoặc IDE hỗ trợ Maven.
2. Chạy `03_SQL_SERVER/01_TAO_CSDL.sql` trên SSMS để tạo database `LAB5_HamBam` cùng 3 bảng (`dbo.HashHistory`, `dbo.PasswordUsers`, `dbo.CertificateHistory`), sau đó chạy `03_SQL_SERVER/02_TAO_TAI_KHOAN.sql` để tạo tài khoản `lab5_user` và cấp quyền `SELECT`, `INSERT`.
3. Thực hiện **Clean and Build** (`Shift + F11`) để tải các thư viện Maven (`mssql-jdbc`, `bcprov-jdk18on`, `bcpkix-jdk18on`, `jbcrypt`) và chạy lớp chính `week_05.frm_Menu` (phím `F6`).
4. Mở form **Kết nối SQL Server** (`frm_KetNoiSQL`), nhập thông tin kết nối và bấm **Test Connection** trước khi chạy các chức năng 5.1 – 5.5. Dùng `03_SQL_SERVER/03_KIEM_TRA.sql` trong SSMS để đối chiếu dữ liệu cả 3 bảng.

## Tệp bài làm

- `LAB5_HamBam/`: mã nguồn ứng dụng Java Swing (Maven Project).
- `03_SQL_SERVER/`: các script tạo database, tài khoản phân quyền và kiểm tra dữ liệu SQL Server.
- `hopdong.txt`, `hopdong.txt.sha256`: tệp văn bản và tệp mã băm SHA-256 kiểm tra toàn vẹn (Bài 5.3).
- `lab5_certificate.crt`: chứng chỉ số X.509 tự ký xuất từ Bài 5.4.
- [Báo cáo thực hành](LAB5_11THMT_1150080154_PhamMinhQuan.docx).

## Lưu ý

- MD5 (128-bit) và SHA-1 (160-bit) đã bị phá va chạm nên chỉ dùng phục vụ học tập; thực tế sử dụng SHA-256 / SHA-512 cho kiểm tra toàn vẹn và chữ ký số.
- Chứng chỉ X.509 tự ký chỉ dùng trong môi trường thử nghiệm; với mật khẩu người dùng, luôn lưu chuỗi băm chậm có salt như BCrypt (không lưu mật khẩu gốc và không dùng MD5/SHA thuần).
