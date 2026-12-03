# Automated Azerbaijan, Turkey, and World News Bot (RSS → AI → Telegram)

This system is a **completely free** automated news bot:
- Reads **Azerbaijan** (`Oxu.az`, `AzerNews`, `Day.az`, `Google News AZ`), **Turkey** (`TRT Haber`, `NTV Gündem`, `NTV Dünya`, `CNN Türk`, `Google News TR`), and **World** (`BBC World`, `Al Jazeera`, `Google News World`) RSS feeds.
- Even if 10-15 different sites report the same event, AI (using free **Gemini** or **Groq** APIs) **merges them into a single news item**, generates a fluent summary in Azerbaijani, and assigns a verification status (`✅ Verified` / `⚠️ Single Source`).
- Thanks to **multi-day memory (`data/history.json`)**, it automatically blocks duplicate news from reappearing for up to 3 days (only posting major new developments with a `🔄 Update` tag).
- Automatically publishes the processed news to your **Telegram** channel or group.

---

## Free Server Options: GitHub Actions vs. PythonAnywhere

| Platform | Pricing | Limits | RSS Source Access | Recommendation |
| :--- | :--- | :--- | :--- | :--- |
| **GitHub Actions** | **$0 (no credit card required)** | Public repo: **Unlimited**, Private repo: **2,000 minutes/month** (more than enough for a 30-min interval) | **Unrestricted** (works with all AZ, TR, and global sites) | **Best choice (pre-configured)** |
| **PythonAnywhere** | $0 (Beginner plan) | Only **1 scheduled task** per day | **Restricted (whitelist)** — many AZ/TR RSS feeds may be blocked on the free tier | Only for daily runs and whitelisted sites |

---

## 5-Minute Setup (GitHub Actions — 100% Free)

### 1. Create a Telegram Bot
1. Message **@BotFather** on Telegram: `/newbot`
2. Choose a name and username for your bot, and save the provided **`TELEGRAM_BOT_TOKEN`**.
3. Add the bot to your Telegram channel as an **Admin** (with permission to post messages).
4. Note down the channel's username (e.g., `@my_news_channel`) or private channel ID (`-100...`).

### 2. Get a Free AI API Key (No credit card required)
Get at least one (if you add both, the system automatically falls back to the other if rate limits are reached):
- **Google Gemini (Recommended):** [Google AI Studio](https://aistudio.google.com/apikey) → *Create API Key* (`gemini-3.5-flash-lite` provides 500 requests per day on the free tier).
- **Groq (Primary or Backup):** [Groq Console](https://console.groq.com/keys) → *Create API Key* (`llama-3.3-70b-versatile` is free and incredibly fast).

### 3. Upload to GitHub and Automate
1. Create a new repository on GitHub (Public or Private) and upload all files from this directory into it.
2. Navigate to **Settings → Secrets and variables → Actions → New repository secret** and add the following:
   - `TELEGRAM_BOT_TOKEN`
   - `TELEGRAM_CHAT_ID`
   - `GEMINI_API_KEY` (and/or `GROQ_API_KEY`)
3. Go to the **Actions** tab → **Automated News Bot** → Click **Run workflow** to run the initial test.
4. From then on, the bot will run automatically **every 30 minutes** and update its `data/history.json` memory file on its own!

---

## Running on PythonAnywhere
1. Upload the files to PythonAnywhere and install the required dependencies in a Bash console:
   ```bash
   pip install --user -r requirements.txt
   ```
2. Copy `.env.example` to `.env` and insert your API keys.
3. Add a daily task under the **Tasks** tab:
   ```bash
   cd ~/az-news-bot && python3 -m src.main
   ```
*(Note: Because PythonAnywhere's free plan restricts external outbound access via a whitelist, some local or Turkish RSS feeds might not work. GitHub Actions is much more reliable for this reason.)*

---

## Customization
- **Add new sources:** Simply add or remove RSS links in the `feeds.json` file.
- **Post verified news only:** Set `ONLY_VERIFIED` to `true` in GitHub under **Settings → Secrets and variables → Actions → Variables**.
- **Change execution frequency:** Modify the `cron: "*/30 * * * *"` line in the `.github/workflows/news_bot.yml` file (e.g., change to `"0 * * * *"` for hourly execution).
