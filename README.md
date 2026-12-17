# Skill Matelogin (`mate-auto`)

Skill OpenCode điều khiển **MateLogin** (trình duyệt anti-detect) qua MCP `matelogin-mcp`, kèm slash command tự động hoá Facebook (tạo/đăng nhập profile, nuôi via, đăng bài có ảnh AI, quản lý proxy CloudSale).

## Yêu cầu

- [OpenCode](https://opencode.ai) và [MateLogin](https://matelogin.com/tai-xuong) đã cài, đăng nhập app, tải engine trình duyệt và **đang mở**.
- Tuỳ chọn (đặt qua `/setting`): **`keyproxy`** — API key CloudSale (proxy auto, check-replace-ip, tắt autoRenew khi xoá profile); **`keyimage`** — API key ArgoLink (https://argolink.io/app/keys) để `/post-wall` tạo ảnh AI Seedream 5.5 (~$0.01/ảnh 1k).

## Cài đặt (1 lệnh clone)

Máy mới chỉ cần cài **OpenCode + MateLogin** (và `git` nếu dùng git); không cần cài thêm Python/Node/jq/package nào.

1. Clone repo trực tiếp vào thư mục skill OpenCode:
   - Windows PowerShell: `git clone https://github.com/ldkhoi100/Skill-Matelogin.git "$env:USERPROFILE\.config\opencode\skills\mate-auto"`
   - macOS/Linux: `git clone https://github.com/ldkhoi100/Skill-Matelogin.git ~/.config/opencode/skills/mate-auto`
   - Hoặc project: `git clone https://github.com/ldkhoi100/Skill-Matelogin.git .opencode/skills/mate-auto`
   - Nếu đã clone nơi khác, chuyển/copy thư mục vào một trong các đường dẫn trên.
2. Mở chat mới, nhắn **“áp dụng skill mate-auto”** / `@mate-auto`. Agent tự chạy bootstrap: copy 9 wrapper từ `install/commands/` → `~/.config/opencode/commands/`, thêm MCP `matelogin-mcp` vào `~/.config/opencode/opencode.json` (giữ nguyên server khác), tạo/kiểm tra `config/settings.json`.
3. Nếu dùng CloudSale/ArgoLink: gọi `/setting` để nhập `keyproxy` / `keyimage` (form, không gõ key vào chat). Sau đó gọi `/help` hoặc dùng ngay các slash bên dưới.

## Cấu hình `/setting`

- `/setting` mở form nhiều ô (`question`) gồm **`keyproxy`** và **`keyimage`**; dán key vào ô trả lời (không gõ key vào chat). Để trống = giữ nguyên; tất cả trống/hủy = xem trạng thái (key che `4 đầu…4 cuối`).
- Hỗ trợ truyền nhanh `/setting keyproxy: <KEY>; keyimage: <KEY>`. Key lưu ở `config/settings.json` (đã `.gitignore`, không commit/in ra chat).

## Slash commands

| Lệnh | Chức năng |
|---|---|
| `/help` | Hướng dẫn bảng; `/help <lệnh>` xem chi tiết lệnh đó |
| `/setting` | Form cấu hình `keyproxy` (CloudSale), `keyimage` (ArgoLink) |
| `/create-profile-fb` | Tạo profile từ `fb: user\|pass\|2FA\|email\|pass_email\|recovery_mail` + `proxy: ...`/`no proxy`/`auto` (auto mua CloudSale IPv4 Giá Rẻ ưu tiên Viettel Dân Cư, 1 ngày, HTTP, autoRenew=true). Tạo profile **màn hình 1920x1080**, ghi notes, đăng nhập + 2FA, tự bấm Save/Allow thông báo & đóng popup/modal, form lỗi → chờ 5s + reload tối đa 3 lần, passkey → hủy → “Thử cách khác” → nhập 2FA nếu có (không có thì giữ màn hình + báo), đổi tên theo tên thật, chuẩn hoá ngôn ngữ FB (không phải Anh/Việt: tên Việt → Tiếng Việt, tên khác → English (US)) |
| `/del-profile` | Xoá profile (vào thùng rác) theo tên/id/Facebook id (cách `,`), tắt `autoRenew` proxy CloudSale tương ứng |
| `/open-profile` | Chỉ kiểm tra proxy (tự đổi IP gốc nếu die) rồi mở profile; không mở Facebook/không sửa gì |
| `/post-wall` | AI tự chọn chủ đề + caption **2–3 đoạn văn** + ảnh ArgoLink Seedream 5.5; **strip metadata C2PA thành PNG sạch** trước khi upload; tự thay avatar/cover nếu thiếu (upload trực tiếp, không mở file dialog Windows); **upload ảnh trước → kiểm tra/đặt lại Công khai + tắt nhãn AI → viết caption sau vào ô đang hiển thị → chụp xác nhận → đăng**; xác nhận trên `facebook.com/me`; tự xoá file tạm. Input: `profile` (bắt buộc), tuỳ chọn `topic`, `text`, `image` (`auto`/path/URL), `ratio`, `tone`, `language` (mặc định `vietnamese`), `dry-run`. Cần `keyimage` |
| `/fbauto-day1` | Nuôi Day 1: chu kỳ ngẫu nhiên 2–4 phút 30 giây, chỉ feed, cuộn xuống, xem 0–2 bài ảnh/video, like 0–2 lần; tối đa 3 luồng song song |
| `/fbauto-day2` | Nuôi Day 2: chu kỳ 5–8 phút, 65% feed / 35% Reels (`reel/?s=tab`, chuyển reel bằng nút mũi tên xuống), xem 3–5 bài, like feed 2–3 + reel 1–3 |
| `/fbauto-full` | Nuôi Full: chu kỳ 8–15 phút, 65% feed / 35% Reels, xem ≥7 bài, like 5–10 lần, tham gia 0–2 nhóm ở `groups/discover` (gặp bảng câu hỏi → tắt ngay, không trả lời) |

Mọi slash kiểm tra proxy trước khi mở (3 lần die → CloudSale `check-replace-ip` đổi IP gốc miễn phí, proxy giữ nguyên), xử lý tab treo tối đa 3 lần, và tự tắt profile khi xong (giữ mở nếu gặp checkpoint/xác minh). `/fbauto-*` và `/post-wall` luôn thao tác dưới danh nghĩa **trang cá nhân** (tự chuyển khỏi Page).

**Dọn file tạm:** mọi ảnh/tệp agent tạo hoặc tải về (ảnh AI, bản sạch metadata, txt caption, avatar/cover, bản copy trong `mcp-uploads`…) được **tự xoá khi tác vụ kết thúc** (thành công hay lỗi); chỉ xoá file do agent tạo, **không xoá file gốc người dùng cung cấp** hay file không liên quan.

## Cập nhật & bảo mật

```sh
cd ~/.config/opencode/skills/mate-auto && git pull
```
Sau khi pull, nhắn lại “áp dụng skill mate-auto” để bootstrap cập nhật wrapper. Không commit/chia sẻ `config/settings.json`; skill không bao giờ in mật khẩu, mã 2FA, cookie, notes hay API key.

**Khi sửa skill:** cập nhật đồng bộ `SKILL.md`, `slash/`, `slash/help.md`, `README.md`, wrapper trong `install/commands/` (và copy wrapper sang `~/.config/opencode/commands/` nếu đổi mô tả); giữ tài liệu gọn nhưng không bỏ logic quan trọng; commit + push `main`; smoke-test lại từ clone sạch trước khi báo xong.
