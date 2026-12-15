# LAB 6: An toàn mạng và giám sát hệ thống

- **Họ tên:** Phạm Minh Quân
- **MSSV:** 1150080154
- **Lớp:** 11THMT

## Nội dung thực hiện

- **Chuẩn bị môi trường & Python cơ bản (`hello.py`, `python_co_ban.py`, `kiem_tra_moi_truong.py`):** Thiết lập môi trường ảo `.venv` với Python 3.12.10, cài đặt các thư viện trong `requirements.txt` (`scapy`, `requests`, `psutil`, `python-telegram-bot`), kiểm tra driver Npcap và giao diện `Loopback Pseudo-Interface 1`.
- **Bài 01 - Tạo Web Server (`webserver/`):**
  - *Bậc 1 (`webserver_b1.py`):* Khởi tạo `HTTPServer` trên `127.0.0.1:8080` trả văn bản thuần (`text/plain; charset=utf-8`), kiểm tra lỗi thụt lề `IndentationError` trên bản sao `webserver_b1_loi.py`.
  - *Bậc 2 (`webserver.py`):* Phân nhánh đường dẫn `/` (`200 OK`), `/admin` (`200 OK`) và `/missing` (`404 Not Found`), kiểm chứng mã trạng thái trên trình duyệt (DevTools → Network) và Terminal.
  - *Bậc 3 (`webserver-html.py`, `index.html`, `admin.html`):* Đọc tệp HTML từ đĩa và trả về trình duyệt với `Content-Type: text/html; charset=utf-8`, điều hướng qua lại giữa trang chủ `/` và `/admin`.
- **Bài 02 - Đối chiếu IP và MAC của gateway (`netscanner/network_scanner.py`):** Xác định SSID (`Minh Quan`), IPv4 (`192.168.100.216`) và Default Gateway (`192.168.100.1`) của card `Wi-Fi` bằng `netsh wlan show interfaces` và `ipconfig`; gửi gói ARP qua Scapy (`srp`) và đối chiếu bảng `arp -a` (MAC gateway `04-d6-88-61-5b-5c`).
- **Bài 03 - Bắt gói TCP trên loopback (`netcapture/network_capture.py`):** Lắng nghe lưu lượng TCP trên `Loopback Pseudo-Interface 1` tại cổng `8080`, ghi nhận cặp cổng tạm, cờ `S` / `RA` và độ dài gói tin.
- **Bài 04 - Kiểm tra cổng trước và sau khi dừng server (`portscanner/port_scanner.py`):** Kiểm tra trạng thái 3 cổng (`80`, `443`, `8080`) trên `127.0.0.1` bằng `socket.create_connection`: cổng `8080` báo `OPEN` khi server chạy và chuyển sang `CLOSE (refused)` sau khi dừng bằng `Ctrl+C`.
- **Bài 05 - Quan sát ping và chỉnh sửa bản sao ICMP (`icmp/icmp_listen.py`, `icmp/icmp_change.py`):** Bắt các cặp Echo Request (`Type=8`) / Echo Reply (`Type=0`) cùng `ID=1`, `Seq=4..6` từ `ping -n 3 127.0.0.1` lưu ra `icmp_original.pcap`; đọc gói đã bắt, thay payload thành `LAB6_MODIFIED` (13 byte), để Scapy tính lại `len=41` và IP/ICMP checksum (`0xd2d5` / `0xe465`) rồi lưu ngoại tuyến ra `icmp_modified.pcap`.
- **Bài 06 - Giám sát hệ thống và gửi thông báo Telegram (`monitor/`):**
  - Đo nhanh CPU/RAM bằng `monitor_b1.py` và ghi nhật ký 3 mẫu đầy đủ (CPU, Memory, OS, Python, Disk, Network, 5 tiến trình đầu) ra `system_monitor.log` bằng `monitor.py`.
  - Thực hiện nhánh gửi Telegram thật (Phần B–D): tạo bot `@pmquan_bot` qua `@BotFather`, lấy Chat ID qua `get_chat_id.py`, gửi tin thử nghiệm qua `send_test.py` và gửi thành công 3 bản tin CPU/RAM định kỳ cách nhau 60 giây qua `monitor-bot.py`.
- **Phần 2 - Bài tập mở rộng (`mo_rong/port_gui.py`, `monitor/monitor-bot-disk.py`):** Xây dựng giao diện Tkinter `Lab 6 - Port Scanner` kiểm tra trực quan trạng thái `OPEN` / `CLOSED (refused)` của 3 cổng và chuẩn bị mã nguồn `monitor-bot-disk.py` bổ sung thông số Disk.

## Môi trường và cách chạy

1. Cài đặt Python 3.12, Visual Studio Code và Npcap (cần thiết cho các bài bắt gói 02, 03 và 05).
2. Giải nén tệp `Lab06_1150080154.zip`, mở thư mục `Lab06_1150080154` trong VS Code và mở PowerShell Terminal:
   ```powershell
   py -3.12 -m venv .venv
   .\.venv\Scripts\python.exe -m pip install -r requirements.txt
   .\.venv\Scripts\python.exe -m pip check
   ```
3. Kiểm tra môi trường trước khi chạy các bài mạng:
   ```powershell
   .\.venv\Scripts\python.exe .\kiem_tra_moi_truong.py
   ```
4. Thực thi từng bài bằng trình thông dịch trong `.venv` (ví dụ `.\.venv\Scripts\python.exe .\webserver\webserver-html.py`). Với các bài cần 2 Terminal (Bài 03, 04, 05 và Tkinter mở rộng), chạy server hoặc bộ lắng nghe ở Terminal A trước rồi chạy phần kiểm tra ở Terminal B.
5. Nếu cổng `8080` bị chiếm dụng, đặt biến môi trường `$env:LAB6_PORT = "18080"` ở tất cả các Terminal đang dùng cho Lab 6.

## Tệp bài làm

- [Mã nguồn đóng gói](Lab06_1150080154.zip): mã nguồn đầy đủ các bài `hello.py`, `python_co_ban.py`, `kiem_tra_moi_truong.py`, `requirements.txt` và 7 thư mục (`webserver`, `netscanner`, `netcapture`, `portscanner`, `icmp`, `monitor`, `mo_rong`), đã loại bỏ `.venv`, `__pycache__`, `.pcap` và `.log`.
- [Báo cáo thực hành](LAB6_11THMT_1150080154_PhamMinhQuan.docx).

## Lưu ý

- Chỉ thực hiện thử nghiệm trên địa chỉ `127.0.0.1` và mạng riêng được phép quản lý; không phát các gói ICMP đã chỉnh sửa lên mạng.
- Không lưu Bot Token hoặc Chat ID trong mã nguồn (nhập ẩn qua `getpass`); toàn bộ token, Chat ID và danh sách trò chuyện cá nhân đều đã được che trong ảnh báo cáo.
