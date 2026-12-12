# F5 Господина — thesis review notifications

English · [Русский](README.ru.md)

The bot watches a Google Sheet for thesis compliance reviews and reports the student, column and change in Telegram. A manually applied green fill signals a pass, even when the text stays the same. The bot downloads XLSX without a Google API key because CSV and gviz lose cell fills. Conditional formatting may go undetected.

## Setup

Use Python 3 with the standard library's `fcntl` module, for example on Linux. The host needs access to the Telegram Bot API and an XLSX export that works without signing in. There are no third-party packages.

1. Run `cp config/config.example.json config/config.json` from the repository root. Replace the examples in the [template](config/config.example.json) and remove unused subscriptions.
2. Set `TG_BOT_TOKEN` for the service or supply `bot_token` in the file. The environment takes precedence. Enter `sheet.id` and `sheet.gid` as strings, including `"0"` for a zero gid. The bot selects a worksheet by counting occurrences of subscribed group codes and the optional `sheet.tab_match`. With no markers it picks the first nonempty sheet. Configure `sheet.markers` separately as an array for `/stats`.
3. Check the layout. Header A must contain `№` and B must start with `ФИО`. Student rows have a number in A, a name in B and a group in C, which can span vertically merged rows. The bot tracks D–I in the main table and ignores the separate plagiarism block from J onward.
4. For group delivery, add the bot to the group. Get the chat ID (typically `-100…` for a supergroup) with `/pwd` in `bot` or `run` mode, an MTProto client or `getUpdates` while the listener is stopped.

## Subscriptions and access

Each entry in `subscriptions` has a `name`, a destination `chat_id` and routing options.

- `columns` limits reports to named headers. An empty array allows every tracked column.
- Either an exact group in `groups` or a name substring in `students` matches, ignoring case. Two empty lists select every student, including after `/unwatch` removes the last target.
- `mentions` accepts `@username` strings, numeric IDs and objects with `name`, `username` and `id`. The bot prefers usernames and falls back to IDs.
- With `attach_dump: true` (the default), a report includes **the entire XLSX workbook**, including other tabs and rows outside the filter. Choose recipients accordingly. Allowed chats can still use `/dump` and `/link` when automatic attachments are off.

The `listeners` list controls incoming commands. Any member of an allowed chat can edit its first subscription. Other chats can only use `/pwd` by default. With `open_registration: true`, `/start` admits chats until `max_listeners` (default 50) is reached. Manual additions are unlimited. With `open_access: true`, every chat can use all commands. Both options default to false.

### Bot commands

| Command | Effect in the current chat |
|---|---|
| `/start` | Register if enabled and show help |
| `/help` | Show available commands |
| `/watch` | Add a group code such as `ГРУППА-01-23` or a student name |
| `/unwatch` | Remove the given group or name |
| `/ping` | Add an @username or numeric ID to mentions |
| `/unping` | Remove the given mention |
| `/list` | Show this chat's subscription |
| `/stats` | Summarize plagiarism checks, compliance, admission to defense and notes |
| `/status` | Show polling status |
| `/pwd` | Show this chat's ID |
| `/dump` | Send a fresh XLSX copy with colors |
| `/link` | Link to the spreadsheet |
| `/test` | Check the bot's response |
| `/github` | Link to the source |
| `/stop` | Remove the chat from listeners while keeping its subscription |

## Run and verify

```bash
python3 main.py init     # replace the baseline without sending alerts
python3 main.py test     # send a message to every subscription chat
python3 main.py run      # poll the sheet and handle commands
python3 main.py once     # poll once, suitable for cron
python3 main.py bot      # handle commands only
```

With no snapshot, the first `run` or `once` seeds it silently. Repeating `init` deletes the previous snapshot before fetching the workbook. Use a separate sheet with fictional data and one test chat. Run `init` and check the student count. Manually turn a white cell in D green for a subscribed row without editing the text. Run `once` to receive one report and repeat without edits to confirm silence. A change in J should also produce no alert.

In `run` mode the bot reloads configuration each cycle and waits `poll_interval` seconds (default 30) between polls. Commands edit `config/config.json`. The bot resumes from `config/state.json` after restart. Both writes use a temporary file and `os.replace`. Set `CONFIG_PATH` and `STATE_PATH` to use persistent storage. Keep both files private and preserve them during upgrades. If Telegram returns `ok=false`, the bot logs the error but can advance the snapshot without retrying delivery.

## Deployment

Use one command listener per token to avoid Telegram 409 conflicts on `getUpdates`. Both `run` and `bot` lock `.f5gospodina.lock` beside the snapshot. Avoid running `once` or `init` alongside a poller.

### systemd (Linux)

Clone the repository, configure `config/config.json` and save the unit at the indicated path. The service restarts ten seconds after a crash.

```bash
git clone https://github.com/Gribbirg/normocontrol-polling.git /opt/normocontrol-polling
```

```ini
# /etc/systemd/system/f5-gospodina.service
[Unit]
Description=F5 Gospodina — normocontrol polling
After=network-online.target
Wants=network-online.target

[Service]
WorkingDirectory=/opt/normocontrol-polling
ExecStart=/usr/bin/python3 /opt/normocontrol-polling/main.py run
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now f5-gospodina
journalctl -u f5-gospodina -f
```

### cron

For one poll per minute without a command listener, ensure runs do not overlap and the log is writable.

```cron
* * * * * cd /opt/normocontrol-polling && python3 main.py once >> /var/log/f5.log 2>&1
```

## Contributing

Read the [working agreements](AGENTS.md) and [contribution guide](CONTRIBUTING.md). Create a topic branch from `main` and open a pull request targeting `main`. Merge manually after review.

[Architecture](docs/architecture.md) · [Decisions](docs/decisions/README.md) · [Changelog](CHANGELOG.md)
