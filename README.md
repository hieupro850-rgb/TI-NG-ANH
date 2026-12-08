# EnglishON v2 — 어휘·문법 확장판

## 사용 방법 / Cách sử dụng
- `index.html`을 Chrome 또는 Edge에서 엽니다. 별도 서버가 필요하지 않습니다.
- Bản HTML độc lập `EnglishON-v2.html` mở trực tiếp bằng Chrome/Edge. Mã nguồn có HTML, CSS, JS, và dữ liệu gốc TXT.
- 1,351 mục từ/cụm từ (tính theo cặp từ–nghĩa, có một số từ đa nghĩa), 55 chủ đề, 82 bài ngữ pháp. Mức A1–C2 là phân loại học tập tham khảo, không phải danh sách CEFR chính thức. 96 mục ban đầu có ví dụ Anh–Hàn; mục mới có nghĩa tiếng Hàn, phát âm tổng hợp, quiz và flashcard, chưa có ví dụ riêng cho từng mục.
- Mỗi bài ngữ pháp có cấu trúc, diễn giải tiếng Hàn, ví dụ song ngữ và một câu hỏi trắc nghiệm. 30 câu/30 phút cho đề tổng hợp. Bài đọc/nghe vẫn gồm 6 bài mẫu ban đầu.
- Tiến độ lưu bằng localStorage nếu trình duyệt cho phép. Website chưa có tài khoản/server.

## Mở rộng từ điển / 확장 사전
Trong `영어 사전`, bấm `공개 사전 다운로드 시도` để thử tải trực tiếp. Nếu không được, tải `dict/words.json` từ https://github.com/jhseo1211/open-english-korean-dict rồi chọn `JSON 파일 선택`. Có thể nhập JSON dạng `{ "word": { "meaning_ko": "뜻", "cefr": "A1", "ipa": "...", "pos": "noun" } }`. Các mục không hợp lệ hoặc trùng từ tiếng Anh đã có sẽ bị bỏ qua. Dữ liệu nhập chỉ tồn tại trong tab hiện tại; tiến độ được lưu riêng nếu trình duyệt cho phép. Có thể nhập lại cùng tệp khi mở tab mới. Chức năng nhập đã kiểm tra với JSON mẫu, chưa kiểm chứng tải trực tiếp kho gốc vì môi trường kiểm thử chặn mạng.

Nguồn mở tùy chọn: Open English-Korean Dictionary (LexiSnap project team, jhseo1211), https://github.com/jhseo1211/open-english-korean-dict, CC BY-SA 4.0 https://creativecommons.org/licenses/by-sa/4.0/. Xem CREDITS.md của dự án nguồn để biết ghi công upstream. Dữ liệu nguồn không được đóng gói trong bản v2. Dự án nguồn công bố 48,037 từ; chỉ 17.8% cấp độ được xác định theo dữ liệu thực nghiệm, vì vậy cần kiểm định nếu dùng thương mại. Không bảo đảm bản nhập sẽ có đúng 48,037 mục sau khi loại trùng/lỗi.
