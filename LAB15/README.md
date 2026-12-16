# LAB 15 (LAB 6) – AN TOÀN MẠNG VÀ GIÁM SÁT HỆ THỐNG

* **Họ và tên** — Bùi Ngọc Huy
* **MSSV** — 1150080137
* **Lớp** — 11_ĐH_CNPM2
* **Môn học** — An toàn và Bảo mật Hệ thống thông tin
* **Bài thực hành** — Lab 15, tương ứng Lab 6 trong tài liệu thực hành
* **Video demo** — [Xem Lab 15 trên YouTube](https://youtu.be/TjPE1mMB0h4)

## 1. Mục tiêu bài thực hành (Lab 15)

Dùng Python để theo dõi kết nối giữa trình duyệt và máy chủ web trên cùng máy tính, phân tích gói tin và gửi thông báo tài nguyên qua Telegram.

* Phân biệt phản hồi HTTP `404` với trường hợp kết nối TCP bị từ chối.
* Đối chiếu địa chỉ MAC của gateway trong mạng riêng và nhận diện ba bước bắt tay TCP trên loopback.
* Ghép cặp gói ping, thay đổi dữ liệu trên bản sao và kiểm tra lại độ dài cùng checksum.
* Đo CPU, RAM, dung lượng ổ đĩa và lưu lượng mạng. Đối chiếu bản tin Telegram với kết quả trong Terminal.

## 2. Cấu trúc thư mục dự án

Các đường dẫn dưới đây tính từ thư mục `Lab06` chứa `requirements.txt`.

| Thư mục | Tệp chính | Chức năng |
|---|---|---|
| `Lab06/` | `requirements.txt`, `hello.py`, `python_co_ban.py`, `kiem_tra_moi_truong.py` | Khai báo thư viện, ôn tập Python và kiểm tra môi trường |
| `webserver/` | `webserver_b1.py`, `webserver.py`, `webserver-html.py`, `index.html`, `admin.html` | Tạo máy chủ web qua ba bậc |
| `netscanner/` | `network_scanner.py` | Đối chiếu IP và MAC của gateway |
| `netcapture/` | `network_capture.py` | Quan sát các gói TCP trên loopback |
| `portscanner/` | `port_scanner.py` | Kiểm tra ba cổng TCP trên máy cục bộ |
| `icmp/` | `icmp_listen.py`, `icmp_change.py` | Ghi gói ping và phân tích bản sao PCAP |
| `monitor/` | `monitor_b1.py`, `monitor.py` | Đo tài nguyên và ghi nhật ký |
| `monitor/` | `get_chat_id.py`, `send_test.py`, `monitor-bot.py`, `monitor-bot-offline.py` | Kiểm tra bot, gửi thông báo hoặc hiển thị tại máy |
| `mo_rong/` | `port_gui.py` | Kiểm tra cổng bằng Tkinter |
| `monitor/` | `monitor-bot-disk.py` | Bổ sung Disk vào bản tin Telegram |

## 3. Các chức năng đã hoàn thành

1. **Bài 01 – Tạo Web Server.** Máy chủ lắng nghe tại `127.0.0.1:8080`. Bậc 1 trả văn bản cho mọi đường dẫn. Bậc 2 trả HTTP `200` cho `/` và `/admin`, trả `404` cho `/missing`. Bậc 3 đọc hai tệp HTML, cho phép chuyển trang và xem tiêu đề mới sau khi tải lại.
2. **Bài 02 – Đối chiếu IP và MAC của gateway.** Dùng `ipconfig` xác định gateway của mạng riêng. So sánh MAC trong phản hồi ARP với dòng có cùng địa chỉ IPv4 trong `arp -a` trên đúng giao diện mạng.
3. **Bài 03 – Quan sát kết nối TCP.** Scapy ghi nhận chuỗi `SYN → SYN-ACK → ACK`. Trong lần bắt gói ở Hình 4.1, trình duyệt dùng cổng tạm `65355` để kết nối đến cổng `8080`. Gói SYN-ACK đi theo chiều ngược lại.
4. **Bài 04 – Kiểm tra trạng thái cổng.** So sánh các cổng `80`, `443` và `8080` trước và sau khi dừng máy chủ. Khi máy chủ giải phóng cổng `8080`, trạng thái chuyển từ `OPEN` sang `CLOSED (refused)`. Hai cổng còn lại phụ thuộc vào dịch vụ đang chạy trên máy.
5. **Bài 05 – Phân tích ICMP.** Ghép Echo Request (Type 8) với Echo Reply (Type 0) theo ID và Seq. Trên bản sao, thay payload 32 byte bằng `LAB6_MODIFIED` dài 13 byte. Tổng độ dài IPv4 giảm từ 60 xuống 41 byte. Scapy tính lại hai checksum và lưu `icmp_modified.pcap` để phân tích ngoại tuyến.
6. **Bài 06 – Giám sát hệ thống và gửi thông báo.** Dùng `psutil` ghi ba mẫu vào `system_monitor.log`. Bot **Lab 6 Monitor Huy** gửi thông báo CPU và RAM, nghỉ 60 giây giữa hai lần gửi.
7. **Bài tập mở rộng.** Giao diện Tkinter hiển thị kết quả kiểm tra ba cổng sau mỗi lần bấm **Quet**. Phiên bản `monitor-bot-disk.py` bổ sung tỷ lệ dung lượng đã sử dụng trên ổ đĩa chứa thư mục cá nhân.

### Kết quả đo trên máy thực hành

Nhật ký cục bộ và bot mở rộng lấy mẫu ở hai lần chạy riêng. Số thứ tự mẫu chỉ xác định thứ tự đo trong từng lần chạy.

| Mẫu | CPU trong log | RAM trong log | CPU trên dòng Sent | RAM trên dòng Sent | Disk ở cả hai lần chạy |
|---|---:|---:|---:|---:|---:|
| 1 | 21,3% | 94,1% | 11,2% | 91,6% | 66,7% |
| 2 | 31,9% | 94,2% | 14,2% | 93,5% | 66,7% |
| 3 | 26,4% | 93,4% | 33,3% | 94,4% | 66,7% |

Trong nhật ký cục bộ, CPU đạt mức cao nhất ở mẫu 2 với **31,9%**. Từ mẫu 1 đến mẫu 3, bộ đếm `recv` tăng 49.044 byte trong 22,153 giây, tương ứng tốc độ nhận trung bình khoảng **2.214 byte/giây**.

## 4. Hướng dẫn cài đặt và chạy chương trình

### Bước 1 – Chuẩn bị môi trường

Máy thực hành dùng **Windows 64 bit, Python 3.15.2, VS Code và Npcap**. Mở thư mục `Lab06` trong VS Code và chạy các lệnh sau trong PowerShell khi thiết lập lần đầu.

```powershell
py -3.15 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip check
.\.venv\Scripts\python.exe .\kiem_tra_moi_truong.py
```

Các phiên bản đã kiểm tra gồm Scapy 2.8.0, Requests 2.34.2, psutil 7.2.2 và python-telegram-bot 22.8. Scapy nhận diện giao diện `Loopback Pseudo-Interface 1`.

### Bước 2 – Chạy máy chủ và kiểm tra kết nối

Mở hai cửa sổ PowerShell tại `Lab06`. Khai báo biến sau trong **mỗi cửa sổ**, kể cả khi mở lại Terminal.

```powershell
$py = ".\.venv\Scripts\python.exe"
```

1. Tại Terminal A, chạy `& $py .\webserver\webserver-html.py` và giữ máy chủ hoạt động. Truy cập [trang chủ](http://127.0.0.1:8080/) để kiểm tra giao diện HTML.
2. Tại Terminal B, chạy `& $py .\netcapture\network_capture.py`. Khi thấy `Listening`, mở [trang quản trị cục bộ](http://127.0.0.1:8080/admin) trong cửa sổ ẩn danh để tạo kết nối mới.
3. Khi chương trình bắt gói kết thúc, chạy `& $py .\portscanner\port_scanner.py` tại Terminal B. Nhấn `Ctrl+C` ở Terminal A rồi chạy lại cùng lệnh tại B để so sánh.
4. Để kiểm tra bằng giao diện, bật lại máy chủ ở A và chạy `& $py .\mo_rong\port_gui.py` ở B. Bấm **Quet** trước và sau khi dừng máy chủ.

### Bước 3 – Đối chiếu gateway và phân tích ping

* **Gateway.** Trên Wi-Fi gia đình hoặc điểm phát cá nhân được phép sử dụng, chạy `ipconfig` rồi `& $py .\netscanner\network_scanner.py`. Chỉ xác nhận khi giao diện và gateway trùng khớp. Dùng `arp -a` để đối chiếu.
* **ICMP.** Chạy `& $py .\icmp\icmp_listen.py` ở A. Khi thấy `Waiting for local ping`, chạy `ping -n 3 127.0.0.1` ở B. Sau khi A báo đã lưu `icmp_original.pcap`, chạy `& $py .\icmp\icmp_change.py` để kiểm tra bản sao.

### Bước 4 – Ghi nhật ký và gửi thông báo

1. Chạy `& $py .\monitor\monitor.py` và mở `monitor/system_monitor.log` để xem ba mẫu. Mỗi lần chạy sẽ ghi đè nhật ký cũ.
2. Gửi `/start` hoặc `/id` trong cuộc trò chuyện riêng với bot, sau đó chạy `& $py .\monitor\get_chat_id.py` để lấy Chat ID.
3. Chạy `& $py .\monitor\send_test.py` và kiểm tra tin thử trên Telegram.
4. Chạy `& $py .\monitor\monitor-bot.py` để gửi CPU và RAM. Để gửi thêm Disk, chạy `& $py .\monitor\monitor-bot-disk.py`. Đối chiếu từng tin với dòng `Sent` có cùng số mẫu trong lần chạy đó.

Khi thực hành ngoại tuyến, chạy `& $py .\monitor\monitor-bot-offline.py` để xem ba dòng `Local` tại máy. Chương trình này không gửi tin lên Telegram.

## 5. Lưu ý bảo mật và video demo (Lab 15)

* Các phép thử TCP và ICMP chỉ dùng địa chỉ loopback `127.0.0.1`. Phần ARP chỉ kiểm tra gateway của mạng riêng đã xác nhận.
* Nhập token và Chat ID khi chương trình yêu cầu. Che hai giá trị này trong ảnh chụp và video. Bản tin chỉ gồm số mẫu và các tỷ lệ tài nguyên cần theo dõi.
* Loại `.venv/`, `__pycache__/`, `*.pyc`, `*.log`, `*.pcap` và thông tin xác thực khỏi gói mã nguồn trước khi nộp.
* **Video demo** — [Lab 15 – An toàn mạng và giám sát hệ thống](https://youtu.be/TjPE1mMB0h4)
