# /fbauto-day1 — Nuôi Facebook Day 1 (lướt feed)

> Đọc [../SKILL.md](../SKILL.md) và [fbauto-common.md](fbauto-common.md) trước.

Mục tiêu: nuôi profile đã đăng nhập bằng một chu kỳ **ngẫu nhiên 120–270 giây (2 phút – 4 phút 30 giây)**, chỉ lướt feed bằng cuộn xuống, xem **0–2** bài ảnh/video (15–50 giây/bài), like/thả tim **0–2** lần, rồi báo cáo và tự tắt profile.

## Input & mở profile

- Input: tên/id profile hoặc user/id Facebook trong notes; nhiều profile cách `,` → chạy song song tối đa **3 luồng** (nhiều hơn chia đợt). Resolve, kiểm tra proxy, mở tab Facebook, xử lý tab treo, kiểm tra trang cá nhân, F5 + Home 1 lần theo [fbauto-common.md](fbauto-common.md) mục 1–2. Không có input → hỏi người dùng.
- Mỗi luồng chỉ bắt đầu tính `T0` sau khi F5 và bấm Home xong.

## Chu kỳ (100% feed — không Reels, không nhóm)

- `duration = random(120, 270)` giây cho mỗi luồng (có thể lẻ 0,1s, không cố định).
- **Like/thả tim — tối đa 0–2 lần:** chọn `likeTarget = random(0, 1, 2)` (có thể là 0). Thời điểm ngẫu nhiên, không trùng lúc đang xem bài ảnh/video, không ngay sát sau nhịp cuộn vừa xong; chọn bài thường đang hiện, tránh quảng cáo “Sponsored”/“Được tài trợ” và bài đã like; click Like/Thích/reaction đúng 1 lần/bài theo luật common. Không vượt quá 2 lần dù còn thời gian.
- **Xem bài ảnh/video — 0–2 lần:** chọn `photoTarget = random(0, 1, 2)` (có thể là 0). Nếu >0: bấm ngẫu nhiên (lần đầu sau ~15–40s lướt; sau mỗi lần xem xong lướt tiếp ~15–45s rồi mới bấm bài kế), chọn bài ảnh/video đang hiện; mỗi bài xem `watch = random(15.0–50.0)` giây; chỉ bắt đầu nếu còn đủ thời gian cho `watch` + ~8–10s thoát về feed trước khi hết `duration`. Lượt bấm không mở được (URL không đổi sang photo/watch/reel/videos) → bỏ qua, không tính, thử bài khác; không vượt quá `photoTarget` lượt xem thành công.
- **Cuộn feed:** chỉ cuộn xuống theo luật common (pixel ngẫu nhiên 650–1350, nghỉ ngẫu nhiên 2,5–7s, thỉnh thoảng 8–13s, chạm cuối trang thì chờ bài mới, không cuộn lên); khoảng **8–30 nhịp** tuỳ `duration` (trừ thời gian xem bài).
- **Kết thúc:** theo [fbauto-common.md](fbauto-common.md) mục 5 — hết giờ thì `stop_profile({id})` và xác nhận `stopped`; gặp checkpoint/xác minh/`/login`/tab treo quá 3 lần → dừng luồng, thông báo, **giữ profile mở**, không stop.

## Báo cáo

Theo mẫu chung, ghi rõ: profile (tên + id), tab dùng, proxy (sống/lỗi), xác nhận F5 + Home, `duration` chọn + thời gian thực tế, số nhịp cuộn xuống + khoảng nghỉ, bài ảnh/video đã xem (0–2, thời lượng từng bài, thoát về feed), like đã thực hiện (0–2), bất thường và trạng thái cuối (đã tắt hay giữ mở). **Không in mật khẩu/2FA/secret/notes.**
