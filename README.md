# What's your nerd type?

Quiz tính cách vui cho cộng đồng **Nerd Club**: trả lời 13 câu hỏi đời thường, lật lá bài để biết mình thuộc 1 trong 8 kiểu "nerd", tải ảnh story để khoe, rồi tham gia group Nerd Club.

Toàn bộ web nằm trong một file duy nhất: `index.html`. Không cần cài đặt hay build.

## Sửa câu hỏi và nội dung kết quả

Nội dung được đọc từ Google Sheet **Nerd Type Quiz · Database**:
https://docs.google.com/spreadsheets/d/1M2msOxvf5iYJ3xLt4cnoZ0jV9p8msbElTJSweEQTHqE/edit

- Sheet `cau_hoi`: câu hỏi, đáp án, mã điểm, bật/tắt đáp án.
- Sheet `nerd_types`: tagline, siêu năng lực, "tật" đáng yêu, cạ cứng, chủ đề tranh luận.
- Sheet `kiem_tra`: tự báo cân bằng hay lệch giữa các trục.
- Sheet `huong_dan`: giải thích từng cột.

Sửa trong sheet rồi tải lại trang là thấy (Google có thể mất vài phút để cập nhật). Không cần sửa code.

Lưu ý:
- Sheet phải để chế độ chia sẻ **Bất kỳ ai có đường liên kết → Người xem**, nếu không web sẽ không đọc được.
- Không đổi tên sheet và tên cột ở dòng 1.
- Nếu không đọc được sheet, web tự dùng bộ câu hỏi có sẵn trong `index.html`.

## Các chỗ có thể chỉnh trong code

Ở đầu thẻ `<script>` trong `index.html`:

| Hằng số | Ý nghĩa |
|---|---|
| `JOIN_URL` | Link nút "Tham gia Nerd Club" |
| `SHEET_ID` | ID của Google Sheet chứa nội dung |

## Cách 8 nerd type được tính

Mỗi đáp án cộng điểm cho các chữ cái trong mã điểm:

| Trục | Cực A | Cực B |
|---|---|---|
| Cách tò mò | S = Đào sâu | R = Đào rộng |
| Cách thể hiện | T = Tranh luận | K = Kể chuyện |
| Mục đích | L = Lý thuyết | H = Thực hành |

Ghép 3 cực thắng ra kết quả: STL Debater, STH Fact-Checker, SKL Rabbit-Holer, SKH Tinkerer, RTL Futurist, RTH Fixer, RKL Connector, RKH Storyteller.

## Tên miền riêng

Web chạy bằng GitHub Pages. Để dùng tên miền như `quiz.nerdsociety.com.vn`:

1. Người quản lý tên miền thêm bản ghi **CNAME**: tên `quiz`, giá trị `jasonn2612.github.io` (hoặc tài khoản GitHub sở hữu repo này).
2. Vào **Settings → Pages → Custom domain**, điền `quiz.nerdsociety.com.vn`, bấm Save và bật **Enforce HTTPS** khi có thể.

## Bàn giao

- Repo: **Settings → Transfer ownership** sang tài khoản GitHub mới. Khi đó bản ghi CNAME phải trỏ về `<tài-khoản-mới>.github.io`.
- Google Sheet: chia sẻ quyền chỉnh sửa hoặc chuyển quyền sở hữu. ID sheet giữ nguyên nên không cần sửa code.
