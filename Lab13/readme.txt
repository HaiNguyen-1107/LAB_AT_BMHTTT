# LAB 4 - TRAO ĐỔI KHÓA DIFFIE–HELLMAN VÀ TCP SOCKET

* **Họ và tên:** Nguyễn Xuân Hải
* **MSSV:** 1150070010
* **Lớp:** 11_ĐH_TMĐT

- **Project:** `LAB4_DHSocket` (Java Maven - package `week_04`)
- **Môi trường:** Apache NetBeans, JDK 17+, Microsoft SQL Server (`mssql-jdbc`)

## 1. Các phần đã hoàn thành

- **Cấu trúc project & lớp dùng chung:**
  - Cấu hình `pom.xml` với thư viện `mssql-jdbc`.
  - `CryptoUtil.java`, `LocalExchange.java`, `FileTextIO.java`.
- **Cơ sở dữ liệu & kết nối SQL Server:**
  - Chuẩn bị CSDL `LAB4_DHSocket`, bảng `dbo.EventHistory` và tài khoản `lab4_user`.
  - `DbConfig.java`, `HistoryDao.java`.
  - Form `frm_KetNoiSQL.java` (kết nối SQL Server).
  - Form `frm_LichSu.java` (xem lịch sử thao tác).
- **Bài 4.1 - Giao thức Diffie–Hellman:**
  - Form `frm_Alice.java` (tạo khóa, trao đổi khóa công khai, tính bí mật chung, dẫn xuất khóa DES).
  - Form `frm_Bob.java` (tạo khóa, trao đổi khóa công khai, tính bí mật chung, dẫn xuất khóa DES).
  - Đã chạy được file, chưa kiểm thử quá trình trao đổi khóa.

## 2. Các phần chưa hoàn thành

- **Bài 4.1 - Mục C:** Chưa kiểm thử trao đổi khóa giữa Alice và Bob.
- **Bài 4.1 - Mục D:** Chưa làm form mã hóa và giải mã DES (`frm_DESCS.java`).
- **Bài 4.1 - Mục E:** Chưa kiểm tra Alice mã hóa, Bob giải mã.
- **Bài 4.2 - Diffie–Hellman với TCP Socket:** Chưa làm các lớp Socket Server, Socket Client và giao diện Swing.
- **Phần 3 - Menu chính:** Chưa làm (`frm_Menu.java`), chưa kiểm thử lịch sử thao tác SQL Server.
