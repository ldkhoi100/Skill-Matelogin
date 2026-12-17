# /setting — Cấu hình skill mate-auto (form nhiều ô)

> Đọc [../SKILL.md](../SKILL.md) trước. Lưu trong **`config/settings.json`** của thư mục skill (`~/.config/opencode/skills/mate-auto/config/settings.json`); **không chia sẻ/commit vì chứa API key**.

## Form hiện tại (2 ô)

| Ô / khoá | Giá trị | Dùng cho |
|---|---|---|
| `keyproxy` | API key CloudSale — chuỗi hex, không khoảng trắng | `proxy: auto`, `check-replace-ip`, tắt autoRenew của `/del-profile` |
| `keyimage` | API key ArgoLink (Bearer token, lấy tại https://argolink.io/app/keys) — chuỗi không khoảng trắng | `/post-wall` tạo ảnh AI Seedream 5.5 (~$0.01/ảnh 1k) |

- Khi `/setting` không có tham số: gọi công cụ **`question`** với một form nhiều ô — mỗi khoá một phần tử `{header: "<khoá>", question: "Nhập <khoá> ... — dán vào ô trả lời; để trống nếu không đổi.", options: [{label:"Để trống — giữ nguyên",...},{label:"Hủy",...}], multiple:false}`. Người dùng dán giá trị vào ô trả lời tự do; **không hỏi key trong chat**.
- Thêm cấu hình mới sau này: thêm phần tử vào mảng `questions` với `header` = tên khoá mới; giá trị lưu theo đúng tên khoá đó.

## Xử lý câu trả lời

1. Với từng ô: trim giá trị. Rỗng hoặc chọn “Để trống — giữ nguyên” → bỏ qua, giữ giá trị cũ. Nếu dán kèm `khoá: giá trị` → tách phần sau dấu `:`. `keyproxy` phải là hex không khoảng trắng; `keyimage` chuỗi không khoảng trắng; khoá khác lưu chuỗi đã trim. Giá trị không hợp lệ → báo ngắn gọn, giữ key cũ, mời gọi `/setting` lại.
2. Đọc JSON hiện có (chưa có coi như `{}`), chỉ cập nhật khoá có giá trị mới, **giữ nguyên khoá khác**, ghi UTF-8 hợp lệ trực tiếp vào file (không tạo file tạm, không ghi key nơi khác).
3. Báo cáo: “đã lưu” + dạng che `4 đầu…4 cuối` hoặc “giữ nguyên”; khoá khác chỉ báo tên. **Không bao giờ in toàn bộ key/giá trị.**

## Trường hợp khác

- Hủy form/không trả lời/tất cả ô trống → chỉ xem trạng thái: `keyproxy`, `keyimage` đã đặt chưa (dạng che), tên khoá khác đang có; nhắc `/setting` cho khoá còn thiếu.
- Người dùng truyền sẵn `/setting keyproxy: ...; keyimage: ...` (cách `;`/xuống dòng) → map từng mục vào đúng khoá, không cần mở form, vẫn không in giá trị.
- Thiếu `keyproxy` → `proxy: auto` trong `/create-profile-fb`, `check-replace-ip`, tắt autoRenew của `/del-profile` không dùng được; thiếu `keyimage` → `/post-wall` không tạo được ảnh AI. Tính năng khác vẫn chạy bình thường.
