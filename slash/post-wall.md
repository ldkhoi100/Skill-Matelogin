# /post-wall — Tự tạo nội dung + ảnh (ArgoLink) và đăng lên tường của chính profile

> File quy trình của skill `mate-auto` — agent phải nạp [../SKILL.md](../SKILL.md) trước (checklist MCP/MateLogin, quy tắc bảo mật, proxy trước khi mở, cách chờ trong Code Mode).

Tự động: nhận yêu cầu → **AI tự chọn chủ đề (nếu thiếu) + tự viết caption ngắn như người thật** + **AI tự tạo ảnh bằng API ArgoLink (Seedream 5.5)** khớp với caption → mở profile → kiểm tra proxy → **kiểm tra avatar/ảnh bìa, nếu thiếu thì tự thay** (avatar: `thispersondoesnotexist.com/random-person.jpeg`, bìa: `picsum.photos/851/315`) → đăng bài (chữ + ảnh) lên tường của chính profile đó → xác nhận bài đã đăng → báo cáo → tự tắt profile (trừ checkpoint/lỗi thì giữ mở) → tự xoá mọi file tạm trên máy (kể cả khi dừng do lỗi/checkpoint) để đỡ nặng máy.

## 1. Input

Dạng dòng `khoá: giá trị` (có thể viết ngắn gọn):

| Khoá | Bắt buộc | Ý nghĩa |
|---|---|---|
| `profile` | ✅ | Tên profile / id profile / Facebook id trong notes. Nhiều profile cách nhau bằng dấu phẩy `,` → mỗi profile một bài riêng (caption + ảnh khác nhau đôi chút để không trùng nội dung). Nếu input chỉ là tên/id profile (không có dấu `:`) → hiểu đó là `profile` |
| `topic` | ❌ | Chủ đề / ý chính; **bỏ trống → AI tự chọn chủ đề đời thường hợp lý** (không cần hỏi lại) |
| `text` | ❌ | Caption người dùng đã viết sẵn; bỏ trống → **AI tự viết caption ngắn** từ `topic` (+ ảnh nếu có) |
| `tone` | ❌ | Giọng điệu; mặc định: gần gũi, tích cực, tự nhiên (đúng vai via cá nhân) |
| `image` | ❌ | `auto` (mặc định) → **AI tự tạo ảnh bằng ArgoLink**; hoặc đường dẫn file ảnh local / URL ảnh có sẵn |
| `ratio` | ❌ | Tỷ lệ ảnh AI: `1:1` (mặc định), `4:3`, `3:4`, `16:9`, `9:16`, `3:2`, `2:3`… (hợp lệ với Seedream 5.5) |
| `language` | ❌ | Ngôn ngữ caption; **mặc định `vietnamese` (tiếng Việt)**. Nhận các giá trị như `vietnamese`, `english`, `french`, `japanese`… (hoặc tên ngôn ngữ tương ứng; `lang` cũng được hiểu tương tự). Không phụ thuộc giao diện Facebook; chỉ áp cho caption/hashtag |
| `dry-run` | ❌ | Chỉ in chủ đề/caption + prompt ảnh dự kiến, **không gọi ArgoLink, không mở/đăng** |

Ví dụ tối giản nhất (AI tự chọn chủ đề, tự viết caption + tự tạo ảnh):

```text
/post-wall:
profile: profileA
```

Hoặc chỉ định chủ đề nếu muốn:

```text
/post-wall:
profile: profileA
topic: Buổi sáng uống cà phê ở quán quen, thấy yên bình
```

Thiếu `profile` → hỏi lại ngắn gọn (có thể mở form `question`). Không bắt buộc có `topic` hay `text`: AI tự chọn chủ đề hợp lý và tự viết caption ngắn như người thật.

## 2. Tạo nội dung (caption) — AI tự viết

- Nếu `text:` có sẵn: dùng làm caption (chỉ sửa chính tả/xuống dòng nhẹ nếu cần; giữ nguyên ý & từ ngữ chính).
- **Nếu thiếu `topic`:** AI tự chọn một chủ đề đời thường, dễ đồng cảm, hợp vai via cá nhân (vd: buổi sáng uống cà phê, chiều mưa Sài Gòn, cuối tuần dọn nhà, món ăn quen, góc làm việc, một chuyến đi ngắn…). Không hỏi lại, không chọn chủ đề nhạy cảm/chính trị/y tế/bán hàng gắt.
- Nếu không có `text:`: AI viết caption bằng **ngôn ngữ `language` (mặc định `vietnamese`)** từ `topic` và `tone` (và ảnh nếu người dùng đưa ảnh thật) theo phong cách **người thật đăng Facebook**:
  - **Ngắn gọn: 1–3 câu / 2–4 dòng**, đủ ý, không cần dài, không văn vẻ sáo rỗng, không lên gân, không bán hàng.
  - Giọng đời thường, tự nhiên, có cảm xúc nhẹ (vui, bình yên, hài hước nhẹ…), ngôi thứ nhất như đang kể chuyện với bạn bè.
  - Có thể 0–2 hashtag nhẹ và 0–2 emoji; không viết hoa toàn bộ, không spam link, không CTA gượng gạo.
  - Không phóng đại, không tuyên bố sai sự thật, không trùng lặp máy móc; **ngôn ngữ caption theo `language` (mặc định `vietnamese` — tiếng Việt)**; nếu người dùng đã đưa `text` cụ thể thì giữ ngôn ngữ của `text` đó. Prompt ảnh gửi ArgoLink vẫn viết bằng tiếng Anh bất kể `language`.
- Nhiều profile: mỗi profile một caption khác nhau (khác cách mở đầu/cách diễn đạt/hashtag), cùng chủ đề (hoặc chủ đề hơi khác nếu tự chọn).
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
5. **Nhận & lưu ảnh:** kết quả `data[0].b64_json` → giải mã base64 thành file PNG tạm, lưu vào thư mục media của skill hoặc `~/.config/opencode/mate-auto-media/<thời-gian>-<profile>.png` (file tạm — sẽ xoá khi dọn cuối lần chạy). Nếu response trả `data[0].url` thì tải về file tạm.
5b. **Bắt buộc — strip metadata (C2PA) thành bản ảnh sạch trước khi upload (tránh Facebook tự khóa nhãn AI):**
   - Ảnh PNG từ ArgoLink Seedream 5.5 thường chứa chunk **C2PA (`caBX`, ~100 KB)** và `tEXt`; khi upload, Facebook đọc metadata này và tự động chuyển nhãn AI thành **“Nhãn AI đang bật”** (công tắc “Thêm nhãn AI” trong hộp “Gắn nhãn nội dung” bị khóa `disabled`, không tắt được), đồng thời reset đối tượng về **“Bạn bè”** và xóa caption. Vì vậy **luôn tạo bản sao sạch metadata** (giữ nguyên pixel, PNG lossless) từ file ArgoLink gốc rồi upload bản sạch:
     - Windows PowerShell (System.Drawing): `Add-Type -AssemblyName System.Drawing; $img=[System.Drawing.Image]::FromFile($src); $img.Save($dst,[System.Drawing.Imaging.ImageFormat]::Png); $img.Dispose()`
     - Pillow: `Image.open(src).save(dst, "PNG")`; ImageMagick: `magick "$src" -strip "$dst"`.
   - Giữ file gốc tạm thời trong `mate-auto-media` đến khi xác nhận bài đăng; copy bản sạch sang `%APPDATA%\matelogin\mcp-uploads\` (file tạm) hoặc dùng `content_base64` nếu ≤10 MB để `upload_file`. Kiểm tra bản sạch: magic `89 50 4E 47`, cùng kích thước ảnh, **không còn chunk `caBX`/`tEXt`** (duyệt chunk PNG hoặc tìm chuỗi `caBX`). Cả file gốc lẫn bản sạch/copy tạm đều được xoá khi dọn cuối lần chạy.
   - Với `image: path/URL` do người dùng cung cấp: upload bình thường; chỉ khi Facebook tự bật khóa nhãn AI mới tạo bản sao strip metadata tương tự rồi upload lại.
6. **Lỗi API:** `401/403` key sai/hết hạn/không đủ quyền → báo lỗi, không đăng bài; `5xx`/timeout → thử lại **tối đa 1 lần**; vẫn lỗi → báo lỗi (không in key), không đăng bài.
7. **Kiểm tra ảnh:** xem lại ảnh (vision/read) đảm bảo không có chữ méo, không phản cảm, khớp chủ đề/caption; nếu lạc đề rõ rệt → sửa prompt và tạo lại **1 lần**; vẫn không đạt → báo người dùng.
8. Nếu input có `dry-run`: chỉ in caption + prompt ảnh dự kiến rồi dừng — không gọi ArgoLink, không mở/đăng.

## 4. Kiểm tra avatar/ảnh bìa + đăng lên tường của chính profile

Với từng profile (nếu nhiều profile: xử lý lần lượt từng profile):

1. **Kiểm tra proxy trước khi mở** theo mục “Mở profile — kiểm tra proxy trước (tự đổi IP gốc nếu die)” trong [../SKILL.md](../SKILL.md): `check_proxies` tối đa 3 lần; cả 3 lần die → CloudSale `check-replace-ip` (nếu có `keyproxy` & tìm thấy đơn) → chờ → check lại tối đa 2 lần; vẫn die/thiếu key/không tìm thấy đơn → báo lỗi, **không mở/không đăng**.
2. Nếu profile chưa chạy → `launch_profile({id})` (đang chạy thì dùng luôn). Dùng tab facebook.com có sẵn hoặc mở tab mới; chờ feed. Gặp `/login`/`/checkpoint` → thông báo, giữ profile mở, dừng. Tab treo logo/trắng/lag → đóng tab cũ + mở tab Facebook mới tối đa 3 lần; vẫn lỗi → báo lỗi, giữ profile mở. **Kiểm tra danh nghĩa đang dùng** theo mục “Luôn làm việc dưới danh nghĩa trang cá nhân — tự chuyển khỏi Page” trong [../SKILL.md](../SKILL.md): nếu đang là Page (tên góc phải trên khác `name` profile, menu trái có “Bảng điều khiển cho người sáng tạo/Trình quản lý quảng cáo…”) → mở menu tài khoản góc phải trên → chọn **trang cá nhân có tên trùng `name` profile** (hoặc “Xem tất cả trang cá nhân” → chọn trang cá nhân, không chọn Page) → chờ 2–5 giây → xác nhận đã về trang cá nhân. Không chuyển được → báo lỗi, giữ profile mở, **dừng** (không đổi avatar/bìa, không đăng bài dưới danh nghĩa Page).
3. **Vào trang cá nhân & kiểm tra avatar / ảnh bìa:** `visit_url({id, url:"https://www.facebook.com/me"})`, chờ tải ~2–4 giây. Kiểm tra bằng `snapshot`/`find`/`screenshot`:
   - **Thiếu avatar** khi trang hiện nút/lời nhắc **“Add profile picture”** / **“Thêm ảnh đại diện”** / **“Ajouter une photo de profil”** / **“Créer une photo de profil”** (hoặc ảnh đại diện là hình mặc định trống).
   - **Thiếu ảnh bìa** khi trang hiện **“Add cover photo”** / **“Thêm ảnh bìa”** / **“Ajouter une photo de couverture”** (hoặc vùng bìa trống/mặc định).
   - **Đã có đủ cả avatar lẫn ảnh bìa** → không đổi gì; ghi nhận “đã có avatar + ảnh bìa”.
   - **Chỉ thay khi đang thiếu** (không thay đè nếu đã có); tuyệt đối không like/comment/share trong lúc kiểm tra/đổi ảnh.
   - **Nếu thiếu avatar:**
     1. Tải ảnh người thật AI: `curl -L -A "Mozilla/5.0" -o "<media>/avatar-<ts>.jpg" "https://thispersondoesnotexist.com/random-person.jpeg?t=<ts>"` (trang chủ `https://thispersondoesnotexist.com/` hiện trả HTML; file JPEG thật nằm ở `/random-person.jpeg`, ~0.6 MB; kiểm tra magic `FF D8`; lỗi/không phải JPEG → thử lại tối đa 2 lần).
     2. Trên trang cá nhân: bấm nút/lời nhắc **Add profile picture / Thêm ảnh đại diện / Ajouter une photo de profil** → hộp thoại; `upload_file({id, selector:"input[type='file']", file_name:"avatar.jpg", content_base64:"<base64>"})`; chờ preview 2–5 giây; bấm **Save / Lưu / Enregistrer / Terminé** (nếu có bước crop/kéo ảnh thì giữ mặc định rồi lưu); chờ 3–6 giây, xác nhận không còn nút “Add profile picture”.
   - **Nếu thiếu ảnh bìa:**
     1. Tải ảnh bìa: `curl -L -A "Mozilla/5.0" -o "<media>/cover-<ts>.jpg" "https://picsum.photos/851/315"` (JPEG 851×315; kiểm tra magic `FF D8`; thử lại tối đa 2 lần).
     2. Trên trang cá nhân: bấm **Add cover photo / Thêm ảnh bìa / Ajouter une photo de couverture** → nếu có bước chọn “Upload photo / Tải ảnh lên / Importer une photo” thì bấm → `upload_file` ảnh cover (selector `input[type=file]`) → chờ preview → bấm **Save / Lưu / Enregistrer** (chấp nhận crop mặc định); chờ 3–6 giây, xác nhận không còn nút “Add cover photo”.
   - Lưu tạm các file avatar/bìa vào thư mục media (`~/.config/opencode/mate-auto-media/` hoặc thư mục media của skill) để upload — **sẽ xoá khi dọn file tạm cuối lần chạy**. **Lỗi upload/không đổi được:** ghi rõ lỗi vào báo cáo; nếu gặp checkpoint/xác minh → dừng, giữ profile mở, báo (không cố lách). Lỗi avatar/bìa **không chặn** việc đăng bài (tiếp tục nếu profile bình thường) nhưng phải ghi chú trong báo cáo.
4. **Mở hộp soạn bài trên trang chủ:** `visit_url({id, url:"https://www.facebook.com/"})`; tìm ô/placeholder **“Bạn đang nghĩ gì?”** / **“What's on your mind?”** / **“Quoi de neuf ?”** / **“Créer une publication”** (qua `find`/`snapshot`) rồi `act` click để mở dialog soạn bài (nếu cần bấm nút “Tạo bài viết”/“Create post”/“Créer une publication”). Chờ ~1–2 giây. Nếu Facebook hiện các bước “Xem lại đối tượng/Cập nhật cài đặt” → bấm “Tiếp tục” rồi “Lưu” (giữ mặc định) để vào được dialog soạn bài.
4b. **Bắt buộc trước khi đăng — chế độ Công khai + TẮT nhãn AI:**
   - **Đặt chế độ Công khai (Public) cho bài:** trong dialog, bấm nút đối tượng hiện tại cạnh tên profile (thường là **“Bạn bè”/“Friends”/“Ami(e)s”**) → chọn **“Công khai”/“Public”** → xác nhận nút đối tượng hiển thị **Công khai/Public**. Không để Bạn bè/Bạn thân/Chỉ mình tôi.
   - **Tắt nhãn AI (AI label):** tìm nút **“Nhãn AI đang bật” / “AI label on”** trong dialog → bấm để **tắt** → xác nhận thành **“Nhãn AI đang tắt” / “AI label off”**. Nếu đã hiển thị “Nhãn AI đang tắt” thì giữ nguyên; **tuyệt đối không bật nhãn AI**. Nếu bấm “Nhãn AI đang bật” mà mở hộp **“Gắn nhãn nội dung”** với công tắc **“Thêm nhãn AI” đang bật và bị khóa (`disabled`)** → không thể tắt bằng hộp này (Facebook đang tự khóa nhãn do metadata ảnh, thường gặp khi upload PNG còn C2PA): đóng hộp (“Đã hiểu”/mũi tên quay lại), bấm **“Gỡ file đính kèm trong bài viết”** (nút X trên ảnh) → upload lại **bản ảnh sạch metadata** (bước 3.5b) → chờ → xác nhận **“Nhãn AI đang tắt”**. Không bật “Thêm nhãn AI”, **không bấm Đăng khi còn “Nhãn AI đang bật”**; nếu upload lại bản sạch vẫn bị khóa bật → dừng, giữ profile mở, báo lỗi. Nếu không tìm thấy nút nhãn AI → ghi chú “không thấy nút nhãn AI” và tiếp tục (không tự bật).
5. Trong dialog: `snapshot`/`find({role:"textbox"})` tìm ô nhập nội dung **đang hiển thị** (`textbox`/`[contenteditable]`, placeholder “Bạn đang nghĩ gì?”/“Nicole ơi, bạn đang nghĩ gì thế?”) → gõ caption (`act` type/`type_text`, giữ xuống dòng). Kiểm tra `screenshot` + `extract` thấy chữ đã vào đúng. **Lưu ý:** DOM có thể còn `[contenteditable='true']` cũ ẩn từ dialog trước (vẫn chứa caption cũ) — phải xác nhận bằng `screenshot`/ô nhập active, đừng tin `extract` đầu tiên.
6. **Đính ảnh (dùng bản sạch metadata ở bước 3.5b):** gọi `upload_file({id, selector:"input[type='file'][multiple]", file_name:"post-clean.png"})` hoặc `selector:"input[type='file']"` / `content_base64:"<PNG base64>"` (≤ 10 MB). Nếu chưa thấy input file ẩn → bấm nút “Ảnh/Photo/vidéo” trong dialog để lộ input rồi thử lại. Chờ 3–8 giây cho upload xong; `snapshot`/`screenshot` xác nhận ảnh preview hiện trong dialog.
6b. **Sau khi upload — BẮT BUỘC kiểm tra & đặt lại trước khi đăng (Facebook thường render lại dialog):** upload ảnh có thể reset đối tượng về **“Bạn bè”**, xóa caption (placeholder quay lại) và/hoặc bật khóa **“Nhãn AI đang bật”** nếu ảnh còn metadata. Vì vậy:
   - Kiểm tra đối tượng → nếu không còn **“Công khai/Public”** thì chọn lại **Công khai** → **Xong**.
   - Kiểm tra nhãn AI → phải là **“Nhãn AI đang tắt”**. Nếu là “Nhãn AI đang bật” → làm theo 4b (gỡ ảnh, upload bản sạch metadata); nếu vẫn bị khóa bật → **không đăng**, báo lỗi, giữ profile mở.
   - Kiểm tra caption trong ô nhập **đang hiển thị** (screenshot + textbox active); nếu trống/thiếu → gõ lại caption vào ô nhập hiện tại.
   - Chờ ~1 giây, chụp `screenshot` xác nhận đồng thời: đúng profile (trùng tên profile), ảnh preview, caption, **Công khai**, **Nhãn AI đang tắt**.
7. **Kiểm tra trước khi đăng:** xác nhận đúng profile đang thao tác, caption đúng, ảnh hiện, **nút đối tượng đang là Công khai/Public**, và **nhãn AI đang tắt** (“Nhãn AI đang tắt”/“AI label off”); nếu lỗi upload/chữ thừa/còn Bạn bè/còn nhãn AI bật → sửa hoặc dừng báo lỗi (không bấm Đăng khi còn nghi ngờ).
8. Bấm nút **“Đăng” / “Post” / “Publier”** trong dialog (tìm ref qua `snapshot`/`find`, `act` click đúng 1 lần). Chờ dialog đóng (poll `snapshot`/`get_page_text`, tối đa ~15–20 giây).
9. **Xác nhận bài đã đăng:** vào trang cá nhân của profile (`visit_url({id, url:"https://www.facebook.com/me"})` hoặc URL profile), chờ tải, tìm đoạn đầu caption vừa đăng trong bài mới nhất (hoặc `grep` text) → xác nhận thành công. Kiểm tra thêm: bài hiển thị **Công khai/Public** (chữ “Đã chia sẻ với Công khai” hoặc biểu tượng quả địa cầu cạnh giờ đăng, không có “Bạn bè”/“Friends”) và **không có nhãn “Nội dung AI”/“AI info”/“AI-generated”**; nếu Facebook vẫn tự gắn nhãn AI dù đã tắt trong dialog (kể cả sau khi đã strip metadata) → ghi rõ trong báo cáo là “Facebook tự gắn nhãn AI ngoài ý muốn”. Nếu không thấy bài sau khi chờ/tải lại 1 lần → báo “chưa xác nhận được bài đăng”, giữ profile mở để người dùng kiểm tra.
10. Chỉ đăng đúng 1 bài cho mỗi profile; không like/comment/share bài khác.
11. **Kết thúc:** thành công → `stop_profile({id})` (xác nhận `stopped`). Gặp checkpoint/xác minh hoặc lỗi không xác nhận được → **không stop**, giữ profile mở + báo người dùng.
12. **Dọn file tạm trên máy người dùng (BẮT BUỘC — làm ngay khi không còn cần dùng, trước khi gửi báo cáo cuối; cả khi thành công lẫn khi dừng do lỗi/checkpoint):**
   - Xoá mọi file tạm do lần chạy này tạo: ảnh ArgoLink gốc, bản sạch metadata, file txt caption, bản copy trong `%APPDATA%\matelogin\mcp-uploads\` (chỉ file của lần chạy này), file avatar/cover đã tải về trong `~/.config/opencode/mate-auto-media/`, ảnh tải từ URL nếu có.
   - Nếu `image: <path>` là file gốc người dùng cung cấp → **không xoá file gốc**; chỉ xoá bản copy tạm (nếu đã tạo). Không xoá file không liên quan.
   - Xoá thư mục rỗng `mate-auto-media` nếu không còn file; kiểm tra lại không còn sót file tạm của lần chạy; ghi ngắn “đã dọn file tạm” trong báo cáo.

## 5. Báo cáo

Bảng theo profile:

| Profile (tên + id) | Avatar / ảnh bìa (đã có hay đã thay + nguồn/URL) | Chủ đề + caption đã đăng (trích ngắn) | Ảnh bài viết (nguồn/prompt, ratio — file tạm đã xoá) | Chế độ đăng (Công khai) & nhãn AI (tắt/chưa thấy/tự gắn) | Kết quả đăng | Ghi chú/lỗi |
|---|---|---|---|---|---|---|

- Kèm thời gian, chi phí ước tính nếu có (ArgoLink ~$0.01/ảnh 1k), trạng thái cuối (đã tự tắt hay đang giữ mở).
- Ghi chú rõ nếu phải strip C2PA/metadata khỏi ảnh ArgoLink để giữ nhãn AI ở trạng thái tắt; nếu Facebook vẫn tự gắn nhãn thì báo “tự gắn ngoài ý muốn”.
- **Xác nhận đã xoá/dọn toàn bộ file tạm** (ảnh AI gốc + bản sạch, txt caption, bản copy `mcp-uploads`, avatar/cover tải về) sau khi xong; không còn sót file nào trên máy.
- **Không in** API key (`keyimage`/`keyproxy`), mật khẩu/2FA/notes.
