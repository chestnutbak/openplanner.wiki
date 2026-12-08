# Installation and configuration

These instructions describe the `staging` branch; check the version you deploy
for differences. A basic installation requires PHP 8.1 or later with PDO MySQL,
mbstring and SimpleXML, and MySQL 8 or MariaDB 10.2 or later. PHP extensions
including OpenSSL and network support are needed for optional features.

1. Provision a private MySQL database and a database user with permissions to
   create and alter its tables.
2. Deploy the application files to a PHP-capable web server. Configure HTTPS.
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
