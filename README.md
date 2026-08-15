# Onchain News — stream overlays

Four OBS overlays for the daily Solana rundown: a ticker, a leaderboard, a coin card and a lower third. All four read the same data as the daily site, so nothing is designed by hand before a stream and the two can never disagree.

**Open `index.html` to see all four running on a real day's data**, over a placeholder scene. No install, no build step, no account.

## The four looks

| Mode | What it is |
| --- | --- |
| `overlay.html?mode=ticker` | Bottom strip of the day's runners. Safe to leave up all stream |
| `overlay.html?mode=board&max=8` | The leaderboard as a panel, biggest run first |
| `overlay.html?mode=card` | One coin, large: contract, QR, market cap, 1h move, flags, wallets |
| `overlay.html?mode=lower3` | A slim bar for while you talk about one name |

Extra options: `&coin=WOFL` pins a coin, `&rotate=8` cycles every 8 seconds, `&side=left` moves the panel, `&max=6` sets board rows, `&sort=kol` orders by tracked-wallet interest, `&refresh=30` sets the live price interval.

## Choosing what is on screen

Add `control.html` as a **Custom Browser Dock** (View → Docks → Custom Browser Docks). It lists the day's coins; click one and it is on screen. Prev, next, random, a 10-second auto-cycle, and a hide that clears every overlay at once without touching your scene.

Docks and browser sources share one origin inside OBS, so the dock writes the state and the overlays read it. No server, no account, no latency, and it keeps working with the internet down.

## Your two scenes

| Scene | Where the panel goes | Source |
| --- | --- | --- |
| Camera | You are centre-right, so it goes left onto the wall | `overlay.html?mode=card&at=tl` |
| Trading | The terminal fills the frame, so it tucks into a corner for the segment | `overlay.html?mode=card&at=br` |

The ticker suits either, since it sits along the very bottom.

## Adding it to OBS

1. **Sources → + → Browser**
2. Paste the URL
3. Set **Width** and **Height** to your canvas size (1920 × 1080, or 2560 × 1440)
4. Tick **Shutdown source when not visible** and **Refresh browser when scene becomes active**

Add one Browser Source per look and show or hide them like any other source. Scene switching is the control — there is no companion app and nothing to log into.

The page background is transparent, so OBS composites only the panel over the scene. Every mode was checked over a checkerboard to confirm nothing paints over the rest of the frame.

## How it stays current

The overlay is sized from one variable tied to the viewport width, so a single build reads correctly at 1080p, 1440p or a cropped source without a separate layout per canvas.

The full pipeline runs once a day: discovery, safety, holder counts, tracked-wallet flow. Those are expensive and do not change minute to minute. Prices do, so the overlay refreshes just the numbers for the coins it is showing every thirty seconds while it is on air, straight from Dexscreener. A number does not go stale on camera because the morning run was hours ago.

If a refresh fails, the last good numbers stay on screen. A network blip never blanks an overlay that is already live.

## What reaches the screen

Coins are filtered before they get here, so there is nothing to walk back live. Removed outright: bundled supply, wash-traded pools, tokens RugCheck has already marked rugged, coins with almost no holders, and pumps whose volume died hours ago.

What survives carries its problems on the row — fading, thin liquidity, elevated concentration, a reused ticker — because telling chat what is wrong with a runner is worth more than only showing green numbers.

The QR opens the coin in a trading app instead of asking anyone to copy a contract address off a video.

## Sample data

`data/latest.json` is one real day, included so the demo works offline. In production the same file is written by the daily run and published with the site, and the overlay picks it up automatically.
