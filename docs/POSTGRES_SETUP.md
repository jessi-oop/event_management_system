# PostgreSQL on your own Ubuntu machine

This guide installs PostgreSQL on your **everyday Ubuntu laptop** (here a Dell Inspiron, 16 GB RAM, 1 TB disk, which is far more than enough), next to Orca and the Laravel app. Laravel's Eloquent ORM talks to it through the `pgsql` connection on `localhost`. The laptop stays a normal laptop: it still sleeps, and nothing is exposed to the network.

It's written for Ubuntu 24.04 or newer. Lines starting with `#` are comments.

> This is a development database. For the public demo (Phase 4) use a managed Postgres (Neon, Supabase) or a VPS.
>
> **Don't** follow the appendix at the end unless you set up a separate, always-on machine as a server. It disables sleep.

## 1. Install PostgreSQL 18

Ubuntu's own packages may lag behind, so use the official PostgreSQL apt repository (PGDG):

```bash
sudo apt update
sudo apt install -y postgresql-common
sudo /usr/share/postgresql-common/pgdg/apt.postgresql.org.sh   # adds the PGDG repo, press Enter
sudo apt install -y postgresql-18

# Check it's running and starts on boot
sudo systemctl enable --now postgresql
psql --version            # psql (PostgreSQL) 18.x
```

## 2. Create the app's user and databases

Never let the app connect as `postgres` (the superuser). Create a role that can only use its own databases:

```bash
sudo -u postgres psql
```

Then in the `psql` prompt (choose your own strong password, for example from `openssl rand -base64 24`):

```sql
CREATE ROLE ems WITH LOGIN PASSWORD 'change-me-to-a-strong-password';
CREATE DATABASE ems         OWNER ems;   -- development data
CREATE DATABASE ems_testing OWNER ems;   -- wiped by the test suite on every run
\q
```

Check you can log in as the app user:

```bash
psql -h 127.0.0.1 -U ems -d ems -c 'select version();'
```

## 3. PHP's Postgres driver

Eloquent needs PHP's `pdo_pgsql` extension on the machine where Laravel runs:

```bash
sudo apt install -y php-pgsql          # or php8.4-pgsql etc. if you installed a specific PHP version
php -m | grep -i pgsql                  # should list pdo_pgsql and pgsql
```

(Laravel Herd on Mac/Windows already includes it.)

## 4. Point Laravel at it

In the app's `.env` (never committed):

```dotenv
DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=ems
DB_USERNAME=ems
DB_PASSWORD=change-me-to-a-strong-password
```

`phpunit.xml` overrides `DB_DATABASE` to `ems_testing` for tests (set up in Phase 1), so `php artisan test` never wipes your dev data.

Check it:

```bash
php artisan db:show        # should say PostgreSQL 18 and database "ems"
php artisan migrate
```

## 5. Firewall (good for any laptop)

Block incoming connections. Postgres listens only on `localhost` by default, so nothing else is needed:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw enable
sudo ufw status verbose
```

## 6. Start Postgres only when you code (optional)

Idle Postgres uses very little memory, so leaving it running is fine. If you'd rather it doesn't start on boot:

```bash
sudo systemctl disable --now postgresql   # stop it and don't start on boot
sudo systemctl start postgresql           # when you sit down to code
```

## 7. Backups

Dev data can be rebuilt any time with `php artisan migrate:fresh --seed`, so backups are optional. Before trying something risky, take a quick snapshot:

```bash
pg_dump -h 127.0.0.1 -U ems -Fc ems > ~/ems-$(date +%F).dump

# Restore it later
pg_restore -h 127.0.0.1 -U ems -d ems --clean --if-exists ~/ems-YYYY-MM-DD.dump
```

## 8. Looking at the data

- Command line: `psql -h 127.0.0.1 -U ems -d ems`, then `\dt` (tables), `\d events` (one table), `\q` (quit).
- From Laravel: `php artisan db:show`, `php artisan db:table events`, `php artisan tinker`.
- GUI: DBeaver (free) or TablePlus, connecting with the same host, user and password as `.env`.

## Troubleshooting

| Error | Likely cause | Fix |
|---|---|---|
| `could not find driver` | PHP's pgsql extension missing | Step 3 |
| `password authentication failed for user "ems"` | Wrong password in `.env` | `sudo -u postgres psql -c "ALTER ROLE ems PASSWORD '...'"` and update `.env` |
| `Connection refused` | Postgres isn't running | `sudo systemctl start postgresql`; check `sudo ss -tlnp \| grep 5432` |
| `permission denied for schema public` | Database not owned by `ems` | `ALTER DATABASE ems OWNER TO ems;` as `postgres` |

## Security summary

- The app uses its own `ems` role, never the `postgres` superuser.
- Passwords are checked with `scram-sha-256` (Postgres's default hashing since version 14).
- Postgres only listens on `localhost`, and `ufw` blocks incoming connections, so nothing outside the laptop can reach it.
- The password lives only in `.env`, which is git-ignored and which Claude Code is blocked from reading.

---

## Appendix: only for a separate, always-on server

> ⚠️ **Not for your everyday laptop.** These steps turn a machine into an always-on server: it stops sleeping when the lid closes. Use them only on a spare computer or old laptop that does nothing else.
>
> If you already ran step C on your everyday laptop, undo it:
> ```bash
> sudo sed -i 's/^HandleLidSwitch=ignore/#HandleLidSwitch=suspend/' /etc/systemd/logind.conf
> sudo sed -i 's/^HandleLidSwitchExternalPower=ignore/#HandleLidSwitchExternalPower=suspend/' /etc/systemd/logind.conf
> sudo systemctl unmask sleep.target suspend.target hibernate.target hybrid-sleep.target
> sudo systemctl restart systemd-logind   # logs you out; or reboot
> ```

### A. Reach it from your laptop over Tailscale

If Orca runs on a different machine than the database, **don't** open port 5432 on your router. Use [Tailscale](https://tailscale.com), a free private network between your own devices:

1. Install Tailscale on both machines and log in with the same account:
   ```bash
   curl -fsSL https://tailscale.com/install.sh | sh
   sudo tailscale up
   tailscale ip -4            # on the laptop: note the 100.x.y.z address
   ```
2. Let Postgres listen on the Tailscale address as well as localhost. Edit `/etc/postgresql/18/main/postgresql.conf`:
   ```conf
   listen_addresses = 'localhost,100.x.y.z'
   ```
3. Allow only the `ems` user, only from Tailscale addresses, only with a password. Add to the end of `/etc/postgresql/18/main/pg_hba.conf`:
   ```conf
   # TYPE  DATABASE          USER  ADDRESS         METHOD
   host    ems,ems_testing   ems   100.64.0.0/10   scram-sha-256
   ```
4. `sudo systemctl restart postgresql`
5. On the other computer, set `DB_HOST=100.x.y.z` in `.env`.

Postgres might start before Tailscale on boot and then fail to listen on the 100.x address. If that happens, run `sudo systemctl restart postgresql` once Tailscale is up, or set `listen_addresses = '*'` and rely on `pg_hba.conf` plus the firewall below.

### B. Firewall

Block everything incoming except SSH and Postgres over Tailscale:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow OpenSSH                              # only if you SSH into the laptop
sudo ufw allow in on tailscale0 to any port 5432 proto tcp
sudo ufw enable
sudo ufw status verbose
```

### C. Keep it awake with the lid closed

```bash
# Don't suspend when the lid closes
sudo sed -i 's/^#\?HandleLidSwitch=.*/HandleLidSwitch=ignore/' /etc/systemd/logind.conf
sudo sed -i 's/^#\?HandleLidSwitchExternalPower=.*/HandleLidSwitchExternalPower=ignore/' /etc/systemd/logind.conf
sudo systemctl restart systemd-logind

# Never sleep or hibernate
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

Keep it plugged in and somewhere with airflow. Many Dell laptops have a BIOS or Dell Power Manager setting to cap charging at about 80%, which is kinder to a battery that's always plugged in.

### D. Scheduled backups

A backup you haven't restored isn't a backup. Daily dump, keep 14 days:

```bash
sudo mkdir -p /var/backups/postgres && sudo chown postgres: /var/backups/postgres
sudo -u postgres crontab -e
```

Add:

```cron
# 02:30 every day: dump the dev database, delete dumps older than 14 days
30 2 * * * pg_dump -Fc ems > /var/backups/postgres/ems-$(date +\%F).dump && find /var/backups/postgres -name '*.dump' -mtime +14 -delete
```

Try a restore into a scratch database once:

```bash
sudo -u postgres createdb ems_restore_test
sudo -u postgres pg_restore -d ems_restore_test /var/backups/postgres/ems-YYYY-MM-DD.dump
sudo -u postgres dropdb ems_restore_test
```

Copy the dumps somewhere off the laptop now and then (an external drive or cloud storage).

### E. Light tuning

Defaults are fine for development. If you want Postgres to use more of the 16 GB, create `/etc/postgresql/18/main/conf.d/tuning.conf`:

```conf
shared_buffers = 2GB
effective_cache_size = 6GB
work_mem = 16MB
maintenance_work_mem = 256MB
```

Then `sudo systemctl restart postgresql`.
