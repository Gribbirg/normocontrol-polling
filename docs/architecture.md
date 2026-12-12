# normocontrol-polling architecture

[main.py](../main.py) adds `src/` to the import path and calls [polling.main](../src/polling.py). The process needs Python 3 with Unix `fcntl`, writable configuration and state directories, and HTTPS access to Google Sheets and the Telegram Bot API. All dependencies are in the standard library.

## Process lifetime

The default `run` mode starts `sheet_loop` in a daemon thread and runs `bot_loop` in the foreground. They share a Telegram client created at startup. Subscription edits take effect on the next configuration read. Restart to change the client token.

Both `run` and the command-only `bot` mode hold a nonblocking exclusive `flock` beside `STATE_PATH`. This prevents competing update consumers sharing that lock file. Separate deployments must coordinate use of the token. The single-pass commands bypass the lock. Avoid concurrent snapshot writers.

## From workbook to report

1. `poll_once` calls [xlsx.fetch_xlsx](../src/xlsx.py) with the configured spreadsheet ID. The XLSX export preserves manual fills. The parser reads ZIP entries, shared strings, worksheet XML and style-to-fill mappings. Explicit green RGB values and a color heuristic normalize shades to one green label.
2. `parse_workbook` scores tabs by occurrences of subscribed group codes and `sheet.tab_match`. The first highest score wins. Without markers it takes the first nonempty tab. Configuration requires `sheet.gid`, but tab selection uses content.
3. Each header with `№` in A and a `ФИО` prefix in B starts a block. Numbered rows inherit the last group in C within the block. The snapshot key combines group and full name. Duplicate keys overwrite earlier rows. Only D–I contribute tracked cells (`MAX_TRACK_COL = 8`, zero-based). Each populated cell maps its header to text `v` and fill label `c`. A fill alone counts.
4. [diff.py](../src/diff.py) compares both fields across the union of old and new columns for each current row. Legacy string values have an empty fill. Clearing a cell is detectable. Removing a whole row produces no event. A column filter applies before matching either a group or a student substring. Empty target lists accept all rows.
5. [report.py](../src/report.py) groups changes by student and prefers username mentions. With attachments enabled, reports up to 1,000 characters become captions. Longer reports go as text chunks followed by the workbook. Filters affect report text only. [telegram.py](../src/telegram.py) uses `urllib` for Bot API requests and multipart document uploads.

## State and delivery

[config.py](../src/config.py) resolves `CONFIG_PATH` and `STATE_PATH` to `config/config.json` and `config/state.json` by default. Command edits use raw JSON so the runtime `TG_BOT_TOKEN` override stays out of saved configuration. Both files use temporary writes and atomic replacement. Keep temporary files private too.

State contains `snapshot` and `updated`. Missing, unreadable or malformed state, or an empty prior snapshot, triggers silent seeding. The `init` command removes existing state before polling. A normal pass saves after routing, even when no subscription matches. Telegram responses with `ok=false` are logged and can still be followed by a state write. Conversely, an interruption after sending but before saving can cause a repeat notification.

## Commands and statistics

The listener skips pending updates on startup, then long-polls `getUpdates`. [CommandHandler](../src/commands.py) checks chat access, with separate handling for `/pwd` and registration via `/start`. Subscription commands target the first matching chat ID. Removing a listener leaves outbound delivery intact.

[stats.py](../src/stats.py) fetches a fresh workbook for `/stats` using `sheet.markers` and the same column limit. It identifies categories by header keywords. A green fill in the notes column means compliance passed, while its text supplies the note. Statistics never advance polling state.

## Verification

Follow the [manual check](../README.md#run-and-verify) with isolated data. Also clear a tracked cell, verify that a disallowed column stays silent, and check that `/pwd` works while `/help` is ignored in an unlisted chat with both access flags off. The CLI `test` command sends real messages to every subscription.

Record design changes and trade-offs in the [decision log](decisions/README.md).
