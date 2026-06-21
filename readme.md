# DanTmail - Temporary Email Server

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Flask](https://img.shields.io/badge/Flask-Web%20Panel-green)
![SMTP](https://img.shields.io/badge/SMTP-Port%2025-orange)
![Status](https://img.shields.io/badge/Status-Active-success)

**DanTmail** adalah aplikasi temporary email / email sementara berbasis Python yang mendukung banyak domain sekaligus.  
Aplikasi ini menjalankan **SMTP Server** untuk menerima email masuk dan **Web Panel** untuk membaca inbox secara realtime melalui browser.

Project ini cocok untuk kebutuhan testing, disposable email pribadi, demo aplikasi, dan sistem email sementara berbasis domain sendiri.

---

## Fitur Utama

- Temporary email dengan domain sendiri
- Mendukung banyak domain
- Generate alamat email otomatis
- Inbox realtime via web
- SMTP receiver menggunakan port 25
- Web panel menggunakan Flask
- Panel admin untuk melihat statistik user, inbox, log, dan status VPS
- Penyimpanan email menggunakan SQLite
- Monitoring CPU, RAM, disk, uptime, IP publik, dan network
- Systemd service agar berjalan otomatis setelah VPS reboot

---

## Teknologi

- Python 3
- Flask
- aiosmtpd
- Gunicorn
- SQLite
- psutil
- Systemd

---

## Persyaratan VPS

Sebelum install, pastikan VPS memenuhi syarat berikut:

- Ubuntu Server 20.04 / 22.04 / Debian 11 / Debian 12
- Akses root
- IP publik statis
- Port 25 terbuka untuk SMTP
- Port 80 terbuka untuk web panel
- Minimal 1 domain aktif

> Catatan: Banyak provider VPS memblokir port 25 secara default. Jika email tidak masuk, pastikan port 25 sudah dibuka oleh provider VPS.

---

## Konfigurasi DNS

Agar email bisa diterima oleh server DanTmail, atur DNS domain seperti ini:

| Type | Name/Host | Value/Target | Priority | Keterangan |
|---|---|---|---|---|
| A | @ | IP_VPS_KAMU | - | Mengarahkan domain ke VPS |
| MX | @ | domainkamu.com | 10 | Mengarahkan email masuk ke server |

Contoh jika domain kamu `example.com` dan IP VPS `1.2.3.4`:

```text
A     @     1.2.3.4
MX    @     example.com    Priority 10
```

Jika memakai Cloudflare, pastikan record untuk mail/MX menggunakan **DNS Only**, bukan proxy awan oranye.

---

## Instalasi

Login ke VPS sebagai root, lalu jalankan:

```bash
apt update && apt upgrade -y
apt install python3 python3-pip git -y
```

Clone repository:

```bash
git clone https://github.com/harimu63/DanTmail.git
cd DanTmail
```

Install dependency:

```bash
pip3 install -r requirements.txt
```

Jika `requirements.txt` bermasalah, bisa install manual:

```bash
pip3 install flask aiosmtpd gunicorn psutil
```

---

## Konfigurasi Domain

Edit file `domains.json`:

```bash
nano domains.json
```

Isi dengan domain yang ingin digunakan:

```json
[
  "domainkamu.com",
  "domainkedua.com"
]
```

Simpan dengan `CTRL + X`, lalu `Y`, lalu `Enter`.

---

## Konfigurasi Admin

Edit file `config.json`:

```bash
nano config.json
```

Contoh isi:

```json
{
  "admin_username": "admin",
  "admin_password": "GantiPasswordKuat",
  "secret_key": "GantiDenganRandomStringPanjang",
  "app_name": "DanTmail"
}
```

Wajib ganti:

- `admin_username`
- `admin_password`
- `secret_key`
- `app_name`

> Jangan upload `config.json` asli ke repository public karena berisi password admin dan secret key.

---

## Menjalankan Manual

Untuk menjalankan aplikasi secara manual:

```bash
python3 launcher.py
```

Aplikasi akan menjalankan:

- SMTP Server di port `25`
- Web Panel di port `80`

Akses web panel:

```text
http://IP_VPS_KAMU
```

Panel admin:

```text
http://IP_VPS_KAMU/admin
```

---

## Menjalankan dengan Systemd

Buat service:

```bash
nano /etc/systemd/system/dantmail.service
```

Isi dengan konfigurasi berikut:

```ini
[Unit]
Description=DanTmail Temporary Email Service
After=network.target

[Service]
Type=simple
User=root
Group=root
WorkingDirectory=/root/DanTmail
ExecStart=/usr/bin/python3 /root/DanTmail/launcher.py
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Simpan, lalu aktifkan service:

```bash
systemctl daemon-reload
systemctl enable dantmail
systemctl start dantmail
```

Cek status:

```bash
systemctl status dantmail --no-pager -l
```

Cek log:

```bash
journalctl -u dantmail -f
```

---

## Update dari GitHub

Jika ada update terbaru:

```bash
cd /root/DanTmail
git pull origin main
systemctl restart dantmail
```

---

## Struktur File

```text
DanTmail/
├── app.py              # Web app Flask dan API admin
├── launcher.py         # Menjalankan web server dan SMTP server
├── smtp_runner.py      # SMTP receiver untuk email masuk
├── database.py         # Database SQLite
├── domains.json        # Daftar domain yang diizinkan
├── config.json         # Konfigurasi admin dan app name
├── names.json          # Daftar nama random email
├── templates/          # Tampilan web
├── requirements.txt    # Dependency Python
└── readme.md           # Dokumentasi project
```

---

## Keamanan

Sebelum repository dipublish, pastikan file berikut tidak ikut terupload:

```text
config.json
emails.db
system.log
__pycache__/
*.pyc
venv/
.env
```

Gunakan `.gitignore` agar file sensitif tidak ikut masuk ke GitHub.

---

## Troubleshooting

### Email tidak masuk

Cek port 25:

```bash
ss -tulpn | grep :25
```

Cek DNS MX:

```bash
nslookup -type=mx domainkamu.com
```

Cek log service:

```bash
journalctl -u dantmail -f
```

### Web tidak bisa dibuka

Cek port 80:

```bash
ss -tulpn | grep :80
```

Cek firewall:

```bash
ufw status
```

Jika firewall aktif, buka port:

```bash
ufw allow 25
ufw allow 80
```

### Service gagal start

Cek detail error:

```bash
systemctl status dantmail --no-pager -l
journalctl -u dantmail -n 100 --no-pager
```

---

## Disclaimer

DanTmail dibuat untuk kebutuhan testing, disposable email pribadi, dan penggunaan legal.  
Pengguna bertanggung jawab penuh atas penggunaan aplikasi ini pada server masing-masing.

---

## Credits

Dikelola oleh [harimu63](https://github.com/harimu63)

Created with ❤️ for DanTmail.
