# Nijam

Run [Nijam](https://nijam.dev) on your own infrastructure: test reporting for Playwright, pytest and Vitest, with run history, flakiness scoring and failure analysis from every CI run.

Nijam is open source under the MIT license. An instance you run has every feature, including single sign-on, and no limits unless you set them.

This repository holds what you need to run it: a Compose file, an example env file and this guide. It contains no application code. The API and the dashboard are pulled as published images, built from [getnijam/api](https://github.com/getnijam/api) and [getnijam/web-app](https://github.com/getnijam/web-app).

## Quick start

You need Docker with Compose v2 (the `docker compose` command).

```bash
git clone https://github.com/getnijam/nijam
cd nijam
cp .env.example .env
docker compose up -d
```

The dashboard is at <http://localhost:3000> and the API at <http://localhost:8787>.

Open the dashboard and create your account right away. Until you set up email, the verification link is printed in the API log:

```bash
docker compose logs api
```

Then create an organization and a project, generate an API key and point a reporter at your instance.

## What runs

| Service   | Runs                       | Default address         | What it does                                                     |
| --------- | -------------------------- | ----------------------- | ---------------------------------------------------------------- |
| `db`      | Postgres 17                | internal only           | Accounts, organizations, projects, runs and test results.        |
| `storage` | Versity S3 Gateway         | `http://localhost:9000` | S3-compatible object storage for traces, screenshots and videos. |
| `api`     | `ghcr.io/getnijam/api`     | `http://localhost:8787` | The API. Reporters and the dashboard talk to it.                 |
| `web`     | `ghcr.io/getnijam/web-app` | `http://localhost:3000` | The dashboard.                                                   |

The API applies database migrations every time it starts. There is no separate migration step.

There is no reverse proxy. On a domain, put your own proxy or load balancer in front and end TLS there.

## Before your team uses it

All of this is set in `.env`. After a change, run `docker compose up -d` again (`docker compose restart` keeps the old values).

1. **Set your URLs.** `WEB_URL` is where people open the dashboard and `API_PUBLIC_URL` is where the API is reachable from browsers and from CI. Keep both hostnames on one site, for example `nijam.example.com` and `api.nijam.example.com`, or sign-in will not hold. If you keep the bundled storage, give it a hostname too and put it in `S3_PUBLIC_ENDPOINT`: browsers download traces straight from it.
2. **Set `SECRET_ENCRYPTION_KEY`** (`openssl rand -base64 32`) and never change it afterwards. It encrypts two-factor keys, integration tokens and single sign-on state.
3. **Change the default passwords** before the first start: `POSTGRES_PASSWORD`, `S3_ACCESS_KEY_ID` and `S3_SECRET_ACCESS_KEY`.
4. **Set up email** (any SMTP server). Without it, invitations and password resets only reach the API log.
5. **Decide who can sign up.** With `SIGNUP_DISABLED=true`, only people you invite, or who sign in through single sign-on, get an account. Create your own account first.

## Point a reporter at your instance

Reporters send to nijam.dev unless you tell them otherwise. Set `NIJAM_API_URL` to your `API_PUBLIC_URL` in CI, next to `NIJAM_API_KEY`. The project ID and the API key must come from your instance.

```yaml
env:
  NIJAM_API_KEY: ${{ secrets.NIJAM_API_KEY }}
  NIJAM_API_URL: https://api.nijam.example.com
```

## Your data and backups

Two named volumes hold everything:

- `db-data`: Postgres. Everything except artifact files.
- `storage-data`: object storage. Traces, screenshots, videos, avatars and logos, as plain files.

`docker compose down` keeps both. `docker compose down -v` deletes both.

Back up Postgres with:

```bash
docker compose exec -T db pg_dump -U nijam nijam > nijam-backup.sql
```

Back up storage with an archive that keeps extended attributes, where the storage server records each file's content type:

```bash
docker run --rm --volumes-from "$(docker compose ps -q storage)" -v "$PWD":/backup \
  postgres:17 tar --xattrs --xattrs-include='*' -czf /backup/nijam-storage.tar.gz -C /data .
```

Copy both files off the machine, and keep a copy of `.env` (with `SECRET_ENCRYPTION_KEY`) somewhere safe: without the key, a restored database cannot read two-factor keys or Slack and GitLab tokens. For a team, we recommend a managed Postgres and bucket instead, so the machine holds nothing. [Running it for a team](https://docs.nijam.dev/self-hosting/running-for-a-team/) covers both, and restoring onto a new machine.

## Upgrade

Back up Postgres first, because the API migrates the database when it starts and migrations only move forward.

```bash
git pull
docker compose pull
docker compose up -d
```

`docker-compose.yml` names the release your instance runs. `git pull` moves it to the newest release, along with any change that release needs in the Compose file, so until you pull, the instance stays where it is. Afterwards, compare `.env.example` with your `.env` for new settings.

If you set `NIJAM_VERSION` in `.env`, it wins over the Compose file: change it or remove it.

## Use your own Postgres or bucket

Both bundled services can be replaced.

- **Postgres:** set `DATABASE_URL` to any Postgres 14 or newer, then remove the `db` service from `docker-compose.yml` together with its entry under `api.depends_on`.
- **Bucket:** set `STORAGE_PROVIDER` and that provider's variables (AWS S3, Cloudflare R2, Google Cloud Storage, Azure Blob Storage), then remove the `storage` service the same way.

Changing either later does not move existing data. Choose before your team starts reporting.

## Documentation

- [Deploy](https://docs.nijam.dev/self-hosting/deploy/): this guide, in full.
- [Configuration](https://docs.nijam.dev/self-hosting/configuration/): every environment variable.
- [Single sign-on](https://docs.nijam.dev/self-hosting/single-sign-on/): sign in through your identity provider.
- [Upgrading](https://docs.nijam.dev/self-hosting/upgrading/): back up, pull, restart.

## License

[MIT](LICENSE). The license covers the code, not the Nijam name or logo: see [TRADEMARKS.md](TRADEMARKS.md).
