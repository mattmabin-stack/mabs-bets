# Mabbets

Five pretend picks a week, tracked to see how many come in. Paper bets only, no real money.

## What's on the page
- **Stats row:** weeks played, picks landed, singles and acca profit or loss
- **Upcoming matches:** tap a price to add it to your bet slip. Tap **More markets** for double chance, goals, both teams to score, win to nil, result and goals, and correct score
- **Jarvis's read** on every game: a lean, a confidence percentage and the reasons (form, injuries, key players)
- **Jarvis's Choice:** choose how many legs with − / +, tap **Create**, and Jarvis builds the acca from his best-rated picks, pulling each one out of the match cards. **Copy to my slip** backs them yourself
- **Profit & loss** button: opens the running profit chart in a pop-up

## Real bookmaker odds
1. Get a free key at https://the-odds-api.com (500 credits a month; each refresh costs 2)
2. On the page, tap **● Live odds**, paste the key and tap **Save**

A key is now built into the page (DEFAULT_ODDS_KEY in index.html), so it works on every device. Because this repo is public, anyone can see it: if credits start vanishing, make a new key on the-odds-api.com and swap it in. A key saved under Live odds on a device takes priority.
Match result and over/under 2.5 use the best real UK price (green dot); other markets are estimates worked out from those prices.
Prices are cached for 6 hours to save credits.

## Install it as a desktop app
Once it's live on GitHub Pages, open it in Chrome or Edge and click the install icon at the right of the address bar
(or menu → Install Mabbets). It opens in its own window with the Mabbets icon. On iPhone: Share → Add to Home Screen.

## Files
- `index.html`: the whole site
- `manifest.webmanifest` and `sw.js`: make it installable and let it open offline
- `icons/`: app icon (512, 192, maskable), Apple touch icon, favicons and the SVG master

## Put it online with GitHub Pages
1. Upload everything in this folder (keep the `icons` folder) to the `mabs-bets` repo
2. Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`
3. The site appears at `https://<your-username>.github.io/mabs-bets/`

## Each week
- Build a slip, name it and tap **Save slip**. After the games, tap each pick to mark it won or lost
- Changes save in that browser only. To keep them, tap **Edit → Export JSON** and paste the result over the
  `YOUR DATA` block in `index.html`, then commit
- Jarvis's picks and reads live in the `"jarvis"` part of that same block

18+. National Gambling Helpline: 0808 8020 133.
