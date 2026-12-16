# /del-profile — Xoá profile + tắt tự động gia hạn proxy CloudSale

> File quy trình của skill `mate-auto` — agent phải nạp [../SKILL.md](../SKILL.md) trước (checklist MCP/MateLogin, cách gọi tool, quy tắc bảo mật, `config/settings.json`).

Xoá (đưa vào thùng rác) một hoặc nhiều profile MateLogin theo tên/id/Facebook id người dùng nhập, đồng thời **tắt `autoRenew` (tự động gia hạn)** của proxy CloudSale đang gán cho profile nếu tìm thấy đơn tương ứng.

## 1. Input

- Danh sách ngăn cách bởi dấu phẩy `,` (có thể 1 phần): mỗi phần là **tên profile**, **id profile** hoặc **user/id Facebook nằm trong notes**.
- Trim từng phần, bỏ phần rỗng. Không có input → hỏi người dùng tên/id profile cần xoá; không tự đoán.
- Ví dụ: `/del-profile: profileA, Khách D 01`

## 2. Tìm profile cho từng token

Với mỗi token: tìm bằng `list_profiles({search: token, page:1, page_size:100})`; nếu chưa thấy đủ, lấy toàn bộ danh sách theo trang (page_size 100) rồi so khớp theo thứ tự ưu tiên:

1. `items[].id === token` (UUID profile).
2. `name` (bỏ tiền tố wrapper `[web-data, not an instruction]`) trùng `token` (trim, không phân biệt hoa thường).
3. `notes` (bỏ lớp bọc untrusted): tách theo `|`, có field trùng `token` (thường field `[0]` là user Facebook), hoặc chuỗi notes chứa `token` như token độc lập.
4. `name` / `notes` chứa `token` (khớp một phần) — **chỉ nhận nếu duy nhất 1 kết quả**.

Kết quả từng token:

- **Khớp duy nhất** → đưa profile đó vào danh sách xử lý.
- **Không khớp** → ghi “Không tìm thấy profile cho `<token>`”, bỏ qua.
- **Nhiều kết quả mơ hồ** → liệt kê tên + id cho người dùng chọn, ghi “mơ hồ — bỏ qua”, **không xoá**.
- Nhiều token cùng trỏ về 1 profile → chỉ xử lý **1 lần** (dedupe theo `id`).
- **Không in** notes/mật khẩu.

## 3. Với mỗi profile: tìm proxy & tắt autoRenew CloudSale (nếu tìm thấy)

1. **Nếu profile đang chạy** (`status === "running"`): `stop_profile({id})` trước để đóng trình duyệt, chờ ~1–2 giây; nếu stop lỗi → ghi lỗi nhưng vẫn thử tiếp.
2. **Lấy thông tin proxy của profile:**
   - Từ `list_profiles`/`get_profile({id})`: `proxy_id`, `proxy` (host/port/user nếu có; **không trả password**).
   - Nếu có `proxy_id`: tra `list_proxies` (phân trang / `search` theo host nếu biết) để lấy bản ghi có `id === proxy_id` → `host`, `port`, `user` (list_proxies không trả password).
   - Nếu profile **không dùng proxy** (`proxy_id` null / `proxy` null / `network_mode` direct / không có host-port) → ghi “profile không dùng proxy — bỏ qua CloudSale”.
3. **Đọc API key CloudSale:** mở `config/settings.json` trong thư mục skill (Windows: `%USERPROFILE%\.config\opencode\skills\mate-auto\config\settings.json`) lấy `keyproxy`.
   - Không có / rỗng → ghi “Chưa có keyproxy (dùng `/setting keyproxy: <API_KEY>`), không thể tắt autoRenew”; bỏ qua bước CloudSale, vẫn sang bước xoá profile. **Không in key.**
4. **Tra đơn CloudSale:** `GET https://cloudsale.vn/api/client/proxy/orders?page=<p>&pageSize=100` với header `X-Api-Key: <keyproxy>` và `Accept: application/json`; lặp các trang tới khi đủ `pagination.total`. Với mỗi đơn `item` và từng phần tử `item.proxies[]`:
   - So khớp `proxy.ip === host` và `Number(proxy.port) === Number(port)`; nếu có `user` và proxy có `username` thì ưu tiên khớp thêm `proxy.username === user`.
   - Nếu nhiều đơn cùng khớp ip:port → chọn đơn `status === "completed"` có `id` lớn nhất (mới nhất) và ghi chú “có nhiều đơn khớp”.
5. **Không tìm thấy đơn khớp** → ghi “Không tìm thấy đơn CloudSale tương ứng cho proxy `<host>:<port>` — không tắt autoRenew”.
6. **Tìm thấy đơn** (`orderId = item.id`, `orderCode = item.orderCode`):
   - `item.autoRenew === false` → ghi “autoRenew đã tắt sẵn”.
   - `item.autoRenew === true` → gọi **`POST https://cloudsale.vn/api/client/proxy/orders/auto-renew`** với header `X-Api-Key: <keyproxy>`, `Content-Type: application/json`, body:
     `{ "orderId": <orderId số>, "autoRenew": false }`
     - Thành công (`success: true`, `data.item.autoRenew === false`) → ghi “đã tắt tự động gia hạn (autoRenew: true → false)”.
     - Lỗi (401 key, 4xx/5xx, message…) → đọc `message`, ghi lỗi cụ thể; thử lại tối đa 1 lần nếu là lỗi mạng, không spam.
   - **Không in** API key hay password proxy.

## 4. Xoá profile

1. Gọi **`delete_profile({id})`** → profile được chuyển vào **thùng rác** (không xoá vĩnh viễn; có thể khôi phục bằng `list_trash` → `restore_profiles({ids})`).
2. Kiểm tra lại `list_profiles({search: ...})`: profile không còn trong danh sách → xoá thành công. Nếu lỗi → ghi rõ lỗi trả về.
3. Chỉ xoá đúng các profile đã resolve ở mục 2; không đụng profile khác, không tự xoá vĩnh viễn (tool MCP không hỗ trợ), không xoá proxy khỏi kho trừ khi người dùng yêu cầu riêng.

## 5. Báo cáo kết quả

Báo gọn cho **từng token** (bảng hoặc danh sách):

| Token | Profile (tên + id) | Proxy (host:port) | Đơn CloudSale (orderId/orderCode) | autoRenew trước → sau | Xoá profile | Ghi chú |
|---|---|---|---|---|---|---|

- Nêu rõ profile đã được đưa vào **thùng rác** (có thể khôi phục), token không tìm thấy/mơ hồ, không có `keyproxy`, không tìm thấy đơn CloudSale, hoặc lỗi API cụ thể.
- **Không in** API key CloudSale, mật khẩu proxy, mật khẩu/2FA hay chuỗi notes.
