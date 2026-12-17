# /open-profile — Kiểm tra proxy & mở profile

> Đọc [../SKILL.md](../SKILL.md) trước. Chỉ làm 2 việc: **(1) kiểm tra proxy** (tự đổi IP gốc nếu die theo luật chung) rồi **(2) mở profile**. Không mở Facebook, không đăng nhập, không lướt, không đóng/sửa gì khác.

## 1. Input & resolve

- Danh sách cách `,`: tên profile / id profile / user-id Facebook trong notes. Trim, bỏ rỗng; không input → hỏi người dùng.
- Resolve từng token: `list_profiles({search: token, page:1, page_size:100})`; nếu chưa đủ lấy toàn bộ theo trang, ưu tiên: (1) `id === token`; (2) `name` (bỏ wrapper) trùng token không phân biệt hoa thường; (3) `notes` (bỏ wrapper untrusted) có field trùng token tách theo `|` (thường `[0]` user FB) hoặc chứa token độc lập; (4) `name`/`notes` chứa token — chỉ nhận nếu duy nhất 1 kết quả.
- Không tìm thấy → báo, bỏ qua. Mơ hồ → liệt kê tên + id, không mở. Trùng profile → dedupe, mở 1 lần. Không in notes/mật khẩu.

## 2. Kiểm tra proxy trước khi mở

Làm đúng mục “Kiểm tra proxy trước khi mở” trong `SKILL.md`:

1. Không proxy (`proxy_id` null/`network_mode: direct`/`proxy` null) → đủ điều kiện mở.
2. Có proxy → `check_proxies({ids:[proxy_id]})` tối đa **3 lần** (cách ~1–2s); có lần `ok > 0` → đủ điều kiện mở.
3. Cả 3 lần die → cần `keyproxy` trong `config/settings.json` (thiếu → báo `/setting`, không mở); tìm đơn CloudSale `completed` id lớn nhất khớp `proxies[].ip/port` (ưu tiên username) → `POST /api/client/proxy/orders/check-replace-ip` body `{orderId, proxyId}` → đọc `status`, `replaced`, `originIp`, `cooldownSeconds`, `nextCheckAvailableAt`, `message`; chờ 2–4s → `check_proxies` lại tối đa 2 lần (cách ~2–3s). Sống → mở; vẫn die/API lỗi/cooldown/không tìm thấy đơn → báo rõ (`replaced`, `message`, `nextCheckAvailableAt`), **không mở profile đó**.
4. Ghi kết quả kiểm tra/đổi IP vào báo cáo; không in `keyproxy`/password proxy.

## 3. Mở profile

- Với profile đã qua kiểm tra proxy:
  - Đang chạy sẵn (`status === "running"`) → không launch lại, ghi “đang mở sẵn”.
  - Chưa chạy → `launch_profile({id})`; có thể gọi đồng thời nhiều profile hợp lệ (`Promise.allSettled`), nếu không thì launch lần lượt. Ghi nhận `wsUrl`/CDP, `already` nếu có.
- Chỉ dừng ở việc mở profile: không `visit_url`, không mở Facebook/tab, không đổi tên/notes/proxy, không `stop_profile`. Profile fail proxy → báo lý do, không mở; profile hợp lệ khác vẫn mở.

## 4. Báo cáo

| Token | Profile (tên + id) | Proxy | Kiểm tra proxy | Kết quả mở |
|---|---|---|---|---|

Ghi rõ số lần check, sống/die, có gọi `check-replace-ip` không (`replaced`, `originIp`, `message`/cooldown), trạng thái mở (“đã mở”, “đang mở sẵn”, “không mở do proxy die/thiếu key…”). **Không in** API key, mật khẩu proxy, mật khẩu/2FA, notes.
