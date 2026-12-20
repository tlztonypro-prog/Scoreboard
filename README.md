# Scoreboard

A very simple, big-number scoreboard for 2–4 players (Red, White, Blue, Yellow) with an optional stopwatch or countdown timer. Built for iPhone Pro Max as a home-screen web app (PWA). Also works on Android, including the Honor Magic V3 foldable. No typing needed.

## How to use

| Screen | What to do |
|---|---|
| Setup | Tap **2 / 3 / 4** players, then **None / Stopwatch / Countdown**. For a countdown, use **− / +** to set the minutes (1–120). Tap **Start Game**. |
| Game | Tap the **top half** of a colour to add 1, or the **bottom half** to take away 1. Several people can tap at the same time. |
| Timer | Tap the timer to **start or pause**, and **↺** to reset it. When the countdown ends it flashes red and beeps. |
| Menu ☰ | **End game & save** opens the results. **New game** keeps the current game under *Unfinished* (if any score isn't 0). **Reset scores to 0**. |
| Saboteur 🕵️ | Just for fun, from the ☰ menu during a game. While it's on: **White's −** adds 100 to White. **Red's −** adds 10 to Red. **Blue's −** takes a random 10–50 off Red. **Blue's +** held down adds 23 every half second until released. After every 60 seconds of play a **💣 bomb** appears somewhere on screen: it shows a **10-second countdown**. Tap it in time and it wipes one player's score to 0 (70% chance it's the leader). If nobody taps it, it fizzles out and nobody loses points. Nothing on the board shows Saboteur is on; tap it again in the menu to turn it off. It switches off by itself when the game ends. |
| Results | Players ranked by score; highest wins, and ties share the win. Tap a name to type it, or tap **Done** to keep the colour names. **Share image** opens the share menu (Save Image, WhatsApp…). |
| History | From the setup screen. Two lists, each keeping the last 10 games: **Finished** (view, rename, share) and **Unfinished** (resume or share). |

Scores, the timer and the game history are saved on the phone (no database or account needed), so closing the app or locking the screen doesn't lose the game. The screen stays awake during a game where iOS allows it.

## Install on iPhone (one time)

1. Open the app's URL in **Safari** (see "Hosting" below).
2. Tap **Share**, then **Add to Home Screen**, then **Add**.
3. Open it from the home-screen icon. It runs full screen and works offline.

## Install on Android (e.g. Honor Magic V3)

1. Open the app's URL in **Chrome**.
2. Tap **⋮** and then **Add to Home screen** (or **Install app**).
3. It works on both the cover screen and the unfolded inner screen. Scores shrink to fit, and the layout adjusts when you fold or unfold. On Android the countdown also vibrates when it ends.

## Hosting (GitHub Pages)

1. On GitHub, open the repo, then **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
3. After about a minute the app is at `https://<your-username>.github.io/Scoreboard/`.

> GitHub Pages on a **private** repo needs a paid GitHub plan. On the free plan, either make the repo public (the code holds no personal data) or use a free host such as Netlify or Cloudflare Pages connected to the repo.

## Why a web app and not a native app

| | Mobile web app (PWA) ✅ | Native iOS app |
|---|---|---|
| Cost | Free | Free to try, but the app expires every 7 days unless you pay $99/year for the Apple Developer Program |
| Tools | Any browser and editor | Needs a Mac with Xcode |
| Install | Safari → Add to Home Screen | Xcode sideload or TestFlight |
| Updates | Push to GitHub and it's live | Rebuild and reinstall |
| Feel | Full screen, home-screen icon, works offline | Full native |

For a personal, single-screen scoreboard, a PWA gives about 95% of the native experience at no cost and with very little upkeep.

## Development plan

1. **Decide the platform.** PWA. ✅
2. **MVP.** Setup screen (players, timer mode), score tiles with tap +1 / −1, stopwatch, countdown, reset, auto-save. ✅
3. **Make it installable.** Web app manifest, home-screen icon, offline service worker. ✅
4. **Test.** Checked at iPhone Pro Max size (430×932) in an emulated browser. ✅ Next: try it on the real phone.
5. **Publish.** Merge to `main`, turn on GitHub Pages, add it to the home screen.
6. **Saved games and sharing:** two history lists (Finished / Unfinished, last 10 each), resume unfinished games, player names at end of game, share the result as an image with the logo. ✅
7. **Logo:** 4 equal squares in the player colours, used as the app icon (black background on the home screen), the setup-screen title and the share-image corner. ✅
8. **Iterate from real use (optional ideas):** +5 / +10 quick buttons, undo last tap, flip a tile for a player sitting opposite, landscape layout.

## Files

- `index.html`: the whole app (HTML, CSS, JS in one file)
- `manifest.json`: home-screen app settings
- `sw.js`: offline cache (bump `VERSION` after changing any file)
- `icons/`: app icons, plus `logo.svg` (the logo mark with no background)
