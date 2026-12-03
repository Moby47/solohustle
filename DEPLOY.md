# Deploying Solo Hustle to Heroku

Setup chosen (Henry, 2026-12-03): **Basic web dyno + JawsDB free + Heroku Scheduler (free) + Cloudflare R2 (free) for uploads.**
No worker dyno: emails are sent instantly, and background tasks run from Heroku Scheduler.

## The live app (status 2026-12-03)

| | |
|---|---|
| App | `solohustle`, region EU, Basic web dyno |
| Address | https://solohustle-bf75d9ba46f8.herokuapp.com (custom domain still to come) |
| Add-ons | JawsDB `kitefin` (free), Heroku Scheduler (free) |
| Uploads | Cloudflare R2 bucket `solohustle-media`, public at `https://pub-56c18c7450df4a709bf4218c377a5366.r2.dev` |
| Seeded | Essentials (owner `solohustlehub@gmail.com`, pages, categories, job categories, regions) |
| Test account | `writer@solohustle.test` (verified test writer). **Delete before launch.** |
| Logins | Kept only in the git-ignored `docs/live-credentials.json` and the client's live-test PDF |

**Still to do**
- [ ] Add the three Heroku Scheduler jobs (table below). Until then, nightly job closing and scheduled-article announcements don't run.
- [ ] Rotate the R2 API token (the first one was shared in chat), then update `MEDIA_S3_KEY` / `MEDIA_S3_SECRET`.
- [ ] Brevo email in Site settings (writer sign-up, password reset and all notification emails depend on it).
- [ ] Custom domain, then update `APP_URL`.
- [ ] Launch day: Search Console + Bing, submit the sitemap, IndexNow on, "discourage search engines" off, delete the test writer.

## What runs where

| Job | How |
|---|---|
| Website and dashboard | `web` dyno (Basic), Apache, `public/` |
| Database | JawsDB MySQL, free plan (5 MB), read through `JAWSDB_URL` |
| Uploads (logo, covers, photos, logos) | Cloudflare R2 bucket (`MEDIA_DISK=media_s3`). Heroku's own disk is wiped daily. |
| Page cache, settings cache | The dyno's disk (`CACHE_STORE=file`). Rebuilt automatically after each daily restart. |
| Logins | Encrypted cookies (`SESSION_DRIVER=cookie`), so they survive restarts and don't fill the small database |
| Emails | Sent instantly (`QUEUE_CONNECTION=sync`). Failures are logged and never shown to visitors. |
| Brevo sync and IndexNow pings | Database queue, processed every 10 minutes by Heroku Scheduler |
| Nightly tasks | Heroku Scheduler (times are UTC; Nigeria is UTC+1) |
| Migrations and caches | The `release` step in `Procfile`, on every deploy |

## Before you start (one time)

1. **Heroku login.** In a terminal: `heroku login` (opens the browser). Your account needs a payment method for the Basic dyno.
2. **Cloudflare R2.** In the Cloudflare dashboard:
   1. **R2 → Create bucket**, name it e.g. `solohustle-media`.
   2. Bucket **Settings → Public access → R2.dev subdomain → Allow**. Copy the public URL (`https://pub-….r2.dev`).
   3. **R2 → Manage API tokens → Create API token**, permission **Object Read & Write**, limited to that bucket. Copy the **Access Key ID**, **Secret Access Key** and the **S3 endpoint** (`https://<account-id>.r2.cloudflarestorage.com`).
3. **Owner login.** Decide the owner's real email address and a strong password for the first admin account.

## First launch

Replace the `<…>` values. `solohustle` is the app name; pick another if it's taken.

```powershell
heroku create solohustle --region eu
heroku buildpacks:add heroku/nodejs
heroku buildpacks:add heroku/php
heroku addons:create jawsdb:kitefin
heroku addons:create scheduler:standard

heroku config:set `
  APP_NAME="Solo Hustle" APP_ENV=production APP_DEBUG=false `
  APP_KEY="<output of: php artisan key:generate --show>" `
  APP_URL="https://solohustle-<id>.herokuapp.com" APP_TIMEZONE=Africa/Lagos `
  DB_CONNECTION=mysql LOG_CHANNEL=errorlog LOG_LEVEL=info `
  CACHE_STORE=file SESSION_DRIVER=cookie SESSION_SECURE_COOKIE=true QUEUE_CONNECTION=sync `
  MAIL_MAILER=log MAIL_FROM_ADDRESS="hello@<your-domain>" `
  MEDIA_DISK=media_s3 MEDIA_S3_REGION=auto `
  MEDIA_S3_KEY="<access key id>" MEDIA_S3_SECRET="<secret>" MEDIA_S3_BUCKET="solohustle-media" `
  MEDIA_S3_ENDPOINT="https://<account-id>.r2.cloudflarestorage.com" MEDIA_S3_URL="https://pub-<id>.r2.dev" `
  ADMIN_EMAIL="<owner email>" ADMIN_PASSWORD="<strong password>"

git push heroku main
heroku run php artisan db:seed --class=EssentialsSeeder --force
heroku config:unset ADMIN_PASSWORD
```

`APP_URL` must be the exact address `heroku create` printed. The release step runs the migrations on every push. The seeder creates the owner account, the essential pages, the blog and job categories, and the regions. It's safe to run again and never overwrites edits.

### Heroku Scheduler

`heroku addons:open scheduler`, then add these jobs:

| Frequency | Command | What it does |
|---|---|---|
| Every 10 minutes | `php artisan queue:work database --stop-when-empty --max-time=300 && php artisan posts:announce-scheduled` | Sends Brevo/IndexNow updates; publishes scheduled articles to caches and search engines |
| Daily at 23:15 UTC | `php artisan jobs:close-expired` | Closes jobs whose closing date has passed (00:15 Nigerian time) |
| Daily at 02:00 UTC | `php artisan queue:prune-failed --hours=168 && php artisan sitemap:generate` | Housekeeping |

The sitemap is also built on request at `/sitemap.xml`, so it never goes missing.

### Check it

- Open the app address: homepage, `/jobs`, `/admin` (log in as the owner).
- Upload a logo in **Site settings**: it should still be there after `heroku restart`.
- `heroku logs --tail` shows errors live.

## Later steps (H2)

- **Email**: create a Brevo account, then fill in **Site settings → Integrations → Email sending** and click **Send test email**. No redeploy needed.
- **Custom domain**: `heroku domains:add www.<domain>`, point the DNS CNAME at the target Heroku shows, then set `APP_URL` to the new address. Heroku's free certificates (ACM) handle HTTPS.
- **Google / Bing**: verification codes go in **Site settings**; submit `/sitemap.xml` in both.
- **Launch switches** in **Site settings**: turn off "Ask search engines not to list the site", and turn on IndexNow.

## Updating the live site

1. Work on `staging`, test, merge into `main`.
2. `git push heroku main`. The release step migrates and rebuilds caches. A failed release leaves the old version running.

## Good to know

- **JawsDB free is 5 MB.** Cache and logins are kept out of the database to stay well under it. Check usage in the JawsDB dashboard now and then; the next plan up is cheap if needed.
- **Daily restart.** Heroku restarts dynos about once a day. Everything important lives in the database or R2, so nothing is lost; the page cache simply rebuilds.
- **Local demo accounts** (`admin@solohustle.test` / `password`) are never created on Heroku: the demo seeder only runs locally.
