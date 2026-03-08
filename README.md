# AI-Powered Trading Signal Dashboard

This is a **web-based AI trading signal dashboard** for binary and cryptocurrency markets like Binance.  
It automatically analyzes market data and generates trading signals with accuracy percentages, candlestick charts, and Telegram notifications.

---

## **Features**

- Real-time **candlestick charts** using TradingView-style charts
- **Manual Generate Signal button**
- **Automatic signal generation every 1 minute** for selected pairs
- Shows **BUY / SELL / NEUTRAL** signals
- Displays **signal probability (%)**, **patterns**, **trade placement time**
- Sends **Telegram notifications** for new BUY/SELL signals
- Maintains **signal history** for last 5 signals
- Mobile-friendly and works in browser

---

## **Supported Pairs**

- BTCUSDT, ETHUSDT, BNBUSDT, XRPUSDT, LTCUSDT  
- EURUSDT, GBPUSDT, USDJPY, USDCAD, AUDUSD, XAUUSD, XAGUSD

---

## **Setup & Usage**

1. Open the repository in browser.  
2. Launch `index.html` on a web server or via **GitHub Pages / Netlify**.  
3. Enter your **Telegram bot token** and **chat ID** in `script.js`.  
4. Use the **Generate Signal button** to manually generate signals.  
5. Signals will also auto-refresh **every 1 minute**.

---

## **Telegram Bot Integration**

1. Create a Telegram bot using [BotFather](https://t.me/BotFather).  
2. Copy the **bot token** into `script.js`.  
3. Get your **chat ID** (send `/start` to your bot and check messages or use a bot like [userinfobot](https://t.me/useridbot)).  
4. Telegram alerts will be sent automatically for BUY/SELL signals.

---

## **Deployment**

- **GitHub Pages:**  
  1. Go to **Settings → Pages → Source → main branch → root folder → Save**  
  2. Visit the generated URL to access the live app

- **Netlify (Optional):**  
  1. Connect GitHub repository to [Netlify](https://www.netlify.com/)  
  2. Deploy as a static site → auto-updates with GitHub pushes

---

## **License**

This project is free to use for personal or educational purposes.
