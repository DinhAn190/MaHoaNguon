
# Lab 6 – An toàn mạng và giám sát hệ thống

- **Họ và tên:** Đặng Đình An
- **MSSV:** 1150080001
- **Lớp:** 11_ĐH_THMT
- **Học phần:** Thực hành Bảo mật thông tin nâng cao

## Giới thiệu

Lab 6 dùng Python để xây dựng dịch vụ web đơn giản, quan sát các giao thức ARP, TCP và ICMP, kiểm tra trạng thái cổng mạng, giám sát tài nguyên hệ thống và tạo thông báo CPU/RAM.

Toàn bộ thao tác chỉ thực hiện trên máy cá nhân, địa chỉ loopback `127.0.0.1` và mạng Wi-Fi riêng được phép quản lý. Gói ICMP đã chỉnh sửa chỉ được lưu thành tệp, không phát lên mạng.

## Môi trường

- Windows 10/11, Python 3.12, Visual Studio Code
- Npcap (cần cho Bài 02, 03, 05)
- Thư viện: `scapy`, `requests`, `psutil`, `python-telegram-bot`

## Cài đặt

Mở PowerShell tại thư mục chứa `requirements.txt`, gõ từng lệnh:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip check
.\.venv\Scripts\python.exe .\kiem_tra_moi_truong.py
```

## Cấu trúc thư mục

```
Lab06_1150080001/
├── requirements.txt
├── hello.py
├── python_co_ban.py
├── kiem_tra_moi_truong.py
├── webserver/      # Bài 01: webserver_b1.py, webserver.py, webserver-html.py, index.html, admin.html
├── netscanner/     # Bài 02: network_scanner.py
├── netcapture/     # Bài 03: network_capture.py
├── portscanner/    # Bài 04: port_scanner.py
├── icmp/           # Bài 05: icmp_listen.py, icmp_change.py
├── monitor/        # Bài 06: monitor_b1.py, monitor.py, monitor-bot-offline.py
└── mo_rong/        # Mở rộng: port_gui.py
```

## Nội dung và cách chạy

Tất cả lệnh chạy tại thư mục gốc của bài, dùng Python trong `.venv`. Mặc định cổng là `8080`, có thể đổi bằng biến môi trường `LAB6_PORT`.

| Bài | Nội dung | Lệnh chạy |
|---|---|---|
| 01 | Web Server ba bậc, mã HTTP 200/404 | `.\.venv\Scripts\python.exe .\webserver\webserver-html.py` |
| 02 | ARP hỏi MAC của gateway, đối chiếu `arp -a` | `.\.venv\Scripts\python.exe .\netscanner\network_scanner.py` |
| 03 | Bắt gói TCP trên loopback (S, SA, A) | `.\.venv\Scripts\python.exe .\netcapture\network_capture.py` |
| 04 | Kiểm tra cổng OPEN/CLOSED trước và sau khi dừng server | `.\.venv\Scripts\python.exe .\portscanner\port_scanner.py` |
| 05 | Bắt ping, sửa payload bản sao ICMP, tính lại checksum | `.\.venv\Scripts\python.exe .\icmp\icmp_listen.py` rồi `.\.venv\Scripts\python.exe .\icmp\icmp_change.py` |
| 06 | Giám sát CPU/RAM/ổ đĩa/mạng, ghi 3 mẫu vào log | `.\.venv\Scripts\python.exe .\monitor\monitor.py` |
| 06 (ngoại tuyến) | Tạo 3 bản tin CPU/RAM tại máy | `.\.venv\Scripts\python.exe .\monitor\monitor-bot-offline.py` |
| Mở rộng | Giao diện Tkinter kiểm tra cổng | `.\.venv\Scripts\python.exe .\mo_rong\port_gui.py` |

Ghi chú:

- Bài 03, 04 và phần mở rộng cần `webserver-html.py` đang chạy ở một terminal khác.
- Bài 05: chạy `icmp_listen.py` trước, rồi trong 30 giây chạy `ping -n 3 127.0.0.1` ở terminal khác.
- Bài 02 chỉ chạy trên mạng riêng của mình.

## Lưu ý về Bài 06

Phần thông báo được thực hành ở **nhánh ngoại tuyến (Local)**: chỉ kiểm tra việc tạo bản tin CPU/RAM, **chưa kiểm chứng gửi và nhận tin thật qua Telegram**. Mã nguồn không chứa token hay Chat ID.

## Minh chứng

Ảnh chụp, tệp log và PCAP được lưu trong báo cáo `11DHTHMT_1150080001_DangDinhAn_LAB6.docx`, không nằm trong gói mã nguồn.

## Không có trong gói nộp

`.venv`, `__pycache__`, tệp `.pyc`, `.git`, tệp PCAP, tệp log, token và thông tin đăng nhập.
