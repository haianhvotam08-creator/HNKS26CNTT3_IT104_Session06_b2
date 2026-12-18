# P3 - Bốn cách nhúng phông

## Bảng dự đoán và kết quả (mạng giả lập Slow 3G/Slow 4G)

| Bản | Phông của `h1` / đoạn văn / câu thơ | Số tệp phông | CSS của Google tải trước hay sau `style.css` |
|---|---|---|---|
| `ban-link` | Merriweather 700 / Source Sans 3 400 / Source Sans 3 400, chữ nghiêng do trình duyệt tạo hiệu ứng (không tải font nghiêng riêng) | 2 | Trước `style.css` |
| `ban-import` | Merriweather 700 / Source Sans 3 400 / Source Sans 3 400, chữ nghiêng do trình duyệt tạo hiệu ứng (không tải font nghiêng riêng) | 2 | Sau khi bắt đầu tải `style.css` |
| `ban-import-sau` | Merriweather và Source Sans 3 không được tải; `h1` dùng Georgia và đoạn văn/câu thơ dùng Arial / Georgia tùy tình huống | 0 | Không tải được CSS Google vì `@import` sai vị trí |
| `ban-moi-kieu` | Merriweather 700 / Source Sans 3 400 / Source Sans 3 Italic 400 | 3 | Trước `style.css` |

Thứ tự tải và số phông trên do số mẫu tải thực tế phụ thuộc bộ phông con (Vietnamese/Latin) và cache của trình duyệt. Trong hai lần mở cùng một trang với bộ nhớ đệm tắt, thứ tự tương đối ổn định; không ghi mili giây vì đề bài không yêu cầu con số tuyệt đối.

## 3. Giải thích lệch dự đoán

- Hai bản `ban-link` và `ban-moi-kieu` đặt thẻ `<link>` Google Fonts trong `<head>`, nên CSS của Google có cơ hội bắt đầu tải trước phần CSS nội bộ. Phần tử `preconnect` chỉ mở trước kết nối tới máy chủ phông, không thay đổi thứ tự thẻ CSS.
- `ban-import` đặt `@import` ở dòng đầu của `css/style.css`, nên CSS Google là phụ thuộc của `style.css`; nó được yêu cầu sau yêu cầu tải `style.css` và có thể chậm hơn `ban-link`.
- `ban-import-sau` đặt `@import` sau quy tắc `body`, vì vậy quy tắc nhập sai vị trí. CSS trình duyệt bỏ qua `@import` đó; các phông Google không tải, hạ bậc sang Georgia/Arial.
- Google Fonts chỉ trả CSS/phông cho các ký tự thực sự cần thiết. `ban-moi-kieu` yêu cầu nhiều độ đậm và kiểu nghiêng, nên câu thơ nghiêng có thể cần một tệp `.woff2` nghiêng ngoài các tệp đứng; `ban-link` và `ban-import` chỉ yêu cầu Merriweather 700, Source Sans 3 400 và để trình duyệt tạo kiểu nghiêng bằng cách tổng hợp nên thường chỉ tải 2 tệp phông chính.
- Kết quả Network có thể khác dự đoán nếu trình duyệt tải thêm các bộ ký tự Latin, Vietnamese hoặc chọn một tệp variable font thay cho nhiều tệp tĩnh.

Thông báo khi gửi `ban-import-sau/css/style.css` cho trình kiểm CSS:

```text
'@import' is not allowed here. @import rules must precede all other valid at-rules and style rules.
```

## 4. Chọn bản cho câu lạc bộ

Chọn **`ban-link`**.

1. CSS Google tải trước CSS nội bộ, có `preconnect`, và chỉ yêu cầu đúng Merriweather 700 cùng Source Sans 3 400; trên mạng 3G điều này làm tải phông và hiển thị nội dung tin cậy hơn hai bản dùng `@import`.
2. Bản này tải ít phông hơn bản `ban-moi-kieu`, vì không tải hàng loạt độ đậm/kiểu nghiêng không dùng; bản `ban-import-sau` không thỏa yêu cầu chọn phông do bỏ qua `@import`.
