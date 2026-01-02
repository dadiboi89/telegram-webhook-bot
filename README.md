# Python Telegram Bot v20 Webhook (Render-ready)

## Features

- FastAPI-based webhook server
- /start command handler
- Ready for deployment on Render

## Setup

1. **Create a new Web Service on Render**
2. **Add environment variables:**
   - `BOT_TOKEN`: Your Telegram bot token
   - `WEBHOOK_URL`: Your Render HTTPS URL (e.g., https://your-app.onrender.com)
3. **Deploy**

## Local Development

```bash
pip install -r requirements.txt
export BOT_TOKEN=your_token
export WEBHOOK_URL=https://localhost:10000
uvicorn main:app --reload --port 10000
```

## Notes

- The webhook endpoint is `/webhook`.
- Make sure your Render service uses HTTPS.
- On first run, the bot sets the webhook automatically.
