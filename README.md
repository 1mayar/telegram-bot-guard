# Telegram Bot Guard

A Telegram group bot, built with Flask and pyTelegramBotAPI, that explores limiting each member to one device. It receives updates through a webhook and stores members in SQLite.

## How it works

1. On a member's first message, the bot stores their Telegram ID with an IP address.
2. On later messages it compares the current address with the stored one, and removes the member if they differ.
3. Members who have left the group are deleted from the database.

## Setup

```bash
pip install -r requirements.txt requests
export TELEGRAM_BOT_TOKEN=your_token       # from @BotFather, never commit it
export RAILWAY_APP_DOMAIN=your-app.up.railway.app
python main.py
```

The bot must be a group admin with permission to remove members. Opening `/` once registers the webhook. A `Procfile` is included for deployment.

## Status

Prototype. Telegram does not share members' IP addresses with bots, so the address checked here is the server's own. Real device verification would need an extra step, such as a link that each member opens.
