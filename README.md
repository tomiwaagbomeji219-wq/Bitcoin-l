# BTC Transparency Dashboard

A read-only transparency dashboard for public Bitcoin addresses.  
It displays the on-chain balance (UTXOs) of any public address and shows the estimated USD value using live BTC price data.

**Educational / transparency use only — do not solicit deposits or imply investment services.**

## Features

- Read-only on-chain balance (Blockstream API)
- Live BTC → USD price (CoinGecko)
- 7-day BTC price chart
- Auto-refresh every 60 seconds
- Dark mode toggle

## Local usage

1. Download or unzip the project.
2. Open `index.html` in a modern browser (no server required).
3. Change the address in the input or paste another public address and click **Check Balance**.

## Optional: serve with a local static server (recommended for Chart.js and CORS)
If you want to serve it locally:

```bash
# using Python 3
python -m http.server 8000
# then visit http://localhost:8000 in your browser
```

## How to create a GitHub repo and push (example)

```bash
git init
git add .
git commit -m "Initial commit — BTC Transparency Dashboard"
# Create a repo on GitHub (via website) named `btc-transparency-dashboard`
git remote add origin https://github.com/<your-username>/btc-transparency-dashboard.git
git branch -M main
git push -u origin main
```

## Notes & production suggestions

- Blockstream and CoinGecko are free public APIs with rate limits. For a production site, proxy requests through a backend and use authenticated APIs.
- Always include clear disclaimers. This project is read-only and educational.
