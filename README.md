# Confluence S&R v2

**Binance Macro Confluence Structure Engine**: a TradingView indicator (Pine Script v6) that draws support and resistance only where several independent sources agree on a price.

![Confluence S&R v2 on INJ/USDT daily](screenshot.png)
*INJ/USDT, 1D on Binance. The thick red level just above price is a weekly-close confluence (`Count: 3 (1D, 1W, 14W)`); price is testing it from below.*

Most S&R tools draw a line at every swing high and low, which clutters the chart. This one waits for confluence: a level shows up only when swing pivots and higher-timeframe closes cluster at the same price.

## How it works

1. **Pivot sources.** Confirmed swing highs and lows are stored in a rolling pool. The body and wick of the same pivot candle count as *one* source, so a single candle can't inflate a level.
2. **Macro close sources.** Completed daily, weekly and monthly closes (defaults: 1/7/30/350 days, 1/3/14/21/144 weeks, 1/3/12/24 months) are pulled with `request.security`. Only *completed* higher-timeframe bars are used, so levels don't repaint on reload.
3. **Clustering.** All sources within a tolerance (default 1.25%) are grouped. A level's **count** is the number of *distinct* sources in its cluster.
4. **Drawing.** Only clusters at or above the minimum count are drawn, strongest first, up to a cap. Each label lists exactly what's in the level (e.g. `Count: 4 (Pivots x2, 30D, 14W)`).
5. **Breaks and alerts.** By default a level is removed only when a bar **closes** through it. A wick that touches and bounces keeps the level, since that's a successful retest. All levels broken on the same bar are combined into one alert at bar close.

## Reading the chart

| Color | Meaning |
|---|---|
| Red (thick) | Resistance that includes a weekly or monthly close |
| Orange | Resistance from pivots / daily closes |
| Green (thick) | Support that includes a weekly or monthly close |
| Yellow | Support from pivots / daily closes |

## Install

1. Open TradingView → **Pine Editor**
2. Paste the contents of [`confluence_sr_v2.pine`](confluence_sr_v2.pine)
3. Click **Add to chart**
4. For alerts: **Create alert** → condition **Any alert() function call**

## Key settings

![Indicator settings panel](settings.png)

| Setting | Default | What it does |
|---|---|---|
| S&R Zone Cluster Tolerance (%) | 1.25 | How close sources must be to merge into one level |
| Min Confluence Count To Draw | 2 | Distinct sources needed before a level is drawn |
| Max Levels On Chart | 24 | Cap on drawn levels (highest count wins) |
| Local Pivot Search Window | 10 | Bars on each side that define a swing pivot |
| Daily / Weekly / Monthly close offsets | see above | Which completed HTF closes to include |
| Level Removal Trigger | Close beyond | `Close beyond` keeps wick retests; `Touch` removes on any overlap |
| Draw Cluster Zone Boxes | off | Shades each cluster from its lowest to highest member |

## Built with

Pine Script v6 · TradingView
