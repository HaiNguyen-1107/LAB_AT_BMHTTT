# LAB 6 - AN TOÀN MẠNG VÀ GIÁM SÁT HỆ THỐNG

- **Họ và tên**: Nguyễn Xuân Hải
- **MSSV**: 1150070010
- **Lớp**: 11_ĐH_TMĐT
- **Project**: `Lab06` (Python 3.13.16, môi trường ảo `.venv`)
- **Môi trường**: Visual Studio Code, Windows 11, Npcap, `scapy`, `requests`, `psutil`, `python-telegram-bot`

## 1. Các phần đã hoàn thành

- **Chuẩn bị môi trường và chương trình khởi động**
  - Tạo môi trường ảo `.venv`, cài đặt đầy đủ 4 thư viện (`scapy 2.8.0`, `requests 2.34.2`, `psutil 7.2.2`, `python-telegram-bot 22.8`) từ `requirements.txt` và xác nhận `pip check` không có lỗi phụ thuộc.
  - Hoàn thành `hello.py`, `python_co_ban.py` và `kiem_tra_moi_truong.py`; xác nhận đã cài Npcap và nhận diện giao diện `Loopback Pseudo-Interface 1`.
- **Bài 01 - Tạo Web Server**
  - Hoàn thành cả 3 bậc: `webserver/webserver_b1.py` (trả văn bản), `webserver/webserver.py` (phân nhánh `/`, `/admin`, `/missing` với mã HTTP `200`/`404`), `webserver/webserver-html.py` cùng hai trang `index.html` và `admin.html`.
  - Thực hành tái hiện và khắc phục lỗi `IndentationError` trên bản sao `webserver/webserver_b1_loi.py`; chỉnh sửa thẻ `<h1>` trong `index.html` và kiểm tra cập nhật trên trình duyệt.
  - Xử lý xung đột cổng `8080` bằng biến môi trường `LAB6_PORT=18080`.
- **Bài 02 - Đối chiếu IP và MAC của gateway**
  - Hoàn thành `netscanner/network_scanner.py` trên mạng Wi-Fi riêng (`Phuoc Dat 5G`, IPv4 `192.168.1.123`, gateway `192.168.1.1`).
  - Thu được ARP Reply với MAC `7c:9f:07:ae:22:80` và đối chiếu trùng khớp với bảng `arp -a` (`7c-9f-07-ae-22-80`).
- **Bài 03 - Bắt gói TCP trên loopback**
  - Hoàn thành `netcapture/network_capture.py` lắng nghe trên `Loopback Pseudo-Interface 1` tại cổng `18080`.
  - Bắt được trọn vẹn bắt tay 3 bước TCP (`Flags=S`, `SA`, `A`) giữa cổng tạm `60356` và `18080`, cùng các gói dữ liệu `PA` và đóng kết nối `FA`.
- **Bài 04 - Kiểm tra cổng trước và sau khi dừng server**
  - Hoàn thành `portscanner/port_scanner.py` kiểm tra 3 cổng `80`, `443`, `18080` trên `127.0.0.1`.
  - Xác nhận cổng `18080` chuyển từ `OPEN` sang `CLOSED (refused)` sau khi dừng web server.
- **Bài 05 - Quan sát ping và chỉnh sửa bản sao ICMP**
  - Hoàn thành `icmp/icmp_listen.py`: bắt các cặp Echo Request (`Type=8`) và Echo Reply (`Type=0`) cùng `ID`/`Seq` từ `ping -n 3 127.0.0.1`, lưu gói gốc vào `icmp_original.pcap`.
  - Hoàn thành `icmp/icmp_change.py`: thay payload 32 byte thành `LAB6_MODIFIED` (13 byte), tổng độ dài IP mới `len=41`, tính lại IP checksum (`0x5e8f`) và ICMP checksum (`0xe468`), lưu `icmp_modified.pcap` ngoại tuyến và không phát lên mạng.
- **Bài 06 - Giám sát hệ thống và thông báo (Phần A và Phần E ngoại tuyến)**
  - Hoàn thành `monitor/monitor_b1.py` và `monitor/monitor.py`: thu thập 3 mẫu CPU, RAM, Disk, bộ đếm mạng cộng dồn `sent`/`recv` và 5 tiến trình vào `system_monitor.log`.
  - Hoàn thành nhánh ngoại tuyến `monitor/monitor-bot-offline.py`: tạo đủ 3 bản tin `Local` cách nhau 60 giây từ số liệu CPU/RAM thật.

## 2. Các phần chưa hoàn thành

- **Bài 06 - Mục B đến D (Gửi thông báo Telegram thật)**: Chưa tạo bot qua `@BotFather` và chưa chạy `get_chat_id.py`, `send_test.py`, `monitor-bot.py`. Bài chỉ kiểm tra tạo bản tin cục bộ bằng nhánh ngoại tuyến (`monitor-bot-offline.py`), chưa kiểm chứng việc gửi và nhận tin Telegram từ xa.
- **Phần 2 - Bài tập mở rộng**: Chưa thực hiện giao diện Tkinter kiểm tra cổng (`mo_rong/port_gui.py`) và bản sao bổ sung thông tin ổ đĩa (`monitor-bot-disk.py`).
