# Watchpost error fixes: 17 November 2026

Source: the hosted Watchpost read API (`GET https://watchpost.kisantra.com/api/errors?status=all`), checked at 2026-11-17 02:26 UTC. 17 errors in total: 13 resolved, 0 ignored, **4 open**. This report covers all 4 open errors.

None of the 4 has a browser screenshot in Watchpost: `browser` is `null` on each error. Two of them came from CLI processes (deploy script, queue worker), which have no page. The two that came from a page were reproduced locally on the newest `main`, before and after the fix. Those screenshots are in [`screenshots/`](screenshots/).

## Summary

| Watchpost | Site | Exception | Local repo | Orca worktree / branch | Still exists? | Fixed in code |
|---|---|---|---|---|---|---|
| [#16](https://watchpost.kisantra.com/errors/16) (ticket #17) | Project Management | `QueryException` 1451, deleting a client with projects | `~/Projects/coal-management` (Kisantra/project-management) | `fix-watchpost-error-16` / `alexanderjanuar/fix-watchpost-error-16` | **Yes.** Reproduced on newest `main` | Yes, 2 tests |
| [#15](https://watchpost.kisantra.com/errors/15) (ticket #16) | Project Management | `ErrorException`, `queue:restart` cannot write cache file | same | `fix-watchpost-error-15` / `alexanderjanuar/fix-watchpost-error-15` | **Not verifiable from here.** It is a server file-ownership problem | Prevention in `deploy.sh`. Server still needs a one-time `chown` |
| [#14](https://watchpost.kisantra.com/errors/14) (ticket #15) | Client Management | `UnableToCreateDirectory` for a lead attachment | `~/Projects/client-management` (Kisantra/client-management) | `fix-watchpost-error-14` / `alexanderjanuar/fix-watchpost-error-14` | **The 500 is still in the code** (reproduced). Server folder state not verifiable | Yes, 1 test. Server still needs a one-time `chown` |
| [#4](https://watchpost.kisantra.com/errors/4) (ticket #4) | Client Management | `BroadcastException`, Reverb over plain HTTP on port 443 | same | `fix-watchpost-error-4` / `alexanderjanuar/fix-watchpost-error-4` | **Yes.** Confirmed against production | Yes, 2 tests |

### Branches and freshness

Before creating anything I ran `git fetch` and compared `origin/main` with the canonical `Kisantra/*` repositories using `git ls-remote`. Both were up to date:

| Repo | Upstream `main` | Worktrees based on |
|---|---|---|
| Kisantra/project-management | `8c62d71` (Merge PR #7) | `8c62d71` |
| Kisantra/client-management | `870eeec` (Fix OpenStreetMap tiles…) | `870eeec` |

Worktrees live under `~/orca/workspaces/<repo>/fix-watchpost-error-<n>`. The primary checkouts in `~/Projects` (both on `alexanderjanuar/sso-platform`) were not touched. The worktree `fix-watchpost-error-16` already existed from an earlier session, with an uncommitted fix on the current `main`. I reused it and verified it rather than making a duplicate.

**All changes are uncommitted** so you can review them before committing or opening a PR.

---

## #16: Deleting a client that still has projects

| | |
|---|---|
| Site / release | Project Management (`dev.kisantra.com`), `b87c39c` |
| Request | `POST /livewire/update`, Filament `DeleteAction` on a page header |
| Seen | once, 2026-11-10 15:46 UTC, 1 user |
| Message | `SQLSTATE[23000]: … 1451 Cannot delete or update a parent row: a foreign key constraint fails (… projects_client_id_foreign …) (SQL: delete from clients where id = 274)` |

**Cause.** `projects.client_id` is the only foreign key to `clients` with no delete rule (`NO ACTION`). All 17 others cascade or set null; I checked `information_schema.REFERENTIAL_CONSTRAINTS`. The Delete button on the client edit page just calls `$record->delete()`, so any client with a project fails with a database error.

I also checked the other places that could delete a client:
- `ClientResource::table()` has a `DeleteBulkAction`, but that table is never rendered: the index page `ListClients` is a custom page using the `ClientListClickup` Livewire component.
- The other `delete()` calls are pivot rows (`UserClient`), not clients.

So the edit page's header action is the only path users can reach.

**Fix**: `app/Filament/Resources/ClientResource/Pages/EditClient.php`. Before deleting, count the client's projects. If there are any, cancel the action and show a danger notification: *"Klien tidak bisa dihapus: {nama} masih punya {n} proyek. Pindahkan atau hapus proyeknya dulu, atau nonaktifkan klien ini."* A client with no projects still deletes as before.

**Tests**: `tests/Feature/Clients/ClientDeletionTest.php` (new)
- Without the fix: `edit page refuses to delete a client with projects` fails with the same `SQLSTATE 1451` at `Connection.php:829` that Watchpost recorded.
- With the fix: 2 passed.
- Full suite: 161 of 162 pass. The one failure, `ExampleTest` (`/` returns 302 to login), fails the same way on untouched `main`.

**Screenshots** (local, newest `main`, scratch copy of the schema):

Before: deleting from the edit page fails with the same 1451 error.

![#16 before](screenshots/error-16-before.png)

After: the delete is refused with an explanation, and the client stays.

![#16 after](screenshots/error-16-after.png)

---

## #15: `queue:restart` cannot write its cache file during deploy

| | |
|---|---|
| Site / release | Project Management, `b87c39c` (CLI, no request) |
| Seen | once, 2026-11-10 15:33 UTC |
| Message | `file_put_contents(/home/kisantra-dev/htdocs/coal-management/storage/framework/cache/data/ee/2f/ee2f842aa7bb1f53edf3a2ed2c09a1807ffa6c90): Failed to open stream: Permission denied` |

**Cause.** `ee2f842aa7bb1f53edf3a2ed2c09a1807ffa6c90` is `sha1("illuminate:queue:restart")`, the cache key written by `php artisan queue:restart`. That is the last step of `deploy.sh`. The file or its `ee/2f` folder belonged to a different OS user than the one running the deploy.

`docs/PANDUAN-DEPLOY.md` suggested `DEPLOY_USER = root`, while the site runs as `kisantra-dev` (CloudPanel). A deploy or artisan run as root leaves root-owned files in `storage/`. The next run as `kisantra-dev` then cannot write them.

Because the failure happens at the end, composer and the asset build have already run, but the queue workers keep the old code.

Related finding: **every GitHub Actions deploy run for this repo has failed**, from 2026-09-22 to the latest on 2026-11-16 (15 runs). The latest one stopped at "Siapkan kunci SSH" (the `ssh-keyscan` step), so the server is only updated when someone runs `deploy.sh` by hand.

**Fix (prevention in code)**
- `deploy.sh`: a new first step, "Memeriksa user dan izin tulis".
  - It refuses to run as root when the app folder belongs to another user, and prints the `sudo -iu <owner>` command to use instead.
  - It finds the first path under `storage/` or `bootstrap/cache/` that the current user cannot write, and stops with the exact `chown` command. This happens before `git fetch`, so nothing has changed yet.
- `docs/PANDUAN-DEPLOY.md`: `DEPLOY_USER` / `<SSH_USER>` now say `kisantra-dev` (the folder owner, not root). Added Troubleshooting #8 for this error.

**Verification** (local, a scratch folder recreating the `ee/2f` file as read-only):

```text
### 1. cache file not writable (the #15 state)
==> Memeriksa user dan izin tulis
Tidak bisa ditulis oleh alexjanuar: storage/framework/cache/data/ee/2f/ee2f842aa7bb1f53edf3a2ed2c09a1807ffa6c90
Perbaiki dulu (sekali, sebagai root), lalu deploy ulang:
  chown -R alexjanuar:alexjanuar …/storage …/bootstrap/cache
exit=1
### 2. everything writable -> passes the check, continues to git
==> Memeriksa user dan izin tulis
==> Menarik perubahan dari origin/main
### 3. running as root (id stubbed) on a folder owned by alexjanuar
Jangan deploy sebagai root: berkas yang dibuatnya tidak bisa ditulis alexjanuar, user yang menjalankan website.
exit=1
```

**Does it still exist?** I could not verify it. The SSH account configured on this machine (`kisantra@kisantra-vps`, the same CloudPanel server) has no access to `/home/kisantra-dev`. Watchpost shows no new occurrence since 2026-11-10. **Run once on the server, as root:**

```bash
chown -R kisantra-dev:kisantra-dev /home/kisantra-dev/htdocs/coal-management/storage /home/kisantra-dev/htdocs/coal-management/bootstrap/cache
```

After that, deploy only as `kisantra-dev`, and change the `DEPLOY_USER` GitHub secret if it is `root`.

---

## #14: Lead attachment folder cannot be created

| | |
|---|---|
| Site / release | Client Management (`marketing.kisantra.com`), `5b2f7ab` |
| Request | `POST /leads/12/stage` (`leads.stage.store`), moving a lead with a document |
| Seen | once, 2026-11-10 07:25 UTC, 1 user |
| Message | `Unable to create a directory at /home/kisantra-marketing/htdocs/marketing.kisantra.com/storage/app/private/leads/12.` |

**Cause.**
1. Commit `87d0449` was deployed at about 07:09 UTC that day. It moved lead files from the public disk to the private disk (`storage/app/private`) and added a migration, `2026_11_10_000001_move_lead_attachments_to_private_disk`, that copies existing files into `storage/app/private/leads/<id>/`.
2. Sixteen minutes later the web process could not create `leads/12`.
3. Laravel's private disk creates folders as `0700` by default. So if `php artisan migrate` ran as root or any user other than `kisantra-marketing`, `leads/` belongs to that user and the website cannot add folders inside it.
4. In the code, `Attachments::store()` lets the Flysystem exception escape. The user gets a 500 page, and the stage change is rolled back without explanation.

**Fix**: `app/Support/Attachments.php`
- When storing a file throws a Flysystem `FilesystemException`, or returns `false`, the exception is still reported (so Watchpost still sees it).
- Files already saved in the same request are deleted.
- A `ValidationException` is thrown on `files`: *"Lampiran tidak bisa disimpan di server. Tim teknis sudah diberi tahu, coba lagi nanti."*
- All four callers (stage move, new lead, edit lead, note) run inside `DB::transaction`, so the stage, note and attachment rows roll back cleanly.
- All three forms already show the first server error (inline in the stage and note dialogs, as a toast in the lead form).

**Tests**: `tests/Feature/LeadTest.php`, new test `keeps the lead where it was when the server cannot store its document`. It makes `leads/` read-only, as on the server.
- Without the fix: no form error, the request 500s.
- With the fix: passes. The lead stays in `lead`, no note or attachment is saved, and `UnableToCreateDirectory` is reported.
- Full suite: **339 passed**.

**Screenshots** (local, newest `main`, `storage/app/private/leads` set to read-only):

Before: moving a lead to Proposal with a PDF fails with the same exception, at `Attachments.php:40`.

![#14 before](screenshots/error-14-before.png)

After: the dialog stays open with the reason, and the lead is still in "Lead".

![#14 after](screenshots/error-14-after.png)

**Does it still exist?** The 500 is still in `main`; I reproduced it above. The server folder's ownership could not be checked: there is no access to `/home/kisantra-marketing` from this machine. Watchpost shows no new occurrence since 2026-11-10, but any new upload into a lead without a folder will hit it if `leads/` is still owned by another user. **Run once on the server, as root:**

```bash
chown -R kisantra-marketing:kisantra-marketing /home/kisantra-marketing/htdocs/marketing.kisantra.com/storage /home/kisantra-marketing/htdocs/marketing.kisantra.com/bootstrap/cache
```

Run future `php artisan migrate` and other artisan commands as `kisantra-marketing`.

---

## #4: Reverb broadcasts sent as plain HTTP to port 443

| | |
|---|---|
| Site / releases | Client Management, `c6cc4c0` → `462ea63` (queue worker) |
| Seen | 3 times: 2026-11-02, 2026-11-09, 2026-11-10 06:04 UTC |
| Message | `Pusher error: <html>…400 The plain HTTP request was sent to HTTPS port…cloudflare` |
| Trace | `queue:work` → `BroadcastEvent::handle` → `PusherBroadcaster::broadcast`. The broadcast is the realtime push of `ContentCommentAdded` / `ContentStatusChanged` notifications |

**Cause.** `config/broadcasting.php` takes the scheme from `REVERB_SCHEME` and the port from `REVERB_PORT` independently. In production they are `http` and `443`. That gives `http://marketing.kisantra.com:443/apps/…`, which Cloudflare rejects. Browsers are unaffected, because pusher-js switches to `wss` on an https page. The PHP side has no such fallback.

**Evidence that it still exists** (read-only checks against production today):
- The live bundle `https://marketing.kisantra.com/build/assets/app-qFWJ5box.js` has the Echo config `wsHost:"marketing.kisantra.com", wsPort:"443", forceTLS:!1`. `forceTLS` is false only when `VITE_REVERB_SCHEME`, which is `REVERB_SCHEME`, is `http`.
- `curl http://marketing.kisantra.com:443/apps/722663166/channels` returns exactly the HTML in the Watchpost message: `400 The plain HTTP request was sent to HTTPS port`.
- `curl https://marketing.kisantra.com/apps/722663166/channels` returns `401 Authentication signature invalid.`. So Reverb is reachable over https; only the scheme is wrong.
- No new Watchpost event since 2026-11-10 only because nothing has triggered a broadcast since (content comments or status changes).

**Fix**: `config/broadcasting.php`. Port 443 only speaks TLS, so with `REVERB_PORT=443` the Reverb connection now always uses `https` and `useTLS`, whatever `REVERB_SCHEME` says. Local Reverb (`localhost:8080`, `http`) is unchanged.

**Tests**: `tests/Feature/BroadcastingConfigTest.php` (new). It loads `config/broadcasting.php` with the production values, broadcasts once through the real `PusherBroadcaster` with a mocked Guzzle handler, and checks the URL it would call.
- Without the fix: `https` expected, `http` actual. This is the production failure.
- With the fix: 2 passed.
- Full suite: **340 passed**.

**To take effect in production:**
1. Deploy this branch.
2. Run `php artisan config:cache`, if config is cached.
3. Run `php artisan queue:restart`, so workers load the new config.

Independently, setting `REVERB_SCHEME=https` in the server `.env` fixes it too, and makes the built JS consistent after the next `npm run build`.

---

## What was not done

- **Nothing was committed, pushed or deployed**, and no Watchpost error or ticket was marked resolved.
- **No changes on any server.** The two `chown` commands above need someone with root on the CloudPanel server.
- The failing GitHub Actions deploy for project-management (SSH key / `ssh-keyscan` step) was found but not fixed. It needs the repository secrets and the server's SSH settings.

## How the screenshots were made

- Headless Chrome via `puppeteer-core`, against each worktree served locally with `php -S`.
- Project Management used a scratch MySQL database: a schema-only copy plus the `settings` rows, dropped afterwards.
- Client Management used a scratch SQLite file, deleted afterwards.
- The local `ProjectManagement` and `client-management` databases were not written to.
- For the "before" images, the fix was stashed for one run and restored. `git status` confirms each worktree has only the intended changes.
