# Velvet Backend (`velvet-admin`)

## Production Server SSH Access & Deployment Guide

The Velvet backend is hosted on a cPanel/WHM VPS (`velvet-app.com`, `/home/velvetapp/public_html`).  
Password-based SSH login is disabled on the server—developers must use **SSH key authentication**.

---

### 1. Generate an SSH Key (if you don't already have one)

On your local machine (macOS / Linux):

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

Copy your **public** key (`~/.ssh/id_ed25519.pub`):

```bash
cat ~/.ssh/id_ed25519.pub
```

> **Note:** Never share or commit your private key (`~/.ssh/id_ed25519`). Only share the `.pub` public key.

---

### 2. Authorize Your Public Key in cPanel

You can authorize your public key in either of two ways:

#### Option A: Via cPanel SSH Access UI
1. Log in to **cPanel** → **Security → SSH Access → Manage SSH Keys**.
2. Click **Import Key**, give it a name (e.g., `dev_mac`), leave the private key blank, and paste the contents of `~/.ssh/id_ed25519.pub` into the **Public Key** field.
3. Click **Import**.
4. Return to **Manage SSH Keys**, click **Manage** next to your key, and click **Authorize**.

#### Option B: Directly via cPanel File Manager
1. Open **cPanel → File Manager** and navigate to `/home/velvetapp/.ssh/`.
2. Open `authorized_keys` → **Edit** (ensure permissions are `0600` on `authorized_keys` and `0700` on `.ssh`).
3. Paste your public key (`ssh-ed25519 ...`) on a **new line** at the bottom and click **Save Changes**.

---

### 3. Connect via SSH

```bash
ssh -i ~/.ssh/id_ed25519 velvetapp@velvet-app.com
```

Once connected, navigate to the Laravel root:

```bash
cd /home/velvetapp/public_html
```

---

### 4. Common Developer Commands

#### Deploy / Update a File via `scp` (with Backup)
```bash
# 1. Back up the existing file on the server
ssh -i ~/.ssh/id_ed25519 velvetapp@velvet-app.com \
  "cp /home/velvetapp/public_html/app/Services/MessageService.php /home/velvetapp/public_html/app/Services/MessageService.php.bak_$(date +%Y%m%d)"

# 2. Upload the updated file
scp -i ~/.ssh/id_ed25519 app/Services/MessageService.php \
  velvetapp@velvet-app.com:/home/velvetapp/public_html/app/Services/MessageService.php

# 3. Verify PHP syntax on the server
ssh -i ~/.ssh/id_ed25519 velvetapp@velvet-app.com \
  "php -l /home/velvetapp/public_html/app/Services/MessageService.php"
```

#### Inspect Logs & Server Status
```bash
# Tail Laravel logs
ssh -i ~/.ssh/id_ed25519 velvetapp@velvet-app.com "tail -n 50 /home/velvetapp/public_html/storage/logs/laravel.log"

# Check server load, memory, and disk
ssh -i ~/.ssh/id_ed25519 velvetapp@velvet-app.com "uptime && free -h && df -h /home/velvetapp"

# Check git status on production
ssh -i ~/.ssh/id_ed25519 velvetapp@velvet-app.com "cd /home/velvetapp/public_html && git status -s"
```

#### Clear / Refresh Laravel Caches
```bash
ssh -i ~/.ssh/id_ed25519 velvetapp@velvet-app.com "cd /home/velvetapp/public_html && php artisan optimize:clear"
```

> **Note on System Administration:** The `velvetapp` SSH account runs inside `jailshell` (user-level access). System-level tasks such as updating Exim, restarting `php-fpm`/`httpd`/`mysql`, or viewing all root processes (`top`/`ps aux` across all users) require **`root` SSH** or **WHM** access.

---

<p align="center"><a href="https://laravel.com" target="_blank"><img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="400" alt="Laravel Logo"></a></p>

<p align="center">
<a href="https://github.com/laravel/framework/actions"><img src="https://github.com/laravel/framework/workflows/tests/badge.svg" alt="Build Status"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/dt/laravel/framework" alt="Total Downloads"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/v/laravel/framework" alt="Latest Stable Version"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/l/laravel/framework" alt="License"></a>
</p>

## About Laravel

Laravel is a web application framework with expressive, elegant syntax. We believe development must be an enjoyable and creative experience to be truly fulfilling. Laravel takes the pain out of development by easing common tasks used in many web projects, such as:

- [Simple, fast routing engine](https://laravel.com/docs/routing).
- [Powerful dependency injection container](https://laravel.com/docs/container).
- Multiple back-ends for [session](https://laravel.com/docs/session) and [cache](https://laravel.com/docs/cache) storage.
- Expressive, intuitive [database ORM](https://laravel.com/docs/eloquent).
- Database agnostic [schema migrations](https://laravel.com/docs/migrations).
- [Robust background job processing](https://laravel.com/docs/queues).
- [Real-time event broadcasting](https://laravel.com/docs/broadcasting).

Laravel is accessible, powerful, and provides tools required for large, robust applications.

## Learning Laravel

Laravel has the most extensive and thorough [documentation](https://laravel.com/docs) and video tutorial library of all modern web application frameworks, making it a breeze to get started with the framework.

You may also try the [Laravel Bootcamp](https://bootcamp.laravel.com), where you will be guided through building a modern Laravel application from scratch.

If you don't feel like reading, [Laracasts](https://laracasts.com) can help. Laracasts contains thousands of video tutorials on a range of topics including Laravel, modern PHP, unit testing, and JavaScript. Boost your skills by digging into our comprehensive video library.

## Laravel Sponsors

We would like to extend our thanks to the following sponsors for funding Laravel development. If you are interested in becoming a sponsor, please visit the [Laravel Partners program](https://partners.laravel.com).

### Premium Partners

- **[Vehikl](https://vehikl.com)**
- **[Tighten Co.](https://tighten.co)**
- **[Kirschbaum Development Group](https://kirschbaumdevelopment.com)**
- **[64 Robots](https://64robots.com)**
- **[Curotec](https://www.curotec.com/services/technologies/laravel)**
- **[DevSquad](https://devsquad.com/hire-laravel-developers)**
- **[Redberry](https://redberry.international/laravel-development)**
- **[Active Logic](https://activelogic.com)**

## Contributing

Thank you for considering contributing to the Laravel framework! The contribution guide can be found in the [Laravel documentation](https://laravel.com/docs/contributions).

## Code of Conduct

In order to ensure that the Laravel community is welcoming to all, please review and abide by the [Code of Conduct](https://laravel.com/docs/contributions#code-of-conduct).

## Security Vulnerabilities

If you discover a security vulnerability within Laravel, please send an e-mail to Taylor Otwell via [taylor@laravel.com](mailto:taylor@laravel.com). All security vulnerabilities will be promptly addressed.

## License

The Laravel framework is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).
