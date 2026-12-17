# /help — Hướng dẫn sử dụng skill MateLogin (mate-auto)

> File quy trình của skill `mate-auto` — khi người dùng gọi `/help`, agent **không gọi tool MCP nào**, chỉ trả lời trực tiếp bằng tiếng Việt, trình bày **dạng bảng + ví dụ ngắn**, dễ nhìn, dễ hiểu.

## Cách trả lời

- Không gọi tool, không đọc/in cấu hình hay API key.
- Nếu `/help` có tham số (vd `/help fbauto-day2`, `/help create-profile-fb`, `/help setting`): chỉ hiển thị phần chi tiết của lệnh đó (bảng Input / Ví dụ / Cách hoạt động / Lưu ý).
- Nếu `/help` không có tham số: hiển thị đầy đủ theo bố cục dưới đây.
- Dùng bảng Markdown gọn, cột ngắn, kèm code block cho ví dụ; tránh đoạn văn dài.

## Nội dung /help (không tham số)

### 1. Bắt đầu nhanh

| Bước | Việc làm |
|---|---|
| 1 | Mở app **MateLogin**, đăng nhập, tải engine trình duyệt và **giữ app đang mở** |
| 2 | Lần đầu dùng skill: nhắn **“áp dụng skill mate-auto”** (hoặc `@mate-auto`) — agent tự cài slash commands + tự nối MCP `matelogin-mcp` |
| 3 | Gõ slash cần dùng theo bảng bên dưới |

### 2. Danh sách lệnh

| Lệnh | Làm gì | Input |
|---|---|---|
| `/help` | Xem hướng dẫn này (dạng bảng) | Không cần (có thể `/help <tên-lệnh>`) |
| `/setting` | Đặt/cập nhật API key CloudSale (`keyproxy`) và API key ArgoLink tạo ảnh (`keyimage`), hoặc xem trạng thái | Form nhiều ô của OpenCode khi được hỏi — hiện tại **2 ô `keyproxy`, `keyimage`**: dán key vào ô tương ứng, để trống = giữ nguyên/xem trạng thái |
| `/open-profile` | Chỉ kiểm tra proxy rồi mở profile | Tên/id profile hoặc Facebook id (nhiều profile cách nhau dấu phẩy) |
| `/create-profile-fb` | Tạo profile + proxy + ghi notes + đăng nhập Facebook (2FA) + đổi tên theo tên thật + chuẩn hoá ngôn ngữ FB (nếu không phải Anh/Việt thì đổi theo tên via). Tạo profile **màn hình 1920x1080**; form đăng nhập lỗi giao diện → chờ 5s + reload tối đa 3 lần | `fb: ...` + `proxy: ...` (hoặc `no proxy` / `auto`), nhiều mục đánh số `1.`, `2.`… |
| `/del-profile` | Xoá profile (vào thùng rác) + tự tắt autoRenew proxy CloudSale | Tên/id profile hoặc Facebook id (nhiều profile cách nhau dấu phẩy) |
| `/post-wall` | AI tự chọn chủ đề/caption ngắn như người thật + tạo ảnh AI (ArgoLink Seedream 5.5) khớp nội dung + tự thay avatar/ảnh bìa nếu profile đang thiếu → đăng lên tường của chính profile; tự xoá file tạm sau khi xong | `profile: profileA` (có thể chỉ ghi tên/id); tuỳ chọn `topic`, `text`, `image`, `ratio`, `tone`, `dry-run` |
| `/fbauto-day1` | Nuôi Facebook Day 1: lướt feed nhẹ như người thật | Tên/id profile (nhiều profile cách nhau dấu phẩy) |
| `/fbauto-day2` | Nuôi Facebook Day 2: lướt feed + xem Reels | Tên/id profile (nhiều profile cách nhau dấu phẩy) |
| `/fbauto-full` | Nuôi Facebook Full: feed + Reels + tham gia nhóm | Tên/id profile (nhiều profile cách nhau dấu phẩy) |

### 3. So sánh nhanh các kiểu nuôi Facebook

| Tiêu chí | `/fbauto-day1` | `/fbauto-day2` | `/fbauto-full` |
|---|---|---|---|
| Thời lượng chu kỳ | Ngẫu nhiên 2–4 phút 30 giây | Ngẫu nhiên 5–8 phút | Ngẫu nhiên 8–15 phút |
| Lướt bài viết (feed) / Reels | 100% feed | 65% feed / 35% Reels | 65% feed / 35% Reels |
| Xem bài ảnh/video | 0–2 bài (15–50 giây/bài) | 3–5 bài (15–50 giây/bài) | Từ 7 bài trở lên (15–50 giây/bài) |
| Like/thả tim | 0–2 lần | 2–3 lần ở feed + 1–3 lần ở reel | 5–10 lần |
| Tham gia nhóm | — | — | 0–2 nhóm ở `facebook.com/groups/discover` |
| Chuyển reel | — | Nút icon mũi tên xuống (không scroll) | Nút icon mũi tên xuống (không scroll) |
| Thứ tự phase | — | Tuần tự A→B hoặc xen kẽ A↔B | Tuần tự A→B hoặc xen kẽ A↔B |
| Kết thúc | Tự tắt profile; gặp checkpoint thì giữ mở + báo | Tự tắt profile; gặp checkpoint thì giữ mở + báo | Tự tắt profile; gặp checkpoint thì giữ mở + báo |

### 4. Ví dụ nhanh

```text
/setting
→ nhập vào ô trả lời: keyproxy: <API_KEY>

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

Các giá trị `proxy:` được phép trong `/create-profile-fb`:

| Giá trị | Ý nghĩa |
|---|---|
| `http ip:port:user:pass` (hoặc `https` / `socks5`) | Dùng proxy có sẵn (`sock5` tự chuẩn hoá thành `socks5`) |
| `no proxy` | Không dùng proxy — kết nối trực tiếp |
| `auto` | Tự mua 1 proxy CloudSale “IPv4 Giá Rẻ” (ưu tiên **Viettel Dân Cư**), 1 ngày, HTTP, autoRenew bật; cần `keyproxy` |

### 5. Mẹo & lưu ý

| Chủ đề | Nội dung |
|---|---|
| Nhiều profile | Ngăn cách bằng dấu phẩy `,`: `/fbauto-*` chạy song song tối đa **3 luồng** (nhiều hơn thì chia đợt); `/open-profile` mở cùng lúc; `/del-profile` xoá tất cả profile khớp |
| Nhập key bảo mật | Gọi `/setting` rồi nhập key vào **form nhiều ô của OpenCode** (hiện tại 2 ô: `keyproxy` CloudSale, `keyimage` ArgoLink) — không gõ key vào chat; key chỉ lưu ở `config/settings.json`, không in ra chat, không đưa lên git |
| Tạo ảnh AI (`/post-wall`) | Cần `keyimage` (API key ArgoLink — lấy tại argolink.io/app/keys). AI tự chọn chủ đề + viết caption ngắn như người thật + tự tạo ảnh Seedream 5.5 (~$0.01/ảnh 1k) khớp nội dung rồi đăng lên tường của chính profile; có `dry-run` để xem trước chủ đề/caption + prompt ảnh không tốn phí. **Ảnh ArgoLink luôn được re-save thành PNG sạch metadata (strip C2PA `caBX`/`tEXt`) trước khi upload** — ảnh còn C2PA làm Facebook tự khóa nhãn AI ở trạng thái bật |
| Dọn file tạm sau khi xong | Mọi ảnh/tệp tạm do skill tạo hoặc tải về (ảnh AI `/post-wall`, bản sạch metadata, txt caption, avatar/cover tải về, bản copy trong `mcp-uploads`…) được **tự xoá khỏi máy khi tác vụ kết thúc** (thành công hay lỗi) để đỡ nặng máy; chỉ xoá file do agent tạo, **không xoá file gốc người dùng cung cấp** hay file không liên quan |
| Avatar & ảnh bìa tự động | `/post-wall` tự kiểm tra hồ sơ: nếu chưa có avatar → lấy ảnh người thật AI từ `thispersondoesnotexist.com/random-person.jpeg`; nếu chưa có ảnh bìa → lấy ảnh từ `picsum.photos/851/315`; upload rồi xoá file tạm sau khi xong. Đã có đủ thì không đổi |
| Danh nghĩa Page vs trang cá nhân | `/fbauto-day*` và `/post-wall` luôn làm việc dưới danh nghĩa **trang cá nhân** (trùng tên profile). Nếu đang ở Page (menu trái có “Bảng điều khiển cho người sáng tạo/Trình quản lý quảng cáo…”, tên góc phải khác tên profile) → mở menu tài khoản góc phải trên → chọn trang cá nhân trùng tên profile (hoặc “Xem tất cả trang cá nhân”) → xác nhận. Không chuyển được → báo lỗi, giữ profile mở, dừng; không lướt/đăng dưới danh nghĩa Page |
| Proxy tự đổi IP khi die | Mỗi lần mở profile: kiểm tra proxy tối đa 3 lần; cả 3 lần die → gọi CloudSale `check-replace-ip` đổi IP gốc miễn phí (15 phút/lần/con, proxy giữ nguyên); vẫn die/thiếu `keyproxy` → báo lỗi, **không mở profile** |
| Tab treo logo / lag | Tự đóng tab cũ + mở tab Facebook mới, tối đa 3 lần; vẫn lỗi → báo lỗi và **giữ profile mở** |
| Kết thúc `/fbauto-*` | Hết giờ → tự tắt profile (`stop_profile`). Nếu gặp **checkpoint/xác minh** → dừng, thông báo và **giữ profile mở** để bạn tự kiểm tra |
| Trước khi lướt | F5/tải lại trang chủ + bấm nút Home 1 lần rồi mới bắt đầu tính giờ |
| Bảng câu hỏi khi vào nhóm | `/fbauto-full` chỉ bấm “Tham gia”/“Join”; nếu hiện bảng câu hỏi thì **tắt đi, không trả lời** |
| An toàn | Không comment/share/đăng bài; không like/comment trong lúc đang xem bài ảnh/video; không like quá giới hạn; không in mật khẩu/2FA/notes/API key |
| Lỗi thường gặp | Chưa có `keyproxy` → gọi `/setting`; MCP chưa kết nối → nhắn “áp dụng skill mate-auto”; profile không tìm thấy → kiểm tra tên/id hoặc gõ rõ hơn |

### 6. Chi tiết từng lệnh (khi `/help <tên-lệnh>`)

#### `/setting`
| Mục | Nội dung |
|---|---|
| Mục đích | Lưu cấu hình skill (API key CloudSale `keyproxy`), hoặc xem trạng thái |
| Input | Form nhiều ô của OpenCode (`question`): hiện tại **2 ô `keyproxy` (CloudSale) và `keyimage` (ArgoLink)** — dán key vào ô tương ứng (sau này thêm ô cho khoá khác); vẫn hỗ trợ truyền nhanh `khoá: giá trị` sau `/setting` |
| Để trống | Ô để trống/chọn “Để trống — giữ nguyên” → giữ key cũ; tất cả ô trống/hủy → chỉ xem trạng thái: từng key đã đặt chưa (che dạng `2a90…3bb4`), tên khoá khác |
| Kết quả | Báo đã lưu (key che) + kiểm tra; không in key |

#### `/open-profile`
| Mục | Nội dung |
|---|---|
| Mục đích | Kiểm tra proxy rồi mở profile — không mở Facebook, không đăng nhập, không đóng/sửa gì |
| Input | `profileA` hoặc `profileA, profileB` (tên profile / id profile / Facebook id trong notes) |
| Kiểm tra proxy | `check_proxies` tối đa 3 lần; cả 3 lần die → CloudSale `check-replace-ip` (đổi IP gốc, proxy giữ nguyên); vẫn die → không mở, báo lỗi |
| Nhiều profile | Kiểm tra từng profile rồi mở đồng thời các profile hợp lệ |

#### `/create-profile-fb`
| Mục | Nội dung |
|---|---|
| Input mỗi mục | `fb: user\|pass\|2FA\|email\|pass_email\|recovery_mail` (3 trường cuối tuỳ chọn; nhãn thừa như `15k` tự bỏ; secret 2FA tự bỏ khoảng trắng) + `proxy: ...` |
| Proxy | `http ip:port:user:pass` / `https` / `socks5` \| `no proxy` \| `auto` (mua CloudSale IPv4 Giá Rẻ ưu tiên Viettel Dân Cư, 1 ngày, HTTP, autoRenew=true) |
| Quy trình | Kiểm tra proxy (3 lần die → đổi IP gốc) → tạo profile tên `user` với **màn hình 1920x1080** (`fingerprint:{screen:"1920x1080"}`), lưu notes → mở Facebook → kiểm tra form đăng nhập chuẩn (lỗi giao diện → chờ 5s + reload tối đa 3 lần; vẫn lỗi → dừng mục, giữ profile mở) → điền user/pass → xử lý xác minh (nhờ bạn nếu cần) → 2FA bằng mã từ `api2fa.com/api/<secret>` → lấy tên thật ở `facebook.com/me` → đổi tên profile → chuẩn hoá ngôn ngữ Facebook |
| Màn hình | **Bắt buộc 1920x1080** ngay khi tạo profile (`create_profile(..., fingerprint:{screen:"1920x1080"})`); fingerprint chỉ chọn được lúc tạo, không đổi sau; xác nhận lại bằng `get_profile` |
| Lỗi form đăng nhập | Nếu trang đăng nhập Facebook lỗi giao diện/chưa hiện form chuẩn (thiếu ô email/mật khẩu, trang trắng, layout vỡ, loading mãi…) → chờ **5 giây** rồi reload, lặp **tối đa 3 lần**; sau 3 lần vẫn lỗi → ghi lỗi, dừng mục đó, giữ profile mở, không điền bừa/thử mật khẩu |
| Passkey | Nếu Facebook yêu cầu xác minh passkey (`/auth_platform/passkey/...`) → **tự cancle/hủy passkey** (Hủy/Cancel/X hoặc `Escape`) → bấm **“Thử cách khác”** → nếu có lựa chọn **nhập 2FA/ứng dụng xác thực/mã 6 chữ số** thì bấm vào và nhập mã (nếu có secret); nếu **không có lựa chọn 2FA** thì giữ nguyên màn hình đó, thông báo người dùng và chờ, không stop profile |
| Ngôn ngữ Facebook | Nếu ngôn ngữ FB không phải tiếng Anh hay tiếng Việt → vào `https://www.facebook.com/settings/?tab=language` → chọn ngôn ngữ tài khoản → đổi theo tên via: tên Việt → **Tiếng Việt**, tên không phải tiếng Việt → **English (US)** → Lưu → xác nhận giao diện. Đã là tiếng Anh/tiếng Việt thì giữ nguyên |
| Nhiều mục | Đánh số `1.`, `2.`, … mỗi mục một profile; xử lý lần lượt |
| Lưu ý | Gặp xác minh người thật/checkpoint → thông báo và chờ bạn xác minh xong rồi tiếp tục; không in mật khẩu/2FA/notes |
| Hộp thoại Chrome & popup | Chrome hỏi lưu mật khẩu → tự bấm **Save/Lưu**; Chrome xin quyền hiển thị thông báo của `facebook.com` → tự bấm **Allow/Cho phép/Đồng ý**; popup thông báo giữa màn hình hoặc màn hình xám/modal có nút đóng → tự **Đóng/X/OK/Lúc khác/Quay lại Facebook** để tắt (trừ hộp thoại CAPTCHA/xác minh bảo mật phải nhờ bạn); không bấm Đăng xuất/Xoá/Hủy |

#### `/del-profile`
| Mục | Nội dung |
|---|---|
| Input | `profileA` hoặc `profileA, profileB` (tên/id/Facebook id) |
| Quy trình | Resolve profile → nếu đang chạy thì tắt → tìm proxy của profile → tìm đơn CloudSale khớp `ip:port` → tắt `autoRenew` (`autoRenew:false`) nếu đang bật → `delete_profile` (đưa vào **thùng rác**, khôi phục được) |
| Báo cáo | Từng token: profile, proxy, đơn CloudSale, autoRenew trước→sau, kết quả xoá, lỗi (không in key/mật khẩu) |

#### `/post-wall`
| Mục | Nội dung |
|---|---|
| Mục đích | AI tự chọn chủ đề + viết caption ngắn như người thật + tạo ảnh ArgoLink (Seedream 5.5) khớp nội dung + tự thay avatar/ảnh bìa nếu profile đang thiếu → đăng lên tường Facebook của chính profile |
| Input bắt buộc | `profile: profileA` (nhiều profile cách `,` → mỗi via 1 bài riêng; có thể chỉ ghi mỗi tên/id profile) |
| Input tuỳ chọn | `topic: ...` (bỏ trống → AI tự chọn chủ đề đời thường hợp lý); `text: ...` (bỏ trống → AI tự viết caption ngắn 1–3 câu, 0–2 hashtag/emoji nhẹ); `image: auto` (mặc định — AI tạo ảnh) / đường dẫn file / URL; `ratio: 1:1` (mặc định), `4:3`, `3:4`, `16:9`, `9:16`…; `tone: ...`; `language: vietnamese` (mặc định `vietnamese`; nhận `english`, `french`…); `dry-run` (chỉ in chủ đề/caption + prompt ảnh, không gọi API/không đăng) |
| Avatar / ảnh bìa | Chỉ thay khi đang thiếu: avatar ← `https://thispersondoesnotexist.com/random-person.jpeg`; ảnh bìa ← `https://picsum.photos/851/315`; upload qua `upload_file` rồi Save; đã có đủ thì giữ nguyên; lỗi không chặn đăng bài |
| Tạo ảnh | Cần `keyimage` (ArgoLink) trong `/setting`; `POST https://argolink.io/v1/images/generations`, model `seedream-5.5`, `resolution: 1k` (~$0.01/ảnh), ảnh không chữ/logo, khớp caption. **Luôn tạo bản PNG sạch metadata** (strip C2PA `caBX`/`tEXt`, lossless) từ ảnh ArgoLink để upload; ảnh còn C2PA khiến Facebook tự khóa nhãn AI ở trạng thái bật + reset đối tượng/caption sau upload |
| Chế độ & nhãn AI | Trong dialog soạn bài: đặt đối tượng **Công khai/Public** (không để Bạn bè) và **tắt nhãn AI** (“Nhãn AI đang tắt”/“AI label off”); tuyệt đối không bật nhãn AI. **Sau khi upload ảnh, Facebook có thể reset về Bạn bè / xóa caption / bật khóa “Nhãn AI đang bật”** → phải kiểm tra và đặt lại **Công khai + “Nhãn AI đang tắt” + gõ lại caption**; nếu nhãn AI bị khóa bật (hộp “Gắn nhãn nội dung”, công tắc `disabled`) → gỡ ảnh, upload bản sạch metadata; vẫn bị khóa → dừng báo lỗi, không đăng. Sau khi đăng kiểm tra lại bài Công khai + không nhãn “Nội dung AI” (nếu Facebook tự gắn thì ghi rõ trong báo cáo) |
| Đăng bài | Kiểm tra proxy → mở profile → **kiểm tra danh nghĩa: nếu đang ở Page thì chuyển về trang cá nhân trùng tên profile** → vào `facebook.com/me` kiểm tra/thay avatar + bìa nếu thiếu → về trang chủ mở hộp soạn bài (“Bạn đang nghĩ gì?”/“What's on your mind?”/“Quoi de neuf ?”) → gõ caption → `upload_file` **bản ảnh sạch metadata** → **kiểm tra/đặt lại Công khai + nhãn AI tắt + caption** → kiểm tra preview → bấm “Đăng”/“Post”/“Publier” → vào `facebook.com/me` xác nhận bài mới |
| Kết thúc | Thành công → tự tắt profile; checkpoint/lỗi chưa xác nhận → giữ profile mở + báo; thiếu `keyimage` → báo lỗi, không đăng. **Sau khi xong (kể cả khi dừng do lỗi) → tự xoá mọi file tạm trên máy** (ảnh ArgoLink gốc, bản sạch metadata, txt caption, bản copy `mcp-uploads`, avatar/cover tải về); không xoá file gốc người dùng cung cấp |

#### `/fbauto-day1` · `/fbauto-day2` · `/fbauto-full`
| Mục | Nội dung |
|---|---|
| Input | `profileA` hoặc nhiều profile cách nhau dấu phẩy → chạy song song tối đa 3 luồng (hơn 3 chia đợt) |
| Trước khi lướt | Kiểm tra proxy trước khi mở → F5/tải lại trang chủ + bấm nút Home 1 lần → mới tính giờ |
| Thời lượng | day1: 2–4 phút 30 giây · day2: 5–8 phút · full: 8–15 phút (đều ngẫu nhiên, mỗi luồng riêng) |
| Xem bài ảnh/video | day1: 0–2 · day2: 3–5 · full: từ 7 trở lên; mỗi bài xem 15–50 giây |
| Reels | day2/full: 35% thời gian ở `facebook.com/reel/?s=tab`, mỗi reel 5–30 giây, chuyển reel bằng **nút icon mũi tên xuống** (không scroll); có thể tuần tự hoặc xen kẽ với feed |
| Like/thả tim | day1: 0–2 · day2: 2–3 ở feed + 1–3 ở reel · full: 5–10 trong chu kỳ |
| Nhóm | Chỉ `/fbauto-full`: 0–2 nhóm ở `facebook.com/groups/discover`; gặp bảng câu hỏi thì tắt ngay, không trả lời |
| Kết thúc | Tự tắt profile khi xong; gặp checkpoint/xác minh → thông báo và giữ profile mở; lỗi tab treo quá 3 lần → giữ profile mở + báo |

> Ghi chú: `/help` chỉ hiển thị hướng dẫn — không thực hiện hành động nào trên profile hay CloudSale.
