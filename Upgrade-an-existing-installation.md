# Upgrade an existing installation

Use this one-time procedure for an OpenPlanner installation without a
`release-manifest.json`, including a manually deployed or Git-based installation.
It brings the installation onto an official release so it can use the built-in
updater for later releases. It does not create a new account or database. A
hosting file manager, database tool and HTTPS browser are sufficient; Git and
shell access are not required.

## Before starting

1. Schedule downtime. Use your host's maintenance or access controls to block
   other visitors and pause OpenPlanner schedulers/workers. Wait for in-flight
   requests to finish. Allow only your administrator access to the site while
   upgrading, or use command-line PHP for migrations if available. The
   updater's own maintenance marker blocks administrators too; do not use it
   for this manual procedure.
2. Take a complete, restorable backup of the existing database **and** the
   entire application directory, including hidden files, `config.local.php`
   and private storage. Include any separately located configuration or
   storage. Store backups outside public web paths and verify that you can
   restore them with your hosting tools.
3. Check that the host meets the [installation requirements](Installation-and-configuration),
   including PHP cURL and ZIP for later updates. Read the release notes and
   compare the release files with your installation. The deployment overwrites
   matching application files, including `.htaccess` and `config.php`; it
   must not overwrite your existing `config.local.php` or private storage.
   The release ZIP does not contain `config.local.php` or `storage/`.
4. If you have customized application code, `.htaccess` or `config.php`, stop
   and plan how to preserve those changes outside release-managed files where
   possible. Reapplying edits to managed files makes future in-app updates
   refuse to install. Do not silently overwrite customizations or remove
   unknown files. Configure equivalent web-server protections before going
   live, especially when Apache `.htaccess` is not honored.

## Install the official package

1. Open [GitHub Releases](https://github.com/chestnutbak/openplanner/releases)
   and download the latest stable asset named `openplanner-YYYY-MM-DD.zip`
   or `openplanner-YYYY-MM-DD.N.zip`. Use this named release asset, **not**
   GitHub's automatically generated source-code ZIP. It contains the
   release manifest needed for updates.
2. Extract the ZIP in a temporary private location and copy its contents
   into the existing application root, replacing matching release files.
   Include hidden files such as `.htaccess` and put `release-manifest.json`
   alongside `config.php`, not inside an extra directory. Do not replace
   `config.local.php`, private storage, credentials, or other local data.
   Transfer files without modifying their contents. Preserve the existing
   database and its connection settings.
3. Apply all pending migrations using **Admin > System > Database migrations**,
   or run `php migrate.php` if shell access is available. The browser
   `migrate.php` form is another option when `migrate_token` is configured;
   use HTTPS and keep the token private. Migration `021_release_updates`
   must be applied for the updater. Check the migration results and server
   logs for errors or checksum warnings. Never rerun first-admin setup or
   rewrite an already-applied migration.
4. Sign in as a site admin and open **Admin > System > Software updates**.
   Confirm that **Installed release** shows the downloaded tag. Check the
   site and existing data, then remove the host's temporary access
   restriction and resume schedulers. Keep the backups until recovery has
   been verified.

If copying files or migrations fail, keep other users blocked. Restore both the
database and files from the same pre-upgrade backup before reopening the site;
MySQL migrations can make partial changes even when they fail. A full database
restore must remove tables created by a failed migration, not merely import
over the changed database. Ask your host for help if your backup tool cannot
do this safely.

## Enable later updates

Enable PHP cURL and ZIP and ensure PHP's system temporary directory is private,
writable and outside the application and public document roots. See
[Installation and configuration](Installation-and-configuration) for the
configuration names and [Operations and upgrades](Operations-and-upgrades)
for scheduled checks, notifications, backups and recovery. Update checks also
run during site-admin activity; a token-protected host scheduler is needed for
checks while nobody is using the site. Installation always requires admin
approval.

Keep `release-manifest.json` and managed release files unchanged. The updater
checks their hashes and refuses missing or modified files and conflicting
migration checksums. Existing unmanaged files are not automatically deleted;
a future release that would overwrite one is rejected until the conflict is
resolved. If this installation was a Git checkout, do not depend on Git to
update the deployed directory after adopting the release system.
