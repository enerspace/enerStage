# enerStage

enerStage builds a complete staging copy of a Shopware 6 shop. It ships as a
**single binary** called `create-staging`: nothing to install, no setup, no
dependencies of its own.

> **Important:** enerStage runs **exclusively on enerSpace
> infrastructure**. Each run verifies the server against our license service;
> on servers outside enerSpace hosting the tool refuses to start.

## Features

- **Fast and storage-friendly:** a staging is ready within minutes, and its
  media shares the storage of the live shop instead of being duplicated, so it
  needs (almost) no extra disk space.
- **Full database copy:** the live database is dumped and imported into a
  separate staging database; shop URLs are rewritten to the staging sub-path
  and the shop gets a fresh identity.
- **Out of the public directory:** the staging tree lives next to the
  webroot and only its `public/` folder is linked in, so project files such as
  keys, logs and generated documents are not reachable over the internet.
- **As many environments as you need** (`--staging-dir=NAME`): every name
  gets the `staging-` prefix, so a staging can never hide a page of the shop.
  Without a name, a new environment gets a random one such as
  `/staging-a3f19c2b7d`, an address nobody can guess. An existing environment
  keeps its address when rebuilt; `--new` always adds another one.
- **Invisible to search engines:** every staging serves a `robots.txt` and
  sends an `X-Robots-Tag` header, so a test environment does not end up in
  search results.
- **Fails fast:** both database connections are verified before anything is
  copied, reading on the source and writing on the staging database. A wrong
  password costs seconds, not a full dump.
- **Move an existing staging** (`--migrate`): an older staging moves into
  the new structure in seconds, without a rebuild. Data, media and password
  protection stay as they are, only the address changes.
- **Remove a staging** (`--remove`): pick one from the list and it is gone,
  including its link and the contents of its database. Stagings created by
  other tools are recognized and never touched by accident.
- **Safe by design:** mail delivery is disabled, Redis cache and sessions
  stay separate from the live shop, and a staging banner is shown (Shopware
  6.6.1 and later), so the copy can never be mistaken for the live shop.
- **Optional password protection** (`--protect`): an elegant animated
  login page guards the staging, images and files included, with path
  exemptions for health checks or webhooks and a password that survives
  rebuilds. This is real protection, not a flimsy `.htaccess` prompt: passwords
  are stored only as salted hashes, and repeated wrong attempts lock the client
  out automatically. The protection belongs to the environment itself, so an
  update run from the administration cannot silently remove it, and the
  Shopware updater sits behind the same login although it ships without one.
  Forgot the password? `--reset-password` issues a new one in seconds.
- **GDPR anonymization** (`--anonymize`): names, addresses, e-mail
  addresses, phone numbers, dates of birth and VAT ids become realistic fake
  values, customer passwords are dropped, and generated documents (invoices
  etc.) are left out. Newsletter recipients, reviews, logs, saved carts and
  personal access keys stay empty. Administration accounts receive one freshly
  generated password that is shown once at the end, and stored interface
  secrets are invalidated, so no credential from the copy still works on the
  live shop. A final check confirms the result and stops the run if anything
  real is left. Perfect for third parties: you can safely let external agencies
  work on this staging.
- **No plugin, no extra cost:** nothing is installed inside the shop, so a
  Shopware update can never break it and there is nothing to maintain
  alongside your shop. Creating stagings is included in your enerSpace
  hosting, at no extra charge and with no licence of its own.
- **Self-updating:** checks for a newer version on every run and updates
  itself before starting.
- **Clean output:** a live progress UI on terminals, plain logs for
  cron/CI.

## Requirements

- Linux server (x86_64) on enerSpace hosting, reachable via SSH
- Shopware 6.5 or later
- Present on the server: `mariadb-dump`, `mysql`, `rsync`, `zstd`, `php`
  (the tool checks for these on startup and tells you if anything is missing)

## Getting started

enerStage is **preinstalled** on your enerSpace hosting, so there is nothing to
download or set up. Log in via SSH and run:

```bash
create-staging --version
```

The first call fetches the program once and therefore takes a little longer.

If you downloaded enerStage by hand earlier, you no longer need that file.
Delete it with `rm create-staging` in the directory you saved it to, and change
`./create-staging` to `create-staging` in any scheduled task. Your staging
environments are not affected.

## Usage

```bash
create-staging --help
create-staging --protect httpdocs/ shop_staging staging_user 'DB_PASSWORD'
create-staging --protect --staging-dir=agentur httpdocs/ shop_stg2 stg2_user 'DB_PASSWORD'
create-staging --migrate httpdocs/
create-staging --remove
```

`--help` lists every option: password protection, GDPR anonymization,
maintenance mode, generating a fresh staging password with
`--reset-password`, and more.

Upgrading from a staging created before 1.9.0? It keeps working where it is.
`create-staging --migrate httpdocs/` moves it into the current layout and
tells you the new address; nothing else changes.

## Options

| Option | Description |
|--------|-------------|
| `--protect` | Password-protect the staging front end |
| `--protect-allow=<path>` | Paths reachable without password (e.g. `/health`), repeatable. `/api` and `/admin` are refused unless the administration accounts are replaced in the same run |
| `--reset-password <SRC>` | New password for an existing staging, no rebuild |
| `--anonymize` | GDPR: anonymize customer data, replace administration accounts, drop generated documents |
| `--reset-admin-passwords` | Replace the administration accounts without touching customer data |
| `--keep-admin-passwords` | Keep the administration accounts as they are, even with `--anonymize` |
| `--maintenance` | Put the staging into Shopware maintenance mode |
| `--mail-to=ADDRESS` | Let the staging send mail for testing flows, but every mail goes only to ADDRESS |
| `--staging-dir=NAME` | Name of the staging, served at `/staging-NAME` (default: a random name) |
| `--new` | Create another staging with a random name instead of rebuilding an existing one |
| `--migrate <SRC>` | Move an existing staging into the current layout, no rebuild |
| `--remove [SRC]` | Remove a staging: files, link and the contents of its database |
| `--keep-db` | With `--remove`: leave the staging database untouched |
| `--media=link\|copy` | Share media with the live shop (default) or copy it |
| `--db-host` / `--db-port` | Staging database connection (default `127.0.0.1:3306`) |
| `--ui=auto\|rich\|plain` | Output style (TUI vs. plain logs) |

Run `create-staging --help` for the full, always-current list.

## Updates

On every real run the tool checks for a newer
version and updates itself before doing any work. See the
[release history](https://github.com/enerspace/enerStage/releases)
for what changed in each version.
