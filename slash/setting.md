# /setting — Cấu hình skill mate-auto (keyproxy)

> File quy trình của skill `mate-auto` — agent phải nạp [../SKILL.md](../SKILL.md) trước.

Lưu/đọc cấu hình của skill `mate-auto` trong file cố định **`config/settings.json` nằm trong thư mục skill** (cùng cấp `SKILL.md`; Windows: `%USERPROFILE%\.config\opencode\skills\mate-auto\config\settings.json`). File này đi kèm khi copy nguyên thư mục skill nên dùng được ngay trên máy mới; **không chia sẻ công khai vì chứa API key**.

## Input

- Dạng `keyproxy: <API_KEY>` (không phân biệt hoa thường `keyproxy`/`KeyProxy`; giá trị là API key CloudSale dùng cho `proxy: auto` trong `/create-profile-fb`).
- Có thể không có input (chỉ `/setting`) — không bắt buộc phải có input ngay từ đầu.
- Nếu có nhiều dòng/khoá, xử lý từng dòng; hiện hỗ trợ khoá `keyproxy` (các khoá khác giữ nguyên trong file nếu đã có).

## Xử lý

1. Đọc `config/settings.json` nếu tồn tại (JSON object; chưa có thì coi như `{}`).
2. **Nếu input có `keyproxy: <giá trị>`:**
   - Trim giá trị, bỏ khoảng trắng thừa; rỗng → báo lỗi cú pháp, không ghi đè key cũ.
   - Ghi `settings["keyproxy"] = <giá trị>`; lưu lại file UTF-8, giữ nguyên các khoá khác.
   - Thông báo ngắn gọn: **đã lưu `keyproxy`** + dạng che (chỉ 4 ký tự đầu và 4 ký tự cuối, ở giữa là `…`), **không in toàn bộ API key**.
3. **Nếu không có input:** chỉ xem trạng thái — báo `keyproxy` đã được đặt (dạng che) hay chưa; chưa có thì nhắc cú pháp `keyproxy: <API_KEY>`.
4. **Nếu input không nhận dạng được:** hướng dẫn cú pháp mẫu `keyproxy: <API_KEY>`.
5. Nhắc rằng nếu chưa có `keyproxy` thì `proxy: auto` trong `/create-profile-fb` sẽ không tự mua proxy được (slash sẽ báo lỗi và bỏ qua mục đó); các chức năng khác không bắt buộc phải có keyproxy.

## Liên hệ

- `/create-profile-fb` đọc `config/settings.json` → `keyproxy` khi input có `proxy: auto` để gọi API CloudSale mua proxy (mục “Proxy auto — mua proxy CloudSale” trong [create-profile-fb.md](create-profile-fb.md)).
