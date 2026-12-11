# Odoo 19 Docker

## Khởi chạy
```bash
cd docker
cp .env.example .env
cp env/db.env.example env/db.env
cp env/odoo.env.example env/odoo.env
cp config/odoo.conf.example config/odoo.conf
docker compose up -d
```

- **Odoo:** `http://localhost:8069` (hoặc `http://<IP>:8069`)
- **DB Manager:** `/web/database/manager` (`admin_passwd` trong `config/odoo.conf`)
- **PostgreSQL:** cổng `5432` (tài khoản trong `env/db.env`)
- **Custom addons:** đặt module trong `addons/`

> Nếu chạy local trên máy cá nhân, đặt `HOMELAB_BIND_IP=0.0.0.0` (hoặc `127.0.0.1`) trong `.env`.
