# HĐH Helper

Ứng dụng trắc nghiệm ôn tập **Hệ điều hành**. Chọn đáp án để xem kết quả và phần giải thích ngay dưới câu hỏi.

## Features

- Bộ câu hỏi được chia theo mức **1, 2, 3 và 4 điểm**.
- Chọn số lượng câu luyện tập: **20, 40 hoặc toàn bộ** câu trong mục đang chọn.
- Trộn thứ tự câu hỏi để mỗi lượt ôn tập có trải nghiệm khác nhau.
- Hiển thị đáp án đúng/sai và giải thích sau khi chọn đáp án.
- Đánh dấu câu trả lời sai và luyện lại trong chế độ **Ôn câu sai**.
- Tìm kiếm câu hỏi và chuyển nhanh đến câu bất kỳ trong danh sách.
- Theo dõi tiến độ làm bài; hỗ trợ phím tắt `1–4`, `A–D`, `←` và `→`.
- Giao diện sáng/tối, tương thích với máy tính và điện thoại.
- Lưu lịch sử câu sai và tùy chọn giao diện bằng `localStorage` trên trình duyệt.

## Nội dung

Ngân hàng hiện có **49 câu trắc nghiệm**, được biên soạn và chuyển thể từ tài liệu tóm tắt ngân hàng câu hỏi Hệ điều hành:

| Phần | Nội dung | Số câu |
|---|---|---:|
| I | Câu hỏi 1 điểm | 15 |
| II | Câu hỏi 2 điểm | 12 |
| III | Câu hỏi 3 điểm | 10 |
| IV | Câu hỏi 4 điểm | 12 |
| | **Tổng cộng** | **49** |

> Đây là bộ câu hỏi luyện tập được chuyển thể từ tài liệu tóm tắt, không phải đề thi chính thức và chưa đại diện cho toàn bộ ngân hàng câu hỏi gốc.

## Run locally

Ứng dụng tải dữ liệu câu hỏi từ `questions.json`, vì vậy hãy chạy bằng local server thay vì mở trực tiếp `index.html` qua `file://`.

```bash
python -m http.server 8000
```

Mở trình duyệt tại:

```text
http://localhost:8000
```

## Deploy to GitHub Pages

1. Tạo một repository trên GitHub.
2. Upload ba file `index.html`, `questions.json` và `README.md` vào **thư mục gốc** của repository.
3. Mở **Settings → Pages**.
4. Trong **Build and deployment**, chọn **Deploy from a branch**.
5. Chọn branch `main`, thư mục `/(root)`, sau đó nhấn **Save**.
6. Đợi GitHub Pages hoàn tất triển khai. Đường dẫn trang sẽ có dạng:

   ```text
   https://<username>.github.io/<repository-name>/
   ```

Mỗi lần cập nhật `index.html` hoặc `questions.json`, chỉ cần commit/push thay đổi lên branch đã chọn. GitHub Pages sẽ tự triển khai lại.

## Project structure

```text
HDH-Helper/
├── index.html       # Giao diện và logic ứng dụng
├── questions.json   # Ngân hàng câu hỏi và lời giải
└── README.md        # Tài liệu dự án
```

## Data & privacy

- Không cần tài khoản, backend hoặc database.
- Dữ liệu câu hỏi được đọc từ file `questions.json` trong repository.
- Câu sai và tùy chọn giao diện được lưu cục bộ bằng `localStorage` của trình duyệt hiện tại; dữ liệu này không tự đồng bộ giữa các thiết bị hoặc trình duyệt.
