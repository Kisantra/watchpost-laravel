# Watchpost error fixes: 19 November 2026

Source: the hosted Watchpost read API (`GET https://watchpost.kisantra.com/api/errors`, then `?status=all`), checked at 2026-11-19 02:00 UTC. 18 errors in total: 17 resolved, 0 ignored, **1 open**. This report covers that one.

| Watchpost | Site | Exception | Local repo | Orca worktree / branch | Still exists? | Fixed in code | PR |
|---|---|---|---|---|---|---|---|
| [#18](https://watchpost.kisantra.com/errors/18) (ticket [#19](https://watchpost.kisantra.com/tickets/19)) | Finance Management (`finance.kisantra.com`) | `QueryException` 2002, MySQL `Connection refused` while saving the session | `~/Projects/finance-management` (Kisantra/finance-management) | `fix-watchpost-error-18` / `alexanderjanuar/fix-watchpost-error-18` | **Not in production now.** MySQL is up and nothing has recurred. **The 500 is still in `main`** for the next MySQL restart (reproduced) | Yes. 503 + `Retry-After`, the preview retries by itself, 5 tests | [#39](https://github.com/Kisantra/finance-management/pull/39) |

### Branch and freshness

Before creating the worktree I ran `git fetch` and compared `origin/main` with `git ls-remote origin refs/heads/main`. Both were `cbb6e0f` (Merge PR #38, invoice adjustment section layout). Production runs release `d542083`, 16 commits behind; none of those commits touch session handling or the database connection.

The worktree was created through Orca (`orca worktree create --base-branch origin/main`) at `~/orca/workspaces/finance-management/fix-watchpost-error-18`. The primary checkout `~/Projects/finance-management` (on `multi-tenancy`) was not touched.

---

## #18: MySQL restarted under an invoice preview

| | |
|---|---|
| Site / release | Finance Management, `d542083` |
| Request | `POST /c/utama/invoices/preview` (`invoices.preview`), the live PDF preview in the invoice editor |
| Seen | 2 events in the same second, 1 user. Watchpost says `2026-11-17 16:46:33+00:00`; the real time is **08:46:33 UTC** (see "Watchpost shows the wrong time") |
| Message | `SQLSTATE[HY000] [2002] Connection refused (Connection: mysql, Host: 127.0.0.1, Port: 3306, Database: kisantra-finance_central, SQL: update sessions …)` |
| Trace | `StartSession::saveSession` → `DatabaseSessionHandler::write` → `Connection::tryAgainIfCausedByLostConnection`. Watchpost files it under `RedirectToFirstRunSetup.php:24` only because that is the first app frame on the stack |

### Cause

MySQL (Percona) on the production server was **restarted by systemd** at that moment. Read-only check over `ssh kisantra-vps`:

| `systemctl show mysql` | |
|---|---|
| `ExecMainStartTimestamp` | 2026-11-17 **08:45:52** UTC |
| `ActiveEnterTimestamp` | 2026-11-17 **08:46:34** UTC (42 s of InnoDB recovery) |
| `Restart` / `NRestarts` | `on-failure` / **3** since boot (2026-11-05 05:37 UTC) |

The two preview requests failed at 08:46:33, one second before MySQL accepted connections again. Each had already read the session and rendered the PDF. Saving the session at the end then found the connection gone; Laravel reconnected once and was refused.

So this is **not a bug in the application code**, and nothing in the app can prevent it. What the app gets wrong is how it behaves during the ~40 seconds:

- The preview panel shows "gagal dimuat · Pembaruan terakhir gagal: Server membalas 500." and stays that way until the user types again.
- Any page opened meanwhile shows **500 "Terjadi kesalahan di sistem"** with a **"Masuk"** (sign in) button, because the session cannot be read and the user looks logged out.

Why MySQL failed could not be checked: the `kisantra` SSH user cannot read `journalctl -u mysql`, `/var/log/mysql/` or the kernel log. The likeliest cause is the OOM killer: `mysqld` is the largest process on the 8 GB server (1.1 GB RSS, `oom_score` 739, the highest), swap is in use (899 MB), and `NRestarts=3` means systemd has restarted it after a failure three times in 13 days.

The same thing has happened before. Watchpost **#10** (project-management, `PDOException` `Connection refused`, shown as `2026-11-05 13:38:07+00:00`) is really 05:38:07 UTC: 30 seconds after the server booted, before MySQL was up.

### Does it still exist?

- **In production: no.** MySQL has been active since 08:46:34 UTC on 2026-11-17, `https://finance.kisantra.com/login` returns 200 (it reads and writes the database session), and Watchpost shows 0 events in the last 24 hours.
- **In the code: yes.** On the newest `main` (`cbb6e0f`) I reproduced the exact error locally with a small TCP proxy in front of MySQL. The proxy forwards normally, and on seeing `update sessions` it drops every connection and refuses new ones, the same as MySQL dying mid-request. `laravel.log` got the same exception, the same SQL and the same frames as Watchpost. The next MySQL restart will produce it again.

### Fix

Branch `alexanderjanuar/fix-watchpost-error-18`, commit `f71d919`, [PR #39](https://github.com/Kisantra/finance-management/pull/39).

1. **`app/Services/ErrorReportService.php`**: when the exception, or anything in its `previous` chain, is a `QueryException`/`PDOException` that Laravel's own `LostConnectionDetector` recognises ("Connection refused", "server has gone away", …), the response is **503 with `Retry-After: 10`** instead of 500.
   - Pages get the existing database-free fallback page `errors.503` ("Sistem sedang tidak tersedia"). The Inertia error page is skipped because its props need the database that is down.
   - JSON gets `{"message": "Sistem sedang dalam pemeliharaan atau sibuk. Coba lagi beberapa menit lagi."}`. That key already has en/zh translations.
   - The exception is still reported to the log and Watchpost, so outages stay visible.
   - Other query errors (missing column, etc.) are still 500, and debug mode is unchanged.
2. **`resources/js/pages/invoices/create.tsx`** (`useLivePreview`): a 503 from the preview is retried automatically after `Retry-After` (clamped to 2–30 s, at most 12 times in a row). Meanwhile it shows *"Server sedang tidak tersedia. Pratinjau dicoba lagi otomatis."* (en/zh added).
3. Module docs updated, as the repo requires: `docs/module/README.md` (error pages) and `docs/module/invoices.md` (live preview). PR notes with screenshots: `docs/pr/2026-11-19-watchpost-18-database-restart/`.

### Tests

`tests/Feature/DatabaseTidakTerjangkauTest.php` (new, 5 tests):

| Test | Without the fix | With the fix |
|---|---|---|
| preview during a database restart → 503 + `Retry-After` from the fallback page (exact Watchpost #18 exception) | fails, 500 | passes |
| `server has gone away` (raw `PDOException`) → 503 | fails, 500 | passes |
| JSON request → 503 message | fails, 500 | passes |
| the exception is still reported | fails | passes |
| any other query error stays 500 with the normal error page | passes | passes |

Related suites (`ErrorPageTest`, `HalamanErrorCadanganTest`, `MultiBahasaTest`, `TeksServerMultiBahasaTest`): 58 passed. `npm run i18n:check`: 0 errors. `tsc --noEmit`: clean. Pint: clean. Full suite run the way CI runs it (`./vendor/bin/phpunit`, env from `.env.example`): **1130 passed**, 1 skipped. A first run with `php artisan test` against my local `.env` failed in `Tests\Tenancy\*` and one Watchpost test. That came from local overrides such as `WATCHPOST_ENABLED=false`, not from the change; the CI-style run is the one that counts.

### Screenshots

Local, newest `main`, scratch MySQL databases (`wp18_central`, `wp18_tenant_*`), MySQL "restarted" by the proxy described above. Full-size PNGs are in [`screenshots/`](screenshots/).

Request log from the "after" run:

```text
02:45:41 POST preview          200
02:45:45 POST preview          503  Retry-After: 10   ← MySQL "restarts"
02:45:55 POST preview          200                    ← retried by itself, no click
02:45:58 GET  /c/kisantra/invoices 503  Retry-After: 10
```

**Preview while MySQL restarts.** Before: "Server membalas 500.", and it stays stale. After: it says the server is unavailable and that it will retry.

| Before | After |
|---|---|
| ![before](screenshots/error-18-before-2-preview-during-outage-panel.png) | ![after](screenshots/error-18-after-2-preview-during-outage-panel.png) |

**Preview once MySQL is back.** After the fix the preview recovers by itself ("terbaru"). Before the fix it stays failed until the user edits a field or clicks Coba lagi.

![after recovered](screenshots/error-18-after-3-preview-recovered-panel.png)

**A page opened while MySQL is down.** Before: 500 "Terjadi kesalahan di sistem" with a misleading "Masuk" button. After: 503 "Sistem sedang tidak tersedia".

| Before | After |
|---|---|
| ![before](screenshots/error-18-before-4-page-during-outage.png) | ![after](screenshots/error-18-after-4-page-during-outage.png) |

### On the server (needs root, not done)

The code change only makes the restart window survivable. To find out why MySQL keeps failing:

```bash
journalctl -u mysql --since "2026-11-17 08:40" --until "2026-11-17 08:47"
dmesg -T | grep -i -E "out of memory|killed process"
tail -n 200 /var/log/mysql/error.log
```

If it is the OOM killer: lower `innodb_buffer_pool_size` or the PHP-FPM `pm.max_children` of the ~20 sites on the server, or give `mysql.service` an `OOMScoreAdjust=-500` override so the kernel kills a PHP worker before the database.

---

## Watchpost shows the wrong time (found while investigating, not fixed)

Every error from a site whose app timezone is `Asia/Makassar` (finance-management, project-management) is shown **8 hours late** in Watchpost.

- The client package (`watchpost-laravel`, `src/PayloadFactory.php:57`) sends `now()->toIso8601String()`, e.g. `2026-11-17T16:46:33+08:00`. That is correct.
- The Watchpost server (`~/Projects/kisantra-watchpost`, `app/Monitoring/ErrorIngestor.php:32`) parses it with `CarbonImmutable::parse(...)`, which keeps the `+08:00` offset. Eloquent then writes the wall-clock time into a UTC column without converting it. Checked with the app booted: input `…16:46:33+08:00` (= 08:46:33 UTC) is stored as `2026-11-17 16:46:33`.
- Consequence: `first_seen_at`/`last_seen_at`/`occurred_at` are 8 h ahead, and anything that counts "last hour" / "last 24 h" for these sites (alerts, `CheckSignals`, the overview) runs on shifted times.

The fix is one call, `->utc()` after the parse in `ErrorIngestor` (plus correcting the rows already stored). It is in a different repo, so it is not part of this PR.

## What was not done

- **No change on any server**, and no Watchpost error or ticket was marked resolved (the API has no write endpoint).
- The MySQL failure cause was not confirmed; it needs root (commands above).
- The Watchpost timestamp bug was not fixed.

## How the screenshots were made

- Headless Chrome via `puppeteer-core`, against the worktree served with `php artisan serve` on port 8018, `APP_DEBUG=false`, Watchpost reporting disabled.
- Scratch MySQL databases `wp18_central`, `wp18_tenant_kisantra`, `wp18_tenant_semesta`, seeded with the repo's `DatabaseSeeder` and dropped afterwards. The local `finance-management` database was not touched.
- For the "before" images the fix was stashed and the assets rebuilt for one run, then restored.
