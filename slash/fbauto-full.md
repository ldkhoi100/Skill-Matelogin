# /fbauto-full — Nuôi Facebook Full (feed + Reels + nhóm)

> Đọc [../SKILL.md](../SKILL.md) và [fbauto-common.md](fbauto-common.md) trước.

Mục tiêu: chu kỳ **ngẫu nhiên 480–900 giây (8–15 phút)**, **65% feed / 35% Reels**, xem **từ 7 bài ảnh/video trở lên** (15–50 giây/bài), like/thả tim **5–10 lần** cả chu kỳ, và **tham gia 0–2 nhóm** ở `https://www.facebook.com/groups/discover` (gặp bảng câu hỏi thì tắt ngay, không trả lời). Hết giờ báo cáo và tự tắt profile (trừ checkpoint/lỗi tab treo).

## Input & mở profile

Theo [fbauto-common.md](fbauto-common.md) mục 1–2: nhiều profile cách `,` → tối đa **3 luồng song song**; resolve đủ id, kiểm tra proxy, mở tab Facebook, xử lý tab treo, kiểm tra trang cá nhân, F5 + Home **1 lần duy nhất đầu chu kỳ** rồi mới đặt `T0`.

## Phân bổ 65% feed / 35% Reels + bước nhóm

- `duration = random(480, 900)` giây; `feedBudget = duration × 0.65` (~312–585s); `reelBudget = duration × 0.35` (~168–315s).
- Tuần tự A→B hoặc xen kẽ A↔B (2–5 lần chuyển, mỗi đoạn ngẫu nhiên; tổng feed ~65%, Reels ~35%). Chuyển phase/tab giống `/fbauto-day2`; giữ tối đa 1 tab feed + 1 tab Reels (+ tab groups tạm khi làm bước nhóm); **không cuộn lên**. Hạn mức ảnh/video, like, nhóm tính tổng cả chu kỳ kể cả các đoạn xen kẽ.
- **Bước nhóm (0–2 nhóm):** thời gian bước nhóm tính vào tổng `duration` nhưng **không tính vào feed/Reels**; sau khi xong, tính lại `feedBudget`/`reelBudget` cho phần thời gian còn lại.

## Phase A — Feed (65%)

- Cuộn xuống, xem ảnh/video, like theo [fbauto-common.md](fbauto-common.md) mục 4. Khoảng **20–70 nhịp cuộn** tuỳ `feedBudget` (trừ thời gian xem bài/nhóm).
- **Xem bài ảnh/video — từ 7 lần trở lên:** `photoTarget = random(7, 8, 9, 10)` (tối thiểu **7 lượt xem thành công** nếu đủ thời gian; có thể xem thêm nhưng không bắt buộc). Thời điểm bấm ngẫu nhiên (cách ~10–35s lướt); chỉ bắt đầu nếu còn đủ `watch` (15–50s) + ~8–10s thoát về feed trước khi hết đoạn feed/`feedBudget`. Bấm không mở → không tính, thử bài khác; **tổng lần thử ≤ `photoTarget + 3`**; nếu hết Phase A chưa đủ do link lỗi/hết giờ → ghi rõ số thực tế.

## Phase B — Reels (35%)

- Mỗi reel xem ngẫu nhiên **5–30s**; chuyển reel kế bằng **nút icon mũi tên xuống** cạnh phải reel (**không scroll, không ArrowDown**), click đúng 1 lần, chờ 1,5–4s; chỉ bắt đầu reel mới nếu còn ≥5s; lỗi `/login`/`/checkpoint` hoặc tab treo quá 3 lần → báo, giữ profile mở, dừng luồng.
- Like reel theo quota bên dưới: mỗi reel tối đa 1 lần, sau khi xem xong và trước khi bấm nút xuống; tránh quảng cáo; click trượt → bỏ qua.

## Bước nhóm — `https://www.facebook.com/groups/discover` (0–2 nhóm)

- Chọn `groupTarget = random(0, 1, 2)` (có thể 0 → bỏ qua toàn bộ bước). Nếu >0: làm **1 lần** tại thời điểm ngẫu nhiên trong chu kỳ (vd sau ~20–90s từ `T0`, trước khi kết thúc ít nhất ~60s; không lúc đang xem dở ảnh/video).
- Mở tab mới hoặc `visit_url` `https://www.facebook.com/groups/discover`, chờ ngẫu nhiên 2–5s. `/login`/`/checkpoint` → báo, giữ profile mở, dừng luồng. Tab treo → đóng + mở lại URL này (tối đa 3 lần chung cả chu kỳ), vẫn lỗi → báo, giữ profile mở.
- Chọn nhóm ngẫu nhiên chưa tham gia; tìm nút **“Tham gia” / “Tham gia nhóm” / “Join” / “Join group”** qua `snapshot`/`find` → `act` click **đúng 1 lần** (có thể cuộn xuống nhẹ 400–800px để thấy thêm nhóm; chỉ cuộn xuống). Không bấm “Bỏ qua”/“Không quan tâm”, không bấm cùng nhóm 2 lần. Sau khi bấm, nếu hiện “Đã tham gia”/“Đang chờ duyệt” → tính 1 nhóm; chờ ngẫu nhiên 2–5s rồi làm nhóm kế nếu còn `groupTarget`.
- **Gặp bảng câu hỏi** (“Câu hỏi…”, “Bảng câu hỏi”, “Questionnaire”, form nhập/trắc nghiệm): **không trả lời câu nào, không bấm Gửi/Tham gia trong bảng**; tắt ngay bằng `Escape` hoặc nút **X/Đóng/Hủy/Bỏ qua/Close/Cancel**; chờ 1–2s kiểm tra đã đóng (chưa đóng → thử lại 1 lần; vẫn không đóng → rời trang/đóng tab rồi mở lại `groups/discover` cho nhóm khác). Ghi nhận “gặp bảng câu hỏi — đã tắt, không trả lời”.
- Kết thúc bước nhóm: sau khi đủ `groupTarget` hoặc thử tối đa ~2–4 nhóm / hết ~60–120s → đóng tab discover nếu là tab riêng hoặc chọn lại tab feed/Reels đang dùng và tiếp tục đúng phase/đoạn đang dở. Không like/comment/share/đăng bài/mời bạn/đổi cài đặt trong nhóm.

## Like/thả tim — 5–10 lần cả chu kỳ

- `likeTarget = random(5, 6, 7, 8, 9, 10)` cho cả chu kỳ (feed + reel). Chia ngân sách tự nhiên, vd `feedLikeTarget = random(2, likeTarget - 2)` ở Phase A và `reelLikeTarget = likeTarget - feedLikeTarget` ở Phase B; có thể điều chỉnh nếu một phần không tìm thấy nút Like. Mỗi bài/reel tối đa 1 lần; tránh quảng cáo; click Like/Thích/reaction đúng 1 lần rồi `diff`/text kiểm tra; trượt → bỏ qua, không bấm lại nhiều lần; cuối chu kỳ chưa đủ → ghi số thực tế.

## Kết thúc & báo cáo

Theo [fbauto-common.md](fbauto-common.md) mục 5. Ghi rõ thêm: `duration`, `feedBudget`/`reelBudget`, kiểu tuần tự/xen kẽ + số lần chuyển phase, thời gian thực tế feed/Reels/nhóm, `photoTarget` (7–10) + danh sách bài đã xem, số reel + thời lượng + xác nhận chuyển bằng nút mũi tên xuống, `likeTarget` (5–10) + số like thành công theo feed/reel, `groupTarget` (0–2) + số nhóm đã bấm tham gia/tên nhóm + số lần gặp bảng câu hỏi và đã tắt được chưa + thời gian nhóm + có quay lại đúng phase không, bất thường, trạng thái cuối. **Không in mật khẩu/2FA/secret/API key/notes.**
