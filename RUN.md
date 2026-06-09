## Running the Bot

### Requirements
- Python 3.x
- MySQL

### Python Dependencies
Install dependencies manually since there is no requirements file:

```bash
pip install python-telegram-bot==13.* apscheduler sqlalchemy pymysql pytz openpyxl
```

### Database
By default, the connection string in app/core/db.py is:

```
mysql+pymysql://root:123@localhost/botdb
```

Make sure the `botdb` database exists and is accessible, or change the connection string in [db.py](file:///g:/Progs/Portfolio%20English/rbot/app/core/db.py#L1-L6).

### Environment Variables
Set the bot token:

```bash
setx BOT_TOKEN "YOUR_TELEGRAM_BOT_TOKEN"
```

After setting the variable, restart the terminal.

### Launch
```bash
python main.py
```

On first run, tables are created automatically via SQLAlchemy.
