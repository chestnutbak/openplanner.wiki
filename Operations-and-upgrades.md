# Operations and upgrades

These instructions describe the current `staging` branch; check the version
you deploy for differences.

## Notifications

Scheduling notifications require web-push setup and subscriptions. Existing
queued messages are delivered by `notify_worker.php`; run it from a scheduler,
for example every minute with command-line PHP. It uses a database lock to
prevent overlapping workers. Push delivery requires a supported browser and
configured server capabilities; enabling a subscription is a user action.

## Upgrading

There is currently no built-in GitHub release updater. Before deploying a new
version, take and verify a restorable backup of the database, configuration and
any private files. Review changes and requirements for the target version.
Deploy its code without overwriting local configuration or private data, then
run pending migrations using `php migrate.php` or **Admin > System > Database
migrations**. New installations can also run migrations via `migrate.php` and
the configured token.

MySQL DDL is not generally transactional. A failed migration can leave partial
database changes: stop and inspect the migration log and server logs rather
than assuming a code rollback will restore the database. Restore a verified
backup when appropriate.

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
