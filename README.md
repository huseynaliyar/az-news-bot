# Az News Bot (`Orijinal_News`)

A zero-cost, serverless automated Azerbaijani Telegram news channel and daily financial digest powered by GitHub Actions, RSS feeds, and AI curation.

Live channel: **Orijinal_News** (`@gundem_az_xeber_bot`)

## Features

- **16 Multi-Region RSS Feeds**: Aggregates real-time news across Azerbaijan, Turkey, World, Technology, Science, Gaming, and Finance with a 12-hour freshness filter.
- **AI Curation & Editorial Rewriting**: Translates, filters, and rewrites high-importance stories (`MIN_IMPORTANCE=8`) into concise, modern Azerbaijani with automatic LLM fallback from **Gemini** (`gemini-3.5-flash-lite`, `gemini-3.1-flash-lite`, `gemini-3.8-flash`) to **Groq** (`openai/gpt-oss-120b`, `qwen/qwen3.8-27b`, `openai/gpt-oss-20b`).
- **72-Hour Azerbaijani Deduplication**: Prevents duplicate and near-duplicate posts using Azerbaijani stopword filtering, stem-token normalization, topic-key matching, and Jaccard/overlap similarity checks across both published history and the pending queue.
- **Rich Media & Video Detection**: Automatically attaches article photos via RSS media tags or `og:image` fallback, and appends an inline `▶️ Videoya bax` button when YouTube embeds or HTML5 video streams (`.mp4`, `.m3u8`) are detected.
- **Smart Notification & Night Pause**: Completely pauses publishing between `00:00` and `08:00` Baku time (`UTC+4`) and sends `Elm` and `Maraqlı` posts silently during the day.
- **Resilient Telegram Delivery**: Retries transient failures, honors HTTP `429` `retry_after` limits, restricts photo-to-text fallback to HTTP `400` errors to prevent double posting, and persists state immediately after curation.
- **Daily Financial Digest Card**: Renders a `1080×1080` dark-mode PNG market summary card with full Azerbaijani glyph support (`Pillow`), unpins the previous digest, and pins the new card automatically.

## Architecture

The project runs 100% free on a public GitHub repository:

1. **Scheduling**: External triggers via [cron-job.org](https://cron-job.org/) invoke GitHub Actions `workflow_dispatch` webhooks on exact schedules, avoiding GitHub's native `schedule` cron delays.
2. **News Pipeline (`news_bot.yml`)**: Fetches feeds → filters unseen & fresh articles → curates via Gemini/Groq → deduplicates against `data/history.json` → publishes to Telegram → commits updated history back to the repo.
3. **Market Digest (`market_digest.yml`)**: Fetches exchange rates, commodities, indices, and crypto prices → generates a dark-mode PNG card → publishes and pins it in Telegram.

## Repository Structure

| File / Path | Description |
| :--- | :--- |
| `main.py` | Main pipeline orchestrator, night-pause gate, queue management, and state persistence |
| `rss_reader.py` | RSS/Atom fetcher with 12-hour age filter and RSS image extraction |
| `ai_processor.py` | AI curation prompt, importance scoring, and Gemini → Groq fallback logic |
| `memory.py` | 72-hour Azerbaijani near-duplicate detector and 14-day JSON history store |
| `telegram_poster.py` | Telegram Bot API delivery (`sendPhoto` / `sendMessage`), `og:image` & video detection, retry logic |
| `market_digest.py` | Daily financial data fetcher, `1080×1080` Pillow card renderer, and auto-pin publisher |
| `feeds.json` | Configuration for all 16 active RSS sources |
| `requirements.txt` | Python dependencies (`feedparser`, `requests`, `python-dotenv`, `Pillow`) |
| `data/history.json` | Persistent seen/published story log and pending queue |
| `.github/workflows/news_bot.yml` | GitHub Actions workflow for the news pipeline |
| `.github/workflows/market_digest.yml` | GitHub Actions workflow for the daily financial digest |

## News & Market Data Sources

### RSS Feeds (`feeds.json`)

| Region / Category | Sources |
| :--- | :--- |
| **Azerbaijan (`az`)** | Oxu.az, AzerNews, Google News AZ |
| **Turkey (`tr`)** | TRT Haber, NTV Gündem, NTV Dünya, CNN Türk, Google News TR |
| **World & Tech (`world`)** | BBC World, Al Jazeera, Google News World, TechCrunch, The Verge, ScienceDaily, IGN, CNBC World |

### Financial Digest Sources (`market_digest.py`)

- **Central Bank of Azerbaijan (`cbar.az`)**: Official daily XML rates (`USD`, `EUR`, `TRY`, `GBP`, `RUB`).
- **Yahoo Finance**: Brent Crude (`BZ=F`), Gold (`GC=F`), S&P 500 (`^GSPC`), and BIST 100 (`XU100.IS`).
- **CoinGecko API**: 24-hour prices and percentage changes for Bitcoin and Ethereum.

## Configuration

### GitHub Repository Secrets

Add the following secrets under **Settings → Secrets and variables → Actions**:

| Secret | Description |
| :--- | :--- |
| `GEMINI_API_KEY` | Primary Google Gemini API key |
| `GROQ_API_KEY` | Fallback Groq API key |
| `TELEGRAM_BOT_TOKEN` | Telegram bot token from `@BotFather` |
| `TELEGRAM_CHAT_ID` | Target channel username (e.g., `@Orijinal_News`) or numeric chat ID |

### Environment Variables

| Variable | Default | Description |
| :--- | :--- | :--- |
| `MAX_ITEMS_PER_FEED` | `10` | Maximum items read per RSS feed per run |
| `MAX_NEWS_AGE_HOURS` | `12` | Ignore RSS articles older than this window |
| `MAX_CURATE_PER_RUN` | `5` | Maximum stories curated per AI call |
| `MAX_POSTS_PER_RUN` | `1` | Maximum posts published per run |
| `MIN_IMPORTANCE` | `8` | Minimum AI importance score (`1–10`) required to publish |
| `URGENT_THRESHOLD` | `9` | Score threshold for urgent breaking news |
| `QUEUE_MAX_AGE_HOURS` | `8` | Maximum age for queued stories before expiry |
| `HISTORY_RETENTION_DAYS` | `14` | Days to retain published story records |
| `PAUSE_AT_NIGHT` | `true` | Pause all publishing between `00:00` and `08:00` Baku time (`UTC+4`) |
| `SILENT_NIGHT` | `true` | Disable notification sounds during night hours if night pause is off |
| `ONLY_VERIFIED` | `false` | Restrict publishing to multi-source verified stories only |
| `DRY_RUN` | `false` | Run the full pipeline without sending messages to Telegram |

## Local Development

```bash
git clone https://github.com/huseynaliyar/az-news-bot.git
cd az-news-bot
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Create a `.env` file in the project root with your API keys and test in dry-run mode:

```bash
DRY_RUN=true python -m src.main
```

To generate and test the daily financial digest locally:

```bash
python market_digest.py
```

## Exact Scheduling with `cron-job.org`

Both workflows expose `workflow_dispatch:` so they can be triggered via GitHub's REST API:

- **News Bot**: `POST https://api.github.com/repos/huseynaliyar/az-news-bot/actions/workflows/news_bot.yml/dispatches`
- **Market Digest**: `POST https://api.github.com/repos/huseynaliyar/az-news-bot/actions/workflows/market_digest.yml/dispatches`

Configure each job with:
- **Header**: `Authorization: Bearer <YOUR_GITHUB_PAT>`
- **Header**: `Accept: application/vnd.github+json`
- **Body**: `{"ref": "main"}`
- **Expected Response**: `204 No Content`
