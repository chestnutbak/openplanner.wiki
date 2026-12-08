# Architecture

OpenPlanner is a PHP and PDO/MySQL application with vanilla browser JavaScript.
It has its own accounts and database, separate from OpenSongDatabase. This page
describes the `staging` branch; versions may differ.

- `lib/bootstrap.php` provides database, session, authentication and CSRF
  helpers. Pages and APIs require sign-in, with limited sign-in and signup
  exceptions.
- Organization membership and capabilities govern access to teams, schedules,
  services and song plans. Site roles and organization roles are distinct.
- Imported songs are stored locally in `songs` and `song_versions`; local edits
  never write back to the source. Charts retain original chords and keys;
  transposition is a display operation.
- `lib/migrations.php` discovers and runs schema migrations, serialized by a
  database lock. Fresh installations first apply `schema/baseline.sql`.
- `lib/notify.php`, `lib/webpush.php`, `push.php` and `sw.js` implement
  queued scheduling notifications and web push.
- The installed app can save a private, read-only service/chart snapshot for
  offline use. Logout, account changes and confirmed expiry purge private caches.

For contributor-oriented invariants and the file map, see
[`AGENTS.md`](https://github.com/chestnutbak/openplanner/blob/staging/AGENTS.md)
in the repository. The historical split proposal in `docs/SPLIT.md` is not a
current specification.
