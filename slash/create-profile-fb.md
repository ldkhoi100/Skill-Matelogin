# /create-profile-fb

> Đọc [../SKILL.md](../SKILL.md) trước. Tuân thủ nguyên tắc chung: không in mật khẩu/2FA/secret/cookie/notes, bỏ wrapper untrusted, MateLogin phải đang mở, chờ bằng `wait_for` timeout hoặc shell `Start-Sleep`.

Tạo profile MateLogin cho Facebook: kiểm tra proxy → tạo profile **màn hình 1920x1080** → lưu notes → đăng nhập (user/pass/2FA) → lấy tên thật → đổi tên profile → chuẩn hoá ngôn ngữ Facebook. Hỗ trợ nhiều mục đánh số, xử lý tuần tự từng mục.

## 1. Parse input

Mỗi mục là `1.`/`2.`… + dòng `fb:` + dòng `proxy:` (không đánh số thì mỗi cặp `fb:`+`proxy:` là một mục). Input sau dấu `:` của lệnh là phần cần parse.

- **`fb:`** gồm 6 field cách nhau bởi `|`: `user|pass|2FA|email|pass_email|recovery_mail` (3 field cuối tuỳ chọn). **Bóc nhãn/ghi chú thừa** (giá tiền `15k`, tên gói, `user:`, `pass:`…):
  - `[0]` **user** (bắt buộc): username thật — dãy số/UID, số điện thoại hoặc email. Nhiều token không rõ → lỗi mục đó, bỏ qua.
  - `[1]` **pass** (bắt buộc): trim đầu/cuối, giữ ký tự bên trong, bỏ nhãn thừa.
  - `[2]` **2FA secret** (nếu có): chỉ giữ base32 `A–Z0–7` (có thể có `=`), **bỏ toàn bộ khoảng trắng/tab/xuống dòng** thành chuỗi liền (vd `JBSW Y3DP` → `JBSWY3DP`). Thiếu/rỗng → bỏ qua bước 2FA.
  - `[3]` email, `[4]` pass_email, `[5]` recovery_mail: tuỳ chọn; email lấy token có `@`, pass trim giữ nguyên.
  - **notes** = các giá trị đã bóc nhãn nối bằng `|` đúng thứ tự trên (field thiếu để trống/không thêm; secret liền).
- **`proxy:`**
  - `no proxy` / `none` / `không proxy` / `direct` / `direct connection` → bỏ qua Bước A, `create_profile` không truyền proxy, báo “không proxy (direct)”.
  - `http` / `https` / `socks5` (nhận `sock5`/`socks` → `socks5`) + `ip:port:user:pass` (có thể thiếu `:user:pass` → không auth; nhận cả `kind://user:pass@ip:port`) → tool cần `{kind, host, port (số nguyên), user?, pass?}`.
  - **`auto`** → mua 1 proxy CloudSale theo mục dưới (cần `keyproxy`).
- Mục thiếu `user`/`pass` hoặc proxy không parse được → ghi lỗi, bỏ qua mục đó, xử lý các mục còn lại.

## Proxy auto — mua proxy CloudSale

Chỉ mua thật khi người dùng yêu cầu `proxy: auto`; chưa cho phép thì chỉ kiểm tra read-only.

1. Đọc `keyproxy` trong `config/settings.json` (không in key). Thiếu → báo cần `/setting keyproxy: <API_KEY>`, bỏ qua mục, không tạo profile.
2. `GET https://cloudsale.vn/api/client/proxy/categories?page=1&pageSize=100` (`Accept: application/json`) → tìm danh mục “IPv4 Giá Rẻ” / slug `ipv4-gia-re` (tra từ API, không hardcode id).
3. `GET https://cloudsale.vn/api/client/proxy/plans?categoryId=<id>&page=1&pageSize=50` (`X-Api-Key`) → lọc gói đúng danh mục, `isActive=true`, `availableCount>0`, `billingCycles` có `1`, `proxyMode` phù hợp. **Ưu tiên “Viettel Dân Cư”** (tên chứa `Viettel`/code `viettel-dan-cu`); chỉ khi không khả dụng mới chọn ngẫu nhiên gói hợp lệ khác cùng danh mục và ghi rõ fallback.
4. (Tuỳ chọn) `POST /api/client/proxy/orders/quote` body `{planId, quantity:1, days:1, protocol:"HTTP", autoRenew:true}` để xem `total` (không trừ tiền).
5. **Tạo đơn:** `POST https://cloudsale.vn/api/client/proxy/orders` (`X-Api-Key`, `Content-Type: application/json`) body `{ "planId": <id>, "quantity": 1, "days": 1, "protocol": "HTTP", "autoRenew": true }` (1 ngày, HTTP, autoRenew true).
   - Thành công trả `data.item` (orderCode/orderCodes/total/status; có thể `status=processing` chưa có `proxies`). Nếu chưa có proxy → chờ 3–5s, gọi `GET /api/client/proxy/orders?page=1&pageSize=100` tìm đúng `orderCode` (hoặc `data.item` mới) tới khi `status=completed` và có `proxies[0]`. Lấy `proxies[0]`: `ip`, `port`, `username`, `password`, `proxyId`, `expiresAt`; `orderId = item.id`. Không in `password`.
   - Lỗi 400/401/mạng → đọc `message`, báo nguyên nhân, **không tạo profile**, bỏ qua mục.
6. **Kiểm tra sống/chết & tạo profile:** `add_proxies({proxies:[{kind:"http", host:ip, port, user:username, pass:password}]})` → `check_proxies` tối đa 3 lần. Nếu cả 3 lần chết → `POST /api/client/proxy/orders/check-replace-ip` với `{orderId, proxyId}` của đơn vừa mua, chờ ~2–4s, check lại tối đa 2 lần; vẫn chết → báo “Proxy auto mua về bị chết sau khi đổi IP gốc — không tạo profile”, không tự mua đơn mới. Sống → sang Bước B.
7. Báo cáo: nguồn “CloudSale auto”, gói (planId + tên), `orderCode`, `proxyId`, `total`, `expiresAt`, sống/chết; che password proxy.

## 2. Các bước cho từng mục

Trước khi bắt đầu, thông báo số mục hợp lệ. Chạy tuần tự từng mục (2FA/xác minh cần thao tác lần lượt).

### Bước A — Kiểm tra proxy trước khi tạo profile

*(Bỏ qua nếu `no proxy`.)* `add_proxies({proxies:[{kind, host, port, user?, pass?}]})` → lấy `proxy_id` (proxy trùng trả `created:false`). `check_proxies({ids:[proxy_id]})` tối đa **3 lần** (cách ~1–2s); 1 lần sống → Bước B.

Cả 3 lần die → làm theo mục “Kiểm tra proxy trước khi mở” trong `SKILL.md` (cần `keyproxy`, tìm đơn `completed` id lớn nhất khớp `ip:port`/username, `check-replace-ip`, chờ 2–4s check lại tối đa 2 lần). Không có key/không tìm thấy đơn/API lỗi/cooldown/vẫn die → báo rõ (không in pass), **không gọi `create_profile`**, chuyển mục kế tiếp. Proxy kết nối giữ nguyên, chỉ IP gốc đổi.

### Bước B — Tạo profile + ghi notes

1. `create_profile({name: user, proxy: {kind, host, port, user?, pass?}, fingerprint: {screen: "1920x1080"}})` — tên ban đầu đúng bằng `user`. **Bắt buộc màn hình 1920x1080** ngay lúc tạo (giá trị hợp lệ từ `persona_options({field:"screen", os?})`; fingerprint chỉ chọn được lúc tạo, không sửa sau; nếu truyền thêm gpu/ram/cores vẫn giữ `screen`). Lưu `id`; xác nhận `get_profile({id})` có `persona.ua_meta.screen_width=1920`, `screen_height=1080`.
2. `update_profile({id, notes: <chuỗi đã chuẩn hoá>})`.
3. `get_profile({id})`: bỏ wrapper untrusted, so notes khớp chuỗi chuẩn hoá (chỉ báo khớp/không, không in notes). Nếu đã bỏ khoảng trắng/nhãn thừa → chỉ báo ngắn gọn.

### Bước C — Mở profile & đăng nhập Facebook

1. `launch_profile({id})` → `visit_url({id, url:"https://www.facebook.com/"})`.
1b. **Kiểm tra form đăng nhập chuẩn** (~2–4s): cần đủ textbox `Email hoặc số di động`/`Email or mobile number`/`Email or phone number`, textbox `Mật khẩu`/`Password`, button `Đăng nhập`/`Log in`.
   - Giao diện lỗi/chưa hiện form (trang trắng, thiếu ô, layout vỡ, loading mãi, form không bấm được) → **chờ 5 giây → reload** (`navigate({id, action:"reload"})`/F5) → chờ 2–4s → kiểm tra lại, **tối đa 3 lần reload**.
   - Sau 3 lần vẫn lỗi → ghi lỗi “giao diện trang đăng nhập Facebook lỗi, không hiện form chuẩn sau 3 lần reload”, **dừng mục này** (không điền bừa/thử mật khẩu), giữ profile mở, chuyển mục kế tiếp.
   - Form chuẩn đủ → bước 2.
2. `snapshot`/`find` lấy ref textbox email & mật khẩu + button đăng nhập → `act` type `user`, type `pass`, click nút.
3. **Hộp thoại Chrome & popup (áp dụng mọi bước):**
   - `Save password?`/`Lưu mật khẩu?`/`Enregistrer le mot de passe ?` → **tự bấm Save/Lưu/Enregistrer** (không Never/No thanks; áp dụng cả Update password/Save address).
   - Chrome xin quyền thông báo của `facebook.com` (“wants to show notifications”/“Cho phép facebook.com gửi thông báo?”) → **tự bấm Allow/Cho phép/Đồng ý**.
   - Popup giữa màn hình (“Nhớ mật khẩu”, thông báo tính năng, banner…) → **tắt** bằng OK/Lúc khác/Đóng/X/Quay lại Facebook.
   - **Màn hình xám/modal overlay** (vd “Meta đã thực hiện các bước để bảo vệ tài khoản của bạn”) → đóng bằng X/Đóng/Close/Quay lại Facebook; nút bị che thì thử `Escape`/`find`/`click_element` hoặc `visit_url` lại URL đích (`facebook.com/me`…) để thoát modal.
   - Không bấm Đăng xuất/Xoá tài khoản/Hủy; **trừ hộp thoại xác minh bảo mật/CAPTCHA** (bàn giao theo Bước D).
4. Chờ ~5s → `tabs({id, action:"list"})`:
   - Vẫn `/login` kèm lỗi (sai mật khẩu/khoá) → ghi lỗi, dừng mục (không thử lại nhiều lần).
   - Trang xác minh → Bước D. Vào trang chủ → Bước F.

### Bước D — Xác minh con người (nếu có)

- **Passkey** — `/auth_platform/passkey/...`, câu “Dùng tính năng quét khuôn mặt, dấu vân tay hoặc khóa màn hình…” / “Use your face, fingerprint or screen lock…”:
  1. **Tự hủy passkey:** bấm Hủy/Cancel/Đóng/X nếu có hoặc `press_key({key:"Escape"})`; nút “Thử cách khác” đang khóa thì chờ 1–3s rồi kiểm tra lại.
  2. Bấm **“Thử cách khác”/“Try another way”**.
  3. Nếu có lựa chọn **nhập 2FA/Ứng dụng xác thực/Nhập mã 6 chữ số/Authentication app/Use a code…** → bấm vào → làm **Bước E** (nếu không có secret → không bịa mã, giữ màn hình nhập 2FA, thông báo, chờ, không stop). Nếu **không có lựa chọn 2FA** (chỉ SMS/email/WhatsApp/passkey…) → **giữ nguyên màn hình đó**, không bấm gửi mã, không thử thêm, không stop; thông báo rõ mục/profile/các lựa chọn và chờ người dùng.
  - Không giả lập vân tay/khuôn mặt; chỉ hủy passkey và chọn nhập 2FA nếu có.
- **`/checkpoint/...`, CAPTCHA ảnh, lưới ảnh reCAPTCHA, OTP email/SMS** hoặc xác minh cần con người → **bàn giao người dùng**: nêu mục/profile/màn hình hiện tại, cửa sổ đang mở; yêu cầu tự hoàn tất rồi nhắn **“xong”** (hoặc “bỏ qua” để dừng mục); chờ, không tự bấm/không lách. Sau “xong”: `tabs` + `snapshot`/`get_page_text` kiểm tra — còn thử thách → chờ tiếp; sang 2FA → Bước E; vào trang chủ → Bước F; quay lại login/lỗi → báo lỗi, dừng mục.
- **reCAPTCHA Enterprise** `/two_step_verification/authentication/...`: `scroll({id, direction:"down", pixels:700})` → `click_element({id, selector:"#captcha-recaptcha"})` cho checkbox “Tôi không phải là người máy”; qua luôn (không có lưới ảnh) → chờ 4–5s → Bước E. Nếu hiện lưới ảnh/challenge → bàn giao người dùng như trên.

### Bước E — 2FA qua api2fa.com

Trang `/two_step_verification/two_factor/...`: textbox `Code`, button `Continue` (disabled tới khi đủ 6 số).

1. Không có 2FA secret trong input/notes → không bịa mã, giữ màn hình nhập 2FA, thông báo mục/profile, chờ người dùng, không stop.
2. `fetch("https://api2fa.com/api/<SECRET>")` (secret liền không khoảng trắng) → JSON `{code, remaining, secret}`; lấy `code` 6 số. `remaining` ≤ ~5s → chờ chu kỳ kế rồi gọi lại. Fetch lỗi/timeout → thử lại 1 lần; vẫn lỗi → tính TOTP cục bộ HMAC-SHA1/30s. **Không dùng 2fa.live.**
3. `snapshot` lấy ref `Code` + `Continue` → `act` type mã → click `Continue` (Save password nếu hiện → Save).
4. Chờ 4–6s → `tabs`: mã hết hạn bị từ chối → lấy mã mới thử lại **1 lần**; yêu cầu xác minh khác/OTP email/SMS/checkpoint → quay lại Bước D; sang “Trust this device?” → bước 5; vào trang chủ → Bước F.
5. `/two_factor/remember_browser/...` (“You’re logged in. Trust this device?”): nếu có `alertdialog "Push notifications request"` → bấm `Close`; `snapshot` → bấm **`Trust this device`** (mặc định; “Always confirm it’s me” nếu người dùng yêu cầu); Save password nếu Chrome hỏi; chờ 5–6s → `tabs` + `get_page_text` xác nhận đã vào trang chủ.

### Bước F — Xác nhận đăng nhập

URL `facebook.com/?checkpoint_src=any` hoặc trang chủ; title `(n) Facebook`; text có `Facebook Menu`/`Home`/tên tài khoản → thành công. Popup còn lại (Remember Password, “Your Meta Account is here”, “See what’s new”…) → đóng cho gọn. Không xác nhận được → ghi lỗi, dừng mục (giữ profile đã tạo để người dùng xử lý tay).

### Bước G — Lấy tên thật & đổi tên profile

1. `visit_url({id, url:"https://www.facebook.com/me"})`; chờ 4–5s.
2. Đọc tên theo ưu tiên: heading cấp 1/tên đầu trang qua `snapshot({max_chars:4000})`; title tab (bỏ `(n) ` và hậu tố `| Facebook`/`- Facebook`, bỏ title chung chung); dòng đầu `get_page_text({max_chars:1200})`. Chỉ nhận tên hợp lệ (khác rỗng, không phải “Facebook”/chuỗi điều hướng).
3. Có tên → `update_profile({id, name: <tên_thật>})` → `get_profile` xác nhận. Không lấy được → giữ tên `user`, ghi chú báo cáo.
4. Sang Bước H (dùng tên thật, fallback `user`).

### Bước H — Chuẩn hoá ngôn ngữ Facebook (bắt buộc)

1. **Ngôn ngữ đích theo tên via:** tên là tiếng Việt (có dấu tiếng Việt/họ tên Việt rõ ràng) → **Tiếng Việt**; **mọi tên không phải tiếng Việt** (kể cả tiếng Anh/ngôn ngữ khác) → **English (US)**.
2. **Kiểm tra ngôn ngữ hiện tại:** đã là tiếng Việt (Trang chủ/Bạn bè/Thông báo/Menu trên Facebook…) hoặc tiếng Anh (Home/Friends/Notifications/Facebook Menu…) → **giữ nguyên** (không tự đổi Việt↔Anh). Ngôn ngữ khác (Pháp: Accueil/Ami(e)s; Tây Ban Nha: Inicio/Amigos; Đức: Startseite; Bồ Đào Nha: Página inicial; Trung/Ả Rập/Nhật/Hàn… hoặc không nhận diện được) → làm bước 3.
3. `visit_url({id, url:"https://www.facebook.com/settings/?tab=language"})`, chờ 3–5s (nếu bị đẩy về `/login` → kiểm tra phiên đăng nhập). Tìm mục **Ngôn ngữ tài khoản/Ngôn ngữ Facebook/Facebook language/Langue de Facebook** → chọn chỉnh sửa/dropdown → chọn **“Tiếng Việt”** hoặc **“English (US)”** (gõ vào ô tìm kiếm nếu danh sách dài) → bấm **Lưu thay đổi/Save/Enregistrer/Xong/Done** → chờ 5–8s; Save password nếu Chrome hỏi.
4. Xác nhận giao diện đúng ngôn ngữ đích (hoặc mở lại trang settings kiểm tra). Chưa đúng → thử lại bước 3 **1 lần**; vẫn lỗi → ghi “chưa đổi được ngôn ngữ Facebook”, giữ profile mở để kiểm tra tay.
5. Không đổi sang ngôn ngữ ngoài tiếng Việt/English (US); không đổi khi đã là tiếng Anh/tiếng Việt.

## 3. Báo cáo

| # | user | Profile ID | Proxy | Màn hình | Đăng nhập | Tên profile sau cùng | Ngôn ngữ FB | Ghi chú/lỗi |
|---|---|---|---|---|---|---|---|---|

- Thành công: tên thật + đã đổi tên; **màn hình 1920x1080** đã xác nhận qua `get_profile`; số lần reload form login (0–3); ngôn ngữ FB trước → sau (đã đổi theo tên via hay giữ nguyên).
- Lỗi: nêu bước lỗi (proxy chết → không tạo profile; thiếu/sai định dạng; sai mật khẩu; người dùng bỏ qua xác minh; không lấy được tên…).
- **Không in** password, 2FA secret, mã 2FA, email/recovery password hay chuỗi notes.

## 4. An toàn & dừng

- Chỉ dùng tài khoản/proxy người dùng cung cấp. Proxy chết → **không tạo profile**, không thay proxy khác.
- Xác minh con người/CAPTCHA/passkey không có 2FA → dừng, thông báo, chờ người dùng; không tự lách.
- Không thử sai mật khẩu nhiều lần. Profile sau khi xong **giữ nguyên đang mở** (không `stop_profile`) trừ khi người dùng yêu cầu đóng.
- Người dùng nhắn “bỏ qua”/“dừng” khi đang chờ xác minh → dừng mục hiện tại, giữ profile đã tạo (tên `user`), báo trạng thái, xử lý mục kế tiếp nếu có.
