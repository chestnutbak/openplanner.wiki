# Operations and upgrades

These instructions describe the current `staging` branch; check the version
you deploy for differences.

## Notifications

Scheduling notifications require web-push setup and subscriptions. Existing
queued messages are delivered by `notify_worker.php`; run it from a scheduler,
for example every minute with command-line PHP. It uses a database lock to
prevent overlapping workers. Push delivery requires a supported browser and
configured server capabilities; enabling a subscription is a user action.

## Release updates

The updater described here is on `staging`; it is not available in a release
until those changes are promoted and an official package is published. Official
releases are published on GitHub through the manually dispatched **Create
release** workflow on `main`. Tags use the UTC date (`YYYY-MM-DD`), followed
by `.2`, `.3`, and so on for additional releases on the same day. The full
release ZIP is a GitHub Release asset. Installed servers do not need Git.

An existing unversioned installation must first be upgraded manually from an
official ZIP, preserving `config.local.php` and private storage, and must apply
pending migrations. Keep the package's `release-manifest.json` with its files.
Back up and verify the database and files first. The updater refuses modified
or missing managed files, conflicting migration checksums, and unversioned
installations; resolve these issues manually rather than deleting the manifest.

Once configured as described in [Installation and configuration](Installation-and-configuration),
checks run during site-admin activity, normally at most every six hours and
retrying failures after 15 minutes. A newer stable release appears in the
admin header and **Admin > System > Software updates**. Subscribed active site
admins also receive a best-effort web push. Push requires existing web-push
configuration and browser subscriptions. For checks without site activity,
configure a host scheduler to POST over HTTPS every 15 minutes to
`https://YOUR-HOST/release_updates.php?action=scheduled`, with the header
`X-OpenPlanner-Update-Token` set to the configured secret. Protect the
scheduler configuration and use a host that supports custom request headers.
The endpoint only checks; it never installs a release.

An admin explicitly chooses **Install update**. The server downloads the
latest stable GitHub asset, verifies its size, GitHub SHA-256 digest and
individual file hashes, then enters maintenance mode, backs up files and
database, replaces managed files and applies migrations. Users receive HTTP 503
during maintenance. Backups are retained in a randomly named `update-*`
directory inside the private update directory. Maintain your own retention
policy and test restores; backups contain sensitive data. The built-in
database backup supports InnoDB base tables only, not views, triggers,
stored routines or events. The files backup rejects symbolic links. If a
built-in backup fails, no update is applied; an admin can explicitly choose
to skip it after arranging a verified external backup. Skipping carries a
risk of permanent data loss.

### Recovering an interrupted update

MySQL DDL is not generally transactional. If an update fails after changes
begin, or is interrupted, maintenance remains active. Check private server
logs for the `update-*` work directory. Restore **both** the database and the
application files from the same pre-update backup (or a verified provider
snapshot); do not assume replacing the code alone reverses migrations.
For the built-in `database.sql`, import into a fresh empty database and point
the restored application configuration at it, or use a full database restore
that clears all existing tables first. Importing over the failed database can
leave new tables from partially applied migrations behind. Restore `files.zip`
to the application directory, removing files introduced by the failed update.
Once both restores are verified, remove `openplanner-maintenance` from the
private update directory to bring the site back online. If backups were skipped,
use the external backup. Never expose the private directory through the web.

For manual upgrades, deploy code without overwriting local configuration or
private data, then run pending migrations using `php migrate.php` or **Admin >
System > Database migrations**. New installations can also run migrations via
`migrate.php` and the configured token.

Migration files are applied in order and recorded in `schema_migrations`.
Applied migrations must not be rewritten; add a new numbered migration instead.
The baseline includes the legacy migrations for fresh databases.

Persistent database sessions require migration `016_persistent_sessions.sql`.
Keep `app_sessions` private and preserve the database across deployments.
Configured Redis takes precedence over database sessions. During code updates,
open pages defer refresh while playback, dialogs or unsaved edits are active.

## Private data and recovery

Backups can contain accounts, sessions and other sensitive information. Keep
them outside public web paths, restrict access, test restoration and follow
your retention policy. Monitor server logs and **Admin > System > Operational
alerts**. Application alerts are not external uptime monitoring.
