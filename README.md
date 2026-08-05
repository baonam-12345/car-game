<<<<<<< HEAD
# 🏎️ NÉ XE 2D – Dodge Racer

Game lái xe 2D: xe NPC **chạy ngược chiều** lao thẳng xuống, người chơi phải né để sống sót càng lâu càng tốt. Viết bằng **HTML + CSS + JavaScript** thuần (một file duy nhất, không cần cài đặt gì).

## 🎮 Cách chơi
- **← →** hoặc **A / D** để lái xe
- **Kéo chuột / cảm ứng** trên điện thoại để rê xe
- **P** tạm dừng · nút 🔊 tắt/bật âm thanh

## ⚙️ 4 chế độ (từ dễ đến khó)
| Chế độ | Đặc điểm |
|---|---|
| 🟢 **EASY** | Xe ít, chạy chậm — luyện tay lái |
| 🟡 **MEDIUM** | Tốc độ ổn định, xe khá đông, thỉnh thoảng xe đổi làn |
| 🟠 **HARD** | Xe đông, chạy nhanh, ban đêm, có xe đổi làn + đi thành "tường" |
| 🔴 **ASIAN MODE** | Địa ngục: tốc độ cực cao, xe đổi làn liên tục, có xe còi ưu tiên, đêm đỏ máu |

## 🏆 Tính điểm
- Điểm = **thời gian sống (giây) × 10**
- Cứ mỗi **0,1 giây** được **1 điểm**, mỗi 1 giây được 10 điểm.
- Kỷ lục (best) của từng chế độ được lưu lại trên trình duyệt.

## 🚧 Sự kiện "QUÁ THAM LAM" (giây 30)
- Sống được tới **giây 30** → cả 4 làn đường bị **hàng ngang xe chặn kín, không còn lối né**.
- Banner hiện: **"🚧 NHƯỜNG NGƯỜI KHÁC ĐI, QUÁ THAM LAM :)))"**
- Nếu chết bởi hàng xe này, màn hình kết quả sẽ ghi **"QUÁ THAM LAM! :)))"** thay vì "VA CHẠM!".
- Đây là "trần" của game: chơi giỏi tới 30s là hết đường — nên nhường người khác đi thôi 😅

## ▶️ Cách chạy

### Cách 1 – Mở trực tiếp
Mở file `index.html` bằng trình duyệt bất kỳ (Chrome, Edge, Firefox...).

### Cách 2 – Chạy server (chơi được qua WiFi / mạng LAN)
Mở terminal trong thư mục chứa game:
```bash
python3 -m http.server 8000
```
Rồi mở trình duyệt: `http://localhost:8000`
Máy khác cùng mạng WiFi mở: `http://<IP-máy-chạy-server>:8000` (xem IP bằng `ipconfig`/`ifconfig`).

### Cách 3 – Chơi trên điện thoại
Mở link live preview từ chat (chạy qua internet) hoặc truy cập IP máy như cách 2.

## 📁 Cấu trúc
```
dodge-game/
├── index.html        ← toàn bộ game (HTML + CSS + JS)
├── sprites/          ← ảnh xe PNG (tạo riêng, nền trong suốt)
│   ├── red.png orange.png yellow.png green.png
│   ├── teal.png blue.png purple.png pink.png   ← xe NPC các màu
│   └── player_clean.png                        ← xe người chơi
└── README.md         ← file này
```

> 💡 Về ảnh xe: game dùng sprite xe tự tạo (không phải ảnh tải từ Google — tránh bản quyền và link chết). Xe NPC có 8 màu, xe người chơi màu xanh dương có vằn đua. Nếu muốn thay ảnh xe khác, chỉ cần thay file PNG trong thư mục `sprites/` (nền trong suốt, cùng tên file).
=======
# car-game
>>>>>>> 8d6b5c9a2c8ee350543c205a0ca5b8db52680e45
