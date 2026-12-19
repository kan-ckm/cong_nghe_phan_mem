# Kịch bản Kiểm thử (Test Cases) - Module CRM (Odoo 19)

## 1. Môi trường kiểm thử
- **Hệ điều hành:** Windows (Docker Desktop + WSL 2)
- **Container:** `odoo:19.0` (`odoo19-homelab-web-1`) và `postgres:15` (`odoo19-homelab-db-1`)
- **Đường dẫn:** `http://localhost:8069/odoo/crm`

## 2. Bảng Test Cases chi tiết

| Mã TC | Chức năng | Tiền điều kiện | Các bước thực hiện | Kết quả mong đợi | Kết quả thực tế | Trạng thái |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **TC01** | Thêm giai đoạn (Stage) mới | Đăng nhập tài khoản Admin, đã cài đặt CRM | 1. Bấm `+ Giai đoạn` ở cuối bảng Kanban<br>2. Nhập `Chờ ký hợp đồng` và kéo vào giữa *Đề xuất* và *Đạt* | Cột `Chờ ký hợp đồng` xuất hiện đúng vị trí | Đúng như mong đợi | Đạt |
| **TC02** | Tạo cơ hội mới | Đang ở màn hình *Quy trình bán hàng* | 1. Bấm nút **Mới**<br>2. Nhập tên cơ hội, khách hàng, doanh thu `50.000.000`<br>3. Bấm **Thêm** | Thẻ cơ hội nằm ở cột **Mới**, tổng tiền ở đầu cột tự động cộng thêm | Đúng như mong đợi | Đạt |
| **TC03** | Kéo thả chuyển giai đoạn | Có sẵn cơ hội ở cột **Mới** | Giữ chuột vào thẻ cơ hội, kéo thả sang cột **Đề xuất** / **Chờ ký hợp đồng** | Thẻ chuyển sang cột mới, tổng tiền hai cột tự động cập nhật | Đúng như mong đợi | Đạt |
| **TC04** | Lên lịch hoạt động (Activity) | Đã mở chi tiết một cơ hội | 1. Ở khung Chatter, bấm **Hoạt động**<br>2. Chọn *Gọi*, chọn ngày đến hạn<br>3. Bấm **Lưu** | Lịch hoạt động hiển thị trong khung Chatter và trên thẻ Kanban | Đúng như mong đợi | Đạt |
| **TC05** | Chốt Thắng (Won) | Cơ hội đang ở bất kỳ cột nào | Mở chi tiết cơ hội → bấm nút **Đạt (Won)** | Hiện ruy-băng xanh *ĐẠT*, xác suất `100,00 %` | Đúng như mong đợi | Đạt |
| **TC06** | Xem báo cáo Pipeline | Có ít nhất 1 cơ hội trong hệ thống | Chọn biểu tượng *Biểu đồ* hoặc *Bảng Pivot* ở góc trên bên phải | Hiển thị biểu đồ / bảng thống kê doanh thu dự kiến theo giai đoạn | Đúng như mong đợi | Đạt |
