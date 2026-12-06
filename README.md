# Bài 1: Xử lý sự cố sập Nginx (Lỗi cú pháp cấu hình)

## 1. Cấu trúc thư mục
- `app.conf`: File cấu hình Nginx đã sửa lỗi thiếu dấu `;` ở dòng `proxy_pass`.
- `README.md`: Trình bày nguyên nhân lỗi, cách sửa và lệnh kiểm tra/reload dịch vụ.

## 2. Nguyên nhân và cách sửa lỗi
- **Thông báo lỗi:** `nginx: [emerg] unexpected "proxy_set_header" in /etc/nginx/sites-enabled/app.conf:7`
- **Nguyên nhân:** Dòng `proxy_pass http://localhost:8080` (dòng 6) thiếu dấu chấm phẩy `;` ở cuối chỉ thị.
- **Cách sửa:** Thêm dấu `;` thành `proxy_pass http://localhost:8080;`.

## 3. Lệnh kiểm tra và reload Nginx
1. Kiểm tra cú pháp:
   ```bash
   sudo nginx -t