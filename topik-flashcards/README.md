# K-Talk · Thẻ lật TOPIK 1 & 2

Web thẻ lật (flashcard) 1.868 từ vựng TOPIK 1 & 2: nghĩa tiếng Việt, câu ví dụ và phát âm tiếng Hàn.

- **Học trực tiếp:** https://chloehayi19-cloud.github.io/topik-flashcards/
- **Facebook:** https://www.facebook.com/profile.php?id=61596885463978

## Nội dung

| Cấp | Số từ |
| --- | --- |
| TOPIK 1 | 800 |
| TOPIK 2 | 1.068 |
| **Tổng** | **1.868** |

Mỗi thẻ có: từ tiếng Hàn, nghĩa tiếng Việt, câu ví dụ Hàn–Việt, phát âm bằng giọng Hàn của trình duyệt.

## Tính năng

- Lọc theo cấp (TOPIK 1 / TOPIK 2), chủ đề, trạng thái (chưa học / cần ôn / đã thuộc)
- Tìm kiếm theo từ Hàn hoặc nghĩa Việt
- Trộn thẻ, lật thẻ, vuốt trái/phải để chuyển thẻ
- Nghe phát âm từ và câu ví dụ (Web Speech API, không cần máy chủ)
- Lưu tiến độ học trong trình duyệt (localStorage)

## Triển khai (deploy)

Trang là tệp tĩnh, không cần build. Bản đang chạy nằm trong repo
`chloehayi19-cloud/chloehayi19-cloud.github.io`, thư mục `topik-flashcards/`
(GitHub Pages của repo đó phục vụ nhánh `main`, thư mục gốc `/`).

Để cập nhật: sửa `index.html` hoặc `vocab.js` rồi commit & push vào nhánh `main`
của repo đó; sau khoảng 1 phút trang mới sẽ lên.

- Nguồn dữ liệu: `work/topik-flashcards/vocab.js` (TOPIK 1: 800 từ, TOPIK 2: 1.068 từ)
- Ảnh chia sẻ mạng xã hội: `og.png` (1200×630), tạo bằng `work/make_og_topik.py`

## Ghi chú kỹ thuật

- Trang tĩnh, chạy trên GitHub Pages, không cần backend.
- `vocab.js` chứa toàn bộ dữ liệu dưới dạng `window.TOPIK_VOCAB`.
- Phát âm dùng giọng Hàn có sẵn trên máy người học. Trình duyệt trong app Facebook thường chặn âm thanh — trang sẽ nhắc mở bằng Safari/Chrome.

© K-Talk
