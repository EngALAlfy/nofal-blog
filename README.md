# Nofal Blog

> [!NOTE]
> This is an older personal project, shared publicly as-is and free for anyone to use or learn from. It is no longer updated or maintained, and it does not reflect my current skills or the standard of my professional work, so please do not use it to evaluate me.

A small Laravel admin dashboard for managing blog posts, their comments and the users who write them.

## Tech stack
- PHP 7.3+/8.0, Laravel 8
- MySQL
- Laravel Mix, Blade templates

## Features
- Session-based login for dashboard users
- Posts with title, content and image upload (soft deletes)
- Comments nested under each post (soft deletes)
- User management with profile photos
- Model factories and seeders for users, posts and comments
- A built-in viewer that reads and lists entries from the Laravel log files

## Getting started
```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
npm install
npm run dev
php artisan serve
```
The dashboard is served under `/dashboard`.
