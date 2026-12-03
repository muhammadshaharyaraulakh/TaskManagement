# Task Manager

A clean, responsive task management web application built with Laravel. Create, edit, delete, and reorder tasks using drag and drop to dynamically update priority levels.

## Tech Stack

* PHP 8.6
* Laravel 13
* MySQL 9.2
* Laravel Breeze (Blade) for authentication
* Tailwind CSS 4 and modern JavaScript (ES2026)
* SortableJS for drag and drop reordering
* Vite 7 for asset bundling

## Key Features

* **User Authentication:** Full registration and login system where every user manages their own private workspace.
* **Task Management:** Create, update, and delete tasks with automatic timestamp and priority tracking in MySQL.
* **Drag and Drop Prioritization:** Smooth drag and drop interface where position 1 sits at the top, position 2 follows, and priority numbers recalculate automatically.
* **Project Organization:** Group tasks into dedicated projects and filter views effortlessly.
* **Seamless AJAX Experience:** All actions happen asynchronously without full page reloads.
* **Responsive Neo Brutalist Design:** High contrast monochrome interface engineered for both desktop and mobile screens.

## Project Structure

```text
app/Models/Task.php                        Task Eloquent model
app/Models/Project.php                     Project Eloquent model
app/Http/Controllers/TaskController.php    Task CRUD and reordering logic
app/Http/Controllers/ProjectController.php Project creation and deletion
app/Http/Controllers/DashboardController.php Dashboard view rendering
app/Http/Requests/                         Form request validation rules
database/migrations/                       Database schema for projects and tasks
database/seeders/DatabaseSeeder.php        Sample user, projects, and tasks
resources/views/dashboard.blade.php        Main dashboard template
resources/views/welcome.blade.php          Landing page with authentication links
resources/js/tasks.js                      Dashboard interactivity and AJAX handlers
routes/web.php                             Web and JSON API routes

```

## How Priority Works

* Priority is stored as an integer inside the `tasks.priority` column.
* Newly created tasks are placed at the bottom of their project list, receiving a priority equal to the current highest priority plus 1.
* Dropping a task sends the updated list of task IDs from top to bottom to `POST /tasks/reorder`. The server updates all records within a single atomic database transaction, assigning priority 1 to the first item, 2 to the second, and so on.
* Priorities are scoped per project, meaning each project maintains its own independent sequence starting from 1.
* Deleting a task or reassigning it to another project automatically renumbers the remaining tasks to prevent gaps.
* When viewing all projects together, tasks can only be dragged and reordered within their own project group.

## API Endpoints

All endpoints require authentication and return JSON responses.

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/tasks?project_id=1` | List tasks for a specific project (omit query parameter to list all) |
| POST | `/tasks` | Create a new task |
| PUT | `/tasks/{task}` | Update an existing task |
| DELETE | `/tasks/{task}` | Delete a task |
| POST | `/tasks/reorder` | Persist the new task order |
| GET | `/projects` | List all user projects |
| POST | `/projects` | Create a new project |
| DELETE | `/projects/{project}` | Delete a project along with its tasks |

If request validation fails, the server returns a `422 Unprocessable Content` response and displays the first validation error message in the interface.

## System Requirements

* PHP 8.6 with extensions: `mbstring`, `xml`, `curl`, `zip`, `pdo_mysql`, `bcmath`, `intl`
* Composer 2.8 or newer
* Node.js 24 LTS or newer and npm 11
* MySQL 9.2

## Local Installation

### 1. Clone and Install Dependencies

```bash
git clone <your-repo-url> task-manager
cd task-manager
composer install
npm install

```

Ensure the required frontend packages are installed:

```bash
npm install sortablejs @fontsource/space-grotesk @fontsource/space-mono

```

Verify that `resources/js/tasks.js` is registered in the `input` array inside `vite.config.js`:

```js
input: ['resources/css/app.css', 'resources/js/app.js', 'resources/js/tasks.js'],

```

Compile the frontend assets:

```bash
npm run build

```

### 2. Create the Database

Open your MySQL client and create a new database:

```sql
CREATE DATABASE task_manager CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

```

### 3. Configure Environment Variables

```bash
cp .env.example .env
php artisan key:generate

```

Update `.env` with your local database credentials:

```env
APP_NAME="Task Manager"
APP_URL=http://localhost:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=task_manager
DB_USERNAME=root
DB_PASSWORD=

```

### 4. Run Migrations and Seeders

```bash
php artisan migrate --seed

```

This creates all necessary tables and populates sample records. You can sign in using the demo credentials:

* **Email:** `demo@example.com`
* **Password:** `password`

To start with a clean database instead, run `php artisan migrate` and register a new user account.

### 5. Launch the Development Server

```bash
php artisan serve

```

Visit `http://localhost:8000` in your browser. For live asset reloading during active frontend development, run `npm run dev` in a separate terminal window.

## Deployment Guide

Because Laravel requires a PHP runtime and MySQL database, static hosting providers will not work. Choose one of the following hosting environments:

### Option 1: Shared Hosting (cPanel)

Ideal for small deployments with minimal server management.

1. Run `npm run build` and `composer install --no-dev --optimize-autoloader` locally.
2. Upload the project files to your server via File Manager or SFTP, ensuring `vendor` and `public/build` are included.
3. Point your domain document root to the `public` directory. If your host restricts document root changes, place the application folder one level above `public_html`, move the contents of `public` into `public_html`, and update the paths in `index.php`.
4. Create a MySQL database and user inside cPanel.
5. Configure your production `.env` file with `APP_ENV=production`, `APP_DEBUG=false`, your live `APP_URL`, and database credentials.
6. Run `php artisan key:generate` and `php artisan migrate --force` via cPanel Terminal or SSH.
7. Select PHP 8.6 in your cPanel PHP version manager.

### Option 2: Managed Cloud Platforms (Laravel Cloud, Railway, Render)

Best for automated deployments directly from GitHub.

1. Push your repository to GitHub.
2. Create a new project on your chosen cloud platform and link your repository.
3. Provision a managed MySQL 9.2 database instance.
4. Set your production environment variables (`APP_KEY`, `APP_ENV=production`, `APP_DEBUG=false`, `APP_URL`, and `DB_*`). Generate a fresh key locally using `php artisan key:generate --show`.
5. Set the build command to:
```bash
composer install --no-dev --optimize-autoloader && npm install && npm run build

```


6. Run `php artisan migrate --force` as a post deploy command.

### Option 3: Virtual Private Server (DigitalOcean, Hetzner)

Provides full control over your server stack.

1. Provision a server with Nginx, PHP 8.6 (including all required extensions), MySQL 9.2, Composer, and Node.js 24.
2. Clone your repository and run `composer install --no-dev --optimize-autoloader`, `npm install`, and `npm run build`.
3. Copy `.env.example` to `.env`, configure production values, and run `php artisan key:generate`.
4. Execute `php artisan migrate --force`.
5. Configure Nginx to serve from the `public` folder and assign write permissions on `storage` and `bootstrap/cache` to the web server user (`www-data`).
6. Enable HTTPS using Let's Encrypt Certbot.

### Post Deployment Optimization

Run these commands after every deployment to maximize performance:

```bash
php artisan config:cache
php artisan route:cache
php artisan view:cache

```

## Running Tests

The project includes Laravel Breeze authentication and feature tests powered by Pest / PHPUnit.

```bash
php artisan test

```

Tests run against an in memory SQLite database so your local MySQL data remains untouched.
