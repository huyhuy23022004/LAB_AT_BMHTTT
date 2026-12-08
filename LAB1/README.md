# BÁO CÁO THỰC HÀNH LAB 1

- **Họ và tên:** Bùi Ngọc Huy
- **Mã số sinh viên:** 1150080137
- **Lớp:** 11_ĐH_CNPM2
- **Tên bài Lab:** LAB 1 - Bắt gói tin Telnet và SSH bằng Wireshark (Examining SSH & Telnet in Wireshark)
- **Link Video thực hành (YouTube):** https://youtu.be/wZByLXXhbyk

## 1. Nội dung đã thực hiện
- **Thiết lập môi trường & tài khoản thử nghiệm:** Dựng mô hình mạng ảo trên VMware (`VMnet8`) gồm Windows Server (`192.168.152.128`), Client Windows (`192.168.152.1`, PuTTY 0.85) và máy bắt gói tin Wireshark 4.6.8; tạo tài khoản `buingochuy` (mật khẩu ban đầu `1150080137`) bằng lệnh `net user` và tạm tắt Firewall để kiểm thử.
- **Triển khai và bắt gói tin Telnet (TCP/23):** Cài đặt tính năng Telnet Server, bật dịch vụ `TlntSvr` (`services.msc`), kiểm tra cổng lắng nghe bằng `netstat -ab`, thêm tài khoản `buingochuy` vào nhóm `TelnetClients` (`lusrmgr.msc`). Dùng PuTTY kết nối Telnet và sử dụng Wireshark lọc `tcp.port == 23` kết hợp `Follow TCP Stream` để phân tích dữ liệu phiên.
- **Kiểm chứng mật khẩu phức tạp trên Telnet:** Đổi mật khẩu sang chuỗi mạnh hơn 10 ký tự (`P@ssw0rdLab1Secure!`) và lặp lại quy trình đăng nhập – bắt gói tin để đối chiếu mức độ an toàn của kênh truyền.
- **Triển khai và bắt gói tin SSH (TCP/22):** Cài đặt và khởi chạy SSH Server bằng `freeSSHd 1.3.1`, cấu hình mở cổng TCP 22 trên Windows Firewall (`netsh advfirewall`). Kết nối SSH từ PuTTY, xác nhận `Host Key Fingerprint` (`ssh-rsa 1024`), thực thi lệnh (`mkdir test_huy`, `dir`) và bắt gói tin trên Wireshark (`tcp.port == 22`).
- **Phân tích 11 câu hỏi chuyên sâu:** So sánh Telnet và SSH theo 3 thuộc tính CIA (Confidentiality, Integrity, Authentication), đánh giá rủi ro Metadata/Traffic Analysis, vai trò Host Key phòng chống MITM, nguyên lý bắt gói unicast trên Switch (Port Mirroring/SPAN, ARP Spoofing), xác thực Public-key và đề xuất 3 biện pháp Hardening SSH thực tế.

## 2. Kết quả thực hiện
- **Với Telnet:** Tính năng `Follow TCP Stream` của Wireshark đọc được trọn vẹn thông tin đăng nhập bản rõ (`buingochuy`), bao gồm cả mật khẩu đơn giản (`1150080137`) lẫn mật khẩu phức tạp (`P@ssw0rdLab1Secure!`), chứng minh độ mạnh mật khẩu không thể khắc phục nhược điểm truyền bản rõ của giao thức.
- **Với SSH:** Wireshark chỉ quan sát được metadata kết nối, banner phiên bản (`SSH-2.0-WeOnlyDo 2.4.3`, `SSH-2.0-PuTTY_Release_0.85`) và giai đoạn thương lượng thuật toán; toàn bộ dữ liệu xác thực và lệnh thực thi đều hiển thị dạng `Encrypted packet`, đảm bảo tính bí mật và toàn vẹn đường truyền.
- **Gia cố vận hành (Hardening):** Nắm rõ cơ chế xác thực khóa công khai (Public-key Authentication) và các giải pháp bảo vệ máy chủ SSH như đổi cổng mặc định, tắt `PermitRootLogin`/`PasswordAuthentication` và giới hạn thử sai bằng `Fail2ban`.

## 3. Các lưu ý
- Toàn bộ hình ảnh chụp màn hình quá trình cài đặt, bắt gói tin Wireshark (`Follow TCP Stream`) và lời giải chi tiết 11 câu hỏi lý thuyết được trình bày đầy đủ trong file báo cáo Word `Lab1_11_CNPM2_1150080137_BuiNgocHuy.docx` đính kèm trong thư mục này.