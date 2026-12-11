# HĐH Helper — Ôn tập Hệ điều hành

Ứng dụng trắc nghiệm chạy trên trình duyệt, lấy nội dung từ tài liệu `Tóm tắt ngân hàng câu hỏi Hệ điều hành`.

## Chạy local
- Giải nén thư mục.
- Mở terminal tại thư mục dự án.
- Chạy `python -m http.server 8000`
- Truy cập `http://localhost:8000`

Không nên mở `index.html` trực tiếp bằng `file://` vì trình duyệt có thể chặn `fetch()` đọc `questions.json`.

## Deploy GitHub Pages
1. Tạo repository mới, ví dụ `HDH-Helper`.
2. Upload `index.html`, `questions.json`, `README.md` lên nhánh `main`.
3. Vào Settings → Pages → Deploy from a branch → `main` / `/root`.
4. Chờ GitHub Pages triển khai.

## Tính năng
- Lọc theo ngân hàng câu hỏi 1, 2, 3, 4 điểm.
- Chọn 20, 40 hoặc toàn bộ câu trong bộ lọc.
- Trộn thứ tự câu hỏi.
- Chọn đáp án để xem đúng/sai, đáp án chính xác và giải thích ngay bên dưới.
- Danh sách câu hỏi để nhảy nhanh, tìm kiếm theo từ khóa.
- Tự lưu câu sai bằng LocalStorage và có chế độ ôn lại.
- Phím `1–4` hoặc `A–D` để chọn đáp án; `←` / `→` để chuyển câu.
- Giao diện tối/sáng, responsive cho điện thoại.

## Cấu trúc
- `index.html`: giao diện và logic luyện tập.
- `questions.json`: ngân hàng 49 câu hỏi trắc nghiệm.

## Nguồn nội dung
Các câu hỏi và phần giải thích được biên soạn từ tài liệu tóm tắt Hệ điều hành do người dùng cung cấp. Đây là bộ câu hỏi luyện tập được chuyển thể từ nội dung tóm tắt, không phải đề thi chính thức.
