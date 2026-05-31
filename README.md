"""
ðŸ¥‡ Gold Telegram Bot â€” Cloud Edition
Optimized for Render.com / Railway / any cloud platform.

Commands:
  /start  â€” welcome
  /price  â€” gold price + BUY/SELL/HOLD signal
  /news   â€” latest gold news with sentiment
  /help   â€” show commands
"""
import os
import re
import logging
import requests
import feedparser
from telegram import Update
from telegram.constants import ParseMode
from telegram.ext import Application, CommandHandler

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(message)s"
)

TOKEN = os.environ.get("TELEGRAM_TOKEN")
if not TOKEN:
    raise RuntimeError("âŒ TELEGRAM_TOKEN environment variable not set!")


# â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€ Gold price
def get_gold_price():
    """Fetch gold price from Yahoo Finance (free, no API key)."""
    url = "https://query1.finance.yahoo.com/v8/finance/chart/GC=F?range=3mo&interval=1d"
    headers = {"User-Agent": "Mozilla/5.0"}
    r = requests.get(url, headers=headers, timeout=15)
    r.raise_for_status()
    data = r.json()["chart"]["result"][0]

    closes = [c for c in data["indicators"]["quote"][0]["close"] if c is not None]

    price = closes[-1]
    prev = closes[-2]
    change_pct = (price / prev - 1) * 100

    ma20 = sum(closes[-20:]) / 20 if len(closes) >= 20 else price
    ma50 = sum(closes[-50:]) / 50 if len(closes) >= 50 else price

    if price > ma20 > ma50:
        signal = "ðŸŸ¢ BUY"
        reason = "Price above 20-day & 50-day averages (uptrend)"
    elif price < ma20 < ma50:
        signal = "ðŸ”´ SELL"
        reason = "Price below 20-day & 50-day averages (downtrend)"
    else:
        signal = "âšª HOLD"
        reason = "Mixed signals â€” wait for clearer trend"

    return {
        "price": price, "change_pct": change_pct,
        "ma20": ma20, "ma50": ma50,
        "signal": signal, "reason": reason,
    }


# â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€ News
NEWS_URL = "https://news.google.com/rss/search?q=gold+price+XAUUSD&hl=en-US&gl=US&ceid=US:en"
POS = {'rally','surge','soar','jump','rise','gain','climb','bullish','strong','high','record','boost','demand'}
NEG = {'plunge','drop','fall','slump','decline','tumble','bearish','weak','low','crash','slide','loss','pressure'}


def fetch_news(limit=8):
    feed = feedparser.parse(NEWS_URL)
    return [{'title': e.get('title', '').strip(), 'link': e.get('link', '')}
            for e in feed.entries[:limit] if e.get('title')]


def score_text(text):
    words = re.findall(r'[a-z]+', text.lower())
    pos = sum(1 for w in words if w in POS)
    neg = sum(1 for w in words if w in NEG)
    return (pos - neg) / (pos + neg) if (pos + neg) > 0 else 0.0


# â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€ Bot commands
async def start(update: Update, _):
    msg = (
        "ðŸ¥‡ *Welcome to Gold AI Bot!*\n\n"
        "I track XAUUSD (Gold) and give you signals.\n\n"
        "*Commands:*\n"
        "/price â€” current gold price + BUY/SELL/HOLD\n"
        "/news â€” latest gold news with sentiment\n"
        "/help â€” show this message\n\n"
        "âš ï¸ _Educational use only. Not financial advice._"
    )
    await update.message.reply_text(msg, parse_mode=ParseMode.MARKDOWN)


async def help_cmd(update: Update, _):
    await start(update, _)


async def price_cmd(update: Update, _):
    await update.message.reply_text("â³ Checking gold price...")
    try:
        d = get_gold_price()
        arrow = "â–²" if d['change_pct'] >= 0 else "â–¼"
        msg = (
            f"{d['signal']}\n\n"
            f"ðŸ’° *Gold Price:* ${d['price']:,.2f}\n"
            f"{arrow} *Change:* {d['change_pct']:+.2f}%\n\n"
            f"ðŸ“Š 20-day avg: ${d['ma20']:,.2f}\n"
            f"ðŸ“Š 50-day avg: ${d['ma50']:,.2f}\n\n"
            f"ðŸ’¡ _{d['reason']}_"
        )
        await update.message.reply_text(msg, parse_mode=ParseMode.MARKDOWN)
    except Exception as e:
        await update.message.reply_text(f"âš ï¸ Error fetching price: {e}")


async def news_cmd(update: Update, _):
    await update.message.reply_text("â³ Fetching gold news...")
    try:
        items = fetch_news(limit=8)
        if not items:
            await update.message.reply_text("No news available right now.")
            return

        lines = ["ðŸ“° *Latest Gold News*\n"]
        total = 0
        for it in items:
            s = score_text(it['title'])
            total += s
            tag = "ðŸŸ¢" if s > 0.15 else "ðŸ”´" if s < -0.15 else "âšª"
            t = re.sub(r'([_*\[\]()])', r'\\\1', it['title'])
            lines.append(f"{tag} [{t}]({it['link']})")

        avg = total / len(items)
        mood = "ðŸŸ¢ BULLISH" if avg > 0.15 else "ðŸ”´ BEARISH" if avg < -0.15 else "âšª NEUTRAL"
        lines.append(f"\n*Overall mood:* {mood} ({avg:+.2f})")

        await update.message.reply_text(
            "\n\n".join(lines),
            parse_mode=ParseMode.MARKDOWN,
            disable_web_page_preview=True,
        )
    except Exception as e:
        await update.message.reply_text(f"âš ï¸ News error: {e}")


# â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€ Main
def main():
    app = Application.builder().token(TOKEN).build()
    app.add_handler(CommandHandler("start", start))
    app.add_handler(CommandHandler("help", help_cmd))
    app.add_handler(CommandHandler("price", price_cmd))
    app.add_handler(CommandHandler("news", news_cmd))

    logging.info("ðŸ¥‡ Gold bot starting...")
    app.run_polling(allowed_updates=Update.ALL_TYPES)


if __name__ == "__main__":
    main() tehsin0609TR
Goldy 
