# 🚀 AirLocal - Truyền dữ liệu Wi-Fi iPhone <---> Máy tính Windows

Ứng dụng truyền dữ liệu (tệp tin, ảnh/video 4K gốc, tài liệu, clipboard) **siêu tốc qua mạng nội bộ của router Wi-Fi** tương tự như **AirDrop / LocalSend**.

---

## ✨ Điểm nổi bật

- ⚡ **Truyền trực tiếp qua mạng Wi-Fi (LAN)**: Tốc độ tối đa của router (50 - 100+ MB/s trên Wi-Fi 5GHz/6), **hoàn toàn không tốn dung lượng Internet**, bảo mật tuyệt đối 100%.
- 📱 **Zero-Install trên iPhone**: Không cần cài app từ App Store, không cần tài khoản Apple Developer hay máy Mac. Chỉ cần **mở Camera iPhone quét mã QR** là mở ngay trên Safari!
- 📲 **Hỗ trợ PWA (Cài như app thật trên iPhone)**: Trên Safari, chỉ cần chọn **Chia sẻ** ➔ **Thêm vào màn hình chính (Add to Home Screen)** là có icon app riêng, mở full màn hình không có thanh URL.
- 🔁 **Truyền 2 chiều siêu mượt**:
  - **Từ iPhone sang Máy tính**: Chọn ảnh/video gốc (giữ nguyên chất lượng HEIC/4K), chọn file tài liệu trong app "Tệp", kéo thả tệp. Máy tính tự động lưu vào thư mục `received/`.
  - **Từ Máy tính sang iPhone**: Kéo thả file bất kỳ vào màn hình máy tính, iPhone lập tức nhận thông báo tải về hoặc xem trực tiếp.
- 📋 **Đồng bộ Clipboard & Liên kết tức thì**: Gõ hoặc dán văn bản, mật khẩu, link web trên iPhone hoặc PC ➔ thiết bị kia nhận ngay với 1 nút bấm "Sao chép".
- 🔔 **Âm thanh Apple AirDrop Chime**: Phát âm thanh hai nốt nhẹ nhàng khi nhận tệp thành công (sử dụng Web Audio API tích hợp).
- 📂 **Mở thư mục tệp 1-click**: Bấm nút "Mở thư mục PC" để hiển thị ngay tệp trong Windows File Explorer.

---

## 🚀 Hướng dẫn khởi chạy

### Cách 1: Click đúp chuột (Khuyên dùng)
- Click đúp vào file **`start.bat`** trong thư mục dự án.
- Cửa sổ tự khởi động và tự động mở trình duyệt web trên máy tính tại địa chỉ: `http://localhost:5050`.

### Cách 2: Chạy bằng dòng lệnh Terminal
```bash
npm start
```

---

## 📱 Cách kết nối từ iPhone

1. Đảm bảo **iPhone và máy tính đang bắt chung 1 mạng Wi-Fi**.
2. Mở ứng dụng **Camera** trên iPhone.
3. Hướng camera vào **Mã QR** hiển thị trên màn hình máy tính (hoặc bấm nút "Mã QR" ở góc trên bên phải).
4. Nhấn vào thông báo màu vàng hiện ra để mở Safari.
5. **(Tùy chọn)**: Trên Safari, bấm nút **Chia sẻ (Share)** ở dưới cùng ➔ Chọn **Thêm vào MH chính (Add to Home Screen)** để lưu thành ứng dụng riêng trên màn hình iPhone!

---

## 🛠️ Cấu trúc thư mục

```
d:/Project/Guifile-iphone/
├── server.js              # Máy chủ backend Node.js (Express, WebSocket, Busboy streaming, QR generator)
├── package.json           # Danh sách thư viện phụ thuộc
├── start.bat              # Script khởi động 1-click cho Windows
├── received/              # Thư mục chứa các tệp đã nhận từ iPhone/máy tính
├── public/                # Giao diện người dùng Apple Glassmorphism
│   ├── index.html         # Giao diện chính responsive (PC & iPhone)
│   ├── css/style.css      # Hệ thống giao diện kính mờ iOS & dark mode
│   ├── js/app.js          # Logic truyền tệp, websocket, âm thanh, clipboard
│   ├── manifest.json      # Khai báo PWA cho iOS & Android
│   ├── sw.js              # Service worker
│   └── icons/             # Icon ứng dụng
```

---

## 💡 Lưu ý & Mẹo khắc phục sự cố

1. **Nếu quét mã QR trên iPhone nhưng không vào được**:
   - Kiểm tra xem máy tính và iPhone có đang kết nối cùng một tên Wi-Fi (SSID) không.
   - Khi Windows Firewall hiện bảng hỏi quyền mạng lần đầu, chọn **Allow access (Cho phép)** đối với Private Networks.
   - Nếu máy tính có nhiều card mạng (ví dụ cài VMware / VirtualBox), hãy mở khung Mã QR và chọn đúng bộ điều hợp Wi-Fi trong menu dropdown.
2. **Nếu muốn dùng khi không có router Wi-Fi**:
   - Bật tính năng **Điểm truy cập cá nhân (Personal Hotspot)** trên iPhone rồi kết nối máy tính vào đó, hoặc bật **Mobile Hotspot** trên Windows rồi kết nối iPhone vào. AirLocal hoạt động hoàn hảo 100%!
