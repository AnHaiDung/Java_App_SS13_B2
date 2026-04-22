1. Hibernate bắt buộc phải có @Id vì:
   - Nếu không có @Id, Hibernate sẽ không biết dựa vào đâu để thực hiện các thao tác như cập nhật (update), xóa (delete) hoặc truy vấn một đối tượng cụ thể, dẫn đến lỗi "No identifier specified for entity".
2. Cách cấu hình để tên bảng trong DB khác với tên Class 
   - Để thay đổi theo quy định (ví dụ: medicines), chúng ta sử dụng Annotation @Table(name = "tên_bảng") đặt ngay phía trên tên Class.