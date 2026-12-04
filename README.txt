TAP2ME – FRIENDSHIP (cập nhật nhạc và Google Sheet)
1. Nhạc M4A đã tích hợp, phát khi chạm mở thư; nút nhạc để dừng/phát lại.
2. Mở Google Sheet: https://docs.google.com/spreadsheets/d/1wmAvWpbB12hUqsILFp7Rb9Pf7xXYXwDn1YRwsuIh5Y0/edit
3. Tiện ích mở rộng > Apps Script. Dán Code.gs (nếu đã có script khác, sao lưu trước). Mã bí mật MAT_KHAU đã tạo ngẫu nhiên, có thể đổi; chỉ chia sẻ riêng với khách.
4. Deploy > New deployment > Web app. Execute as Me; Who has access: Anyone. Cấp quyền truy cập Sheet. Sao chép URL kết thúc /exec, dán vào diaryUrl trong data.js (không dùng link Sheet thay thế).
5. Upload index.html, data.js, images/, video/, music/ vào thư mục friendship-he trong repo relationship. KHÔNG upload Code.gs hoặc README lên repo công khai. Giữ Sheet ở chế độ riêng tư. Chỉ đăng ảnh và nhạc khi có quyền sử dụng.
6. Kiểm tra mở thư, nhạc, đăng nhập nhật ký, gửi lời nhắn và xem tab NhatKy. Tab được tạo tự động khi API được gọi đúng mã. Chưa triển khai Web App; trước khi có URL /exec nhật ký chỉ lưu cục bộ. Chưa kiểm thử trực tiếp trên điện thoại.
