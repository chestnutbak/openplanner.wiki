# Installation and configuration

These instructions describe the latest release; check older versions for
differences. A basic installation requires PHP 8.1 or later with PDO MySQL,
mbstring and SimpleXML, and MySQL 8 or MariaDB 10.2 or later. PHP extensions
including OpenSSL and network support are needed for optional features.

Already running OpenPlanner? Follow [Upgrade an existing installation](Upgrade-an-existing-installation)
instead of the new-installation steps below.

1. Provision a private MySQL database and a database user with permissions to
   create and alter its tables.
2. Deploy an official full release ZIP to a PHP-capable web server. Configure
   HTTPS. Keep `release-manifest.json` with the deployed files; it identifies
   the installed version for future updates. Source checkouts and older
   installations are unversioned until an official package is installed manually.
3. Copy `config.local.php.example` to `config.local.php` and set the database
   connection and a long random `migrate_token` of at least 24 characters.
   Alternatively, database settings can be supplied through `DB_HOST`, `DB_PORT`,
   `DB_NAME`, `DB_USER` and `DB_PASSWORD`. Local configuration takes precedence.
4. Run `php migrate.php`, or open `migrate.php` and submit the migration token.
   A new database receives the baseline and subsequent migrations.
5. Open `setup.php`, enter the same token and create the first administrator.
   Setup is unavailable once an account exists. Sign in and enable two-factor
   authentication on the account page.

Never commit or expose `config.local.php`, tokens, database credentials,
private storage or backups. The supplied `.htaccess` denies direct access to
configuration, libraries, migrations, storage and other internal paths on
Apache. Servers that do not honor it, including direct nginx deployments,
require equivalent server-level restrictions before going live. Do not rely on
the PHP development server for a public installation.

Public account and organization registration is disabled by default. Site
admins can create accounts and organizations; invitation signup remains
available. To enable public registration deliberately, set
`'public_registration' => true` in local configuration.

The optional song source defaults to `https://worshipdb.asia`; set
`OSD_BASE_URL` or `osd.base_url` to use another source and keep any `OSD_TOKEN`
or `osd.token` private. Imported songs are local copies; local edits do not
modify the source. See `config.local.php.example` for additional options.

For release updates, enable PHP cURL and ZIP, make the application files
writable by PHP, and configure an existing private writable directory outside
both the application and every public document root. Set
`updates.private_dir` in `config.local.php` or `UPDATE_PRIVATE_DIR` in the
environment. Restrict its permissions: update packages and backups can contain
private configuration, account data and sessions. Scheduled checks also need
`updates.check_token` or `UPDATE_CHECK_TOKEN`, a secret of at least 32 random
characters. Local configuration takes precedence over environment variables.
See [Operations and upgrades](Operations-and-upgrades) for scheduler setup,
backup limitations and recovery.
