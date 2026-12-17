# Skill Matelogin (`mate-auto`)

Skill OpenCode điều khiển **MateLogin** (trình duyệt anti-detect) qua MCP `matelogin-mcp`, kèm các slash command tự động hoá Facebook (tạo/đăng nhập profile, nuôi via, đăng bài có ảnh AI, quản lý proxy CloudSale).

## Yêu cầu

- [OpenCode](https://opencode.ai) (đã cài).
- [MateLogin](https://matelogin.com/tai-xuong) đã cài, đăng nhập app, tải engine trình duyệt và **đang mở**.
- Tuỳ chọn (đặt qua `/setting`):
  - **`keyproxy`** — API key CloudSale (cho `proxy: auto`, tự đổi IP gốc khi proxy die, tắt autoRenew khi xoá profile).
  - **`keyimage`** — API key **ArgoLink** (lấy tại https://argolink.io/app/keys) để `/post-wall` tạo ảnh AI bằng Seedream 5.5 (~$0.01/ảnh 1k).

## Cài đặt (1 thư mục duy nhất)

1. Copy thư mục `mate-auto` vào:
   - Global: `~/.config/opencode/skills/mate-auto` (Windows: `%USERPROFILE%\.config\opencode\skills\mate-auto`), hoặc
   - Project: `.opencode/skills/mate-auto`.
2. Mở cuộc trò chuyện mới trong OpenCode và nhắn: **“áp dụng skill mate-auto”** (hoặc `@mate-auto`).
3. Agent tự chạy bootstrap trong `SKILL.md`:
   - Copy 9 slash command wrappers từ `install/commands/` → `~/.config/opencode/commands/`.
   - Tự thêm MCP `matelogin-mcp` vào `~/.config/opencode/opencode.json` nếu chưa có (giữ nguyên các server khác).
   - Kiểm tra `config/settings.json` (`keyproxy`, `keyimage`) — nếu chưa có sẽ hỏi bạn muốn nhập key ngay không (không bắt buộc).
4. Xong. Có thể gọi `/help` để xem hướng dẫn dạng bảng, hoặc gọi `/setting`, `/create-profile-fb`, `/del-profile`, `/open-profile`, `/post-wall`, `/fbauto-day1`, `/fbauto-day2`, `/fbauto-full`.

> Không cần tự copy thư mục `commands` hay sửa `opencode.json` bằng tay — bootstrap làm hết.

## Cấu hình `/setting`

- Gọi `/setting` → agent **mở form nhiều ô (`question`) của OpenCode** để bạn nhập dữ liệu vào từng ô (không cần gõ key vào chat). **Hiện tại form có 2 ô: `keyproxy` và `keyimage`**; sau này thêm ô mới chỉ bằng cách thêm phần tử vào mảng `questions` — giá trị lưu theo tên khoá trong `config/settings.json`.
- Mỗi ô có thể **để trống / chọn “Để trống — giữ nguyên”** → giữ nguyên giá trị cũ của khoá đó; nếu tất cả ô để trống hoặc bấm Hủy → chỉ xem trạng thái cấu hình hiện tại (key được che 4 đầu…4 cuối).
- Vẫn có thể truyền nhanh `khoá: giá trị` sau `/setting` (nhiều mục cách `;`/xuống dòng), ví dụ `/setting keyproxy: <API_KEY>; keyimage: <API_KEY>`.
- Key được lưu tại `config/settings.json` trong thư mục skill (đã nằm trong `.gitignore`, **không commit lên git**); agent không in toàn bộ key/giá trị.
- Không có key vẫn dùng mọi tính năng khác; chỉ tính năng cần key tương ứng sẽ báo cần `/setting`.

## Slash commands

| Lệnh | Chức năng |
|---|---|
| `/help` | Hướng dẫn sử dụng trực quan dạng bảng (bảng lệnh, input, so sánh day1/day2/full, ví dụ, lưu ý); `/help <tên-lệnh>` để xem chi tiết một lệnh |
| `/setting` | Mở form nhập cấu hình: `keyproxy` (API key CloudSale), `keyimage` (API key ArgoLink) — để trống để xem trạng thái |
| `/create-profile-fb` | Tạo profile từ input `fb: user\|pass\|2FA\|email\|pass_email\|recovery_mail` + `proxy: ...`/`no proxy`/`auto` (auto: mua proxy IPv4 Giá Rẻ ưu tiên Viettel Dân Cư, 1 ngày, HTTP, autoRenew=true), ghi notes, đăng nhập Facebook + 2FA, đổi tên profile theo tên thật, **chuẩn hoá ngôn ngữ Facebook**: nếu không phải tiếng Anh/tiếng Việt thì vào `https://www.facebook.com/settings/?tab=language` → chọn ngôn ngữ tài khoản → đổi theo tên via (tên Việt → Tiếng Việt, tên không phải tiếng Việt → English (US)). **Tạo profile màn hình 1920x1080**; tự bấm lưu mật khẩu / cho phép thông báo facebook.com / đóng popup & modal; nếu form đăng nhập lỗi → chờ 5s + reload tối đa 3 lần; **Passkey → tự hủy, bấm “Thử cách khác”, chọn nhập 2FA nếu có (không có thì giữ màn hình + thông báo)** |
| `/del-profile` | Xoá profile (vào thùng rác) theo tên/id/Facebook id (nhiều profile ngăn cách bởi dấu phẩy), tự tắt `autoRenew` proxy CloudSale tương ứng |
| `/open-profile` | Chỉ kiểm tra proxy (tự đổi IP gốc nếu die) rồi mở profile theo tên/id/Facebook id; nhiều profile ngăn cách bởi dấu phẩy → mở cùng lúc; không mở Facebook, không đóng/sửa profile |
| `/post-wall` | AI tự chọn chủ đề (nếu thiếu) + tự viết caption ngắn như người thật + tự tạo ảnh bằng ArgoLink (Seedream 5.5) khớp nội dung, **strip metadata C2PA (`caBX`/`tEXt`) thành PNG sạch trước khi upload** (ảnh còn C2PA làm Facebook tự khóa nhãn AI bật + reset đối tượng/caption); tự thay avatar (thispersondoesnotexist.com/random-person.jpeg) và ảnh bìa (picsum.photos/851/315) nếu profile đang thiếu; rồi đăng **Công khai (Public)** + **tắt nhãn AI** lên tường Facebook của chính profile, **kiểm tra/đặt lại Công khai + nhãn AI tắt + caption sau khi upload**, **tự xoá toàn bộ file ảnh/tệp tạm trên máy sau khi xong**. Input: `profile` (có thể chỉ ghi tên/id), tuỳ chọn `topic`, `text`, `image` (`auto`/path/URL), `ratio`, `tone`, `language` (mặc định `vietnamese`), `dry-run`. Cần `keyimage` |
| `/fbauto-day1` | Nuôi Facebook Day 1: F5 + Home, lướt feed chỉ cuộn xuống, chu kỳ ngẫu nhiên 2–4 phút 30 giây, xem 0–2 bài ảnh/video, like 0–2 lần; chạy song song tối đa 3 luồng khi input có dấu phẩy |
| `/fbauto-day2` | Nuôi Facebook Day 2: chu kỳ 5–8 phút, 65% feed / 35% Reels (`facebook.com/reel/?s=tab`, mỗi reel 5–30 giây, chuyển reel bằng nút icon mũi tên xuống), 3–5 bài ảnh/video, like feed 2–3 + reel 1–3 |
| `/fbauto-full` | Nuôi Facebook Full: chu kỳ 8–15 phút, 65% feed / 35% Reels, từ 7 bài ảnh/video, like 5–10 lần, vào `facebook.com/groups/discover` tham gia 0–2 nhóm (gặp bảng câu hỏi thì tắt, không trả lời) |

Mọi slash đều kiểm tra proxy trước khi mở profile (3 lần die → gọi CloudSale `check-replace-ip` đổi IP gốc miễn phí, proxy giữ nguyên), xử lý tab treo logo (đóng tab cũ + mở tab mới tối đa 3 lần), và tự tắt profile khi xong (giữ profile mở nếu gặp checkpoint/xác minh để người dùng kiểm tra).

**Dọn file tạm:** mọi ảnh/tệp tạm do agent tạo hoặc tải về trong lúc làm việc (ảnh AI `/post-wall`, bản sạch metadata, txt caption, avatar/cover tải về, bản copy trong `%APPDATA%\matelogin\mcp-uploads\`…) được **tự xoá khỏi máy khi tác vụ kết thúc** (thành công hay lỗi) để đỡ nặng máy. Chỉ xoá file do agent tạo; **không xoá file gốc người dùng cung cấp** hay file không liên quan.

## Cập nhật

```sh
cd ~/.config/opencode/skills/mate-auto
git pull
```

Sau khi pull, nhắn lại “áp dụng skill mate-auto” để bootstrap cập nhật lại slash commands (nếu có thay đổi).

## Bảo mật

- Không commit/chia sẻ `config/settings.json` (chứa API key CloudSale/ArgoLink).
- Skill không bao giờ in mật khẩu, mã 2FA, cookie, notes hay API key ra câu trả lời.
