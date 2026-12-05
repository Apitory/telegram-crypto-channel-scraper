# Telegram Crypto Channel Scraper — News & Announcements

Monitor public Telegram crypto channels through the **no-login web preview** — no Telegram account, no login, no session strings, no proxy setup. Built for people who track the crypto cycle on Telegram: crypto researchers, trading-community analysts, token projects tracking competitors, and newsletter writers who need to know **what changed since yesterday**, not just download an archive once.

## The default crypto pack

The Actor ships prefilled with **10 public crypto channels**, every one verified at build time (2026-11-29) on two checks: the web preview is served, **and the channel is actually posting** (newest post no older than ~2 days — a monitor pack of dormant channels would be useless):

| Channel | Outlet | Language | Subscribers |
|---|---|---|---|
| `binance_announcements` | Binance Announcements | EN | 3.12M |
| `cointelegraph` | Cointelegraph | EN | 328K |
| `coinbureau` | Coin Bureau | EN | 114K |
| `forklog` | ForkLog | RU | 91.6K |
| `cryptodaily` | Crypto Daily | RU | 83.1K |
| `glassnode` | Glassnode (on-chain signals) | EN | 43.6K |
| `cryptobriefing` | Crypto Briefing | EN | 9.42K |
| `tokenmetrics` | Token Metrics — Alerts | EN | 8.89K |
| `cryptopotato` | CryptoPotato News (Official) | EN | 5.94K |
| `coinedition` | Coin Edition | EN | 2.37K |

Replace or extend the list with any public channels you track — exchange announcements, project channels, regional crypto wires.

**Why some famous names are NOT in the pack** (all checked at build time): CoinDesk, CoinMarketCap, CoinGecko, CryptoQuant, Decrypt, Bitcoin Magazine, CryptoNews, CryptoSlate, Altcoin Buzz, U.Today, Messari, BeInCrypto, AMBCrypto, Bitcoinist, CoinCu, CryptoPanic, Bitfinex, Kraken and OKX serve **no public web preview**, so no no-login tool can read them. Whale Alert's preview is **dormant since 2020**, NewsBTC's since June 2026, and Blockchain.com's since October 2026. And a few famous-looking usernames are **squatted or repurposed** — `theblock` is literally a "username for sale" page, `coinpedia` serves betting spam under a "Ceypto*" title, `thecryptobasic` was renamed to an unrelated channel, and `bybit` is a single-token promo with 2 posts. The pack above contains only channels whose identity and activity were verified from their actual posts.

## Monitoring workflow

1. **Schedule it.** Run the Actor on a schedule (e.g. hourly or daily) from the Apify Console.
2. **Set the rolling window.** Put yesterday's date in **Only posts since** — each run then returns only what is new since the last cycle. The per-channel cap (default 200) is a safety net, applied *after* counting.
3. **Read the statuses.** Every channel that could not be served comes back as a named status item (`itemType: "channel_status"`) — for a monitor, an exchange going silent or disabling its preview is itself a signal, and it is **never charged**.
4. **Rank by views.** Each post carries its view count at pull time, so you can sort a day's output by what actually travelled. Announcement posts (listings, delistings, maintenance windows) are the highest-signal items in this pack — filter by channel (`binance_announcements`) to watch them alone.

For a one-off archive backfill instead, clear the date window and set the cap to 0 — the walk goes back to post 1 of each channel.

## What you get per post

`channelUsername`, `channelTitle`, `subscribers`, `postId`, `postUrl`, `dateISO`, `text` (plain), `textHtml`, `views`, `forwards` (always `null` — the web preview does not display forward counts, and we never invent data), `mediaType` (photo / video / document / poll / none; media files themselves are not downloaded). A run summary (posts available vs returned per channel, pages fetched, failed requests) is stored in the Key-Value store under `OUTPUT` — never as a dataset item, so you are never charged for it.

## Pricing

Pay per event, 20% Apify margin included: **Actor Start $0.00005** per run (per GB of memory) + **$0.0015 per delivered post**. Status items are free. A daily run over the default pack typically delivers a few hundred posts — on the order of a dollar a day for a full 10-channel watch.

## Honest limits

- Only **public channels with the web preview enabled** can be read without a Telegram account. Preview-disabled channels (e.g. CoinDesk's, CoinMarketCap's) are reported as `preview_disabled` status items, free.
- Deleted posts are gone; post IDs have gaps by design.
- View counts are the values Telegram displays at pull time (parsed from its rounded display figure).
- This Actor reads **public channel posts only** — it cannot discover channels, search across channels, or read groups or member lists. For cross-channel keyword search, use a keyword-search Actor instead.
- **Pack decay:** crypto channels go dormant or disable previews (Whale Alert's preview froze in 2020). Re-probe the pack at each version build.

## Sample output

One real record from this Actor's verification run (2026-11-29, Coin Bureau's Fear & Greed alert; `textHtml` omitted here for brevity — it is included in the dataset):

```json
{
  "itemType": "post",
  "channelUsername": "coinbureau",
  "channelTitle": "Coin Bureau",
  "subscribers": 114000,
  "postId": 21154,
  "postUrl": "https://t.me/coinbureau/21154",
  "dateISO": "2026-11-29T07:16:24+00:00",
  "text": "🚨ALERT: Crypto Fear & Greed just hit 9 in “Extreme Fear”.\n\nThe last time fear ran this deep, $BTC gained 27.5% over the next 90 days.\n\n@Coinbureau",
  "mediaType": "photo",
  "fetchedAt": "2026-11-29T08:36:57.074Z",
  "views": 1380,
  "forwards": null
}
```

## Support

Questions, a channel you want added to the pack, or a field that came back empty? Contact: **support@apitory.com** — issues are answered publicly in the Actor's Issues tab whenever possible.

---

*If these crypto posts helped you track the market or power your research, please leave a short review — it helps other crypto researchers discover it.*

---

## More from Apitory

Same family, different cut:

- [Telegram Channel Scraper](https://github.com/Apitory/telegram-channel-scraper) — run it on Apify: https://apify.com/apitory/telegram-channel-scraper
- [Telegram News Monitor](https://github.com/Apitory/telegram-news-monitor) — run it on Apify: https://apify.com/apitory/telegram-news-monitor

- [Bluesky Scraper — Profiles, Posts, Followers & Search](https://github.com/Apitory/bluesky-data-api) — run it on Apify: https://apify.com/apitory/bluesky-data-api
- [Bluesky Lists Export — Members & Starter Packs](https://github.com/Apitory/bluesky-lists-export) — run it on Apify: https://apify.com/apitory/bluesky-lists-export
- [Bluesky Engagement Export — Likes & Reposts](https://github.com/Apitory/bluesky-engagement-export) — run it on Apify: https://apify.com/apitory/bluesky-engagement-export

- [Substack Posts Scraper — Export Any Publication's Posts](https://github.com/Apitory/substack-posts-scraper) — run it on Apify: https://apify.com/apitory/substack-posts-scraper

- [Substack Leaderboard Export — Top Publications by Category](https://github.com/Apitory/substack-leaderboard-export) — run it on Apify: https://apify.com/apitory/substack-leaderboard-export

- [Telegram Tech Channel Scraper — Tech & AI News](https://github.com/Apitory/telegram-tech-channel-scraper) — run it on Apify: https://apify.com/apitory/telegram-tech-channel-scraper

- [Telegram Finance Channel Scraper — Markets & Investing News](https://github.com/Apitory/telegram-finance-channel-scraper) — run it on Apify: https://apify.com/apitory/telegram-finance-channel-scraper

Full catalogue: https://apitory.com · All Actors: https://apify.com/apitory · All projects: https://github.com/Apitory
