# 🇰🇷 귀화 면접 – Quốc tịch Hàn · K-Talk (học thử miễn phí)

Web ôn phỏng vấn nhập quốc tịch Hàn Quốc (**귀화 면접 심사**): **250 câu hỏi – trả lời mẫu** theo 6 chủ đề, có nghĩa tiếng Việt + mẹo nhớ, nghe phát âm tiếng Hàn, thẻ lật, trắc nghiệm tiếng Hàn và đọc nhanh.

- **Học thử ngay:** https://chloehayi19-cloud.github.io/nat-interview/

## Mở khóa

| Phần | Số câu | STT | Mở khóa |
| --- | --- | --- | --- |
| Học thử miễn phí | 20 câu đầu | 1–20 | Miễn phí — cả 3 chế độ |
| Toàn bộ bộ câu hỏi | 230 câu còn lại | 21–250 | Mã mở khóa (gửi riêng cho người mua) |

- 20 câu đầu (STT 1–20, chủ đề Cá nhân & Gia đình) nằm trong `index.html` (miễn phí).
- 230 câu còn lại (STT 21–250) được **mã hóa** trong `nat-locked.js`. Dữ liệu khóa chỉ được giải mã trong trình duyệt sau khi nhập đúng mã; mã nguồn công khai không chứa nội dung câu khóa, không chứa mã.
- Mã không ghi trong kho mã công khai này (gửi riêng cho người mua). Sai mã sẽ báo “Mã chưa đúng”.

## Nội dung 250 câu — 6 chủ đề

| # | Chủ đề | Số câu | STT |
| --- | --- | --- | --- |
| 1 | Cá nhân & Gia đình (인적사항·가족·귀화 동기) | 26 | 1–26 |
| 2 | Quốc kỳ · Quốc ca · Ngày lễ (국가 상징·국경일·기념일) | 34 | 27–60 |
| 3 | Hiến pháp · Chính trị · Quyền & Nghĩa vụ (헌법·정치·국민의 권리와 의무) | 48 | 61–108 |
| 4 | Lịch sử Hàn Quốc (한국사) | 52 | 109–160 |
| 5 | Địa lý · Kinh tế · Văn hóa & Đời sống (지리·경제·문화·생활) | 56 | 161–216 |
| 6 | Tình huống thực tế & Quốc ca (상황 대처·애국가, gồm 8 đoạn đọc hiểu) | 34 | 217–250 |

## Tính năng

- 3 chế độ: **Thẻ lật** (mặt trước câu hỏi tiếng Hàn → mặt sau đáp án mẫu + nghĩa + mẹo nhớ), **Trắc nghiệm** (4 đáp án đều là câu trả lời mẫu tiếng Hàn, có nút **Xem nghĩa** câu hỏi; chọn xong hiện giải thích), **Đọc nhanh** (xem toàn bộ danh sách).
- Lọc theo 6 chủ đề (chủ đề khóa có 🔒 trước khi mở mã).
- Nghe phát âm tiếng Hàn bằng giọng Hàn của trình duyệt (`speechSynthesis`, `ko-KR`, tốc độ 0.82 — gần với giọng chậm của bản mini-app).
- Đánh dấu **Đã thuộc / Cần ôn lại**, lưu tiến độ trong trình duyệt (localStorage); mở khóa được ghi nhớ cho lần sau.
- Chạy hoàn toàn tĩnh trên GitHub Pages, không cần backend.

## Cấu trúc & triển khai

- Trang đang chạy nằm trong repo `chloehayi19-cloud/chloehayi19-cloud.github.io`, thư mục `nat-interview/` (GitHub Pages phục vụ nhánh `main`, thư mục gốc `/`).
- Tệp: `index.html` (giao diện + 20 câu miễn phí + mã JS giải mã), `nat-locked.js` (blob mã hóa 230 câu), `README.md`.
- Nguồn dựng: `work/nat-interview-web/` (`build_web.py`, `passcodes.json` — không đưa `passcodes.json` lên repo công khai).
- Nội dung gốc & bộ dựng Excel/audio/mini-app: `work/nat-interview/`.
- Sơ đồ mã hóa (giống `topik-flashcards/`): RC4-drop512 + khóa dẫn xuất SHA-256 (10.000 vòng, salt riêng); `content key CK = SHA256("nat-interview-lock:<salt>:items21-250")`; `wrap(code)` lưu trong blob để kiểm tra mã mà không lộ mã.

## Bản quyền

© Bản quyền thuộc về K-Talk. Tài liệu là công sức của đội ngũ K-Talk biên soạn dành riêng cho bạn. Mong bạn chỉ dùng để học cá nhân và không chia sẻ công khai nhé — sự tôn trọng của bạn là động lực để K-Talk làm thêm nhiều tài liệu hay nữa!

© K-Talk
