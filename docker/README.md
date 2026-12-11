# Odoo 19 Homelab Docker Setup

Cấu hình **Odoo 19 Community** + **PostgreSQL 15** cho môi trường homelab, chỉ bind vào IP `100.119.185.5`.

## Cấu trúc thư mục

- `docker-compose.yml`: Định nghĩa `db` (mở port `5432` trên `100.119.185.5` để tiện kết nối DBeaver/pgAdmin khi học) và `web` (bind `100.119.185.5:8069` & `8072`).
- `.env` / `.env.example`: Biến môi trường cho Compose, IP bind, port và version image.
- `env/db.env` / `env/db.env.example`: Biến môi trường riêng cho container `db`.
- `env/odoo.env` / `env/odoo.env.example`: Biến kết nối DB riêng cho container `web`.
- `config/odoo.conf`: Cấu hình Odoo (`list_db = True` để tiện tạo/reset DB khi học; có sẵn dòng `; dev_mode = reload,qweb,xml` để bật hot-reload khi code module).
- `addons/`: Thư mục chứa custom modules (`/mnt/extra-addons`).
- `backups/`: Thư mục lưu backup (đã ignore khỏi Git).

## Khởi chạy (dành cho thành viên mới clone repo)

1. Tạo các file cấu hình từ file mẫu:
   ```bash
   cd docker
   cp .env.example .env
   cp env/db.env.example env/db.env
   cp env/odoo.env.example env/odoo.env
   cp config/odoo.conf.example config/odoo.conf
   ```
2. (Tùy chọn) Đổi mật khẩu trong `env/db.env`, `env/odoo.env` (hai file này phải khớp `PASSWORD`) và `admin_passwd` trong `config/odoo.conf`. Nếu chạy trên máy cá nhân, đặt `HOMELAB_BIND_IP=0.0.0.0` (hoặc `127.0.0.1`) trong `.env`.
3. Chạy container:
   ```bash
   docker compose up -d
   ```

Truy cập:
- **Odoo 19 Web:** `http://100.119.185.5:8069`
- **Database Manager:** `http://100.119.185.5:8069/web/database/manager` (dùng `admin_passwd` trong `config/odoo.conf`)
- **PostgreSQL (cho DBeaver/pgAdmin):** `100.119.185.5:5432` (user/pass trong `env/db.env`)

> **Lưu ý:** Nếu chạy thử ngay trên laptop hoặc muốn mở cho cả mạng LAN, đổi `HOMELAB_BIND_IP=0.0.0.0` (hoặc `127.0.0.1`) trong `.env`.
