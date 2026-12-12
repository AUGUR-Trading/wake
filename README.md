<p align="center"><img src="media/header.jpg" alt="A.U.G.U.R Wake: copy the biggest LP whales, or let Wake pick the pool" width="100%"></p>

<p align="center">
  <a href="https://augur-trade.com/app/?whales=1"><img src="https://img.shields.io/badge/open-Wake_in_the_app-33e2a0?style=for-the-badge&labelColor=0c0a13" alt="Open Wake"></a>
  <a href="https://augur-trade.com/app/?explore=1"><img src="https://img.shields.io/badge/browse-no_account_needed-2bc7e8?style=for-the-badge&labelColor=0c0a13" alt="Browse"></a>
  <a href="https://augur-trade.com/tg"><img src="https://img.shields.io/badge/telegram-🌊_Wake-29a9eb?style=for-the-badge&logo=telegram&labelColor=0c0a13" alt="Telegram"></a>
  <a href="https://github.com/AUGUR-Trading/augur"><img src="https://img.shields.io/badge/part_of-A.U.G.U.R-8b5cf6?style=for-the-badge&labelColor=0c0a13" alt="A.U.G.U.R"></a>
</p>

<p align="center"><b>Meteora DLMM</b> · <b>Copy mode</b>: whales in 2–6 s · <b>Auto mode</b>: Wake picks the pool · <b>Your TP, SL and limits</b> · <b>2% of wins only</b></p>

<br>

**Wake** puts SOL to work as liquidity on Meteora DLMM pools, from your own A.U.G.U.R wallet, with your size and your risk limits. It has **two modes**, and you switch between them with one tap:

- **🐋 Copy a whale.** Follow the biggest liquidity whales. When one opens a position, Wake opens the same one: same pool, same price range, same shape, at **your** size. When the whale exits, so do you.
- **⚡ Auto.** No whale needed. Wake scans the top 1,000 Meteora pools every 10 minutes, picks the steadiest well-paid SOL pool right now, places your SOL as a buy range just under the price, and exits on **your** take profit, stop loss or time limit.

<p align="center"><img src="media/modes.jpg" alt="Wake's two modes: Copy a whale and Auto" width="100%"></p>

> [!NOTE]
> Wake was called **Whale copy** until 12 December 2026. **Auto mode** arrived the same day and is in **early access**: it is opening to accounts in stages.

## 🐋 Copy a whale

<p align="center"><img src="media/screens.jpg" alt="Wake: Discover and whale detail" width="80%"></p>

### How copying works

<p align="center"><img src="media/flow.jpg" alt="Pick whales, whale opens, Wake copies, exit" width="100%"></p>

1. **Pick whales.** Discover ranks whales by **what copying them actually returned, after costs**. The default view shows only whales copiers are profiting on right now.
2. **The whale opens.** A whale you follow opens a new DLMM position with real size (2 SOL or more; smaller deposits are usually tests).
3. **Wake copies.** The token is checked first, the copy is simulated before it's sent, and most copies land **2–6 seconds** after the whale.
4. **Exit.** Your copy closes when the whale fully exits, at your stop loss, or when you tap Close. Liquidity is withdrawn, fees are claimed, rent comes back, and only the tokens that copy returned are sold back to SOL.

### Why "what copiers got" and not "what the whale made"

We measured it: across 62 whales, the rank correlation between a whale's own return and its copiers' return was **+0.01**, effectively zero. Of 54 whales that made money themselves, only 16 made their copiers money. A whale enters first, at its own size, and can afford churn a copier pays for.

So Wake ranks on **measured copy results** and labels everything else clearly:

| Tag | Meaning |
|---|---|
| **Making money** | 30-day copies returned 0.6%+ per copy over 20+ copies, still active this week |
| **Hot** | 7-day copies returned 1%+ per copy over 8+ copies |
| **Consistent** | 60%+ win rate over 20+ copies, few deep losses |
| **Proven** | 40+ copies all time |
| **Cooling off** | The last 7 days are less than half the 30-day return |
| **Big losses** / **Losing 30d** | Shown, never hidden |
| **Not measured yet** | Nobody has copied it, so there is no copy record |

Whale books show **SOL pairs only**, split into SOL that actually came back and tokens valued at withdrawal, because a wallet's lifetime "P&L" on most dashboards mixes in USDC pools and token value at the moment of withdrawal.

### Your copies, in full view

- **Who you're copying:** each whale's own track record next to **your** result from copying it.
- **Every open copy, live:** what went in, what it's worth now, LP fees earned (with a rough "% of your stake per hour"), how much is SOL vs token right now, and the rent you get back on close.
- **History:** every closed copy, why it closed (whale exited, stop loss, you closed), any fee, and a link to the transaction.
- Every number comes from **that copy's own transactions on chain**, never from your wallet balance, so a snipe landing at the same time can never be counted as copy profit.

## ⚡ Auto mode

<p align="center"><img src="media/auto-flow.jpg" alt="Wake Auto: scan, pick, place, exit" width="100%"></p>

1. **Scan.** Every 10 minutes Wake reads the top 1,000 Meteora DLMM pools by volume.
2. **Pick.** It keeps SOL pools that are **old** (months, not days), **calm** over the last hours, **steady** over the last day and **busy** enough to pay real fees. Stablecoins, staked-SOL tokens and majors are left out, and so is any token with risky settings (freeze authority, permanent delegate, transfer hooks). What's left is ranked by **fees paid per day relative to pool size**.
3. **Place.** When you have a free slot, Wake puts your size into the top pick you don't already hold, as a **buy range just under the price** (heaviest near the price). As the price dips through it your SOL buys the token step by step and earns fees; as it rises the token sells back into SOL.
4. **Exit.** Each position closes the first time it hits **your take profit**, **your stop loss** or **your time limit**, whichever comes first. Fees earned count toward the take profit. Liquidity is withdrawn, fees are claimed, the token part is sold back to SOL and the position rent comes back to your wallet.

<p align="center"><img src="media/auto-screens.jpg" alt="Wake Auto: Picks, an Auto position and Setup" width="100%"></p>

### What you see

- **Picks:** the live ranking: fees per day, a calm meter, 24h move, pool age, size and volume, with a chart for every token. The #1 pick is highlighted, and pools you're already in are marked.
- **Every Auto position, live:** the range with a **now** marker, how much is still SOL and how much is token, a meter from your stop to your take profit, a countdown to the time limit, fees earned and the rent you get back.
- **History:** every closed position and why it closed (take profit, stop loss, time limit, you closed).

### Auto settings

| Setting | Range | Default |
|---|---|---|
| Take profit | +1 – 100% | +5% |
| Stop loss | 5 – 90% | 25% |
| Max hold | 1 – 72 hours | 24 h |
| Range width | Tight (10 steps) · Balanced (20) · Wide (35) | Balanced |
| Size per position | 0.1 – 5 SOL | |
| Max open positions | 1 – 5 | |
| Daily loss limit | 0.1 – 25 SOL | |

One position per pool and per token at a time, and a pool isn't re-entered for 6 hours after closing.

### Where Auto comes from

Auto is built on our own research: a simulation of **4.75 million** liquidity positions over 30 days across **233** busy Meteora SOL pools, with exact bin maths and real costs. The honest result: **across all pools, providing liquidity lost money on average**, whatever the shape or hold time. One narrow setup (old, calm pools with a buy-side range held about a day) held up on the days the model never saw. Auto is that setup, with your exits on top. It is **not proven on live trades yet**, which is why it is opening in stages.

## Switching modes

- One switch at the top of Wake. Switching **pauses** the new mode until you press **Start**, so nothing trades by surprise.
- Positions already open are never closed by a switch: copies keep following their whale, Auto positions keep their own exits.
- Auto has its own risk notice, separate from copying.

## Your risk limits (both modes)

| Setting | Range |
|---|---|
| Size per copy / position | 0.1 – 5 SOL |
| Stop loss | 5 – 90% |
| Take profit (Auto) | 1 – 100% |
| Max hold (Auto) | 1 – 72 h |
| Max open | 1 – 5 |
| Daily loss limit | 0.1 – 25 SOL |
| Whales followed (Copy) | up to 10 |

Pausing stops new positions; anything already open keeps being managed until its exit.

## Everywhere you trade

<p align="center"><img src="media/pro.jpg" alt="Wake in A.U.G.U.R Pro" width="100%"></p>

- **App:** Home card, or More → **Wake** ([augur-trade.com/app](https://augur-trade.com/app/?whales=1))
- **Pro desktop:** Automation → **Wake** ([augur-trade.com/pro](https://augur-trade.com/pro))
- **Telegram bot:** Home → **🌊 Wake** ([@TradeWithAUGUR_bot](https://augur-trade.com/tg))

One account, one wallet, the same positions on every screen. Auto mode starts in the app.

## Pricing

**2% of the profit on each winning copy or Auto position**, sent when it closes. **Nothing** on losing or break-even ones, and no fee unless the profit was confirmed from that position's own transactions. Network fees and position rent (about 0.03–0.06 SOL per open position, returned on close) are paid by your wallet as usual.

## Risks, plainly

- **Most LP whale copying loses money.** Wake is built to show you which whales are worth copying, and that is usually very few.
- Liquidity positions lose value fast when a token dumps (impermanent loss), and fees often don't make up for it.
- Copies open seconds after the whale, at a different size, so your result differs from theirs.
- A stop loss limits losses but can't guarantee the exit price in a crash or a thin pool.
- Whales go cold, sometimes within days. Re-check who you follow.
- **Auto** picks pools by a rule from past data. Past fees and calm don't guarantee future ones, and a pool can turn volatile right after you enter. Selling the token part on exit costs swap fees.

## Learn more

- **[Full Wake guide](https://github.com/AUGUR-Trading/augur/blob/main/docs/features/wake.md)**: every view, tag, number and setting explained
- **[A.U.G.U.R](https://github.com/AUGUR-Trading/augur)**: the whole platform
- **[augur-trade.com](https://augur-trade.com)** · [Telegram community](https://t.me/AUGUR_Trade) · [X @AUGURtrading](https://x.com/AUGURtrading)

<br>

<p align="center"><sub>Past results don't guarantee future results. Nothing here is financial advice.<br>© A.U.G.U.R. All rights reserved. See <a href="LICENSE">LICENSE</a>. No source code is published here.</sub></p>
