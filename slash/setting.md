# /setting — Cấu hình skill mate-auto (keyproxy)

> File quy trình của skill `mate-auto` — agent phải nạp [../SKILL.md](../SKILL.md) trước.

Lưu/đọc cấu hình của skill `mate-auto` trong file cố định **`config/settings.json` nằm trong thư mục skill** (cùng cấp `SKILL.md`; Windows: `%USERPROFILE%\.config\opencode\skills\mate-auto\config\settings.json`). File này đi kèm khi copy nguyên thư mục skill nên dùng được ngay trên máy mới; **không chia sẻ công khai vì chứa API key**.

## Cách người dùng nhập input (ẩn key)

- Khi gọi `/setting`, người dùng nhập nội dung vào **ô input của OpenCode** (không gõ key vào chat). Command wrapper (`~/.config/opencode/commands/setting.md`) ghi phần input đó vào file tạm **`~/.config/opencode/mate-auto-setting.input`** (Windows: `%USERPROFILE%\.config\opencode\mate-auto-setting.input`) rồi mới gửi prompt — nên **key không xuất hiện trong nội dung chat**; prompt chỉ là thông báo “Da nhan input /setting (an). Doc skill mate-auto, lam theo slash/setting.md de luu cau hinh.”
- **Có thể để trống ô input** nếu không muốn nhập gì: khi đó không có file input (hoặc file rỗng) → chỉ xem trạng thái cấu hình hiện tại.
- **Nhiều input (cho sau này):** người dùng có thể nhập nhiều mục `khoá: giá trị` trong cùng lần, phân tách bởi dấu `;` hoặc xuống dòng. Ví dụ: `keyproxy: <API_KEY>; key2: value2; key3: value3`.
- Nếu người dùng không dùng wrapper mà gõ trực tiếp `/setting keyproxy: ...` trong chat: vẫn xử lý tương tự, nhưng **không in lại key** ra câu trả lời.

## Xử lý

1. **Đọc nguồn input:**
   - Nếu tồn tại file tạm `~/.config/opencode/mate-auto-setting.input` (Windows: `%USERPROFILE%\.config\opencode\mate-auto-setting.input`): đọc nội dung raw của nó (dùng shell/đọc file — không in nội dung thô ra chat).
   - Nếu không có file (hoặc file rỗng): coi như **không có input** → chuyển sang bước 4 (xem trạng thái). (Nếu prompt có sẵn `keyproxy: ...` dạng chữ thì dùng phần đó làm input.)
2. **Parse nhiều mục `khoá: giá trị`:**
   - Tách input theo xuống dòng và dấu `;`; bỏ mục rỗng. Mỗi mục tách tại dấu `:` đầu tiên → `key` (trim, lower-case) và `value` (trim).
   - Khoá hiện có: **`keyproxy`** — API key CloudSale (chuỗi hex, không khoảng trắng). Nếu value rỗng → báo “keyproxy rỗng — giữ key cũ”, không ghi đè.
   - Các khoá khác (nếu có) → **vẫn lưu vào `config/settings.json`** dạng chuỗi `key: value` để dùng cho tính năng sau này (chưa dùng ngay), không báo lỗi.
3. **Ghi `config/settings.json`:**
   - Đọc JSON hiện có nếu tồn tại (object; chưa có coi như `{}`), cập nhật các khoá vừa parse, **giữ nguyên khoá khác**, ghi lại UTF-8 hợp lệ.
   - Sau khi xử lý xong: **xoá/truncate file tạm** `~/.config/opencode/mate-auto-setting.input` để không sót key trên đĩa.
   - Thông báo ngắn gọn: đã lưu `keyproxy` (dạng che: 4 ký tự đầu + `…` + 4 ký tự cuối, vd `2a90…3bb4`); các khoá khác chỉ báo tên khoá đã lưu (không in giá trị). **Không bao giờ in toàn bộ API key/giá trị khoá.**
4. **Không có input → xem trạng thái:** đọc `config/settings.json`, báo `keyproxy` đã đặt (dạng che) hay chưa, và liệt kê tên các khoá cấu hình khác đang có (không in giá trị); chưa có `keyproxy` thì nhắc gọi `/setting` rồi nhập `keyproxy: <API_KEY>` vào ô input.
5. **Input không có dấu `:` hợp lệ:** hướng dẫn cú pháp `keyproxy: <API_KEY>` (nhiều mục thì cách nhau `;` hoặc xuống dòng).
6. Nhắc rằng nếu chưa có `keyproxy` thì `proxy: auto` trong `/create-profile-fb`, `check-replace-ip` và tắt autoRenew của `/del-profile` sẽ không dùng được; các chức năng khác không bắt buộc phải có keyproxy.

## Liên hệ

- `/create-profile-fb` đọc `config/settings.json` → `keyproxy` khi input có `proxy: auto` để gọi API CloudSale mua proxy (mục “Proxy auto — mua proxy CloudSale” trong [create-profile-fb.md](create-profile-fb.md)).
