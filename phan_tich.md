# Phân tích vấn đề "mất trí nhớ" của giỏ hàng

**1. Giải thích luồng chạy và nguyên nhân gây lỗi:**
Vấn đề xuất phát từ việc sử dụng `HttpServletRequest` để lưu trữ dữ liệu giỏ hàng, kết hợp với lệnh `redirect`.

- **Vòng đời của `HttpServletRequest`**: Một đối tượng request chỉ tồn tại trong vòng đời của duy nhất một chu kỳ gửi yêu cầu (request) và nhận phản hồi (response). Ngay khi server trả về response cho client, request đó sẽ bị hủy bỏ, mang theo tất cả dữ liệu được thiết lập bên trong `request.setAttribute`.
- **Cơ chế của lệnh redirect**: Khi controller trả về chuỗi `"redirect:/checkout"`, máy chủ sẽ phản hồi với mã trạng thái HTTP 302, báo cho trình duyệt biết cần gửi một **HTTP Request hoàn toàn mới** đến URL `/checkout`. 

Do trình duyệt đã tạo một request mới tinh để truy cập trang `/checkout`, nên mọi thông tin (giỏ hàng) lưu ở request lúc nãy trong phương thức `/add-to-cart` đều không còn tồn tại. Do đó `request.getAttribute("myCart")` trả về null, và giỏ hàng trống không.

**2. Kết luận:**
Lỗi này là do sự kết hợp của **cơ chế vòng đời cực ngắn của `HttpServletRequest`** và **lệnh `redirect`** (tạo một request mới).

**Giải pháp đề xuất:** Sử dụng `HttpSession` thay cho `HttpServletRequest`. Session là phiên làm việc, được lưu trên máy chủ và được gắn với trình duyệt của người dùng thông qua Cookie (JSESSIONID). Do đó, dữ liệu giỏ hàng sẽ được tồn tại xuyên suốt nhiều request khác nhau cho đến khi người dùng tắt trình duyệt (hoặc hết hạn session).
