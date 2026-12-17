# /fbauto-common — Luật chung cho `/fbauto-day1`, `/fbauto-day2`, `/fbauto-full`

> Đọc [../SKILL.md](../SKILL.md) trước, rồi đọc file lệnh cụ thể (`fbauto-day1.md`, `fbauto-day2.md`, `fbauto-full.md`) để lấy tham số chu kỳ/tỷ lệ/mục tiêu.

## 1. Input & resolve profile

- Input: tên profile, id profile, hoặc user/id Facebook trong notes; nhiều profile ngăn cách bởi dấu phẩy `,` (trim, bỏ phần rỗng). Không có input → hỏi người dùng, không đoán.
- Nhiều profile → chạy **song song tối đa 3 luồng/đợt**; >3 phần thì chia đợt, đợt sau bắt đầu khi đợt trước xong. Mỗi phần là một luồng riêng.
- Resolve từng phần: `list_profiles({search: input, page_size:100})`; nếu chưa khớp, lấy toàn bộ theo trang rồi ưu tiên: (1) `id === input`; (2) `name` trùng `input` (không phân biệt hoa thường); (3) `notes` (bỏ wrapper untrusted) có token trùng `input` khi tách `|` (thường `[0]` user FB); (4) `name` chứa `input` — chỉ nhận nếu duy nhất 1 kết quả.
- Không tìm thấy → báo, bỏ qua phần đó. Mơ hồ → liệt kê tên + id cho người dùng chọn, tạm bỏ qua. Không in notes/mật khẩu. Resolve xong id tất cả phần + kiểm tra proxy/tab/reload từng profile rồi mới tính `T0`.

## 2. Mở profile & tab Facebook (cho từng luồng)

1. **Kiểm tra proxy** theo mục “Kiểm tra proxy trước khi mở” trong `SKILL.md` (3 lần die → CloudSale `check-replace-ip` đổi IP gốc, proxy giữ nguyên; check lại tối đa 2 lần; vẫn die/thiếu key/lỗi → báo, bỏ qua luồng, không mở). Sống → `launch_profile({id})` nếu chưa chạy.
2. `tabs({id, action:"list"})`: có tab Facebook → chọn tab (ưu tiên trang chủ); nếu tab Facebook đang ở trang khác → `visit_url({id, url:"https://www.facebook.com/"})`. Chưa có tab → mở `https://www.facebook.com/`.
3. Kiểm tra trang chủ bằng `get_page_text`/`grep`/`tabs`/`screenshot`:
   - `/login` hoặc checkpoint/xác minh → báo profile chưa sẵn sàng, **giữ profile mở (không stop)**, bỏ qua luồng đó; không tự đăng nhập/vượt xác minh.
   - **Tab treo logo/trắng/load mãi/lag** (text & snapshot rỗng, chỉ có logo + vòng xoay) → đóng tab cũ + mở tab facebook.com mới, **tối đa 3 lần chung** (mỗi lần: close tab → `tabs new`/`visit_url` → chọn tab → chờ ngẫu nhiên 3–6s → kiểm tra). Sau 3 lần vẫn lỗi → thông báo, **giữ profile mở**, bỏ qua luồng, không thử thêm. Feed trống sau khi load bình thường → báo cáo, bỏ qua luồng (không spam reload).
4. **Kiểm tra danh nghĩa trang cá nhân** theo mục “Luôn làm việc dưới danh nghĩa trang cá nhân” trong `SKILL.md`: nếu đang ở Page → chuyển về trang cá nhân trùng `name` profile; không chuyển được/không xác định → thông báo, giữ profile mở, bỏ qua luồng (không lướt dưới danh nghĩa Page).
5. **F5/reload + bấm nút Home đúng 1 lần** khi trang đã ở feed bình thường: `navigate({id, action:"reload"})`/F5 → chờ ngẫu nhiên 2–5s → kiểm tra vẫn ở feed (nếu treo lại → quy tắc tab treo tối đa 3 lần). Bấm link Home qua `snapshot`/`find({text:"Home"|"Trang chủ", role:"link"})` hoặc selector `a[aria-label='Home'], a[aria-label='Trang chủ'], a[href='/']` (không thấy thì `screenshot` xác định) → chờ ngẫu nhiên 2–5s → kiểm tra vẫn ở feed. **Mỗi luồng đặt `T0` riêng sau khi F5 và Home xong.**

## 3. Chạy chu kỳ & ngẫu nhiên hoá

- Mỗi luồng chọn `duration = random(min,max)` theo file lệnh (có thể lẻ 0,1s, không cố định); `elapsed = now - T0`; khi `elapsed >= duration` thì kết thúc luồng. Ghi lại `duration`, giờ bắt đầu/kết thúc thực tế.
- Chạy song song 2–3 luồng trong **cùng một lần gọi `execute`** (`Promise.allSettled` theo `id`); mỗi luồng có state/tham số ngẫu nhiên riêng và mọi tool call truyền đúng `id`; một luồng lỗi không dừng luồng khác.
- Toàn bộ vòng lặp `duration` nằm trong **một lần gọi Code Mode `execute`** (ngủ bằng `wait_for({id, text:"__zzz_never__", timeout_ms})` bắt timeout, hoặc `Start-Sleep` chỉ khi bắt buộc). Không chia nhiều lần gọi có khoảng “suy nghĩ” của model ở giữa; nếu buộc chia, mỗi phần ≥50s và random phải tính trước.
- Mọi thời gian nghỉ, pixel cuộn, thời điểm bấm/xem/like phải **ngẫu nhiên mới**, không lặp cùng giá trị ở hai hành động liên tiếp, không theo khuôn mẫu; không dồn dập trong 1 giây.
- Chỉ thao tác trong phạm vi lệnh: lướt/xem/like (và tham gia nhóm ở `/fbauto-full`). **Không comment, share, đăng bài, kết bạn, nhắn tin, bấm quảng cáo, nhập liệu, tải file, đổi cài đặt.**

## 4. Luật feed, ảnh/video, Reels, like

- **Feed — chỉ cuộn XUỐNG:** không bao giờ `scroll` `direction:"up"` kể cả khi xem bài/video. Mỗi nhịp `scroll({id, direction:"down", pixels:<random 650–1350>})` đủ xa qua ~1 bài (không dùng 200–500px, không lặp pixel); sau mỗi nhịp nghỉ đọc bài ngẫu nhiên ~2,5–7s (thỉnh thoảng 8–13s). Chạm cuối trang (`at_end:true`) → chờ bài mới tải rồi cuộn xuống tiếp, không cuộn lên.
- **Xem bài ảnh/video trên feed:** số lần `photoTarget` theo file lệnh; thời điểm bấm ngẫu nhiên (cách ~10–40s lướt), chọn bài ảnh/video đang hiện. Chỉ bắt đầu nếu còn đủ thời gian cho `watch` (15–50s, random mới mỗi lần) + ~8–10s thoát về feed trước khi hết ngân sách feed/đoạn. Mở bằng `click_element` với selector `div[role="feed"] a[href*="/photo"]`, `a[href*='photo/?fbid=']`, `a[href*='/watch']`, `a[href*='/reel/']`, `a[href*='/videos/']` hoặc `snapshot`/`find` + `act`. Chỉ tính lượt xem **thành công** khi URL đổi sang `/photo/`, `/watch`, `/reel`, `/videos/` (không phải trang cá nhân); bấm không mở → bỏ qua, thử bài khác (tổng lần thử theo file lệnh). Trong lúc xem không like/comment, không cuộn lên. Thoát bằng `Escape`/nút đóng nếu modal, hoặc `navigate back`/`visit_url` trang chủ; chờ ngẫu nhiên 1,5–4s, xác nhận về feed rồi lướt tiếp.
- **Reels — `https://www.facebook.com/reel/?s=tab`:** mỗi reel xem ngẫu nhiên **5–30s** (random mới, không lặp liên tiếp; chia nhỏ thời gian chờ). Chuyển reel kế bằng **nút icon mũi tên xuống** ở cạnh phải reel (dưới cụm Like/Comment/Share, đối diện mũi tên lên; aria-label “Next”/“Next reel”/“Scroll to next”/“Video tiếp theo”): `snapshot`/`find({role:"button"})` lấy ref → `act` click **đúng 1 lần** (không xác định được thì `screenshot`). **Không dùng scroll/ArrowDown để chuyển reel.** Chờ ngẫu nhiên 1,5–4s cho reel mới. Chỉ bắt đầu reel mới nếu còn ≥5s trước khi hết `duration`; không đủ thì chờ nốt reel hiện tại rồi kết thúc. Lỗi `/login`/`/checkpoint` → báo, giữ profile mở, dừng luồng; tab treo → đóng + mở lại URL Reels tối đa 3 lần chung cả chu kỳ, vẫn lỗi → báo, giữ profile mở.
- **Like/thả tim:** số lượng theo file lệnh (feed/reel tách quota nếu có); chọn ngẫu nhiên, tránh bài/reel quảng cáo “Sponsored”/“Được tài trợ”, tránh bài/reel đã like; mỗi bài/reel like tối đa 1 lần, không bấm lại để bỏ like. Tìm nút Like/Thích/reaction qua `snapshot`/`find({text:"Thích"|"Like", role:"button"})` → `act` click đúng 1 lần → `diff`/text kiểm tra nhẹ; click trượt/không thấy nút → bỏ qua, không bấm lại nhiều lần. Like feed khi đang ở feed giữa hai nhịp cuộn (không lúc đang xem ảnh/video); like reel sau khi đã xem reel đó, trước khi bấm nút xuống. Hết ngân sách/thời gian chưa đủ → ghi số thực tế trong báo cáo.

## 5. Kết thúc & báo cáo

- Hết `duration`: đảm bảo không còn modal ảnh/đóng tab tạm (nếu có) → **`stop_profile({id})`**, xác nhận `status: stopped` trước khi báo cáo.
- **Ngoại lệ checkpoint / xác minh bảo mật / `/login` / tab treo quá 3 lần:** dừng ngay luồng đó, thông báo người dùng (tên + id + màn hình hiện tại), **tuyệt đối không `stop_profile`** — giữ profile mở; các luồng khác vẫn chạy.
- Báo cáo gọn từng profile: tên + id; tab dùng (sẵn/mới); proxy (sống/đã đổi IP gốc/lỗi); F5 + Home (1 lần); số lần đóng/mở tab nếu có; `duration` chọn + thời gian thực tế; thời gian feed/Reels (và nhóm nếu có), kiểu tuần tự/xen kẽ; số nhịp cuộn xuống, khoảng nghỉ; bài ảnh/video đã xem + thời lượng + thoát về feed; số reel đã xem + thời lượng + chuyển reel bằng nút xuống; like feed/reel thực tế; bất thường; trạng thái cuối (đã tự tắt hay giữ mở do checkpoint/lỗi). Chi tiết cần thêm theo file lệnh. **Không in mật khẩu/2FA/secret/API key/notes.**
