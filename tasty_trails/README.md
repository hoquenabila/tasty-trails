# Tasty Trails

A food blog web application built with **PHP, MySQL, HTML, CSS and JavaScript** using an MVC structure. Members share food experiences and review dishes, and admins manage restaurants and menus.

## Features
- Register, log in and manage a profile (with profile picture upload)
- Two roles: **admin** and **member**
- Restaurants and menu items (managed by admins)
- Reviews on menu items
- Food experience posts with comments
- Admin dashboard to view members and reviews
- Small JSON API for search, reviews and comments

## Tech stack
PHP 8 (PDO), MySQL, HTML, CSS, JavaScript, Apache, Docker

## Security
- Passwords are stored as hashes (`password_hash` / `password_verify`)
- CSRF tokens on forms
- Prepared statements in the models
- Uploaded images are checked by MIME type and size (max 2 MB)

## Run with Docker (recommended)
You only need [Docker Desktop](https://www.docker.com/products/docker-desktop/).

```bash
git clone https://github.com/hoquenabila/tasty-trails.git
cd tasty-trails
docker compose up --build
```

Then open **http://localhost:8081/tasty_trails/**

Useful commands:
```bash
docker compose down        # stop
docker compose down -v     # stop and delete the database (fresh start)
```

The database tables are created automatically from `config/schema.sql` the first time you start.

## Run with XAMPP
1. Copy this folder to `C:\xampp\htdocs\tasty_trails` (the folder must be named `tasty_trails`).
2. Start **Apache** and **MySQL** in XAMPP.
3. Open `http://localhost/phpmyadmin` and import `config/schema.sql`.
4. If your MySQL does not use port 3306, copy `config/database.local.php.example` to `config/database.local.php` and edit it.
5. Open `http://localhost/tasty_trails/`

If clean URLs give a 404, enable `mod_rewrite` and set `AllowOverride All` for `htdocs` in Apache.

## Default admin account (for local demo only)
```
Email:    admin@tastytrails.com
Password: Admin@1234
```
Change this password before putting the site on a public server.

## Configuration
Database settings are read from environment variables, then from `config/database.local.php`, then fall back to XAMPP defaults.

| Variable | Default |
|---|---|
| `DB_HOST` | `127.0.0.1` |
| `DB_PORT` | `3306` |
| `DB_NAME` | `tasty_trails` |
| `DB_USER` | `root` |
| `DB_PASS` | *(empty)* |

## Deploying to a PHP hosting provider
1. Create a MySQL database in the hosting control panel and note its host, name, user and password.
2. Import `config/schema.sql` with phpMyAdmin. Remove the `CREATE DATABASE` and `USE tasty_trails` lines first if the host gives you a fixed database name.
3. Upload the project into a folder named `tasty_trails` inside the public web folder (usually `htdocs`).
4. Copy `config/database.local.php.example` to `config/database.local.php` and fill in your host's database details.
5. Change the default admin password.

## Project structure
```
tasty_trails/
├── index.php            # Front controller and router
├── .htaccess            # Clean URL rewriting
├── Dockerfile
├── docker-compose.yml
├── config/              # App settings, database connection, schema.sql
├── controllers/
├── models/
├── views/
├── css/
├── js/
└── uploads/
```

## Author
Nabila Hoque · [GitHub](https://github.com/hoquenabila)
