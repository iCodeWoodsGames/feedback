# Mini Mart Rush — Privacy Policy

**Last updated:** 2026-12-20  
**Publisher:** iCodeWoodsGames (`icodewoods@gmail.com`)

## 1. Local & Portal Cloud Saves
Mini Mart Rush stores your game progress, audio settings, language selection, and accessibility preferences locally in your browser's storage and, when played on portals that provide cloud storage (CrazyGames), syncs that game save through the host portal's official SDK. Local saves remain on your device until you clear browser data or tap **Reset Save** in Settings.

## 2. Gameplay Analytics (Opt-Out)
On portals where analytics is enabled (**CrazyGames** and **itch.io**), Mini Mart Rush uses **GameAnalytics** (`api.gameanalytics.com`) to measure crash rates, session length, progression balance, and ad performance.
- **Data sent:** a randomly generated pseudonymous device UUID (`mmr_ga_uid_v1`, persisted in browser storage until you clear site data), coarse device type (`desktop` / `tablet` / `mobile`), platform/OS version and manufacturer metadata (standard GameAnalytics WebGL fields), game build version, session counters and timestamps, gameplay milestone/error counts, and the IP address seen by the GameAnalytics HTTP endpoint (used by GameAnalytics for coarse country aggregation; GameAnalytics retains truncated IPs for up to 30 days per §8 of its Privacy Notice).
- **Data NOT sent:** no name, email, account login, language profile, precise location, cross-site tracking cookies, or raw stack traces containing local user paths.
- **Legal basis & retention:** Processed on the basis of legitimate interest in maintaining game stability, balance, and crash diagnostics (GDPR Art. 6(1)(f)), subject to your right to opt out at any time. Aggregated analytics events are retained by GameAnalytics in accordance with the [GameAnalytics Privacy Policy](https://gameanalytics.com/privacy-policy/) (typically up to 12–24 months in aggregated form).
- **How to opt out:** open **⚙️ Settings → Gameplay Analytics (GameAnalytics)** in-game at any time to immediately stop all analytics requests.
- **Poki:** external GameAnalytics requests are permanently disabled on Poki builds.
- **Anonymous player funnel (Umami):** on CrazyGames, itch.io and Game Jolt the game also sends a few cookie-free milestone counts (game opened, tutorial finished, day 2 and day 3 reached, coming back on the next calendar day or a week later, a rewarded ad watched) with the portal name to the publisher's Umami Cloud website (`cloud.umami.is`). No cookie, stored ID, save data, name, email or language is sent. To count a return, the browser keeps only the date of the first visit and which returns it has counted; that date never leaves the device. The same in-game analytics switch, Do Not Track and Global Privacy Control turn it off, and it is never sent from the Y8 build. The in-game privacy text names Umami.
- **In-game feedback note (Umami):** on CrazyGames, itch.io, Game Jolt and the studio site the 🐞 Feedback dialog has an optional form. A note the player types is sent as one cookie-free `feedback` event to the same Umami website only when they press Send, with its kind (bug, idea or praise), the game version, language, screen size and portal; e-mail addresses and links in it are masked before sending. Nothing is sent from the Y8 or GamePix builds.
- **In-game feedback note (Playgama Bridge):** on Playgama (including the Playgama build on the studio site's main page) Playgama allows no outside request, so the same optional note is sent only when the player presses Send, as one `feedback` event through Playgama Bridge analytics to the publisher's Playgama console, with the same fields and the same masking.

## 3. Portal Advertising & Payments
Rewarded and interstitial ads are served strictly by the official SDK of the portal you play on (Playgama, GamePix, CrazyGames or Poki; on the studio site's main page, Playgama) under that portal's own privacy policy, and the in-game privacy sheet names that portal. The itch.io and Game Jolt builds show no ads.

## 4. Contact & Data Rights
For privacy questions, opt-out assistance, or data inquiries, contact `icodewoods@gmail.com` or open an issue at `https://github.com/iCodeWoodsGames/feedback/issues`.

