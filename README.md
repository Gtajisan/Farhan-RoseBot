# Farhan-RoseBot

A combined, modular Telegram moderation bot built by merging features from two sources:

- `Rose-Bot-main`
- `tgbot-master`

It includes classic Rose-style modules (admin, antiflood, notes, filters, warns, welcome, locks, blacklists, stickers control, etc.) plus extra utility modules gathered from both codebases.

---

## 👤 Project Maintainer
- **Name:** Farhan muh tasim
- **GitHub:** [frnwot](https://github.com/frnwot)
- **Email:** frnbuid2005@gmail.com

---

## 🚀 Quick Start

1. Create a new bot with **@BotFather** and grab the token.
2. (Optional) Create a Postgres DB or stick with the embedded SQLite.
3. Clone this repo and copy `.env.example` to `.env`, then fill the values:
   ```bash
   cp .env.example .env
   # edit .env
   ```
4. Run with Docker:
   ```bash
   docker build -t farhan-rosebot .
   docker run -it --rm --name farhan-rosebot --env-file .env farhan-rosebot
   ```

### Local (without Docker)
```bash
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
export $(grep -v '^#' .env | xargs)  # or set env vars manually
python -m tg_bot
```

---

## 🧩 Modules

Modules are auto-discovered from `tg_bot/modules`. The combined build currently includes:
```
admin, afk, antiflood, backups, bans, blacklist, connection, cust_filters, dbcleanup, disable, global_bans, keyboard, locks, log_channel, misc, msg_deleting, muting, notes, reporting, rss, rules, sed, translation, ud, user_broadcast, userinfo, users, warns, welcome, zzzanticommand
```

---

## 🔐 Secrets (GitHub Actions)

This repo is ready to build and publish a Docker image to **GitHub Container Registry** and run it on a **self-hosted GitHub Actions runner**.

Set the following repository **Secrets** (Settings → Secrets and variables → Actions → New repository secret):

- `TOKEN` – Your bot token from @BotFather
- `OWNER_ID` – Your Telegram user ID
- `DATABASE_URL` – e.g., `postgresql://user:pass@host:5432/db`
- `REDIS_URL` – optional, e.g., `redis://host:6379/0`

On each push to `main`, a Docker image will be published as:
`ghcr.io/<your-username>/farhan-rosebot:latest`

If you register a **self-hosted runner**, the workflow will pull and run that image automatically.

---

## 🧰 Notes

- This project merges two open-source codebases. Original licenses and notices are preserved in this repository.
- Some modules may overlap; we prefer the implementation from **Rose-Bot-main** when files collide, and add extra modules from **tgbot-master** when available.

---

## 🐛 Troubleshooting

- Make sure your TOKEN is valid and your bot is started in Telegram.
- If using SQLite, ensure the `data/` directory is writable (or switch to Postgres).
- For Postgres on Docker, remember to use a reachable hostname (`host.docker.internal` on macOS/Windows, or a container network on Linux).
- Check logs:
  ```bash
  docker logs -f farhan-rosebot
  ```

---

## 📜 License

See [`LICENSE`](./LICENSE) for the original license(s). If both upstream projects differ, the most restrictive terms may apply to specific files.
