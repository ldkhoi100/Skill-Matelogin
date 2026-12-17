# /post-wall — Tạo caption + ảnh (ArgoLink) và đăng lên tường chính profile

> Đọc [../SKILL.md](../SKILL.md) trước.

Tự động: AI chọn chủ đề + viết caption **2–3 đoạn văn** → tạo ảnh ArgoLink Seedream 5.5 → mở profile, kiểm tra proxy, chuyển khỏi Page, thay avatar/cover nếu thiếu → đăng **Công khai + tắt nhãn AI** → xác nhận trên `facebook.com/me` → báo cáo → stop profile → **xoá file tạm**.

**Tối ưu tốc độ:** gộp các bước độc lập vào cùng một `execute`/shell script (vd tạo ảnh + strip metadata + kiểm tra proxy; hoặc mở profile + xem avatar/cover); gọi `upload_file` trực tiếp, **không bấm nút mở file picker**; dùng `find`/`click_element`/`extract` thay vì `snapshot`/`screenshot` lặp lại; chỉ chụp screenshot ở bước xác nhận cuối; viết caption một lần đúng yêu cầu, không nháp nhiều lần; báo cáo gọn một lần cuối.

## 1. Input

Dạng `khoá: giá trị`; nếu chỉ có tên/id profile → hiểu là `profile`.

| Khoá | Bắt buộc | Ý nghĩa |
|---|---|---|
| `profile` | ✅ | Tên/id profile hoặc Facebook id trong notes; nhiều profile cách `,` → mỗi profile một bài riêng (caption/ảnh khác nhau đôi chút) |
| `topic` | ❌ | Chủ đề; bỏ trống → AI tự chọn chủ đề đời thường hợp lý, không hỏi lại |
| `text` | ❌ | Caption người dùng viết sẵn; bỏ trống → AI tự viết |
| `tone` | ❌ | Mặc định gần gũi, tích cực, tự nhiên |
| `image` | ❌ | `auto` (mặc định) → tạo ảnh ArgoLink; hoặc đường dẫn file local / URL ảnh |
| `ratio` | ❌ | Mặc định `1:1`; nhận `4:3`, `3:4`, `16:9`, `9:16`, `3:2`, `2:3`… |
| `language` | ❌ | Mặc định `vietnamese`; nhận `english`, `french`, `japanese`… (`lang` cũng được) — chỉ áp cho caption/hashtag, không phụ thuộc UI Facebook |
| `dry-run` | ❌ | Chỉ in chủ đề/caption + prompt ảnh dự kiến; không gọi ArgoLink, không mở/đăng |

Thiếu `profile` → hỏi lại ngắn gọn.

## 2. Caption — AI tự viết

- Có `text:` → dùng làm caption (chỉ sửa chính tả/xuống dòng nhẹ, giữ nguyên ý).
- Thiếu `topic`: chọn chủ đề đời thường, dễ đồng cảm, hợp vai cá nhân (cà phê sáng, chiều mưa, cuối tuần dọn nhà, món ăn quen, góc làm việc, chuyến đi ngắn…); không nhạy cảm/chính trị/y tế/bán hàng gắt.
- Không có `text`: viết **2–3 đoạn văn ngắn** (mỗi đoạn 1–3 câu, tổng ~4–8 câu / ~70–140 từ tuỳ ngôn ngữ; cách nhau bằng dòng trống) bằng ngôn ngữ `language` (mặc định tiếng Việt), giọng đời thường ngôi thứ nhất, cảm xúc nhẹ, có mở đầu – diễn biến – kết nhẹ; 0–2 hashtag nhẹ, 0–2 emoji; không viết hoa toàn bộ, không spam link/CTA gượng gạo, không phóng đại/sai sự thật, không lặp ý. Prompt ảnh luôn viết tiếng Anh.
- Nhiều profile: caption khác cách mở đầu/diễn đạt/hashtag. Ảnh người dùng cung cấp (`image: path/URL`): xem ảnh trước để caption khớp chi tiết.

## 3. Ảnh ArgoLink (Seedream 5.5)

1. Đọc `keyimage` trong `config/settings.json` (không in key). Thiếu/rỗng → báo “Chưa có `keyimage` — gọi `/setting` và nhập key ArgoLink vào ô keyimage”, không gọi API/không đăng (trừ khi người dùng yêu cầu rõ chỉ đăng chữ). Key lấy tại https://argolink.io/app/keys.
2. Nguồn: `image: <path|URL>` → dùng ảnh thật (kiểm tra tồn tại/tải được, ≤10 MB); `auto`/trống → tạo ảnh mới theo bước 3–7.
3. Sinh prompt tiếng Anh (~40–80 từ): cảnh cụ thể, bố cục rõ, ánh sáng, phong cách chụp thật tự nhiên; **không chữ, không logo/watermark**, không người nổi tiếng/bạo lực/vi phạm; phù hợp `ratio`.
4. Gọi `POST https://argolink.io/v1/images/generations`, header `Authorization: Bearer <keyimage>`, `Content-Type: application/json`, body:
   ```json
   { "model": "seedream-5.5", "prompt": "<prompt>", "aspect_ratio": "1:1", "resolution": "1k", "n": 1, "response_format": "b64_json" }
   ```
   `aspect_ratio` theo `ratio`; `resolution: "1k"` (~$0.01/ảnh); chờ tối đa ~600s (thường ~20s). Có thể dùng `fetch` hoặc shell `curl --max-time 600`.
5. Nhận & lưu **file tạm**: `data[0].b64_json` → giải mã PNG lưu `~/.config/opencode/mate-auto-media/post-<ts>-<profile>.png` (hoặc `data[0].url` → tải về). Ghi caption `.txt` nếu tiện. File gốc là tạm, sẽ xoá cuối lần chạy.
5b. **Bắt buộc — strip metadata (C2PA) thành bản PNG sạch trước upload:**
   - Ảnh ArgoLink thường chứa chunk **C2PA `caBX` (~100 KB)** + `tEXt`; Facebook đọc metadata này, tự khóa **“Nhãn AI đang bật”** (công tắc “Thêm nhãn AI” trong “Gắn nhãn nội dung” bị `disabled`, không tắt được), đồng thời reset đối tượng về **“Bạn bè”** và xoá caption sau upload.
   - Tạo bản sao sạch metadata lossless (giữ nguyên pixel):
     - PowerShell: `Add-Type -AssemblyName System.Drawing; $img=[System.Drawing.Image]::FromFile($src); $img.Save($dst,[System.Drawing.Imaging.ImageFormat]::Png); $img.Dispose()`
     - Pillow: `Image.open(src).save(dst, "PNG")`; ImageMagick: `magick "$src" -strip "$dst"`.
   - Copy bản sạch sang `%APPDATA%\matelogin\mcp-uploads\` (hoặc `content_base64` nếu ≤10 MB) để `upload_file`. Kiểm tra: magic `89 50 4E 47`, cùng kích thước, **không còn `caBX`/`tEXt`**.
   - Với `image: path/URL` người dùng cung cấp: upload bình thường; chỉ khi Facebook tự bật khóa nhãn AI mới tạo bản sao strip metadata rồi upload lại.
6. Lỗi API: `401/403` → báo lỗi, không đăng; `5xx`/timeout → thử lại tối đa **1 lần**; vẫn lỗi → báo, không đăng (không in key).
7. Kiểm tra ảnh (vision/read): không chữ méo, không phản cảm, khớp chủ đề/caption; lạc đề rõ → sửa prompt tạo lại **1 lần**; vẫn không đạt → báo người dùng. `dry-run`: chỉ in caption + prompt rồi dừng.

## 4. Đăng bài lên tường chính profile

Với từng profile:

1. **Proxy** theo `SKILL.md`: `check_proxies` tối đa 3 lần; cả 3 die → CloudSale `check-replace-ip` (nếu có `keyproxy`/đơn) → check lại tối đa 2 lần; vẫn die/thiếu key/lỗi → báo, không mở/không đăng.
2. Profile chưa chạy → `launch_profile({id})`. Dùng tab facebook.com có sẵn hoặc mở mới; chờ feed. Gặp `/login`/`/checkpoint` → thông báo, giữ profile mở, dừng. Tab treo logo/trắng/lag → đóng + mở tab facebook.com mới tối đa 3 lần; vẫn lỗi → báo, giữ profile mở. **Kiểm tra danh nghĩa trang cá nhân** theo `SKILL.md`: nếu đang là Page → mở menu tài khoản góc phải trên → chọn trang cá nhân trùng `name` profile (hoặc “Xem tất cả trang cá nhân” → chọn trang cá nhân, không chọn Page) → chờ 2–5s → xác nhận. Không chuyển được → báo lỗi, giữ profile mở, dừng (không đổi avatar/bìa, không đăng dưới Page).
3. **Avatar / ảnh bìa:** `visit_url({id, url:"https://www.facebook.com/me"})`, chờ 2–4s, kiểm tra bằng snapshot/find/screenshot:
   - Thiếu avatar khi có “Add profile picture”/“Thêm ảnh đại diện”/“Ajouter une photo de profil”/“Créer une photo de profil” (hoặc ảnh mặc định trống); thiếu bìa khi có “Add cover photo”/“Thêm ảnh bìa”/“Ajouter une photo de couverture” (hoặc vùng bìa trống).
   - Đã có đủ → giữ nguyên. **Chỉ thay khi đang thiếu**, không like/comment/share khi kiểm tra/đổi.
   - Thiếu avatar (hoặc đang là ảnh mặc định trống): tải `curl -L -A "Mozilla/5.0" -o "<media>/avatar-<ts>.jpg" "https://thispersondoesnotexist.com/random-person.jpeg?t=<ts>"` (JPEG thật ở `/random-person.jpeg`, ~0.6 MB, kiểm tra magic `FF D8`; lỗi → thử tối đa 2 lần) → bấm avatar actions → “Choose profile picture” → **gọi thẳng `upload_file({id, selector:"[role='dialog'] input[type=file]"})` trên input ẩn, KHÔNG bấm nút “Upload photo”** (nút này mở cửa sổ Open của Windows) → chờ preview 2–5s → bấm **Save** trong dialog → chờ 3–6s, xác nhận ảnh đại diện đã đổi. Nếu còn banner cover đang chỉnh dở → bấm **Cancel**, không bấm Save changes.
   - Thiếu bìa: tải `curl -L -A "Mozilla/5.0" -o "<media>/cover-<ts>.jpg" "https://picsum.photos/851/315"` (JPEG 851×315, magic `FF D8`; thử tối đa 2 lần) → bấm thêm ảnh bìa → chọn “Upload photo”/“Tải ảnh lên” nếu menu cần → **gọi thẳng `upload_file({id, selector:"input[type=file]"})` (ưu tiên input trong dialog) thay vì bấm nút Upload trong dialog** → preview → Save/Lưu (crop mặc định) → chờ 3–6s, xác nhận không còn nút “Add cover photo”.
   - **Không để cửa sổ Open của Windows bật lên:** nếu lỡ mở file dialog native (cửa sổ “Open” che màn hình), **tự đóng ngay** bằng `press_key({key:"Escape"})` hoặc PowerShell `$ws=New-Object -ComObject WScript.Shell; $ws.AppActivate('Open'); $ws.SendKeys('{ESC}')`; không để nó treo tới lúc stop profile và không cần thiết phải mở nó.
   - File avatar/bìa lưu tạm trong media, **sẽ xoá cuối lần chạy**. Lỗi upload/checkpoint khi đổi ảnh: ghi rõ báo cáo; checkpoint/xác minh → dừng, giữ profile mở (không lách). Lỗi avatar/bìa **không chặn** đăng bài.
4. **Mở composer:** `visit_url({id, url:"https://www.facebook.com/"})` → bấm ô “Bạn đang nghĩ gì?”/“What's on your mind?”/“Quoi de neuf ?”/“Créer une publication” (hoặc nút “Tạo bài viết”/“Create post”) → chờ 1–2s. Nếu FB hiện bước “Xem lại đối tượng/Cập nhật cài đặt” → bấm “Tiếp tục” rồi “Lưu” (giữ mặc định). Lưu ý có thể còn dialog cũ ẩn trong DOM — thao tác trên dialog đang hiển thị.
4b. **Bắt buộc — Công khai + TẮT nhãn AI:**
   - **Đối tượng:** bấm nút đối tượng cạnh tên profile (thường “Bạn bè”/“Friends”/“Ami(e)s”) → chọn **“Công khai”/“Public”** → xác nhận nút hiển thị Công khai/Public (không để Bạn bè/Bạn thân/Chỉ mình tôi).
   - **Nhãn AI:** phải là **“Nhãn AI đang tắt”/“AI label off”**; nếu đang “Nhãn AI đang bật” thì bấm thử để tắt. Nếu mở hộp **“Gắn nhãn nội dung”** với công tắc **“Thêm nhãn AI” bật + bị khóa (`disabled`)** → không tắt được tại đây (do metadata ảnh): đóng hộp (“Đã hiểu”/back), bấm **“Gỡ file đính kèm trong bài viết”** (X trên ảnh) → upload lại **bản sạch metadata** (bước 3.5b) → chờ → xác nhận **“Nhãn AI đang tắt”**. Không bật “Thêm nhãn AI”; **không bấm Đăng khi còn “Nhãn AI đang bật”**; upload lại bản sạch vẫn bị khóa bật → dừng, giữ profile mở, báo lỗi. Không thấy nút nhãn AI → ghi chú, tiếp tục (không tự bật).
5. **Đính ảnh TRƯỚC khi viết caption:** gọi `upload_file({id, selector:"input[type='file'][multiple]", file_name:"post-clean.png"})` (hoặc `input[type='file']`/`content_base64`, ≤10 MB). **Không bấm nút “Photo/video”/“Upload”** nếu input ẩn đã có sẵn (tránh mở cửa sổ Open của Windows); nếu buộc phải bấm để lộ input thì đóng ngay file dialog native. Chờ 3–8s, xác nhận preview ảnh hiện trong dialog.
5b. **Sau upload — BẮT BUỘC kiểm tra & đặt lại (Facebook thường render lại dialog):** upload có thể reset đối tượng về **“Bạn bè”**, xoá caption và/hoặc bật khóa nhãn AI nếu ảnh còn metadata.
   - Đối tượng không còn Công khai → chọn lại **Công khai** → **Xong**.
   - Nhãn AI phải **“Nhãn AI đang tắt”**; nếu “Nhãn AI đang bật” → làm theo 4b (gỡ ảnh, upload bản sạch); vẫn bị khóa → **không đăng**, báo lỗi, giữ profile mở.
   - Chờ ~1s, xác nhận đúng profile + ảnh preview + **Công khai** + **Nhãn AI đang tắt**.
6. **Viết caption sau khi ảnh đã upload xong:** tìm ô nhập **đang hiển thị** (`find({role:"textbox"})` lấy ô active/placeholder “Bạn đang nghĩ gì?”/“What's on your mind?”…) → `act` type caption **2–3 đoạn văn** (xuống dòng kép giữa các đoạn) → kiểm tra `screenshot` + `extract` ô active. DOM có thể còn `[contenteditable='true']` cũ ẩn — xác nhận bằng screenshot/ô active, đừng tin extract đầu tiên.
6b. **Kiểm tra cuối:** chụp `screenshot` xác nhận đồng thời: đúng profile, ảnh preview, caption đủ 2–3 đoạn, **Công khai**, **Nhãn AI đang tắt**.
7. **Kiểm tra trước khi đăng:** đúng profile, caption đúng, ảnh hiện, Công khai, nhãn AI tắt; sai → sửa hoặc dừng, không bấm Đăng khi còn nghi ngờ.
8. Bấm **“Đăng”/“Post”/“Publier”** đúng 1 lần; chờ dialog đóng (poll tối đa 15–20s).
9. **Xác nhận:** `visit_url({id, url:"https://www.facebook.com/me"})` → tìm caption vừa đăng trong bài mới nhất (grep/text) → xác nhận thành công. Kiểm tra thêm: bài **Công khai** (“Đã chia sẻ với Công khai”/biểu tượng quả địa cầu, không có “Bạn bè”/“Friends”) và **không có nhãn “Nội dung AI”/“AI info”/“AI-generated”**; nếu FB vẫn tự gắn nhãn AI (kể cả sau khi strip metadata) → ghi rõ “Facebook tự gắn nhãn AI ngoài ý muốn”. Không thấy bài sau khi chờ/tải lại 1 lần → báo “chưa xác nhận được bài đăng”, giữ profile mở.
10. Chỉ đăng đúng 1 bài/profile; không like/comment/share bài khác.
11. **Kết thúc:** thành công → `stop_profile({id})` (xác nhận `stopped`). Checkpoint/xác minh/lỗi chưa xác nhận → **không stop**, giữ profile mở + báo.
12. **Dọn file tạm (BẮT BUỘC — trước báo cáo cuối, cả khi lỗi/checkpoint):** xoá ảnh ArgoLink gốc, bản sạch metadata, txt caption, bản copy trong `%APPDATA%\matelogin\mcp-uploads\`, avatar/cover tải về, ảnh tải từ URL (chỉ file của lần chạy này); nếu `image: <path>` là file người dùng cung cấp → **không xoá file gốc**, chỉ xoá bản copy tạm; xoá thư mục rỗng `mate-auto-media`; xác nhận không còn sót.

## 5. Báo cáo

| Profile (tên + id) | Avatar / ảnh bìa (có sẵn hay đã thay + nguồn) | Chủ đề + caption (trích ngắn) | Ảnh bài viết (nguồn/prompt, ratio — file tạm đã xoá) | Công khai & nhãn AI | Kết quả đăng | Ghi chú/lỗi |
|---|---|---|---|---|---|---|

- Kèm thời gian, chi phí ước tính (~$0.01/ảnh 1k), trạng thái cuối (đã stop hay giữ mở).
- Ghi rõ nếu phải strip C2PA để giữ nhãn AI tắt; nếu FB tự gắn nhãn → báo “tự gắn ngoài ý muốn”.
- Xác nhận **đã dọn toàn bộ file tạm**; không in API key/mật khẩu/2FA/notes.
