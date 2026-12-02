# Telegram Auto Publisher

A fully automated, serverless Telegram channel auto-publisher. It uses **Python** and **GitHub Actions** to publish scheduled text, photo, and video posts to Telegram channels without needing any dedicated server or paid hosting.

---

## 📁 Project Structure

```yaml
├── .github/
│   └── workflows/
│       └── publisher.yml      # GitHub Actions schedule and automation
├── data/
│   ├── messages.json          # Scheduled messages configuration
│   └── state.json             # Execution state tracking to prevent duplicates
├── src/
│   ├── __init__.py            # Package exports
│   ├── config.py              # Environment configuration
│   ├── logger.py              # Logger with secret redaction
│   ├── message_manager.py     # Message validation and scheduling logic
│   └── publisher.py           # Telegram API client and publisher
├── main.py                    # Main CLI entrypoint
├── requirements.txt           # Python dependencies
├── .gitignore                 # Git ignore rules for sensitive files
└── README.md                  # Project documentation
```

---

## ⚙️ Configuration

### 1. GitHub Secrets Setup
Go to your GitHub repository **Settings** > **Secrets and variables** > **Actions** and add the following secrets:

| Secret Name | Description | Example |
| :--- | :--- | :--- |
| `BOT_TOKEN` | Telegram Bot API token from @BotFather | `1234567890:ABCdefGHIjklMNO...` |
| `CHANNEL_ID` | Target Telegram channel ID (comma-separated for multiple channels) | `-1001234567890,-1009876543210` |

### 2. Local Development (`.env`)
For local runs, create a `.env` file in the project root:

---

## 📝 Message Configuration (`data/messages.json`)

Add or update scheduled posts in `data/messages.json`:

```json
{
  "messages": [
    {
      "id": "msg_001",
      "time": "08:00",
      "type": "photo",
      "text": "🌅 <b>Good Morning!</b>",
      "image_url": "https://picsum.photos/1200/800",
      "enabled": true,
      "buttons": [
        {
          "text": "🔗 Visit Link",
          "url": "https://example.com"
        }
      ]
    },
    {
      "id": "msg_002",
      "time": "14:00",
      "type": "text",
      "text": "💡 <b>Afternoon Update!</b>",
      "enabled": true
    }
  ]
}
```

- `time`: Local time in 24-hour `HH:MM` format (configured via `TIMEZONE`, default `Asia/Dhaka`).
- `type`: `text`, `photo`, or `video`.
- `enabled`: Set to `true` to publish, or `false` to skip.
- `buttons`: Optional list of inline URL buttons.

---

## 🚀 Usage

Install dependencies:

```bash
pip install -r requirements.txt
```

Run commands:

```bash
# Verify bot credentials and channel permissions
python main.py --verify

# Simulate execution without sending messages
python main.py --dry-run

# Run scheduled publisher
python main.py

# Force publish a specific message ID
python main.py --force-id msg_001

# Force publish all enabled messages for today
python main.py --force-all
```

---

## ⏰ Schedule Configuration (`.github/workflows/publisher.yml`)

GitHub Actions cron schedules run in **UTC** (Bangladesh Standard Time is UTC+6):

```yaml
on:
  schedule:
    - cron: '5 4 * * *'    # 10:05 BST
    - cron: '30 10 * * *'  # 16:30 BST
    - cron: '5 13 * * *'   # 19:05 BST
```
