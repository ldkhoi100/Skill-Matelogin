# /setting — Cấu hình skill mate-auto (keyproxy)

> File quy trình của skill `mate-auto` — agent phải nạp [../SKILL.md](../SKILL.md) trước.

Lưu/đọc cấu hình của skill `mate-auto` trong file cố định **`config/settings.json` nằm trong thư mục skill** (cùng cấp `SKILL.md`; Windows: `%USERPROFILE%\.config\opencode\skills\mate-auto\config\settings.json`). File này đi kèm khi copy nguyên thư mục skill nên dùng được ngay trên máy mới; **không chia sẻ công khai vì chứa API key**.

## Cách lấy input: mở ô input của OpenCode (không nhập key vào chat)

Khi người dùng gọi `/setting`:

1. **Không hỏi key trong chat và không yêu cầu họ gõ key vào composer.** Agent gọi công cụ **`question`** của OpenCode để mở **form/ô input tương tác** ngay trong OpenCode cho người dùng nhập dữ liệu cấu hình (ô trả lời tự do — free-form answer).
   - Nội dung câu hỏi trong form: yêu cầu nhập cấu hình dạng `khoá: giá trị` (hiện hỗ trợ `keyproxy: <API_KEY>` — API key CloudSale). Nếu có nhiều mục thì nhập nhiều dòng hoặc cách nhau bởi `;` (cho các tính năng sau này), ví dụ: `keyproxy: <API_KEY>; key2: value2`.
   - Gợi ý rõ: **có thể để trống ô input** (hoặc bỏ qua) nếu chỉ muốn xem trạng thái hiện tại. Có thể kèm lựa chọn “Để trống — xem trạng thái” / “Hủy”; người dùng vẫn luôn có thể gõ câu trả lời tự do trong ô input.
2. **Nếu người dùng đã truyền sẵn tham số sau `/setting`** (vd `/setting keyproxy: ...`): dùng luôn phần đó làm dữ liệu đầu vào (không cần mở form lại), nhưng **không in lại giá trị**.
3. **Nếu `question` bị hủy/không có câu trả lời, hoặc câu trả lời rỗng** → coi như không có input → chỉ xem trạng thái (bước 5).

## Xử lý dữ liệu người dùng nhập

1. **Parse nhiều mục `khoá: giá trị`:**
   - Tách input theo xuống dòng và dấu `;`; bỏ mục rỗng. Mỗi mục tách tại dấu `:` đầu tiên → `key` (trim, lower-case) và `value` (trim).
   - Khoá hiện có: **`keyproxy`** — API key CloudSale (chuỗi hex, không khoảng trắng). Nếu value rỗng → báo “keyproxy rỗng — giữ key cũ”, không ghi đè.
   - Các khoá khác (nếu có) → **vẫn lưu vào `config/settings.json`** dạng chuỗi `key: value` để dùng cho tính năng sau này, không báo lỗi.
2. **Ghi `config/settings.json`:**
   - Đọc JSON hiện có nếu tồn tại (object; chưa có coi như `{}`), cập nhật các khoá vừa parse, **giữ nguyên khoá khác**, ghi lại UTF-8 hợp lệ.
   - Không ghi key ra file khác, không tạo file tạm, không in toàn bộ key/giá trị trong câu trả lời.
3. **Báo cáo ngắn gọn:** đã lưu `keyproxy` (dạng che: 4 ký tự đầu + `…` + 4 ký tự cuối, vd `2a90…3bb4`); các khoá khác chỉ báo tên khoá đã lưu (không in giá trị). **Không in toàn bộ API key/giá trị khoá.**

## Không có input → xem trạng thái

- Đọc `config/settings.json`, báo `keyproxy` đã đặt (dạng che) hay chưa; liệt kê tên các khoá cấu hình khác đang có (không in giá trị).
- Chưa có `keyproxy` → nhắc gọi `/setting` rồi nhập `keyproxy: <API_KEY>` vào ô input của OpenCode.
- Nhắc rằng nếu chưa có `keyproxy` thì `proxy: auto` trong `/create-profile-fb`, `check-replace-ip` và tắt autoRenew của `/del-profile` sẽ không dùng được; các chức năng khác không bắt buộc phải có keyproxy.

## Input không có dấu `:` hợp lệ

- Hướng dẫn cú pháp `keyproxy: <API_KEY>` (nhiều mục thì cách nhau `;` hoặc xuống dòng); có thể gọi `/setting` lại để mở ô input nhập lại.

## Liên hệ

- `/create-profile-fb` đọc `config/settings.json` → `keyproxy` khi input có `proxy: auto` để gọi API CloudSale mua proxy (mục “Proxy auto — mua proxy CloudSale” trong [create-profile-fb.md](create-profile-fb.md)).
