# /del-profile — Xoá profile + tắt autoRenew proxy CloudSale

> Đọc [../SKILL.md](../SKILL.md) trước. Xoá = đưa vào **thùng rác** (khôi phục bằng `list_trash` → `restore_profiles({ids})`), không xoá vĩnh viễn.

## 1. Input & resolve

- Danh sách cách `,`: mỗi phần là tên profile, id profile hoặc user/id Facebook trong notes. Trim, bỏ rỗng; không có input → hỏi người dùng.
- Resolve từng token: `list_profiles({search: token, page:1, page_size:100})`; nếu chưa đủ lấy toàn bộ theo trang rồi ưu tiên: (1) `id === token`; (2) `name` (bỏ tiền tố wrapper) trùng `token` không phân biệt hoa thường; (3) `notes` (bỏ wrapper untrusted) có field trùng `token` khi tách `|` (thường `[0]` user FB) hoặc chứa token độc lập; (4) `name`/`notes` chứa `token` — chỉ nhận nếu duy nhất 1 kết quả.
- Không khớp → báo, bỏ qua. Mơ hồ → liệt kê tên + id cho người dùng chọn, không xoá. Nhiều token cùng profile → dedupe theo `id`. Không in notes/mật khẩu.

## 2. Tắt autoRenew CloudSale (nếu có proxy CloudSale)

1. Profile đang chạy (`status === "running"`) → `stop_profile({id})`, chờ 1–2s; stop lỗi → ghi lỗi nhưng vẫn thử tiếp.
2. Lấy proxy: `proxy_id`, `proxy` (host/port/user) từ `list_profiles`/`get_profile`; nếu có `proxy_id` tra `list_proxies` để lấy `host`, `port`, `user`. Không proxy (`proxy_id` null/`network_mode: direct`/không host-port) → ghi “không dùng proxy — bỏ qua CloudSale”.
3. Đọc `keyproxy` trong `config/settings.json`; thiếu → ghi “chưa có keyproxy (`/setting keyproxy: <API_KEY>`), không thể tắt autoRenew”, vẫn xoá profile. Không in key.
4. `GET https://cloudsale.vn/api/client/proxy/orders?page=<p>&pageSize=100` (`X-Api-Key`, `Accept: application/json`; lặp trang tới `pagination.total`) → tìm `proxies[]` khớp `ip === host`, `Number(port) === Number(port)` (ưu tiên thêm `username === user`); nhiều đơn khớp → chọn `status === "completed"` có `id` lớn nhất (ghi chú “có nhiều đơn khớp”).
5. Không tìm thấy đơn → ghi “không tìm thấy đơn CloudSale tương ứng cho proxy `<host>:<port>` — không tắt autoRenew”.
6. Tìm thấy đơn (`orderId = item.id`, `orderCode = item.orderCode`):
   - `autoRenew === false` → ghi “autoRenew đã tắt sẵn”.
   - `autoRenew === true` → `POST https://cloudsale.vn/api/client/proxy/orders/auto-renew` (`X-Api-Key`, `Content-Type: application/json`) body `{ "orderId": <orderId số>, "autoRenew": false }`. Thành công (`success:true`, `data.item.autoRenew === false`) → ghi “đã tắt autoRenew: true → false”. Lỗi 401/4xx/5xx → đọc `message`, ghi cụ thể; lỗi mạng thử lại tối đa 1 lần. Không in key/password proxy.

## 3. Xoá profile

`delete_profile({id})` → kiểm tra lại `list_profiles`: không còn trong danh sách → thành công; lỗi → ghi rõ. Chỉ xoá đúng profile resolve được, không đụng profile khác/proxy store (trừ khi người dùng yêu cầu riêng).

## 4. Báo cáo

| Token | Profile (tên + id) | Proxy (host:port) | Đơn CloudSale (orderId/orderCode) | autoRenew trước → sau | Xoá profile | Ghi chú |
|---|---|---|---|---|---|---|

Nêu rõ đã đưa vào thùng rác (khôi phục được), token không tìm thấy/mơ hồ, thiếu `keyproxy`, không tìm thấy đơn, lỗi API. **Không in** API key, mật khẩu proxy, mật khẩu/2FA, notes.
