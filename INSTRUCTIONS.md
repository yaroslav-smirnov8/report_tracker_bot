# Instructions: Adding the Bot to a Group and Testing Features

## Prerequisites
- Configure the environment token: the `BOT_TOKEN` variable must be available to the process. The config reads `.env` if it exists.
- Do not store the token in the repository. If you use `.env`, make sure it is not committed and is listed in `.gitignore`. In PowerShell, you can set it temporarily for the current session:
  - `$env:BOT_TOKEN="TOKEN"`
- The database is accessible and initialized on startup: see [db.py](file:///g:/Progs/Portfolio%20English/rbot/app/core/db.py). Tables are created via `init_db()`. The connection string is read from `DB_URL` in `.env`.
- Start the bot: `python main.py`. Entry point — [main.py](file:///g:/Progs/Portfolio%20English/rbot/main.py).

## Database (MariaDB/MySQL)
- Example connection string for `.env`:
  - `DB_URL=mysql+pymysql://botuser:password@localhost/botdb`
- Creating the database and user:
  - `CREATE DATABASE botdb CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;`
  - `CREATE USER 'botuser'@'localhost' IDENTIFIED BY 'password';`
  - `GRANT ALL PRIVILEGES ON botdb.* TO 'botuser'@'localhost';`
  - `FLUSH PRIVILEGES;`
- An `auth_gssapi_client` error means the current user connects via the GSSAPI plugin. Fix:
  - Use a dedicated user with a password, as shown above.
  - Check the active plugin: `SELECT user, host, plugin FROM mysql.user;`

## Adding the Bot to a Group
- In @BotFather, disable Privacy Mode: `/setprivacy` → select the bot → `Disable`. Otherwise the bot will only see commands, not regular messages and hashtags.
- Add the bot to the target group chat.
- Permissions:
  - Minimum: "read" and "send" messages.
  - Admin rights are only needed for removing participants via the bot.

## Roles for Testing
- It is convenient to have 2 accounts:
  - Admin — tests the admin menu, settings, and participant removal.
  - Participant — submits reports with hashtags and tests personal messages from the bot.

## Commands
- `/start` — greeting
- `/help` — help reference
- `/menu` or `/buttons` — open the actions menu
- `/status` — current chat settings
- `/join` — register as a participant
- `/setstartdate YYYY-MM-DD` — set the course start date
- `/settimezone Europe/Moscow` — set the chat timezone
- `/remove USER_ID` — remove a participant by ID (admin only)

Command registration: [handlers.py: register_handlers](file:///g:/Progs/Portfolio%20English/rbot/app/handlers/handlers.py#L769-L812).

## Menus and Buttons
- Participant buttons: Report templates, My progress, Status, Today's deadlines, Next deadline, FAQ, Help.
- Admin buttons: Send report to DM, Set start date, Set timezone, Remove participant.
- Menu construction: [show_buttons](file:///g:/Progs/Portfolio%20English/rbot/app/handlers/handlers.py#L274-L327), handling: [button](file:///g:/Progs/Portfolio%20English/rbot/app/handlers/handlers.py#L329-L366).

## Course Setup
- Set the start date: `/setstartdate YYYY-MM-DD`.
- Set the timezone: `/settimezone Europe/Moscow`.
- Deadline texts: [build_today_deadlines_text](file:///g:/Progs/Portfolio%20English/rbot/app/handlers/handlers.py#L95-L132), [build_next_deadline_text](file:///g:/Progs/Portfolio%20English/rbot/app/handlers/handlers.py#L133-L160).

## Reports and Hashtags
- Daily: `#morningN`, `#eveningN` — where `N` is the day number from the start date.
- Weekly (Sundays): `#weekW` — where `W` is the week number (`ceil(N/7)`).
- Message and hashtag processing: [handle_message](file:///g:/Progs/Portfolio%20English/rbot/app/handlers/handlers.py#L652-L743).

## Step-by-Step Testing
- Private chat:
  - Send `/start`, `/help`, `/menu` — the bot should respond.
  - In the menu, click "My progress" — the bot will send your progress in a DM.
- Group:
  - Add the bot and disable Privacy Mode.
  - Run `/settimezone Europe/Moscow` and `/setstartdate YYYY-MM-DD`.
  - As a participant, post a message with `#morningN` or `#eveningN`; on Sundays — `#weekW`.
  - Verify:
    - Button responses for "Today's deadlines" and "Next deadline".
    - "Send report to DM" — the admin receives the Excel report in a DM.
    - Participant removal: `/remove USER_ID` or via the "Remove participant" menu.
  - Participant join/leave — the bot reacts to `new_chat_members` and `left_chat_member` events.

## Excel Report
- The admin clicks "Send report to DM" — the report is generated and sent to the admin's DM: see [excel_reports](file:///g:/Progs/Portfolio%20English/rbot/app/reports/excel_reports.py).

## Troubleshooting
- Bot does not respond to hashtags: make sure Privacy Mode is set to `Disable`.
- Deadlines look wrong: check the configured chat timezone.
- Hashtags in media: add hashtags to captions — the bot processes both text and captions.
- Logs: if the log file is not appearing, make sure logging is enabled and permitted by the system (see [config.py](file:///g:/Progs/Portfolio%20English/rbot/app/core/config.py)).

## Token Security
- Do not publish the token. Add `.env` to `.gitignore`.
- For local runs without `.env`, use an environment variable in the current session:
  - PowerShell (current session only): `$env:BOT_TOKEN="TOKEN"`
  - Persistent: via the Windows system environment variables settings.
