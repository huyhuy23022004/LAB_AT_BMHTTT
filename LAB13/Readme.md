# LAB 13 (LAB 4): TRAO ĐỔI KHÓA DIFFIE–HELLMAN VÀ TCP SOCKET

* **Họ và tên:** Bùi Ngọc Huy
* **MSSV:** 1150080137
* **Lớp:** 11\_ĐH_CNPM2
* **Môn học:** An toàn và Bảo mật Hệ thống thông tin
* **Bài thực hành:** **LAB 13** – Trao đổi khóa Diffie–Hellman và TCP Socket (tương ứng nội dung Lab 4)
* **Video Demo (Lab 13):** <https://youtu.be/A-TkjETgA6w>

## 1. Mục tiêu bài thực hành (Lab 13)

**Mục tiêu tổng quát:** Vận dụng kiến thức mật mã học và lập trình mạng để xây dựng ứng dụng trao đổi khóa, mã hóa, giải mã và truyền nhận dữ liệu có bảo mật theo mô hình Client–Server.

**Các mục tiêu cụ thể:**

* Hiểu nguyên lý hoạt động của giao thức trao đổi khóa Diffie–Hellman, phân biệt khóa công khai, khóa riêng và bí mật chung.
* Thực hiện trao đổi khóa giữa Alice và Bob, tạo khóa chung và kiểm tra tính đồng nhất của khóa (qua vân tay SHA-256).
* Sử dụng thuật toán DES để minh họa quá trình mã hóa và giải mã dữ liệu bằng khóa dẫn xuất từ bí mật chung.
* Xây dựng ứng dụng Client–Server sử dụng TCP Socket, kết hợp Diffie–Hellman và AES-GCM để mã hóa dữ liệu truyền qua mạng.
* Thiết kế ứng dụng Java trên NetBeans với giao diện Java Swing và chế độ dòng lệnh (CLI).
* Kết nối SQL Server, lưu trữ và truy xuất lịch sử thao tác mà không lưu nội dung thông điệp hoặc khóa bí mật.
* Kiểm thử các chức năng và nhận biết những rủi ro bảo mật của giao thức Diffie–Hellman khi không có cơ chế xác thực (tấn công MITM).

## 2. Cấu trúc thư mục dự án

```text
LAB13_1150080137_BuiNgocHuy/
├── LAB4_DHSocket/                          # Dự án Java Maven (NetBeans IDE)
│   ├── pom.xml                             # Khai báo thư viện mssql-jdbc & JDK 17
│   ├── data_lab4/                          # Thư mục trao đổi khóa công khai (A.pub, B.pub) & khóa DES (A.txt, B.txt)
│   └── src/main/java/week_04/
│       ├── CryptoUtil.java                 # Tiện ích DH 2048-bit, SHA-256, DES-CBC, AES-GCM, HEX/Base64
│       ├── LocalExchange.java              # Đọc/ghi A.pub, B.pub, A.txt, B.txt (không lưu khóa riêng)
│       ├── FileTextIO.java                 # Đọc / ghi tệp bản mã (.txt)
│       ├── DbConfig.java                   # Quản lý kết nối SQL Server (lưu mật khẩu tạm dạng char[])
│       ├── HistoryDao.java                 # Ghi và truy vấn lịch sử bảng dbo.EventHistory
│       ├── SocketProtocol.java             # Giao thức bắt tay DH + mã hóa kênh TCP bằng AES-GCM
│       ├── socket_Server.java              # Bài 4.2: TCP Socket Server chế độ dòng lệnh (CLI)
│       ├── socket_Client.java              # Bài 4.2: TCP Socket Client chế độ dòng lệnh (CLI)
│       ├── ServerWorker.java               # Luồng nền (daemon thread) xử lý accept/receive cho Swing Server
│       ├── frm_Menu.java/.form             # Giao diện Menu chính (mở nhiều form cùng lúc)
│       ├── frm_KetNoiSQL.java/.form        # Giao diện cấu hình kết nối SQL Server
│       ├── frm_LichSu.java/.form           # Giao diện xem lịch sử bảng dbo.EventHistory
│       ├── frm_Alice.java/.form            # Bài 4.1: Giao diện trao đổi khóa DH phía Alice
│       ├── frm_Bob.java/.form              # Bài 4.1: Giao diện trao đổi khóa DH phía Bob
│       ├── frm_DESCS.java/.form            # Bài 4.1: Mã hóa / giải mã DES bằng khóa chung DH
│       ├── frm_socket_Server.java/.form    # Bài 4.2: Giao diện TCP Socket Server (DH + AES-GCM)
│       └── frm_socket_Client.java/.form    # Bài 4.2: Giao diện TCP Socket Client (DH + AES-GCM)
├── LAB4_DHSocket.sql                       # Script tạo CSDL LAB4_DHSocket, bảng dbo.EventHistory & user lab4_user
├── 03_Kiem_Tra.sql                         # Script kiểm tra TOP 20 sự kiện và tổng số bản ghi
└── README.md
```

## 3. Các chức năng đã hoàn thành

1. **Bài 4.1 – Trao đổi khóa Diffie–Hellman (`frm_Alice`, `frm_Bob`):**
   * Alice tạo cặp khóa DH $2048\text{ bit}$ (chọn tham số $p, g$) và lưu `A.pub`; Bob đọc `A.pub` để tạo cặp khóa dùng chung $p, g$ và lưu `B.pub`.
   * Hai bên tính bí mật chung $256\text{ byte}$, đối chiếu **Vân tay SHA-256** ($16$ ký tự HEX đầu) để phát hiện tấn công đứng giữa (MITM), rồi dẫn xuất khóa DES $8\text{ byte}$ lưu ra `A.txt` và `B.txt`.
2. **Bài 4.1 – Mã hóa DES bằng khóa chung (`frm_DESCS`):**
   * Nạp khóa Alice (`A.txt`) để mã hóa văn bản bằng `DES/CBC/PKCS5Padding` (kèm IV $8\text{ byte}$ ngẫu nhiên), sau đó nạp khóa Bob (`B.txt`) để giải mã chính xác bản rõ ban đầu. Hỗ trợ lưu/mở tệp bản mã `.txt`.
3. **Bài 4.2 – TCP Socket kết hợp DH + AES-GCM (Chế độ CLI: `socket_Server`, `socket_Client`):**
   * Server lắng nghe cổng `12345`. Khi Client kết nối, hai bên tự động bắt tay DH, dẫn xuất khóa phiên AES $16\text{ byte}$ và mã hóa toàn bộ thông điệp bằng `AES/GCM/NoPadding` (IV $12\text{ byte}$ + thẻ xác thực $16\text{ byte}$).
4. **Bài 4.2 – TCP Socket giao diện Swing (`frm_socket_Server`, `frm_socket_Client`):**
   * Tách vòng lặp `accept()` sang luồng nền (`ServerWorker`) giúp giao diện Server không bị treo.
   * Hỗ trợ truyền tiếng Việt Unicode, ngắt kết nối (`Disconnect`) và kết nối lại nhiều phiên (mỗi phiên sinh khóa AES mới với vân tay khác nhau).
5. **Tích hợp SQL Server (`frm_KetNoiSQL`, `frm_LichSu`):**
   * Kết nối tới `LAB4_DHSocket` bằng tài khoản đặc quyền tối thiểu `lab4_user`, tự động ghi nhận nhật ký sự kiện (`Alice`, `Bob`, `DESCS`, `Server`, `Client`) vào bảng `dbo.EventHistory` và đối chiếu trên SSMS.

## 4. Hướng dẫn cài đặt và chạy chương trình

### Bước 1: Khởi tạo Cơ sở dữ liệu (SQL Server)

1. Mở **SQL Server Management Studio (SSMS)** và kết nối tới SQL Server (đã bật TCP/IP cổng `14333` và Mixed Mode).
2. Mở và chạy tệp `LAB4_DHSocket.sql` để tạo cơ sở dữ liệu `LAB4_DHSocket`, bảng `dbo.EventHistory` và tài khoản `lab4_user` (kèm quyền `SELECT, INSERT`).

### Bước 2: Chạy ứng dụng Java (NetBeans IDE)

1. Yêu cầu **JDK 17+** và **Apache NetBeans**.
2. Mở dự án `LAB4_DHSocket` $\rightarrow$ chuột phải chọn **Clean and Build (`Shift + F11`)** để Maven tải driver `mssql-jdbc`.
3. **Chạy chế độ giao diện (Swing):** Nhấn **F6 (Run Project)** để mở cửa sổ `frm_Menu`.
   * Bấm **Kết nối SQL Server** $\rightarrow$ nhập `127.0.0.1`, port `14333`, database `LAB4_DHSocket`, user `lab4_user` và mật khẩu cục bộ $\rightarrow$ bấm **Test Connection**.
   * Mở lần lượt **4.1 Alice**, **4.1 Bob**, **4.1 DESCS**, **4.2 Socket Server**, **4.2 Socket Client** và **Xem lịch sử** để kiểm thử.
4. **Chạy chế độ dòng lệnh (CLI):**
   * Chuột phải `socket_Server.java` $\rightarrow$ **Run File (`Shift + F6`)**.
   * Chuột phải `socket_Client.java` $\rightarrow$ **Run File (`Shift + F6`)**, nhập thông điệp vào cửa sổ Output và gõ `exit` để thoát.

### Bước 3: Kiểm tra lịch sử trên SSMS

* Mở và chạy tệp `03_Kiem_Tra.sql` trong SSMS để xem 20 sự kiện mới nhất và tổng số bản ghi (`TotalEvents`) trong bảng `dbo.EventHistory`.

## 5. Lưu ý bảo mật & Video Demo (Lab 13)

* **Bảo mật:** Khóa riêng DH chỉ lưu trong bộ nhớ (không ghi ra đĩa); mật khẩu SQL Server không ghi cứng vào mã nguồn; bảng `dbo.EventHistory` chỉ lưu sự kiện thao tác, không lưu bản rõ, khóa riêng hay bí mật chung.
* **Link YouTube:** <https://youtu.be/A-TkjETgA6w>