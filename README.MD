<div align="center">

# 💼 Portofolio 2026

### A personal portfolio website with a built-in admin panel

Profile · Skills · Projects · Contact form

<br>

[Features](#-features) · [Tech Stack](#-tech-stack) · [Data Model](#-data-model) · [Getting Started](#-getting-started) · [Commands](#-useful-commands)

</div>

---

## 📖 About

**Portofolio 2026** is the personal portfolio website of **Michael Cornelius Bong**, an IT student at Universitas Esa Unggul who builds web applications with Laravel. Visitors can read about him, see his skills, browse his projects in detail (problem analysis, requirements, tech stack and diagrams), and send him a message. Everything shown on the site is managed from an admin panel, so no code changes are needed to update the content.

> 📄 The final project report (in Indonesian) is in [`docs/`](docs/).

---

## ✨ Features

### 🌐 Public website

| | Page | Route | What it shows |
|:-:|---|---|---|
| 🏠 | Home | `/` | Profile card (avatar, name, title, biography) and skills grouped by category |
| 🗂️ | Projects | `/projects` | All published projects with thumbnail, short description and progress status |
| 🔎 | Project detail | `/project/{slug}` | Problem analysis, system requirements, tech stack, GitHub link, and Use Case, Flowchart and ERD diagrams |
| ✉️ | Contact | `/contact` | Validated contact form; messages are saved to the database |


### 🛠️ Admin panel

Available at `/admin`, built with **Filament**:

| Resource | Purpose |
|---|---|
| **Profile** | Edit name, title, biography, avatar, email and GitHub link |
| **Skills** | Add skills with an icon and a category (Backend, Frontend, Database) |
| **Projects** | Manage projects, diagrams, thumbnails, status, and publish or unpublish |
| **Contacts** | Read messages sent from the contact form and track read status |
| **Users** | Manage accounts, roles and permissions (Filament Shield) |

Also included: activity logging, themes, light/dark switch and profile editing.

---

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| **Backend** | PHP 8.2+ (Docker uses 8.3), Laravel 12 |
| **Admin panel** | Filament 3.3, Shield, Logger, Themes, Edit Profile, Overlook |
| **Frontend** | Blade, Tailwind CSS 3, Vite 6 |
| **Database** | MariaDB 10.11 |
| **Infrastructure** | Docker Compose: PHP-FPM + Nginx (HTTPS) + MariaDB |

---

## 🗄️ Data Model

| Table | Main columns |
|---|---|
| `profiles` | name, title, biography, avatar, email, github |
| `skills` | name, icon, category |
| `projects` | title, slug (unique), short_description, problem_analysis, system_requirements, tech_stack, diagram_usecase, diagram_flowchart, diagram_erd, thumbnail, github_url, is_final_project, progress_status, is_published |
| `contacts` | name, email, subject, message, is_read |

Plus the standard Laravel tables for users, roles and permissions, activity log, jobs, and cache.

---

## 🗺️ Project Structure

```text
Portofolio-2026/
├── docker-compose.yml             PHP, Nginx and MariaDB services
├── 🐘 php/                        PHP-FPM Dockerfile, php.ini, entrypoint
├── 🌐 nginx/                      Nginx Dockerfile, site config, SSL cert
├── 🗄️ db/conf.d/my.cnf            MariaDB config
├── 📄 project-report/             Final project report (PDF)
└── 📦 src/                        Laravel application
    ├── app/
    │   ├── Filament/Admin/        Admin resources (Profile, Skill, Project, Contact, User)
    │   ├── Http/Controllers/      FrontController handles all public pages
    │   └── Models/                Profile · Skill · Project · Contact · User
    ├── database/                  Migrations and seeders
    ├── resources/views/           home · projects · project-detail · contact
    ├── storage/app/public/        Seed images (profile, projects, diagrams)
    └── routes/web.php
```

---

## 🚀 Getting Started

### 🐳 Option A: Docker (recommended)

`docker-compose.yml` is included. Create a `.env` file in the **repository root** with the names it expects:

```env
COMPOSE_PROJECT_NAME=portofolio
PROJECT_NAME=portofolio
```

Then start everything:

```bash
docker compose up -d --build
```

| Service | Address |
|---|---|
| Website (HTTPS) | https://localhost:9011 |
| Website (HTTP) | http://localhost:9010 |
| MariaDB (host access) | `localhost:13307` (user `root`) |

On first start, the PHP container waits for the database, installs Composer dependencies, runs migrations and `project:init`, and links storage. The first boot can take several minutes.

> [!NOTE]
> `nginx/default.conf` is set to the server name `portofolio.genesysmeta.web.id`. For local use, change `server_name` to `localhost` (or `portofolio.test`, which matches the bundled SSL certificate) and restart the `nginx` container. Make sure `src/.env` has `DB_HOST=db` and `APP_URL` matching the address you use.

### 💻 Option B: Local

**Requirements:** PHP 8.2+, Composer, Node.js (or Bun), MariaDB/MySQL

```bash
cd src
cp .env.example .env          # edit DB_HOST, DB_DATABASE, DB_USERNAME, DB_PASSWORD, APP_URL

composer install
php artisan key:generate

npm install                   # or: bun install
npm run build                 # or: npm run dev while developing

php artisan project:init      # migrate:fresh + permissions + seed
php artisan storage:link
php artisan serve
```

Open **http://127.0.0.1:8000** · Admin panel at **/admin**

---

## 🔑 Seeded Data & Accounts

The seeders create the portfolio profile, 9 skills (Laravel, Python, C/C++, PHP, Java, HTML, CSS, MySQL, PostgreSQL), 3 sample projects, and 1 sample contact message.

| Role | Email | Password |
|---|---|---|
| 👑 Super Admin | `Admin@Gmail.Com` | `Admin001` |
| 🙂 User | `User@Admin.Com` | `User001` |

> [!WARNING]
> Change or remove these accounts before any public deployment.

---

## ⌨️ Useful Commands

| Command | What it does |
|---|---|
| `php artisan project:init` | Reset DB, regenerate permissions, reseed ⚠️ **destroys data** |
| `php artisan project:cache` | Clear and rebuild caches |
| `php artisan storage:link` | Make uploaded images publicly accessible |
| `./vendor/bin/pint` | Fix code style |

---

## 🔒 Security Notes

- `project:init` runs `migrate:fresh` and **wipes the database**.
- `.env` is gitignored; never commit it. The Docker entrypoint creates one with a hard-coded `APP_KEY` if none exists, so run `php artisan key:generate` and use your own key outside local development.
- The MariaDB root password in `docker-compose.yml` and the `.env` template is a development default; change it for any real deployment.
- `nginx/ssl/` holds a self-signed certificate, for **local development only**.

---

<div align="center">

**Made by Michael Cornelius Bong** · Universitas Esa Unggul

</div>
