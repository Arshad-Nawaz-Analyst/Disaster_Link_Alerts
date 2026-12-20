# Disaster-Link Alerts (starter)

## Run on Windows (PowerShell, inside this folder)

    pip install -r requirements.txt
    python -m streamlit run app.py

It works with no keys: alerts use preset messages and nothing is sent.

## Turn on AI and Telegram
Create a free key at console.groq.com/keys. Set these in the same window, then run the app again:

    $env:GROQ_API_KEY="your key"
    $env:TELEGRAM_BOT_TOKEN="token from @BotFather"
    $env:TELEGRAM_CHAT_ID="your chat id"

To find the chat ID, send your bot a message, open
`https://api.telegram.org/bot<TOKEN>/getUpdates` and copy `chat` > `id`.
Never commit keys to GitHub.

## Try this demo
1.Password of app at streamlit is : Areeba123
2. Enter an operator name in the sidebar.
3. Click **Next reading** and approve alerts as the level rises.
4. Turn off **Ground network** to switch to satellite.
5. At reading 5 the village gauge fails; the app warns you.
6. Continue until two calm readings produce the all clear.

Approved alerts can be downloaded as CAP 1.2 files (marked Exercise).
Decisions are saved in `audit_log.csv`.
