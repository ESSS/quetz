# Maintaining packages.esss.com

How the production Quetz runs on quetz02, how to operate it, and what to check when something goes
wrong. How the image is built and how the stack moved from systemd are in [README.md](README.md).
History: EDEN-2931 (migration), EDEN-2927 (freezes and memory), EDEN-2938 (follow-ups).

## At a glance

| What | Where |
| --- | --- |
| Host | quetz02, `10.0.0.189`, Ubuntu 24.04, 4 CPUs, 7.8 GiB RAM |
| Public URL | https://packages.esss.com. The TLS proxy (10.0.1.25x) forwards to quetz02:8000 |
| Compose project | `quetz-prod`, run from `/opt/quetz/deploy` (a clone of ESSS/quetz, owned by fred) |
| Containers | `quetz-prod-quetz-1` (listens on `0.0.0.0:8000`), `quetz-prod-postgres-1` (`127.0.0.1:5432` only) |
| Quetz image | `docker.esss.com/devops/quetz-prod:<version>` from Harbor; the Quetz source is bind-mounted from `/opt/quetz` |
| Postgres image | `postgres:18-alpine`, pinned by digest (PostgreSQL 18.6) |
| Host settings | `/opt/quetz/deploy/.env` (root, mode 600): paths, uid/gid, image tag, DB password |
| Quetz config | `/home/users/fred/quetz_server/config.toml` (GitHub login, users, logging) |
| Package store | `/home/users/fred/quetz_server/channels`, about 146 GB, owned by fred |
| Database files | `/home/users/fred/postgres/data/postgres` |
| Watchdog | `/usr/local/sbin/quetz-watchdog`, `quetz-heal.timer` (every minute), `quetz-deepcheck.timer` (every 5 min) |
| Watchdog output | `/var/log/quetz/`: `incidents/`, `stats.csv`, `deepcheck.csv` |
| Deep-check key | `/etc/quetz/deepcheck.env` (root, mode 600), a read-only API key |

Channels: `esss` and `test-esss` hold our own builds; `conda-forge` and `anaconda-main` are proxies
that cache upstream on demand.

Every command below runs on quetz02 as a sudoer, from `/opt/quetz/deploy`, with `sudo` in front of
`docker`.

## How it runs

Both containers use the host's network stack, as the old systemd service did, so Docker's bridge,
NAT and iptables rules play no part. In November quetz02's filter table was flushed from under
Docker, which cut every bridged container off from the network; host networking makes the stack
immune to that.

The containers hold no data. Removing or recreating them loses nothing but the Quetz container log;
everything that matters is in the host directories above.

- **Postgres:** loopback only, `max_connections=300`, health check `pg_isready` every 10 s, stopped
  with a 120 s grace period so a stop never kills it mid-write. Only Quetz connects to it. Its
  `pg_hba.conf` (the image default) trusts the host's loopback, so no password is asked on quetz02.
- **Quetz:** `quetz start` (uvicorn, no reload, log level info), a DB pool of 90 connections and 40
  worker threads.
  - Limits: 5 GB of memory (a runaway is OOM-killed inside its own container, not on the host),
    65536 open files.
  - Health check: `GET /health/live` every 30 s. It's a sync endpoint, so it fails when the thread
    pool is exhausted, which is how Quetz froze in November. Compose starts Quetz only after
    Postgres is healthy.
- **Restart policy:** both are `restart: unless-stopped`. They come back after a crash, a Docker
  restart or a reboot; a container stopped by hand stays stopped.
- **Code vs image:** the image holds Ubuntu 24.04, the locked conda environment
  (`quetz-linux-64.lock`) and py-spy. The Quetz code is read from the `/opt/quetz` checkout, so a
  code change is `git pull` + `restart`. A dependency change needs a new image, built on a
  workstation and pushed to Harbor. **Never build on quetz02**: builds there froze on 2026-11-27.
- **Config:** Quetz reads the same `config.toml` as under systemd. Only the database URL and the pool
  size come from the compose file: an env section replaces the whole file section, which is why
  the pool size is repeated there.
- **Files and permissions:** the container runs as fred's uid (`1776201211`) and group
  `domain users`, so store files keep the owner they always had. fred's crontab still deletes the
  cached `.zst` repodata under `channels/` every night; that's expected.
- **Logs:** Quetz writes to the container log (10 × 50 MB, rotated by Docker). **Recreating the
  container discards it** (`up -d` after a compose or image change, or `down`). `config.toml`
  `[logging]` also still writes `quetz.log` in the deployment dir, never rotated.

## Automatic recovery

A frozen Quetz is restarted within about 3 minutes, with a stack dump saved first. The November
outages were freezes: the process stayed alive, all 40 worker threads were stuck, and nothing
restarted it.

| Failure | What catches it | What happens |
| --- | --- | --- |
| Crash, OOM kill, Docker or host restart | Docker (`restart: unless-stopped`) | The container restarts. No incident dir is written |
| Freeze (threads exhausted, `/health/live` stops answering) | The health check marks it `unhealthy` after 3 failures (about 2 min). Docker never restarts an unhealthy container by itself | `quetz-heal.timer` (every minute) saves evidence to `/var/log/quetz/incidents/<UTC time>/`, then runs `docker restart -t 10` |
| Serving broken while health is fine (DB, channel or upstream) | `quetz-deepcheck.timer` (every 5 min) HEADs a small `noarch` file of `conda-forge`, `anaconda-main` and `esss` | Logs `FAILED <channel>` to the journal and fails the unit run. **Never restarts anything** |

- **Back-off:** after 3 incidents in one hour the heal timer stops restarting. It logs
  `backing off, NOT restarting` every minute, and a person has to look (step 6 below).
- **Evidence in each incident dir:** `py-spy.txt` (the stack of every Python thread), `quetz.log`
  (the last 2000 log lines), `state.json` (container state), `stats.csv` (the last ~2 h of CPU and
  memory), `host.txt` (uptime, free memory).
- **Stats:** every heal run also appends CPU, memory and PIDs (≈ threads) of both containers to
  `/var/log/quetz/stats.csv`.
- **A stopped Quetz stays stopped:** the heal timer only acts on a running, unhealthy container.
- **Postgres restarts:** Quetz reconnects by itself. Only the first request afterwards fails with a
  500 (a stale pooled connection), so there's no need to restart Quetz.
- **Upstream outages:** when conda-forge or anaconda itself is down, the deep check logs
  `upstream problem` and doesn't count it as a failure. For `conda-forge` it checks the shard index
  pixi fetches (~1 MB): a HEAD after the cache expires makes Quetz download the whole file, and its
  `repodata.json` is ~200 MB.
- **No alerts yet.** Nothing is posted to Zulip or e-mail. Until that follow-up is done, look at the
  journal and `/var/log/quetz/` whenever CI reports package errors.
- The watchdog script is copied to `/usr/local/sbin` and refers to containers by name only, so a
  bad checkout in `/opt/quetz` can never break recovery.

## Operating the service

Three rules:

- Always pass `--no-build`. The image comes from Harbor, and `--no-build` makes a missing image an
  error instead of a build.
- Never run `docker compose down -v`.
- Never start the old stack (`/home/users/fred/postgres`, `systemctl start quetz`) next to this one.
  Two Postgres servers on one data dir corrupt it.

Before a planned stop or update, post a notice in #devops > Quetz. Avoid 05:30–07:30 UTC: the
nightly CI starts at 06:08 and apt upgrades at 06:00.

### Check the status

```bash
cd /opt/quetz/deploy
sudo docker compose ps                     # both containers: Up ... (healthy)
systemctl list-timers 'quetz-*'            # heal every 1 min, deepcheck every 5 min
curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8000/health/live   # 200
```

### Stop

Pause the watchdog first, so it neither records nor acts while you work:

```bash
sudo systemctl stop quetz-heal.timer quetz-deepcheck.timer
cd /opt/quetz/deploy
sudo docker compose stop quetz     # Quetz only: packages.esss.com returns 502, Postgres keeps running
sudo docker compose stop           # both: Postgres gets up to 120 s to shut down cleanly
```

A stopped container stays stopped, even across a Docker restart or a reboot. Prefer `stop` to
`down`: `down` also removes the containers, and with them the Quetz container log.

### Start again

```bash
cd /opt/quetz/deploy
sudo ss -ltn '( sport = :8000 or sport = :5432 )'   # must print nothing: the ports are free
sudo docker compose up -d --no-build
sudo docker compose ps                              # both (healthy), about 1 min
curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8000/health/live   # 200
sudo systemctl start quetz-heal.timer quetz-deepcheck.timer
```

Compose starts Postgres first and Quetz only once Postgres is healthy. If port 8000 or 5432 is
busy, find the owner with `sudo ss -ltnp` before going on. The old systemd `quetz` service must
stay disabled.

### Restart

```bash
sudo docker compose restart quetz      # after a code or config.toml change; the timers can stay on
sudo docker compose restart postgres   # Quetz reconnects by itself; one request may get a 500
```

Wait for `(healthy)` in `docker compose ps` before you call it done.

### Update the Quetz code

For a PR merged to `main` in ESSS/quetz that changes Python code only:

```bash
cd /opt/quetz/deploy
sudo -u fred git -C /opt/quetz rev-parse HEAD                      # note it: the rollback point
sudo -u fred git -C /opt/quetz fetch origin
sudo -u fred git -C /opt/quetz log --oneline HEAD..origin/main     # what's coming in
sudo -u fred git -C /opt/quetz checkout main && sudo -u fred git -C /opt/quetz pull
sudo docker compose restart quetz
```

If the PR changed other things, add the matching step:

- **`deploy/docker-compose.yml`:** `sudo docker compose up -d --no-build` instead of `restart`. It
  recreates the changed containers, so save the container log first (step 7 below).
- **`deploy/watchdog/`:** reinstall it (below).
- **Database models (`quetz/migrations`):** take a database backup first (below).

To roll back: `sudo -u fred git -C /opt/quetz checkout --detach <noted commit>` and
`restart quetz`.

To try an unmerged branch on production, `checkout --detach origin/<branch>` the same way, and
`checkout main` + `pull` to go back. Only use branches created from `main` after `deploy/` was
merged: an older branch removes the compose files from disk, and `docker compose` fails until you
check out `main` again (the containers and the watchdog keep working, and `.env` survives every
checkout). A safer test is a second stack next to production (README, "Rehearsing next to
production").

### Update the image (dependencies, Ubuntu security fixes)

The image pins every package, so it changes only on purpose. A new version is built and pushed from
a workstation (README, "Publishing the image"); upgrading dependencies goes in its own PR and is
tested first (README, "Updating the dependencies"). Then on quetz02, logged in with your own Harbor
account only for the pull, since root's Docker config is readable by every sudoer:

```bash
cd /opt/quetz/deploy
sudoedit .env                                   # QUETZ_IMAGE=docker.esss.com/devops/quetz-prod:<new version>
sudo docker login docker.esss.com -u <your user>
sudo docker compose pull quetz
sudo docker logout docker.esss.com
(umask 077; sudo docker compose logs --timestamps quetz > ~/quetz-container-$(date +%F).log)
sudo docker compose up -d --no-build quetz
sudo docker compose ps                          # (healthy)
```

To roll back, put the previous version back in `.env` and run `up -d --no-build quetz` again; the
old image is still on the host. Restarts and `up -d` use the local image, so Harbor is needed only
to pull a new version.

### Update Postgres

The image is pinned by digest in `deploy/docker-compose.yml`, so it never changes by itself.

- **Minor update** (18.x): change the digest in a PR and merge it, take a database backup, then on
  quetz02 `git pull`, `sudo docker compose pull postgres` and
  `sudo docker compose up -d --no-build postgres`. Quetz reconnects by itself.
- **Major upgrade** (19 and later): the data dir must be dumped and restored into a new cluster, as
  on 2026-10-29 for 14 → 18. Plan it as its own change, with a rehearsal.

### Change the configuration

| What | Where | Apply with |
| --- | --- | --- |
| GitHub login, sessions, logging, `[users]` lists | `/home/users/fred/quetz_server/config.toml` | `sudo docker compose restart quetz` |
| Image tag, paths, uid/gid, `FORWARDED_ALLOW_IPS` | `sudoedit /opt/quetz/deploy/.env` | `sudo docker compose up -d --no-build` |
| Apply the `[users]` roles to users without a role | database | `sudo docker compose exec quetz quetz add-user-roles /quetz-deployment` |
| Change an existing user's role | database, `users.role` (`owner`, `maintainer` or `member`) | `psql` (below), no restart |
| Deep-check API key | `sudoedit /etc/quetz/deepcheck.env` | the next run, within 5 min |
| Postgres password | `sudo docker compose exec postgres psql -U postgres -c '\password postgres'` (prompts) | then `POSTGRES_PASSWORD` in `.env`, then `sudo docker compose up -d --no-build quetz` |

`POSTGRES_PASSWORD` must always be the cluster's current password: it builds Quetz's DB URL, and
`initdb` uses it only on an empty data dir.

### Install or change the watchdog

The timers run a copy in `/usr/local/sbin`, not the checkout. After a change to `deploy/watchdog/`
lands in `/opt/quetz`, run the first line; on a new host, run all of it:

```bash
cd /opt/quetz/deploy
sudo install -m 755 watchdog/quetz-watchdog.sh /usr/local/sbin/quetz-watchdog
# only if the .service, .timer or logrotate files changed, or on a new host:
sudo install -m 644 watchdog/quetz-watchdog@.service watchdog/quetz-{heal,deepcheck}.timer /etc/systemd/system/
sudo install -m 644 watchdog/quetz-watchdog.logrotate /etc/logrotate.d/quetz-watchdog
sudo systemctl daemon-reload
# only on a new host: the read-only API key (sudoedit keeps it out of shell history)
sudo install -d -m 700 /etc/quetz && sudo install -m 600 /dev/null /etc/quetz/deepcheck.env
sudoedit /etc/quetz/deepcheck.env      # one line: QUETZ_DEEPCHECK_API_KEY=<key>
sudo systemctl enable --now quetz-heal.timer quetz-deepcheck.timer
systemctl list-timers 'quetz-*'
```

### Host updates, Docker restarts and reboots

- **apt upgrades:** unattended-upgrades runs daily around 06:00 UTC. needrestart skips Docker, so a
  library update no longer restarts Quetz, as it did under systemd on 2026-11-14.
- **A Docker engine upgrade** restarts `dockerd`, and both containers with it, for about a minute.
  Do it inside an announced window and check `docker compose ps` afterwards.
- **After a Docker restart or a reboot** both containers come back by themselves, and the timers
  start again 2 min (heal) and 5 min (deep check) after boot. Confirm with the status commands.

### Database

```bash
cd /opt/quetz/deploy
sudo docker compose exec postgres psql -U postgres -d quetz
# backup on demand:
(umask 077; sudo docker compose exec -T postgres pg_dump -U postgres -d quetz -Fc > ~/quetz-db-$(date +%F).dump)
```

The dump holds the API keys in plain text. Keep it mode 600, store it off the host if it's meant as
a backup, and delete local copies when done. Restoring one is under "Rollback and recovery".

## When something goes wrong

First find out whether Quetz restarted and why, then save the evidence before anything recreates
the container. Typical triggers: CI jobs hang or fail fetching from packages.esss.com, 502 or 504
errors from the proxy, or someone reports slow installs.

1. **Is it up?** From a workstation,
   `curl -sS -o /dev/null -w '%{http_code}\n' https://packages.esss.com/health/live` prints 200.
   On quetz02: `sudo docker compose ps`, and the recent health checks with
   `sudo docker inspect -f '{{json .State.Health}}' quetz-prod-quetz-1 | python3 -m json.tool`.
2. **Did the watchdog act?** `ls -lt /var/log/quetz/incidents/ | head` shows one dir per automatic
   restart. Then read what it did:

   ```bash
   sudo journalctl -u 'quetz-watchdog@*' --since -6h | grep -v 'Deactivated\|Finished\|Starting' | tail -50
   ```
3. **Did it crash instead?** A crash or OOM kill leaves no incident dir. Check the restart count and
   the OOM flag:

   ```bash
   sudo docker inspect -f 'restarts={{.RestartCount}} oom={{.State.OOMKilled}} exit={{.State.ExitCode}} started={{.State.StartedAt}}' quetz-prod-quetz-1
   sudo journalctl -k --since today | grep -i oom
   ```
4. **Is serving broken while health is fine?** `tail -20 /var/log/quetz/deepcheck.csv` shows each
   channel's status every 5 min; a line other than 200 points at that channel. `systemctl --failed`
   lists a failed deep-check run.
5. **Read the log** around the time (UTC), or follow it live:

   ```bash
   sudo docker compose logs --timestamps --since 2026-12-01T11:00:00 --until 2026-12-01T11:30:00 quetz | grep -iE 'error|traceback|timeout' | head -50
   sudo docker compose logs --tail 200 -f quetz
   ```
6. **Frozen right now and the watchdog backed off?** Take a stack dump first (it doesn't restart
   anything), then restart by hand:

   ```bash
   sudo docker exec -u 0 quetz-prod-quetz-1 sh -c 'for p in $(pgrep -f python); do py-spy dump --pid $p; done' > ~/quetz-dump-$(date -u +%FT%H%M).txt
   sudo docker compose restart quetz
   ```
7. **Before any `up -d` or `down`**, save the container log. Recreating the container discards it:

   ```bash
   (umask 077; sudo docker compose logs --timestamps quetz > ~/quetz-container-$(date +%F).log)
   ```

**What to send to the developers** (EDEN-2927, or #devops > Quetz): the incident dir name and its
`py-spy.txt`, the time window in UTC, and the CI run that failed. Logs can contain channel tokens
in URLs (`/t/<token>/`); mask them before posting.

| Symptom | Likely cause | First action |
| --- | --- | --- |
| 502 from packages.esss.com, `docker compose ps` shows Quetz not running | Crash loop or stopped by hand | `sudo docker compose logs --tail 100 quetz`, then `up -d --no-build` |
| Requests hang, `(unhealthy)`, incident dirs piling up | Thread freeze (EDEN-2927) | Wait for the heal timer (~3 min); if it backed off, step 6 |
| `oom=true` or OOM lines in the kernel log | The heap growth reached the 5 GB limit (Known issues) | Docker restarts it by itself. Note the time and the uptime before it in EDEN-2927 |
| Deep check `FAILED conda-forge` or `anaconda-main`, upstream fine | Proxy channel or cache problem | Read the log around the time; try the file by hand with curl |
| Deep check `FAILED esss` | Database or store problem | `sudo docker compose ps` (Postgres health), `df -h /home` |
| First request after a Postgres restart returns 500 | Stale pooled connection | Nothing; the next request works |

## Keeping it healthy

A 10-minute weekly look covers it. Disk, memory and the incident count are what can degrade slowly
without anyone noticing, and nothing alerts yet.

```bash
df -h / /home                                                          # store and DB live under /home
sudo du -sh /home/users/fred/quetz_server/quetz.log /var/log/quetz     # quetz.log is never rotated
ls /var/log/quetz/incidents | tail                                     # automatic restarts, by UTC time
grep quetz-prod-quetz /var/log/quetz/stats.csv | awk -F, 'NR%60==1 {print $1, $5}' | tail -48   # Quetz memory, hourly
awk -F, '$3 != 200' /var/log/quetz/deepcheck.csv | tail                # deep-check failures
systemctl list-timers 'quetz-*'; systemctl --failed                    # timers alive, no failed runs
sudo docker system df                                                  # space used by images and containers
```

| Check | Healthy | Act when |
| --- | --- | --- |
| Free disk on `/home` | 771 GB free at the migration (store 146 GB) | Under 20% free: look at the proxy channels' cache first |
| Quetz memory (`stats.csv`) | 1–2 GiB a day after a start, growing slowly | It keeps climbing towards the 5 GB limit, or Quetz was OOM-restarted: add it to EDEN-2927 |
| Incident dirs | None or rare | More than one a week, or any `backing off` in the journal: report with the dumps |
| `deepcheck.csv` | All 200 | Repeated non-200 for a channel |
| Timers | Both listed with a next run | Missing or failed: `sudo systemctl enable --now quetz-heal.timer quetz-deepcheck.timer` |
| `quetz.log` | 353 MB on 2026-12-01, growing | Over a few GB: `sudo truncate -s 0` it (Quetz keeps writing to it) |

`stats.csv`'s memory column is Docker's figure, the heap plus the active page cache, so it reads
higher than the heap alone and can drop by a GiB without a restart. The kernel drops the cache
before an OOM kill, so only the heap counts towards the limit:

```bash
cg=/sys/fs/cgroup/system.slice/docker-$(sudo docker inspect -f '{{.Id}}' quetz-prod-quetz-1).scope
awk '$1=="anon"{printf "heap %.0f MiB\n",$2/1048576}' $cg/memory.stat
```

**What rotates by itself:**

- The container log: Docker keeps 10 × 50 MB for Quetz and 5 × 50 MB for Postgres.
- `stats.csv` and `deepcheck.csv`: logrotate, weekly, 12 weeks kept.
- `/var/log/quetz/incidents/` is never cleaned. Each dir is small; delete old ones after they've
  been looked at.

**Host history:** sysstat is enabled since the cutover. `sar -r` (memory) and `sar -u` (CPU) show
the last days, useful next to `stats.csv` after an incident.

**Images:** after an image update, keep the previous Quetz version until the new one has run a
week, then `sudo docker image rm docker.esss.com/devops/quetz-prod:<old>`. Don't run
`docker system prune -a`: it also deletes the images a rollback relies on.

**Backups:** the quetz02 VM is backed up daily, at least until the ESSS split; after that it's to
be decided. There is no scheduled database dump.

## Rollback and recovery

**A bad update** (the usual case): undo just that change.

| What changed | Go back with |
| --- | --- |
| Code (`git pull`) | `sudo -u fred git -C /opt/quetz checkout --detach <previous commit>`, then `sudo docker compose restart quetz` |
| Image (`QUETZ_IMAGE`) | The previous version in `.env`, then `sudo docker compose up -d --no-build quetz` |
| `config.toml` or `.env` | Restore the previous file, then `restart quetz` or `up -d --no-build` |
| Postgres minor version | The previous digest in the compose file, then `up -d --no-build postgres` (same major, same data dir) |

**Back to systemd** is possible only until the cleanup around 2026-12-08: README, "Cutover from
systemd", rollbacks R1–R4.

**Restore the database from a dump** (data damaged or lost). A dump restores the users, channels,
API keys and package metadata; the package files live in the store on disk and aren't in it.

```bash
sudo systemctl stop quetz-heal.timer quetz-deepcheck.timer
cd /opt/quetz/deploy
sudo docker compose stop quetz
sudo docker compose exec postgres psql -U postgres -c 'DROP DATABASE quetz' -c 'CREATE DATABASE quetz'
sudo docker compose exec -T postgres pg_restore -U postgres -d quetz --no-owner < <dump file>
sudo docker compose up -d --no-build
sudo systemctl start quetz-heal.timer quetz-deepcheck.timer
```

Without scheduled dumps, take one before any risky change ("Database" above).

## Known issues and open items

**The freezes are contained, not fixed.** The watchdog turns a multi-hour outage into a restart of
about 3 minutes, and each incident's stack dump should finally show where the threads get stuck
(EDEN-2927). The leading suspect, from local tests, is proxy-channel downloads with no total
timeout: an upstream that answers and then trickles bytes holds a thread indefinitely.

**Quetz's heap keeps growing.** After the cutover it went from ~290 MiB to ~620 MiB in the first
3.5 h, then about 18 MiB/h (981 MiB after a day). Whether that's a leak or caches filling is still
open (EDEN-2927); under systemd it reached 5.56 GB in 3 days and was OOM-killed on 2026-11-22. If
it reaches the 5 GB limit now, the kernel kills it inside the container and Docker restarts it in
under a minute; Postgres and the host aren't affected.

**Known quirks:**

- After a Postgres restart, Quetz's first request fails with a 500.
- The network column in `stats.csv` is always `0B / 0B`: Docker can't count traffic for a
  host-network container.
- Port 8000 is open to the whole LAN, as it was under systemd. Postgres listens on loopback only
  and trusts local connections without a password.

**Open items** (tracked in EDEN-2938 unless noted):

- [ ] After ESSS/quetz PR #7 is merged: `checkout main` + `pull` in `/opt/quetz`.
- [ ] Around 2026-12-08, if no rollback was needed, delete what only the systemd service used
  (README, cutover step 10), plus the leftover exited containers `localroot-postgres-1` (old PG14)
  and `some-postgres` and the stale `/home/users/fred/docker-compose.yml`.
- [ ] Rotate the two credentials exposed during the November investigation (a token posted in
  #devops on 2026-11-19, an API key shown on 2026-11-30), and put the new read-only key in
  `/etc/quetz/deepcheck.env`.
- [ ] Scheduled database backups: a nightly `pg_dump` with a copy off quetz02.
- [ ] Alerts: post the watchdog's restarts and back-offs, and deep-check failures, to
  #devops > Quetz.
- [ ] Record the heap (cgroup `anon`) in `stats.csv`, so the leak can be read without the page
  cache.
- [ ] Rotate or turn off `quetz.log`; the container log already has the same output.
- [ ] Timeouts on the TLS proxy in front (10.0.1.25x), so CI fails fast instead of hanging, e.g.
  `proxy_connect_timeout 10s; proxy_read_timeout 120s;` (nginx names).
- [ ] Around 2026-12-15, report the restarts and stack dumps collected so far in EDEN-2927.
- [ ] Later, with data from `stats.csv`: tune the DB pool (90 + 100 overflow) and the 40-thread pool
  together, and firewall port 8000 to the proxy addresses.
