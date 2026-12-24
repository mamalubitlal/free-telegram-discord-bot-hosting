# Free Telegram & Discord Bot Hosting (BotSlots, 2026)

Run a Telegram or Discord bot 24/7 from a web panel. Upload one Python file, press Start, and BotSlots keeps it online, writes the logs and restarts the bot when it crashes. No VPS, no card for the free slot, nothing to install on your PC.

[![price: free](https://img.shields.io/badge/price-free-2ea44f)](https://chator.space/register?plan=free&utm_source=github&utm_medium=readme&utm_campaign=free-hosting)
[![Telegram bots](https://img.shields.io/badge/Telegram-bots-26A5E4?logo=telegram&logoColor=white)](https://chator.space/)
[![Discord bots](https://img.shields.io/badge/Discord-bots-5865F2?logo=discord&logoColor=white)](https://chator.space/)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://chator.space/)

Site: **https://chator.space/?utm_source=github&utm_medium=readme&utm_campaign=free-hosting** · Ready bots: **https://chator.space/store** · Guides: **https://chator.space/blog** · Telegram channel: **https://t.me/botslots_chator**

The site is in English and Russian. This README also has a Russian version: [README.ru.md](README.ru.md).

![BotSlots home page](docs/home.png)

## What the free plan gives you

- **1 bot slot** on your account
- **128 MB RAM**
- A **30 minute test run** right after you create the slot
- Then three daily windows in UTC: **02:00 to 05:00**, **09:00 to 12:00**, **17:00 to 20:00**
- No credit card
- Your files stay on the slot when the window ends

The free plan is enough to test a bot and to run small bots that answer a few people a day. For a bot that has to be online all the time, paid plans start at **0.45 USDT per month** (45 RUB by card or SBP from Russia).

## What you can host

- Telegram bots on **aiogram 3**, **python-telegram-bot**, **Telethon**
- Discord bots on **discord.py**
- Any Python script that has to stay running: a poller, a notifier, a small API

Dependencies from `requirements.txt` install on the slot. The token lives on the server and never reaches the browser.

## Start in 5 minutes

0. **No token yet? Press one button.** [Sign up](https://chator.space/register?plan=free&utm_source=github&utm_medium=readme&utm_campaign=free-hosting), press the demo button on the dashboard, and a bot starts with no token and no upload. The log fills in every minute with the slot's own memory, uptime and free disk. It is the same systemd unit and the same 128 MB limit as a real bot, so what you see is what you get.

1. **Create the bot and get the token.** Telegram: talk to [@BotFather](https://t.me/BotFather), send `/newbot`, copy the token. Discord: Developer Portal, New Application, Bot, Reset Token. Both steps with screenshots: [chator.space/blog/create-telegram-bot](https://chator.space/blog/botfather), [chator.space/blog/discord-bot-token](https://chator.space/blog/discord-bot-token).
2. **Create a free slot** at [chator.space/register?plan=free](https://chator.space/register?plan=free&utm_source=github&utm_medium=readme&utm_campaign=free-hosting). Pick a name, for example `my-aiogram-bot`.
3. **Upload your file** in the panel, or pick a ready bot from the [Bot Store](https://chator.space/store) and deploy it with one click.
4. **Press Start** and watch the log window. Every update and every restart shows up there in real time.
5. If the bot crashes at night, the panel tries a restart **within about 5 seconds** and writes the reason to the log.

Step by step for a first aiogram 3 bot: [chator.space/start](https://chator.space/start).

## Bot Store: 15 ready bots

No code needed for these. Pick a template, paste your bot token, and it runs in your slot about 10 seconds later. Most templates are pure Python with no packages; the Discord bots install discord.py by themselves.

| Bot | What it does |
|-----|--------------|
| Broadcast Bot | people `/start` to subscribe, you `/send` one message to every subscriber, blocked users are skipped |
| Captcha Bot | new group members press a button within 120 seconds or get removed |
| Cleaner Bot | deletes messages with links or banned words in a Telegram group |
| Discord Guard Bot | deletes banned words and links, `!mute`, `!kick`, `!purge` in Discord |
| Welcome Bot | greets new group members by name, `/setwelcome` sets the text |
| FAQ Bot | answers keywords from a list you write, `/add question \| answer` |
| RSS to Channel | posts new items from an RSS or Atom feed to your channel |
| Reminder Bot | `/remind 10m text`, reminders survive restarts |
| Poll Bot | `/poll Question \| Option 1 \| Option 2` posts a native poll |
| Echo Bot | hello-world bot, answers any text, `/ping` |
| Crypto Ticker | `/price btc,ton` live prices, optional hourly channel digest |
| Uptime Watcher | alerts your chat when a site goes down or recovers |
| Mirror Bot | copies new posts from one chat to another, `/mirror FROM TO` |
| Support Inbox | forwards user questions to you, reply to answer |
| Discord Ping Bot | `!ping` answers pong with the latency |

## Plans

| Plan | Price | RAM | What it is for |
|------|-------|-----|----------------|
| Free | 0 | 128 MB | Test run and the three daily windows, 1 slot |
| Starter | 0.45 USDT / 45 RUB per month | 256 MB | One bot: commands, answers, Telegram polling |
| Pro | 0.89 USDT / 89 RUB per month | 512 MB | aiogram or Telethon, a small database, several libraries |
| Ultra | 1.39 USDT / 139 RUB per month | 1 GB | AI answers, pictures, big files, many people at once |

One plan covers one slot. Pay by USDT through @CryptoBot, or by card and SBP from Russia. Top up the balance and slots renew from it, or pay one invoice at a time. When the month ends and you do nothing, the slot stops. Your files stay.

## BotSlots vs a cheap VPS

| | BotSlots | Cheap VPS |
|---|---|---|
| Getting online | Sign up, name the bot, upload one file. Minutes | Install Python, dependencies, a systemd unit. An evening |
| Crash at 4am | Restart attempt within seconds, reason in the log | You set up restarts and maintain them |
| Watching the bot | Live logs in the browser, refreshed every 3 seconds | SSH and `journalctl` |
| Paying | Top up once, slots renew themselves | Card, and you redo setup after a reinstall |
| Price | From 0.45 USDT per month | $2.50 to $7.00 for the same 512 MB, plus your time |

A VPS gives you full control and any language. Pick it when you need root, root-only packages or a language other than Python. Pick BotSlots when you want the bot online without managing a server.

## Honest limits

- The free plan has **one slot** and **128 MB**, and it runs only in the three UTC windows.
- BotSlots runs **Python** bots. There is no Node.js runtime.
- Paying does not remove the memory limit; it raises it by plan.
- The panel is in English and Russian.
- No affiliate links, no hidden fees. Prices are on the site.

## FAQ

**Is the free plan really free?** Yes. 128 MB, one slot, no card. The bot runs a 30 minute test right away, then in three daily windows (02 to 05, 09 to 12, 17 to 20 UTC).

**Will my bot lose its files when the free window ends?** No. Files stay on the slot. The bot starts again in the next window, or when you move to a paid plan.

**Which Python version?** Python 3.12 on the slot. Packages from `requirements.txt` install at start.

**My bot is offline and I do not know why.** Open the log window in the panel. For the common errors (401, 403, 409, 429, missing intents, a wrong token) there is a free step by step fixer: [chator.space/fix](https://chator.space/fix).

**Where are the guides?** Over 100 articles in English and Russian: [chator.space/blog](https://chator.space/blog). Start with [what a Telegram bot host must do](https://chator.space/blog/telegram-bot-hosting?utm_source=github&utm_medium=readme&utm_campaign=free-hosting), the eight questions before you pay. Recent ones: five numbers from our own host, how many times a bot really restarted, a reminder that runs twice after a restart, how long aiogram takes to import, a button that never answers, retry with a backoff, checking Mini App initData, a reply to one message, a bot that stops after an hour, a bot that freezes for 30 seconds, where a bot keeps its data, a bot on a home PC with no public IP, a bot token in a log, a bot that waits 40 seconds for a model, an OOM killer that took the bot, one token on two servers, two processes on one SQLite file, a bot that hung on one request, a bot that sends at the wrong hour, a webhook that answers too slowly, a bot that restarts every 10 seconds, an idle bot at 100% CPU, error 429 from Telegram and how to wait, a log file that filled the disk, the externally-managed-environment pip error, a bot that answers from your own docs with SQLite FTS5, a python-telegram-bot ConversationHandler form, Telegram forum topics, aiogram or python-telegram-bot, Discord scheduled events, why a bot on your PC goes offline, reaction roles that survive a restart, how much CPU a bot uses, TelegramConflictError: two bots on one token, how far 128 MB goes, Mini App sendData, Discord bot sharding, Telegram Mini App checklist, aiogram 3 and the aiohttp session, aiogram 3 with SQLAlchemy async, group upgraded to a supergroup, Mini App dark mode, Telegram channel join requests, a Telegram broadcast without 429, a Discord bot status that changes on a timer, Discord context menus for users and messages, discord.py pagination with buttons, a Telegram Business bot that answers client messages, aiogram 3 FSM for a multi-step form with buttons, make a Telegram bot two-language in aiogram 3, slash command groups and subcommands in discord.py, save bot data in SQLite with aiosqlite in discord.py, catch errors and add cooldowns in discord.py slash commands, paginate inline keyboards in aiogram 3, accept Telegram Stars payments in a bot, your own Telegram Bot API server for files over 50 MB, Discord bot threads from a message, Telegram Web App button and initData check, Discord slash command options and autocomplete, send a voice message with sendVoice, download a file with getFile, send a photo with sendPhoto, get a user's profile photo with getUserProfilePhotos, Discord slash command permissions, welcome messages.

## Links

- Site: https://chator.space/?utm_source=github&utm_medium=readme&utm_campaign=free-hosting
- Free slot: https://chator.space/register?plan=free&utm_source=github&utm_medium=readme&utm_campaign=free-hosting
- Bot Store: https://chator.space/store
- Blog: https://chator.space/blog
- Error fixer: https://chator.space/fix
- Telegram channel: https://t.me/botslots_chator
- Dev.to: https://dev.to/mamalubitlal
- Bot templates on GitHub: https://github.com/mamalubitlal/bot-templates

If this repo helped you start a bot, star it. It helps other bot developers find BotSlots.
