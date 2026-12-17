# /create-profile-fb

> File quy trình của skill `mate-auto` — agent phải nạp [../SKILL.md](../SKILL.md) trước (checklist MCP/MateLogin, cách gọi tool, quy tắc bảo mật, cách chờ trong Code Mode).

Tạo profile MateLogin cho Facebook theo quy trình tự động: kiểm tra proxy → tạo profile **màn hình 1920x1080** → lưu notes → đăng nhập Facebook (user/pass/2FA; nếu form đăng nhập lỗi giao diện thì chờ 5 giây rồi reload, tối đa 3 lần) → lấy tên thật → đổi tên profile → kiểm tra/chuẩn hoá ngôn ngữ Facebook (nếu không phải tiếng Anh hay tiếng Việt thì đổi về tiếng Việt nếu tên via là tiếng Việt, hoặc English (US) nếu tên via không phải tiếng Việt). Hỗ trợ nhiều profile trong một lần chạy.

Tuân thủ các nguyên tắc chung trong [../SKILL.md](../SKILL.md) (không in mật khẩu/2FA/secret/cookie, bỏ lớp bọc untrusted content, MateLogin phải đang mở, `setTimeout` không tồn tại trong Code Mode — chờ bằng shell `Start-Sleep -Seconds N`).

## 1. Parse input

Input thường gồm nhiều khối, mỗi khối đánh số thứ tự:

```text
1.
fb: user|pass|2FA|email|pass_email|recovery_mail
proxy: http|https|sock5 ip:port:user:pass
2.
fb: user|pass|2FA|email|pass_email|recovery_mail
proxy: http|https|sock5 ip:port:user:pass
```

Quy tắc parse:

- Mỗi mục bắt đầu bằng số thứ tự (`1.`, `2.`, `1)`, …) rồi tới dòng `fb:` và `proxy:`. Nếu không có số thứ tự, mỗi cặp `fb:` + `proxy:` liền nhau là một mục. Nếu người dùng truyền tham số sau dấu `:` của lệnh (`/create-profile-fb: ...`), đó chính là phần input.
- **Bỏ qua nhãn/ghi chú thừa — chỉ lấy đúng giá trị cần dùng.** Người dùng thường dán kèm nhãn như giá tiền, tên gói, ghi chú… vào bất kỳ field nào. Ví dụ: `fb: 15k profileB|rahimsheikh@19|...` → `15k` là **nhãn**, không phải username; username thật là `profileB`. Với mỗi field, lọc lấy token đúng kiểu dữ liệu của field đó rồi mới dùng/lưu:
  - `[0]` **user** (bắt buộc): lấy token là username thật — dãy số (Facebook UID), số điện thoại, hoặc email. Bỏ các token nhãn khác (`15k`, `20k`, chữ mô tả, `user:`, `tk:`…). Nếu field có nhiều token mà không xác định rõ token nào là username → ghi lỗi mục đó và bỏ qua.
  - `[1]` **pass** (bắt buộc): trim khoảng trắng đầu/cuối, giữ nguyên ký tự bên trong mật khẩu; bỏ nhãn thừa nếu có (kiểu `pass:`, `mk:`…).
  - `[2]` **2FA secret** (bắt buộc nếu tài khoản có 2FA; nếu thiếu/rỗng thì bỏ qua bước 2FA):
    - Chỉ giữ token base32 (chữ A–Z, số 2–7, có thể có `=`), bỏ nhãn thừa và **xoá toàn bộ khoảng trắng/tab/xuống dòng** để thành một chuỗi liền nhau (ví dụ `2FA: JBSW Y3DP EHPK 3PXP` → `JBSWY3DPEHPK3PXP`). Dùng chuỗi đã chuẩn hoá này cho cả API lẫn notes.
  - `[3]` email, `[4]` pass_email, `[5]` recovery_mail — **tuỳ chọn**, có thể thiếu hoặc rỗng:
    - email / recovery_mail: lấy token đúng dạng email (có `@`), bỏ nhãn thừa.
    - pass_email: trim, giữ nguyên mật khẩu, bỏ nhãn thừa nếu có.
  - **notes** = 6 giá trị **đã bóc nhãn** nối lại bằng `|` theo đúng thứ tự `user|pass|2FA|email|pass_email|recovery_mail` (field tuỳ chọn nào có thì giữ, thiếu thì để trống/không thêm; field `[2]` là secret liền không khoảng trắng). Ví dụ input `fb: 15k profileB|rahimsheikh@19|6L3EI76BXRORLOC5|Maria...@outlook.fr|wvghtz89597` → notes `profileB|rahimsheikh@19|6L3EI76BXRORLOC5|Maria...@outlook.fr|wvghtz89597` (không còn `15k`).
- `proxy:` nếu giá trị là `no proxy` / `none` / `không proxy` / `direct` / `direct connection` (không phân biệt hoa thường, có thể kèm chữ thừa) → **không dùng proxy, kết nối trực tiếp**: bỏ qua Bước A, gọi `create_profile` không truyền `proxy`, báo cáo ghi “không proxy (direct)”. Nếu không, bỏ nhãn/ghi chú thừa (nếu có), tách làm 2 phần: loại proxy + phần địa chỉ:
  - Loại: `http` → `http`, `https` → `https`, `socks5`/`sock5`/`socks` → `socks5` (chuẩn hoá `sock5` thành `socks5`).
  - Địa chỉ `ip:port:user:pass` (có thể thiếu `:user:pass` → không auth; chấp nhận thêm `kind://user:pass@ip:port` nếu người dùng ghi kiểu URL).
  - Tool cần `{kind, host, port (số nguyên), user?, pass?}`.
- **`proxy: auto`** (không phân biệt hoa thường, có thể kèm chữ thừa) → **tự mua 1 proxy mới từ CloudSale** theo mục “Proxy auto — mua proxy CloudSale” bên dưới (dùng API key `keyproxy` đã lưu qua `/setting`).
- Nếu sau khi bỏ nhãn mà một mục vẫn thiếu `fb:`/`user`/`pass` hoặc có `proxy:` nhưng không parse được (không phải trường hợp `no proxy`, `auto`) → ghi lỗi cho mục đó và **bỏ qua mục đó**, không tạo profile. Vẫn xử lý các mục còn lại.

## Proxy auto — mua proxy CloudSale (khi input `proxy: auto`)

Chỉ dùng khi người dùng đã đồng ý cho mua thật (khi đang test/chưa cho phép mua thì chỉ kiểm tra read-only, không gọi API tạo đơn).

1. **Đọc API key:** mở file cấu hình `config/settings.json` trong thư mục skill (Windows: `%USERPROFILE%\.config\opencode\skills\mate-auto\config\settings.json`) → lấy trường `keyproxy`.
   - Không có file / không có `keyproxy` / rỗng → **báo lỗi: chưa cấu hình API key CloudSale, hãy dùng `/setting keyproxy: <API_KEY>`**; bỏ qua mục này, không tạo profile (không thay bằng proxy khác). Không in key.
2. **Lấy danh mục & chọn gói (chỉ “IPv4 Giá Rẻ”):**
   - `GET https://cloudsale.vn/api/client/proxy/categories?page=1&pageSize=100` (header `Accept: application/json`) → tìm danh mục tên **“IPv4 Giá Rẻ”** / slug `ipv4-gia-re` (hiện tại id = 4; luôn tra từ API, không hardcode id).
   - `GET https://cloudsale.vn/api/client/proxy/plans?categoryId=<id_danh_muc>&page=1&pageSize=50` (kèm `X-Api-Key: <keyproxy>`) → lọc các gói thuộc đúng danh mục đó, `isActive = true`, `availableCount > 0`, `billingCycles` có `1` (mua 1 ngày được), `proxyMode` phù hợp.
   - **Ưu tiên gói “Viettel Dân Cư”** (tên chứa `Viettel` / code `viettel-dan-cu`, hiện id = 9): nếu gói này nằm trong danh sách hợp lệ thì **chọn nó trước**; chỉ khi gói Viettel Dân Cư không khả dụng (không active / hết hàng `availableCount = 0` / không hỗ trợ mua 1 ngày) mới chọn ngẫu nhiên 1 gói hợp lệ khác trong cùng danh mục “IPv4 Giá Rẻ” (và ghi rõ trong báo cáo là đã phải fallback). Các gói hiện đều 9.000đ/tháng ≈ 300đ/ngày.
3. **(Tuỳ chọn) Xem giá trước khi mua:** `POST https://cloudsale.vn/api/client/proxy/orders/quote` với header `X-Api-Key: <keyproxy>`, `Content-Type: application/json`, body `{ "planId": <id_gói>, "quantity": 1, "days": 1, "protocol": "HTTP", "autoRenew": true }` để xem `total` (không trừ tiền).
4. **Tạo đơn mua proxy:** `POST https://cloudsale.vn/api/client/proxy/orders` với header `X-Api-Key: <keyproxy>`, `Content-Type: application/json`, body:
   `{ "planId": <id_gói>, "quantity": 1, "days": 1, "protocol": "HTTP", "autoRenew": true }`
   (chỉ 1 ngày, loại HTTP, autoRenew true).
   - Thành công: JSON dạng `{ "success": true, "data": { "item": { "orderCode": "...", "orderCodes": ["..."], "total": 300, "proxies": [ { "orderCode": "...", "proxyId": "...", "countryCode": "VN", "countryName": "Vietnam", "ip": "...", "port": 12345, "username": "...", "password": "...", "expiresAt": "..." } ] } } }`.
   - Lỗi (HTTP 400 “Số dư không đủ…”, 401 key sai, mạng…): đọc `message` trả về, báo nguyên nhân cho mục đó, **không tạo profile**, bỏ qua mục này.
5. **Dùng proxy vừa mua:** lấy phần tử đầu `data.item.proxies[0]` → `{kind:"http", host: ip, port: port, user: username, pass: password}`; lưu lại `orderCode`, `proxyId`, `expiresAt`, `total`, tên gói để báo cáo.
6. **Kiểm tra sống/chết & tạo profile:** chạy tiếp **Bước A** (add_proxies + check_proxies tối đa 3 lần; nếu cả 3 lần chết → gọi `POST /api/client/proxy/orders/check-replace-ip` với `{orderId, proxyId}` của đơn vừa mua để đổi IP gốc miễn phí, chờ rồi kiểm tra lại; vẫn chết → báo *“Proxy auto mua về bị chết sau khi đổi IP gốc — không tạo profile”*, không tự mua đơn mới) → nếu sống thì **Bước B** `create_profile({name: user, proxy: {kind, host, port, user, pass}, fingerprint: {screen:"1920x1080"}})` → notes → launch → đăng nhập… như bình thường.
7. **Báo cáo:** ghi rõ nguồn proxy “CloudSale auto”: gói đã mua (planId + tên), `orderCode`, `proxyId`, giá (`total`), `expiresAt`, sống/chết; **không in password proxy** (chỉ che).

## 2. Xử lý tuần tự từng mục

Chạy lần lượt từng mục theo thứ tự trong input (không chạy song song vì bước xác minh người thật và 2FA cần thao tác tuần tự). Trước khi bắt đầu, thông báo số lượng mục hợp lệ sẽ xử lý.

### Bước A — Kiểm tra proxy trước khi tạo profile

*(Bỏ qua bước này nếu input ghi `no proxy` — kết nối trực tiếp, không truyền proxy khi tạo profile.)*

1. `add_proxies({proxies:[{kind, host, port, user?, pass?}]})` → lấy `proxy_id` (proxy trùng sẽ được tái sử dụng, trả `created:false`).
2. `check_proxies({ids:[proxy_id]})` → kiểm tra tối đa **3 lần** (cách ~1–2 giây), đọc kết quả (alive/dead, exit IP, country, timezone). Chỉ cần 1 lần sống → proxy live → sang Bước B.
3. **Nếu cả 3 lần đều die:**
   - Đọc `keyproxy` từ `config/settings.json`; không có → báo “Proxy chết, chưa có `keyproxy` (`/setting keyproxy: ...`) để đổi IP gốc — không tạo profile”, bỏ qua mục này.
   - Tìm đơn CloudSale khớp proxy: `GET https://cloudsale.vn/api/client/proxy/orders?page=…&pageSize=100` (X-Api-Key) → khớp `proxies[].ip/port` (và username nếu có) → chọn đơn `completed` id lớn nhất → lấy `orderId`, `proxyId` (với `proxy: auto` vừa mua thì đã có sẵn hai giá trị này từ response tạo đơn). Không tìm thấy đơn → báo “Proxy chết, không tìm thấy đơn CloudSale tương ứng để đổi IP gốc — không tạo profile”, bỏ qua mục này.
   - Gọi **`POST https://cloudsale.vn/api/client/proxy/orders/check-replace-ip`** header `X-Api-Key`, `Content-Type: application/json`, body `{"orderId": <orderId>, "proxyId": "<proxyId>"}` (miễn phí, giới hạn 15 phút/lần/con; proxy giữ nguyên IP:Port:User:Pass, chỉ đổi IP gốc). Đọc `data.item`: `status`, `replaced`, `originIp`, `cooldownSeconds`, `nextCheckAvailableAt`, `message`. Lỗi/cooldown → báo `message`, không tạo profile.
   - Chờ ~2–4 giây rồi `check_proxies({ids:[proxy_id]})` lại (tối đa 2 lần, cách ~2–3 giây). Sống → sang Bước B. Vẫn die → báo rõ *“Proxy vẫn chết sau khi đổi IP gốc — không tạo profile”* (kèm `replaced`, `message`; không in pass), **không gọi `create_profile`**, chuyển mục kế tiếp.
4. Nếu proxy sống → sang Bước B. (Không đổi proxy/không đổi cấu hình proxy trong profile khi đổi IP gốc.)

### Bước B — Tạo profile + ghi notes

1. `create_profile({name: user, proxy: {kind, host, port, user?, pass?}, fingerprint: {screen: "1920x1080"}})`.
   - Tên profile ban đầu **đúng bằng `user`**.
   - **Bắt buộc tạo profile với màn hình 1920x1080:** truyền `fingerprint: {screen: "1920x1080"}` ngay lúc tạo (giá trị hợp lệ lấy từ `persona_options({field:"screen", os?})`, hiện có `"1920x1080"`). Fingerprint **chỉ chọn được lúc tạo, không sửa được sau** → không bỏ qua/thả mặc định. Nếu truyền `fingerprint` khác (gpu/ram/cores) thì vẫn phải giữ `screen: "1920x1080"`.
   - Lưu lại `id` (UUID) trả về; kiểm tra `get_profile({id})` xác nhận `fingerprint.screen` là `1920x1080`.
2. `update_profile({id, notes: <chuỗi 6 field đã bóc nhãn, secret liền nhau>})` — notes chỉ chứa giá trị thật (không còn nhãn như `15k`), field `[2]` đã bỏ khoảng trắng.
3. Kiểm tra lại `get_profile({id})`: bỏ lớp bọc untrusted rồi so `notes` khớp chuỗi đã chuẩn hoá (chỉ báo khớp/không, **không in notes**). Nếu đã phải sửa secret/bỏ nhãn thì chỉ báo ngắn gọn “đã bỏ khoảng trắng trong 2FA secret” / “đã bỏ nhãn thừa”, không in secret hay notes.

### Bước C — Mở profile và đăng nhập Facebook

1. `launch_profile({id})` → `visit_url({id, url:"https://www.facebook.com/"})`.
1b. **Kiểm tra form đăng nhập chuẩn của Facebook:** chờ trang tải ~2–4 giây rồi dùng `snapshot`/`find`/`screenshot` xem form đăng nhập chuẩn đã hiện đủ chưa (textbox `Email hoặc số di động` / `Email or mobile number` / `Email or phone number`, textbox `Mật khẩu` / `Password`, button `Đăng nhập` / `Log in`).
   - **Nếu giao diện lỗi/chưa hiện form đăng nhập chuẩn** (trang trắng, thiếu ô email/mật khẩu, layout vỡ, loading mãi, chỉ có logo/nền, form không bấm được…): **chờ 5 giây → reload lại trang** (`navigate({id, action:"reload"})` hoặc `press_key` F5) → chờ ~2–4 giây → kiểm tra lại. **Thử tối đa 3 lần reload.**
   - Nếu sau **3 lần reload** form chuẩn vẫn không hiện → ghi lỗi “giao diện trang đăng nhập Facebook lỗi, không hiện form chuẩn sau 3 lần reload” cho mục này, **dừng mục này** (không điền bừa/không thử mật khẩu), giữ profile mở để người dùng kiểm tra, chuyển mục kế tiếp.
   - Khi form chuẩn đã hiện đủ 3 thành phần → làm bước 2.
2. `snapshot({id})` tìm ref của:
   - textbox `Email hoặc số di động` / `Email or mobile number` / `Email or phone number`
   - textbox `Mật khẩu` / `Password`
   - button `Đăng nhập` / `Log in`
3. `act` type `user` → `act` type `pass` → `act` click nút đăng nhập.
4. **Hộp thoại Chrome & popup (áp dụng ở mọi bước của `/create-profile-fb`):**
   - Chrome hiện **“Save password?” / “Lưu mật khẩu?” / “Enregistrer le mot de passe ?”** (Never/Save/No thanks) → **tự bấm `Save` / `Lưu` / `Enregistrer`** ngay (không bấm Never/No thanks, không hỏi người dùng). Áp dụng cả “Update password?” / “Save address?”.
   - Chrome xin quyền **hiển thị thông báo** cho `facebook.com` (“facebook.com wants to show notifications” / “Cho phép facebook.com gửi thông báo?”) → **tự bấm `Allow` / `Cho phép` / `Đồng ý`**.
   - **Popup thông báo khác hiện giữa màn hình** (vd “Nhớ mật khẩu” với OK/Lúc khác, thông báo tính năng, banner “Bạn có thể đi đến phần cài đặt trình duyệt…”) → **tắt đi** bằng nút **OK / Lúc khác / Đóng / X / Quay lại Facebook**.
   - **Màn hình xám / modal overlay chặn thao tác** (vd “Meta đã thực hiện các bước để bảo vệ tài khoản của bạn”) → tìm nút **X / Đóng / Close / Quay lại Facebook** để đóng; nếu nút bị overlay che/không bấm được → thử `Escape`/`find`/`click_element`, hoặc `visit_url` lại URL đích (`https://www.facebook.com/me`…) để thoát modal rồi kiểm tra lại trạng thái.
   - Không bấm Đăng xuất / Xoá tài khoản / Hủy; **trừ hộp thoại xác minh bảo mật/CAPTCHA** (vẫn bàn giao người dùng theo Bước D).
5. Chờ `Start-Sleep -Seconds 5`, rồi `tabs({id, action:"list"})` xem URL tab active:
   - Vẫn ở `/login` kèm thông báo lỗi (sai mật khẩu, tài khoản bị khoá, …) → ghi lỗi cho mục này, dừng mục này (không thử lại liên tục gây khoá tài khoản).
   - Chuyển sang trang xác minh → Bước D.
   - Vào thẳng trang chủ Facebook → Bước F.

### Bước D — Xác minh con người (nếu có)

Các dạng thường gặp:

- **Passkey** — URL `/auth_platform/passkey/...` hoặc câu “Dùng tính năng quét khuôn mặt, dấu vân tay hoặc khóa màn hình để xác nhận đó là bạn” / “Use your face, fingerprint or screen lock…”:
  1. **Tự cancle/hủy yêu cầu passkey ngay:** bấm nút **Hủy / Cancel / Đóng / X** của hộp thoại passkey (nếu có trong trang/hộp thoại trình duyệt), hoặc gửi `press_key({key:"Escape"})`; nếu nút **“Thử cách khác”** đang bị khóa thì chờ 1–3 giây cho yêu cầu passkey kết thúc/hủy rồi kiểm tra lại.
  2. Bấm **“Thử cách khác” / “Try another way”** để mở danh sách phương thức xác minh.
  3. Kiểm tra danh sách lựa chọn:
     - **Có lựa chọn nhập 2FA** (vd “Ứng dụng xác thực”, “Nhập mã gồm 6 chữ số”, “Authentication app”, “Use a code…”) → **bấm vào lựa chọn đó** → làm **Bước E** (lấy mã từ secret trong input/notes). Nếu input/notes **không có 2FA secret** → không bịa mã; giữ nguyên màn hình nhập 2FA, thông báo người dùng và chờ (không stop profile).
     - **Không có lựa chọn nhập 2FA** (chỉ có SMS/email/WhatsApp/passkey… hoặc không có gì) → **giữ nguyên profile ở màn hình đó**, không bấm gửi mã/không thử thêm cách khác, không `stop_profile`; thông báo rõ cho người dùng (đang xử lý mục nào, profile nào, các lựa chọn hiện có) và chờ người dùng xử lý.
  - Không tự vượt passkey/không giả lập vân tay/khuôn mặt; chỉ hủy passkey và chọn phương án nhập 2FA nếu có.
- `/checkpoint/...` với câu “xác nhận bạn là người thật…”.
- `/two_step_verification/authentication/...` — reCAPTCHA Enterprise:
  - `scroll({id, direction:"down", pixels:700})` để widget hiện ra.
  - `click_element({id, selector:"#captcha-recaptcha"})` để tích checkbox “Tôi không phải là người máy” (không dùng `act` vì iframe che).
  - Nếu **qua luôn** (không hiện lưới ảnh) → chờ 4–5 giây rồi sang Bước E.
  - Nếu hiện **lưới ảnh** (“Chọn tất cả hình ảnh có …”), hoặc bất kỳ màn hình xác minh nào cần con người (CAPTCHA ảnh, checkpoint xác nhận người thật, mã OTP qua email/SMS, …):

**Cách bàn giao cho người dùng:**

1. Thông báo rõ: đang xử lý mục nào (`user`), profile nào, màn hình xác minh đang hiện gì, cửa sổ profile đang mở.
2. Yêu cầu người dùng **tự hoàn tất xác minh trong cửa sổ profile đó** rồi nhắn **“xong”** (hoặc “bỏ qua” để dừng mục này).
3. **Chờ** tin nhắn người dùng — không tự bấm chọn ảnh, không tự lách CAPTCHA, không tự chuyển mục kế tiếp khi chưa có xác nhận.
4. Sau khi người dùng nhắn “xong”: `tabs` + `snapshot`/`get_page_text` kiểm tra lại trạng thái:
   - Vẫn còn thử thách → thông báo lại và tiếp tục chờ.
   - Đã sang trang nhập mã 2FA → Bước E.
   - Đã vào trang chủ Facebook → Bước F.
   - Quay lại trang đăng nhập/lỗi → báo lỗi cho mục này, dừng mục này.

### Bước E — Lấy mã 2FA từ api2fa.com và nhập vào Facebook

Trang thường gặp: `/two_step_verification/two_factor/...` — “Go to your authentication app”, textbox `Code`, button `Continue` (disabled tới khi đủ 6 số).

1. Lấy mã 6 số từ **2FA secret** (`fb[2]`, chuỗi đã bỏ hết khoảng trắng — không truyền khoảng trắng vào URL):
   - **Nếu không có 2FA secret trong input/notes:** không tự bịa mã, không thử mã bừa; giữ nguyên màn hình nhập 2FA, thông báo cho người dùng (mục nào, profile nào) và chờ người dùng xử lý/cung cấp — không `stop_profile`.
   - Gọi `fetch("https://api2fa.com/api/<SECRET>")` → JSON dạng `{"code":"283181","remaining":16,"secret":"JBSWY3DPEHPK3PXP"}`; lấy `code` (6 chữ số), `remaining` là số giây còn lại trước khi mã đổi.
   - Nếu `remaining` quá ngắn (≤ ~5 giây) thì chờ sang chu kỳ kế tiếp rồi gọi lại API để lấy mã mới trước khi điền.
   - Nếu fetch lỗi/timeout → thử lại API một lần; vẫn lỗi thì tính TOTP cục bộ từ cùng secret (HMAC-SHA1, bước 30 giây). **Không dùng 2fa.live.**
2. `snapshot({id})` lấy ref textbox `Code` và button `Continue`.
3. `act` type 6 số vào `Code` → `act` click `Continue` (nếu bảng “Save password?” hiện ra → tự bấm `Save`).
4. Chờ ~4–6 giây, kiểm tra `tabs`:
   - Bị từ chối do mã hết hạn → gọi lại `https://api2fa.com/api/<SECRET>` lấy mã mới và thử lại **một lần**.
   - Yêu cầu xác minh khác (OTP email/SMS, “Try another way”, checkpoint) → quay lại **Bước D** (thông báo và chờ người dùng).
   - Sang “Trust this device?” → tiếp tục dưới đây.
   - Vào thẳng trang chủ → Bước F.
5. Trang `/two_factor/remember_browser/...` — “You’re logged in. Trust this device?”:
   - Nếu có `alertdialog "Push notifications request"` → bấm button `Close`.
   - `snapshot` lấy ref rồi bấm **`Trust this device`** (mặc định để lần sau không phải 2FA lại trên profile này).
   - Nếu bảng **“Save password?” / “Lưu mật khẩu?”** của Chrome hiện ra → tự bấm **`Save`** (không bấm Never/No thanks, không hỏi người dùng).
   - Chờ 5–6 giây → `tabs` + `get_page_text({id, max_chars:600})` kiểm tra đã vào trang chủ Facebook chưa.

### Bước F — Xác nhận đăng nhập thành công

- URL dạng `https://www.facebook.com/?checkpoint_src=any` hoặc trang chủ Facebook; title `(n) Facebook`; text có `Facebook Menu`, `Home`, tên tài khoản… → đăng nhập OK.
- Nếu còn popup che (Remember Password, “Your Meta Account is here”, “See what’s new”) → có thể đóng cho gọn, không bắt buộc.
- Nếu không xác nhận được là đã đăng nhập → ghi lỗi cho mục này và dừng mục này (giữ profile đã tạo để người dùng xử lý tay, báo rõ trạng thái).

### Bước G — Vào trang cá nhân lấy tên thật và đổi tên profile

1. `visit_url({id, url:"https://www.facebook.com/me"})` (mở trang cá nhân của tài khoản vừa đăng nhập).
2. Chờ ~4–5 giây; đọc tên thật theo thứ tự ưu tiên:
   - `snapshot({id, max_chars:4000})` → tìm heading cấp 1 / tên hiển thị ở đầu trang cá nhân.
   - `tabs({id, action:"list"})` → title tab, bỏ tiền tố `(n) ` và hậu tố `| Facebook` / `- Facebook`; bỏ qua nếu title chung chung (`Facebook`, `Trang chủ`…).
   - `get_page_text({id, max_chars:1200})` → dòng đầu tiên là tên hiển thị.
   - Chỉ chấp nhận tên hợp lệ (khác rỗng, không phải “Facebook”, không phải chuỗi điều hướng).
3. Nếu lấy được tên thật → `update_profile({id, name: <tên_thật>})` → kiểm tra `get_profile({id})` xác nhận tên mới (bỏ lớp bọc untrusted).
4. Nếu không lấy được tên → giữ tên `user`, ghi chú trong báo cáo là chưa đổi được tên.
5. Sau khi có tên thật (hoặc fallback `user`) → sang **Bước H** để kiểm tra/chuẩn hoá ngôn ngữ Facebook.

### Bước H — Kiểm tra & chuẩn hoá ngôn ngữ Facebook (bắt buộc)

Mục tiêu: sau khi đăng nhập và lấy tên thật, ngôn ngữ giao diện Facebook phải là **tiếng Anh** hoặc **tiếng Việt**. Nếu đang là ngôn ngữ khác (Pháp, Tây Ban Nha, Bồ Đào Nha, Đức, Trung, Ả Rập, Nhật, Hàn…) → bắt buộc đổi lại theo tên via.

1. **Xác định ngôn ngữ đích từ tên via:**
   - Tên via (tên thật vừa lấy ở Bước G; nếu chưa đổi được tên thì dùng `user`) là **tiếng Việt** (có dấu tiếng Việt như ă/â/đ/ê/ô/ơ/ư + dấu thanh, hoặc họ tên Việt rõ ràng như Nguyễn/Trần/Lê/Phạm/Hoàng/Võ/Đặng/Bùi/Đỗ/Hồ/Ngô/Dương/Lý…) → đích: **Tiếng Việt** (Vietnamese).
   - Còn lại — **mọi tên không phải tiếng Việt** (kể cả tên tiếng Anh hay tên ngôn ngữ khác) → đích: **English (US)**.
2. **Kiểm tra ngôn ngữ Facebook hiện tại** bằng `get_page_text`/`snapshot`/title tab:
   - **Đã là tiếng Việt** (menu “Trang chủ”, “Bạn bè”, “Thông báo”, “Menu trên Facebook”…) hoặc **tiếng Anh** (“Home”, “Friends”, “Notifications”, “Facebook Menu”…) → đúng phạm vi cho phép → **giữ nguyên, không cần đổi** (không tự ý đổi Việt↔Anh).
   - **Ngôn ngữ khác** (Pháp: “Accueil”, “Ami(e)s”; Tây Ban Nha: “Inicio”, “Amigos”; Đức: “Startseite”; Bồ Đào Nha: “Página inicial”; Trung/Ả Rập/Nhật/Hàn…; hoặc không nhận diện được là tiếng Anh hay tiếng Việt) → làm bước 3.
3. **Đổi ngôn ngữ tài khoản:**
   - `visit_url({id, url:"https://www.facebook.com/settings/?tab=language"})`; chờ ~3–5 giây. Nếu bị đẩy về `/login` → kiểm tra lại phiên đăng nhập (quay lại Bước C/F), không coi là đã xong.
   - Tìm mục **“Ngôn ngữ tài khoản” / “Ngôn ngữ Facebook” / “Facebook language” / “Langue de Facebook”** (trang “Ngôn ngữ và khu vực” / “Language and region” / “Langue et région”). Bấm nút chọn/chỉnh sửa ngôn ngữ (dropdown hoặc “Chỉnh sửa”/“Edit”/“Modifier”).
   - Chọn ngôn ngữ đích ở bước 1:
     - Tiếng Việt → chọn **“Tiếng Việt”** (Vietnamese).
     - Tiếng Anh → chọn **“English (US)”** (hoặc English).
     - Nếu danh sách dài, gõ “Tiếng Việt” / “English” vào ô tìm kiếm của dropdown.
   - Bấm **Lưu thay đổi / Save / Enregistrer / Xong / Done** (nếu có bước xác nhận). Chờ 5–8 giây để Facebook tải lại giao diện. Nếu hiện bảng **“Save password?” / “Lưu mật khẩu?”** của Chrome → bấm `Save` như quy tắc chung.
4. **Xác nhận:** `tabs` + `get_page_text`/`snapshot` thấy giao diện đã đúng ngôn ngữ đích (tiếng Việt: “Trang chủ”/“Bạn bè”…; tiếng Anh: “Home”/“Friends”…). Có thể mở lại `https://www.facebook.com/settings/?tab=language` để kiểm tra mục ngôn ngữ đang chọn đúng. Nếu chưa đúng → thử lại bước 3 **tối đa 1 lần**; vẫn không đổi được → ghi rõ lỗi “chưa đổi được ngôn ngữ Facebook” vào báo cáo, giữ profile mở để người dùng kiểm tra tay (không in secrets).
5. Không đổi sang ngôn ngữ khác ngoài tiếng Việt / English (US); không đổi khi Facebook đã là tiếng Anh hoặc tiếng Việt.

## 3. Báo cáo kết quả

Sau khi xử lý xong tất cả các mục, tổng hợp bảng:

| # | user | Profile ID | Proxy | Màn hình | Đăng nhập | Tên profile sau cùng | Ngôn ngữ FB | Ghi chú/lỗi |
|---|---|---|---|---|---|---|---|---|

- Với mục thành công: tên thật của tài khoản Facebook + xác nhận đã đổi tên profile; ghi **màn hình 1920x1080** (đã xác nhận qua `get_profile`); ghi số lần reload trang đăng nhập nếu có (0–3) — quá 3 lần vẫn lỗi form thì ghi lỗi và dừng mục đó; ghi ngôn ngữ FB trước → sau (đã đổi theo tên via hay giữ nguyên vì đã là tiếng Anh/tiếng Việt).
- Với mục lỗi: nêu rõ lỗi ở bước nào (proxy chết → không tạo profile; thiếu/sai định dạng sau khi bỏ nhãn; sai mật khẩu; người dùng bỏ qua xác minh; không lấy được tên…).
- **Tuyệt đối không in** password, 2FA secret, mã 2FA, email password, recovery mail password hay chuỗi notes trong báo cáo.

## 4. Quy tắc an toàn & dừng

- Chỉ chạy trên tài khoản/proxy của chính người dùng cung cấp.
- Proxy chết → **không tạo profile**, không thử proxy khác thay thế.
- Gặp xác minh con người → **dừng, thông báo, chờ người dùng** xác minh xong rồi mới đi tiếp; không tự lách CAPTCHA/checkpoint.
- Không lặp lại đăng nhập sai nhiều lần; không tự thử mật khẩu khác.
- Profile sau khi xong: **giữ nguyên đang mở** (không gọi `stop_profile`) trừ khi người dùng yêu cầu đóng.
- Nếu người dùng nhắn “bỏ qua”/“dừng” khi đang chờ xác minh → dừng mục hiện tại, giữ profile đã tạo (tên `user`), báo trạng thái, rồi tiếp tục mục kế tiếp nếu có.
