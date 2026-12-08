# Kết nối C500 trên Vercel với Supabase

C500 đã được cập nhật để API `/api/state` dùng Supabase làm kho dữ liệu chung khi các biến môi trường đã được cấu hình. Nếu chưa cấu hình, ứng dụng vẫn chạy với dữ liệu cục bộ trên trình duyệt để không làm hỏng bản cài đặt hiện tại.

Project Supabase đang dùng: `hszfcwitkbeanvlqposp`

Project URL: `https://hszfcwitkbeanvlqposp.supabase.co`

## 1. Tạo bảng trong Supabase

1. Mở Supabase Dashboard và chọn project C500.
2. Vào **SQL Editor → New query**.
3. Mở file `supabase/schema.sql` trong project, sao chép toàn bộ nội dung và bấm **Run**.
4. Vào **Table Editor** kiểm tra ba bảng:
   - `app_state`: bản dữ liệu hiện hành của C500;
   - `app_state_backups`: tối đa khoảng 30 bản sao gần nhất;
   - `audit_logs`: lịch sử các lần lưu.

Các bảng đã bật Row Level Security và không cấp quyền trực tiếp cho `anon`/`authenticated`. Chỉ API phía máy chủ mới được truy cập bằng Secret key.

## 2. Lấy khóa kết nối

Trong Supabase, mở **Project Settings → API Keys** và sao chép:

- **Project URL** → dùng cho `SUPABASE_URL`;
- **Secret key** (`sb_secret_...`) → dùng cho `SUPABASE_SECRET_KEY`.

Nếu project chỉ hiển thị khóa cũ, có thể dùng **service_role key** với tên biến `SUPABASE_SERVICE_ROLE_KEY`.

Không dùng publishable/anon key cho API ghi toàn bộ dữ liệu này. Không đặt Secret key trong mã HTML, JavaScript phía trình duyệt, GitHub hoặc biến có tiền tố `NEXT_PUBLIC_`.

## 3. Khai báo biến trong Vercel

1. Mở project C500 trên Vercel.
2. Vào **Settings → Environment Variables**.
3. Tạo các biến sau:

| Name | Value | Environment |
|---|---|---|
| `SUPABASE_URL` | `https://hszfcwitkbeanvlqposp.supabase.co` | Production, Preview, Development |
| `SUPABASE_SECRET_KEY` | Secret key của Supabase | Production, Preview, Development |

Nếu dùng khóa cũ, thay dòng thứ hai bằng `SUPABASE_SERVICE_ROLE_KEY`.

Không đặt dấu ngoặc kép trong ô **Value**. Không đưa giá trị thật vào `.env.example`.

## 4. Deploy lại trên Vercel

Nếu repository đã kết nối với Vercel, chỉ cần đẩy phiên bản mới lên nhánh đang deploy. Nếu import mới:

1. Chọn **Add New → Project**.
2. Import repository C500.
3. Giữ **Framework Preset: Other**.
4. Giữ cấu hình build mặc định của project.
5. Bấm **Deploy**.

Sau khi thêm hoặc thay đổi Environment Variables, mở **Deployments**, chọn deployment mới nhất và bấm **Redeploy** để biến môi trường được áp dụng.

## 5. Kiểm tra kết nối

1. Mở website Vercel và đăng nhập bằng tài khoản quản trị.
2. Thêm hoặc sửa một bản ghi trong **Quản lý danh mục** hoặc **Điểm danh tiết dạy**.
3. Mở Supabase → **Table Editor → app_state**, kiểm tra có một dòng với `id = main`.
4. Mở website bằng trình duyệt hoặc thiết bị khác, tải lại trang và kiểm tra dữ liệu giống nhau.
5. Khi lưu thành công, API trả về `storage: "supabase"`. Nếu trả về `storage: "local"`, hãy kiểm tra lại tên biến, giá trị khóa và thao tác Redeploy.

## 6. Lưu ý về dữ liệu cũ và bảo mật

Dữ liệu đang ở D1 của bản Sites hoặc dữ liệu cục bộ cũ không tự động chuyển sang Supabase. Hãy xuất dữ liệu từ bản cũ trước khi đưa lên bản Vercel mới nếu cần giữ nguyên dữ liệu.

Màn hình đăng nhập hiện tại vẫn là cơ chế phía trình duyệt để tương thích với bản C500 gốc. Vì vậy không nên đưa dữ liệu nhạy cảm lên Internet công khai chỉ dựa vào cơ chế này. Khi sử dụng chính thức, nên chuyển người dùng sang Supabase Auth và phân quyền theo tài khoản; tuyệt đối không trả Secret key về trình duyệt.
