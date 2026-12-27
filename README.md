# GenZ-Connect V1.1

Nền tảng học ngoại ngữ cho cá nhân và gia đình. Phiên bản này bắt đầu chuẩn hóa nội dung tiếng Anh theo trình độ A1, đồng thời giữ cấu trúc mở rộng cho 9 ngôn ngữ còn lại.

## Chạy thử và triển khai
Mở `index.html` hoặc deploy lên Cloudflare Pages (framework None, build command để trống, output directory `/`).

## Nội dung tiếng Anh A1 – Chặng 1
- 5 bài học có mục tiêu và nội dung theo chủ đề: chào hỏi; gia đình; sinh hoạt hằng ngày; trường học; ôn tập.
- Mỗi bài có từ vựng kèm phiên âm, nghĩa và ví dụ; mẫu câu giao tiếp; điểm ngữ pháp; hội thoại mẫu; nhiệm vụ thực hành.
- Quiz 5 câu/bài, đạt 80/100 để mở bài tiếp theo.
- Phản hồi từng câu và giải thích đáp án sau khi nộp bài.
- Phát âm từ/cụm từ qua Speech Synthesis của trình duyệt.

## Chức năng nền tảng hiện có
- Chọn 10 ngôn ngữ và quản lý hồ sơ thành viên gia đình.
- Lộ trình tuần tự, checkpoint sau 5 bài, XP/xu và nhiệm vụ hằng ngày.
- Lưu tiến độ cục bộ trên trình duyệt.

## Giới hạn hiện tại
- Tiếng Anh mới có chặng nhập môn 5 bài; cần phát triển tiếp các chặng A1 và cấp độ cao hơn, đồng thời biên tập/kiểm định học thuật.
- 9 ngôn ngữ còn lại vẫn đang dùng nội dung mẫu.
- Chưa tích hợp Supabase Auth/Database/RLS, đồng bộ đa thiết bị, AI Tutor, nhận diện giọng nói, audio bản ngữ, CMS và kiểm thử E2E.
