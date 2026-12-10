> 📡 **free trading signals — daily picks** · [open →](https://194-242-56-10.sslip.io/m/gh)

# Kunkun Two-Way Bot · Modular Edition 2.0.0

**中文** · [English](README.en.md)

Telegram main platform and clone customer-service workbench. It preserves existing SQLite data, uses the official Bot API, and runs the main bot and each clone within a single managed process; no web service required.

## Documentation

- [Main bot guide](docs/主机器人使用说明.md): creation, hosting, ownership, Token, payments, and platform management.
- [Clone guide](docs/克隆使用说明.md): customer routing, multiple support agents, welcome messages, auto-replies, keyboards, filtering, groups, and broadcasts.
- [Features and fixes](docs/功能与修复说明.md): module structure and behavior changes in this release.
- [Deployment and maintenance](docs/部署与维护.md): environment, services, health checks, backups, migrations, and rollback boundaries.
- [Upgrade acceptance report](docs/升级验收报告.md): data retention, 232 regression tests, real Telegram receipts, and untested scope.

## Run

Python 3.12 and a dedicated virtual environment for the project. Install `requirements.txt`, create a private `.env` based on `.env.example`, and let the service account read it.

```bash
.venv/bin/python -m relayapp.runtime
```

The compatibility entry point `relay_bot.py` only calls the above module and does not start the bot on import. Production deployments use `tg-relay.service`; do not manually start a second polling process.

```bash
systemctl status tg-relay.service
runuser -u www -- .venv/bin/python scripts/health.py
runuser -u www -- .venv/bin/python scripts/backup.py
```

## Docker deployment

```bash
cp .env.example .env      # 填 MAIN_BOT_TOKEN、MAIN_ADMIN_ID 等
docker compose up -d --build
```

- The session database lives in the `data` volume (`/data/relay_bot.db`) and survives container rebuilds.
- The bot uses long polling and does not require mapped ports.
- Multi-architecture images (`linux/amd64`, `linux/arm64`): `ghcr.io/kunkun24/tg-relay-bot`

## Testing

```bash
runuser -u www -- env PYTHONDONTWRITEBYTECODE=1 PYTHON_DOTENV_DISABLED=1 \
  MAIN_BOT_TOKEN=OFFLINE_TEST MAIN_ADMIN_ID=123456789 \
  RELAY_DB_PATH=/tmp/relay-tests-unused.sqlite3 \
  .venv/bin/python -m pytest -p no:cacheprovider -q
```

Tests use temporary SQLite and a fake network, do not read production Token, and do not send messages to customers. For actual admin private-chat diagnostics, see the deployment documentation; the target must be explicitly specified and confirmed.

## Delivery boundaries

Source delivery does not include `.env`, bot Token, customer databases, old-code backups, virtual environments, logs, or private-chat acceptance receipts. Historical data and private backups retained by an actual upgrade stay only on the server. If Telegram considers a clone's Token invalid, the owner must provide a valid Token for the same bot; software upgrades cannot replace invalid credentials.

---

## About AIGC

>

---

### 📡 Daily signals

- free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
- [Get the picks →](https://194-242-56-10.sslip.io/m/gh)
