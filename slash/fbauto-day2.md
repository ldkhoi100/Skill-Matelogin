# /fbauto-day2 — Nuôi Facebook Day 2 (lướt feed + xem Reels tự động)

> File quy trình của skill `mate-auto` — agent phải nạp [../SKILL.md](../SKILL.md) trước (checklist MCP/MateLogin, cách gọi tool, quy tắc bảo mật, cách chờ trong Code Mode).

Nuôi Facebook tự động cho profile **đã đăng nhập sẵn** trong chu kỳ **ngẫu nhiên 5–8 phút**: F5/tải lại trang chủ rồi bấm nút Home 1 lần; khoảng **65% thời gian lướt bài viết ở trang chủ** (chỉ cuộn xuống, thỉnh thoảng bấm xem **3–5 bài ảnh/video**, mỗi bài 15–50 giây), khoảng **35% thời gian lướt thước phim/Reel ở `https://www.facebook.com/reel/?s=tab`** (mỗi reel xem ngẫu nhiên hoàn toàn **5–30 giây**, sau đó bấm **nút icon mũi tên xuống** trên giao diện Reels — không dùng scroll — để sang reel khác); **like/thả tim 2–3 lần** ở bài viết/feed và **like thêm reel ngẫu nhiên 1–3 lần**; hết giờ tự tắt profile (trừ checkpoint/lỗi tab treo thì thông báo và giữ profile mở).

Tuân thủ nguyên tắc chung trong [../SKILL.md](../SKILL.md) (bỏ lớp bọc untrusted content, không in mật khẩu/notes, không có `setTimeout` trong Code Mode — chờ bằng `wait_for` timeout hoặc shell `Start-Sleep`, MateLogin phải đang mở).

## 1. Input

- Input là **tên profile**, **id profile**, hoặc **user/id Facebook nằm trong notes**.
- **Nhiều profile — chạy song song tối đa 3 luồng:** nếu input có **dấu phẩy `,`** → tách thành danh sách (trim từng phần, bỏ phần rỗng). Mỗi phần là một luồng riêng:
  - **2–3 phần** → chạy **đồng thời** cả 2–3 luồng (mỗi luồng một profile, chu kỳ ngẫu nhiên 5–8 phút riêng, tham số ngẫu nhiên riêng).
  - **Nhiều hơn 3 phần** → chia thành các đợt, mỗi đợt tối đa **3 luồng song song**; đợt sau chỉ bắt đầu khi đợt trước xong hết.
  - **1 phần** (không có dấu phẩy) → 1 luồng như bình thường.
- Ví dụ: `/fbauto-day2: profileA, profileB, profileC` → 3 luồng song song.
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
   - **Đã có tab Facebook** (URL chứa `facebook.com`, ưu tiên tab đang ở trang chủ `www.facebook.com/` hoặc `facebook.com/?checkpoint_src=any`): `tabs({id, action:"select", index:<index>})` để chọn tab đó. Nếu tab Facebook sẵn có đang ở trang khác (profile, watch, reel, marketplace…), vẫn dùng profile đó để mở trang chủ bằng `visit_url({id, url:"https://www.facebook.com/"})`.
   - **Chưa có tab Facebook nào:** mở tab mới `https://www.facebook.com/` (`tabs({id, action:"new", url:"https://www.facebook.com/"})` rồi chọn tab, hoặc `visit_url({id, url:"https://www.facebook.com/"})`).
3. Kiểm tra trạng thái trang chủ bằng `get_page_text({id, max_chars:600})` / `grep` / `tabs` / `screenshot`:
   - Nếu là trang đăng nhập (`/login`), checkpoint xác minh người thật: **báo người dùng profile đó chưa sẵn sàng (cần đăng nhập/xác minh tay), giữ profile mở (không `stop_profile`) để người dùng kiểm tra, bỏ qua luồng đó** — không tự đăng nhập, không tự vượt xác minh ở slash này; các luồng khác vẫn chạy.
   - **Nếu tab Facebook bị treo ở logo / trang trắng / load mãi / lag (text rỗng, snapshot rỗng, ảnh chỉ có logo Facebook + vòng xoay):** **đóng tab cũ và mở tab facebook.com mới**, tối đa **3 lần** cho mỗi profile. Mỗi lần: `tabs({id, action:"list"})` → tìm tab Facebook đang treo → `tabs({id, action:"close", index:<index>})` → mở tab mới `tabs({id, action:"new", url:"https://www.facebook.com/"})` (hoặc `visit_url({id, url:"https://www.facebook.com/"})`) → chọn tab mới → chờ ngẫu nhiên ~3–6 giây → kiểm tra lại (text có `Facebook Menu`/`Feed posts`…, URL trang chủ, không còn màn logo). Số lần đóng tab cũ + mở tab mới tính chung, **không quá 3 lần**. Nếu sau 3 lần vẫn treo/trắng/lag không có feed → **thông báo lỗi cho người dùng (profile nào, tab treo ở logo/không tải được) và GIỮ profile đó mở (không `stop_profile`) để người dùng kiểm tra**, bỏ qua luồng đó; không thử thêm nữa.
   - Feed trống/không tải được bài nào sau khi đã load bình thường → báo cáo và bỏ qua luồng đó (không spam reload).
3b. **Kiểm tra đang thao tác dưới danh nghĩa trang cá nhân (không phải Page)** theo mục “Luôn làm việc dưới danh nghĩa trang cá nhân — tự chuyển khỏi Page” trong [../SKILL.md](../SKILL.md): nếu đang ở Page (tên góc phải trên khác tên profile, menu trái có “Bảng điều khiển cho người sáng tạo/Trình quản lý quảng cáo…”) → mở menu tài khoản góc phải trên → chọn **trang cá nhân có tên trùng `name` profile** (hoặc “Xem tất cả trang cá nhân” → chọn trang cá nhân, không chọn Page) → chờ 2–5 giây, xác nhận đã về trang cá nhân. Không chuyển được/không xác định được → **thông báo, giữ profile mở, bỏ qua luồng đó** (không lướt dưới danh nghĩa Page).
4. **F5 / tải lại trang + bấm nút Home trước khi lướt (chỉ làm khi trang đã ở feed bình thường):**
   - Gọi `navigate({id, action:"reload"})` (hoặc `press_key({id, key:"F5"})`) để tải lại trang chủ, chờ ngẫu nhiên ~2–5 giây cho trang tải xong, kiểm tra lại vẫn ở feed. Nếu sau bước này tab lại treo logo/trắng/lag bất thường → áp dụng quy tắc ở bước 3: **đóng tab cũ + mở tab facebook.com mới, tối đa 3 lần** (không được nữa thì thông báo lỗi và giữ profile mở).
   - **Sau đó bấm nút Home (biểu tượng ngôi nhà trên thanh điều hướng Facebook ở đầu trang) đúng 1 lần** để load lại bài viết mới: tìm link Home qua `snapshot`/`find({id, text:"Home"|"Trang chủ", role:"link"})` rồi `act` click, hoặc `click_element({id, selector:"a[aria-label='Home'], a[aria-label='Trang chủ'], a[href='/']"})`; nếu bản UI khác không thấy, chụp `screenshot` để xác định đúng nút Home rồi click. Chờ ngẫu nhiên ~2–5 giây cho bảng tin tải lại, kiểm tra vẫn ở feed.
   - **Mỗi luồng chỉ đặt `T0` của riêng nó sau khi profile đó đã F5 xong VÀ bấm Home xong** (các luồng độc lập, không chờ nhau ngoài bước resolve ban đầu).

## 4. Hành động nuôi — chu kỳ ngẫu nhiên 5–8 phút (65% feed / 35% Reels), cư xử như người thật

- **Thời lượng chu kỳ ngẫu nhiên 300–480 giây (5 đến 8 phút):** trước khi bắt đầu mỗi luồng, chọn ngẫu nhiên `duration = random(300, 480)` giây (có thể lẻ đến 0,1 giây; không cố định). Mỗi luồng có `duration` riêng. Đặt `T0 = now`; kiểm tra `elapsed = now - T0` của từng luồng sau mỗi hành động; khi `elapsed >= duration` thì luồng đó kết thúc. Ghi lại `duration` và giờ bắt đầu/kết thúc thực tế của từng luồng.
- **Phân bổ 65% lướt bài viết / 35% lướt thước phim — có thể tuần tự HOẶC xen kẽ:**
  - `feedBudget = duration * 0.65` (65%, khoảng 195–312 giây) — tổng thời gian **Phase A: lướt bài viết ở trang chủ**.
  - `reelBudget = duration * 0.35` (35%, khoảng 105–168 giây) — tổng thời gian **Phase B: lướt thước phim/Reel ở `https://www.facebook.com/reel/?s=tab`**.
  - **Thứ tự linh hoạt — chọn một trong hai kiểu (có thể chọn ngẫu nhiên hoặc theo yêu cầu người dùng):**
    - **Tuần tự:** Phase A (feed) hết `feedBudget` → rồi Phase B (Reels) cho tới hết `duration`.
    - **Xen kẽ:** chia chu kỳ thành nhiều đoạn luân phiên A ↔ B (ví dụ 2–4 lần chuyển qua lại: A1 → B1 → A2 → B2… hoặc B1 → A1 → B2 → A2…). Mỗi đoạn có thời lượng ngẫu nhiên; cộng dồn thời gian thực tế của tất cả đoạn feed phải đạt ~`feedBudget` (65%) và của tất cả đoạn Reels đạt ~`reelBudget` (35%), đoạn cuối kết thúc đúng khi `elapsed >= duration`.
  - **Chuyển phase:** khi hết thời lượng đoạn hiện tại (nếu đang xem dở 1 bài ảnh/video thì đóng/back về feed trước) → sang phase kia. Vào Reels: dùng tab Reels sẵn có hoặc `visit_url({id, url:"https://www.facebook.com/reel/?s=tab"})` (mở tab mới nếu chưa có). Quay lại feed: `tabs` chọn tab feed sẵn có hoặc `visit_url({id, url:"https://www.facebook.com/"})`; chỉ giữ tối đa 1 tab feed + 1 tab Reels (tránh mở trùng nhiều tab). F5 + bấm Home **chỉ làm 1 lần duy nhất ở đầu chu kỳ**; mỗi lần quay lại feed không cần F5/Home lại. Khi đang ở feed thì chỉ lướt feed; khi đang ở Reels thì chỉ lướt Reels. **Không cuộn lên ở bất kỳ phase nào.**
  - Nếu chọn kiểu xen kẽ: các quy tắc của Phase A áp dụng mỗi khi đang ở feed, của Phase B áp dụng mỗi khi đang ở Reels; hạn mức `photoTarget` (3–5 bài ảnh/video), `likeTarget` (2–3 like feed) tính tổng cả chu kỳ ở các đoạn feed, `reelLikeTarget` (1–3 like reel) tính tổng ở các đoạn Reels.
- **Chạy song song nhiều luồng (khi input có dấu phẩy):** chạy đồng thời 2–3 luồng trong cùng một lần gọi `execute` (ví dụ `Promise.allSettled` các hàm async theo `id` của từng profile). Mỗi luồng có **trạng thái và tham số ngẫu nhiên riêng** (`T0`, `duration` 300–480 giây, `feedBudget`, `reelBudget`, `likeTarget`, `photoTarget`, `nextPhotoAt`, `nextLikeAt`, pixel cuộn, thời gian nghỉ, thời lượng xem từng bài/reel, bộ đếm…) và **mọi tool call phải truyền đúng `id` profile của luồng đó**. Các luồng không dùng chung biến trạng thái, không thao tác chéo sang profile khác; một luồng lỗi/dừng không làm dừng các luồng còn lại. Tổng thời gian tường của cả đợt xấp xỉ thời lượng của luồng dài nhất (tối đa ~8 phút) vì các luồng chạy song song.
- **Chạy liên tục, không để đứt quãng:** toàn bộ vòng lặp `duration` của mỗi luồng (300–480 giây) phải nằm trong **một lần gọi Code Mode `execute` duy nhất** (hàm ngủ = gọi `wait_for({id, text:"__zzz_never__", timeout_ms})` rồi bắt lỗi timeout). Không chia thành nhiều lần gọi tool có khoảng “suy nghĩ” của model ở giữa — thời gian giữa các tool call vẫn bị tính vào `duration` và sẽ tạo khoảng trống không thao tác. Nếu bắt buộc phải chia phần, mỗi phần phải dài và mọi tham số ngẫu nhiên phải được tính trước để không mất thời gian giữa các phần.
- **Chỉ lướt, xem, like/thả tim (2–3 lần/chu kỳ)** — tuyệt đối không comment, share, đăng bài, kết bạn, nhắn tin, không bấm quảng cáo, không nhập liệu, không tải file, không đổi cài đặt.

### Phase A — lướt bài viết ở trang chủ (65%, ~195–312 giây)

- **Chỉ cuộn XUỐNG, không bao giờ cuộn lên lại:** tuyệt đối không gọi `scroll` với `direction:"up"` (kể cả cuộn lên nhẹ). Mọi lệnh cuộn đều là `scroll({id, direction:"down", pixels:<random>})`.
- **Mỗi nhịp cuộn xuống hẳn tới bài kế tiếp**, không cuộn nhỏ giật cục: `scroll({id, direction:"down", pixels:<random 650–1350>})` — mỗi lần đủ xa để qua khoảng 1 bài (không dùng pixel nhỏ kiểu 200–500), không lặp lại cùng pixel, không dùng một khoảng cách cố định. Khi không đang xem bài, sau mỗi nhịp nghỉ đọc bài rồi cuộn tiếp; khoảng 15–45 nhịp tuỳ `feedBudget` (trừ thời gian xem bài). Nếu chạm cuối trang (`at_end:true`) thì chờ bài mới tải thêm rồi tiếp tục cuộn xuống, không cuộn ngược lên.
- Giữa các nhịp cuộn có **nghỉ ngẫu nhiên** để đọc bài: mỗi lần chọn một số ngẫu nhiên khác nhau trong khoảng ~2,5–7 giây (thỉnh thoảng ~8–13 giây), chờ bằng `wait_for` timeout hoặc shell `Start-Sleep -Seconds <n>`; không dùng `setTimeout`.
- **Xem bài ảnh/video trên feed — 3 đến 5 lần trong chu kỳ:** chọn ngẫu nhiên `photoTarget = random(3, 4, 5)` (3, 4 hoặc 5 lần). Đếm số lượt xem **thành công**, không vượt quá `photoTarget`. Thời điểm bấm **ngẫu nhiên** trong Phase A (không theo lịch cố định; cách nhau khoảng ~15–40 giây lướt), chọn ngẫu nhiên một bài có hình ảnh/video đang hiện trên feed:
  - **Chỉ bắt đầu xem nếu còn đủ thời gian cho thời lượng xem + ~8–10 giây thoát về feed trước khi hết thời gian feed còn lại** (hết đoạn feed hiện tại nếu đang xen kẽ, hoặc hết `feedBudget` nếu chạy tuần tự) — nếu không đủ thì thôi, chuyển sang đoạn kế/Phase B.
  - Cách bấm: thử `click_element({id, selector})` với liên kết ảnh/video của bài trong feed — gợi ý selector `a[href*='photo/?fbid=']`, `a[href*='/watch']`, `a[href*='/reel/']`, `a[href*='/videos/']`; hoặc dùng `snapshot`/`find` để lấy ref của ảnh/link/video trong một bài rồi `act` click.
  - **Xem 15–50 giây:** mỗi lần chọn một số ngẫu nhiên `watch = random(15.0–50.0)` giây; chờ đủ số giây đó (chia thành vài đoạn chờ với độ dài cũng ngẫu nhiên, không lặp lại con số cũ). Trong lúc xem không like/comment, không cuộn lên.
  - Nếu bấm không mở được gì (URL không đổi sang `/photo/` `/watch` `/reel` `/videos/`, chỉ về trang cá nhân…) → **không tính là lượt xem thành công**; bỏ qua bài đó, lướt tiếp và thử bài ảnh/video khác ở lượt kế (tổng số lần thử không quá `photoTarget + 2`), cố gắng đạt đủ `photoTarget` lượt xem thành công. Nếu hết Phase A vẫn chưa đủ (do link không mở được) → ghi rõ số lượt thực tế trong báo cáo.
  - **Thoát:** nếu là trình xem ảnh dạng modal → `press_key({id, key:"Escape"})` hoặc bấm nút đóng; nếu đã sang trang khác → `navigate({id, action:"back"})` hoặc `visit_url({id, url:"https://www.facebook.com/"})`. Chờ ngẫu nhiên ~1,5–4 giây, xác nhận đã về feed (URL trang chủ, text có `Facebook Menu`/`Home`/`Feeds`…) rồi tiếp tục cuộn xuống.

### Phase B — lướt thước phim/Reel ở `https://www.facebook.com/reel/?s=tab` (35%, ~105–168 giây)

- **Chuyển sang Reels:** khi hết `feedBudget`, gọi `visit_url({id, url:"https://www.facebook.com/reel/?s=tab"})` (hoặc mở tab mới với URL đó nếu cần), chờ ngẫu nhiên ~2–5 giây cho trang Reels tải xong. Kiểm tra URL tab chứa `/reel` và trang đang hiển thị thước phim (video/Reel), không phải màn login/checkpoint.
- **Lỗi khi mở Reels:** nếu gặp `/login`/`/checkpoint` → thông báo, giữ profile mở, dừng luồng. Nếu tab treo logo/trắng/lag → áp dụng quy tắc: **đóng tab cũ + mở tab mới với `https://www.facebook.com/reel/?s=tab`, tối đa 3 lần** (tính chung cả chu kỳ); vẫn lỗi thì thông báo lỗi cho người dùng và **giữ profile mở (không `stop_profile`)**.
- **Mỗi thước phim xem ngẫu nhiên hoàn toàn 5–30 giây:** với từng reel, chọn ngẫu nhiên `watchReel = random(5.0, 30.0)` giây (có thể lẻ 0,1 giây; không cố định, không lặp lại cùng số ở hai reel liên tiếp). Chờ đủ số giây đó (chia thành các đoạn chờ nhỏ với độ dài ngẫu nhiên khác nhau). Trong lúc xem reel không comment, không mở bình luận, không bấm quảng cáo, không gửi tin.
- **Chuyển sang reel kế tiếp bằng nút icon mũi tên xuống (KHÔNG dùng scroll):** sau khi xem xong 1 reel, bấm **nút icon mũi tên xuống** trên giao diện Reels — nút tròn có biểu tượng chevron/mũi tên hướng xuống nằm ở cạnh phải reel, ngay dưới cụm nút Like/Comment/Share và đối diện nút mũi tên lên (nút có thể có aria-label dạng “Next”/“Next reel”/“Scroll to next”/“Video tiếp theo”). Cách làm: `snapshot`/`find({id, role:"button"})` tìm nút này → lấy ref → `act({id, ref, kind:"click"})` **đúng 1 lần**; nếu không xác định được từ snapshot thì `screenshot` để nhìn đúng nút icon mũi tên xuống rồi click. **Không dùng `scroll` và không dùng phím `ArrowDown` để chuyển reel.** Chờ ngẫu nhiên ~1,5–4 giây cho reel mới hiện ra (có thể kiểm tra URL/nội dung đổi), rồi xem reel kế với thời lượng ngẫu nhiên 5–30 giây mới.
- **Chỉ bắt đầu reel mới nếu còn đủ thời gian cho `watchReel` (tối thiểu 5 giây) trước khi hết `duration`;** nếu không đủ thì chờ nốt thời gian còn lại của reel hiện tại rồi kết thúc chu kỳ. Không tua/nhảy reel liên tục không xem.
- **Like reel (thêm 1–3 lần):** trong Phase B, thực hiện like thêm ngẫu nhiên **1–3 lần** cho các reel đang xem — xem chi tiết ở mục “Like/thả tim reel — thêm ngẫu nhiên 1 đến 3 lần” bên dưới. Mỗi reel chỉ like tối đa 1 lần, like sau khi đã xem reel đó (trước khi bấm nút icon xuống sang reel kế); không bấm lại để bỏ like, không like cùng một reel 2 lần.

### Like/thả tim ở feed — 2 đến 3 lần (Phase A)

- Chọn ngẫu nhiên `likeTarget = random(2, 3)` (2 hoặc 3 lần) cho các bài viết ở **Phase A (feed)**. Đếm số lần like thành công; **không vượt quá `likeTarget`**, mỗi bài chỉ like tối đa 1 lần, không bấm lại để bỏ like/unlike.
- Thời điểm ngẫu nhiên, không trùng lúc đang mở/xem bài ảnh/video; like bài viết khi đang ở feed giữa hai nhịp cuộn.
- Chọn ngẫu nhiên 1 bài viết đang hiện; **tránh bài/cột quảng cáo “Sponsored”/“Được tài trợ”**; tránh bài đã like trước đó trong chu kỳ.
- Tìm nút Like/Thích (hoặc nút reaction) qua `snapshot`/`find({text:"Thích"|"Like", role:"button"})` rồi `act` click **đúng 1 lần** (hoặc thả tim nếu chọn được biểu tượng cảm xúc Tim). Sau khi like kiểm tra nhẹ (`diff`/text) xem nút đã đổi trạng thái chưa; nếu click trượt hoặc không tìm thấy nút Like thì bỏ qua lượt đó, không cố bấm lại nhiều lần.
- Rải likeTarget lần ngẫu nhiên trong Phase A; nếu hết Phase A chưa đạt đủ vì không tìm thấy nút Like → ghi rõ số lần thực tế trong báo cáo (không like bù sang reel kiểu thay thế; reel có quota riêng bên dưới).

### Like/thả tim reel — thêm ngẫu nhiên 1 đến 3 lần (Phase B)

- Chọn ngẫu nhiên `reelLikeTarget = random(1, 2, 3)` — **like thêm 1–3 lần** cho các reel trong Phase B (tách riêng, cộng thêm vào 2–3 lần like bài viết ở feed Phase A). Đếm số lần like reel thành công; không vượt quá `reelLikeTarget`.
- **Mỗi reel chỉ like tối đa 1 lần**, thực hiện sau khi đã xem reel đó (trong lúc vẫn đang đứng ở reel đó, trước khi bấm nút icon xuống sang reel kế); không like cùng một reel 2 lần, không bấm lại để bỏ like/unlike, tránh reel quảng cáo.
- **Thời điểm/reel nào là ngẫu nhiên:** không like reel nào cố định; chọn ngẫu nhiên `reelLikeTarget` reel trong số các reel sẽ xem (ví dụ bốc ngẫu nhiên thứ tự reel mục tiêu hoặc quyết định ngẫu nhiên tại từng reel sao cho đủ 1–3 lần), không like dồn liên tiếp mọi reel.
- Tìm nút Like/Thích (hoặc nút reaction Tim) của reel qua `snapshot`/`find({text:"Thích"|"Like", role:"button"})` rồi `act` click **đúng 1 lần**; kiểm tra nhẹ (`diff`/text) xem nút đã đổi trạng thái chưa. Nếu click trượt hoặc không tìm thấy nút Like → bỏ qua reel đó, không cố bấm lại nhiều lần; ghi rõ số lần thành công trong báo cáo.

### Thời gian ngẫu nhiên & kết thúc chu kỳ

- **Thời gian mọi hành động phải ngẫu nhiên, không giống nhau:** mỗi lần nghỉ, mỗi pixel cuộn, mỗi thời điểm bấm/xem bài, mỗi thời lượng xem bài/reel, mỗi thời điểm like đều lấy số ngẫu nhiên mới trong khoảng của nó; **không lặp lại cùng một giá trị ở hai hành động liên tiếp**, không theo chu kỳ/khuôn mẫu cố định. Không thao tác dồn dập trong một giây; không bấm nhiều chỗ cùng lúc.
- **Kết thúc chu kỳ (`elapsed >= duration`) — tự tắt profile:** đảm bảo tab đang không ở trình xem ảnh modal (nếu đang mở ảnh thì `Escape`/back về feed trước), rồi gọi **`stop_profile({id})`** để đóng profile; xác nhận profile đã dừng (`status: stopped`) trước khi báo cáo.
- **Ngoại lệ checkpoint / tab treo lỗi — giữ profile lại, không tắt:** nếu trong lúc chạy (kể cả đầu phiên) profile gặp **checkpoint / xác minh bảo mật** (URL `/checkpoint/...`, “xác nhận bạn là người thật”, captcha chặn, trang yêu cầu xác minh…) hoặc tab treo logo/trắng/lag đã đóng tab cũ + mở tab mới tối đa 3 lần mà vẫn lỗi: **dừng ngay các thao tác trên profile đó, thông báo cho người dùng (tên + id profile, màn hình đang hiện gì) và TUYỆT ĐỐI KHÔNG gọi `stop_profile`** — giữ profile đó mở để người dùng tự kiểm tra. Luồng đó dừng tại đây; các luồng khác vẫn chạy bình thường. Trường hợp đầu phiên chưa đăng nhập (`/login`) cũng thông báo và giữ profile mở, không tắt.

## 5. Báo cáo kết quả

Báo gọn **cho từng luồng/profile** (nếu chạy nhiều luồng song song thì bảng tổng hợp có một khối/cột riêng cho từng profile, kèm ghi chú các luồng chạy song song tối đa 3). Mỗi profile gồm:
- Profile đã dùng: tên + id; tab Facebook đã dùng (tab có sẵn hay mở mới).
- Xác nhận đã F5/tải lại trang và bấm nút Home 1 lần trước khi lướt; số lần đóng tab cũ + mở tab mới nếu có (tối đa 3).
- Thời gian: bắt đầu, kết thúc, thời lượng mục tiêu `duration` đã chọn ngẫu nhiên (300–480 giây), `feedBudget` (65%) và `reelBudget` (35%), tổng thời lượng thực tế; **kiểu chạy (tuần tự A→B hay xen kẽ A↔B), số lần chuyển phase**, thời gian thực tế ở feed (Phase A) và Reels (Phase B).
- **Phase A (feed):** số nhịp cuộn xuống (chỉ cuộn xuống, không cuộn lên), tổng quãng đã lướt; khoảng thời gian nghỉ giữa các nhịp (cho thấy có ngẫu nhiên, không lặp y hệt).
- **Xem bài ảnh/video:** `photoTarget` (3–5) và danh sách bài ảnh/video đã xem thành công (số thứ tự, thời gian xem mỗi bài giây, 15–50s), có thoát về feed thành công không; số lần thử không mở được (nếu có).
- **Phase B (Reels — `https://www.facebook.com/reel/?s=tab`):** đã chuyển sang Reels thành công chưa; số thước phim/reel đã xem; thời lượng xem từng reel (giây, 5–30s mỗi reel); đã chuyển reel kế bằng nút icon mũi tên xuống (không dùng scroll) thành công không.
- **Like/thả tim:** `likeTarget` (2–3) ở feed — số lần like thành công; `reelLikeTarget` (1–3) like thêm ở reel — số lần like reel thành công, reel nào/thời điểm nếu biết.
- Bất thường gặp phải (captcha/checkpoint/login, tab treo logo, bài/reel không mở được, feed lỗi…); trạng thái cuối của profile: **đã tự tắt (`stop_profile`)** hay **đang giữ mở do checkpoint/chưa đăng nhập/lỗi tab treo để người dùng kiểm tra**.
- **Không in** mật khẩu, 2FA, secret hay chuỗi notes.
