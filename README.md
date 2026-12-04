# FuturePath AI v3
## Triển khai
1. Tạo repository GitHub, tải nội dung thư mục này lên. Import vào Vercel (Other). GitHub Pages chỉ chạy phần tĩnh, không chạy API.
2. Tạo Supabase project, chạy schema.sql một lần trong SQL Editor. Bật Email Auth, cấu hình Site URL và Redirect URLs bằng URL Vercel. Trong email template Confirm signup dùng {{ .Token }} để nhận OTP; nếu dùng link mặc định thì xác nhận bằng link. Cấu hình SMTP nếu cần.
3. Điền config.json: url = project URL, anonKey = public anon key, vapidKey = public VAPID key. Không đưa service role hoặc API key vào file này.
4. Trên Mac chạy npm install rồi npx web-push generate-vapid-keys. Đặt biến môi trường Vercel: SUPABASE_URL, SUPABASE_SERVICE_ROLE_KEY, OPENAI_API_KEY, OPENAI_MODEL, VAPID_PUBLIC_KEY, VAPID_PRIVATE_KEY, VAPID_SUBJECT (mailto: email quản trị), CRON_SECRET (chuỗi bí mật dài ngẫu nhiên). Redeploy.
5. Cấu hình scheduler gọi GET /api/remind với Authorization: Bearer <CRON_SECRET> mỗi 5 phút. Dùng dịch vụ scheduler hỗ trợ header hoặc Vercel Cron gói hỗ trợ tần suất này. Không đặt secret trong repository. Nếu không có scheduler, dùng lịch .ics. Thông báo không đảm bảo đúng phút; iPhone cần iOS 16.4+ và cài PWA màn hình chính.
6. Safari iPhone > Chia sẻ > Thêm vào màn hình chính. Mac Safari > File > Add to Dock nếu hỗ trợ. Đăng nhập cùng tài khoản. Đồng bộ tự động sau thay đổi và kiểm tra cloud mỗi 15 giây khi mở app. Nếu hai thiết bị sửa cùng lúc, hệ thống báo xung đột; chọn bản sao trong Cài đặt. Khi đổi giờ nhắc, bấm bật thông báo nền lại.
## Kiểm thử và giới hạn thực tế
Chạy lại schema.sql để nâng cấp v2. AI có thể đề xuất kế hoạch ngày mai dưới dạng nhiệm vụ có thời lượng, chỉ áp dụng sau xác nhận. Có 30 câu hỏi nền tảng. Đồng bộ dùng revision để tránh ghi đè âm thầm; chưa tự hợp nhất xung đột. Cần kiểm thử đăng ký, OTP, khôi phục mật khẩu, đồng bộ hai thiết bị, AI và push trên tài khoản thật. Giữ quota AI 20 lượt/ngày để hạn chế chi phí; không đưa khóa bí mật lên GitHub. Thông báo phụ thuộc scheduler và quyền hệ điều hành. Không gửi thông tin nhạy cảm cho AI.

## v4: ChatGPT Plus không cần API
Mở tab AI, chọn ngày và dữ liệu muốn chia sẻ, tạo yêu cầu, sao chép vào ChatGPT đang đăng nhập, rồi dán JSON trả về. Kiểm tra và xác nhận trước khi thay thế kế hoạch. Không gửi cookie, mật khẩu hay khóa API; không tự đọc bộ nhớ ChatGPT. Đây là cầu nối thủ công, không phải OAuth. Các tính năng cloud/API/Web Push của v3 vẫn cần cấu hình riêng. Chưa kiểm thử thiết bị thật.

## v5 — giao diện
Thay toàn bộ file bằng bản v5, giữ config.json đã cấu hình và biến môi trường Vercel. Giao diện mới không thay đổi schema hoặc khóa lưu trữ. Sao lưu trước khi cập nhật.

## v6 — Không gian cá nhân
Mục Không gian cho phép đặt tên, chọn định hướng, tạo mục tiêu với các bước tùy chỉnh, hạn chót, sự kiện và ngày nghỉ. Bấm tạo kế hoạch để thay thế lịch hôm nay bằng nhiệm vụ từ các mục tiêu chưa hoàn thành. Các bước mục tiêu được đánh dấu riêng. Thuật toán là quy tắc cục bộ, không phải AI. Lộ trình Java cũ vẫn tồn tại. Mỗi người nên dùng tài khoản riêng trên thiết bị/trình duyệt riêng; chưa có nhóm gia đình hoặc cách ly hồ sơ local hoàn chỉnh. Không dùng chung trình duyệt cho dữ liệu riêng tư. Sao lưu trước khi cập nhật. Các dịch vụ cloud cần cấu hình như trước.

## v7
Run the entire updated schema.sql in Supabase SQL Editor before using Gia đình. Each member registers independently and shares their account UUID with the owner, who adds them explicitly. Shared tasks are editable by members; personal profiles remain separate. Local guest data is not automatically imported into an account: export a backup before signing in, then import it only into your own account if desired. Calendar shows existing tasks, exams and personal events. Planner uses deadline ordering and daily budget, and completing a generated task marks its milestone. Cloud, AI, OTP, push and family policies require live integration tests before public release. Do not store sensitive data on shared devices; browser storage is not encrypted. Existing AI quota remains 20/day. No direct ChatGPT account integration.

## v8 – Public preview
Onboarding, dashboard cá nhân, trợ lý kế hoạch cục bộ, cầu nối ChatGPT thu gọn, chia sẻ URL. Cập nhật toàn bộ file, giữ config riêng. Không dùng dữ liệu thật của nhiều người trên trình duyệt chung. Chưa kiểm thử cloud, thiết bị thật hoặc kiểm toán bảo mật. Chỉ chia sẻ thử nghiệm; không quảng cáo là sản phẩm production. AI trực tuyến cần API; ChatGPT Plus không được liên kết trực tiếp. Không gian gia đình cần Supabase. 

## v9 — Tài khoản
Màn hình đăng nhập/đăng ký riêng, xác thực mã signup hoặc link email, đặt lại mật khẩu qua link, đổi mật khẩu, đăng xuất và dùng thử. Cấu hình Supabase theo bước 2–3 ở đầu README; không có cấu hình thì nút xác thực bị vô hiệu hóa có giải thích. Dùng URL Vercel thật trong Site URL và Redirect URLs. Không dùng service role trong config.json. Kiểm thử email thật, hai tài khoản, reset và đồng bộ trước khi chia sẻ. Dữ liệu khách không tự chuyển vào tài khoản; xuất bản sao trước khi đăng nhập. Chưa kiểm thử tích hợp trực tuyến.

## 10.0 – Professional preview
Thêm tìm kiếm/lọc/sửa nhiệm vụ, ghi chú, ưu tiên, chuyển ngày; cải thiện focus, dialog, trạng thái, lối tắt AI và trang thông tin quyền riêng tư/điều khoản mẫu. Không còn mặc định GPA/HSK/TOEIC cá nhân cho hồ sơ mới. Giữ dữ liệu cũ. Cần hoàn thiện OAuth Google/Apple, xóa tài khoản, kiểm thử RLS, đồng bộ xung đột, lịch tuần, quản trị và kiểm thử thiết bị thật trước phát hành. Trang pháp lý chỉ là mẫu cần người triển khai rà soát.

## v11 – bổ sung chức năng
- Google/Apple OAuth: bật từng provider trong Supabase Auth, thiết lập client ID/secret và callback theo hướng dẫn của provider. Apple có thể yêu cầu tài khoản nhà phát triển. Không đưa secret lên GitHub.
- API xóa tài khoản dùng service role phía server và xác thực token; xóa nhóm do tài khoản sở hữu theo cascade. Không khôi phục được. Kiểm thử trên tài khoản thử nghiệm trước.
- ADMIN_USER_IDS: danh sách UUID quản trị phân cách dấu phẩy, chỉ đặt trên Vercel. Mục Cài đặt có thống kê tổng hợp, không phải trang quản trị đầy đủ.
- Lịch tuần, nhiệm vụ định kỳ (tạo cho ngày hiện tại khi mở ứng dụng), đồng hồ tập trung (không đảm bảo báo khi đóng app), gửi lại OTP và hiện mật khẩu.
- Chưa kiểm thử OAuth, xóa tài khoản, RLS, API thật, trình duyệt hay thiết bị thật. Chưa tự hợp nhất xung đột hoặc hoàn thiện AI lộ trình dài hạn. Không phát hành công khai trước khi kiểm thử và rà soát bảo mật. Điều khoản/quyền riêng tư vẫn cần thông tin người vận hành.

## v12 — visual refinement and checks
New premium.css unifies spacing, typography, responsive layouts, focus states and reduced motion. Account-specific local reminder marker. Run `node --test tests/planner.test.cjs` and `node --check` on JS files. Browser test attempted but local navigation was blocked by environment policy. Cloud auth, sync, push, AI and device tests remain unverified. Preserve config.json when upgrading. No cloud credentials are bundled.

## v13 Studio
Neutral warm surfaces and sage accent; existing functionality retained. Browser and cloud tests not performed for this release.

## v14 — Pastel workspace
Phối màu xanh dương, lavender, mint, đào và hồng; hỗ trợ dark mode. Chỉ thay đổi giao diện, không thay đổi dữ liệu hoặc xác thực.

## v15 — Desktop & Mobile
Bố cục desktop hai cột, sửa tương phản chữ hero, nút cài PWA và chia sẻ URL không chứa tham số, biểu tượng 192px. Cấu hình Supabase và OAuth theo hướng dẫn trước. Không chia sẻ khóa service role hoặc API. Kiểm thử tài khoản thật và quyền truy cập trước khi mời người khác. Trên iPhone dùng Safari > Chia sẻ > Thêm vào màn hình chính. Chạy `npm test` để kiểm thử thuật toán. Không phải bản đã kiểm toán bảo mật.

## v16 — thiết lập triển khai
- Trong Vercel, Settings → Environment Variables, điền các biến trong `.env.example`. Không đưa service role, OpenAI key, VAPID private key hoặc CRON_SECRET lên GitHub. API `/api/config` chỉ trả cấu hình công khai.
- Supabase: chạy schema.sql; Authentication → URL Configuration: Site URL và Redirect URLs là URL HTTPS thực tế. Bật Email; cấu hình SMTP và mẫu Confirm signup có {{ .Token }} nếu muốn OTP. Google/Apple cần thông tin OAuth của chính người vận hành.
- VAPID: tạo cặp khóa bằng `npx web-push generate-vapid-keys`; cấu hình lịch gọi GET /api/remind với Authorization Bearer CRON_SECRET. Tần suất phụ thuộc gói hosting.
- Chạy `npm test`. Kiểm thử hai tài khoản riêng, đăng xuất, offline, xung đột, xóa tài khoản, cài PWA trên thiết bị thật trước khi phát hành.
- Đồng bộ v16 hợp nhất thay đổi ở trường độc lập khi có bản gốc chung; mảng hoặc trường bị sửa đồng thời cần chọn bản sao thủ công. Không tự ghi đè khi chưa có bản gốc chung.
- Cần bổ sung thông tin người vận hành và liên hệ quyền riêng tư trước khi công khai.
