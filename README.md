# Telegram Bot with aiogram

A clean cross-platform Telegram bot project built with Python and [aiogram](https://docs.aiogram.dev/).

## Features

- Replies to `/start` with a short welcome message
- Uses environment variables for secrets
- Works on Windows and macOS

## Requirements

- Python 3.10 or newer
- A Telegram bot token from [@BotFather](https://t.me/BotFather)

## Setup

1. Copy `.env.example` to `.env`
2. Add your bot token:

```env
BOT_TOKEN=your_real_token_here
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

## Run on Windows

Open PowerShell in this folder and run:

```powershell
python main.py
```

If `python` does not work, try:

```powershell
py main.py
```

## Run on macOS

Open Terminal in this folder and run:

```bash
python3 main.py
```

## Notes

- Never commit your `.env` file.
- The bot token is read from the `BOT_TOKEN` environment variable.
