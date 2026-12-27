# K-Talk · Thẻ lật TOPIK 1–6 + 30 ngày giao tiếp + 🇰🇷 Quốc tịch

Web thẻ lật (flashcard) của K-Talk: 10.162 từ vựng TOPIK 1–6, 30 ngày giao tiếp (3.000 câu) và bộ **🇰🇷 Quốc tịch Hàn (귀화 면접 — 250 câu)** gộp từ `nat-interview/`. Một link duy nhất cho cả 4 phần.

- **Học trực tiếp:** https://chloehayi19-cloud.github.io/topik-flashcards/
- **Facebook:** https://www.facebook.com/profile.php?id=61596885463978

## Nội dung

| Phần | Số lượng | Mở khóa |
| --- | --- | --- |
| TOPIK 1 | 800 từ | Tặng kèm khi mua TOPIK 3 trở lên (mã TOPIK 3/4/5/6 hoặc mã VIP) |
| TOPIK 2 | 1.068 từ | Tặng kèm khi mua TOPIK 3 trở lên (mã TOPIK 3/4/5/6 hoặc mã VIP) |
| TOPIK 3 | 1.555 từ | Mật mã TOPIK 3 (hoặc mã VIP) |
| TOPIK 4 | 2.089 từ | Mật mã TOPIK 4 (hoặc mã VIP) |
| TOPIK 5 | 2.171 từ | Mật mã TOPIK 5 (hoặc mã VIP) |
| TOPIK 6 | 2.479 từ | Mật mã TOPIK 6 (hoặc mã VIP) |
| 30 ngày giao tiếp · Ngày 01 | 100 câu | Miễn phí |
| 30 ngày giao tiếp · Ngày 02–30 | 2.900 câu | Mật mã 30 ngày (hoặc mã VIP) |
| 🇰🇷 Quốc tịch · Học thử | 20 câu đầu (STT 1–20), 6 chủ đề | Miễn phí — cả 3 chế độ Thẻ lật · Trắc nghiệm · Đọc nhanh + nghe thử MP3 `audio-quoctich/sample-20.mp3` (5:25) |
| 🇰🇷 Quốc tịch · Trọn bộ | 230 câu còn lại (STT 21–250) + 6 file MP3 theo chủ đề (83 phút) | Mật mã Quốc tịch (hoặc mã VIP) |

- **File Excel TOPIK 1 & 2 được tặng miễn phí; Thẻ lật TOPIK 1 & 2 được tặng kèm miễn phí khi mua bộ TOPIK 3 trở lên** — nhập bất kỳ mã TOPIK 3/4/5/6 nào (hoặc mã VIP) là mở cả TOPIK 1–2 lẫn cấp đã mua.
- Cả 6 cấp TOPIK (10.162 từ) đều được mã hóa trong `vocab-locked.js`; `vocab.js` để trống (`window.TOPIK_VOCAB = []`).
- Bộ 30 ngày có mật mã riêng, chỉ mở Ngày 02–30, không mở TOPIK 1–2 hay TOPIK 3–6.
- Bản ghi TOPIK 1–2 có wrap cho cả 5 mã (TOPIK 3, 4, 5, 6 và VIP); bản ghi TOPIK 3–6 có wrap cho mã cấp đó + VIP, kèm `bonus` (khóa nội dung của TOPIK 1–2) để máy đã mở TOPIK 3–6 từ trước vẫn tự mở được TOPIK 1–2.
- Ngày 01 nằm trong `vocab-30d.js` (miễn phí); Ngày 02–30 được mã hóa trong `vocab-30d-locked.js`.
- Bộ 🇰🇷 Quốc tịch (230 câu khóa) được mã hóa trong `nat-locked.js` (cùng sơ đồ RC4-drop512 + SHA-256 nhưng salt riêng; bản gốc `nat-interview/nat-locked.js`). 20 câu đầu miễn phí nằm trong `index.html`.
- 🎧 File nghe Quốc tịch nằm trong `audio-quoctich/` (`sample-20.mp3` + `01`–`06` theo 6 chủ đề, tổng ~40 MB, chép từ `nat-interview/audio/`).
- 🎧 File nghe MP3 TOPIK nằm trong `audio-topik/` (71 file, ~512 MB, giọng `ko-kr-storyteller-9`, 64 kbps mono 24 kHz; nguồn `downloads/topik-{1..6}-audio/` kèm `TOPIK-N-tracklist.txt`): TOPIK 1 `TOPIK-1-Part-01…04.mp3` (800 từ · 51,5 phút), TOPIK 2 `TOPIK-2-Part-01…06.mp3` (1.068 từ · 75,8 phút), TOPIK 3 `TOPIK-3-Part-01…08.mp3` (1.555 từ · 106,9 phút), TOPIK 4 `TOPIK-4-Part-01…16.mp3` (2.089 từ · 270,9 phút), TOPIK 5 `TOPIK-5-Part-01…17.mp3` (2.171 từ · 282,4 phút), TOPIK 6 `TOPIK-6-Part-01…20.mp3` (2.479 từ · 331,2 phút) — tổng 10.162 từ · 71 part · 1.118,6 phút. Thời lượng hiển thị cho từng Part (`~17.0 phút`) là thời lượng thật của file MP3 (ffprobe), thời lượng cấp (`282.4 phút`) là tổng thật của các Part.
- **Một ô mật mã dùng chung:** mã nhập ở bất kỳ ô mật mã nào (TOPIK 1–6, 30 ngày hay 🇰🇷 Quốc tịch) sẽ tự mở đúng phần mà mã đó khớp — mã VIP mở cả TOPIK 1–6 + 30 ngày + Quốc tịch; mã TOPIK chỉ mở TOPIK (kèm quà TOPIK 1–2); mã 30 ngày chỉ mở 30 ngày; mã Quốc tịch chỉ mở Quốc tịch. Mã không khớp phần đang đứng sẽ báo xanh là đã mở khóa phần khác và chỉ sang tab tương ứng.
- Mở thẳng một tab bằng URL: `#quoc-tich` (hoặc `?tab=quoc-tich`), `#30-ngay`, `#khao-bai`, `#topik`. Khi bấm đổi tab, hash URL được cập nhật theo.
- Trạng thái mở khóa Quốc tịch (localStorage `nat_unlock_full_v1`) và tiến độ (localStorage `nat_status_<id>`) dùng chung với trang `/nat-interview/` cũ (cùng origin), nên đã mở khóa ở trang cũ thì sang đây cũng đã mở khóa.

- File nghe MP3 trọn ngày: `audio-30d/Day-01.mp3` … `Day-30.mp3` (mỗi file ~2,7–3,4 MB, tổng ~90 MB; nguồn `downloads/korean-30-days-audio-by-day/`). Trang chỉ hiện thanh phát + link tải cho ngày đang xem khi ngày đó đã mở khóa.
- Dữ liệu khóa chỉ được giải mã trong trình duyệt sau khi nhập đúng mật mã; mã nguồn công khai không chứa dữ liệu gốc của phần khóa.
- Mật mã không ghi trong kho mã công khai này (gửi riêng cho người mua).

## Tính năng

- 🧡 Giao diện **K-Talk Babbel Editorial** (2026-12-27): nền kem ấm `#F6F4EF` phẳng, thẻ/khối trắng `#FFFFFF` bo 16–24px viền mảnh `1px #E6E1D6` + bóng khuếch tán, tiêu đề & chữ Hàn lớn dùng serif `Fraunces` + `Noto Serif KR` (chữ Hàn/Việt/Anh còn lại: `Inter` + `Noto Sans KR`, tải từ Google Fonts, có font dự phòng), điểm nhấn cam Babbel `#FF5A00` cho tab đang chọn, thanh tiến độ, nút CTA (Tải MP3, Mở khóa, Lật thẻ, Câu tiếp…), nút **↻ Cần ôn lại** kem cam `#FFF4ED` / viền `#FDBA74` / chữ `#C2410C`, nút **✓ Đã thuộc** xanh bạc hà `#ECFDF5` / viền `#6EE7B7` / chữ `#065F46`; logo pill bé thỏ K-Talk + badge *K-Talk* nghiêng màu cam; đồng bộ cả 4 tab (TOPIK 1–6, 30 ngày, Khảo bài, Quốc tịch), thanh nghe MP3, chip chọn cấp/ngày, khung nhập mã khóa và thẻ lật 3D. Phần ghi đè giao diện nằm cuối khối `<style>` (`K-Talk Babbel Editorial Skin`), chỉ đổi CSS, không đổi dữ liệu / logic / khóa localStorage; trên desktop (≥640px) dãy chip cấp/chủ đề của Khảo bài tự xuống dòng thay vì cắt chữ và bong bóng chatbot rộng 480px; luôn hiển thị bảng màu kem kể cả khi máy đặt chế độ tối.
- Bốn phần chuyển qua lại: 🗂️ TOPIK 1–6, 🗣️ 30 ngày giao tiếp, 🤖 Khảo bài và 🇰🇷 Quốc tịch (귀화 면접 — 250 câu hỏi–đáp mẫu theo 6 chủ đề: Thẻ lật · Trắc nghiệm · Đọc nhanh · 🎧 MP3)
- 🤖 Khảo bài (chatbot cô giáo K-Talk): **chọn nguồn khảo bài** ngay đầu tab bằng thanh 3 lựa chọn — **🗣️ 30 ngày** (Ngày 01 miễn phí; Ngày 02–30 dùng chung mật mã với Thẻ lật 30 ngày; kiểu 🎯 Trắc nghiệm / ⌨️ Gõ câu tiếng Hàn / 🎧 Nghe & chọn đáp án), **🗂️ TOPIK 1–6** (chọn cấp 1–6, theo đúng khóa TOPIK hiện tại: TOPIK 1–2 tặng kèm khi mở TOPIK 3–6, TOPIK 3–6 mở bằng mã cấp đó hoặc mã VIP; từ vựng cấp đã mở, kiểu 🎯 Trắc nghiệm / ⌨️ Gõ từ tiếng Hàn / 🎧 Nghe & chọn nghĩa) và **🇰🇷 Quốc tịch (250 câu)** (chọn Tất cả hoặc 1 trong 6 chủ đề; chưa có mã khảo trong 20 câu đầu STT 1–20 miễn phí, mã Quốc tịch hoặc mã VIP mở đủ 250 câu; kiểu 🎯 Trắc nghiệm chọn đáp án mẫu / ✍️ Tự kiểm tra rồi chấm điểm). Mỗi lượt 10 câu ngẫu nhiên, bot phản hồi ngay kèm giải thích (TOPIK có thêm câu ví dụ), tự động đọc phát âm (bật/tắt), tổng kết điểm x/10 với 🔁 Ôn lại câu sai và ▶️ Khảo lượt mới; khung khóa có ô mật mã mở nhanh (mã gói nào mở đúng gói đó, mã VIP mở cả 3), giữ nguyên mã và quy tắc khóa của 4 tab
- Lọc theo cấp / ngày, chủ đề, trạng thái (chưa học / cần ôn / đã thuộc)
- Tìm kiếm theo từ Hàn, nghĩa Việt, English
- Trộn thẻ, lật thẻ, vuốt trái/phải để chuyển thẻ
- Nghe phát âm: trên GitHub Pages dùng giọng Hàn của trình duyệt (Web Speech API, `ko-KR`, không cần máy chủ); trong mini-app Pickle ưu tiên `/api/tts` (giọng Papago nữ/nam)
- 🎧 Tab 🗂️ TOPIK 1–6: thanh nghe MP3 nằm ngay dưới dãy tab cấp độ và đi theo cấp đang chọn — dropdown chọn Part (`Part 01 · #1–#200 · ~12.6 phút`, `<select>`), `<audio controls preload="metadata">` (`audio-topik/TOPIK-N-Part-XX.mp3`) và nút **⬇️ Tải MP3** (`download="K-Talk-TOPIK-N-Part-XX.mp3"`), kèm dòng chủ đề của Part. Ở tab **Tất cả**, dropdown gom mọi cấp đã mở khóa (nhóm theo TOPIK 1–6 — tối đa 71 Part khi có mã VIP). Cấp đang khóa: thanh không có player / link tải (không có `src` trong DOM), chỉ hiện **🔒 Nhập mã mở khóa để nghe & tải MP3** — nhập mã của cấp đó (mã TOPIK 3 mở TOPIK 1–3; mã TOPIK 4/5/6 mở cấp đó kèm TOPIK 1–2) hoặc mã VIP (mở cả 6 cấp) là thanh dùng được ngay. Thanh tự dừng khi chuyển tab, chuyển cấp sang cấp khóa, hoặc bấm nghe phát âm trên thẻ.
- 🎧 Tab 🗣️ 30 ngày: thanh phát trọn ngày **🎧 Nghe trọn Ngày XX** (`<audio controls preload="none">` → `audio-30d/Day-XX.mp3`) kèm nút **⬇️ Tải MP3** (`download="K-Talk-30-Ngay-Day-XX.mp3"`). Ngày 01 miễn phí; Ngày 02–30 chỉ hiện sau khi nhập mật mã 30 ngày / mã VIP (chưa mở khóa thì không có player hay link tải). Thanh tự dừng khi chuyển ngày, chuyển tab, hoặc bấm nút nghe phát âm trên thẻ.
- 🇰🇷 Tab Quốc tịch: **Thẻ lật** (câu hỏi tiếng Hàn → đáp án mẫu + nghĩa + mẹo nhớ), **Trắc nghiệm**, **Đọc nhanh**, đánh dấu **Đã thuộc / Cần ôn lại**, lọc theo 6 chủ đề (Cá nhân · Quốc kỳ–Quốc ca · Hiến pháp–Chính trị · Lịch sử · Địa lý–Văn hóa · Tình huống & Quốc ca). Thanh **🎧 Nghe trọn** nằm ngay trên bộ thẻ: chưa mở khóa → `sample-20.mp3` (20 câu đầu, miễn phí); đã mở khóa → theo chủ đề đang chọn (ở chip Tất cả có dropdown chọn chủ đề nghe) + tab **🎧 MP3** tổng hợp 6 chủ đề nghe trực tiếp & tải từng file. Chưa mở khóa thì không có `<audio>` nào của 6 chủ đề trong DOM.
- Lưu tiến độ học trong trình duyệt (localStorage)

## Triển khai (deploy)

Trang là tệp tĩnh, không cần build. Bản đang chạy nằm trong repo
`chloehayi19-cloud/chloehayi19-cloud.github.io`, thư mục `topik-flashcards/`
(GitHub Pages của repo đó phục vụ nhánh `main`, thư mục gốc `/`).

Để cập nhật: sửa `index.html` hoặc các tệp `vocab*.js` rồi commit & push vào nhánh `main`
của repo đó; sau khoảng 1 phút trang mới sẽ lên.

- Bản gộp được dựng bằng `work/nat-merge/build_merged.py web` (đọc `work/nat-merge/base_topik_index.html` + `work/nat-merge/base_nat_index.html`); bản mini-app Pickle dựng bằng `build_merged.py miniapp` ra `work/topik-flashcards/index.html` (không có MP3: `AUDIO = null`, thanh nghe 30 ngày ẩn, chân trang Quốc tịch có link mở bản web). Phần chọn nguồn Khảo bài (30 ngày / TOPIK 1–6 / Quốc tịch) nằm trong `work/nat-merge/quiz_sources.py` + `work/nat-merge/quiz_block_new.js`, được `build_merged.py` gọi vào (và cầu `window.KTALK_NAT` có thêm `topics` / `getItems` / `isTopicLocked` để lấy dữ liệu Quốc tịch theo chủ đề).

- Nguồn: `work/topik-flashcards/` (bản gộp mini-app Pickle: `index.html`, `vocab.js`, `vocab-locked.js`, `vocab-30d.js`, `vocab-30d-locked.js`)
- Ảnh chia sẻ mạng xã hội: `og.png` (1200×630), tạo bằng `work/make_og_topik.py`

## Ghi chú kỹ thuật

- Trang tĩnh, chạy trên GitHub Pages, không cần backend (`app.py` của mini-app không nằm trong thư mục này).
- Phát âm trên web tĩnh dùng giọng Hàn có sẵn trên máy người học (`speechSynthesis`, `ko-KR`, tốc độ 0.82 gần với giọng chậm của mini-app). Trang tự nhận biết không có `/api/tts` trên `*.github.io` nên không gửi yêu cầu lỗi; nút chọn 👩 Nữ / 👨 Nam vẫn hoạt động khi máy có giọng nam/nữ tiếng Hàn. Trình duyệt trong app Facebook thường chặn âm thanh — trang sẽ nhắc mở bằng Safari/Chrome.
- Trong mini-app Pickle (có backend Flask `/api/tts`), trang tự kiểm tra `/api/load` và tiếp tục ưu tiên giọng Papago qua `/api/tts`; chỉ khi `/api/tts` lỗi mới chuyển sang giọng trình duyệt.
- Các tệp trong `audio-30d/` là tệp tĩnh công khai trên GitHub Pages (không mã hóa như `vocab-30d-locked.js`); giao diện chỉ hiển thị thanh phát / link tải cho ngày đã mở khóa. Bộ MP3 này không nằm trong gói mini-app Pickle (gói sẽ quá nặng ~90 MB).
- `audio-quoctich/` và `nat-locked.js` là tệp tĩnh công khai, không nằm trong gói mini-app (MP3 ~40 MB); mini-app chỉ có `nat-locked.js` (192 KB) và ẩn phần MP3, chân trang Quốc tịch có link mở bản web `https://chloehayi19-cloud.github.io/topik-flashcards/#quoc-tich`.
- `audio-topik/` là tệp tĩnh công khai trên GitHub Pages (không mã hóa như `vocab-locked.js`); giao diện chỉ gắn `src` / link tải khi cấp tương ứng đã mở khóa (`unlockedSet`). Bộ MP3 này không nằm trong gói mini-app Pickle (~512 MB). Mỗi file 5,5–8,1 MB (< 100 MB giới hạn GitHub Pages); tổng repo sau khi thêm ~690 MB. File MP3 được đẩy lên theo từng đợt nhỏ (~50–70 MB/lần push) vì một lần push >100 MB bị proxy trả HTTP 413.

© K-Talk
