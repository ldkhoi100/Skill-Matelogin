# /setting — Cấu hình skill mate-auto (form nhiều ô)

> File quy trình của skill `mate-auto` — agent phải nạp [../SKILL.md](../SKILL.md) trước.

Lưu/đọc cấu hình của skill `mate-auto` trong file cố định **`config/settings.json` nằm trong thư mục skill** (cùng cấp `SKILL.md`; Windows: `%USERPROFILE%\.config\opencode\skills\mate-auto\config\settings.json`). File này đi kèm khi copy nguyên thư mục skill nên dùng được ngay trên máy mới; **không chia sẻ công khai vì chứa API key**.

## Mở form nhập nhiều ô bằng OpenCode (không nhập key vào chat)

Khi người dùng gọi `/setting` (không có tham số): **không hỏi key trong chat, không yêu cầu gõ vào composer.** Agent gọi công cụ **`question`** của OpenCode với **một form nhiều ô** — mảng `questions` gồm một phần tử cho mỗi ô cấu hình (mỗi ô có `header` = tên khoá, `question` = mô tả ngắn + gợi ý để trống, `options` gồm lựa chọn “Để trống — giữ nguyên” / “Hủy”; người dùng luôn có ô trả lời tự do để dán giá trị).

### Các ô hiện tại của form (FIELDS)

| Ô (header) | Khoá lưu trong `config/settings.json` | Mô tả / kiểu giá trị | Ghi chú |
|---|---|---|---|
| `keyproxy` | `keyproxy` | API key CloudSale — chuỗi hex, không khoảng trắng | Dùng cho `proxy: auto`, `check-replace-ip`, tắt autoRenew của `/del-profile`; có thể để trống nếu không đổi |
| `keyimage` | `keyimage` | API key **ArgoLink** (Bearer token, lấy tại https://argolink.io/app/keys) — chuỗi không khoảng trắng | Dùng cho `/post-wall` để tạo ảnh AI (Seedream 5.5, ~$0.01/ảnh 1k); có thể để trống nếu không đổi |

**Hiện tại form có 2 ô: `keyproxy` và `keyimage`.** Kiến trúc cho phép thêm ô mới sau này: khi cần thêm cấu hình (vd `key2`, `key3`…), chỉ cần **thêm một phần tử nữa vào mảng `questions`** với `header` = tên khoá mới, mô tả ngắn, lựa chọn “Để trống — giữ nguyên” / “Hủy”; giá trị người dùng nhập sẽ được lưu vào `config/settings.json` đúng theo tên khoá đó (không cần sửa luồng xử lý).

### Cách gọi form (2 ô hiện tại)

- Gọi `question({ questions: [ { header: "keyproxy", question: "Nhập keyproxy (API key CloudSale) — dán vào ô trả lời; để trống nếu không đổi.", options: [ { label: "Để trống — giữ nguyên", description: "Không thay đổi keyproxy hiện tại" }, { label: "Hủy", description: "Đóng form, không thay đổi gì" } ], multiple: false }, { header: "keyimage", question: "Nhập keyimage (API key ArgoLink để tạo ảnh AI) — dán vào ô trả lời; để trống nếu không đổi.", options: [ { label: "Để trống — giữ nguyên", description: "Không thay đổi keyimage hiện tại" }, { label: "Hủy", description: "Đóng form, không thay đổi gì" } ], multiple: false } ] })`.
- Khi thêm ô mới: thêm phần tử tương ứng vào cùng mảng `questions` (form sẽ hiển thị nhiều ô).

## Xử lý câu trả lời của form

1. `question` trả về câu trả lời cho từng ô. Với **từng ô**:
   - Trim giá trị. Nếu **rỗng**, hoặc người dùng chọn “Để trống — giữ nguyên” → **bỏ qua ô đó, giữ nguyên giá trị cũ** (không ghi đè).
   - Với ô `keyproxy`: giá trị hợp lệ là chuỗi hex không khoảng trắng (nếu người dùng dán kèm `keyproxy: ...` thì tách lấy phần sau dấu `:`); cập nhật `settings.keyproxy = value`.
   - Với ô `keyimage`: giá trị là API key ArgoLink (chuỗi không khoảng trắng; nếu dán kèm `keyimage: ...` thì tách lấy phần sau dấu `:`); cập nhật `settings.keyimage = value`.
   - Với ô của khoá khác (thêm sau này): lưu `settings[key] = value` (chuỗi, đã trim).
2. **Ghi `config/settings.json`:** đọc JSON hiện có nếu tồn tại (object; chưa có coi như `{}`), cập nhật các khoá có giá trị mới, **giữ nguyên khoá khác**, ghi lại UTF-8 hợp lệ. Không tạo file tạm, không ghi key ra nơi khác.
3. **Báo cáo ngắn gọn:** `keyproxy`, `keyimage` → “đã lưu” + dạng che (4 ký tự đầu + `…` + 4 ký tự cuối) hoặc “giữ nguyên/để trống”; các khoá khác chỉ báo tên khoá đã lưu (không in giá trị). **Không bao giờ in toàn bộ API key/giá trị.**

## Trường hợp khác

- **Hủy form / form bị đóng / không có câu trả lời**, hoặc **tất cả các ô đều để trống** → coi như không có input → chỉ xem trạng thái: đọc `config/settings.json`, báo `keyproxy` và `keyimage` đã đặt (dạng che) hay chưa, liệt kê tên các khoá cấu hình khác đang có (không in giá trị); khoá nào chưa có thì nhắc gọi `/setting` và nhập vào ô tương ứng.
- **Người dùng truyền sẵn tham số sau `/setting`** (vd `/setting keyproxy: ...`, hoặc nhiều mục `khoá: giá trị` cách nhau `;`/xuống dòng): dùng luôn làm dữ liệu đầu vào, map từng mục vào đúng ô/khoá tương ứng (không cần mở form lại), vẫn không in giá trị.
- **Giá trị không hợp lệ** (vd `keyproxy` rỗng/chứa khoảng trắng): báo ngắn gọn và giữ key cũ; có thể mời gọi `/setting` lại để mở form nhập lại.
- Nhắc rằng nếu chưa có `keyproxy` thì `proxy: auto` trong `/create-profile-fb`, `check-replace-ip` và tắt autoRenew của `/del-profile` sẽ không dùng được; nếu chưa có `keyimage` thì `/post-wall` không tạo được ảnh AI (không có ảnh thì không tự đăng). Các chức năng khác không bắt buộc phải có keyproxy/keyimage.

## Liên hệ

- `/create-profile-fb` đọc `config/settings.json` → `keyproxy` khi input có `proxy: auto` để gọi API CloudSale mua proxy (mục “Proxy auto — mua proxy CloudSale” trong [create-profile-fb.md](create-profile-fb.md)).
- `/post-wall` đọc `config/settings.json` → `keyimage` để gọi API ArgoLink tạo ảnh AI (xem [post-wall.md](post-wall.md)).
