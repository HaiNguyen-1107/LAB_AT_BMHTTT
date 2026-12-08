# LAB 5 - HÀM BĂM, CHỨNG CHỈ SỐ VÀ BCRYPT

- **Họ và tên** Nguyễn Xuân Hải
- **MSSV** 1150070010
- **Lớp** 11_ĐH_TMĐT
- **Project** `LAB5_HamBam` (Java Maven, package `week_05`)
- **Môi trường** Apache NetBeans, JDK 17+, Microsoft SQL Server

## 1. Các phần đã hoàn thành

- **Cấu trúc project và lớp dùng chung**
  - Cấu hình `pom.xml` với các thư viện `mssql-jdbc`, Bouncy Castle và `jbcrypt`.
  - Tạo `HashUtil.java` để băm văn bản UTF-8 và tệp, `FileTextIO.java` để đọc và lưu tệp văn bản.
- **Cơ sở dữ liệu và kết nối SQL Server**
  - Cấu hình kết nối đến CSDL `LAB5_HamBam` bằng tài khoản `lab5_user`.
  - Tạo `DbConfig.java` để quản lý thông tin kết nối và `HistoryDao.java` để ghi, đọc lịch sử thao tác.
  - Tạo form `frm_KetNoiSQL.java` để kết nối SQL Server và `frm_LichSu.java` để xem lịch sử băm.
- **Bài 5.1 - Hàm băm MD5**
  - Tạo `MD5Util.java` và form `frm_MD5.java` để băm văn bản bằng MD5.
- **Bài 5.2 - Các hàm băm SHA**
  - Tạo `SHAUtil.java` và form `frm_SHA.java` để băm văn bản bằng SHA-1, SHA-256 và SHA-512.
- **Bài 5.3 - Kiểm tra tính toàn vẹn tệp**
  - Tạo `FileHashUtil.java` và form `frm_FileHash.java` để tính SHA-256, lưu mã băm vào tệp `.sha256` và kiểm tra `MATCH` hoặc `MISMATCH`.
- **Bài 5.4 - Mục B. Tạo lớp xử lý chứng chỉ X.509**
  - Đã tạo `SSLUtil.java` để tạo chứng chỉ X.509 tự ký bằng RSA 2048 bit và `SHA256withRSA`. Lớp hỗ trợ chuyển chứng chỉ sang định dạng PEM và tính vân tay SHA-256.

## 2. Các phần chưa hoàn thành

- **Bài 5.4 - Mục C đến E** Chưa tạo form `frm_SSL.java`, chưa gắn chức năng tạo và lưu chứng chỉ, chưa kiểm thử tệp chứng chỉ xuất ra.
- **Bài 5.5 - Băm mật khẩu bằng BCrypt** Chưa tạo `BCryptUtil.java`, `UserDao.java` và form `frm_BCrypt.java`. Chưa thực hiện kiểm thử băm, xác minh mật khẩu, đăng ký và đăng nhập qua SQL Server.
- **Phần 3 - Menu chính và kiểm tra SQL Server** Chưa tạo `frm_Menu.java`. Chưa chạy lại các chức năng từ menu trong cùng phiên kết nối SQL Server để kiểm tra dữ liệu ở `dbo.HashHistory`, `dbo.PasswordUsers` và `dbo.CertificateHistory`.
