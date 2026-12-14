# Thiệp mời tốt nghiệp – Duy Lợi

Website tĩnh dùng HTML/CSS/JavaScript, tương thích GitHub Pages.

## Tùy chỉnh nhanh
- Ảnh chân dung: `assets/portrait.jpg` (đã cắt từ ảnh gốc, thu hẹp hai bên và cắt phần dưới).
- Tên, lớp, trường, giờ và ngày: sửa trong `index.html`.
- Nhạc nền: do trình duyệt và quyền sử dụng nhạc, website chỉ phát file `music.mp3` do bạn tự thêm vào thư mục gốc. Dùng bản nhạc bạn có quyền sử dụng/phân phối. Nhạc bắt đầu sau khi khách bấm “Mở Thiệp”.

## Đăng lên GitHub Pages
1. Tạo repository mới trên GitHub.
2. Tải toàn bộ nội dung thư mục này lên repository (giữ nguyên thư mục `assets`).
3. Vào Settings → Pages → Deploy from a branch → chọn `main` và `/ (root)` → Save.
4. Đợi GitHub Pages xuất bản rồi mở URL được cung cấp.

## Lưu ý về biểu mẫu
Bản hiện tại lưu RSVP và lời chúc trong `localStorage` của trình duyệt người gửi. Dữ liệu không tự gửi về chủ thiệp và không đồng bộ giữa các khách. Muốn tất cả câu trả lời/lời chúc tập trung về một nơi, cần kết nối Google Sheets/Apps Script hoặc dịch vụ biểu mẫu ở bước tiếp theo.
