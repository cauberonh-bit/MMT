# MMT
# Ứng Dụng LAN Chat & Chia Sẻ Tệp Tin Đa Luồng (TCP & UDP Sockets)

Dự án môn **Lập Trình Mạng (Socket Programming)** — Ứng dụng nhắn tin và truyền tải tệp tin ngang hàng (Peer-to-Peer) trong mạng cục bộ (LAN/Wi-Fi) được xây dựng bằng ngôn ngữ **Python 3** thuần túy (sử dụng thư viện chuẩn `socket` và `threading`).

---

## 1. Tính Năng Chính

* **Tự động khám phá người dùng (UDP Discovery):** Tự động phát hiện các máy trạm cùng tham gia mạng LAN thông qua gói tin UDP Broadcast trên cổng `9999` (chu kỳ gửi 3 giây, tự động xóa khỏi danh sách sau 10 giây mất tín hiệu).
* **Nhắn tin TCP hai chiều & Quản lý tin chưa đọc:** Giao tiếp tin cậy qua TCP Socket đa luồng, hỗ trợ chuyển đổi linh hoạt giữa nhiều đối tác trò chuyện và lưu trữ thông báo tin nhắn chưa đọc (Unread).
* **Chống dính gói tin (TCP Sticky Packets):** Áp dụng cơ chế đóng gói tiền tố độ dài (Length-prefixed Framing) kết hợp hàm đọc chính xác `recv_exact(sock, n)`.
* **Truyền tệp tin bất đồng bộ (Multithreaded File Transfer):** Gửi và nhận tệp tin dung lượng lớn theo từng khối (`4096 bytes`) trên luồng độc lập, hiển thị phần trăm (`%`) tiến độ theo thời gian thực mà không làm gián đoạn cuộc trò chuyện. Tự động dọn dẹp tệp lỗi (partial file) nếu mất kết nối đột ngột.
* **Giao diện dòng lệnh chống trôi dòng (Non-blocking Console UI):** Bảo vệ dòng nhập liệu của người dùng bằng cơ chế khóa xuất màn hình an toàn (`screen_lock` / `print_safe()`) và mã thoát ANSI / `prompt_toolkit`.

---

## 2. Kiến Trúc & Cấu Trúc Thư Mục

Hệ thống được thiết kế theo kiến trúc tách module giữa tầng lõi mạng (Core Network) và tầng giao diện/truyền tệp (UI & File Transfer), giao tiếp qua vùng nhớ dùng chung `SharedState` được bảo vệ bởi `threading.Lock()`:

```text
LAN-Chat-File-Sharing/
├── lanchat.py          # Chương trình chính: xử lý tham số dòng lệnh & điều phối các lệnh người dùng
├── state.py            # Vùng nhớ dùng chung (SharedState): danh sách peer, hàng đợi unread, threading.Lock()
├── discovery.py        # Luồng UDP Broadcast (cổng 9999): phát gói HELLO (3s) & quét timeout (10s)
├── protocol.py         # Định nghĩa giao thức đóng gói (MSG, FILE, BYE) & hàm recv_exact(sock, n)
├── tcp_chat.py         # Luồng TCP Acceptor & TCP Receiver xử lý kết nối và chat đa luồng
├── file_transfer.py    # Luồng gửi/nhận tệp tin bất đồng bộ theo chunk 4096 bytes, hiển thị tiến độ (%)
├── ui.py               # Giao diện Console chống trôi dòng & hàm xuất an toàn ui.print_safe()
├── downloads/          # Thư mục mặc định lưu các tệp tin nhận được
├── Report.pdf          # Báo cáo chi tiết đồ án (5–10 trang)
└── README.md           # Tài liệu hướng dẫn cài đặt, vận hành và kiểm thử
```

---

## 3. Thiết Kế Giao Thức (Protocol Specification)

* **Bản tin khám phá UDP (Cổng `9999`):**
  ```text
  HELLO|<name>|<tcp_port>|<status>
  ```
* **Bản tin văn bản TCP:**
  ```text
  MSG|<so_byte_utf8>|<noi_dung>
  ```
  *(Ví dụ: `MSG|5|Hello`)*
* **Bản tin truyền tệp tin TCP:**
  ```text
  FILE|<ten_tep>|<kich_thuoc_byte>|<luong_byte_tho_cua_tep>
  ```
* **Bản tin ngắt phiên trò chuyện TCP:**
  ```text
  BYE|
  ```

---

## 4. Yêu Cầu Hệ Thống & Cài Đặt Môi Trường

1. **Python:** Phiên bản **Python 3.8** trở lên.
2. **Thư viện:**
   * Chương trình sử dụng chủ yếu các thư viện chuẩn có sẵn của Python (`socket`, `threading`, `os`, `sys`, `time`, `argparse`).
   * *(Tùy chọn)* Nếu sử dụng giao diện theo `option_a_prompt_toolkit.py`, cài đặt thêm thư viện:
     ```bash
     pip install prompt_toolkit
     ```
3. **Cấu hình Tường lửa (Quan trọng trên Windows):**
   * Khi chạy lần đầu trên Windows, hệ thống sẽ hiện bảng thông báo **Windows Defender Firewall**. Cần tích chọn cả **Private networks** và **Public networks** rồi nhấn **Allow access** để cho phép Python nhận gói tin UDP Broadcast từ các máy khác trong mạng LAN.

---

## 5. Hướng Dẫn Khởi Chạy

Mở Terminal (Command Prompt / PowerShell trên Windows hoặc Terminal trên Linux/macOS) tại thư mục gốc của dự án và chạy lệnh:

```bash
python lanchat.py --name <TenNguoiDung> --port <CongTCP>
```

### Ví dụ triển khai thực tế:
* **Trường hợp 1: Chạy trên 2 máy tính khác nhau trong cùng mạng LAN/Wi-Fi**
  * Trên Máy 1: `python lanchat.py --name ThanhVien1 --port 5001`
  * Trên Máy 2: `python lanchat.py --name ThanhVien2 --port 5002`

* **Trường hợp 2: Chạy thử nghiệm ngoại tuyến (nhiều cửa sổ trên cùng 1 máy tính)**
  * Chỉ định các cổng `--port` khác nhau (ví dụ `5001`, `5002`, `5003`) và cấu hình địa chỉ broadcast loopback là `127.255.255.255`.

---

## 6. Bảng Lệnh Tương Tác Trong Ứng Dụng

Sau khi khởi chạy thành công, người dùng sử dụng các lệnh sau trực tiếp trên màn hình console:

| Lệnh | Cú pháp | Mô tả chức năng |
| :--- | :--- | :--- |
| `/list` | `/list` | Hiển thị danh sách người dùng đang trực tuyến (tên, IP, cổng, trạng thái) và số tin chưa đọc. |
| `/chat` | `/chat <TenNguoiDung>` | Mở hoặc chuyển sang phiên trò chuyện với một người dùng cụ thể. |
| `/send` | `/send <DuongDanTep>` | Gửi tệp tin bất đồng bộ cho đối tác đang trò chuyện cùng (tệp nhận được lưu tại `downloads/`). |
| `/status` | `/status <online\|away>` | Cập nhật trạng thái hoạt động của bản thân lên toàn mạng LAN. |
| `/leave` | `/leave` | Gửi tín hiệu `BYE\|` và thoát khỏi phiên trò chuyện hiện tại. |
| `/help` | `/help` | Hiển thị bảng hướng dẫn nhanh các lệnh hỗ trợ. |
| `/quit` | `/quit` | Đóng toàn bộ kết nối, dọn dẹp luồng nền và thoát ứng dụng an toàn. |

---

## 7. Hướng Dẫn Kiểm Thử & Phân Tích Gói Tin (Wireshark)

Để kiểm chứng hoạt động của giao thức mạng bằng phần mềm **Wireshark**:
1. Chọn card mạng Wi-Fi hoặc Ethernet đang kết nối mạng LAN.
2. Sử dụng các bộ lọc hiển thị (Display Filters) sau:
   * **Kiểm tra gói tin khám phá UDP Broadcast (`HELLO`):**
     ```text
     udp.port == 9999
     ```
   * **Kiểm tra quá trình bắt tay 3 bước TCP (3-way Handshake), truyền `MSG`, `FILE` và đóng kết nối:**
     ```text
     tcp.port == 5001
     ```
     *(Thay `5001` bằng cổng TCP tương ứng của máy đang kiểm thử).*

---

## 8. Phân Công Thực Hiện (Nhóm 3 Thành Viên)

| Thành viên | Vai trò | Phạm vi phụ trách chính |
| :--- | :--- | :--- |
| **[Điền tên Thành viên 1]** | **Dev 1** — Core Network & TCP Chat | `state.py`, `discovery.py`, `protocol.py`, `tcp_chat.py` |
| **[Điền tên Thành viên 2]** | **Dev 2** — File Transfer & Console UI | `file_transfer.py`, `ui.py`, `lanchat.py` |
| **[Điền tên Thành viên 3]** | **QA/Docs** — Kiểm thử, Wireshark, Báo cáo & Demo | Kịch bản kiểm thử, phân tích Wireshark, `Report.pdf`, `README.md`, Video Demo |
