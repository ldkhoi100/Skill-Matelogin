# /post-wall — Tự tạo nội dung + ảnh (ArgoLink) và đăng lên tường của chính profile

> File quy trình của skill `mate-auto` — agent phải nạp [../SKILL.md](../SKILL.md) trước (checklist MCP/MateLogin, quy tắc bảo mật, proxy trước khi mở, cách chờ trong Code Mode).

Tự động: nhận yêu cầu → **AI tự viết caption** + **AI tự tạo ảnh bằng API ArgoLink (Seedream 5.5)** khớp với caption → mở profile → kiểm tra proxy → đăng bài (chữ + ảnh) lên tường của chính profile đó → xác nhận bài đã đăng → báo cáo → tự tắt profile (trừ checkpoint/lỗi thì giữ mở).

## 1. Input

Dạng dòng `khoá: giá trị` (có thể viết ngắn gọn):

| Khoá | Bắt buộc | Ý nghĩa |
|---|---|---|
| `profile` | ✅ | Tên profile / id profile / Facebook id trong notes. Nhiều profile cách nhau bằng dấu phẩy `,` → mỗi profile một bài riêng (caption + ảnh khác nhau đôi chút để không trùng nội dung) |
| `topic` | ✅ (nếu không có `text`) | Chủ đề / ý chính của bài viết |
| `text` | ❌ | Caption người dùng đã viết sẵn; bỏ trống → **AI tự viết** từ `topic` (+ ảnh nếu có) |
| `tone` | ❌ | Giọng điệu; mặc định: gần gũi, tích cực, tự nhiên (đúng vai via cá nhân) |
| `image` | ❌ | `auto` (mặc định) → **AI tự tạo ảnh bằng ArgoLink**; hoặc đường dẫn file ảnh local / URL ảnh có sẵn |
| `ratio` | ❌ | Tỷ lệ ảnh AI: `1:1` (mặc định), `4:3`, `3:4`, `16:9`, `9:16`, `3:2`, `2:3`… (hợp lệ với Seedream 5.5) |
| `lang` | ❌ | Ngôn ngữ caption; mặc định tiếng Việt (hoặc theo `text`/`topic`) |
| `dry-run` | ❌ | Chỉ in caption + prompt ảnh dự kiến, **không gọi ArgoLink, không mở/đăng** |

Ví dụ tối giản (AI tự làm hết chữ + ảnh):

```text
/post-wall:
profile: profileA
topic: Buổi sáng uống cà phê ở quán quen, thấy yên bình
```

Thiếu `profile`, hoặc thiếu cả `topic` lẫn `text` → hỏi lại ngắn gọn (có thể mở form `question`), không tự bịa.

## 2. Tạo nội dung (caption) — AI tự viết

- Nếu `text:` có sẵn: dùng làm caption (chỉ sửa chính tả/xuống dòng nhẹ nếu cần; giữ nguyên ý & từ ngữ chính).
- Nếu không có `text:`: AI viết caption từ `topic` và `tone` (và ảnh nếu người dùng đưa ảnh thật) theo công thức:
  - Câu mở đầu ngắn tạo cảm xúc/tò mò (1 dòng).
  - 2–4 đoạn ngắn (mỗi đoạn 1–2 câu), xuống dòng thoáng, giọng cá nhân gần gũi, không bán hàng gắt, không phóng đại/không tuyên bố sai sự thật.
  - 1 CTA nhẹ (“Bạn thấy sao?”, “Ghé thử nhé…”) nếu hợp chủ đề.
  - 2–4 hashtag liên quan ở cuối; emoji vừa phải (≤ 3); không viết hoa toàn bộ, không spam link.
  - Ngôn ngữ theo `lang`/`text`/`topic` (mặc định tiếng Việt); độ dài ~3–6 dòng, dễ đọc.
- Nhiều profile: mỗi profile một caption khác nhau (khác hook/cách diễn đạt/hashtag), cùng chủ đề.
- Nếu người dùng đưa ảnh thật (`image: path/URL`): **AI xem ảnh trước** (đọc file ảnh/tải URL về rồi xem) để viết caption nhắc đúng chi tiết trong ảnh; ảnh và chữ phải khớp nhau.

## 3. Tạo ảnh — API ArgoLink (Seedream 5.5)

1. **Đọc API key ảnh:** đọc `keyimage` trong `config/settings.json` của thư mục skill (`~/.config/opencode/skills/mate-auto/config/settings.json`, Windows: `%USERPROFILE%\.config\opencode\skills\mate-auto\config\settings.json`).
   - Thiếu/rỗng → báo “Chưa có `keyimage` — gọi `/setting` và nhập key ArgoLink vào ô **keyimage** để tạo ảnh” và **không gọi API/không đăng bài** (trừ khi người dùng yêu cầu rõ chỉ đăng chữ). Không in key.
   - Key ArgoLink lấy tại https://argolink.io/app/keys (Bearer token).
2. **Nguồn ảnh:**
   - `image: <path>` hoặc `image: URL` → dùng ảnh thật đó (kiểm tra file tồn tại / tải URL được, kích thước ≤ 10 MB cho `upload_file`); bỏ qua bước tạo ảnh AI.
   - `image: auto` / bỏ trống → **AI tự tạo ảnh bằng ArgoLink** theo bước 3–5.
3. **Sinh prompt ảnh** (tiếng Anh, ~40–80 từ) từ `topic`/caption: mô tả cảnh cụ thể, bố cục rõ, ánh sáng, phong cách ảnh chụp thật tự nhiên (đời thường/điện thoại), **không có chữ, không logo/watermark**, không người nổi tiếng, không bạo lực/vi phạm; phù hợp tỷ lệ `ratio` (mặc định `1:1`).
4. **Gọi API tạo ảnh ArgoLink:**
   - `POST https://argolink.io/v1/images/generations`
   - Header: `Authorization: Bearer <keyimage>`, `Content-Type: application/json`
   - Body:
     ```json
     { "model": "seedream-5.5", "prompt": "<prompt tiếng Anh>", "aspect_ratio": "1:1", "resolution": "1k", "n": 1, "response_format": "b64_json" }
     ```
   - `aspect_ratio` theo `ratio`; `resolution` `1k` (≈ $0.01/ảnh, tiết kiệm); chờ tối đa ~600 giây (ảnh thường trả sau ~20 giây). Có thể dùng `execute` với `fetch` không giới hạn thời gian hoặc shell `curl --max-time 600`.
5. **Nhận & lưu ảnh:** kết quả `data[0].b64_json` → giải mã base64 thành file PNG, lưu vào thư mục media của skill hoặc `~/.config/opencode/mate-auto-media/<thời-gian>-<profile>.png` (giữ file để upload & báo cáo). Nếu response trả `data[0].url` thì tải về file.
6. **Lỗi API:** `401/403` key sai/hết hạn/không đủ quyền → báo lỗi, không đăng bài; `5xx`/timeout → thử lại **tối đa 1 lần**; vẫn lỗi → báo lỗi (không in key), không đăng bài.
7. **Kiểm tra ảnh:** xem lại ảnh (vision/read) đảm bảo không có chữ méo, không phản cảm, khớp chủ đề/caption; nếu lạc đề rõ rệt → sửa prompt và tạo lại **1 lần**; vẫn không đạt → báo người dùng.
8. Nếu input có `dry-run`: chỉ in caption + prompt ảnh dự kiến rồi dừng — không gọi ArgoLink, không mở/đăng.

## 4. Đăng lên tường của chính profile

Với từng profile (nếu nhiều profile: xử lý lần lượt từng profile):

1. **Kiểm tra proxy trước khi mở** theo mục “Mở profile — kiểm tra proxy trước (tự đổi IP gốc nếu die)” trong [../SKILL.md](../SKILL.md): `check_proxies` tối đa 3 lần; cả 3 lần die → CloudSale `check-replace-ip` (nếu có `keyproxy` & tìm thấy đơn) → chờ → check lại tối đa 2 lần; vẫn die/thiếu key/không tìm thấy đơn → báo lỗi, **không mở/không đăng**.
2. Nếu profile chưa chạy → `launch_profile({id})` (đang chạy thì dùng luôn). Dùng tab facebook.com có sẵn hoặc mở tab mới; chờ feed. Gặp `/login`/`/checkpoint` → thông báo, giữ profile mở, dừng. Tab treo logo/trắng/lag → đóng tab cũ + mở tab Facebook mới tối đa 3 lần; vẫn lỗi → báo lỗi, giữ profile mở.
3. Vào trang chủ Facebook (`https://www.facebook.com/`). Mở hộp soạn bài: tìm ô/placeholder **“Bạn đang nghĩ gì?”** / **“What's on your mind?”** / **“Quoi de neuf ?”** / **“Créer une publication”** (qua `find`/`snapshot`) rồi `act` click để mở dialog soạn bài (nếu cần bấm nút “Tạo bài viết”/“Create post”/“Créer une publication”). Chờ ~1–2 giây.
4. Trong dialog: `snapshot` tìm ô nhập nội dung (`textbox`/`[contenteditable]`) → gõ caption (`act` type/`type_text`, giữ xuống dòng). Kiểm tra `snapshot`/`diff` thấy chữ đã vào đúng.
5. **Đính ảnh:** gọi `upload_file({id, selector:"input[type='file']", file_name:"post.png", content_base64:"<PNG base64>"})` (ảnh đã tạo, ≤ 10 MB). Nếu chưa thấy input file ẩn → bấm nút “Ảnh/Photo/Photo/vidéo” trong dialog để lộ input rồi thử lại. Chờ 2–8 giây cho upload xong; `snapshot`/`screenshot` xác nhận ảnh preview hiện trong dialog.
6. **Kiểm tra trước khi đăng:** xác nhận đúng profile đang thao tác, caption đúng, ảnh hiện; nếu lỗi upload/chữ thừa → sửa hoặc dừng báo lỗi (không bấm Đăng khi còn nghi ngờ).
7. Bấm nút **“Đăng” / “Post” / “Publier”** trong dialog (tìm ref qua `snapshot`/`find`, `act` click đúng 1 lần). Chờ dialog đóng (poll `snapshot`/`get_page_text`, tối đa ~15–20 giây).
8. **Xác nhận bài đã đăng:** vào trang cá nhân của profile (`visit_url({id, url:"https://www.facebook.com/me"})` hoặc URL profile), chờ tải, tìm đoạn đầu caption vừa đăng trong bài mới nhất (hoặc `grep` text) → xác nhận thành công. Nếu không thấy sau khi chờ/tải lại 1 lần → báo “chưa xác nhận được bài đăng”, giữ profile mở để người dùng kiểm tra.
9. Chỉ đăng đúng 1 bài cho mỗi profile; không like/comment/share bài khác.
10. **Kết thúc:** thành công → `stop_profile({id})` (xác nhận `stopped`). Gặp checkpoint/xác minh hoặc lỗi không xác nhận được → **không stop**, giữ profile mở + báo người dùng.

## 5. Báo cáo

Bảng theo profile:

| Profile (tên + id) | Caption đã đăng (trích ngắn) | Ảnh (file + nguồn/prompt, ratio) | Kết quả đăng | Ghi chú/lỗi |
|---|---|---|---|---|

- Kèm thời gian, chi phí ước tính nếu có (ArgoLink ~$0.01/ảnh 1k), file ảnh đã lưu; trạng thái cuối (đã tự tắt hay đang giữ mở).
- **Không in** API key (`keyimage`/`keyproxy`), mật khẩu/2FA/notes.
