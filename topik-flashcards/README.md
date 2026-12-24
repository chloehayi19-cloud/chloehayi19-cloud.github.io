# K-Talk · Thẻ lật TOPIK 1–6 + 30 ngày giao tiếp

Web thẻ lật (flashcard) của K-Talk: 10.162 từ vựng TOPIK 1–6 và 30 ngày giao tiếp (3.000 câu).

- **Học trực tiếp:** https://chloehayi19-cloud.github.io/topik-flashcards/
- **Facebook:** https://www.facebook.com/profile.php?id=61596885463978

## Nội dung

| Phần | Số lượng | Mở khóa |
| --- | --- | --- |
| TOPIK 1 | 800 từ | Tặng kèm khi mua TOPIK 3 trở lên (mã KTALK3/4/5/6 hoặc mã VIP) |
| TOPIK 2 | 1.068 từ | Tặng kèm khi mua TOPIK 3 trở lên (mã KTALK3/4/5/6 hoặc mã VIP) |
| TOPIK 3 | 1.555 từ | Mật mã TOPIK 3 (hoặc mã VIP) |
| TOPIK 4 | 2.089 từ | Mật mã TOPIK 4 (hoặc mã VIP) |
| TOPIK 5 | 2.171 từ | Mật mã TOPIK 5 (hoặc mã VIP) |
| TOPIK 6 | 2.479 từ | Mật mã TOPIK 6 (hoặc mã VIP) |
| 30 ngày giao tiếp · Ngày 01 | 100 câu | Miễn phí |
| 30 ngày giao tiếp · Ngày 02–30 | 2.900 câu | Mật mã 30 ngày (hoặc mã VIP) |

- **File Excel TOPIK 1 & 2 được tặng miễn phí; Thẻ lật TOPIK 1 & 2 được tặng kèm miễn phí khi mua bộ TOPIK 3 trở lên** — nhập bất kỳ mã TOPIK 3/4/5/6 nào (hoặc mã VIP) là mở cả TOPIK 1–2 lẫn cấp đã mua.
- Cả 6 cấp TOPIK (10.162 từ) đều được mã hóa trong `vocab-locked.js`; `vocab.js` để trống (`window.TOPIK_VOCAB = []`).
- Mã `KTALK30` (bộ 30 ngày) chỉ mở Ngày 02–30, không mở TOPIK 1–2 hay TOPIK 3–6.
- Bản ghi TOPIK 1–2 có wrap cho cả 5 mã (KTALK3, KTALK4, KTALK5, KTALK6, KTALKVIP); bản ghi TOPIK 3–6 có wrap cho mã cấp đó + VIP, kèm `bonus` (khóa nội dung của TOPIK 1–2) để máy đã mở TOPIK 3–6 từ trước vẫn tự mở được TOPIK 1–2.
- Ngày 01 nằm trong `vocab-30d.js` (miễn phí); Ngày 02–30 được mã hóa trong `vocab-30d-locked.js`.
- File nghe MP3 trọn ngày: `audio-30d/Day-01.mp3` … `Day-30.mp3` (mỗi file ~2,7–3,4 MB, tổng ~90 MB; nguồn `downloads/korean-30-days-audio-by-day/`). Trang chỉ hiện thanh phát + link tải cho ngày đang xem khi ngày đó đã mở khóa.
- Dữ liệu khóa chỉ được giải mã trong trình duyệt sau khi nhập đúng mật mã; mã nguồn công khai không chứa dữ liệu gốc của phần khóa.
- Mật mã không ghi trong kho mã công khai này (gửi riêng cho người mua).

## Tính năng

- Ba phần chuyển qua lại: 🗂️ TOPIK 1–6, 🗣️ 30 ngày giao tiếp và 🤖 Khảo bài
- 🤖 Khảo bài (chatbot cô giáo K-Talk): mỗi lượt 10 câu ngẫu nhiên trong Ngày 01–30 (Ngày 01 miễn phí; Ngày 02–30 dùng chung mật mã với Thẻ lật 30 ngày), chọn kiểu 🎯 Trắc nghiệm (4 đáp án) / ⌨️ Gõ câu tiếng Hàn (bỏ qua dấu câu, khoảng trắng dư) / 🎧 Nghe & chọn đáp án; bot phản hồi ngay kèm giải thích, tự động đọc phát âm (bật/tắt), tổng kết điểm x/10 với 🔁 Ôn lại câu sai và ▶️ Khảo lượt mới
- Lọc theo cấp / ngày, chủ đề, trạng thái (chưa học / cần ôn / đã thuộc)
- Tìm kiếm theo từ Hàn, nghĩa Việt, English
- Trộn thẻ, lật thẻ, vuốt trái/phải để chuyển thẻ
- Nghe phát âm: trên GitHub Pages dùng giọng Hàn của trình duyệt (Web Speech API, `ko-KR`, không cần máy chủ); trong mini-app Pickle ưu tiên `/api/tts` (giọng Papago nữ/nam)
- 🎧 Tab 🗣️ 30 ngày: thanh phát trọn ngày **🎧 Nghe trọn Ngày XX** (`<audio controls preload="none">` → `audio-30d/Day-XX.mp3`) kèm nút **⬇️ Tải MP3** (`download="K-Talk-30-Ngay-Day-XX.mp3"`). Ngày 01 miễn phí; Ngày 02–30 chỉ hiện sau khi nhập mật mã 30 ngày / mã VIP (chưa mở khóa thì không có player hay link tải). Thanh tự dừng khi chuyển ngày, chuyển tab, hoặc bấm nút nghe phát âm trên thẻ.
- Lưu tiến độ học trong trình duyệt (localStorage)

## Triển khai (deploy)

Trang là tệp tĩnh, không cần build. Bản đang chạy nằm trong repo
`chloehayi19-cloud/chloehayi19-cloud.github.io`, thư mục `topik-flashcards/`
(GitHub Pages của repo đó phục vụ nhánh `main`, thư mục gốc `/`).

Để cập nhật: sửa `index.html` hoặc các tệp `vocab*.js` rồi commit & push vào nhánh `main`
của repo đó; sau khoảng 1 phút trang mới sẽ lên.

- Nguồn: `work/topik-flashcards/` (bản gộp mini-app Pickle: `index.html`, `vocab.js`, `vocab-locked.js`, `vocab-30d.js`, `vocab-30d-locked.js`)
- Ảnh chia sẻ mạng xã hội: `og.png` (1200×630), tạo bằng `work/make_og_topik.py`

## Ghi chú kỹ thuật

- Trang tĩnh, chạy trên GitHub Pages, không cần backend (`app.py` của mini-app không nằm trong thư mục này).
- Phát âm trên web tĩnh dùng giọng Hàn có sẵn trên máy người học (`speechSynthesis`, `ko-KR`, tốc độ 0.82 gần với giọng chậm của mini-app). Trang tự nhận biết không có `/api/tts` trên `*.github.io` nên không gửi yêu cầu lỗi; nút chọn 👩 Nữ / 👨 Nam vẫn hoạt động khi máy có giọng nam/nữ tiếng Hàn. Trình duyệt trong app Facebook thường chặn âm thanh — trang sẽ nhắc mở bằng Safari/Chrome.
- Trong mini-app Pickle (có backend Flask `/api/tts`), trang tự kiểm tra `/api/load` và tiếp tục ưu tiên giọng Papago qua `/api/tts`; chỉ khi `/api/tts` lỗi mới chuyển sang giọng trình duyệt.
- Các tệp trong `audio-30d/` là tệp tĩnh công khai trên GitHub Pages (không mã hóa như `vocab-30d-locked.js`); giao diện chỉ hiển thị thanh phát / link tải cho ngày đã mở khóa. Bộ MP3 này không nằm trong gói mini-app Pickle (gói sẽ quá nặng ~90 MB).

© K-Talk
