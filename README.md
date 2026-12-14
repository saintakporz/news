# The Fold — PHP + MySQL news site

This is The Fold as a standalone news project. The responsive public design stays intact, with PHP pages and MySQL-backed newsroom features.

## Run with XAMPP (Windows)

1. Copy this folder into `C:\xampp\htdocs\the-fold-news`.
2. Start Apache and MySQL in XAMPP.
3. Import `schema.sql` using phpMyAdmin (`http://localhost/phpmyadmin`).
4. Edit `config.php` with your MySQL credentials. Add your optional NewsAPI key there.
5. Open `http://localhost/the-fold-news/setup.php` and create your admin account with a password of at least 12 characters.
6. Delete `setup.php` after creating the account.
7. Open `http://localhost/the-fold-news/` for the publication and `/the-fold-news/admin/login.php` for the newsroom.

Requires PHP 8.1+, MySQL 8.0+, and PDO MySQL. The schema creates the `the_fold` database. If your hosting provider requires database creation in its panel, create `the_fold` there and remove the first two lines from `schema.sql` before importing.

## NewsAPI feed

Set `NEWS_API_KEY` in `config.php`, then open **News API feed** in the newsroom to search and save results as drafts. Imported stories carry author, publisher, source website, original URL, image and date. The feed never publishes automatically.

NewsAPI’s free Developer plan is for local development/testing, has a 24-hour delay, and allows 100 requests per day. Review the [official plan details](https://newsapi.org/pricing) before using it on a public or commercial site.

## Included

- Responsive news home and story reader with categories, search, light/dark mode, save/share actions and newsletter signup
- MySQL articles with author, source, URLs, tags, category, reading time, status and editable view counts (for example, **23.5k**)
- Session protected admin login with secure password hashing
- Create, edit, publish and delete articles; reader visits increment saved view counts
- NewsAPI search with server-side API key handling
- SQL tables for admins, articles, categories, media, pages, comments, newsletters, subscribers and contact messages

## Files

- `index.php`, `article.php`: public pages loaded from MySQL
- `api.php`: PHP JSON endpoints
- `schema.sql`: database definition
- `setup.php`: first admin setup; delete it after use
- `config.php`: MySQL/API credentials; keep private
- `admin/login.php`, `admin/index.php`: admin screens
- `admin/admin.js`: newsroom controls

The original HTML pages remain as visual references. Open the `.php` routes through Apache; opening them as local files will not run PHP.

