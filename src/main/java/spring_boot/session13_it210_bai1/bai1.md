Phần 1: Phân tích các vấn đề kỹ thuật
Tại sao thiếu hibernate.dialect lại khiến Hibernate không thể khởi động? Thuộc tính nào giúp Hibernate tự động tạo bảng (medicines, prescriptions) từ Java Class?

-> -Vì mỗi hệ quản trị cơ sở dữ liệu (MySQL, PostgreSQL, Oracle,...) có những biến thể cú pháp SQL riêng.
hibernate.dialect đóng vai trò để Hibernate biết cách dịch các thao tác từ Java sang đúng cú pháp SQL đặc thù của loại cơ sở dữ liệu đó
Nếu thiếu, Hibernate không biết phải làm việc với Database theo ngôn ngữ nào nên không thể khởi động

- Thuộc tính tự động tạo bảng từ Java Class: 
- Đó là thuộc tính hibernate.hbm2ddl.auto 
- thường được đặt giá trị là update hoặc create để tự động tạo/cập nhật cấu trúc bảng dựa trên các Class Java
