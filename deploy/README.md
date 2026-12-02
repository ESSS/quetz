# Production deployment (packages.esss.com)

Quetz and its Postgres run on **quetz02** (`10.0.0.189`) with Docker Compose, from the clone
`/opt/quetz` (owned by fred), used only by this stack. The repo-root `docker-compose.yml` is
upstream's dev stack; don't use it.

**Operating it** (start, stop, update, incidents, weekly checks, open items) is in
[MAINTENANCE.md](MAINTENANCE.md). This file covers building the image, rehearsing a change next to
production, and the record of the move from systemd.

| File | What it is |
| --- | --- |
| `docker-compose.yml` | Project `quetz-prod`: `postgres` (18.6, `max_connections=300`) and `quetz`, both on the host network |
| `Dockerfile` | Ubuntu 24.04 + the conda env from `quetz-linux-64.lock` + py-spy; the source is bind-mounted. Built on a workstation and pulled from Harbor |
| `quetz-linux-64.lock` | The exact env the systemd service ran (exported 2026-11-24) |
| `.env` | Not in git, root-owned, mode 600, the only untracked file. Sets the `${...}` variables of `docker-compose.yml`: `POSTGRES_PASSWORD`, `PG_DATA_DIR`, `QUETZ_DEPLOYMENT_DIR`, `QUETZ_UID`/`QUETZ_GID` (owner of the package store), `FORWARDED_ALLOW_IPS` and `QUETZ_IMAGE` |
| `watchdog/` | Host timers: restart on unhealthy with evidence, deep check, stats history |
| `update-lock.sh` | Re-solves `environment.yml` into a new `quetz-linux-64.lock` |

## Publishing the image

The image is built on a workstation and pushed to Harbor (`docker.esss.com/devops/quetz-prod`).
quetz02 only pulls it: on 2026-11-27 every build there froze in `apt-get install`, and DNS doesn't
work on its default Docker bridge.

Versions are the image's own, not Quetz's (the code comes from the checkout): bump the minor for a
lock or Dockerfile change (1.1.0), the patch for a rebuild with only Ubuntu updates (1.0.1). Never
push an existing version again. The commit it was built from is in the image's
`org.opencontainers.image.revision` label.

From the repo root of a clean checkout, logged in to `docker.esss.com` with push rights on
`devops`:

```bash
version=1.0.0
tag=docker.esss.com/devops/quetz-prod:$version
docker build --pull --no-cache -f deploy/Dockerfile -t "$tag" \
    --label org.opencontainers.image.version=$version \
    --label org.opencontainers.image.revision=$(git rev-parse HEAD) .
docker push "$tag"
```

`--pull --no-cache` also brings in Ubuntu's security updates. The uid/gid default to the store
owner on quetz02. Deploying it on quetz02: MAINTENANCE.md, "Update the image".

## Updating the dependencies

The image installs exactly `quetz-linux-64.lock`, so a rebuild never changes package
versions by itself. To upgrade on purpose:

On a workstation with Docker, in `deploy/`:

```bash
./update-lock.sh             # ~1 min: solves environment.yml, rewrites the lock, lists the changes
git diff quetz-linux-64.lock
docker compose build quetz   # then test it before the PR
```

After the merge, publish the image (above).

Do it in its own PR and test it before deploying: a fresh solve moves many packages at once (on
2026-11-25 it would have taken anyio 3.6 → 4.16, starlette 0.37 → 0.52, uvicorn 0.29 → 0.54,
sqlalchemy 2.0 → 2.1), and anyio runs the threadpool behind the November freezes.

## Rehearsing next to production

To try the stack (a new image, a compose change) on quetz02 without touching the live one, run a
second project on other ports, with a restored dump and a copy of `config.toml`. The `PG_PORT`,
`QUETZ_PORT` and `QUETZ_HOST` variables exist for this; production leaves them unset.

```bash
R=/var/tmp/quetz-rehearsal
sudo install -d -m 700 -o fred -g "$(id -g fred)" $R $R/deployment $R/deployment/channels
sudo install -d -m 700 -o 70 -g 70 $R/pgdata     # the image runs Postgres as uid 70
sudo install -m 600 -o fred -g "$(id -g fred)" /home/users/fred/quetz_server/config.toml $R/deployment/
sudo sh -c "umask 077; grep -v '^#' /opt/quetz/deploy/.env | grep -vE '^(POSTGRES_PASSWORD|PG_DATA_DIR|QUETZ_DEPLOYMENT_DIR)=' > $R/env
  printf 'POSTGRES_PASSWORD=%s\nPG_DATA_DIR=%s\nQUETZ_DEPLOYMENT_DIR=%s\nQUETZ_HOST=127.0.0.1\nQUETZ_PORT=8001\nPG_PORT=5433\n' \
    \$(openssl rand -hex 24) $R/pgdata $R/deployment >> $R/env"
cd /opt/quetz/deploy
alias rc="sudo docker compose -p quetz-rehearsal --env-file $R/env"
rc up -d postgres && rc ps                                   # until healthy
rc exec -T postgres pg_restore -p 5433 -U postgres -d quetz --no-owner < <dump>
rc up -d quetz && rc ps                                      # until healthy
curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8001/health/live
# when done:
rc down && sudo rm -rf $R
```

## Cutover from systemd (2026-12-01, 08:00–09:00 BRT)

**Done on 2026-12-01:** Quetz was down 08:20–08:26 BRT, every check green, no rollback. The steps
stay here as the record and for the rollback.

Outside 05:30–07:30 UTC (nightly CI at 06:08, apt upgrades at 06:00), with Fred online and a notice
in #devops. Nothing below relies on the VM snapshot, Bitdefender or Docker's firewall rules: the
window takes its own three backups, and every `up` first checks that its ports (8000, 5432) are free.

**Preparation (done before the day).** Clone, `.env` and pull; the systemd Quetz keeps serving from
`/home/users/fred/quetz`, which none of this touches:

```bash
sudo install -d -o fred -g "$(id -g fred)" -m 755 /opt/quetz
sudo -u fred git clone "$(sudo -u fred git -C /home/users/fred/quetz remote get-url origin)" /opt/quetz
sudo -u fred git -C /opt/quetz checkout --detach origin/fb-EDEN-2931-compose   # skip once merged
cd /opt/quetz/deploy
sudo install -m 600 -o root -g root /dev/null .env && sudoedit .env   # the variables in the files table; POSTGRES_PASSWORD=CHANGE_ME for now
sudo docker login docker.esss.com -u <your user>
sudo docker compose pull
sudo docker logout docker.esss.com
```

`.env`'s `POSTGRES_PASSWORD` must be the live cluster's, which the cutover doesn't change. This
copies it from `config.toml`'s `[sqlalchemy] database_url` without printing it, then logs in with
it through the old stack's published port:

```bash
sudo python3 - <<'EOF'
import pathlib, re, tomllib, urllib.parse
url = urllib.parse.urlsplit(tomllib.loads(
    pathlib.Path("/home/users/fred/quetz_server/config.toml").read_text())["sqlalchemy"]["database_url"])
pw = url.password
assert url.username == "postgres" and pw and re.fullmatch(r"[A-Za-z0-9._~%-]+", pw), "unexpected database_url"
env = pathlib.Path("/opt/quetz/deploy/.env")
lines = env.read_text().splitlines()
assert sum(l.startswith("POSTGRES_PASSWORD=") for l in lines) == 1
env.write_text("".join((f"POSTGRES_PASSWORD={pw}" if l.startswith("POSTGRES_PASSWORD=") else l) + "\n" for l in lines))
print("ok: .env has the password of", url.hostname, url.port)
EOF
sudo sh -c 'set -a; . /opt/quetz/deploy/.env; PGPASSWORD=$POSTGRES_PASSWORD docker run --rm --network host -e PGPASSWORD postgres:18-alpine psql -h 127.0.0.1 -U postgres -d quetz -Atc "select current_user"'
```

Then the host timers (MAINTENANCE.md, "Install or change the watchdog", without the `enable` line)
and a rehearsal (above) with a recent dump.
During the rehearsal, check that the systemd service's env reaches a host-network Postgres the way
rollback R1 needs (its `database_url` says `localhost:5432`; the rehearsal's is on 5433):

```bash
sudo -u fred /home/users/fred/mambaforge/envs/quetz/bin/python -c "import psycopg2; c = psycopg2.connect('postgresql://postgres@localhost:5433/quetz'); k = c.cursor(); k.execute('select count(*) from users'); print('ok', k.fetchone())"
```

**0. Pre-checks** (07:45, nothing stopped yet). Anything unexpected → postpone, nothing to undo:

```bash
cd /opt/quetz/deploy
sudo -u fred git -C /opt/quetz log --oneline -1               # the commit to deploy
# the same Quetz code as the systemd service (prints nothing):
sudo -u fred git -C /opt/quetz diff --stat "$(sudo -u fred git -C /home/users/fred/quetz rev-parse HEAD)" HEAD -- . ':!deploy' ':!.gitignore'
sudo -u fred git -C /home/users/fred/quetz status --short     # prints nothing
sudo docker compose config --quiet && echo compose ok
sudo docker image inspect -f '{{.RepoTags}} {{.Id}}' docker.esss.com/devops/quetz-prod:1.0.0 postgres:18-alpine
sudo docker image inspect -f '{{.Id}}' postgres:18-alpine@sha256:10a5c69a83035ab5239f5620d708520e8b28f5aa1f2b20143e6024532edadfb5
sudo docker inspect -f '{{.Image}}' postgres-postgres-1      # the same Id as the line above
sudo ss -ltnp '( sport = :8000 or sport = :5432 )'           # only systemd's quetz/python on 8000, docker-proxy on 5432
sudo docker ps --format '{{.Names}} {{.Status}}'              # only postgres-postgres-1
sudo docker exec postgres-postgres-1 psql -U postgres -d quetz -Atc 'select count(*) from users'   # note it
sudo du -sh /home/users/fred/postgres/data/postgres; df -h / /home
sudo install -d -m 700 /root/quetz-cutover-2026-12-01
```

The container runs as fred's uid with only his primary group (the systemd service also had his
other groups), so check once beforehand that it can read and write the whole store. This runs
`find` as the container's own user; anything it prints would fail to serve or upload:

```bash
sudo timeout 1800 docker run --rm --network none --entrypoint find -v /home/users/fred/quetz_server:/d \
    docker.esss.com/devops/quetz-prod:1.0.0 /d \( ! -readable -o -type d \( ! -writable -o ! -executable \) \) \
    -printf '%U:%G %m %p\n' | head -20
```

1. **Stop Quetz** (packages.esss.com answers 502 from here):
   `sudo systemctl disable --now quetz`, then `sudo ss -ltn 'sport = :8000'` and
   `pgrep -af mambaforge/envs/quetz` print nothing.
2. **Backups 1 and 2**, the dump (consistent: nothing writes now) and the files the rollback uses:
   ```bash
   sudo sh -c 'docker exec postgres-postgres-1 pg_dump -U postgres -d quetz -Fc > /root/quetz-cutover-2026-12-01/quetz.dump'
   sudo sh -c 'docker exec -i postgres-postgres-1 pg_restore -l < /root/quetz-cutover-2026-12-01/quetz.dump' | grep -c 'TABLE DATA'  # > 0
   sudo cp -a /home/users/fred/quetz_server/config.toml /etc/systemd/system/quetz.service \
       /home/users/fred/start_quetz.sh /home/users/fred/postgres/docker-compose.yml /root/quetz-cutover-2026-12-01/
   sudo ls -l /root/quetz-cutover-2026-12-01/
   ```
3. **Stop the old Postgres cleanly** (`down` alone allows 10 s, then kills it):
   ```bash
   cd /home/users/fred/postgres
   sudo docker compose stop -t 120
   sudo docker compose logs --tail 3 postgres         # ends with "database system is shut down"
   sudo docker compose down                           # never -v
   sudo mv docker-compose.yml docker-compose.yml.rollback   # so nobody starts it next to the new one
   sudo docker ps -a --format '{{.Names}}' | grep -i postgres; sudo ss -ltn 'sport = :5432'   # both print nothing
   ```
   Two Postgres on one data dir corrupt it; the rename keeps the old file for rollback R2 only.
4. **Backup 3**, a cold copy of the data dir (cleanly shut down, so it's consistent):
   `sudo cp -a /home/users/fred/postgres/data/postgres /root/quetz-cutover-2026-12-01/pgdata`, then
   `sudo diff -rq /home/users/fred/postgres/data/postgres /root/quetz-cutover-2026-12-01/pgdata`
   prints nothing. Fred can take a VM snapshot now as well; nothing depends on it.
5. **Start:** `sudo ss -ltn '( sport = :8000 or sport = :5432 )'` prints nothing, then
   `cd /opt/quetz/deploy && sudo docker compose up -d --no-build` and `sudo docker compose ps` until
   both are `healthy` (about 1 min).
6. **Check on the host:**
   ```bash
   sudo ss -ltnp '( sport = :8000 or sport = :5432 )'   # 0.0.0.0:8000 (quetz), 127.0.0.1:5432 (postgres)
   sudo docker compose exec postgres psql -U postgres -d quetz -Atc 'SHOW max_connections' -c 'select count(*) from users'  # 300, the count from step 0
   sudo docker compose exec quetz curl -sS -o /dev/null -I -w '%{http_code}\n' https://conda.anaconda.org/conda-forge/noarch/repodata.json  # 200
   sudo sh -c 'set -a; . /etc/quetz/deepcheck.env; /usr/local/sbin/quetz-watchdog deepcheck' && echo deepcheck ok
   sudo docker compose logs --since 10m quetz | grep -iE 'error|traceback' | head
   ```
7. **Check from a workstation** (each prints 200), then watch the next CI run or re-run a job:
   ```bash
   curl -sS -o /dev/null -w '%{http_code}\n' https://packages.esss.com/health/live
   curl -sS -o /dev/null -w '%{http_code}\n' -H "X-API-Key: $QUETZ_API_KEY" https://packages.esss.com/get/esss/noarch/repodata.json
   curl -sS -o /dev/null -w '%{http_code}\n' -H "X-API-Key: $QUETZ_API_KEY" https://packages.esss.com/get/conda-forge/linux-64/_libgcc_mutex-0.1-conda_forge.tar.bz2
   ```
   **Go/no-go at 08:40:** everything green → go on. Anything red that isn't fixed within 10 min →
   rollback R1 (2 min), so the window ends at 09:00 either way.
8. Enable the host timers (`sudo systemctl enable --now quetz-heal.timer quetz-deepcheck.timer`) and
   sysstat (`ENABLED="true"` in `/etc/default/sysstat`, `sudo systemctl restart sysstat`).
9. Make lincrosenbach a server maintainer (they're `member` today, so `add-user-roles` skips them):
   `sudo docker compose exec postgres psql -U postgres -d quetz -c "UPDATE users SET role = 'maintainer' WHERE username = 'lincrosenbach'"`.
10. After about a week without a rollback, delete what only the systemd service used:
    `/home/users/fred/quetz`, `/home/users/fred/start_quetz.sh`, the conda env
    `/home/users/fred/mambaforge/envs/quetz`, `/etc/systemd/system/quetz.service`,
    `/home/users/fred/postgres/docker-compose.yml.rollback` (not `data/`: that's the live data dir)
    and `/root/quetz-cutover-2026-12-01` (the dump holds the API keys in plain text).

**Rollback.** The cutover changes no file, password or data the systemd service uses. Pick the
first level that fixes the problem; each keeps everything uploaded since the cutover except R3.

**R1, Quetz back to systemd** (the usual case: anything wrong with the Quetz container). Postgres
stays in the new stack; systemd's `database_url` (`localhost:5432`) reaches it on the host's
loopback, so nothing depends on Docker networking and Postgres isn't even restarted:

```bash
sudo systemctl disable --now quetz-heal.timer quetz-deepcheck.timer   # if step 8 ran
cd /opt/quetz/deploy && sudo docker compose stop quetz
sudo ss -ltn 'sport = :8000'                                  # must print nothing
sudo systemctl enable --now quetz
curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8000/health/live   # 200 within ~1 min
```

A stopped container stays stopped, even across Docker restarts and reboots (`unless-stopped`).

**R2, Postgres back to the old stack** too (the new Postgres itself misbehaves):

```bash
sudo systemctl stop quetz                                     # if R1 ran
cd /opt/quetz/deploy && sudo docker compose stop -t 120 && sudo docker compose down
sudo ss -ltn '( sport = :8000 or sport = :5432 )'             # must print nothing
sudo docker ps -a --format '{{.Names}}' | grep -i postgres    # must print nothing
cd /home/users/fred/postgres && sudo mv docker-compose.yml.rollback docker-compose.yml
sudo docker compose up -d                                     # its local postgres:18-alpine; don't pull
sudo docker ps --format '{{.Names}} {{.Status}}'              # postgres-postgres-1 ... (healthy)
sudo systemctl enable --now quetz
curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8000/health/live   # 200 within ~1 min
```

The old stack publishes 5432 through Docker's iptables rules. If `up` fails with an iptables error,
`sudo systemctl restart docker` (nothing else runs at that point) recreates them; run `up -d` again.

**R3, the data dir is damaged** (Postgres won't start on it, or the data looks wrong): in R2, before
`up`, put the step 4 copy back. It loses only what was uploaded after the cutover.

```bash
sudo mv /home/users/fred/postgres/data/postgres /home/users/fred/postgres/data/postgres.broken
sudo cp -a /root/quetz-cutover-2026-12-01/pgdata /home/users/fred/postgres/data/postgres
```

**R4**, only if that copy is unusable too: restore the step 2 dump into a fresh cluster, or Fred's
snapshot.
