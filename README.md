# Kỷ Niệm Sinh Nhật Nguyễn Kiêm Thành (08/12/2026)

Website quà tặng kỹ thuật số lưu giữ những khoảnh khắc sinh nhật ấm áp bên gia đình và bằng hữu.

## Cấu trúc thư mục
- `index.html`: Trang chính gồm Thiệp Mở Đầu, Hero, Dòng Thời Gian 4 Chương, Thư Viện 16 Ảnh, Thổi Nến Tương Tác, Bức Thư & Sổ Lưu Bút.
- `styles.css`: Giao diện chủ đề *Ánh Nến & Vàng Champagne* tối ưu đa thiết bị.
- `script.js`: Bộ lọc ảnh, Lightbox trình chiếu Ken Burns, nhạc nền hộp nhạc sinh nhật (Web Audio API, chạy offline không cần file ngoài), hiệu ứng bokeh/confetti và sổ lưu bút.
- `assets/images/`: 16 ảnh kỷ niệm chọn lọc từ Google Photos (08–09/12/2026).

## Cách đưa lên GitHub Pages
1. Tạo repository mới trên GitHub (ví dụ: `sinh-nhat-nguyen-kiem-thanh`).
2. Đưa toàn bộ thư mục này lên nhánh `main`:
   ```bash
   git init
   git add .
   git commit -m "Kỷ niệm sinh nhật Nguyễn Kiêm Thành 08/12/2026"
   git branch -M main
   git remote add origin https://github.com/<username>/sinh-nhat-nguyen-kiem-thanh.git
   git push -u origin main
   ```
3. Vào **Settings -> Pages -> Build and deployment**, chọn **Deploy from a branch** -> nhánh `main` / `/ (root)` -> **Save**.
