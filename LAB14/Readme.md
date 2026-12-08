# LAB 14 (LAB 5): HÀM BĂM, CHỨNG CHỈ SỐ X.509 VÀ BCRYPT

* **Họ và tên:** Bùi Ngọc Huy
* **MSSV:** 1150080137
* **Lớp:** 11\_ĐH\_CNPM2
* **Môn học:** An toàn và Bảo mật Hệ thống thông tin
* **Bài thực hành:** **LAB 14** – Hàm băm, Chứng chỉ số X.509 và BCrypt (tương ứng nội dung Lab 5)
* **Video Demo (Lab 14):** <https://youtu.be/FQwpALwTt_Q>

## 1. Mục tiêu bài thực hành (Lab 14)

**Mục tiêu tổng quát:** Vận dụng kiến thức về hàm băm mật mã học, chứng chỉ số X.509 và kỹ thuật lưu trữ mật khẩu an toàn để xây dựng ứng dụng Java Swing tích hợp Microsoft SQL Server.

**Các mục tiêu cụ thể:**

* Hiểu nguyên lý và đặc điểm của các hàm băm MD5 ($128\text{ bit}$), SHA-1 ($160\text{ bit}$), SHA-256 ($256\text{ bit}$) và SHA-512 ($512\text{ bit}$).
* Kiểm tra tính toàn vẹn của tệp tin bằng SHA-256 thông qua tệp sidecar `.sha256` (đối chiếu `MATCH` / `MISMATCH`).
* Tạo và kiểm tra chứng chỉ số X.509 tự ký sử dụng cặp khóa RSA $2048\text{ bit}$ và thuật toán ký `SHA256withRSA` (xuất chuẩn PEM).
* Sử dụng BCrypt (`jBCrypt`, cost $12$, salt ngẫu nhiên $128\text{ bit}$) để băm và xác thực mật khẩu an toàn.
* Xây dựng chức năng đăng ký, đăng nhập và lưu trữ lịch sử thao tác trên Microsoft SQL Server (3 bảng `dbo.HashHistory`, `dbo.PasswordUsers`, `dbo.CertificateHistory`).
* Rèn luyện kỹ năng xây dựng ứng dụng bảo mật bằng Java Swing trên Apache NetBeans IDE.

## 2. Cấu trúc thư mục dự án

```text
LAB14_1150080137_BuiNgocHuy/
├── LAB5_HamBam/                            # Dự án Java Maven (NetBeans IDE)
│   ├── pom.xml                             # Khai báo JDK 17, mssql-jdbc, BouncyCastle (bcprov/bcpkix), jbcrypt
│   └── src/main/java/week_05/
│       ├── HashUtil.java                   # Hàm băm dùng chung cho chuỗi UTF-8 và tệp tin (đọc khối 8 KB)
│       ├── FileTextIO.java                 # Hộp thoại mở / lưu tệp văn bản (.txt, .pem.txt)
│       ├── DbConfig.java                   # Quản lý kết nối SQL Server (lưu mật khẩu tạm dạng char[])
│       ├── HistoryDao.java                 # Ghi / đọc bảng dbo.HashHistory và dbo.CertificateHistory
│       ├── MD5Util.java                    # Bài 5.1: Hàm băm MD5 (32 ký tự HEX)
│       ├── SHAUtil.java                    # Bài 5.2: Họ hàm băm SHA-1, SHA-256, SHA-512
│       ├── FileHashUtil.java               # Bài 5.3: Băm tệp SHA-256, tạo tệp .sha256 và xác minh toàn vẹn
│       ├── SSLUtil.java                    # Bài 5.4: Tạo chứng chỉ X.509 tự ký (RSA 2048 + SHA256withRSA)
│       ├── BCryptUtil.java                 # Bài 5.5: Băm và xác minh mật khẩu bằng BCrypt (cost 12)
│       ├── UserDao.java                    # Bài 5.5: Đăng ký / đăng nhập trên bảng dbo.PasswordUsers
│       ├── frm_Menu.java/.form             # Giao diện Menu chính (mở 7 cửa sổ chức năng)
│       ├── frm_KetNoiSQL.java/.form        # Giao diện cấu hình kết nối SQL Server
│       ├── frm_LichSu.java/.form           # Giao diện xem lịch sử băm (dbo.HashHistory)
│       ├── frm_MD5.java/.form              # Bài 5.1: Giao diện băm MD5
│       ├── frm_SHA.java/.form              # Bài 5.2: Giao diện băm SHA-1 / SHA-256 / SHA-512
│       ├── frm_FileHash.java/.form         # Bài 5.3: Giao diện kiểm tra tính toàn vẹn tệp tin
│       ├── frm_SSL.java/.form              # Bài 5.4: Giao diện tạo và lưu chứng chỉ X.509 (PEM)
│       └── frm_BCrypt.java/.form           # Bài 5.5: Giao diện băm, xác minh và đăng ký/đăng nhập BCrypt
├── LAB5_HamBam.sql                         # Script tạo CSDL LAB5_HamBam, 3 bảng dữ liệu & tài khoản lab5_user
├── 03_KIEM_TRA.sql                         # Script truy vấn TOP 20 của 3 bảng trên SSMS
├── BaoCao_LAB14_1150080137_BuiNgocHuy.docx # Báo cáo Word kèm đầy đủ 12 hình ảnh minh chứng
└── README.md
```

## 3. Các chức năng đã hoàn thành

1. **Bài 5.1 – Hàm băm MD5 (`MD5Util`, `frm_MD5`):**
   * Băm văn bản UTF-8 ra chuỗi $32$ ký tự HEX; kiểm chứng trùng khớp vector chuẩn với `"abc"` (`900150983cd24fb0d6963f7d28e17f72`), chuỗi rỗng `""` và hiệu ứng tuyết lở với `"abd"`.
2. **Bài 5.2 – Họ hàm băm SHA (`SHAUtil`, `frm_SHA`):**
   * Tính đồng thời SHA-1 ($40$ HEX), SHA-256 ($64$ HEX) và SHA-512 ($128$ HEX), hỗ trợ văn bản tiếng Việt có dấu UTF-8 và tự động lưu lịch sử vào SQL Server.
3. **Bài 5.3 – Kiểm tra tính toàn vẹn tệp tin (`FileHashUtil`, `frm_FileHash`):**
   * Băm tệp `hopdong.txt` theo từng khối đệm $8\text{ KB}$, xuất tệp sidecar `hopdong.txt.sha256` đúng chuẩn `sha256sum`, xác minh trả về `MATCH` khi tệp nguyên vẹn và `MISMATCH` ngay lập tức khi sửa đổi $1$ ký tự.
4. **Bài 5.4 – Tạo chứng chỉ số X.509 tự ký (`SSLUtil`, `frm_SSL`):**
   * Sinh cặp khóa RSA $2048\text{ bit}$, ký bằng `SHA256withRSA` (thời hạn $365$ ngày) qua thư viện BouncyCastle, tự kiểm tra chữ ký và xuất tệp PEM (`lab5_certificate.pem.txt` $\rightarrow$ đổi sang `.crt` kiểm tra hợp lệ trên Windows Certificate Details / `certutil -dump`).
5. **Bài 5.5 – Băm mật khẩu an toàn bằng BCrypt (`BCryptUtil`, `UserDao`, `frm_BCrypt`):**
   * Băm mật khẩu tối thiểu $8$ ký tự với cost $12$ ($2^{12}$ vòng lặp) và salt ngẫu nhiên $128\text{ bit}$ cho ra chuỗi $60$ ký tự dạng `$2a$12$...`.
   * Hỗ trợ `Hash Password`, `Verify Password` (đúng/sai), `Register SQL` và `Login SQL` đối chiếu trực tiếp với bảng `dbo.PasswordUsers`.
6. **Tích hợp Microsoft SQL Server (`DbConfig`, `HistoryDao`, `frm_KetNoiSQL`, `frm_LichSu`):**
   * Kết nối cổng `14333` bằng tài khoản đặc quyền tối thiểu `lab5_user` (chỉ cấp `SELECT, INSERT`), sử dụng `PreparedStatement` chống SQL Injection và đối chiếu đầy đủ 3 bảng dữ liệu trên SSMS.

## 4. Hướng dẫn cài đặt và chạy chương trình

### Bước 1: Khởi tạo Cơ sở dữ liệu (SQL Server)

1. Mở **SQL Server Management Studio (SSMS)** và kết nối tới SQL Server (đã bật TCP/IP cổng `14333` và Mixed Mode).
2. Mở và chạy tệp `LAB5_HamBam.sql` để tạo cơ sở dữ liệu `LAB5_HamBam`, 3 bảng (`dbo.HashHistory`, `dbo.PasswordUsers`, `dbo.CertificateHistory`) và tài khoản `lab5_user` (mật khẩu cục bộ `LabUser@2026`).

### Bước 2: Chạy ứng dụng Java (NetBeans IDE)

1. Yêu cầu **JDK 17+** và **Apache NetBeans IDE**.
2. Mở dự án `LAB5_HamBam` $\rightarrow$ chuột phải chọn **Clean and Build (`Shift + F11`)** để Maven tải `mssql-jdbc`, `bcprov-jdk18on`, `bcpkix-jdk18on` và `jbcrypt`.
3. Nhấn **F6 (Run Project)** để mở cửa sổ chính `frm_Menu`.
4. Bấm **Kết nối SQL Server** $\rightarrow$ nhập `127.0.0.1`, port `14333`, database `LAB5_HamBam`, user `lab5_user` và mật khẩu cục bộ $\rightarrow$ bấm **Test Connection**.
5. Mở lần lượt **5.1 MD5**, **5.2 SHA**, **5.3 File Hash**, **5.4 Chứng chỉ X.509**, **5.5 BCrypt** và **Xem lịch sử băm** để kiểm thử.

### Bước 3: Kiểm tra dữ liệu trên SSMS

* Mở và chạy tệp `03_KIEM_TRA.sql` trong SSMS để đối chiếu đồng thời 20 bản ghi mới nhất của cả 3 bảng `dbo.HashHistory`, `dbo.PasswordUsers` và `dbo.CertificateHistory`.

## 5. Lưu ý bảo mật & Video Demo (Lab 14)

* **Bảo mật:** Bảng `dbo.PasswordUsers` chỉ lưu chuỗi băm BCrypt (`$2a$12$...`), tuyệt đối không lưu mật khẩu gốc; mật khẩu kết nối SQL Server không ghi cứng vào mã nguồn (lưu tạm bằng `char[]` trong bộ nhớ); toàn bộ truy vấn sử dụng `PreparedStatement`.
* **Link YouTube:** <https://youtu.be/FQwpALwTt_Q>