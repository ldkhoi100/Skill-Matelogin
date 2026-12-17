# /help — Hướng dẫn sử dụng skill MateLogin (mate-auto)

> Khi người dùng gọi `/help`: **không gọi tool MCP, không đọc/in cấu hình hay API key**; trả lời trực tiếp bằng tiếng Việt, dạng bảng gọn + ví dụ ngắn. Có tham số (`/help fbauto-day2`, `/help create-profile-fb`, `/help setting`…) → chỉ hiện phần chi tiết lệnh đó; không tham số → hiện đầy đủ theo bố cục dưới đây.

## 1. Bắt đầu nhanh

| Bước | Việc làm |
|---|---|
| 1 | Mở app **MateLogin**, đăng nhập, tải engine trình duyệt và **giữ app đang mở** |
| 2 | Lần đầu dùng skill: nhắn **“áp dụng skill mate-auto”** / `@mate-auto` — agent tự cài slash commands + nối MCP `matelogin-mcp` |
| 3 | Gõ slash cần dùng theo bảng dưới |

## 2. Danh sách lệnh

| Lệnh | Làm gì | Input |
|---|---|---|
| `/help` | Xem hướng dẫn này | Không cần (có thể `/help <tên-lệnh>`) |
| `/setting` | Đặt/cập nhật `keyproxy` (CloudSale), `keyimage` (ArgoLink) hoặc xem trạng thái | Form 2 ô `keyproxy`, `keyimage`: dán key vào ô tương ứng; để trống = giữ nguyên |
| `/open-profile` | Chỉ kiểm tra proxy rồi mở profile | Tên/id profile hoặc Facebook id (nhiều profile cách `,`) |
| `/create-profile-fb` | Tạo profile **màn hình 1920x1080** + proxy + notes + đăng nhập Facebook (2FA) + đổi tên theo tên thật + chuẩn hoá ngôn ngữ FB; tự bấm Save/Allow & đóng popup; form đăng nhập lỗi → chờ 5s + reload tối đa 3 lần; passkey → hủy → “Thử cách khác” → nhập 2FA nếu có (không có thì giữ màn hình + báo) | `fb: ...` + `proxy: ...` (`http/https/socks5`, `no proxy`, `auto`), nhiều mục đánh số `1.`, `2.`… |
| `/del-profile` | Xoá profile (vào thùng rác) + tắt autoRenew proxy CloudSale | Tên/id profile hoặc Facebook id (nhiều profile cách `,`) |
| `/post-wall` | AI tự chọn chủ đề/caption **2–3 đoạn văn** như người thật + tạo ảnh AI ArgoLink Seedream 5.5 + thay avatar/cover nếu thiếu (upload trực tiếp, không mở file dialog Windows) → **upload ảnh trước → kiểm tra/đặt lại Công khai + tắt nhãn AI → viết caption sau vào ô đang hiển thị → chụp xác nhận → đăng** lên tường chính profile; tự xoá file tạm sau khi xong | `profile: profileA` (có thể chỉ ghi tên/id); tuỳ chọn `topic`, `text`, `image`, `ratio`, `tone`, `language`, `dry-run` |
| `/fbauto-day1` | Nuôi Day 1: lướt feed nhẹ như người thật | Tên/id profile (nhiều profile cách `,`) |
| `/fbauto-day2` | Nuôi Day 2: lướt feed + xem Reels | Tên/id profile (nhiều profile cách `,`) |
| `/fbauto-full` | Nuôi Full: feed + Reels + tham gia nhóm | Tên/id profile (nhiều profile cách `,`) |

## 3. So sánh nhanh `/fbauto-*`

| Tiêu chí | `/fbauto-day1` | `/fbauto-day2` | `/fbauto-full` |
|---|---|---|---|
| Chu kỳ ngẫu nhiên | 2–4 phút 30 giây | 5–8 phút | 8–15 phút |
| Feed / Reels | 100% feed | 65% feed / 35% Reels | 65% feed / 35% Reels |
| Xem bài ảnh/video | 0–2 bài (15–50s/bài) | 3–5 bài (15–50s/bài) | Từ 7 bài trở lên (15–50s/bài) |
| Like/thả tim | 0–2 lần | 2–3 lần ở feed + 1–3 lần ở reel | 5–10 lần |
| Tham gia nhóm | — | — | 0–2 nhóm ở `facebook.com/groups/discover`; gặp bảng câu hỏi thì tắt, không trả lời |
| Chuyển reel | — | Nút icon mũi tên xuống (không scroll) | Nút icon mũi tên xuống (không scroll) |
| Thứ tự phase | — | Tuần tự A→B hoặc xen kẽ A↔B | Tuần tự A→B hoặc xen kẽ A↔B |
| Kết thúc | Tự tắt profile; checkpoint/lỗi → giữ mở + báo | Tự tắt profile; checkpoint/lỗi → giữ mở + báo | Tự tắt profile; checkpoint/lỗi → giữ mở + báo |

## 4. Ví dụ nhanh

```text
/setting
→ nhập key vào ô trả lời (hoặc để trống giữ nguyên)

/open-profile: profileA, profileB
/del-profile: profileA, profileB

/post-wall:
profile: profileA
topic: Buổi sáng uống cà phê ở quán quen, thấy yên bình

/create-profile-fb:
1.
fb: user|pass|2FA|email|pass_email|recovery_mail
proxy: http ip:port:user:pass
2.
fb: user2|pass2|2FA2
proxy: auto

/fbauto-day1: profileA, profileB
/fbauto-day2: profileA
/fbauto-full: profileA, profileB, profileC
```

| Giá trị `proxy:` trong `/create-profile-fb` | Ý nghĩa |
|---|---|
| `http ip:port:user:pass` (hoặc `https`/`socks5`) | Proxy có sẵn (`sock5` → `socks5`) |
| `no proxy` | Kết nối trực tiếp |
| `auto` | Mua 1 proxy CloudSale “IPv4 Giá Rẻ” (ưu tiên Viettel Dân Cư), 1 ngày, HTTP, autoRenew bật; cần `keyproxy` |

## 5. Mẹo & lưu ý

| Chủ đề | Nội dung |
|---|---|
| Nhiều profile | Ngăn cách bằng `,`: `/fbauto-*` chạy song song tối đa **3 luồng** (hơn 3 chia đợt); `/open-profile` mở cùng lúc; `/del-profile` xoá tất cả profile khớp |
| Nhập key bảo mật | Gọi `/setting` → dán key vào form 2 ô (không gõ vào chat); key lưu ở `config/settings.json`, không in ra chat/không đưa lên git |
| Tạo ảnh AI (`/post-wall`) | Cần `keyimage` (ArgoLink — argolink.io/app/keys). Ảnh ArgoLink luôn được re-save thành **PNG sạch metadata (strip C2PA `caBX`/`tEXt`)** trước khi upload; ảnh còn C2PA làm Facebook tự khóa nhãn AI bật + reset đối tượng/caption. Có `dry-run` để xem trước, không tốn phí |
| Dọn file tạm | Mọi ảnh/tệp agent tạo hoặc tải về (ảnh AI, bản sạch metadata, txt caption, avatar/cover, bản copy `mcp-uploads`…) được **tự xoá khi tác vụ kết thúc** (thành công hay lỗi); chỉ xoá file do agent tạo, **không xoá file gốc người dùng cung cấp** |
| Avatar & ảnh bìa | `/post-wall` chỉ thay khi thiếu: avatar ← `thispersondoesnotexist.com/random-person.jpeg`; bìa ← `picsum.photos/851/315`; upload rồi xoá file tạm |
| Danh nghĩa Page vs cá nhân | `/fbauto-*` và `/post-wall` luôn làm việc dưới danh nghĩa **trang cá nhân trùng tên profile**. Nếu đang ở Page (menu quản trị Page, tên góc phải khác profile) → menu tài khoản góc phải trên → chọn trang cá nhân (hoặc “Xem tất cả trang cá nhân”); không chuyển được → báo lỗi, giữ profile mở, dừng |
| Proxy die | Kiểm tra proxy tối đa 3 lần; cả 3 die → CloudSale `check-replace-ip` đổi IP gốc miễn phí (15 phút/lần/con, proxy giữ nguyên); vẫn die/thiếu `keyproxy` → báo lỗi, **không mở profile** |
| Tab treo logo/lag | Đóng tab cũ + mở tab Facebook mới, tối đa 3 lần; vẫn lỗi → báo lỗi, **giữ profile mở** |
| Trước khi lướt | F5/tải lại trang chủ + bấm nút Home 1 lần rồi mới tính giờ |
| An toàn | Không comment/share/đăng bài; không like/comment khi đang xem bài ảnh/video; không vượt quá giới hạn like; không in mật khẩu/2FA/notes/API key |
| Lỗi thường gặp | Chưa có key → `/setting`; MCP chưa nối → “áp dụng skill mate-auto”; không tìm thấy profile → kiểm tra tên/id |

## 6. Chi tiết từng lệnh (khi `/help <tên-lệnh>`)

### `/setting`

| Mục | Nội dung |
|---|---|
| Mục đích | Lưu cấu hình (`keyproxy`, `keyimage`) hoặc xem trạng thái |
| Input | Form `question` 2 ô `keyproxy` (CloudSale), `keyimage` (ArgoLink); hỗ trợ truyền nhanh `khoá: giá trị` sau `/setting` |
| Để trống | Giữ key cũ; tất cả trống/hủy → chỉ xem trạng thái (key che `4 đầu…4 cuối`) |
| Kết quả | Báo đã lưu (key che) + kiểm tra; không in key |

### `/open-profile`

| Mục | Nội dung |
|---|---|
| Mục đích | Kiểm tra proxy rồi mở profile — không mở Facebook, không đăng nhập, không đóng/sửa gì |
| Input | `profileA` hoặc `profileA, profileB` (tên/id profile / Facebook id trong notes) |
| Kiểm tra proxy | `check_proxies` tối đa 3 lần; cả 3 die → CloudSale `check-replace-ip` (đổi IP gốc, proxy giữ nguyên); vẫn die → không mở, báo lỗi |
| Nhiều profile | Kiểm tra từng profile rồi mở đồng thời các profile hợp lệ |

### `/create-profile-fb`

| Mục | Nội dung |
|---|---|
| Input mỗi mục | `fb: user\|pass\|2FA\|email\|pass_email\|recovery_mail` (3 trường cuối tuỳ chọn; bỏ nhãn thừa; secret 2FA bỏ khoảng trắng) + `proxy: ...` |
| Proxy | `http ip:port:user:pass` / `https` / `socks5` \| `no proxy` \| `auto` (CloudSale IPv4 Giá Rẻ ưu tiên Viettel Dân Cư, 1 ngày, HTTP, autoRenew=true) |
| Quy trình | Kiểm tra proxy (3 lần die → đổi IP gốc) → tạo profile tên `user`, **màn hình 1920x1080** (`fingerprint:{screen:"1920x1080"}`), lưu notes → mở Facebook → kiểm tra form chuẩn (lỗi giao diện → chờ 5s + reload tối đa 3 lần; vẫn lỗi → dừng mục, giữ profile mở) → điền user/pass → xác minh → 2FA bằng `api2fa.com/api/<secret>` → lấy tên thật ở `facebook.com/me` → đổi tên profile → chuẩn hoá ngôn ngữ FB |
| Màn hình | **Bắt buộc 1920x1080** lúc tạo (`create_profile(..., fingerprint:{screen:"1920x1080"})`); fingerprint chỉ chọn lúc tạo, không đổi sau; xác nhận qua `get_profile` |
| Hộp thoại Chrome & popup | Chrome hỏi lưu mật khẩu → tự bấm **Save/Lưu**; Chrome xin quyền thông báo của `facebook.com` → tự bấm **Allow/Cho phép/Đồng ý**; popup giữa màn hình hoặc màn hình xám/modal có nút đóng → tự đóng bằng **Đóng/X/OK/Lúc khác/Quay lại Facebook** (trừ hộp thoại CAPTCHA/xác minh bảo mật phải nhờ bạn); không bấm Đăng xuất/Xoá/Hủy |
| Passkey | Gặp `/auth_platform/passkey/...` → **tự hủy passkey** (Hủy/Cancel/X hoặc `Escape`) → bấm **“Thử cách khác”** → nếu có lựa chọn **nhập 2FA/ứng dụng xác thực/mã 6 chữ số** thì bấm vào (nhập mã nếu có secret); nếu **không có lựa chọn 2FA** → giữ nguyên màn hình, thông báo người dùng và chờ, không stop profile |
| Ngôn ngữ Facebook | Nếu ngôn ngữ FB không phải tiếng Anh hay tiếng Việt → vào `https://www.facebook.com/settings/?tab=language` → chọn ngôn ngữ tài khoản → đổi theo tên via: tên Việt → **Tiếng Việt**, tên không phải tiếng Việt → **English (US)** → Lưu → xác nhận giao diện. Đã là tiếng Anh/tiếng Việt thì giữ nguyên |
| Nhiều mục | Đánh số `1.`, `2.`… mỗi mục một profile; xử lý lần lượt |
| Lưu ý | Gặp xác minh người thật/CAPTCHA/checkpoint → thông báo, chờ bạn xử lý xong rồi tiếp tục; không in mật khẩu/2FA/notes |

### `/del-profile`

| Mục | Nội dung |
|---|---|
| Input | `profileA` hoặc `profileA, profileB` (tên/id/Facebook id) |
| Quy trình | Resolve → nếu đang chạy thì tắt → tìm proxy của profile → tìm đơn CloudSale khớp `ip:port` → tắt `autoRenew` (`false`) nếu đang bật → `delete_profile` (đưa vào **thùng rác**, khôi phục được) |
| Báo cáo | Từng token: profile, proxy, đơn CloudSale, autoRenew trước→sau, kết quả xoá, lỗi (không in key/mật khẩu) |

### `/post-wall`

| Mục | Nội dung |
|---|---|
| Mục đích | AI chọn chủ đề + viết caption **2–3 đoạn văn** như người thật + tạo ảnh ArgoLink Seedream 5.5 + thay avatar/cover nếu thiếu → đăng lên tường chính profile |
| Input | `profile` (bắt buộc; nhiều profile cách `,`); tuỳ chọn `topic`, `text`, `image` (`auto`/path/URL), `ratio` (mặc định `1:1`), `tone`, `language` (mặc định `vietnamese`), `dry-run` |
| Avatar / ảnh bìa | Chỉ thay khi thiếu (kể cả avatar mặc định trống): avatar ← `thispersondoesnotexist.com/random-person.jpeg`; bìa ← `picsum.photos/851/315`; upload trực tiếp qua input ẩn (không bấm nút mở file dialog Windows; nếu lỡ mở thì đóng ngay) → Save; đã đủ giữ nguyên; lỗi không chặn đăng bài |
| Tạo ảnh | Cần `keyimage`; `POST https://argolink.io/v1/images/generations`, model `seedream-5.5`, `resolution: 1k` (~$0.01/ảnh), không chữ/logo, khớp caption. **Luôn tạo bản PNG sạch metadata** (strip C2PA `caBX`/`tEXt`, lossless) để upload; ảnh còn C2PA làm Facebook tự khóa nhãn AI bật + reset đối tượng/caption |
| Chế độ & nhãn AI | **Thứ tự bắt buộc:** upload ảnh trước → kiểm tra/đặt lại **Công khai/Public** + **“Nhãn AI đang tắt”** → viết caption sau vào ô đang hiển thị → chụp xác nhận → đăng. Tuyệt đối không bật nhãn AI. Sau upload Facebook thường reset về Bạn bè/xoá caption/bật khóa nhãn AI → đặt lại Công khai + nhãn AI tắt; nếu nhãn AI bị khóa bật (hộp “Gắn nhãn nội dung”, công tắc `disabled`) → gỡ ảnh, upload bản sạch metadata; vẫn khóa → dừng báo lỗi, không đăng. Sau đăng kiểm tra bài Công khai + không nhãn “Nội dung AI” (nếu FB tự gắn → ghi rõ báo cáo) |
| Đăng bài | Kiểm tra proxy → mở profile → chuyển khỏi Page nếu cần → `facebook.com/me` kiểm tra/thay avatar+bìa nếu thiếu → trang chủ mở composer → **upload_file bản sạch trước** (trực tiếp, không mở file dialog) → **đặt lại Công khai + nhãn AI tắt** → **gõ caption 2–3 đoạn vào ô đang hiển thị** → chụp xác nhận → bấm Đăng → vào `facebook.com/me` xác nhận bài mới |
| Kết thúc | Thành công → tự tắt profile; checkpoint/lỗi chưa xác nhận → giữ profile mở + báo; thiếu `keyimage` → báo lỗi, không đăng. **Sau khi xong (kể cả lỗi) → tự xoá mọi file tạm trên máy** (ảnh gốc, bản sạch, txt caption, bản copy `mcp-uploads`, avatar/cover); không xoá file gốc người dùng cung cấp |

### `/fbauto-day1` · `/fbauto-day2` · `/fbauto-full`

| Mục | Nội dung |
|---|---|
| Input | `profileA` hoặc nhiều profile cách `,` → chạy song song tối đa 3 luồng (hơn 3 chia đợt) |
| Trước khi lướt | Kiểm tra proxy trước khi mở → F5/tải lại trang chủ + bấm nút Home 1 lần → mới tính giờ |
| Thời lượng | day1: 2–4 phút 30 giây · day2: 5–8 phút · full: 8–15 phút (ngẫu nhiên, mỗi luồng riêng) |
| Xem bài ảnh/video | day1: 0–2 · day2: 3–5 · full: từ 7 trở lên; mỗi bài 15–50 giây |
| Reels | day2/full: 35% thời gian ở `facebook.com/reel/?s=tab`, mỗi reel 5–30 giây, chuyển reel bằng **nút icon mũi tên xuống** (không scroll); tuần tự hoặc xen kẽ với feed |
| Like/thả tim | day1: 0–2 · day2: 2–3 ở feed + 1–3 ở reel · full: 5–10 trong chu kỳ |
| Nhóm | Chỉ `/fbauto-full`: 0–2 nhóm ở `facebook.com/groups/discover`; gặp bảng câu hỏi thì tắt ngay, không trả lời |
| Kết thúc | Tự tắt profile khi xong; checkpoint/xác minh hoặc tab treo quá 3 lần → thông báo, giữ profile mở |

> `/help` chỉ hiển thị hướng dẫn — không thực hiện hành động nào trên profile hay CloudSale.
