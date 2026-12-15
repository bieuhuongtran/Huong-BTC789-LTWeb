# Bài 1 – Murach Java Web Chapters 7–9

Ứng dụng Java Servlet/JSP độc lập để thực hành Cookies, Sessions, EL, JSTL, Music Store và Shopping Cart.

## Chức năng

- Hiển thị album, chào người dùng qua cookie và xem/xóa cookies.
- Đăng ký tải album, lưu thông tin người dùng trong session và cookie 3 năm.
- Thêm, cập nhật, xóa sản phẩm trong giỏ hàng lưu theo session.
- Đăng ký email, hiển thị thông tin bằng EL và danh sách bằng JSTL.

## Chạy local

Cần Java 17+ và Maven 3.9+.

```sh
mvn clean package
```

Chạy ứng dụng bằng Docker:

```sh
docker build -t huong-btc789-ltweb .
docker run --rm -p 8080:8080 huong-btc789-ltweb
```

Mở http://localhost:8080/.

## Render

Repository có Render Blueprint trong `render.yaml`, khai báo Web Service Docker tên `huong-btc789-ltweb` trên gói free. Chọn **New → Blueprint** trong Render Dashboard và kết nối repository này. Dịch vụ đọc cổng `PORT` Render cấp, mặc định 8080 khi chạy local.`render.yaml`, khai báo Web Service Docker tên `huong-btc789-ltweb` trên gói free. Chọn **New → Blueprint** trong Render Dashboard và kết nối repository này. Dịch vụ đọc cổng `PORT` Render cấp, mặc định 8080 khi chạy local.

## Công nghệ

Java 17, Jakarta Servlet 6, JSP 3.1, JSTL 3, Maven, Tomcat 11.

