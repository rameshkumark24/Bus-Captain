# Bus Captain — Product Definition (IDEA.md)

> **Status:** agreed with the owner on 2026-11-23. **Since 2026-11-24, [PRD.md](PRD.md) is the source of truth;** this file is the background it was built from. Read it for evidence, not for decisions; where they disagree, PRD.md wins.
> **Research:** risks, legal and store findings are in [RESEARCH.md](RESEARCH.md); competitors and the USP are in [COMPETITORS.md](COMPETITORS.md). The research rules P-1…P-14 (approved 2026-11-23) and the USP rules U-1…U-6 (approved 2026-11-24) are listed at the end of this file under "Rules adopted from research and the USP". The **Hardening decisions** (2026-11-24, the last section) changed the feature list, screens, D3, v1 and the build cost in place; their IDs (H-, B-, DT-, E-, AR-) appear where they apply.
> **Legal status:** nothing found blocks launch. Professional advice is still needed **before ads (v1.1)** and **before in-app purchases (v1.2)** — see RESEARCH.md L-16. v1 needs none.

**Labels:** **[F]** FACT — the owner said or decided it · **[A]** ASSUMPTION — inferred; correct it if wrong · **[Q]** OPEN QUESTION — nobody knows yet.

| | |
|---|---|
| Name | **Bus Captain** [F] — renamed from "Bus Mudhalali" on 2026-11-23. "Captain" = the driver, as in Indian mobility apps (Rapido Captain) [F]. Tamil display name பஸ் கேப்டன் [A] |
| Name check | 2026-11-23, Google Play India search: no *game* titled "Bus Captain". One bus-staff app is titled "Bus Captain-Yolobus" (1K+). "Captain" is the standard word for drivers in Indian mobility apps (Rapido Captain 50M+, Captain by Cityflo). IP India trademark search not yet done [Q — owner] (RESEARCH.md L-14) |
| Platform | Android phones, Google Play only [F]. No iOS [A] |
| Engine | libGDX (Java) [F] |
| Repo | https://github.com/rameshkumark24/Bus-Captain [F] — public since 2026-11-23 |
| Package name | **`io.github.rameshkumark24.busgame`** [F] (approved 2026-11-23). Neutral, so a rename costs nothing. Permanent from the first Play Console upload |
| Distribution | **India only at launch** [F] (P-1). Other countries only after a legal check of each |

---

## 0. Reality check (read before planning money)

- **Money** [A]: Indian idle-game players earn roughly ₹0.4–0.9 per daily player per day (ads + small purchases). ₹10,000/month ≈ 400–800 daily players ≈ 2,000–4,500 *new* installs **every month**, with no marketing budget. ₹1 lakh/month is ten times that. Replace these guesses with real AdMob numbers after v1.1.
- **Scope** [A]: the full plan (M0–M6 below) is roughly 4–6 months of part-time work. The v1 cut in §8 takes about 10 weeks of building at 10 h a week, plus the 14-day closed test.
- **Nothing found that stops the product** (see RESEARCH.md). The biggest risks are discovery, Tamil text rendering, and the Indian under-18 rules for ads.

---

## Original brief (owner's spec, condensed) [F]

**Pitch:** start with one old town bus in Coimbatore. Run routes, buy buses, hire drivers and conductors, paint your own bus colours, grow into the biggest bus company in Tamil Nadu. Money keeps flowing while you're offline.
**Core feeling:** watching buses fill up, depart, return and pay out, then reinvesting and seeing everything get faster and bigger.

**Originality and legal rules:**
- Fictional bus companies and manufacturers only. No real names, logos or badges (no TNSTC, SETC, KSRTC, Ashok Leyland, Tata, Volvo, BharatBenz…).
- City and town names are fine.
- No real celebrities, film songs, film melodies or religious imagery on buses.
- In-game cash uses a **coin icon, never ₹**. No real-money mechanics, no loot boxes.

**Hard constraints:**
- Zero cost, no server, no paid assets or services, fully playable offline.
- Assets: CC0 (e.g., Kenney) or shapes drawn in code; OFL fonts (Noto Sans Tamil); sounds from jsfxr/CC0; horn tunes are original synths; keep CREDITS.md.
- Smooth on 2–3 GB RAM phones; 30 fps on idle screens; AAB under ~40 MB.
- UI in English and Tamil, with a language switch.

**Quality bar:**
- First bus departs and pays out within **10 seconds**; one-line hints only.
- Numbers never overflow or go negative.
- Offline earnings stay correct across time-zone and clock changes; backward clock jumps are rejected.
- Unit tests cover economy formulas, offline earnings, prestige maths, save/load, and save migration between versions.

**Working style:** milestone by milestone. After each one, stop, say exactly what to test on the phone, list known issues, and wait for "go".

**Milestones as originally specified** (the build order to v1 is in §8):
- **M0 — setup and risk checks.**
  - Reuse proven parts of the old idle repo `rameshkumark24/App` without modifying it. The repo is not accessible, so we build fresh unless the owner provides it [Q].
  - Tamil text spike, tested on கொ, கோ, கௌ, க்ஷ, ஸ்ரீ and "பேருந்து நிலையம்", with screenshots.
- **M1 — core loop, one depot in Coimbatore.**
  - Bays, a passenger queue, boarding count-up, departure, an animated route strip, return, coin burst and sound.
  - 3 town routes, each with fare, trip time, time-of-day demand and capacity. Revenue = min(waiting, capacity) × fare.
  - Upgrades: seats, engine, boarding (conductor), depot bays, maintenance. A breakdown is a short delay, never lost progress.
  - Offline earnings capped at 4 h, extendable.
  - All economy numbers in JSON, plus a headless desktop balance simulator that prints a timeline.
  - Targets: 2nd bus ~2 min · 1st new route ~5 min · next city ~30–60 min · first prestige ~day 3.
- **M2 — Tamil Nadu expansion.**
  - A map of 12 cities (Coimbatore, Tiruppur, Erode, Salem, Madurai, Trichy, Thanjavur, Tirunelveli, Chennai, Kanyakumari, Vellore, Ooty) with ~30 routes.
  - Route tiers: town → mofussil (intercity) → express → night sleeper/AC. Ooty ghat route: slower, with a bonus fare.
  - 15 fictional bus models; managers automate dispatch per city.
- **M3 — livery painter (the signature feature).**
  - Buses built from layered masks (body, stripes, roof, window frame, bumper), tinted at runtime.
  - Palettes; stripe, wave and kolam-style patterns; company name board (Tamil or English); fictional number plate; destination board; horn picker.
  - Liveries saved as small JSON, applied per bus or company-wide.
  - "Share my bus" card via the Android share sheet.
- **M4 — reasons to come back.**
  - Events: Pongal and Deepavali rush, monsoon week, temple-festival crowds. **Changed 2026-11-24 (H-4):** event art shows crowds and decorations, never deities or temples; no remote events file.
  - Daily login reward, 3 daily tasks, a Rush Hour boost.
  - Prestige "Expand to a new region" for Reputation Stars (a permanent multiplier).
  - ~~Play Games achievements~~ in-game achievements; checksummed local save; ~~optional cloud save~~ — **changed 2026-11-24 by H-3: Play Games Services dropped.**
- **M5 — money.**
  - AdMob rewarded ads, always optional: 2× offline earnings, Rush Hour, free upgrade. **Changed 2026-11-24 (H-5, H-6):** the ad choice comes at the first ad tap, and everyone gets one free boost a day.
  - ~~Interstitials at most once per 10 minutes of active play, never in the first session~~ — **superseded 2026-11-24 by U-3: no interstitials at all, rewarded ads only.** No banner on the main screen.
  - UMP consent for the EEA and UK (not needed while P-1 keeps distribution India-only).
  - IAP: Remove Ads (₹99 / $1.99), livery pattern packs (₹49), starter pack (₹79), restore purchases. No pay-to-win walls. [A] With no forced ads (U-3), "Remove Ads" becomes a ₹99 "skip the ad" pass: rewarded boosts without watching. Owner to confirm before v1.2.
  - TEST ad IDs until the owner says release.
- **M6 — release prep.**
  - Privacy policy on GitHub Pages and Data safety answers, written from THE DATA TABLE (Hardening §3) in English and Tamil; target audience 13+; content rating.
  - English and Tamil store listing. Keywords: "bus tycoon", "bus game", "idle bus", "Tamil bus game", "bus company".
  - Icon concept, a 6-screenshot plan (a painted bus + the map), and a 20-second trailer script.
  - Closed test: 12 testers × 14 days; record where each tester stopped and collect their best livery.
  - README with build and release steps.

---

## 1. What it is

[F] An offline-first idle tycoon for Android set in Tamil Nadu. You start with one old town bus in Coimbatore, watch it fill, depart, return and pay out, then reinvest in upgrades, buses, routes and cities. Managers automate it, and prestige gives a permanent multiplier. A livery painter makes the company yours, and you share your bus on WhatsApp or Instagram. English and Tamil, fictional brands, coin currency, optional ads, cosmetic purchases, zero running cost, smooth on cheap phones.

**Product type — DECIDED [F]: A. Idle tycoon first, with the livery as its signature.** Rejected alternative: B, a livery creator with a tycoon frame. The livery and share card still ship in v1, so we learn whether players' energy goes there.

## 2. Complete feature set (the destination, not v1)

**CORE** — without these it isn't the product
- [F] Depot cycle: arrive → board (count up) → depart → route strip → return → coin burst and sound
- [F] Routes with fare, trip time, time-of-day demand and capacity; revenue = min(waiting, capacity) × fare
- [F] Upgrades: seats, engine, boarding, bays, maintenance; a breakdown is a delay, never a loss
- [A] Buy buses and assign them to routes. Tap to dispatch at first, then managers automate
- [F] Offline earnings, capped at 4 h, extendable
- [F] 12-city map, ~30 routes, 4 tiers, Ooty ghat route, 15 fictional buses, managers
- [F] Prestige for Reputation Stars. [A] Liveries, company name and purchases survive prestige
- [F] Save with checksum and version migration. [A] Plus crash-safe writes and 2–3 rotating backups. Never overwrites a save it can't read or one from a newer version, and tells the player when a backup was used (H-9)
- [F] English and Tamil with correctly shaped Tamil
- [F] Numbers never overflow or go negative. [A] Plus a NaN guard on every write
- [F] Economy numbers in JSON, a headless balance simulator, unit tests

**EXPECTED** — players assume these exist
- [A] Buy ×1 / ×10 / Max
- [A] "Welcome back" summary of offline earnings
- [A] Settings: language, sound/music/vibration, number format, battery saver, privacy policy, Help & complaints (P-2, B-4), Ads & privacy (v1.1, B-14), credits and licences, version, reset progress
- [A] Number format: Indian (L, Cr), international (K, M, B) or scientific. Indian switches to letter suffixes past ~1,000 Cr
- [A] Progress survives a phone change through Android Auto Backup (free, no SDK, end-to-end encrypted; needs a screen lock, AR-6). ~~Play Games cloud save later~~ — dropped (H-3)
- [A] Opt-in local notifications: depot full, event started, reward ready. Local only: no push service, no token (H-15)
- [F] Daily reward, 3 daily tasks, achievements, Rush Hour boost. Achievements are our own in-game list, not Play Games (H-3)
- [F] Optional rewarded ads: 18+ only, chosen at the first ad tap (H-5). A "skip the ad" pass instead of Remove Ads. Restore purchases, with Google Play as the record of what you own (H-11). Everyone gets one free boost a day, so players without ads aren't far behind (H-6)
- [A] Rating prompt (Google's in-app review) after a happy moment; no "Do you like it?" question first, never tied to a reward (H-13)
- [A] Stats screen: playtime, trips, cities, prestiges
- [A] Vibration feedback; notched, tall and tablet screens; working back gesture; big tap targets; no red/green-only signals
- [A] Never blocks on the network ("no ad available", "store unavailable")

**DIFFERENTIATING** — why someone picks this over the generic bus idle games
- [F] Tamil Nadu itself: real cities, mofussil culture, the ghat bends to Ooty, Pongal/Deepavali rush, monsoon week. Festival art without deities or religious symbols (H-4)
- [A] Real local place names on routes (bus stands, localities), so players find their own town
- [F] Livery painter: palettes, stripe/wave/kolam patterns, Tamil or English name board, fictional plate, destination board. Our colours and patterns only: no photo import, no free drawing (H-8). The name is guarded; the plate and destination are pickers (H-7)
- [F] Share card to WhatsApp/Instagram. [A] It's the only marketing channel, so the card carries the game's name and the caption carries a tagged Play link — the same link for everyone, no player codes (H-10)
- [F] Original horn tunes. [A] Plus recorded conductor calls ("Gandhipuram! Gandhipuram!"), recorded only with each speaker's signed permission (H-12)
- [A] Tamil done properly: correctly shaped text and natural spoken Tamil written by a native speaker
- [F] Small, offline, smooth on 2–3 GB phones. Fair: no loot boxes, no pay walls

**LATER** — deliberately deferred
- [A] Livery codes: share a design as a short text code friends paste in: colours and pattern IDs only (P-10), read by a strict parser (E-14)
- [A] ~~Play Games leaderboards~~ — dropped: without a server anyone can post a fake score (H-3). A home-screen income widget
- [A] New regions after Tamil Nadu (cities in Kerala, Karnataka) as prestige content
- [A] Livery contests on an Instagram hashtag; no prize with money value without legal advice (H-14)
- [A] iOS (needs its own Tamil text path and $99/yr); more Indian languages

**TRUST** — legal, privacy and safety work, built and tested like any other feature (details in "Hardening decisions" §2)
- **v1:** no internet permission, enforced by the build (B-1); save dialogs (B-2); name guard and "Suggest a name" (B-3); Help & complaints panel (B-4); privacy policy in English and Tamil, written from THE DATA TABLE (B-5); complaints routine and log (B-6); release checklist (B-7); voice permissions (B-8); tester setup (B-9); no keys or personal data in the public repo (B-10)
- **v1.1:** neutral age screen (B-11); ad choice at the first ad tap (B-12); an ads module that can't start early (B-13); Ads & privacy in Settings (B-14); free daily boost (B-15); policy and Data safety v2 (B-16); network-capture test (B-17)
- **v1.2:** shop with Google Play as the record of ownership (B-18); Terms & refunds and seller details (B-19)

## 3. The one core loop [F]

**Watch a bus pay out → spend on whatever makes the next payout bigger → watch it pay out bigger.** It repeats every few seconds while playing, on every return for offline earnings, and every few days at prestige.

The differentiator lives *inside* the loop: the buses you watch fill up are the ones you painted, each new model is a new canvas, and payouts look and sound local.

**Design rule** [A]: the first few minutes use tap-the-whistle dispatch, which also delivers the 10-second first payout. The Coimbatore manager unlocks within the first session, so the first return visit earns offline.

## 4. Every screen (✓ = in v1)

| # | Screen | Purpose | v1 |
|---|---|---|---|
| 1 | Splash / loading | Logo while art loads, under 3 s on a cheap phone | ✓ |
| 2 | Language picker | First launch: two big buttons, English / தமிழ் | ✓ |
| 3 | ~~Ad consent (Google UMP form)~~ | EEA/UK only, so not needed while P-1 keeps us India-only. Replaced by #37–#39 | |
| 4 | Notification priming | "Ping you when the depot is full?" before Android's one-time prompt | |
| 5 | Depot (home) | Bays, queue, buses, route strip, coins, income/sec, one-line hint | ✓ |
| 6 | Routes panel | Fare, trip time, demand by hour; assign buses, unlock routes, hire the city's manager | ✓ |
| 7 | Upgrades panel | Seats, engine, boarding, bays, maintenance; ×1/×10/Max | ✓ |
| 8 | Garage | Your buses (model, route, livery) and new models to buy, by tier | ✓ |
| 9 | Managers | Hire and assign across many cities (v1 hires from #6) | |
| 10 | Tamil Nadu map | Cities, locked or unlocked, unlock cost, income; celebration on unlock | ✓ |
| 11 | Welcome back | Time away, coins earned, whether the cap was hit, optional 2× | ✓ |
| 12 | Livery editor | Layers, palettes, patterns, name board, plate, destination board, horn | ✓ |
| 13 | Name entry | Android's own text box, so Tamil keyboards work | ✓ |
| 14 | Livery library | Saved designs; apply to one bus or the whole company | |
| 15 | Share card preview | Square or story-shaped image, then the share sheet | ✓ |
| 16 | Prestige | Stars you'll get, what resets, what stays; confirm | ✓ |
| 17 | Events | Current and upcoming festival events, rules, timer | |
| 18 | Daily reward | 7-day calendar | |
| 19 | Daily tasks | 3 tasks and their rewards | |
| 20 | Rush Hour | Start the boost; timer | |
| 21 | Achievements | Our own in-game list; no Play Games (H-3) | |
| 22 | Shop | Remove Ads, pattern packs, starter pack; owned state; restore | |
| 23 | Rewarded-ad offer | "Watch a short ad for 2×?", with a no-ad-available fallback | |
| 24 | Purchase pending | UPI and slow payments: "waiting for Google to confirm" | |
| 25 | Settings | Language, sound, vibration, number format, battery saver, privacy policy, Help & complaints panel (B-4), Ads & privacy (v1.1, #39), version, reset | ✓ |
| 26 | Privacy policy | Link to the GitHub Pages policy (required inside the app, even when collecting nothing) | link ✓ |
| 27 | Credits & licences | Asset credits and open-source licence notices | ✓ |
| 28 | Reset progress | Double confirmation. Also deletes the local backups and the share cache; purchases, age band and ad choice are kept (H-9) | in #25 |
| 29 | Stats | Playtime, trips, earnings, cities, prestiges; testers screenshot it | ✓ |
| 30 | Help | One-line answers inside the Help & complaints panel: offline cap; a new phone needs a screen lock and Google backup; purchases from v1.2 (B-4) | panel ✓ |
| 31 | Save restored | "Your save was damaged; restored from 10:42" (H-9) | dialog ✓ |
| 32 | Save from a newer version | "Update the game to load this save"; the save is left untouched (H-9) | dialog ✓ |
| 33 | ~~Cloud save conflict~~ | Dropped with cloud save (H-3) | |
| 34 | Update available | Google Play's in-app update prompt | |
| 35 | Event ended | Tapped an old event notification: "It ended; next is Deepavali in 9 days" | |
| 36 | Rate prompt | Google's in-app review card; no question first (H-13) | |
| 37 | Age screen (v1.1) | Once, at the first v1.1 launch: year of birth (month only if borderline); no default; stores only "under 18 / 18+" (B-11) | |
| 38 | Ad choice (v1.1) | At the first "watch an ad" tap: Personalised / Basic / No ads, equal buttons (B-12) | |
| 39 | Ads & privacy (v1.1) | In Settings: see or change the ad choice in one tap; pointer to Android's ad-ID settings (B-14) | |
| 40 | Terms & refunds (v1.2) | Link to the web page; seller details in Help & complaints (B-19) | |

**Where the standard list of easily-forgotten screens applies:**
- Permission priming: only for notifications (#4).
- Offline: the game *is* offline; each online feature gets its own fallback.
- Force update: Google Play's in-app update prompt (#34) plus a check for saves from newer versions (#32).
- "No longer exists": only for event notifications (#35).
- Session expired: not applicable, because there are no accounts.
- Empty states: livery library, events, achievements, garage filtered by city.
- Account deletion: not applicable, because there are no accounts; reset progress (#28) covers it (no cloud save, H-3).
- Age gate and consent: #37 and #38 (v1.1); changed any time in #39.
- Restore purchases: in #22 and #25.
- Privacy policy inside the app: #26.
- App version: in #25.

## 5. Harder than it looks (details in RESEARCH.md)

1. **Tamil has to go in, not just out.** Typing needs Android's own input box (libGDX 1.14.1+ has a native input option). Shaped rendering needs Android's text engine. Length limits count letters, not code points. Cached text must be redrawn when the game resumes and Android has dropped its graphics memory.
2. **Offline earnings must equal what playing would have paid.** One pure-Java economy module serves the game, the simulator, the offline calculation and the tests, with a test that live and offline earnings agree within ~5%.
3. **Clock cheats go both ways.** Check elapsed time since boot within a single boot, keep the 4 h cap, and require a new local date *and* ≥20 h for daily rewards. Never punish honest cases.
4. **Saves get corrupted on cheap phones.** Write to a temp file then rename it, keep backups, and guard against NaN. Auto Backup restores the save on a new phone for free.
5. **Payments in India arrive late.** UPI purchases can be *pending*; acknowledge within 3 days or Google refunds them. Grants are idempotent per purchase token.
6. **Under-18s and ads** are restricted in India (DPDP, ~May 2027). See RESEARCH.md L-05. Handled by H-5, H-6, E-4 and E-5.
7. **Notifications** need permission priming, and Indian OEM phones kill background work. Never rely on them.
8. **Events without app updates** need a built-in multi-year festival calendar. ~~Plus an optional JSON file on GitHub Pages~~ — dropped (H-4).
9. **Art decides the schedule.** Buses are layered masks from M1, and the 15 models are variations of 3–4 basic shapes.
10. **Platform rules:**
    - Target API 36.
    - 16 KB-aligned native libraries: current libGDX, fresh `android/libs`, verified by APK Analyzer.
    - Edge-to-edge display and predictive back gesture.
    - ~~Play Games needs the app-signing key's fingerprint registered~~ — Play Games dropped (H-3).
11. **Name boards on share cards:** keep sharing outside the app (no in-app gallery) and guard typed text (H-7, B-3, E-12).
12. **Release mechanics:**
    - 12 testers opted in *continuously* for 14 days; testers who drop out don't count.
    - Production review usually takes ≤7 days.
    - The package name is permanent from the first upload.

## 6. Decisions — DECIDED 2026-11-23 [F]

- **D1. Rush-hour clock → b. A sped-up game day.** One in-game day ≈ 20 real minutes, so every session sees a rush. Offline earnings use the day-average demand. The real calendar is used only for festivals and daily rewards.
- **D2. Look → a. Side view (cut-away diorama).** All art, the depot layout and the livery masks are built for this camera.
- **D3. Measurement → a. No analytics SDK in v1. Changed 2026-11-24 (H-2): no analytics SDK in any version.**
  - Play Console's free statistics: installs, uninstalls, daily and 28-day active users, returning users, peer comparison, ratings, crash/ANR. From v1.1, AdMob's own reports too.
  - The in-game Stats screen and a 3-question tester form (anonymous, B-9).
  - ~~Firebase Analytics (free) arrives in the same update as ads, so the consent and privacy work happens once.~~ Dropped: it adds a second consent purpose and more data, and it couldn't count under-18s anyway.

## 7. Success and non-goals

**Success — checked one month after public launch, all free in Play Console** [F: owner said "keep"]:
1. **They come back:** daily ÷ 28-day active users ≥ 15%, and at or above similar games in Play Console's peer comparison.
2. **They share it:** ≥ 10% of store-listing visitors arrive from share-card links tagged `utm_source=share`. This is the softest check, because Play fills the UTM field only for some traffic sources [Q].
3. **They like it and it's stable:** ≥ 4.3★ from ≥ 30 ratings; crash and ANR rates under Play's bad-behaviour thresholds (1.09% / 0.47%).

**"Worth it" gate** [A]: if all three pass, the owner invests more time (v1.1 money, then the rest of M2–M5). If they fail, fix the weakest one or stop. No money is spent either way.

**Non-goals** [A — proposed, not objected to]:
- Not a driving simulator.
- Not online: no accounts, chat, multiplayer, leaderboards or in-app gallery, so no server and no moderation (H-3, L-08).
- Not a copy of reality: no real operators, manufacturers, logos, film songs, deities or politics.
- Not pay-to-win or gambling: no loot boxes, spin wheels, or real-money mechanics.
- Not a transit-information app: real place names, never real timetables or fares.
- No map of India: Tamil Nadu only.
- Not a children's game: 13+, and never marketed to kids.
- Not on iOS for now.

## 8. The first version (v1) [F — accepted "proceed with recommended"]

**Goal:** learn whether Tamil players **come back** and **share their bus**.

**In** [A specifics]:
- Coimbatore depot with the full cycle: 10-second first payout, tap-to-dispatch, then a manager.
- **3 cities, 3 routes each:** Coimbatore → Tiruppur (mofussil) → Ooty (ghat bends). The other 9 cities are shown locked.
- 2 tiers (town, mofussil), 4 bus models, all 5 upgrades, 4 h offline earnings.
- **Prestige** — without it, content ends in a few days and the 7- and 28-day numbers mean nothing.
- **Livery v1:** palettes, 6 patterns (2 kolam-style), Tamil or English name board, fictional plate, apply to one bus or all; one original horn. No photo import or free drawing (H-8); the plate is picked, not typed (H-7).
- Share card with the game's name and a tagged Play link: the same link for everyone (H-10).
- **U-1:** a "paint your bus" moment in the first minute (6 colours + company name on the board), and a "Share your bus" prompt after the first city unlock.
- English and Tamil; save system with backups and the save dialogs #31/#32 (H-9); encrypted Auto Backup; Stats screen.
- Behind the scenes: Tamil text spike, economy module, simulator, unit tests.
- **Trust from the first user** (Hardening §2): no internet permission, enforced by the build (H-1, B-1); the name guard with "Suggest a name" (H-7, B-3); the Help & complaints panel (B-4); the privacy policy in English and Tamil, written from THE DATA TABLE (B-5); the complaints routine (B-6); a release checklist (B-7); voice permissions and tester setup (B-8, B-9); no keys or personal data in the public repo (B-10).

**Out:** ads, purchases, notifications, events, daily rewards and tasks, livery library, 9 cities, express/sleeper tiers, horn picker. Play Games and cloud save are dropped altogether (H-3).

**15 screens:** splash, language picker, depot, routes panel, upgrades panel, garage, map, welcome back, livery editor, name entry, share preview, prestige, settings (with reset confirmation), stats, credits and licences. Plus the privacy-policy link, the Help & complaints panel inside Settings, and two save dialogs (#31, #32).

**Build order to v1** [A]: M0 → M1 → M2-lite (3 cities, 2 tiers, 4 models) → M3-lite (livery v1 + share card) → prestige from M4 → the hardening slice (name guard, save dialogs, build guards) → M6-lite (privacy policy, Data safety, listing, release checklist) → closed test → production.
**After v1** [F, P-5]:
- **v1.1 = ads only**: **rewarded ads only, no interstitials (U-3)**. A neutral age screen comes once, at the first v1.1 launch. Adults choose Personalised / Basic / No ads when they first tap "watch an ad", and only then does the ads SDK start (H-5). Under-18s play ad-free. No analytics for anyone (H-2). Everyone gets one free boost a day (H-6).
- **v1.2 = in-app purchases**, after legal advice. From then your home address shows on the store page; you accepted that on 2026-11-24 (RESEARCH.md L-12). Google Play's records decide what a player owns (H-11).
- Then the rest of M2–M5.

**Timing** [A]: about 10 weeks of building at 10 h a week (19 slices, Business verdict §3), then 14 days of closed test, then ~1 week of production review. Owner's time is not a constraint [F]. Tamil New Year (mid-April 2027) is a realistic launch moment.

## 9. The owner's bar (answers from 2026-11-23)

- **What I want back:** [F] "need money and users", both.
  - [Q] How much money, by when? How many users?
  - [A] Order: users first (v1 proves people return and share), then money (v1.1 soon after v1 passes the gate).
- **What I can put in:**
  - [F] "Ready to put time, if it's worth it"; "time no issue" (2026-11-23).
  - [F] **No more money spent without returns.**
  - [F] **Home address public from v1.2** ("okay to give address", 2026-11-24). It's the free way to sell in-app purchases: no organisation account needed (RESEARCH.md L-12).
  - [A] "Worth it" is defined by the §7 gate.
- **What I already have:**
  - [F] A **personal** Google Play developer account. [Q] Creation date; [A] after 13 Nov 2023, so the 12-tester rule applies.
  - [F] **14 testers.** Recruit ~20 (P-13), because anyone who drops out mid-test doesn't count.
  - [F] A **2–3 GB RAM test phone**.
  - [F] Public GitHub repo `rameshkumark24/Bus-Captain`.
  - [Q] Skills: Java, drawing, who writes and reviews the Tamil copy.
  - [Q] The old `App` repo for reuse; [A] build fresh unless it's provided.
- **Where I sell first:** [F] the Google Play Store, **India only at launch** (P-1). Prices in ₹.
- **What it may cost:**
  - [F] Only free tools and free tiers.
  - [F] The Play account already exists, so the $25 is paid.
  - [A] No iOS, so no $99/yr.
  - Any paid item needs the owner's yes, with its price and the free alternative.

---

## Rules adopted from research and the USP — APPROVED by the owner [F]

These are product rules now. P-items (approved 2026-11-23) point to findings in RESEARCH.md; U-items (approved 2026-11-24) point to the USP section of COMPETITORS.md. Later steps must follow them.

| ID | Rule (USP, approved 2026-11-24) | Why (COMPETITORS.md "USP") |
|---|---|---|
| U-1 | A "paint your bus" moment in the first minute (6 colours + company name on the board); a "Share your bus" prompt after the first city unlock | Makes the USP visible within 60 seconds |
| U-2 | Store page: icon and screenshots 1–2 show a player-painted bus at a Tamil-signed bus stand; first line "Run your own Tamil Nadu bus company" (Tamil and English); never name other apps | The USP has to sell before install |
| U-3 | No interstitial ads, ever: rewarded ads only, opt-in, never blocking progress | Turns competitors' #1 complaint into our promise |
| U-4 | Answer every Play review within 48 hours | Big competitors answer almost none |
| U-5 | A native-speaker check of every Tamil string and sign is a release gate | One "Hindi signs in Coimbatore" moment kills the USP |
| U-6 | The closed test asks every tester: "How would you describe this game to a friend?" | Proof the USP is noticed |

| ID | Rule | Why (RESEARCH.md) |
|---|---|---|
| P-1 | Distribute in **India only** at launch (v1 and v1.1); add any other country only after checking its laws | L-02, L-03 |
| P-2 | Settings gets a **"Help & complaints"** row: support email, named grievance contact, "reply within 48 h, resolve within 30 days". Still 15 screens | L-10, L-11 |
| P-3 | Use a **dedicated free support email**, not a personal one | L-11 |
| P-4 | Auto Backup only with client-side encryption (`requireFlags="clientSideEncryption"`), so the Data safety form can truthfully say "no data collected" | L-06 |
| P-5 | **Money in two steps.** v1.1 = ads only (rewarded first; interstitial rules as in M5), shown only to players who declare 18+ on a neutral age screen *before* any SDK starts; under-18s play ad-free with no analytics. v1.2 = in-app purchases, after advice. They make the owner's home address public, which the owner accepted on 2026-11-24 | L-05, L-12, L-16 |
| P-6 | **Never sell coins.** The starter pack gives cosmetics and a permanent time boost, not coins. Nothing bought can be risked for a chance at more: no spins, bets, mystery boxes or double-or-nothing | L-09, L-10 |
| P-7 | Offer and ad UI rules: no fake countdown timers, no guilt-trip "No thanks" text, no repeated nagging; "No thanks" is as visible as "Yes" | L-09 |
| P-8 | Package name `io.github.rameshkumark24.busgame` (neutral). Play Store search done 2026-11-23 (no game by that name). **IP India trademark search still to do before the first upload** | L-14 |
| P-9 | Marketing rule: no references to Vijayakanth ("Captain"), his films, slogans or DMDK colours or symbols | L-14 |
| P-10 | LATER livery codes carry colours and pattern IDs only, never free text, to stay outside Play's user-generated-content rules | L-08 |
| P-11 | Draw the Tamil Nadu outline from Natural Earth (public domain), not OpenStreetMap or Google Maps | L-13 |
| P-12 | Credits & licences screen carries the libGDX Apache-2.0 licence and NOTICE, the FreeType credit line (if gdx-freetype is used) and the OFL text. No GPL/AGPL dependencies, ever | L-13 |
| P-13 | Recruit ~20 testers (6 more than the 14 you have) and plan how to keep them playing for the full 14 days | X-01 |
| P-14 | v1.1: block gambling and real-money-game ad categories in AdMob | L-10 |

---

## Business verdict

> Worked out 2026-11-24 from this file, [RESEARCH.md](RESEARCH.md) and [COMPETITORS.md](COMPETITORS.md), including its USP section.
>
> **Labels:**
> - **SEEN** — a price, fee or number I opened, linked, with the date;
> - **DERIVED** — worked out from seen numbers, with the formula shown;
> - **ASSUMED** — a guess, with what would confirm it.
>
> Money is in ₹. **$1 ≈ ₹93.5** [ASSUMED: mid-market rate of 18 Nov 2026 per [therighttrader](https://therighttrader.com/convert/1-usd-to-inr); confirm on xe.com]. **No price is put on your hours**; your bar gives none.

**Verdict (it rests on ASSUMED reach numbers): DO IT — the first version is the test.**
- The likely case earns **about ₹3,900 a month at month 12**, which is 39% of your ₹10,000 bar.
- Reaching the bar needs **about 260 organic installs a day**. That's RARE for a zero-budget idle game; the likely case gets about 100.
- But the first version costs **₹0 in cash** and **about 13 weeks** at your 10 hours a week, and it's the only thing that can measure that number. Build it, with the stop rule in §8.

### The bar and the first version
- **What I want back** [F, 2026-11-24]: **₹10,000 a month by month 12 after public launch.** Money decides; there's no separate players target.
- **What I can put in** [F]: up to **10 hours a week** of review and testing. No new money without returns.
- **What I already have** [F]: a personal Play account (fee already paid), 14 testers, a 2–3 GB test phone, a public repo.
- **Where I sell first** [F]: Google Play, **India only** (P-1).
- **The first version:** §8 of this file (15 screens; Coimbatore → Tiruppur → Ooty; livery v1 + share card; prestige; no ads, no purchases). **Money only starts with v1.1** (rewarded ads, players 18+ only) **and v1.2** (in-app purchases).

### 1. Who pays

| Payer | Pays for | What they pay today | A price they'd accept |
|---|---|---|---|
| **Advertisers, through AdMob** | Opt-in rewarded ad views by players aged 18+ (P-5, U-3) | India rewarded-video rates of **$0.70–$4.00 per 1,000 views** are reported by ad vendors ([vmobify](https://vmobify.com/blog/casual-game-marketing-strategy), [getkoro](https://getkoro.app/blog/how-much-do-rewarded-video-ads-pay-for-indian-d2c-brands-e-commerce-sellers-2026), [cas.ai](https://cas.ai/?p=11066)). Used here: **$1.50** [ASSUMED — confirm with your AdMob Benchmark report once the account exists: **owner task**] | — |
| **Players** (any age; Google Play handles payment and parental controls) | Cosmetics: pattern packs **₹49**, starter pack **₹79** (no coins, P-6), "skip the ad" pass **₹99** | Per-item price ranges on Play India [SEEN 2026-11-24]: Bus Sim Kerala ₹20–₹80 · City Transportation Tycoon ₹20–₹500 · Bus Masters: India ₹99–₹1,699 · Terminal Master ₹200–₹2,000 · Bus Livery Tamilnadu ₹9–₹16,700. Terminal Master's remove-ads, quoted in a review at "$9.9…" ≈ **₹925** [DERIVED: $9.90 × 93.5] | **₹49–₹99 per item**: the low end of what Indian bus-game players pay today, inside Bus Sim Kerala's ₹20–₹80 band [DERIVED]. That they'd accept it is ASSUMED; v1.2's conversion confirms it |

Under-18 players see no ads, so any money from them comes through purchases, often on a parent's payment method [ASSUMED].

### 2. The reachable market — bottom-up, year one (India, Google Play only)

| Channel | Year-one installs | Basis |
|---|---|---|
| Testers' own circles at launch | ~200 | ASSUMED: 20 testers (P-13) × ~10 installs each. Confirm at launch |
| **Play Store search for Tamil bus terms** | **~36,500 (≈100 a day)** | ASSUMED, anchored on the pull of the most popular Tamil bus-livery app (Tamil Bus Mods & Liverys) — see below |
| Share cards (U-1) | +11% | ASSUMED: each install brings 0.1 more. Success check 2 measures it |
| **Likely year-one total** | **≈ 40,700 installs** | DERIVED: (36,500 + 200) × 1.11 |
| Worst / best | **~2,000 / ~260,000** | Worst: 5 a day from search, 0.03 shares per install. That's like the idle bus tycoons nobody found: Idle Bus Station Tycoon has **181** lifetime installs and Idle Transit **38** [SEEN 2026-11-23, Play page data]. Best: 500 a day, 0.3 shares per install — a quarter of Bus Sim Kerala's lifetime average of ≈2,120 a day [DERIVED: 3,949,411 installs ÷ 1,862 days since its first review in Oct 2021] |

**How the "100 a day" anchor was built:**
- Tamil Bus Mods & Liverys has **567,940** installs [SEEN 2026-11-24]. That's **≈245 a day** over its life [DERIVED: ÷ 2,316 days since its first review, 22 Jul 2020].
- Its *current* pull is uncertain, somewhere between:
  - **≈40 a day**: only 8 of its 386 reviews are dated 2026 [DERIVED: 567,940 × 8/386 ÷ 328 days];
  - **≈1,000 a day**: its install number rose by 1,089 between my 23 and 24 Nov readings [SEEN both]. Google's refresh interval isn't known, so this may cover several days.
- We take ~40% of the middle (245 a day), because those searchers want sim content and we're a tycoon [ASSUMED].

Not counted: Instagram and YouTube fan pages (sizes NOT VERIFIED) and Play featuring.

### 3. The cost of the first version

**To build:** 19 working slices × 2 sessions each (I build, then you review and test), plus 2 sessions of hardening inside slices 1, 8 and 17 = **40 sessions** [DERIVED]. Slice 19 and the 2 extra sessions were added by the Hardening decisions (2026-11-24). The slices:
1. Project setup
2. Tamil text spike
3. Economy core + unit tests
4. Balance simulator
5. Depot scene (masked bus art)
6. Bus cycle + payout feel
7. Routes, upgrades, manager
8. Save, offline earnings, clock checks
9. Garage (4 models)
10. Map + 3 cities (incl. Ooty ghat)
11. Prestige
12. Livery editor + Tamil name entry
13. First-minute paint (U-1) + share card
14. English/Tamil strings + native check (U-5)
15. Settings, help & complaints, credits, stats
16. Sound, conductor calls, low-end phone pass
17. Release prep (policy page, Data safety, listing with U-2, signing)
18. Closed-test fixes
19. Hardening: name guard and "Suggest a name", save dialogs, permission and backup guards (built before slice 17)

Time:
- Your time is about 2.5 hours per session [ASSUMED: testing on the phone plus written feedback; confirm after M0]. 40 × 2.5 h = 100 h, so **~10 weeks at 10 h a week** [DERIVED].
- Waits nobody can shorten: **14 days of continuous closed testing**, then a production review that "usually takes seven days or less" [SEEN 2026-11-23, [Play testing requirements](https://support.google.com/googleplay/android-developer/answer/14151465)]. That adds **~3 weeks**.
- **About 13 weeks to public launch** — roughly **early March 2027** if work starts on 1 Dec 2026 [DERIVED; start date ASSUMED].

**Cash before the first user: ₹0.** Each item:

| Item | Needed to launch? | Cost |
|---|---|---|
| Google Play developer account | Yes | Already paid [F] → **₹0** |
| A privacy policy at a public URL, linked in the app | Yes — required even for apps that collect nothing ([Play User Data policy](https://support.google.com/googleplay/android-developer/answer/10144311)) | GitHub Pages is free ([limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits)) → **₹0** |
| Server, APIs, domain | No — offline game, no backend | **₹0** |
| Art, fonts, sounds | Yes | CC0 / OFL / made in-house → **₹0** |
| Test phone, testers | Yes | Owner has both [F] → **₹0** |
| Lawyer | **No.** No rule makes v1 need one: v1 collects no data and sells nothing (RESEARCH.md L-16) | **₹0** |
| Trademark search | Yes, before the first upload (P-8) | IP India's public search is free → **₹0** |

**Later, if it grows:**
- Legal advice before v1.1 (DPDP, age gating, ads) and before v1.2 (e-commerce terms). Price NOT VERIFIED; ASSUMED ₹5,000–₹15,000 per consultation — get two or three quotes.
- A chartered accountant once money arrives: ASSUMED ₹2,000–₹5,000 a year.
- A trademark filing, optional: fee NOT VERIFIED here.
- An organisation account: **not needed**. You accepted showing your home address from v1.2 (2026-11-24). If you change your mind, it costs about ₹9,500–₹22,000 in the first year (RESEARCH.md L-12).

**To run each month:**
- **₹0 fixed**: no hosting, no paid APIs.
- On purchases, Google keeps **15%** of the first $1M a year once you've enrolled in the 15% tier. There's **no separate billing fee for India** (that "+5% billing fee" appears only in the AU/EEA/JP/UK/US table) [SEEN 2026-11-24, [service fees](https://support.google.com/googleplay/android-developer/answer/112622)]. Google may change this rate for India later; no date is given.
- Google also withholds **0.1%** of each purchase price (excluding GST) when your PAN is on file, or 5% without it [SEEN 2026-11-23, [withholding tax](https://support.google.com/googleplay/android-developer/answer/9384608)].
- Ad income is reported after Google's share [ASSUMED].

**To win one paying user:**
- **₹0 in cash** through organic search and share cards.
- Paid ads lose money:
  - An install costs about **₹7.50–₹19** [ASSUMED from reported India casual-game install costs of $0.08–$0.20: [Playio](https://blog.playio.co/mobile-game-cpi-benchmarks-2026), [vmobify](https://vmobify.com/blog/app-install-cost-india)].
  - An install earns about **₹1.16** in the likely case [DERIVED: ₹0.29 a day × 4 active days], a loss of ₹6–₹18 per install.
  - Bought *paying* users would cost **₹1,500–₹3,700 each** [DERIVED: install cost ÷ an ASSUMED 0.5% of installs who ever pay], against a value of about ₹84–₹168 each.
  - **No paid ads.**

### 4. The ROI math — at month 12 after public launch, against the ₹10,000/month bar

| | Worst | **Likely** | Best | Label |
|---|---|---|---|---|
| Installs a month (steady state, including shares) | 165 | **3,330** | 21,450 | DERIVED from §2 ÷ 12 |
| Active days per install over its life | 2.5 | **4** | 8 | ASSUMED, anchored on GameAnalytics 2026: median day-30 retention ≈0.7%, top 10% ≈4% ([summary](https://investgame.net/wp-content/uploads/2026/01/2026-01-27-2026-mobile-pc-benchmarks_compressed.pdf)). "Likely" implies about 1.5% at day 30, above the median, on the bet that idle games retain better. v1's day-30 data confirms it |
| **Daily players at month 12** | 14 | **444** | 5,720 | DERIVED: installs a month × active days ÷ 30 |
| Share of players aged 18+ (who may see ads) | 35% | 50% | 60% | ASSUMED. No analytics SDK counts it (H-2); estimate it from AdMob ad requests ÷ Play Console daily users (AR-12) |
| Rewarded views per adult player per day | 1 | 2 | 3 | ASSUMED; confirmed by AdMob data |
| Ad rate per 1,000 views | $0.80 | **$1.50** | $3.00 | ASSUMED, from the reported $0.70–$4.00 (§1) |
| Ad income per daily player per day | ₹0.03 | **₹0.14** | ₹0.50 | DERIVED: share × views × rate ÷ 1,000 × 93.5 |
| Players who buy in a month (of monthly players) · daily ÷ monthly players | 0.3% · 10% | **0.8% · 15%** | 1.5% · 20% | ASSUMED; v1.2 measures it. 15% is our own success check |
| Purchase income per daily player per day | ₹0.08 | **₹0.15** | ₹0.21 | DERIVED: (1 ÷ daily/monthly) × buyer share × ₹84 net (₹99 − 15%) ÷ 30 |
| **Income per daily player per day** | ₹0.11 | **₹0.29** | ₹0.71 | DERIVED |
| **Income a month at month 12** | **≈ ₹50** | **≈ ₹3,900** | **≈ ₹1,22,000** | DERIVED: daily players × 30 × income per player per day |
| Against the ₹10,000 bar | misses | **misses (39%)** | beats (12×) | DERIVED |

- **Paying users needed to cover running costs: 0**, because running costs are ₹0.
- **To reach the bar:** about **119 paying users a month** if purchases alone had to do it [DERIVED: ₹10,000 ÷ ₹84], or **≈1,150 daily players** with the likely ads-plus-purchases mix [DERIVED: ₹10,000 ÷ (30 × ₹0.29)].
- **Months to break even:**
  - **Month 0 in cash**, because nothing is spent.
  - If you later pay ~₹10,000 for legal advice before v1.1 [ASSUMED price], that's earned back in about **3 months** of ads in the likely case, under a month in the best, and **never** in the worst. **So buy advice only after the stop rule has passed.**
- **Months to reach the bar:**
  - best: about **month 3–4** after public launch (ads start around month 2);
  - likely: **not within 12 months** — month 12 earns ₹3,900, 39% of the bar;
  - worst: never [DERIVED].

### 5. The one number that decides it

**Organic installs per day.**
- It swings the result most: from 5 to 500 a day (×100). Compare income per player (₹0.11–₹0.71, ×6.5) and active days per install (2.5–8, ×3.2).
- **Value at which the likely case reaches the bar: ≈260 a day** [DERIVED: 1,150 daily players × 30 ÷ 4 active days = 8,620 installs a month, ÷ 1.11 for shares ÷ 30 days]. The likely case assumes 100.

**RARE** for this kind of app:
- Zero-budget idle bus tycoons we can see sit at **181** and **38** installs in their whole lives [SEEN 2026-11-23].
- 260 a day is about what **the most popular Tamil bus-livery app has averaged for six years** (≈245 a day [DERIVED]).

It would be *ordinary* only for an app that already has Tamil Nadu bus fans' attention. That's exactly what v1 tests.

### 6. What kills it — none of these is fatal on its own

1. **Nobody finds it** (RESEARCH.md R-01; COMPETITORS.md §6).
   - No budget, and paid installs lose money (§3).
   - Not fatal: share cards and the testers' Tamil Nadu bus-fan circles are the way through. It's a cost every small competitor lives with.
2. **Wrong format for the fans** (COMPETITORS.md §2, §8).
   - Indian bus fans search "bus simulator" (61) far more than "idle game" or "tycoon game" (1–2).
   - Requests for Tamil Nadu content are about 1% of review text.
   - Not fatal: v1 tests it, and the one-week check in §7 gives early warning.
3. **Thin money by design.**
   - Rewarded ads only (U-3), adults only (P-5), and India's ad rates leave ≈₹0.29 per daily player per day.
   - Even a loved game needs ≈1,150 daily players for ₹10,000.
   - Not fatal: the levers are purchases and, later, more countries (only after a legal check, P-1). **Relaxing U-3 or P-5 is not a lever.**

RESEARCH.md found nothing that stops it outright.

### 7. The cheapest test

**The first version is the test** of the number in §5. It costs ₹0 in cash, and nothing cheaper measures installs per day from Google Play.

A **one-week early warning**, run alongside M0 so it doesn't delay the build:
1. Once M0 produces the first side-view bus, make three static "my bus" cards: one bus in three player-made liveries, saying "Bus Captain — run your own Tamil Nadu bus company". The 20 testers post them in Tamil Nadu bus-fan WhatsApp groups and Instagram stories. Count people *outside the testers' own circles* who ask to join the test.
2. Hold **ten conversations** with Tamil Nadu bus fans: "Would you play a game where you *run* the bus company instead of driving?"

**Go:** at least **30 outsiders** ask to join within 7 days, and at least **6 of 10** fans say yes and name what they'd want. **If both fail**, rethink the format before M3; don't stop the build on this alone.

### 8. The verdict

**DO IT — it rests on ASSUMED reach numbers; the first version is the test.**

Why:
- **It's not DROP IT:** there's no fatal finding, and the best case beats the bar 12×.
- **It's not a plain DO IT:** the likely case reaches only 39% of the bar, and getting there needs a RARE ~260 organic installs a day. By the rules that's TEST FIRST.
- **The only test that measures that number is the first version itself.** It fits what you can put in (₹0 cash, about 13 weeks at 10 h a week). So the verdict is DO IT, with this stop rule.

**STOP RULE:** on **day 90 after public launch** (about early June 2027 if launch is early March 2027), look at Play Console. **If new installs average under 100 a day over the last 30 days, stop:**
- no paid legal advice;
- no v1.1 or v1.2 work;
- the game stays up at ₹0 a month.

Otherwise continue to ads (v1.1), and check the bar itself at **month 12** (about March 2028).

**What would move the likely case to the bar:** any one of —
- installs ×2.6 (share cards working, or a fan-page creator picking it up);
- retention ×2.6;
- income per player ×2.6 (more purchases — not more ads).

SCORE — first version: ~13 weeks (10 build + 3 store wait) · likely at month 12: ~₹3,900/month (bar ₹10,000) · needs: organic installs ≈260/day (likely ~100) · DO IT — v1 is the test; stop if under 100 installs/day on day 90

---

## Hardening decisions

> Made **2026-11-24** at the owner's request: change the design so the risks are actually handled. Built from [RESEARCH.md](RESEARCH.md) (R-, L-, X- items), [COMPETITORS.md](COMPETITORS.md) (§7 and the USP) and this file.
>
> **Already applied in place above:** the feature list (§2, with a new TRUST group), the screens (§4), D3 (§6), the non-goals (§7), the first version (§8) and the build cost (Business verdict §3). **Two earlier owner decisions change:** D3 (Firebase Analytics arriving with ads) and M4's Play Games achievements and cloud save. The owner reviews this diff; any line the owner rejects goes back.
>
> **IDs:** **H-** feature changes · **B-** things we must now build · **DT-** rows of THE DATA TABLE · **E-** rules and where they're enforced (each becomes a test) · **AR-** risks we accept. Labels and source tiers as in the rest of this file and RESEARCH.md.

**The diff in one screen:**
1. **v1 can't send anything anywhere.** It ships without the internet permission, and the build fails if a library adds one (H-1, E-1).
2. **No analytics SDK in any version.** Firebase leaves v1.1. Play Games (achievements, cloud save, leaderboards) and the remote events file go too (H-2, H-3, H-4).
3. **Ads ask at the moment of use.** One neutral age question; then adults choose Personalised / Basic / No ads when they first tap "watch an ad", and only then does the ads SDK start (H-5). Everyone gets one free boost a day, so claiming "18+" gains little (H-6).
4. **What players type or paint stays clean.** Typed text is guarded; the livery editor takes no photos and no free drawing (H-7, H-8).
5. **No save is lost silently** (H-9). From v1.2, **Google Play's records decide what a player owns** (H-11).
6. **Cost:** v1 grows by 4 sessions (≈10 h of your time): about 13 weeks to launch instead of 12 (Business verdict §3).

**What players notice:** in v1, a "Suggest a name" button and a clear message if a backup was ever used. In v1.1, one age question and one ad choice. No sign-up, no consent wall at start-up, no nagging, still fully offline.

### 1. What changes in the feature set

| ID | Feature | Was | Now | Change | Forced by |
|---|---|---|---|---|---|
| H-1 | Network access | v1 makes no network calls, but nothing stopped a library from adding them | **v1 ships without the INTERNET permission.** The release build fails on any permission outside an allow-list (B-1). v1.1's list is set once from what the ads SDK needs, then frozen | Restricted | X-02, L-06; §3 below |
| H-2 | Analytics | D3: none in v1; Firebase Analytics for 18+ from v1.1 | **No analytics or crash SDK in any version.** Play Console, AdMob's reports and the closed test do the measuring | Dropped | L-01, L-05, L-06: a second consent purpose and more data, and it couldn't count under-18s anyway, because they must send nothing |
| H-3 | Play Games Services | Achievements (M4), optional cloud save, leaderboards (LATER) | **Dropped.** Achievements become our own in-game list; phone changes use Auto Backup; no leaderboards | Dropped | L-06, L-07 (player IDs and cloud data to disclose and delete); E-table (fake scores can't be stopped without a server); COMPETITORS §7 (players accept no accounts, cloud save or leaderboards) |
| H-4 | Events | Built-in calendar + optional JSON on GitHub Pages; "temple-festival crowds" | **Calendar inside the app only;** new events come with updates. Event art: crowds, kolams, lights, sugarcane, rain — **no deities, temples or religious symbols** | Restricted | Minimisation (the fetch would send every player's IP, under-18s included, to GitHub); R-37; the owner's rule on religious imagery; L-14 |
| H-5 | Ads (v1.1) | Age screen, then a consent screen at first launch; "Personalised" or "Basic" | **Age screen once at the first v1.1 launch; the ad choice at the first "watch an ad" tap**, with three equal buttons: Personalised / Basic / No ads. **The ads SDK never starts before 18+ and a yes.** Ad-rating limit and P-14 category blocks set in the AdMob account | Modified | L-04 (consent must be free to refuse; settles L-04's "basic ads" question the safe way), L-05, L-10 (advertising money games is an offence), U-3 |
| H-6 | Boosts | Only through rewarded ads; under-18s go without | **Everyone gets one free boost per real day** (e.g. a free Rush Hour or 2× offline earnings); adults who chose ads can watch for more. The simulator checks the no-ads path (E-9) | Modified | L-05 (a big reward for "18+" invites children to lie), U-3, P-7 |
| H-7 | Typed text | Company name in Tamil or English; "a small local word filter" | **Guarded:** ≤20 letters (counted as Tamil letters), control and direction-override characters removed, whole-word blocklist (slurs; real operators, transport corporations, manufacturers; political parties) in English, Tamil and Tanglish; a **"Suggest a name"** button. Plate and destination boards become pickers | Restricted | R-31, L-14, the owner's no-real-names rule, L-08 |
| H-8 | Livery editor | Layers, palettes, patterns, boards, plate, horn | **Our colours and patterns only: no photo import, no free drawing, no files** | Restricted | L-08 (stays outside Play's UGC rules), L-14 (no real logos); no photo or storage permission (H-1) |
| H-9 | Saves | Checksum, migration, crash-safe writes, 2–3 backups | **Never overwrites a save it can't read or one from a newer version; tells the player when a backup was used** (#31, #32 move into v1). Reset also deletes the backups and the share cache | Modified | R-10, R-16, L-07 |
| H-10 | Share card | Image + tagged Play link | **One link for everyone** (no player codes, no install-referrer library). The image lives in the cache, is deleted after sharing and is never backed up | Restricted | Minimisation; a share the player starts isn't "sharing" on the Data safety form (S04, read 2026-11-24) |
| H-11 | Purchases (v1.2) | Play Billing; grants recorded per purchase token in the save | **Google Play's records are the truth:** ownership re-read at each launch when online; the save caches only product IDs and token hashes; refunds disappear at the next launch; all items non-consumable. **Seller details** (legal name, the public address, support email, grievance officer) in Help & complaints from v1.2, whatever the e-commerce classification | Modified | L-09, L-11, L-12, R-36 |
| H-12 | Conductor calls | Recorded calls | **Only from people who sign a one-page permission;** never an imitation of a real person | Restricted | L-14, P-9; a voice is the speaker's personal data |
| H-13 | Rating prompt (later) | Google's card after a happy moment | **No "Do you like it?" question first; never tied to a reward** | Restricted | L-09 (dark patterns); Google's review-prompt guidance (T4) |
| H-14 | Livery contests (LATER) | Instagram hashtag contests | **No prize with money value without advice;** entries stay on Instagram | Restricted | L-10 |
| H-15 | Notifications (later) | Opt-in local notifications | **Local only:** no push service, no token | Restricted | L-04, minimisation |

**Unchanged on purpose:** offline play, Tamil, prestige, the 12-city map (P-11), original horn tunes, India only (P-1), U-1…U-6 and the other P-rules.

### 2. What we must now build

Each item is a feature with its own time in the build plan.

**From the first user (v1):**

| ID | Build | Why | Time |
|---|---|---|---|
| B-1 | **Permission and backup guard** in the build: fails on any permission outside the allow-list (v1: nothing that reaches the network) and on backup rules that include more than the save | H-1, P-4, X-02 | +½ session (slice 1) |
| B-2 | **Save dialogs** #31 "restored from a backup" and #32 "update the game to load this save", plus the never-overwrite rule | H-9, R-10 | +½ session (slice 8) |
| B-3 | **Name guard:** cleaner, blocklists in English, Tamil and Tanglish, whole-word matching, "Suggest a name" (fictional names), a friendly refusal in both languages | H-7, R-31 | Slice 19 (new, 2 sessions) |
| B-4 | **Help & complaints panel** in Settings (P-2): email button (pre-fills the app version only), grievance contact, 48 h / 30 days, escalation to the Online Gaming Authority, three help answers | L-10, L-11, R-16, AR-6 | In slice 15 |
| B-5 | **Privacy policy v1 in English and Tamil,** written from THE DATA TABLE and carrying its version; linked in Settings and Play Console; the site uses no cookies, analytics or outside fonts | L-15, §3 | +½ session for the Tamil text and U-5 check (slice 17) |
| B-6 | **Complaints routine:** a Gmail filter with an automatic acknowledgement; a private log (dates, category, outcome — no names); a weekly check; reply templates for data questions ("what do you hold about me?", "delete my emails") | L-11 (48 h / one month), L-01 (90 days) | Owner, ~1 h once |
| B-7 | **Release checklist** in the repo, filled in for every release: permissions, backup rules, DATA TABLE = policy = Data safety, countries = India, content rating, no keys or personal data in the repo | X-02; the audit trail | +½ session (slice 17) |
| B-8 | **Voice permission form** for conductor calls, signed and kept privately | H-12 | Owner, ~30 min |
| B-9 | **Tester setup:** a Google Group (members can't see each other) for the closed test and the early-warning sign-ups; the feedback form collects no emails; notes use tester numbers | L-04 | Owner, ~30 min |
| B-10 | **Repo hygiene:** keystore and passwords outside the repo (.gitignore, a local properties file); GitHub secret scanning with push protection [A: free for public repos, T4] | R-30; the repo is public | In slice 1 |

**v1 total: 4 more sessions (≈10 h of your time)** — the new slice 19, plus 2 sessions inside slices 1, 8 and 17 — and about 2 h of owner tasks (B-6, B-8, B-9).

**v1.1:**

| ID | Build | Why | Time |
|---|---|---|---|
| B-11 | **Neutral age screen** (#37): year of birth (month only for the borderline year), no default, no hint that any answer unlocks anything; stores only the band; unknown = under 18; kept through Reset | L-05, S02 | 1 slice, with B-12 |
| B-12 | **Ad choice sheet** (#38) in Tamil and English: what Google receives, three equal buttons; the notice text versioned in the repo; the on-device record (DT-7) | L-04 | (with B-11) |
| B-13 | **Ads module** behind a platform interface: created only for 18+ with a yes; rewarded only; the ad-rating limit on each request; reward only on the completion callback, once | L-05, L-06, X-06 | 1 slice, with B-14 |
| B-14 | **Ads & privacy** in Settings (#39): see or change the choice in one tap; a pointer to Android's "Delete advertising ID" | L-04, L-07 | (with B-13) |
| B-15 | **Free daily boost** for everyone, plus the simulator check E-9 | H-6 | ½ slice |
| B-16 | **Policy and Data safety v2** from THE DATA TABLE; AdMob settings (categories, rating) recorded with dated screenshots | L-15, P-14 | ½ slice, with B-17 |
| B-17 | **Network-capture test** on a real phone with a free capture app (e.g. PCAPdroid, open source — needs your OK to install, at v1.1) | E-4, E-6 | (with B-16) |

**v1.1 total:** about 3 slices, most of it the ads work that was planned anyway.

**v1.2:**

| ID | Build | Why | Time |
|---|---|---|---|
| B-18 | **Shop** (#22) on Play Billing: ownership read from Google Play at each launch; pending purchases (#24); acknowledgement in the same session; refunds removed at the next launch; restore | H-11, L-09 | 2 slices |
| B-19 | **Terms & refunds** page (#40) after the v1.2 advice; seller details in Help & complaints | L-11, L-15 | ½ slice + advice |

**Considered and not built** — with the event that would make each necessary:

| Item | Why not now | Needed when |
|---|---|---|
| Account-deletion flow | No accounts; Play's rule covers apps that let users create one (L-07, S05). Reset (#28) or uninstall deletes everything | We add accounts, a server or cloud save |
| Data-export path | We hold no player data. Emails are answered from the inbox; B-6 has the "what do you hold about me?" reply. [A] India's DPDP law gives a right to a summary, not to an export | Same as above |
| Moderation tools and a "report" button | Nothing a player makes reaches another player inside the app (L-08) | An in-app gallery, feed, chat, contest entries inside the app, or livery codes with free text |
| Server-side audit trail | No server. The trail is: dated decisions and tagged releases in git, consent texts in the repo, the filled release checklist (B-7), and the private complaints log (B-6) | A server |
| ID-based age checks | They collect far more than the game itself and cost money (AR-2) | The v1.1 advice says self-declaration isn't enough — then no ads in India at all |
| Server checks for purchases and ad rewards | They need a paid backend and storing purchase tokens (AR-3) | Purchase revenue above ~₹10,000/month **and** signs of refund abuse or fraud |

### 3. The data minimisation pass

**Field by field** — everything planned, and whether we need it. What we don't store can't leak, can't be demanded by anyone, and doesn't appear on a privacy form.

| Planned | Needed? | Decision |
|---|---|---|
| Company name (typed) | Yes: U-1 and the share card | **Keep, on the phone only;** guarded (H-7). "Suggest a name" means nobody has to type anything personal |
| Player's real name | No; never planned | **Never asked** |
| Progress, liveries, stats, settings | Yes | **Keep, on the phone only** |
| Clock checkpoints (wall time, time since boot, boot count) | Yes: offline earnings and clock checks | **Keep, on the phone only** |
| Auto Backup copy | Yes: phone changes | **Keep, end-to-end encrypted only** (P-4); the backup holds the save and nothing else |
| Share image | Only while sharing | **Cache only; deleted after; never backed up** (H-10) |
| Date of birth (Play's example asks day, month and year) | No: only "18+ or not" matters | **Year only (month if borderline); store only the band** |
| Consent "timestamp" (L-04) | A date is enough | **Version, choice, date, app version** |
| Firebase Analytics (v1.1): app-instance ID, events, coarse location | No | **Cut** (H-2) |
| AdMob data (v1.1): advertising ID, app set ID, IP, interactions, diagnostics | For revenue, from adults who want ads | **Keep only for 18+ who said yes, and only from their first ad tap** (H-5); "Basic" asks for non-personalised ads |
| Play Games: player ID, achievements, cloud saves | No | **Cut** (H-3) |
| Remote events file (every player's IP to GitHub) | No | **Cut** (H-4) |
| Purchase tokens in the save (L-09) | Only to avoid double grants | **Store a hash, not the token** |
| Crash reports | Yes | **Android vitals only;** no crash SDK |
| Device details in support emails | No | **Pre-fill the app version only** |
| Support emails | Yes: the complaints duty | **Delete 12 months after the case closes;** the log keeps no names [A: periods chosen here; change them if you prefer] |
| Tester emails | Yes: Play's closed test needs them | **Inside the Google Group only;** no separate list |
| Feedback-form identities | No | **Anonymous;** answers deleted 90 days after public launch |
| Per-player share links | No | **Never** (H-10) |
| Location, contacts, camera, microphone, photos, files | No | **Never** — no permission (H-1) |

#### THE DATA TABLE

> **Moved 2026-11-24 — don't edit this copy.** THE DATA TABLE now lives in [PRD.md §8](PRD.md#the-data-table), the only copy kept current; the privacy policy and the Data safety form are written from that one. Below is the DT v1 snapshot it started from.

| ID | What | Why | Where it's kept | Who else receives it (by name) | How long | Allowed by |
|---|---|---|---|---|---|---|
| **v1** | | | | | | |
| DT-1 | **Game save:** progress, coins, buses, liveries, the company name, stats, settings, clock checkpoints | To play and to resume | On the phone (app-private storage), plus 2 backup copies there | **Google**, through Android Auto Backup to the player's own Google Drive, end-to-end encrypted: unreadable to Google and to us (S19, S04). libGDX sends nothing | Until Reset or uninstall; the Drive copy follows Android's backup rules | The service needs it |
| DT-2 | **Share card:** a picture of the bus with the company name, the game's name and the Play link | So the player can show their bus | Phone cache; deleted after sharing | **Only the app the player picks** in Android's share sheet (e.g. WhatsApp, Instagram), under that app's terms. Not us | Minutes | The player's own tap |
| DT-3 | **Support and complaint emails:** address, name if given, message, attachments, app version | To answer, and to meet the complaints duty | The dedicated support inbox; the log keeps dates, category and outcome only | **Google** (Gmail) | Emails: 12 months after the case closes. Log: 3 years [A] | The service needs it (the player wrote to us) |
| DT-4 | **Closed-test data:** Google account emails in the test group; anonymous form answers; notes by tester number; screenshots testers choose to send | Play's required closed test | Google Groups, Play Console, Google Forms; the owner's notes | **Google** | Group: while tests run (members can leave any time). Answers and notes: 90 days after public launch | Consent (testers ask to join) |
| DT-5 | **Voice permissions:** name, signature, date | Proof we may use the voice | The owner's private files, never the repo | Nobody | As long as the recording ships | Consent |
| **v1.1 adds** | | | | | | |
| DT-6 | **Age band** (under 18 / 18+) and the date asked | Decides whether ad code may ever start | Inside the save (DT-1) | Nobody | Until uninstall; kept through Reset | The service needs it (children's rules) |
| DT-7 | **Ad choice record:** notice version, choice, date, app version | To remember the choice and show it | Inside the save (DT-1) | Nobody | Until changed or uninstalled | The service needs it |
| DT-8 | **What the ads SDK sends — only for 18+ players who said yes, from their first ad tap:** advertising ID, app set ID, IP address (approximate location), device and app info, ad interactions, diagnostics (L-06, S21) | To show rewarded ads, count them, pay us, stop fraud | Google's servers | **Google — Google Mobile Ads SDK (AdMob)**; personalised only for "Personalised" | Google's retention; the app keeps none of it | **Consent**, withdrawn in Settings → Ads & privacy |
| **v1.2 adds** | | | | | | |
| DT-9 | **Purchases:** on the phone, owned product IDs and token hashes; at Google, the order (ID, product, price, date) and the payment | To deliver what was bought, and for refunds | Inside the save (DT-1); Google Play; the owner sees orders in Play Console | **Google — Google Play Billing Library / Google Play.** Payment details stay with Google | Phone: until uninstall (restored from Google on reinstall). Google: its own rules | The service needs it (the sale) |

**SDKs, by name:** v1 — libGDX only, which sends nothing. v1.1 adds the Google Mobile Ads SDK. v1.2 adds the Google Play Billing Library. Nothing else; any new SDK (e.g. Google's in-app review) gets a row here before it ships (E-2).

**Not collected by us — listed so nobody is surprised:**
- Crash and ANR reports (Android vitals): Google collects them from phones whose owners turned on usage & diagnostics; we see summaries in Play Console [A].
- Play Console statistics (installs, active users, store visits by `utm_source`): aggregated by Google.
- Play reviews: public and Google's; we only reply (U-4).
- Visits to the privacy-policy page: GitHub, as the host, logs visitors' IP addresses; we can't see them [A].
- The owner's own address on the store page from v1.2 (L-12).

**What the forms say:**
- **Data safety, v1:** no data collected, none shared. DT-1 is end-to-end encrypted, DT-2 is a share the player starts, and DT-3 to DT-5 aren't collected by the app (S04, read 2026-11-24). Deletion answer: no accounts; Reset or uninstall deletes everything.
- **Data safety, v1.1:** collected and shared by the ads SDK for advertising, analytics and fraud prevention: device or other IDs, approximate location, app interactions, diagnostics. Optional; encrypted in transit [A: final answers from Google's AdMob disclosure page at v1.1].
- **Data safety, v1.2:** no new item. Google collects payment details itself, and the purchase record stays on the phone (S04 payments FAQ, read 2026-11-24) [A: recheck at v1.2].
- **Privacy policy:** one short section per DT row, in English and Tamil.

### 4. Where each rule is enforced

**We have no server and won't add one** (hard constraint: zero cost). Below, SERVER always means **Google's**: Play, AdMob, Gmail or GitHub doing something for us.

**For each device rule, the question is who gets hurt if someone breaks it.** There are no rankings, trades, chat or shared content, so a cheater changes only their own game. The rules that protect other people or the law (age, consent, ad content, data leaving the phone) aren't ones a player gains from breaking; our own bugs are the real risk, so those tests target our code.

- **Moved to a server:** the ad-rating limit, now set in the AdMob account (E-7), and purchase ownership, now read from Google Play's records (E-15).
- **Left on the device:** ad rewards, time checks and full purchase checks. Moving them needs a paid server of our own (AR-1, AR-3).
- **Can't move:** age (E-4, E-5). No server can know a player's age.

| ID | Rule | Enforced on | Who could get around it, and how | Test that proves it holds |
|---|---|---|---|---|
| E-1 | v1 sends nothing off the phone | DEVICE: no INTERNET permission, checked by the build (B-1) | Nobody, short of rebuilding the app | The build fails when the merged release manifest holds a permission outside the allow-list; a full session in airplane mode works |
| E-2 | No new permission or SDK slips in | DEVICE: the same build check; a new SDK also needs a DT row | Us, by adding a library | The build check runs on every build; release checklist (B-7) |
| E-3 | Backups are end-to-end encrypted and hold only the save | DEVICE: backup rules (`requireFlags="clientSideEncryption"`, save folder only) | Nobody; phones without a screen lock simply aren't backed up (AR-6) | Build check on the backup-rules file; `adb shell bmgr` backup and restore on a phone with a screen lock |
| E-4 (v1.1) | No ad code runs and nothing reaches Google's ad servers unless the age band is 18+ **and** the player chose Personalised or Basic | DEVICE: the ads module is created only after both checks | A child who says "18+" (AR-2). Otherwise only our bug, or the SDK starting itself at launch: AdMob's quick start (read 2026-11-24) says to initialise after consent is handled, but whether the SDK sends anything before that is UNVERIFIED | Unit test with a fake ads provider: zero calls for under-18, unknown and "No ads". **Network capture on a real phone (B-17):** no ad traffic for those players, and none before the choice. A release gate |
| E-5 (v1.1) | The age question is neutral and asked once; unknown = under 18 | DEVICE | Clearing app data and answering again (AR-2) | UI test: no default and no reward visible before the answer; app killed on the screen → asked again, no ads offered; updating from v1 shows it before the depot; Reset keeps the band |
| E-6 (v1.1) | Taking back the ad choice is as easy as giving it | DEVICE | — | UI test: Settings → Ads & privacy → changed in ≤2 taps; after "No ads" and a relaunch, the capture shows no ad traffic |
| E-7 (v1.1) | No gambling or money-game ads; ads within the game's content rating | **SERVER (AdMob):** category blocks and the ad-rating limit in the account [A: both AdMob controls T4; confirm in the console]. DEVICE: the same limit on each request | Advertisers who mislabel their ads (AR-11) | The release checklist keeps dated screenshots of the AdMob settings; a monthly look at AdMob's ad review centre; block on sight |
| E-8 (v1.1) | A reward only after a finished ad, exactly once | DEVICE | A modded app can grant rewards without ads; only that player gains (AR-3) | Fake-provider unit tests: finished → 1 grant; closed early → 0; callback twice → 1 |
| E-9 (v1.1) | Ads never gate progress; no-ads players aren't far behind | DEVICE (economy JSON) | — | Simulator: the no-ads path reaches the first prestige within 1.25× the ad-watcher's time |
| E-10 | Players can't bend time | DEVICE: time since boot, the 4 h cap, a new date plus ≥20 h for dailies | Changing the clock or restoring old saves; only their own game (AR-1) | Unit tests: clock backwards → 0; jump forward → capped at 4 h; reboot with a changed clock → capped |
| E-11 | No save is lost or silently overwritten | DEVICE | — (it protects players) | Kill-during-save test (M1); damaged, NaN and newer-version save files → the last good backup loads, or #32 shows and nothing is written |
| E-12 | Typed text is clean | DEVICE (B-3) | Creative spellings the list misses; the text reaches others only through the player's own share (AR-10) | Unit tests: blocked words in English, Tamil and Tanglish, also spaced out, with look-alike letters or hidden characters → refused; a must-pass list ("Tatabad Travels", everyday Tamil names) → accepted; control and direction characters removed; length counted in Tamil letters |
| E-13 | The share link carries no player identifier | DEVICE | — | Unit test: the link equals the fixed constant |
| E-14 (LATER) | Livery codes carry only colours and pattern IDs | DEVICE: a strict parser | Hand-made codes: refused unless every ID is valid | Fuzz test: random and oversized codes never crash and never apply unknown IDs |
| E-15 (v1.2) | Players get exactly what they paid for, and lose it after a refund | **SERVER (Google Play) is the truth;** DEVICE caches it for offline play | Rooted phones with billing spoofers can unlock cosmetics (AR-3) | Play licence testers: buy → granted; slow test card → pending, nothing granted until paid; refund in Play Console → gone at the next launch; reinstall → restored; every purchase acknowledged in the same session |
| E-16 (v1.2) | Nothing sold is coins or random; nothing bought can be risked | **SERVER (the Play Console catalogue)** + DEVICE (the product-to-item map) | Only us, under revenue pressure | Unit test: no product grants coins or anything random; the release checklist compares the catalogue with the map |
| E-17 | India only | **SERVER (Google Play's country list)** | VPNs, foreign accounts, APK mirror sites (AR-8) | Release checklist: country list = India |
| E-18 | Complaints acknowledged within 48 h and resolved within 30 days | **SERVER (Gmail auto-reply)** + OWNER (weekly check, the log) | Emails lost to the spam folder | A test complaint before each release gets the auto-reply; a weekly log check |
| E-19 | Policy, Data safety form and app say the same thing | OWNER (release checklist) | — | Checklist: policy version = DT version; Data safety updated before the upload that changes data |
| E-20 | No secrets or personal data in the public repo | **SERVER (GitHub secret scanning)** + .gitignore | Us, by mistake | Push protection on; the checklist searches the repo for keystores and email addresses before each release |

### 5. The things we are accepting

Each is a decision, dated 2026-11-24. If a "revisit" event happens, it comes back here first.

| ID | We accept | Why — and what the safe option would cost | We revisit if |
|---|---|---|---|
| AR-1 | Players can cheat their own game: edited saves, clock tricks, modded APKs | Stopping it needs a server; nobody else is affected (no rankings, trading or chat) | We add anything shared between players |
| AR-2 (v1.1) | Age is self-declared: a child can say "18+", see ads, and send AdMob the data in DT-8 | ID-based checks collect far more than the game itself and cost money. Softened by H-5 and H-6: a neutral question, asked once, with nothing visible to gain | The v1.1 advice says self-declaration isn't enough → no ads in India, purchases only |
| AR-3 (v1.1, v1.2) | Free rewards and cosmetics on rooted or modded phones | Server checks need a paid backend and storing purchase tokens; only cosmetics and boosts are at stake (R-36) | Purchase revenue above ~₹10,000/month, and refunds or fake orders appear |
| AR-4 (v1.1) | No central record of consent. Our proof is the dated notice text in git, the release tags and the on-device record | No server. Under DPDP the burden of proof is ours (s.6(10), T4) | The v1.1 advice says it isn't enough |
| AR-5 (v1.2) | The owner's home address is public on Google Play | Decided 2026-11-24 (L-12); the organisation route costs ~₹9,500–₹22,000 in the first year | The owner changes their mind |
| AR-6 | Phones without a screen lock get no backup, so a reset or a new phone loses progress | Encryption keeps "no data collected" true (P-4); the Help answer tells players | Lost-progress complaints pile up |
| AR-7 | Uninstalling loses progress, apart from Auto Backup | No accounts and no cloud save (H-3) | Same |
| AR-8 | People outside India play through VPNs or APK mirror sites | Not targeted and nothing sold to them; no GDPR or COPPA work (P-1) | We add a country (a legal check first) |
| AR-9 | Clones, re-uploads and reskins on other stores | Can't be prevented; Play's IP complaint form is free for copies on Play | A clone appears on Google Play |
| AR-10 | The name filter misses things, so a rude or real-brand name can reach a shared card | Only the player shares it; the filter catches the common cases (R-31) | A complaint from a real company or the public |
| AR-11 (v1.1) | A money-game ad slips past AdMob's blocks — an offence under the 2025 gaming law (L-10) | Blocks and monthly checks are what ad networks offer; only "no ads" is certain | Any such ad is seen: block it at once and recheck the categories |
| AR-12 | We see little: no funnels, no first-session drop-off, the 18+ share only estimated, crash detail only from opted-in phones | Each extra insight means another SDK and more data, much of it from children (H-2) | The §7 checks fail and Play Console plus the closed test can't say why |
| AR-13 | One person, one personal Play account, one inbox | Zero cost. The auto-reply covers the 48 h acknowledgement; resolving within 30 days still needs you | Revenue that pays for help or an organisation account |

**Where the safe option costs too much, the honest trade is to accept.** AR-1 to AR-4 each have a safe option: a server, ID checks, a backend or central consent records. Each would cost money, collect more personal data, or both. For a single-player offline game earning ₹0 so far, that's the wrong trade today. The "revisit" column says when it stops being the wrong trade.
