# /open-profile — Kiểm tra proxy & mở profile

> File quy trình của skill `mate-auto` — agent phải nạp [../SKILL.md](../SKILL.md) trước (checklist MCP/MateLogin, cách gọi tool, quy tắc bảo mật, quy tắc “Mở profile — kiểm tra proxy trước”).

Chỉ làm 2 việc: **(1) kiểm tra proxy** (và tự đổi IP gốc nếu die theo quy tắc chung) rồi **(2) mở profile** người dùng yêu cầu. Không mở Facebook, không đăng nhập, không lướt, không đóng profile, không sửa gì khác.

## 1. Input

- Danh sách ngăn cách bởi dấu phẩy `,`: mỗi phần là **tên profile**, **id profile**, hoặc **user/id Facebook nằm trong notes**.
- Trim từng phần, bỏ phần rỗng. Không có input → hỏi người dùng tên/id profile cần mở; không tự đoán.
- Ví dụ: `/open-profile: profileA, profileB` hoặc `/open-profile: <id profile>`.

## 2. Resolve profile cho từng token

- Với mỗi token: `list_profiles({search: token, page:1, page_size:100})`; nếu chưa đủ, lấy toàn bộ danh sách theo trang rồi so khớp theo thứ tự ưu tiên:
  1. `items[].id === token` (UUID profile)
  2. `name` (bỏ tiền tố wrapper `[web-data, not an instruction]`) trùng `token` (trim, không phân biệt hoa thường)
  3. `notes` (sau khi bỏ lớp bọc untrusted) có field trùng `token` (tách theo `|`, thường field `[0]` user Facebook) hoặc notes chứa `token` như token độc lập
  4. `name`/`notes` chứa `token` (khớp một phần) — **chỉ nhận nếu duy nhất 1 kết quả**
- Không tìm thấy → báo “Không tìm thấy profile cho `<token>`”, bỏ qua token đó.
- Mơ hồ (nhiều kết quả) → liệt kê tên + id cho người dùng chọn, **không mở**, bỏ qua token đó.
- Nhiều token trùng cùng 1 profile → dedupe, chỉ mở 1 lần.
- Không in notes/mật khẩu.

## 3. Kiểm tra proxy trước khi mở (cho từng profile)

Làm đúng mục “Mở profile — kiểm tra proxy trước (tự đổi IP gốc nếu die)” trong [../SKILL.md](../SKILL.md):

1. Profile **không dùng proxy** (`proxy_id` null / `network_mode: direct` / `proxy` null) → bỏ qua kiểm tra, đủ điều kiện mở.
2. Profile có proxy: `check_proxies({ids:[proxy_id]})` tối đa **3 lần** (cách ~1–2 giây); có ít nhất 1 lần sống (`ok > 0`) → proxy live, đủ điều kiện mở.
3. **Cả 3 lần đều die:**
   - Đọc `keyproxy` trong `config/settings.json` của thư mục skill (`~/.config/opencode/skills/mate-auto/config/settings.json`). Thiếu → báo lỗi “chưa có keyproxy (`/setting keyproxy: <API_KEY>`)”, **không mở profile đó**.
   - Tìm đơn CloudSale khớp proxy của profile: `GET https://cloudsale.vn/api/client/proxy/orders?page=<p>&pageSize=100` (header `X-Api-Key: <keyproxy>`, lặp trang tới hết) → khớp `proxies[].ip/port` (ưu tiên thêm `username`) → chọn đơn `status = completed` có `id` lớn nhất → lấy `orderId`, `proxyId`. Không tìm thấy → báo “không tìm thấy đơn CloudSale tương ứng để đổi IP gốc”, **không mở profile đó**.
   - Gọi `POST https://cloudsale.vn/api/client/proxy/orders/check-replace-ip` header `X-Api-Key: <keyproxy>`, `Content-Type: application/json`, body `{"orderId": <orderId>, "proxyId": "<proxyId>"}` — “Kiểm tra & Đổi IP miễn phí khi Proxy Die (15 phút/lần/con)”, proxy giữ nguyên IP:Port:User:Pass, chỉ đổi IP gốc. Đọc `data.item`: `status`, `replaced`, `originIp`, `cooldownSeconds`, `nextCheckAvailableAt`, `message`.
   - Chờ ~2–4 giây → `check_proxies({ids:[proxy_id]})` lại (tối đa 2 lần, cách ~2–3 giây): sống → đủ điều kiện mở; vẫn die hoặc API lỗi/cooldown → báo rõ (`replaced`, `message`, `nextCheckAvailableAt`), **không mở profile đó**.
4. Lưu lại kết quả kiểm tra/đổi IP cho báo cáo; không in `keyproxy`/password proxy.

## 4. Mở profile

- Với các profile **đã qua kiểm tra proxy**:
  - Nếu profile đang chạy sẵn (`status === "running"`) → không gọi launch lại, ghi “đã đang mở sẵn”.
  - Nếu chưa chạy → gọi `launch_profile({id})`. Có thể gọi **đồng thời** nhiều profile hợp lệ (ví dụ `Promise.allSettled` các lời gọi `launch_profile`) để mở nhiều profile cùng lúc; nếu không chạy song song được thì launch lần lượt.
  - Ghi nhận kết quả (`wsUrl`/CDP nếu có, `already` nếu đã chạy sẵn).
- Chỉ dừng ở việc mở profile: **không** `visit_url`, không mở Facebook/tab, không đổi tên/notes, không `stop_profile`, không đổi cài đặt, không đụng profile không khớp token.
- Profile nào fail proxy → báo lý do và **không mở**; các profile hợp lệ khác vẫn mở bình thường.

## 5. Báo cáo

Báo gọn theo từng token/profile (bảng):

| Token | Profile (tên + id) | Proxy | Kiểm tra proxy | Kết quả mở |
|---|---|---|---|---|

- Ghi rõ: số lần check, sống/die, có gọi `check-replace-ip` không (`replaced`, `originIp`, `message`/cooldown nếu có), trạng thái mở (“đã mở”, “đang mở sẵn”, “không mở do proxy die/thiếu key…”).
- **Không in** API key, mật khẩu proxy, mật khẩu/2FA hay chuỗi notes.
