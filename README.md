# Solo Hustle

**Work. Write. Build.** A career and creator hub: hand-picked remote jobs, practical guides, and guest writers who publish reviewed articles as portfolio samples.

Built with Laravel 13, Filament 5 (owner dashboard at `/admin`, writer area at `/writer`), Livewire 4, Tailwind v4 and MySQL 8.

- **Live (test)**: https://solohustle-bf75d9ba46f8.herokuapp.com (Heroku app `solohustle`, EU)
- **Plan and rules**: [CLAUDE.md](CLAUDE.md)
- **Deploying**: [DEPLOY.md](DEPLOY.md)

## Run it locally

Needs PHP 8.3+, Composer, Node 22+, and MySQL 8 (locally: Laravel Herd + DBngin).

```bash
composer install
npm install && npm run build
cp .env.example .env && php artisan key:generate   # then set the database in .env
php artisan migrate --seed                          # essentials + demo content (local only)
php artisan schedule:work                           # optional: queue, emails to the log, nightly tasks
```

Local logins (demo content): `admin@solohustle.test` / `password` and `writer@solohustle.test` / `password`.

## Tests

```bash
php artisan test        # Pest, against the MySQL database solohustle_test
vendor/bin/pint         # code style
```

## Docs

| File | For | What |
|---|---|---|
| [docs/QA.md](docs/QA.md) → `QA.pdf` | Henry / client | Full test checklist, every feature |
| [docs/QA-client.md](docs/QA-client.md) → `QA-client.pdf` | Client | Short quick test guide |
| [docs/LIVE-TEST.md](docs/LIVE-TEST.md) → `Solo-Hustle-live-test.pdf` | Client | Live site status, what to test, what comes next. Includes logins, so the PDF is built only from the git-ignored `docs/live-credentials.json` and never committed. |
| [DEPLOY.md](DEPLOY.md) | Developer | Heroku setup, scheduler jobs, updating the live site |

Rebuild all PDFs with `php docs/build-qa-pdf.php` (needs Google Chrome).
