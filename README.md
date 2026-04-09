# Hành trình VLUTE RPG

Trò chơi web nhỏ giới thiệu ngành CNNT-FIT tại VLUTE. Người chơi di chuyển trên bản đồ thu thập các chữ cái **V L U T E**, chiến đấu với quái vật, sau đó đánh bại boss để mở trang tuyển sinh VLUTE.

## Chạy nhanh
1. Cài Python (có sẵn trên hầu hết máy).
2. Tại thư mục repo, chạy:
   ```bash
   python -m http.server 8000
   ```
3. Mở trình duyệt tại http://localhost:8000 và bắt đầu chơi.

> Có thể mở trực tiếp file `index.html`, nhưng chạy qua máy chủ tĩnh giúp tránh vấn đề bảo mật trình duyệt.

## Điều khiển & luật chơi
- **Di chuyển**: phím mũi tên.
- **Thu thập chữ**: bước lên ô có chữ cái.
- **Chiến đấu**: va chạm với quái sẽ tự động giao tranh, chú ý máu còn lại.
- Khi đủ 5 chữ cái, boss xuất hiện. Đánh bại boss sẽ tự mở trang tuyển sinh VLUTE.

## Triển khai Azure (gợi ý)
- Phù hợp Azure Static Web Apps hoặc Azure App Service (web tĩnh).
- Thư mục gốc: repo hiện tại. Entry: `index.html`.
- Có thể lưu trữ ảnh nhân vật ở GitHub hoặc Azure Blob Storage rồi tham chiếu từ HTML/JS.
