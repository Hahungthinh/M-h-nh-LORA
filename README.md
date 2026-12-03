# Hệ thống định danh UAV sử dụng LoRa

Sản phẩm đồ án tốt nghiệp **"Nghiên cứu, xây dựng hệ thống định danh UAV sử dụng LoRa"**
Học viên thực hiện: Hà Hưng Thịnh · Giáo viên hướng dẫn: ThS. Nguyễn Thị Phương
Học viện Kỹ thuật và Công nghệ an ninh

Hệ thống gồm ba phần:

- **Node UAV**: gắn trên máy bay.
- **Node mặt đất (trạm)**: nối với máy tính.
- **Phần mềm quản lý QuanLyUAV**: chạy trên máy tính.

Hai node dùng ESP32 và module LoRa AS32-TTL-100, tần số 433 MHz. Trạm phát beacon theo chu kỳ 5 giây. Node UAV nghe được beacon sẽ trả lời mã định danh vào khe thời gian riêng của mình. Phần mềm đối chiếu mã nhận được với cơ sở dữ liệu và kết luận UAV ở một trong ba mức: **Hợp lệ**, **Hết hạn đăng ký** hoặc **Không đăng ký**. Khi UAV vào vùng cấm bay, phần mềm nhắc chủ sở hữu.

## Cấu trúc thư mục

| Thư mục | Nội dung |
|---|---|
| `firmware/uav_node_tiet_kiem/` | Node UAV, bản đang nạp trên node, có chế độ tiết kiệm năng lượng (ESP32 ngủ nhẹ, thức dậy khi có beacon) |
| `firmware/uav_node/` | Node UAV, bản cơ bản, luôn thức |
| `firmware/ground_station/` | Node mặt đất: phát beacon 5 s, thu gói trả lời trong 4 khe, gửi dữ liệu về máy tính |
| `firmware/libraries/UavLoRa/` | Thư viện dùng chung: điều khiển AS32, dựng và đọc khung tin, CRC-8, tính khe |
| `firmware/thu_nghiem_bao_mat/` | Bản thử nghiệm xác thực HMAC-SHA256: mới kiểm tra ở mức mã nguồn, chưa nạp lên node (dùng kèm `libraries/UavLoRaSec`) |
| `phan_mem_QuanLyUAV/chuong_trinh/` | `QuanLyUAV.exe` đã đóng gói, chạy ngay trên Windows, không cần cài Python |
| `phan_mem_QuanLyUAV/ma_nguon/` | Mã nguồn Python (Flask), gồm giao diện, 46 bài kiểm thử tự động (`tests/`) và tệp đóng gói (`dong_goi/`) |
| `so_do_thiet_ke/` | Sơ đồ khối, mạch nguồn, sơ đồ đấu nối, lưu đồ thuật toán, giản đồ thời gian, máy trạng thái, bản vẽ vỏ in 3D |
| `anh_thu_nghiem/` | Ảnh chụp màn hình phần mềm và nhật ký node trong các kịch bản thử nghiệm |
| `video_bay_thu/` | Video gắn node lên UAV DJI Air 3S bay thật |

## Nạp chương trình cho node

1. Cài Arduino IDE 2. Trong Boards Manager, cài gói **esp32 by Espressif Systems**.
2. Chép thư mục `firmware/libraries/UavLoRa` vào `Documents/Arduino/libraries`.
3. Nối board với máy tính qua cáp USB. Nếu Windows chưa nhận cổng COM, cài driver CP210x hoặc CH340 tùy chip trên board.
4. Chọn board **ESP32 Dev Module**, chọn đúng cổng COM, mở tệp tương ứng rồi bấm Upload:
   - Node UAV: `firmware/uav_node_tiet_kiem/uav_node_tiet_kiem.ino`
   - Node mặt đất: `firmware/ground_station/ground_station.ino`
5. Mở Serial Monitor, tốc độ 115200, để kiểm tra. Node UAV in ra mã định danh (dạng `VN-xxxxxxxxxxxx`) và khe thời gian của nó. Đóng Serial Monitor trước khi chạy phần mềm.

Đấu nối của hai node giống nhau:

- AS32: RX = GPIO25, TX = GPIO26, M0 = GPIO4, M1 = GPIO5, AUX = GPIO27.
- Node UAV đo điện áp pin ở GPIO34, qua cầu phân áp 100 kΩ / 47 kΩ.

Tham số vô tuyến:

- Kênh 0x18 (khoảng 434 MHz), tốc độ 2,4 kbps, công suất 20 dBm.
- Chu kỳ beacon 5 s, 4 khe, mỗi khe 500 ms.
- Gói trả lời dài 37 byte.

## Chạy phần mềm QuanLyUAV

**Cách 1: chạy tệp exe.**

1. Cắm node mặt đất vào cổng USB.
2. Bấm đúp `phan_mem_QuanLyUAV/chuong_trinh/QuanLyUAV.exe`.
3. Chọn cổng COM của node mặt đất rồi bấm **Kết nối**.

Phần mềm tự tạo thư mục `du_lieu` cạnh tệp exe để lưu cơ sở dữ liệu.

**Cách 2: chạy từ mã nguồn.** Cần Python 3.

```
cd phan_mem_QuanLyUAV/ma_nguon
pip install -r requirements.txt
python launcher.py
```

Chạy kiểm thử: `python -m unittest discover -s tests` (kết quả: 46/46 đạt).
Đóng gói lại tệp exe: chạy `dong_goi/dong_goi.bat`.

**Cách dùng:**

- **Đăng ký**: thêm mã định danh của node UAV, chủ sở hữu, loại UAV, hạn đăng ký, email hoặc Telegram nhận nhắc nhở.
- **Giám sát**: xem kết luận ba mức, phần trăm pin và tỷ lệ mất gói của từng UAV.
- **Vùng cấm**: bật nhắc nhở và nhập tên khu vực. Để gửi thư tự động, nhập tài khoản Gmail của trạm cùng **mật khẩu ứng dụng** (App Password) của tài khoản đó.
- **Nhật ký**: tra cứu lịch sử và xuất tệp CSV.

> Mã nguồn và tệp exe trong kho **không chứa mật khẩu**. Mật khẩu ứng dụng Gmail chỉ nhập trên giao diện và được lưu trong `du_lieu/` trên máy. Thư mục này đã được loại khỏi kho qua `.gitignore`.
