# /fbauto-day1 — Nuôi Facebook Day 1 (lướt feed tự động)

> File quy trình của skill `mate-auto` — agent phải nạp [../SKILL.md](../SKILL.md) trước (checklist MCP/MateLogin, cách gọi tool, quy tắc bảo mật, cách chờ trong Code Mode).

Nuôi Facebook tự động cho một profile **đã đăng nhập sẵn**: F5/tải lại trang chủ rồi bấm nút Home 1 lần trước khi lướt, lướt nhẹ bảng tin như người thật (chỉ cuộn xuống), thỉnh thoảng bấm xem 0–2 bài ảnh/video (15–50 giây/bài) rồi quay lại lướt tiếp, tổng cộng một chu kỳ **ngẫu nhiên từ 2 phút đến 4 phút 30 giây** (120–270 giây) rồi dừng và báo cáo.

Tuân thủ nguyên tắc chung trong [../SKILL.md](../SKILL.md) (bỏ lớp bọc untrusted content, không in mật khẩu/notes, không có `setTimeout` trong Code Mode — chờ bằng shell `Start-Sleep -Seconds N`, MateLogin phải đang mở).

## 1. Input

- Input là **tên profile**, **id profile**, hoặc **user/id Facebook nằm trong notes** (ví dụ `profileA`).
- **Nhiều profile — chạy song song tối đa 3 luồng:** nếu input có **dấu phẩy `,`** → tách thành danh sách (trim từng phần, bỏ phần rỗng). Mỗi phần là một luồng riêng:
  - **2–3 phần** → chạy **đồng thời** cả 2–3 luồng (mỗi luồng một profile, chu kỳ ngẫu nhiên 2–4 phút 30 giây riêng, tham số ngẫu nhiên riêng).
  - **Nhiều hơn 3 phần** → chia thành các đợt, mỗi đợt tối đa **3 luồng song song**; đợt sau chỉ bắt đầu khi đợt trước xong hết.
  - **1 phần** (không có dấu phẩy) → 1 luồng như bình thường.
- Ví dụ: `/fbauto-day1: profileA, profileB, profileC` → 3 luồng song song.
- Nếu không có input → hỏi người dùng tên/id profile, không tự đoán.

## 2. Tìm profile (cho từng phần input)

1. Với mỗi phần input: `list_profiles({search: input, page_size:100})`; nếu không khớp, lấy danh sách đầy đủ (phân trang nếu cần) rồi so khớp theo thứ tự ưu tiên:
   - `items[].id === input` (UUID profile), hoặc
   - `items[].name` trùng `input` (trim, không phân biệt hoa thường), hoặc
   - `notes` (sau khi bỏ lớp bọc untrusted) có chứa `input` như một token phân tách bởi `|` (thường là trường `[0]` user Facebook), hoặc
   - `name` chứa `input` (khớp một phần) — chỉ nhận nếu duy nhất một kết quả.
2. Phần nào không tìm thấy → báo rõ phần đó, bỏ qua phần đó (các phần hợp lệ khác vẫn chạy). Phần nào mơ hồ (nhiều kết quả) → liệt kê tên + id cho người dùng chọn, tạm bỏ qua phần đó.
3. Lấy `id` profile cho từng phần hợp lệ. Không in notes/mật khẩu.
4. Trước khi chạy song song, phải **resolve xong id cho tất cả các phần** (và kiểm tra trạng thái/tab/reload của từng profile — mục 3) rồi mới bắt đầu tính giờ cho từng luồng.

## 3. Mở profile và tab Facebook (cho từng luồng)

1. Với mỗi profile: **kiểm tra proxy trước khi mở** theo mục “Mở profile — kiểm tra proxy trước (tự đổi IP gốc nếu die)” trong [../SKILL.md](../SKILL.md):
   - Không dùng proxy → bỏ qua. Có proxy: `check_proxies({ids:[proxy_id]})` tối đa **3 lần**; nếu cả 3 lần đều die → đọc `keyproxy` từ `config/settings.json`, tìm đơn CloudSale khớp `ip:port` (GET `/api/client/proxy/orders`) rồi gọi `POST /api/client/proxy/orders/check-replace-ip` với `{orderId, proxyId}` (đổi IP gốc miễn phí, 15 phút/lần/con, proxy giữ nguyên), chờ ~2–4 giây và `check_proxies` lại (tối đa 2 lần).
   - Nếu proxy vẫn die / thiếu `keyproxy` / không tìm thấy đơn CloudSale / API lỗi → **báo lỗi cho người dùng, bỏ qua luồng đó, không mở profile**. Nếu proxy sống → tiếp tục.
   - Sau đó nếu profile chưa chạy (`status` khác `running`): `launch_profile({id})`. Nếu đang chạy thì dùng luôn.
2. `tabs({id, action:"list"})`:
   - **Đã có tab Facebook** (URL chứa `facebook.com`, ưu tiên tab đang ở trang chủ `www.facebook.com/` hoặc `facebook.com/?checkpoint_src=any`): `tabs({id, action:"select", index:<index>})` để chọn tab đó. Nếu tab Facebook sẵn có đang ở trang khác (profile, watch, marketplace…), vẫn dùng profile đó để mở trang chủ bằng `visit_url({id, url:"https://www.facebook.com/"})`.
   - **Chưa có tab Facebook nào:** `visit_url({id, url:"https://www.facebook.com/"})` để mở tab mới.
3. Kiểm tra trạng thái trang chủ bằng `get_page_text({id, max_chars:600})` / `grep` / `tabs` / `screenshot`:
   - Nếu là trang đăng nhập (`/login`), checkpoint xác minh người thật: **báo người dùng profile đó chưa sẵn sàng (cần đăng nhập/xác minh tay), giữ profile mở (không `stop_profile`) để người dùng kiểm tra, bỏ qua luồng đó** — không tự đăng nhập, không tự vượt xác minh ở slash này; các luồng khác vẫn chạy.
   - **Nếu tab Facebook bị treo ở logo / trang trắng / load mãi / lag (text rỗng, snapshot rỗng, ảnh chỉ có logo Facebook + vòng xoay):** **đóng tab cũ và mở tab facebook.com mới**, tối đa **3 lần** cho mỗi profile. Mỗi lần: `tabs({id, action:"list"})` → tìm tab Facebook đang treo → `tabs({id, action:"close", index:<index>})` → mở tab mới bằng `tabs({id, action:"new", url:"https://www.facebook.com/"})` (hoặc `visit_url({id, url:"https://www.facebook.com/"})`) → chờ ngẫu nhiên ~3–6 giây → kiểm tra lại (text có `Facebook Menu`/`Feed posts`…, URL trang chủ, không còn màn logo). Số lần đóng tab cũ + mở tab mới tính chung, **không quá 3 lần**. Nếu sau 3 lần vẫn treo/trắng/lag không có feed → **thông báo lỗi cho người dùng (profile nào, tab treo ở logo/không tải được) và GIỮ profile đó mở (không `stop_profile`) để người dùng kiểm tra**, bỏ qua luồng đó; không thử thêm nữa.
   - Feed trống/không tải được bài nào sau khi đã load bình thường → báo cáo và bỏ qua luồng đó (không spam reload).
3b. **Kiểm tra đang thao tác dưới danh nghĩa trang cá nhân (không phải Page)** theo mục “Luôn làm việc dưới danh nghĩa trang cá nhân — tự chuyển khỏi Page” trong [../SKILL.md](../SKILL.md): nếu đang ở Page (tên góc phải trên khác tên profile, menu trái có “Bảng điều khiển cho người sáng tạo/Trình quản lý quảng cáo…”) → mở menu tài khoản góc phải trên → chọn **trang cá nhân có tên trùng `name` profile** (hoặc “Xem tất cả trang cá nhân” → chọn trang cá nhân, không chọn Page) → chờ 2–5 giây, xác nhận đã về trang cá nhân. Không chuyển được/không xác định được → **thông báo, giữ profile mở, bỏ qua luồng đó** (không lướt dưới danh nghĩa Page).
4. **F5 / tải lại trang + bấm nút Home trước khi lướt (cho từng luồng — chỉ làm khi trang đã ở feed bình thường):**
   - Gọi `navigate({id, action:"reload"})` (hoặc `press_key({id, key:"F5"})`) để tải lại trang chủ, chờ ngẫu nhiên ~2–5 giây cho trang tải xong, kiểm tra lại vẫn ở feed (URL trang chủ, text có `Facebook Menu`/`Feed posts`…). Nếu sau bước này tab lại treo logo/trắng/lag bất thường → áp dụng quy tắc ở bước 3: **đóng tab cũ + mở tab facebook.com mới, tối đa 3 lần** (không được nữa thì thông báo lỗi và giữ profile mở).
   - **Sau đó bấm nút Home (biểu tượng ngôi nhà trên thanh điều hướng Facebook ở đầu trang) đúng 1 lần** để load lại bài viết mới: tìm link Home qua `snapshot`/`find({id, text:"Home"|"Trang chủ", role:"link"})` rồi `act` click, hoặc `click_element({id, selector:"a[aria-label='Home'], a[aria-label='Trang chủ'], a[href='/']"})`; nếu bản UI khác không thấy, chụp `screenshot` để xác định đúng nút Home trên thanh điều hướng rồi click. Chờ ngẫu nhiên ~2–5 giây cho bảng tin tải lại, kiểm tra vẫn ở feed (URL trang chủ, text có `Facebook Menu`/`Home`/`Feed posts`).
   - **Mỗi luồng chỉ đặt `T0` của riêng nó sau khi profile đó đã F5 xong VÀ bấm Home xong** (các luồng độc lập, không chờ nhau ngoài bước resolve ban đầu).

## 4. Hành động nuôi — chu kỳ ngẫu nhiên 2–4 phút 30 giây, cư xử như người thật

- **Thời lượng chu kỳ ngẫu nhiên 120–270 giây (2 phút đến 4 phút 30 giây):** trước khi bắt đầu mỗi luồng, chọn ngẫu nhiên `duration = random(120, 270)` giây (có thể lẻ đến 0,1 giây; **không cố định 180 giây**, không làm tròn về một giá trị quen thuộc). Mỗi luồng có `duration` riêng. Đặt `T0 = now`; kiểm tra `elapsed = now - T0` của từng luồng sau mỗi hành động; khi `elapsed` của luồng đó `>= duration` thì luồng đó kết thúc (nếu đang xem dở 1 bài thì đóng/back về feed rồi dừng). Ghi lại `duration` và giờ bắt đầu/kết thúc thực tế của từng luồng.
- **Chạy song song nhiều luồng (khi input có dấu phẩy):** chạy đồng thời 2–3 luồng trong cùng một lần gọi `execute` (ví dụ `Promise.allSettled` các hàm async theo `id` của từng profile). Mỗi luồng có **trạng thái và tham số ngẫu nhiên riêng** (`T0`, `duration` 120–270 giây, `likeTarget`, `photoTarget`, `nextPhotoAt`, `nextLikeAt`, pixel cuộn, thời gian nghỉ, thời lượng xem, bộ đếm…) và **mọi tool call phải truyền đúng `id` profile của luồng đó**. Các luồng không dùng chung biến trạng thái, không thao tác chéo sang profile khác; một luồng lỗi/dừng không làm dừng các luồng còn lại. Tổng thời gian tường của cả đợt xấp xỉ thời lượng của luồng dài nhất (tối đa ~4 phút 30 giây) vì các luồng chạy song song.
- **Chạy liên tục, không để đứt quãng:** toàn bộ vòng lặp `duration` của mỗi luồng (120–270 giây) phải nằm trong **một lần gọi Code Mode `execute` duy nhất** (hàm ngủ = gọi `wait_for({id, text:"__zzz_never__", timeout_ms})` rồi bắt lỗi timeout, hoặc `Start-Sleep` trong shell chỉ khi không thể gộp). Không chia thành nhiều lần gọi tool có khoảng “suy nghĩ” của model ở giữa — thời gian giữa các tool call vẫn bị tính vào `duration` và sẽ tạo khoảng trống không thao tác. Nếu bắt buộc phải chia phần, mỗi phần phải dài (≥ 50 giây) và mọi tham số ngẫu nhiên phải được lên kế hoạch trước để không mất thời gian giữa các phần.
- **Chỉ lướt, xem và thỉnh thoảng like/thả tim (tối đa 0–2 lần/chu kỳ)** — tuyệt đối không comment, share, đăng bài, kết bạn, nhắn tin, không bấm quảng cáo, không nhập liệu, không tải file, không đổi cài đặt.
- **Like/thả tim — tối đa 0 đến 2 lần trong suốt chu kỳ:**
  - Chọn ngẫu nhiên tổng số lần `likeTarget = random(0, 1, 2)` — **có thể là 0** (không bắt buộc phải like). Đếm số lần đã like; **không bao giờ vượt quá 2 lần** dù còn thời gian.
  - Nếu `likeTarget > 0`: tại thời điểm ngẫu nhiên (không trùng lúc đang mở bài ảnh/video, không ngay sát lúc vừa cuộn xong một nhịp), chọn ngẫu nhiên 1 bài viết đang hiện trên feed (ưu tiên bài thường; tránh bài “Sponsored”/“Được tài trợ”/quảng cáo, tránh bài đã like trước đó trong chu kỳ).
  - Tìm nút Like/Thích (hoặc nút reaction) trong bài qua `snapshot`/`find({text:"Thích"|"Like", role:"button"})` rồi `act` click **đúng 1 lần** (hoặc thả tim nếu chọn được biểu tượng cảm xúc Tim). Chỉ like 1 lần cho mỗi bài, không bấm lại để bỏ like/unlike.
  - Sau khi like, kiểm tra nhẹ (`diff`/text) xem nút đã đổi trạng thái chưa; nếu click trượt hoặc trúng chỗ khác thì bỏ qua, không cố bấm lại nhiều lần.
- **Chỉ cuộn XUỐNG, không bao giờ cuộn lên lại:**
  - Tuyệt đối **không gọi `scroll` với `direction:"up"`** (kể cả cuộn lên nhẹ, kể cả khi đang xem video/bài dài). Mọi lệnh cuộn đều là `scroll({id, direction:"down", pixels:<random>})`.
  - **Mỗi nhịp cuộn xuống hẳn tới bài kế tiếp**, không cuộn nhỏ giật cục: `scroll({id, direction:"down", pixels:<random 650–1350>})` — mỗi lần đủ xa để qua khoảng 1 bài (không dùng pixel nhỏ kiểu 200–500), không lặp lại cùng pixel, không dùng một khoảng cách cố định. Khi không đang xem bài, sau mỗi nhịp nghỉ đọc bài rồi cuộn tiếp; khoảng 8–30 nhịp tuỳ `duration` của chu kỳ (trừ thời gian xem bài). Nếu chạm cuối trang (`at_end:true`) thì chờ bài mới tải thêm rồi tiếp tục cuộn xuống, không cuộn ngược lên.
  - Giữa các nhịp cuộn có **nghỉ ngẫu nhiên** để đọc bài: mỗi lần chọn một số ngẫu nhiên khác nhau trong khoảng ~2,5–7 giây (thỉnh thoảng ~8–13 giây), chờ bằng shell `Start-Sleep -Seconds <n>` (có thể lẻ 0,1 giây) hoặc tool call; không dùng `setTimeout`.
- **Thỉnh thoảng xem bài ảnh/video — 0 đến 2 lần trong mỗi chu kỳ:** chọn ngẫu nhiên `photoTarget = random(0, 1, 2)` — **có thể là 0** (không xem bài nào). Đếm số lần đã xem, không vượt quá `photoTarget` (tối đa 2 lần). Nếu `photoTarget > 0`: thời điểm bấm **ngẫu nhiên** (không theo lịch cố định: lần đầu sau ~15–40 giây, sau mỗi lần xem xong thì lướt xuống tiếp ~15–45 giây rồi mới bấm bài kế), chọn ngẫu nhiên một bài có hình ảnh/video đang hiện trên feed; **chỉ bắt đầu xem nếu còn đủ thời gian cho thời lượng xem + ~8–10 giây thoát về feed trước khi hết `duration`** (nếu không đủ thì bỏ qua lượt xem đó):
  - Cách bấm: thử `click_element({id, selector})` với liên kết ảnh/video của bài trong feed — gợi ý selector `div[role="feed"] a[href*="/photo"]`, `div[role="feed"] a[href*="/watch"]`, `div[role="feed"] a[href*="/reel/"]`, `div[role="feed"] a[href*="/videos/"]`; hoặc dùng `snapshot`/`find` để lấy ref của ảnh/link/video trong một bài rồi `act` click.
  - Nếu bấm không mở được gì (không đổi URL/nội dung, chỉ vào trang cá nhân…) → bỏ qua, tiếp tục lướt xuống; không cố bấm nhiều lần vào cùng chỗ.
  - **Xem 15–50 giây:** mỗi lần chọn một số ngẫu nhiên `watch = random(15.0–50.0)` giây; chờ đủ số giây đó (chia thành vài lần `Start-Sleep` với độ dài cũng ngẫu nhiên, không lặp lại con số cũ). Trong lúc xem không like/comment (like/thả tim chỉ làm khi đang ở feed, không làm trong lúc xem bài), không cuộn lên; nếu là video dài và cần thì chỉ cuộn xuống nhẹ trong trang video (không bắt buộc).
  - **Thoát:** nếu là trình xem ảnh dạng modal → `press_key({id, key:"Escape"})` hoặc bấm nút đóng; nếu đã sang trang khác → `navigate({id, action:"back"})` hoặc `visit_url({id, url:"https://www.facebook.com/"})`. Chờ ngẫu nhiên ~1,5–4 giây, xác nhận đã về feed (URL trang chủ, text có `Facebook Menu`/`Home`/`Feeds`…) rồi tiếp tục cuộn xuống.
- **Thời gian mọi hành động phải ngẫu nhiên, không giống nhau:** mỗi lần nghỉ, mỗi pixel cuộn, mỗi thời điểm bấm bài, mỗi thời lượng xem bài đều lấy số ngẫu nhiên mới trong khoảng của nó; **không lặp lại cùng một giá trị ở hai hành động liên tiếp**, không theo chu kỳ/khuôn mẫu cố định (ví dụ đừng lần nào cũng nghỉ đúng 3 giây rồi cuộn đúng 900px). Không thao tác dồn dập trong một giây; không bấm nhiều chỗ cùng lúc.
- **Kết thúc chu kỳ (`elapsed >= duration`) — tự tắt profile:** đảm bảo tab đang ở feed (đóng/back nếu đang xem bài), rồi gọi **`stop_profile({id})`** để đóng profile; xác nhận profile đã dừng (`status: stopped`) trước khi báo cáo.
- **Ngoại lệ checkpoint / tab treo lỗi — giữ profile lại, không tắt:** nếu trong lúc chạy (kể cả đầu phiên) profile gặp **checkpoint / xác minh bảo mật** (URL `/checkpoint/...`, “xác nhận bạn là người thật”, captcha chặn, trang yêu cầu xác minh…): **dừng ngay các thao tác trên profile đó, thông báo cho người dùng (tên + id profile, màn hình đang hiện gì) và TUYỆT ĐỐI KHÔNG gọi `stop_profile`** — giữ profile đó mở để người dùng tự kiểm tra. Luồng đó dừng tại đây; các luồng khác vẫn chạy bình thường. Trường hợp đầu phiên chưa đăng nhập (`/login`), hoặc tab treo logo/trắng/lag đã đóng tab cũ + mở tab facebook.com mới tối đa 3 lần mà vẫn lỗi, cũng thông báo và giữ profile mở, không tắt.

## 5. Báo cáo kết quả

Báo gọn **cho từng luồng/profile** (nếu chạy nhiều luồng song song thì bảng tổng hợp có một khối/cột riêng cho từng profile, kèm ghi chú các luồng chạy song song tối đa 3). Mỗi profile gồm:
- Profile đã dùng: tên + id; tab Facebook đã dùng (tab có sẵn hay mở mới).
- Thời gian: bắt đầu, kết thúc, thời lượng mục tiêu `duration` đã chọn ngẫu nhiên (120–270 giây) và tổng thời lượng thực tế.
- Số nhịp cuộn xuống (chỉ cuộn xuống, không cuộn lên), tổng quãng đã lướt; khoảng thời gian nghỉ giữa các nhịp (cho thấy có ngẫu nhiên, không lặp y hệt).
- Xác nhận đã F5/tải lại trang và bấm nút Home 1 lần trước khi lướt.
- Danh sách bài ảnh/video đã bấm xem (0–2 lần, đối chiếu `photoTarget`; số thứ tự, loại ảnh/video nếu biết) và thời gian xem mỗi bài (giây), có thoát về feed thành công không.
- Số lần like/thả tim đã thực hiện (0–2, đối chiếu `likeTarget`), bài nào/thời điểm nếu biết, đã like thành công chưa.
- Bất thường gặp phải (captcha/checkpoint/login, bài không mở được, feed lỗi…); trạng thái cuối của profile: **đã tự tắt (`stop_profile`)** hay **đang giữ mở do checkpoint/chưa đăng nhập để người dùng kiểm tra**.
- **Không in** mật khẩu, 2FA, secret hay chuỗi notes.
