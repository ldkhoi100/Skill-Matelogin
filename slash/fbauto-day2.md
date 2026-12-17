# /fbauto-day2 — Nuôi Facebook Day 2 (feed + Reels)

> Đọc [../SKILL.md](../SKILL.md) và [fbauto-common.md](fbauto-common.md) trước.

Mục tiêu: chu kỳ **ngẫu nhiên 300–480 giây (5–8 phút)**, **65% lướt bài viết ở trang chủ / 35% lướt Reels ở `https://www.facebook.com/reel/?s=tab`**, xem **3–5** bài ảnh/video (15–50 giây/bài), like feed **2–3** lần + like thêm reel **1–3** lần; hết giờ báo cáo và tự tắt profile (trừ checkpoint/lỗi tab treo).

## Input & mở profile

Theo [fbauto-common.md](fbauto-common.md) mục 1–2: nhiều profile cách `,` → tối đa **3 luồng song song**; resolve đủ id, kiểm tra proxy, mở tab Facebook, xử lý tab treo, kiểm tra trang cá nhân, F5 + Home **1 lần duy nhất ở đầu chu kỳ** cho mỗi luồng rồi mới đặt `T0`.

## Phân bổ 65% feed / 35% Reels

- `duration = random(300, 480)` giây; `feedBudget = duration × 0.65` (~195–312s); `reelBudget = duration × 0.35` (~105–168s).
- Được chọn **tuần tự** (hết feed → Reels) hoặc **xen kẽ** A↔B (ví dụ 2–4 lần chuyển, mỗi đoạn ngẫu nhiên; tổng thời gian feed đạt ~65%, Reels ~35%, đoạn cuối kết thúc khi `elapsed >= duration`). Mỗi lần chỉ ở một phase: đang feed thì lướt feed, đang Reels thì lướt Reels; **không cuộn lên** ở bất kỳ phase nào.
- Chuyển phase: đóng/back về feed nếu đang xem dở ảnh/video → Reels dùng tab/`visit_url` `https://www.facebook.com/reel/?s=tab` → quay lại feed dùng tab feed sẵn có hoặc `https://www.facebook.com/`. Chỉ giữ tối đa **1 tab feed + 1 tab Reels** (không mở trùng); F5 + Home **chỉ làm 1 lần đầu chu kỳ**, không lặp lại mỗi lần quay lại feed. Hạn mức ảnh/video và like feed tính tổng các đoạn feed; like reel tính tổng các đoạn Reels.

## Phase A — Feed (65%)

- Cuộn xuống, xem ảnh/video, like theo luật [fbauto-common.md](fbauto-common.md) mục 4.
- **Xem bài ảnh/video — 3–5 lần:** `photoTarget = random(3, 4, 5)`; đếm lượt xem **thành công**; thời điểm bấm ngẫu nhiên (cách nhau ~15–40s lướt); chỉ bắt đầu nếu còn đủ thời gian `watch` (15–50s) + ~8–10s thoát về feed trước khi hết đoạn feed/`feedBudget`. Bấm không mở được → không tính, thử bài khác; **tổng số lần thử ≤ `photoTarget + 2`**; nếu hết Phase A chưa đủ → ghi số thực tế trong báo cáo. Khoảng **15–45 nhịp cuộn** tuỳ `feedBudget` (trừ thời gian xem bài).
- **Like feed — 2–3 lần:** `likeTarget = random(2, 3)`; rải ngẫu nhiên trong Phase A, tránh quảng cáo/bài đã like; mỗi bài tối đa 1 lần; không like bù sang reel (reel có quota riêng).

## Phase B — Reels (35%)

- Mỗi reel xem ngẫu nhiên **5–30s**; chuyển reel kế bằng **nút icon mũi tên xuống** cạnh phải reel (**không scroll, không ArrowDown**), click đúng 1 lần, chờ 1,5–4s; chỉ bắt đầu reel mới nếu còn ≥5s; lỗi `/login`/`/checkpoint` hoặc tab treo quá 3 lần → báo, giữ profile mở, dừng luồng.
- **Like reel — thêm 1–3 lần:** `reelLikeTarget = random(1, 2, 3)`, tách riêng quota feed. Chọn ngẫu nhiên reel trong số sẽ xem (không like dồn), mỗi reel chỉ like tối đa 1 lần **sau khi đã xem reel đó và trước khi bấm nút xuống**; tránh quảng cáo; click trượt → bỏ qua, không bấm lại nhiều lần; ghi số thành công.

## Kết thúc & báo cáo

Theo [fbauto-common.md](fbauto-common.md) mục 5. Ghi rõ thêm: `duration`, `feedBudget`/`reelBudget`, kiểu chạy (tuần tự A→B hay xen kẽ A↔B), số lần chuyển phase, thời gian thực tế ở feed/Reels, `photoTarget` (3–5) + danh sách bài đã xem + số lần thử không mở được, số reel đã xem + thời lượng từng reel + xác nhận chuyển bằng nút mũi tên xuống, `likeTarget` feed + `reelLikeTarget` reel và số lần thành công, bất thường, trạng thái cuối. **Không in mật khẩu/2FA/secret/API key/notes.**
