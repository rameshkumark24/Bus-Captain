# Bus Captain — Technical Requirements (TRD)

> **Status:** written 2026-12-09 from [PRD.md](PRD.md) (the source of truth), the Hardening decisions in [IDEA.md](IDEA.md) (where each rule is enforced) and [RESEARCH.md](RESEARCH.md) (what the law forces on data). It says **how** we build what the PRD describes. Where it disagrees with the PRD, the PRD wins: change the PRD first, then this file.
> **One decision needs the owner's yes before Milestone 0:** TD-2 replaces **libGDX** with **Kotlin + Jetpack Compose**. That reverses IDEA's "Engine: libGDX (Java) [F]". Everything else here works with either engine; §1.3 says what changes if libGDX stays.
> **Changing it:** decisions are appended to the Decision log at the end, never overwritten.

**Labels.** **[A]** = an assumption; correct it if wrong. **[Q]** = open; listed at the end. **from memory** = a version, limit or behaviour not re-checked today. **(TS-n)** = a source in the table at the end, read 2026-12-09; every web source is the vendor's own page (tier T1), and TS-41 is this PC, checked locally. **N-n** = a number from §0; later sections cite it where it decides something. **TD-n** = a Decision log entry. PRD IDs (F-, DR-, C-, DT-, Q-) and Hardening IDs (H-, B-, E-, AR-) mean what they mean there.

**At a glance**
- **Android only**, one native Kotlin app. Every rule of the game runs on the phone. There is **no server of ours in any version**: Google is the only server (Play; AdMob from v1.1; Play Billing from v1.2).
- **Your defaults:** none of the six fits this game, for reasons the PRD forces (§1.2). Kotlin + Jetpack Compose replaces Expo, and also replaces IDEA's libGDX (§1.3).
- **Cost at 1,000 daily players: ₹0 a month.** From v1.2, Google keeps 15% of purchases.
- **The phone never decides** real prices, who owns a purchase, which countries get the game, or which permissions the app has (§2.2).
- **The first thing to break at 10× is your reply time** (reviews and complaints), not the code (§12).

---

## 0. ⭐ The numbers

Everything below is sized from these. User numbers come from IDEA's Business verdict (§2 and §4, likely case), so this file and the business case can't drift apart. Device numbers come from the PRD's acceptance criteria. Where neither says, the number is marked [A].

### Users and load

| ID | Number | Likely (worst – best) | Arithmetic |
|---|---|---|---|
| N-1 | Testers before launch | 12–20 | Play: ≥ 12 testers opted in for 14 days in a row (TS-29). P-13 recruits ~20 |
| N-2 | Installs on public-launch day | ~300 | ~200 from testers' circles + ~100 from Play search (IDEA §2, both [A]) |
| N-3 | Installs a day, steady | **111** (5 – 715) | IDEA §4: 3,330 a month ÷ 30. Worst 165 ÷ 30; best 21,450 ÷ 30 |
| N-4 | Installs after one year | **≈ 40,700** (2,000 – 260,000) | IDEA §2 |
| N-5 | **Daily players (DAU)** | **444** (14 – 5,720) | installs a month × 4 active days ÷ 30 (IDEA §4). The ₹10,000 bar needs ≈ 1,150 |
| N-6 | Monthly players (28-day) | ≈ 2,960 | DAU ÷ 0.15, the PRD §12 pass mark [A] |
| N-7 | Sessions a day | ≈ 1,800 (56 – 22,900) | DAU × 4 short sessions a day [A] |
| N-8 | **Requests to servers of ours** | **0 a day, 0 a second, in every version** | there is no server of ours (§2) |
| N-9 | Network requests of any kind, v1 | **0** | v1 has no INTERNET permission (F18) |
| N-10 | Requests to Google, v1.1 (ads) | ≈ 270 ad loads a day; busiest minute ≈ 0.7 (≈ 0.01 a second). Best case ≈ 3,400 a day, ≈ 9 a minute | 444 × 50% adults × 60% who choose ads [A] × 2 views (IDEA §4). **Busiest minute = a day's traffic × 15% in the busiest evening hour ÷ 60** [A] |
| N-11 | Requests to Google Play, v1.2 | ≈ 1,800 ownership checks a day; busiest minute ≈ 4.5 (≈ 0.07 a second). Best ≈ 57 a minute (≈ 1 a second) | one check per session start (TS-13), same peak factor |
| N-12 | Purchases a month, v1.2 | ≈ 24 | 2,960 monthly players × 0.8% (IDEA §4) |
| N-13 | **The phone's own work** — the real load | 10 game ticks a second; 30–60 frames a second; at most 2 save writes a minute | §3.5 |

What the load numbers mean: Google carries all the network traffic, at levels too small to matter to it. The design work is on the phone (N-13 to N-21), not on servers.

### Data

| ID | Number | Value | Arithmetic |
|---|---|---|---|
| N-14 | **Save size** | typical ≈ 12 KB; **hard cap 64 KB** (a test fails above it) | v1 maxima [A]: ≤ 60 buses × ~150 B ≈ 9 KB, plus 9 routes, 3 cities, stats, settings and the clock checkpoint ≈ 2 KB |
| N-15 | Data on one phone | ≤ 192 KB of saves; ≤ 2 MB share card for a few minutes | main + 2 backups × 64 KB |
| N-16 | Data in total after a year | **Ours: 0 bytes, 0 rows.** Players' phones ≤ 7.8 GB in all; their own Google Drives ≤ 2.6 GB in all; the support inbox ≈ 35 MB | 40,700 × 192 KB; 40,700 × 64 KB; ~2 emails a day [A] × 365 × ~50 KB |
| N-17 | Auto Backup against its quota | ≤ 64 KB of 25 MB (0.26%) | quota from TS-20 |
| N-18 | **Download size** | **≤ 40 MB** (F17). Budget [A]: code and libraries ≤ 6 MB · fonts ≤ 1 · art ≤ 20 · audio ≤ 8 · spare 5 | |
| N-19 | Memory | The low-end target allows a 192 MB heap (the LowEnd_A9 emulator on this PC is set to that, TS-41). Budget [A]: ≤ 120 MB heap, of which ≤ 48 MB bitmaps | |

### Speed, downtime and staleness

| ID | Number | Value |
|---|---|---|
| N-20 | **How fast, p95 on the 2–3 GB test phone** | Cold start to the depot ≤ **3 s** (F17) · first payout ≤ **10 s** after the depot appears (F2) · idle frame ≤ **33 ms** = 30 fps (F2) · tap to visible response ≤ **100 ms** [A] · language switch ≤ 250 ms [A] · save write ≤ 50 ms, **never on the UI thread** [A] · load and migrate at start ≤ 150 ms [A] · Welcome back worked out ≤ 50 ms [A] · share card made ≤ 1.5 s, with a spinner [A] |
| N-21 | **How long it may be down** | **The game: never.** It is offline (F18). If Google is down, v1 notices nothing. v1.1 says "no ad right now", and the free daily boost still works. v1.2's shop says "Google Play isn't reachable", and owned items keep working |
| N-22 | Progress a crash may lose | ≤ 30 s of ordinary play [A]. **Zero** for prestige, Reset, settings, (v1.1) age band and ad choice, (v1.2) a purchase, and Welcome back: each is saved before it shows as done (DR-14, DR-21) |
| N-23 | Owner's time | ≤ 10 h a week (PRD) |

| May be stale | By how much | Must never be stale |
|---|---|---|
| Income per second on screen | ≤ 250 ms (redrawn 4 times a second) | Coins after a spend: one copy in memory, so screens can't disagree |
| Bus positions on the depot and map | one frame | The age band and ad choice: saved before the next ad decision reads them |
| Ownership of bought items while offline | until the next launch with a connection (H-11) | A purchase grant: saved before it is acknowledged |
| A refund | until the next launch with a connection (no webhook, §3.5) | A prestige or a Reset: one write, all or nothing |
| Play Console and AdMob numbers | hours to days (Google's) | The "newer save" refusal (#32): checked before anything is written |

---

## 1. The stack

### 1.1 Platform, and how it is built, run and tested on your machine

**v1 ships on Android only** (phones and tablets), through Google Play, in India. **No iOS:** Apple's developer programme costs US$99 a year (TS-38), which breaks the ₹0 rule; you have no Mac or iPhone; and the PRD says no iOS. If iOS ever comes, it needs the US$99, a Mac (or a rented cloud Mac) and a real iPhone. The game core (§3.2) is plain Kotlin and would carry over; the screens would not.

**Your machine** (checked 2026-12-09, TS-41): Windows 11, AMD Ryzen 7 7435HS (8 cores), 15.8 GB RAM, 94 GB free. Android Studio is installed (2025.3.2 [A, read from its build number]), with SDK platforms 35, 36 and 36.1, build tools 36.1.0, the emulator, and two emulators already set up: **LowEnd_A9** (Android 9, 2 GB RAM, 192 MB heap, 720×1280) and **Medium_Phone_API_36.1**. That is enough to build and test everything in this file.

| Step | How | Where |
|---|---|---|
| Build | Gradle 9.6 + Android Gradle Plugin 9.5, with the JDK 21 that ships inside Android Studio → a debug APK or a release AAB | this PC; GitHub Actions re-runs every build and test on each push, free for a public repo (TS-30) |
| Run | Android Studio's Run button, to your phone over USB or Wi-Fi debugging, or to the emulators | your 2–3 GB phone; LowEnd_A9 stands in until the phone is at hand |
| Test automatically | JVM unit tests, the balance simulator, and screenshots of every screen in English and Tamil (Robolectric + Roborazzi) | this PC and GitHub Actions |
| Test on a device | instrumented tests; kill-during-save; backup and restore with `adb shell bmgr`; a full session in airplane mode; startup and frame timing (Macrobenchmark) | your phone, LowEnd_A9 |
| Test through Google | internal testing track → pre-launch report (free) → closed test with 12+ testers for 14 days (TS-29) | Play Console |
| Release | a signed AAB built on this PC. The upload key lives **outside the repo** (C-12); Play App Signing keeps the app signing key | this PC → Play Console |

**To install, with your OK** (asked at the end): an Android Studio update to the current stable, Rabbit 3 | 2026.2.3 (TS-4), because AGP 9.5 may need a newer Studio than 2025.3.2 [A]; and an Android 7.0 (API 24) emulator image, to test the lowest supported Android (TD-8). At the first build, Gradle downloads the libraries in §1.4 into its cache.

### 1.2 Your defaults, one by one

Your brief asked me to argue against any default that fits this app badly. Each verdict below traces to the PRD.

| Your default | Verdict | Why, from the PRD | Free tier today | At 1,000 daily players |
|---|---|---|---|---|
| **Expo (React Native) + TypeScript** | **No.** The closest runner-up only if you would rather read TypeScript than Kotlin | Tamil would render right, because React Native uses Android's own text. But every phone also carries a JavaScript engine and native libraries: more memory on 2 GB phones (N-19), more download (N-18), and `.so` files that bring the 16 KB rule (TS-19). Ads and billing arrive through community wrappers, which must keep pace with Google's yearly deadlines (TS-12). Its template adds the INTERNET permission (from memory), so v1 would fight it (F18) | Free plan: 15 Android + 15 iOS builds a month, low-priority queue, updates to 1,000 monthly users (TS-32). EAS builds on your own machine: **not supported on Windows** (TS-33) | — |
| **Expo Router** | No | It routes URLs and deep links. This game has none (§7), and its 15 screens are mostly panels over one depot | free | — |
| **TanStack Query** | No | It caches *server* state. There is none (§2, N-8) | free | — |
| **Supabase** | **No** | No server and no accounts (F18, DR-30, DR-31, H-3). A database of players would make you a Data Fiduciary for children's data under India's DPDP law, with verifiable parental consent (L-01, L-05). It would also put INTERNET into v1 and add rows to THE DATA TABLE | Free: 2 projects, 500 MB database, 50,000 monthly users, 5 GB egress — and **free projects are paused after 1 week of inactivity** (TS-34, TS-35) | Free on paper; but a paused project breaks every phone that depends on it |
| **Sentry** | **No** | "No analytics or crash SDK in any version" (H-2, PRD §5). Android vitals already gives crash and ANR clusters, with stack traces, free and with no SDK (§10) | Developer plan: free, 1 user, 5,000 errors a month, no extra volume allowed on the free plan (TS-36). Team: US$29 a month | — |
| **EAS Build** | No | This PC builds Android for free, with no queue. 15 free builds a month would run out in busy milestone weeks | see Expo | — |
| **EAS Update** (over-the-air) | **No** | v1 can't reach the internet (F18). "What Google reviewed is what runs" is part of the trust promise. Play allows downloaded code only if it is interpreted, like JavaScript (TS-39) | updates to 1,000 monthly users | ≈ 6,700 monthly players (1,000 ÷ 0.15) is past the free 1,000: **Starter US$19 a month + usage** (TS-32) |
| RevenueCat (from your tools list) | Not now | A server between you and Google that receives every purchase, an app user ID and device data: a new processor and a new DATA TABLE row, to solve problems we don't have (subscriptions, iOS). Google's own records already decide ownership (H-11) | free up to US$2,500 monthly tracked revenue, then 1% (TS-37) | free: ≈ ₹4,500 ≈ US$48 tracked a month (₹0.15 per daily player per day from IDEA §4 × 1,000 × 30, at IDEA's ₹93.5 = US$1) |

### 1.3 The engine — the one real choice

Three PRD demands decide it. **Tamil must be joined correctly everywhere: broken Tamil is a release blocker** (F1, U-5). **Tamil must type with the phone's own keyboard** (F11). **It must hold 30 fps on a 2–3 GB phone within 40 MB** (F2, F17). Scored against the PRD:

| PRD demand | **Kotlin + Jetpack Compose** | libGDX (IDEA's choice) | Expo / React Native | Flutter + Flame |
|---|---|---|---|---|
| F1: Tamil joined right (கொ, கோ, கௌ, க்ஷ, ஸ்ரீ) | Android's own text engine; nothing to build | **Not supported.** We would build a text path that draws with Android's engine into textures. RESEARCH's top risk: R-02, score 25 | Android's own text ✓ | its own engine with HarfBuzz ✓ |
| F11: Tamil typing | Android's own text field ✓ | NativeOnscreenKeyboard (1.14.1+), then our text path (R-18) | ✓ | ✓ |
| F1: text survives Android dropping graphics memory | not our problem | we must redraw every cached text texture (R-25) | ✓ | ✓ |
| F2/F17: 30 fps idle on 2–3 GB | ✓ for a side-view diorama with ~20–60 moving sprites [A: M0 measures it] | ✓✓ built for this | ✓ with Skia and Reanimated, heavier | ✓ |
| N-18: ≤ 40 MB | smallest: no engine, no native code | small; native code for each processor type | + JavaScript engine and native libraries | + engine (from memory: ~5 MB per processor type) |
| 16 KB rule: updates that don't support it can't be released from 1 Feb 2027 (TS-19) | **nothing to do**: Kotlin/Java-only apps already support it (TS-19) | current libGDX is fine; check every release (R-20) | check every release | check every release |
| F18: no INTERNET; we control the merged manifest | ✓ | ✓ | template adds it (from memory) | none by default (from memory) |
| v1.1/v1.2: Google's ads and billing SDKs | called directly: Google's own Android libraries | called directly (Android side) | community wrappers | Google's own Flutter plugins |
| 15 screens of panels, lists, settings, insets, back gesture (F14, F17, R-12) | ✓✓ made for this | scene2d.ui plus our text path; insets and predictive back by hand | ✓ | ✓ |
| Screen readers and font scaling | built in | none | ✓ | ✓ |
| Tamil checked on the PC, without a phone | screenshot tests use Android's real text stack [A: M0 proves it] | the desktop backend draws Tamil with Java2D, not what phones draw | snapshot tests don't draw text | golden tests ✓ |
| Language you would read | Kotlin (close to Java) | Java | TypeScript | Dart |

**Choice: Kotlin + Jetpack Compose (TD-2).**
- **Tiebreaker against libGDX:** the riskiest thing in this project, broken Tamil, exists only because libGDX can't shape text. With Compose it becomes Android's job.
- **Tiebreaker against Flutter,** the closest alternative: the fewest layers between the game and Google. Ads and billing are Google's own Android libraries, with no plugin in between, and there is no native code to keep 16 KB-aligned. You also know Java, and Kotlin reads like it.

**What we give up:**
- libGDX's desktop window for quick play on the PC. We get Compose previews and the two emulators instead.
- A game toolkit (sprite batching, particle editor). A diorama of ~60 sprites needs little of it.
- Easy iOS reuse. None is planned.

**If you keep libGDX:** the rest of this file stands unchanged: no server, the save format, clocks, backups, build guards, the ads and billing modules. Only the UI layer in §3 changes. It becomes libGDX plus the texture path for Tamil (R-02), the native keyboard (R-18) and redrawing after graphics loss (R-25), and M0's spike decides whether that path works. The choice is free before M0 and expensive after M1 (§11).

### 1.4 The chosen stack

Versions were read 2026-12-09. "At 1,000" means 1,000 daily players.

| Layer | Choice | Why (PRD, numbers) | Cost now · at 1,000 | Free limit · past it |
|---|---|---|---|---|
| Language | **Kotlin 2.4.21**. 2.5.0 came out on 2 Dec 2026; move to it after its first patch (TS-2) | Compose needs Kotlin; reads like Java | ₹0 · ₹0 | open source (Apache-2.0) |
| UI and depot drawing | **Jetpack Compose**, BOM 2026.12.00 → Compose UI 1.13.1 (TS-1) | F1, F11, F14, F17; Canvas drawing for the depot and map | ₹0 · ₹0 | Apache-2.0 |
| Screens and back gesture | **Navigation 3** 1.2.2, stable (TS-5) | we own the back stack; predictive back (F17, R-12) | ₹0 | Apache-2.0 |
| Game core | a plain Kotlin/JVM module with no Android code (§3.2) | one rule set for play, offline earnings, the simulator and the tests (DR-7) | ₹0 | — |
| Saves | **kotlinx.serialization 1.13.0** (TS-6) JSON + our own SaveStore (§4) | DR-13–17; N-14 | ₹0 | Apache-2.0 |
| Background work | kotlinx.coroutines | the save thread; the share card | ₹0 | Apache-2.0 |
| Build | **Gradle 9.6 + AGP 9.5** (supports up to API 37) (TS-3) | targetSdk 36 is required for uploads since 31 Aug 2026 (TS-18) | ₹0 | — |
| Android levels | **minSdk 24 · targetSdk 36 · compileSdk 36** | 24 = the ads SDK's floor (TS-15, TS-16); 36 = Play's rule (TS-18). `appCategory="game"` keeps portrait on tablets (TS-28) | ₹0 | raising minSdk later strands older phones on an old build (§6) |
| Tests | JUnit; **Robolectric 4.18.1** (TS-7); **Roborazzi 1.81.0** (TS-8); Compose UI tests; Macrobenchmark | F1 screenshots; F13 saves; F17 timing | ₹0 | build-time only, never shipped |
| CI | **GitHub Actions** | every push runs every test | ₹0 · ₹0 | standard runners are free in public repos (TS-30) |
| Website | **GitHub Pages**: privacy policy in English and Tamil, help text | C-1 | ₹0 · ₹0 | site ≤ 1 GB; 100 GB a month soft bandwidth; not for e-commerce sites (TS-31). Use at 10×: ≈ 27 MB a month |
| Crashes and ANRs | **Android vitals** in Play Console | H-2; PRD §12 check 3 | ₹0 | data only from phones that opted in to usage & diagnostics (TS-25) |
| Player numbers | Play Console statistics: daily users, 28-day users, retention, time per daily user (TS-26) | PRD §12 checks 1–2 | ₹0 | — |
| Fonts | Noto Sans Tamil + one Latin font, both OFL, bundled | F1; C-9 | ₹0 | OFL |
| Support | a dedicated Gmail address: filter + auto-reply | C-3, C-4 | ₹0 | 15 GB mailbox (from memory); emails are deleted after 12 months anyway (DT-3) |
| Backup | Android Auto Backup | F13, DR-18 | ₹0 | 25 MB per app; it doesn't count against the player's Drive (TS-20). Past 25 MB nothing is backed up, but N-17 is 0.26% of that |
| v1.1 ads | **Google Mobile Ads SDK**: today "legacy" 25.5.0, minSdk 24 (TS-15, TS-16). Pick Google's then-current artifact at v1.1 [Q] | PRD §5; DR-33 | ₹0; Google keeps its share of ad income | — |
| v1.2 billing | **Play Billing Library 9.2.1** (TS-11). Uploads may use version 9 until 31 Aug 2028 (TS-12) | C-32, C-33 | Google keeps **15%** of the first US$1M a year, once enrolled (TS-40) | — |

**Not in the stack, on purpose:**
- no dependency-injection framework (one small app needs only one hand-written container);
- no database (§4.1);
- no image-loading library (all art is in the APK);
- no WorkManager in v1 (it brings its own permissions, and there is no background work).

### 1.5 Build guards

The build stops, rather than shipping, when any of these fails (B-1, C-11, C-13, DR-37):

| ID | Guard | Enforces |
|---|---|---|
| G-1 | **Permission allow-list** on the merged release manifest. v1 list [A: read from the first merged manifest at M0, then frozen]: `android.permission.VIBRATE` (F16) and `io.github.rameshkumark24.busgame.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` (added by AndroidX Core; private to the app; from memory). **INTERNET fails the build.** v1.1's list is set once from what the ads SDK needs, then frozen (H-1) | F18, E-1, E-2 |
| G-2 | **Exported components:** only the launcher activity, plus AndroidX's ProfileInstallReceiver, which only `adb` can call (from memory) [A: confirm at M0]. **No intent filter that opens a URL** (no deep links, §7) | §4.6, §7 |
| G-3 | **Backup:** the application attributes and both rule files back up only `save/main.bcsave`, with the encryption conditions; a unit test checks the agent's decision for every Android level (§4.6) | DR-18, E-3 |
| G-4 | **No native code in v1:** no `.so` file in the AAB, so the 16 KB rule is met by construction (TS-19). A `.so` appearing fails the build until checked | C-13 |
| G-5 | **Licences:** Cash App's Licensee plugin (Apache-2.0) allows only Apache-2.0, MIT and BSD code licences, and OFL for fonts. **GPL or AGPL fails** | DR-37, C-9 |
| G-6 | **Size:** the universal release APK ≤ 40 MB. It is larger than what any one phone downloads, so passing it passes F17 [A] | F17, N-18 |
| G-7 | **No logs in release:** R8 strips Android logging; a test checks it (§10) | DR-31 |
| G-8 | **Share link** equals the one constant | E-13, DR-29 |
| G-9 | **Screenshots:** Roborazzi compares every screen in English and Tamil with the approved images | F1 |
| G-10 | **Strings:** a missing Tamil string is a lint error | F1, U-5 |

---

## 2. The shape

### 2.1 What runs where

| Runs on | What |
|---|---|
| **The phone** (all of the game) | Rules, economy, game day, offline earnings, clock checks, saves and on-phone backups, the name guard, livery, share card, settings and help text. From v1.1, the age and ad-choice gates. From v1.2, a cache of what Google says the player owns |
| **Google**, the only server (IDEA Hardening §4 calls this SERVER) | **Play:** installs, updates, the country list (E-17), the content rating. **Android Auto Backup:** storage in the player's own Drive. **v1.1 AdMob:** ads, the ad-rating limit and category blocks (E-7). **v1.2 Play:** prices, payment, ownership, refunds (E-15), the product catalogue (E-16). **Play Console:** statistics and Android vitals |
| **Your tools** | GitHub (code, CI, Pages, secret scanning, E-20); Gmail auto-reply (E-18) |
| **Nowhere** | An API, database server, cache, queue, scheduled job, webhook or push service of ours (N-8) |

**Why there is no server.** N-8 is zero: there is nothing for one to serve. A server would also:
- cost money, against the ₹0 rule;
- make you a Data Fiduciary for children's data (L-01, L-05);
- force the INTERNET permission on v1 (F18);
- open the very leaks §4.5 exists to rule out.

### 2.2 What the phone must never decide

| Decision | Decided by | Why not the phone | How it holds |
|---|---|---|---|
| What a real-money item costs (v1.2) | Google Play: the price set in Play Console, shown as Google's own price text | A price from our code could differ from what Google charges, and India's e-commerce rules want the real price shown (L-09) | The shop shows only Google's price text; there are no rupee amounts in code or strings |
| Whether a player owns a bought item (v1.2) | Google Play's records (H-11, C-33) | A modded app could claim anything | Re-read at every launch with a connection; the phone keeps only product IDs and token fingerprints (DR-34) |
| Refunds and revocations (v1.2) | Google Play | — | Refunded items go at the next launch with a connection |
| Which countries get the game | Play's country list (E-17) | — | Release checklist: India only |
| Which permissions the app has | The build (G-1), then Android itself | A library could add INTERNET silently | The build fails; without the permission, Android gives the app no network access at all |
| Which ad categories and ratings may appear (v1.1) | The AdMob account (E-7), plus the same limit on each request | The phone can only ask | Dated screenshots in the release checklist; a monthly look at AdMob's ad review centre |
| What the store page says, and the content rating | Play Console | — | Release checklist |

### 2.3 What the phone does decide, and why that's accepted

| The phone decides | A cheat would | Who gets hurt | Accepted as |
|---|---|---|---|
| Coins, upgrades, offline earnings, prestige | edit the save or move the clock | only the cheater's own game: there are no rankings, trades or chat | AR-1 |
| Ad rewards and the free daily boost (v1.1) | grant rewards from a modded app | only the cheater; we lose a few paise | AR-3 |
| Bought cosmetics while offline (v1.2) | spoof billing on a rooted phone | we lose a sale of a cosmetic | AR-3; Google recommends checking purchases on a server (TS-14), which we don't have |
| The age band (v1.1) | answer "18+" as a child | the child's data reaches AdMob (DT-8) | AR-2. No server can know a player's age |
| The name guard | spell around it | a card the player chooses to share | AR-10 |

---

## 3. The components

### 3.1 Every part, and what calls what

Two pictures, so each stays readable at the width of a laptop screen. The first shows what is inside the game; the second shows what the game talks to.

**Inside the game.** All of it runs on the player's phone.

```mermaid
flowchart LR
  UI["UI: Jetpack Compose screens<br/>+ depot and map drawing"]
  CORE["Game core: plain Kotlin<br/>rules, economy, clocks, name guard,<br/>save format and migrations"]
  STORE["SaveStore: main save + 2 backups<br/>app-private files"]
  AGENT["SaveBackupAgent<br/>main save only, encrypted only"]
  CARD["Share card maker<br/>cache/share"]
  ADS["Ads module, v1.1<br/>Google Mobile Ads SDK"]
  BILL["Billing module, v1.2<br/>Play Billing Library"]
  UI --> CORE
  CORE --> STORE
  STORE --- AGENT
  UI --> CARD
  UI -.->|only 18+ who chose ads| ADS
  UI --> BILL
```

**What the game talks to.** Only the five parts on the left ever reach outside the app. The game core and SaveStore never do.

```mermaid
flowchart LR
  subgraph APP["The game, on the phone"]
    AGENT["SaveBackupAgent"]
    CARD["Share card maker"]
    BILL["Billing module, v1.2"]
    ADS["Ads module, v1.1"]
    UI["UI"]
  end
  subgraph OS["Android"]
    BM["Backup Manager"]
    SHEET["Share sheet"]
    PSAPP["Play Store app"]
    DIAG["Crash and ANR reports<br/>from opted-in phones"]
  end
  subgraph GOOGLE["Google: the only server"]
    DRIVE["Player's own Google Drive<br/>end-to-end encrypted copy"]
    PLAY["Google Play<br/>prices, orders, ownership, refunds"]
    ADMOB["AdMob ad servers"]
    CONSOLE["Play Console<br/>statistics and Android vitals"]
  end
  subgraph OWNER["Owner's free tools"]
    GH["GitHub: repo, Actions CI,<br/>Pages privacy policy"]
    MAIL["Support inbox: Gmail<br/>filter and auto-reply"]
  end
  OTHER["App the player picks<br/>WhatsApp, Instagram and others"]
  NONE["Not present in any version:<br/>our API, database server, cache,<br/>queue, scheduled jobs, webhooks, push"]
  AGENT --> BM --> DRIVE
  CARD --> SHEET --> OTHER
  BILL <--> PSAPP <--> PLAY
  ADS <--> ADMOB
  DIAG --> CONSOLE
  PLAY --> CONSOLE
  UI -.->|browser opens the policy| GH
  UI -.->|mail app opens| MAIL
```

The parts the brief asked about that don't exist here:

| Part | Here |
|---|---|
| The API | **none** (§5.1) |
| The database | **the save file** (§4) |
| File storage | the app's private storage, plus the cache folder for the share card |
| Cache | memory only |
| Background jobs | on the phone: the save thread; Android's Backup Manager |
| Push | **none, ever** (H-15) |
| Third parties | listed in §9 |

### 3.2 Modules

```
Bus-Captain/
  core/      Kotlin/JVM library. Rules, economy, game day, offline earnings, clocks,
             name guard, number formats, save format + migrations. No Android imports.
  app/       The Android app. Compose screens, depot and map drawing, SaveStore (files),
             SaveBackupAgent, share card, sound, settings, help.
  tools/sim/ Kotlin/JVM command-line balance simulator (pacing targets, PRD §3). Runs on
             this PC and in CI, on the same core code.
  ads/       v1.1 only. Android library wrapping the Google Mobile Ads SDK behind the Ads port.
  billing/   v1.2 only. Android library wrapping Play Billing behind the Billing port.
  site/      GitHub Pages: privacy policy (English, Tamil), help. Plain HTML; no scripts,
             cookies or outside fonts (C-1). Published by an Actions workflow.
  docs/      IDEA, RESEARCH, COMPETITORS, PRD, this TRD, CREDITS, release checklist.
```

**The one rule that keeps this honest:** `core` is a plain JVM module, so it *can't* import Android code. The simulator, the unit tests and the game therefore run the same rules, and "live and offline agree within 5%" (DR-7) becomes a test rather than a hope. `ads` and `billing` are absent from v1's build altogether, so v1 contains no ad or billing code at all.

### 3.3 The core loop, in time

```mermaid
sequenceDiagram
  autonumber
  actor P as Player
  participant UI as Depot screen
  participant C as Game core
  participant S as Save thread
  P->>UI: Tap the whistle
  UI->>C: Dispatch(bus 1)
  C-->>UI: Trip started
  loop Every 100 ms of game time
    Note over C: Board, travel, return
  end
  C-->>UI: Trip returned. Payout = min(waiting, seats) × fare × multipliers
  UI-->>P: Coin burst, sound, vibration
  P->>UI: Buy Seats ×10
  UI->>C: BuyUpgrade(SEATS, TEN)
  C-->>UI: Done(coins after) or NotEnoughCoins(missing)
  C->>S: Snapshot, every 30 s of play
  Note over S: Write a new file, sync it,<br/>rename it over the main save,<br/>rotate backups
  P->>UI: Leaves the game
  UI->>C: onStop
  C->>S: Snapshot with the clock checkpoint (wall time, time since boot, boot count)
  Note over P,S: Hours later
  P->>UI: Opens the game
  UI->>S: Load
  S-->>C: Main save, or the newest good backup (dialog 31), or Newer (dialog 32)
  Note over C: Away = time since boot if the phone has not restarted,<br/>else wall clock. Backwards pays 0. Cap 4 h
  C->>S: ONE write with the coins and the new checkpoint
  C-->>UI: WelcomeBack(time away, coins, cap reached)
  UI-->>P: Welcome back screen
```

### 3.4 Payment (v1.2), in time

```mermaid
sequenceDiagram
  autonumber
  actor P as Player
  participant SH as Shop screen
  participant B as Billing module
  participant G as Google Play
  participant S as Save thread
  SH->>B: offers(pattern pack, starter pack)
  B->>G: queryProductDetailsAsync
  G-->>B: Product details with Google's price text
  B-->>SH: Offer(productId, title, priceText)
  P->>SH: Tap Buy
  SH->>B: buy(productId)
  B->>G: launchBillingFlow
  G-->>P: Google's payment sheet, UPI or card
  P->>G: Pays, or starts a UPI payment
  G-->>B: onPurchasesUpdated(purchase)
  alt PURCHASED and the signature checks out
    B->>S: Save the item and the SHA-256 of the token, before acknowledging
    B->>G: acknowledgePurchase, in the same session
    G-->>B: OK
    B-->>SH: Owned
  else PENDING, for example a UPI payment not finished
    B->>S: Save it as pending and grant nothing
    B-->>SH: Waiting for Google to confirm
  else Cancelled or an error
    B-->>SH: Nothing charged, nothing granted
  end
  Note over B,G: At every launch or return with a connection: queryPurchasesAsync.<br/>Google's list replaces the cached one. Refunds disappear.<br/>Finished UPI payments are granted and acknowledged.
```

### 3.5 What runs while the player waits, and what runs in the background

| Work | When | Where it runs | Why there |
|---|---|---|---|
| Tap → command → new game state | while the player waits | UI thread, well under 1 ms | N-20: a tap answers within 100 ms |
| Game tick in fixed 100 ms steps | while the depot is on screen | the UI thread's frame callback; time is cut into fixed steps | earnings don't depend on the frame rate, so battery saver earns the same (DR-6) |
| Drawing | every frame: 30–60 fps, half that in battery saver | UI and render threads | F2, F14 |
| **Save write** | every 30 s of play, on leaving, and at once after a prestige, a Reset, a settings change, Welcome back, (v1.1) the age band or ad choice, and (v1.2) a grant | **one save thread, a queue of one**: writes never overlap, and only the newest snapshot is written | N-20: never on the UI thread. N-22. DR-14 |
| Backup rotation | after a save, when backup 1 is ≥ 10 min old or backup 2 is ≥ 6 h old [A] | save thread | DR-15: the backups are spread in time, so one bad write can't spoil all three |
| Share card: draw and encode the PNG | on tap | background thread, with a spinner | N-20: ≤ 1.5 s |
| Auto Backup to Drive | Android decides: ≥ 24 h since the last one, phone idle, on Wi-Fi (TS-20) | Android | DR-18 |
| (v1.2) Ownership check | each launch or return to the game with a connection, as Google recommends (TS-13) | Billing library threads → UI | C-33 |
| (v1.2) Acknowledge | in the session the purchase arrives | Billing | Google refunds it automatically after 3 days without one (TS-13) |
| A server queue, scheduled job or webhook | **none** | — | There is no server. Google's refund notifications (RTDN) need one, so refunds are seen at the next launch instead (AR-3) |

---

## 4. The data model

### 4.1 The shape: one versioned document per phone

**Choice (TD-6): the game's whole state is one JSON document.** It is written whole and atomically, in a small envelope with a checksum, with two older copies kept on the phone. The PRD forces this shape:
- **One save per phone, no slots** (DR-13), and **the whole state fits in memory**: ≤ 64 KB (N-14), loaded in ≤ 150 ms (N-20).
- **The save is the unit of everything the PRD asks of it:**
  - of Auto Backup: one file (DR-18, DT-1);
  - of restoring a backup (#31, DR-15);
  - of refusing a newer version (#32, DR-16);
  - of all-or-nothing prestige (DR-21) and Reset (DR-22);
  - of "offline earnings and the new checkpoint in one write" (DR-14).
- **No query needs an index** (§4.8). The longest list has about 60 items.

**Why not the others:**

| Shape | Why not here |
|---|---|
| Relational (SQLite / Room) | Keeping several tables atomic needs transactions. Each table needs its own migrations. The database's journal files clash with "back up only the save". SQLite tries to recover a damaged file by rewriting it, which DR-15 forbids. And there is nothing to query |
| Event log | It grows without limit on phones short of storage (PRD §2). Replaying it slows every start (N-20). Nobody reads the history: there is no server |
| Jetpack DataStore | On a damaged file it calls a handler that **replaces** the data: the opposite of DR-15. It also can't refuse a newer format without writing (#32) |
| Protobuf instead of JSON | Smaller, but N-14 is tiny anyway. JSON is readable in test failures and needs no generated code |

### 4.2 Files on the phone

```
files/save/main.bcsave         the save; the only file Auto Backup copies
files/save/backup1.bcsave      a good save at least 10 minutes old [A]
files/save/backup2.bcsave      a good save at least 6 hours old [A]
files/save/unreadable/<name>.<epoch-ms>   saves that failed checks: kept, never written to (DR-15)
cache/share/card-<epoch-ms>.png           the share card while sharing; never backed up (DR-29)
```

**The envelope**, as UTF-8 text:
```
BCSAVE 1
sha256 <64 hex characters: SHA-256 of the payload bytes>
{ ...the payload, one JSON object... }
```
The first line names the payload's **format** (1, 2, 3…). The envelope itself never changes.

**Writing** (DR-3, DR-14). This happens on the save thread only:
1. Serialise the document.
2. Validate it: every number in range, no negative counts, every ID known.
3. Write `main.bcsave.new` and sync it to storage.
4. Rename it over `main.bcsave`. A rename on the same storage is atomic; AndroidX's `AtomicFile` does steps 3–4.
5. Rotate a backup if one is due.

Nothing is ever written while a session is read-only (#32).

**Reading** (DR-15, DR-16, DR-17):
1. Read `main`, then check the first line, the checksum, the JSON and the format number.
2. **Format newer than this build → dialog #32. The session becomes read-only, and no file is written until the game is updated.**
3. Valid → migrate if older, then load.
4. Invalid → move it to `unreadable/` (its bytes are kept), then try backup1, then backup2, newest `seq` first. Load the good one and show #31 with that backup's `writtenAtMs` time, once (DR-36).
5. Nothing readable → start a new game in a new main. The unreadable files stay where they are.

### 4.3 Every entity, with its fields

Format 1, for v1. Types are Kotlin types. "Empty?" says whether the field may be missing, null or empty.

**Save document (the root)**

| Field | Type | Empty? | Why |
|---|---|---|---|
| `seq` | Long ≥ 1 | no | +1 on every write; picks the newest good copy without trusting the clock |
| `writtenAtMs` | Long, UTC epoch ms | no | the time #31 shows ("restored from 10:42") |
| `writtenByVersion` | Int, the app's versionCode | no | support; #32 |
| `keep` | Keep | no | survives prestige **and** Reset |
| `company` | Company | no | survives prestige; Reset clears it |
| `run` | Run | no | prestige and Reset clear it |
| `clock` | ClockCheckpoint | no | DR-10 |
| `notices` | Notices | no | one-time moments and dialogs (DR-36) |

**Keep** — the player's settings and choices. DR-22 keeps them through Reset.

| Field | Type | Empty? | Why |
|---|---|---|---|
| `language` | enum `EN`, `TA` | null until the picker is answered, then never | F1 |
| `sound`, `music`, `vibration` | Boolean | no | F16 |
| `numberFormat` | enum `INDIAN`, `INTERNATIONAL`, `SCIENTIFIC` | no; default `INDIAN` [A] | F14 |
| `batterySaver` | Boolean | no | F14 |
| (v1.1) `ageBand` | enum `UNDER_18`, `ADULT` | null = not asked, **treated as under 18** | C-21, DT-6 |
| (v1.1) `ageAskedAtMs` | Long, UTC epoch ms | null while `ageBand` is null | DT-6 |
| (v1.1) `adChoice` | `{ noticeVersion: Int, choice: PERSONALISED / BASIC / NO_ADS, atMs: Long, appVersion: Int }` | null = not asked | C-22, DT-7 |
| (v1.2) `owned` | list of `{ productId: String, tokenSha256: String (64 hex), state: PURCHASED / PENDING, acknowledged: Boolean }` | empty list | C-33, DR-34, DT-9 |

**Company** — the player's company: survives prestige, cleared by Reset.

| Field | Type | Empty? | Why |
|---|---|---|---|
| `name` | String: 1–20 letters counted as a reader counts them, NFC, passed the name guard | never: a suggested name until the player sets one [A] | DR-25, F10 |
| `livery` | Livery | no | the company livery (DR-20, DR-23) |
| `plateId` | String, a content ID | no | DR-27 |
| `stars` | Long ≥ 0 | no | DR-19: only grows |
| `stats` | `{ playMs: Long, trips: Long, coinsEarned: Long, citiesUnlocked: Int, prestiges: Int }` | no | F15 |

**Livery** = `{ body, stripes, roof, windowFrame, bumper: ColourId; pattern: PatternId or null for plain; patternColour: ColourId or null }`. Every ID comes from our palettes and patterns (DR-28).

**Run** — the current company run: reset by prestige and Reset.

| Field | Type | Empty? | Why |
|---|---|---|---|
| `coins` | Long, 0 … COIN_CAP | no | DR-1 – DR-4 |
| `cities` | map CityId → `{ managerHired: Boolean }`; being in the map = unlocked | always holds Coimbatore | F6, F7 |
| `routes` | map RouteId → `{}`; being in the map = unlocked | at least 1 | F3 |
| `upgrades` | map ScopeKey → (map UpgradeId → Int level) | may be empty | F4. ScopeKey is `city:…`, `route:…` or `bus:…`, so the answer to Q-8 (per city, route or bus?) **doesn't change the format** |
| `buses` | list of Bus | at least 1 | F5 |
| `nextBusId` | Int | no | IDs are never reused within a run |
| `gameDayMs` | Long, 0 … 1,199,999 | no | where we are in the 20-minute game day (D1, DR-8) |

**Bus**

| Field | Type | Empty? | Why |
|---|---|---|---|
| `id` | Int ≥ 1 | no | unique within the run |
| `modelId` | String | no | F5 |
| `routeId` | String | null = in the garage [A] | F5 |
| `livery` | Livery | null = uses the company livery | DR-23 |
| `phase` | enum `BOARDING`, `WAITING`, `OUT`, `RETURNING`, `DELAYED` | no | the depot resumes exactly where it was |
| `phaseElapsedMs` | Long ≥ 0 | no | same |
| `passengers` | Int ≥ 0 | no | DR-2 |

**ClockCheckpoint** = `{ wallMs: Long (UTC epoch ms), elapsedMs: Long (time since boot), bootCount: Int (−1 = unknown), zoneId: String (IANA, e.g. "Asia/Kolkata") }`.

**Notices** = `{ paintShown: Boolean, shareShown: Boolean, restoreNoticeSeq: Long or null }`. The last field holds the seq of the backup that the last #31 announced, so the same restore is never announced twice.

**v1.1 adds** `boost = { lastAtMs: Long or null, lastEpochDay: Long or null, zoneId: String or null }` (DR-12).

**Content is not saved.** Cities, routes, models, upgrades, colours, patterns, plates, demand curves and costs ship in the APK, as `economy-v1.json` read by `core`. Content IDs are permanent strings such as `city.coimbatore`. Only those IDs appear in saves.

### 4.4 Exact types for everything a human counts

| What is counted | Type in this stack | Never |
|---|---|---|
| Coins, coin prices, payouts, stats | **Long** (64-bit integer). Additions and multiplications that would overflow stop at **COIN_CAP = 9 × 10¹⁸** instead of wrapping (Math.addExact and multiplyExact, then cap) (DR-3). The simulator checks that v1 content stays below 10¹⁵, a thousandfold margin [A] | Float, Double, wrap-around |
| Multipliers (upgrades, Reputation Stars) | **Int basis points** (10,000 = 1.00×). Applied in integer maths, rounded down once at the end | Float |
| Demand by game hour | Int per mille, 24 values | Float |
| Moments in time | **Long, UTC epoch ms** (System.currentTimeMillis) | local-time strings |
| Time away within one boot | **Long ms from SystemClock.elapsedRealtime**: it can't be moved by changing the clock | wall-clock differences |
| Restarts | **Int `Settings.Global.BOOT_COUNT`** (TS-22, Android 7.0+) | — |
| Local dates (v1.1 daily boost) | **Long epoch day + the IANA zone ID** it was computed in (java.time; desugared on Android 7) | "dd/MM/yyyy" strings |
| Real money (v1.2) | **never stored or computed.** Google's price text is shown as it is. If amounts are ever needed: Google's `priceAmountMicros` (Long) + ISO 4217 currency code | rupee literals in code |
| Name length | **Int grapheme clusters**, as a reader counts Tamil letters: "கொ" = 1, "க்ஷ" = 2 (க் + ஷ), "ஸ்ரீ" = 2 | String.length |

kotlinx.serialization writes a Long as an exact JSON integer, with no detour through floating point (from memory; the format-1 golden test proves it).

### 4.5 Ownership: who owns each record, and what proves it

| Entity | Owner | Field that proves it | Leak to flag |
|---|---|---|---|
| The save (all sections) | the person using the game on this phone, in this Android user profile | **None, on purpose:** no player ID exists, because an ID would be personal data. The proof is the file's place in app-private storage, which only this app's Linux user can read | **F-1:** a shared family phone has one company for everyone on it (DR-13). Accepted |
| Backups on the phone, and unreadable saves | same | same | **F-5:** Reset deletes the unreadable saves too [A], because they hold the player's progress |
| Auto Backup copy | the Google account signed in on the phone | Google's account, plus a key derived from the screen lock (end-to-end) | **F-2:** a restore follows the Google account, not the person |
| Share card | the player, until they share it; then the receiving app | the file in `cache/share`, with a one-time read grant to the chosen app only | Once shared, it is out of our hands (DR-35) |
| (v1.1) Age band, ad choice | the person on the phone | stored in the save; no ID | **F-3:** a sibling's answer covers the whole phone (an extension of AR-2) |
| (v1.2) Purchases | the Google account that paid | Google's signed purchase record (order ID, token, signature). The phone holds only the product ID and SHA-256(token) | **F-4:** with another Google account active in the Play Store, the items hide until the paying account is back. Needs a Help answer at v1.2 [Q] |
| Support emails | the sender | the From address, in Gmail | — |

### 4.6 How ownership is enforced in this store — the rules, written now

**(a) Android's app sandbox.** Files under the app's data folder can be read only by its Linux user. We never use world-readable modes, shared storage or external storage, and G-1 allows no storage permission.

**(b) The manifest** (an excerpt; G-1 and G-2 check the merged result):
```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <!-- v1 allow-list (G-1): VIBRATE, plus AndroidX's private signature permission.
         No tools:node="remove" for INTERNET: if a library adds it, the build must fail, not hide it. -->
    <uses-permission android:name="android.permission.VIBRATE" />

    <application
        android:appCategory="game"
        android:allowBackup="true"
        android:fullBackupOnly="true"
        android:backupAgent=".backup.SaveBackupAgent"
        android:fullBackupContent="@xml/backup_rules_api23_30"
        android:dataExtractionRules="@xml/data_extraction_rules"
        android:restoreAnyVersion="false">

        <activity android:name=".MainActivity" android:exported="true">
            <!-- MAIN/LAUNCHER only. No VIEW/BROWSABLE filters: no deep links (G-2). -->
        </activity>

        <provider
            android:name="androidx.core.content.FileProvider"
            android:authorities="${applicationId}.share"
            android:exported="false"
            android:grantUriPermissions="true">
            <meta-data android:name="android.support.FILE_PROVIDER_PATHS"
                       android:resource="@xml/share_paths" />
        </provider>
    </application>
</manifest>
```

**(c) Backup rules.**

Android 12 and later — `res/xml/data_extraction_rules.xml`. The cloud copy happens only if it can be encrypted (TS-20):
```xml
<data-extraction-rules>
    <cloud-backup disableIfNoEncryptionCapabilities="true">
        <include domain="file" path="save/main.bcsave" />
    </cloud-backup>
    <device-transfer>
        <include domain="file" path="save/main.bcsave" />
    </device-transfer>
</data-extraction-rules>
```

Android 9 to 11 — `res/xml/backup_rules_api23_30.xml`. The encryption condition exists from Android 9 (TS-20):
```xml
<full-backup-content>
    <include domain="file" path="save/main.bcsave" requireFlags="clientSideEncryption" />
</full-backup-content>
```

**(d) The agent decides on every Android level.** Below Android 9 there is no end-to-end encryption and no `requireFlags` (TS-20). The XML alone would let Android 7–8 back up unencrypted, so the agent refuses there (TD-9):
```kotlin
// Pure function. A unit test covers every (Android level, flags) pair (G-3, E-3).
fun mayBackUp(sdkInt: Int, transportFlags: Int): Boolean =
    sdkInt >= 28 && (
        (transportFlags and BackupAgent.FLAG_CLIENT_SIDE_ENCRYPTION_ENABLED) != 0 ||
        (transportFlags and BackupAgent.FLAG_DEVICE_TO_DEVICE_TRANSFER) != 0
    )

class SaveBackupAgent : BackupAgent() {
    override fun onFullBackup(data: FullBackupDataOutput) {
        val flags = if (Build.VERSION.SDK_INT >= 28) data.transportFlags else 0   // TS-21
        if (!mayBackUp(Build.VERSION.SDK_INT, flags)) return   // nothing leaves the phone
        super.onFullBackup(data)   // applies the XML rules above: main.bcsave only
    }
    override fun onBackup(o: ParcelFileDescriptor?, d: BackupDataOutput?, n: ParcelFileDescriptor?) = Unit
    override fun onRestore(d: BackupDataInput?, v: Int, n: ParcelFileDescriptor?) = Unit
}
```
**Consequence:** phones on Android 7–8 get no cloud backup, like phones without a screen lock. AR-6 grows to cover them; the PRD text change is listed in "Knock-on edits".

**(e) The share folder** — `res/xml/share_paths.xml`:
```xml
<paths><cache-path name="share" path="share/" /></paths>
```
Only `cache/share/` can ever be handed out, and only by a one-time read grant on the share intent.

**(f) Purchases (v1.2).** The phone checks each purchase's signature against the app's licence key from Play Console. The key is public by design. That stops simple fake-purchase tools, not a modded app; Google recommends a server check (TS-14), which AR-3 declines.

### 4.7 What happens on delete, relationship by relationship

| Event | What happens |
|---|---|
| A bus moves to another route | its `routeId` changes; the old route keeps its other buses |
| **Prestige** (DR-20, DR-21) | `run` becomes the fresh start: Coimbatore, one starter bus in the company livery. `company.stars` += the stars on offer; `stats.prestiges` + 1; `keep` untouched. **One write**, so a crash leaves wholly before or wholly after |
| **Reset progress** (DR-22) | In this order: 1. delete backup1, backup2 and `unreadable/`; 2. empty `cache/share`; 3. write a fresh main that keeps only the `keep` section. A crash part-way leaves the old main, so the player sees the old game and can Reset again. Deleted backups never come back |
| A refund (v1.2) | the item leaves `owned` at the next launch with a connection. A livery using a refunded pattern falls back to plain [A] |
| Uninstall | Android deletes every file. The Drive copy follows Android's rules: only the latest copy is kept, and obsolete copies are deleted after a period of inactivity (TS-20) |
| Content retired in an update | its ID stays readable forever; a migration maps it to a replacement (DR-17) |
| A share finishes or is cancelled | the card is deleted when the player comes back, and any leftovers at the next start (DR-29) |
| A save fails its checks | moved to `unreadable/`; deleted only by Reset [A] |

### 4.8 The queries this app actually runs

| Query | How often | Size | What makes it fast |
|---|---|---|---|
| Buses in this depot | every frame | ≤ ~20 | a per-city index, rebuilt only when buses change |
| Income per second | on every change | ≤ 60 buses | recomputed on change, never per frame |
| Offline rate of each managed city | at Welcome back | one game day simulated without drawing: 12,000 steps | the same code as live play (DR-7); ≤ 50 ms [A] |
| Garage, routes, map, upgrades | on opening | ≤ 60 rows | in memory; lists draw only the visible rows |
| Name check | as the player types, after a short pause | 20 letters against the blocklists | hash sets of cleaned-up words |
| Load at start | once | ≤ 64 KB | one file, one checksum; ≤ 150 ms (N-20) |

### 4.9 A stable sort for every list

No list is paginated: the longest has about 60 rows (N-14). Every list still has a sort key that ends in a unique ID, so rows never swap places between redraws. The same ID is the row's key in Compose.

| List | Sort key; the last part breaks ties |
|---|---|
| Garage: my buses | tier ↑, model order ↑, **bus id** ↑ |
| Garage: models for sale | tier ↑, model order ↑, **model ID** ↑ |
| Routes panel | route unlock order ↑, **route ID** ↑ |
| Map | city order ↑, **city ID** ↑ |
| Upgrades | the fixed order Seats, Engine, Boarding, Bays, Maintenance |
| Colours, patterns, plates | palette order ↑, **ID** ↑ |
| Credits & licences | section ↑, name ↑, **licence ID** ↑ |

---

## 5. The API

### 5.1 HTTP endpoints: none

There is no API of ours in v1, v1.1 or v1.2 (§2, N-8). If one is ever added, §6 applies to it from its first day, and it needs a DATA TABLE row first (E-2). The interfaces that do exist are below. Each one passes explicit shapes and never a whole save document.

### 5.2 The game's own API: screens → core

Screens send commands and get an outcome back. They read small view objects. **Only SaveStore and the migrations ever see the save document.**

```kotlin
sealed interface Command {
    data class Dispatch(val busId: Int) : Command                         // F2, whistle
    data class BuyBus(val modelId: String) : Command                      // F5
    data class AssignBus(val busId: Int, val routeId: String?) : Command  // F5; null = garage
    data class UnlockRoute(val routeId: String) : Command                 // F3
    data class BuyUpgrade(val upgradeId: String, val scope: String, val amount: Amount) : Command  // F4; ONE, TEN, MAX
    data class HireManager(val cityId: String) : Command                  // F6
    data class UnlockCity(val cityId: String) : Command                   // F7
    data class ApplyLivery(val target: LiveryTarget, val livery: Livery) : Command  // F11; OneBus(id) or AllBuses
    data class SetCompanyName(val typed: String) : Command               // F11, DR-25
    data object SuggestName : Command                                     // DR-26
    data object Prestige : Command                                        // F9; the screen confirms first
    data object ResetProgress : Command                                   // F14; the screen asks twice first
    data object CollectWelcomeBack : Command                              // F8
    data class ChangeSetting(val setting: Setting) : Command             // F14
}

sealed interface Outcome {
    data class Done(val coinsAfter: Long) : Outcome
    data class NotEnoughCoins(val missing: Long) : Outcome                // "shows the missing coins"
    data class NameRefused(val reason: NameRefusal) : Outcome             // BLOCKED, TOO_LONG, EMPTY
    data class NotAllowed(val reason: Refusal) : Outcome                  // LOCKED, READ_ONLY_SAVE, ...
}

// Read side: one small, explicit view object per screen. Examples:
data class DepotView(val coins: Long, val incomePerSecond: Long, val bays: List<BayView>, val hint: HintId?)
data class WelcomeBackView(val awayMs: Long, val coins: Long, val capReached: Boolean)
data class PrestigeView(val starsOnOffer: Long, val newMultiplierBp: Int, val resets: List<TextId>, val keeps: List<TextId>)
```

### 5.3 Ports: the core's only doors to the outside

```kotlin
interface SaveStore {                                  // §4.2
    fun load(): LoadResult                             // Loaded(doc, restoredFromMs: Long?) | NewerFormat(format: Int) | Fresh
    fun save(doc: SaveDocument)                        // queued on the save thread; refuses when read-only
}
interface Clocks {                                     // DR-10
    fun wallMs(): Long; fun elapsedMs(): Long; fun bootCount(): Int; fun zoneId(): String
}
interface Outside {                                    // §5.4
    fun shareCard(png: File, caption: String)
    fun openPrivacyPolicy(language: Language)
    fun emailSupport(appVersionName: String)           // app version only (B-4)
    fun openStoreListing()                             // dialog #32
}

// v1.1 — created only when ageBand == ADULT and adChoice is PERSONALISED or BASIC (DR-33, E-4)
interface Ads {
    fun preload(personalised: Boolean)
    fun show(onFinished: (RewardToken) -> Unit, onClosedEarly: () -> Unit)   // a token is granted once (DR-36)
}

// v1.2
interface Billing {
    suspend fun offers(productIds: List<String>): List<Offer>   // Offer(productId, title, priceText)
    suspend fun buy(productId: String): BuyResult              // Purchased | Pending | Cancelled | Failed(code)
    suspend fun ownership(): Ownership                          // Known(owned: Set<String>, pending: Set<String>) | Unknown(reason)
}
```
`Offer` carries three strings, never Google's whole `ProductDetails`. `Ownership.Unknown` (offline, Play unavailable) **never removes** anything; only `Known` replaces the cached list (§3.4).

### 5.4 What leaves the app, and where it goes

| What | Intent or URL | Carries |
|---|---|---|
| Share card | `ACTION_SEND`, `image/png`, `EXTRA_STREAM` = `content://io.github.rameshkumark24.busgame.share/share/card-<ms>.png`, `EXTRA_TEXT` = caption + link, with a one-time read grant | DT-2; only to the app the player picks |
| The link in the caption | `https://play.google.com/store/apps/details?id=io.github.rameshkumark24.busgame` tagged `utm_source=share`. The exact tag form is checked against Play's acquisition report in M6 (Q-11) | nothing about the player (E-13) |
| Email support | `ACTION_SENDTO` `mailto:<support address, Q-9>`, subject "Bus Captain <version>", body "App version: <version>" | the app version only (B-4) |
| Privacy policy | `ACTION_VIEW` `https://rameshkumark24.github.io/Bus-Captain/privacy/en/` or `…/privacy/ta/` | nothing: the browser fetches the page, not the game |
| Dialog #32 "Update" | `ACTION_VIEW` `market://details?id=io.github.rameshkumark24.busgame`, falling back to the https link | — |

---

## 6. ⭐ The old-build rule

**There is no API, so an eight-month-old build still installed on a phone talks only to the things below. Each must keep answering it.**

| An old build still uses | The rule that keeps it working |
|---|---|
| **Its own save, and saves restored into newer builds** | **Every format that ships loads forever (DR-17).** Migrations N → N+1 stay in the code for good. A golden save from every release is committed under `core/src/test/resources/saves/`, and every later build's tests load each one and check that nothing earned or made is lost |
| A save from a **newer** build (sideloaded or copied) | It refuses and writes nothing (#32, DR-16). Android won't restore a newer backup into an older build anyway, because `restoreAnyVersion="false"` (§4.6) |
| Content IDs inside its saves | Permanent: never renamed, never reused. A retired ID keeps a migration mapping to its replacement |
| (v1.2) Product IDs | Permanent in Play Console: never deleted or reused. Prices change only in Play Console, and old builds show Google's price text, so they always show the right price |
| (v1.1) Ad unit IDs | Never deleted while a build that uses them may still be installed: 2 years [A] |
| The Billing Library version inside it | Google's deadlines apply to **new uploads and updates**, not to installed builds (TS-12). Version 9 is accepted for uploads until 31 Aug 2028 |
| The privacy-policy and help URLs | Permanent paths. A moved page leaves a short page with a link at the old path, because GitHub Pages has no server redirects (from memory) |
| The support email address | Kept forever: it is printed in old builds' Help panel |
| The share link | The package name is permanent (PRD), so the link is too |
| (v1.1) The ad-choice notice | Each text has a `noticeVersion`. A choice stays valid under the notice it was given with. A new notice asks again only if the legal advice says so |

**How versioning works here:**
- `versionCode` is a whole number that only goes up (1, 2, 3…). `versionName` is "1.0.0" for v1, "1.1.0" for ads and "1.2.0" for purchases.
- **The save's `format` number is separate from the app version.** It goes up only when what is saved changes.
- **Every change to what is saved is additive:** new fields get defaults; nothing is removed or redefined. A field that would change meaning becomes a new field. Each new format number comes with its migration and a new golden save in the same pull request.
- The notice versions, THE DATA TABLE version ("DT v1") and the privacy policy's version move together (E-19).

---

## 7. Auth, sessions and deep links

- **Signing in:** nobody signs in. There are no accounts (PRD §6) and no Play Games (H-3). The only Google account involved is the one in the Play Store app, which Play Billing uses in v1.2; the game never sees it.
- **Where the token lives:** there is no token of ours. The Play purchase token is never stored; the save keeps its SHA-256 (DR-34). So there is no secure storage to manage (§8).
- **Refresh, expiry and failure mid-action:** there is no session of ours to expire.
  - v1.2: if the billing connection drops in the middle of a purchase, the library reconnects itself (`enableAutoServiceReconnection`, TS-13).
  - If Google completed the payment, the purchase arrives in `onPurchasesUpdated` or at the next ownership check (TS-13). Nothing is lost.
  - Nothing is granted twice: owning is membership of a set.
  - The player sees "Google Play isn't responding. Nothing was charged." only when no purchase result exists.
- **Signing out, here or from another device:** doesn't apply. If the paying Google account is removed from the phone, the next ownership check hides the purchased items until it is back (F-4).

**Every way into the app, and where it lands.** No version has deep links: there are no `VIEW`/`BROWSABLE` intent filters, so no URL can open a screen, and G-2 fails the build if one appears.

| Entry | Lands on |
|---|---|
| Launcher icon, cold start | the gates, then the depot |
| Back from Recents | where the player was |
| Android killed the game in the background, then it is reopened | the gates, then the restored screen (the back stack is saved) |
| A friend taps a share link | Google Play's store page, never the game |
| (later) A local notification (H-15) | the gates, then the depot |

**The gates**, on every cold start and in this order:
1. **The save check:** a newer save shows #32 and stops there. A restore shows #31, once.
2. **No language chosen yet:** the picker (#2).
3. **(v1.1) Age band not asked yet:** the age screen (#37), before the depot.
4. **Offline earnings above zero:** Welcome back (#11).
5. **Otherwise:** the restored screen if there is one, else the depot.

There are no protected screens, because there is no sign-in. A restored back stack that points past a gate waits behind it.

---

## 8. State

| Kind | What | Where it lives | Notes |
|---|---|---|---|
| Server state | None of ours. Google's: product offers (v1.2), ownership (v1.2), the loaded rewarded ad (v1.1) | memory; ownership also cached in the save | never authoritative on the phone (§2.2) |
| **Game state** | everything in the save document | memory: one immutable snapshot, plus a small mutable layer for the simulation → `files/save/main.bcsave` | the single source of truth while the game runs |
| Local UI state | open panel, scroll position, dialog, the colour being tried | Compose state; `rememberSaveable` for what must survive Android killing the game | never written to the save |
| Settings, age band, ad choice, owned items | in the save's `keep` section | the same single file | **not** SharedPreferences: one file to back up, to keep through Reset, and to refuse (#32) |
| Secure store (Android Keystore, encrypted prefs) | **Not used: we hold no secrets.** The AdMob app ID and the Play licence key are public by design, and tokens are hashed | — | — |
| MMKV | **No.** It is a C++ key-value store popular with React Native: native code for no benefit here | — | — |
| Libraries' own storage (v1.1) | the ads SDK keeps its own files and preferences | app-private | listed under DT-8 at v1.1 [A: check what it writes] |
| **Derived: never stored** | income per second; offline rate; stars on offer; affordability and missing coins; unlock eligibility; demand right now (from `gameDayMs`); bus positions; formatted numbers; "ads allowed" (from age band + ad choice); prices | computed when needed | storing any of them would let it drift from the rules (DR-7) |

---

## 9. Third parties

**There are no over-the-air updates (TD-5).** Every change, Kotlin or not, ships through Play's review, so "native code" doesn't change how a fix ships here. The Native code column tracks something else: a `.so` file brings the 16 KB rule (G-4, TS-19).

| Third party | Why (PRD) | Cost | When it's down | Native code? | Player data it receives | DATA TABLE |
|---|---|---|---|---|---|---|
| AndroidX: Compose (BOM 2026.12.00), Activity, Core, Navigation 3 1.2.2, Lifecycle, SplashScreen, ProfileInstaller | the UI: F1–F17 | ₹0, Apache-2.0 | inside the APK; it can't be down | no | none: no network permission | DT-1 (stays on the phone) |
| Kotlin standard library, kotlinx.coroutines, kotlinx.serialization 1.13.0 | core, saves | ₹0, Apache-2.0 | same | no | none | DT-1 |
| Fonts: Noto Sans Tamil + a Latin font | F1 | ₹0, OFL | same | no | none | — |
| Google Play: store, Play App Signing, pre-launch report | distribution | US$25 once, already paid [F] | installs and updates pause; the game plays on | — | Google's own install data | "Not collected by us" |
| Android vitals + Play Console statistics | PRD §12; §10 | ₹0 | numbers arrive late | — | crash reports from phones that opted in, collected by Android and Google, not by us (TS-25) | "Not collected by us" |
| Android Auto Backup → the player's Google Drive | F13 | ₹0; 25 MB per app, not counted against the player's Drive (TS-20) | the backup waits; the game is unaffected | part of Android | the save, end-to-end encrypted, Android 9+ with a screen lock only | DT-1 |
| Android's share sheet → the app the player picks | F12 | ₹0 | — | — | the share card | DT-2 |
| Gmail: the support inbox | C-3, C-4 | ₹0 | emails wait; the auto-reply is late | — | what the player writes | DT-3 |
| Google Groups, Forms, Play testing | C-14 | ₹0 | testing pauses | — | tester emails; anonymous answers | DT-4 |
| GitHub: repo, Actions, Pages, secret scanning | C-1, C-12; CI | ₹0 for a public repo (TS-30, TS-31) | CI stops; if the policy page is unreachable, the game shows its address to copy (F14) | — | GitHub logs page visitors' IP addresses | "Not collected by us" |
| **v1.1** Google Mobile Ads SDK | money step 1 | ₹0; Google keeps its share | "no ad right now"; the free daily boost still works | no [A: G-4 checks at v1.1] | DT-8, only from 18+ players who chose ads, from their first ad tap | DT-8 |
| **v1.2** Play Billing Library 9.2.1 | money step 2 | 15% fee | the shop says "not reachable"; owned items keep working | no [A: G-4] | purchase records; payment details stay with Google | DT-9 |
| Build-time only: Gradle, AGP, Robolectric, Roborazzi, JUnit, Licensee | tests and guards | ₹0 | builds wait | — | none: never shipped | — |
| Tools only: PCAPdroid (v1.1 network capture on your phone, with your OK); Mermaid Live (these diagrams) | E-4; docs | ₹0 | — | — | none from players | — |

**What this changes in THE DATA TABLE:** only DT-1's "libGDX sends nothing" and the "SDKs, by name" line, if TD-2 is approved. The exact text is in "Knock-on edits". No new row, and no new data flow.

---

## 10. Observability

**What is logged:**
- **Release builds log nothing.** R8 strips Android's log calls, and G-7 checks it. There is no log file on the phone.
- **Debug builds** write one line per event to Logcat, with the tag `BC` and `key=value` pairs, for example:
  - `save_written seq=532 bytes=11834 ms=14`
  - `load result=restored from_seq=530`
  - `offline away_ms=3600000 paid=48210 capped=false`
  - `frame p95_ms=22`
- **Never logged:** the company name, anything typed, a token or its hash, any account, file contents (DR-31).

**The three numbers that say the core loop is healthy.** All three are free in Play Console:

| # | Number | Healthy when | Source |
|---|---|---|---|
| 1 | **They come back:** daily ÷ 28-day players | ≥ 15% (PRD §12, check 1) | Play Console statistics (TS-26) |
| 2 | **It never breaks:** user-perceived crash rate and ANR rate | < 1.09% and < 0.47% overall; < 8% on any one phone model (TS-23) | Android vitals |
| 3 | **It runs on cheap phones:** sessions with excessive slow frames (more than half the frames late), and the user-perceived low-memory-kill rate, on phones with ≤ 3 GB RAM | < 5% each [A] | Android vitals (TS-25) |

**Where crashes and errors go:**
- Android vitals in Play Console, from phones whose owners opted in to usage & diagnostics (TS-25).
- The AAB carries R8's mapping file, which Play uses to make stack traces readable (from memory; confirm at the first upload).
- Errors the game handles itself (a damaged save, a refused name) are not "reported" anywhere. The player sees the PRD's message, and the closed-test form and support emails tell us the rest (AR-12).

**What alerts you:**
- **Play Console → Manage account → Email notifications:** on. Play currently sends vitals emails only for anomalies (TS-25).
- **GitHub Actions** emails you when a build fails.
- **Gmail filter + auto-reply** for support (C-4, E-18).
- **(v1.1) AdMob** policy emails.
- **Your weekly 15-minute check**, which fits N-23:
  - vitals by phone RAM;
  - daily ÷ 28-day players;
  - new reviews: every one answered within 48 h (U-4);
  - the complaints log.

---

## 11. The five decisions that are expensive to reverse

| # | Decision | What it forecloses | Cost to reverse |
|---|---|---|---|
| 1 | **Kotlin + Jetpack Compose, Android only** (TD-1, TD-2) | libGDX's tooling and desktop play; iOS without new screen code | Free before M0. After M1, a rewrite of every screen and of the depot and map drawing: most of the build [A]. The game core (§3.2) survives |
| 2 | **No server and no accounts** (TD-3) | Cloud save and play across phones; leaderboards; server checks on purchases; refund webhooks; remote events; central consent records (AR-1 – AR-4) | INTERNET in every version; new DATA TABLE rows, policy and Data safety form; DPDP Data Fiduciary duties for every player, children included (verifiable parental consent); a monthly bill; you on call |
| 3 | **The save format and its identities**: one JSON document, permanent content IDs, coins as Long, time as epoch ms (TD-6, TD-7) | Renaming an ID or changing a number type casually: each needs a migration that ships forever (DR-17) | Every shipped format must load forever, so a wrong choice is carried, never removed |
| 4 | **The package name, the personal Play account, Play App Signing** | A new package name means a new listing (installs, ratings and reviews lost). Google holds the app signing key | Package: impossible on the same listing. Account: an app transfer to an organisation account is possible, but slow. The upload key can be reset through Google |
| 5 | **The product catalogue (v1.2): permanent product IDs; one-time, non-consumable items only** (TD-15) | Reusing a product ID; selling anything consumable safely without a server (refunds can't be clawed back) | Product IDs can never be reused. Changing an item's type later breaks old buyers' ownership logic in old builds (§6) |

Runner-up: **minSdk** (TD-8). Lowering it later is cheap. Raising it strands phones on an old build, which still works offline, so the cost is small.

---

## 12. What breaks at 10× the numbers in §0

**10× the likely case:**

| Number | Likely (§0) | At 10× |
|---|---|---|
| Installs a day | 111 | 1,110 |
| Daily players | 444 | 4,440 |
| Sessions a day | ≈ 1,800 | ≈ 17,800 |
| Ad loads a day (v1.1) | ≈ 270 | ≈ 2,700 (busiest minute ≈ 7) |
| Ownership checks a day (v1.2) | ≈ 1,800 | ≈ 17,800 (busiest minute ≈ 44, ≈ 0.7 a second) |

- **Our servers:** still 0 requests (N-8).
- **Each phone:** exactly the same work, because nothing on a phone depends on how many other players there are.
- **Google** absorbs the rest.
- **Ours to store:** still 0 bytes.

**The first thing to break is you: the reply promises.**
- **Reviews:** [A] about 1 review per 100 installs → 11 a day → 78 a week. At ~3 minutes each, in Tamil or English, that is ≈ 3.9 h a week. The promise: every review answered within 48 h (U-4, C-16).
- **Support emails:** [A] about 1 per 1,000 daily players a day → 4.4 a day → 31 a week. At ~8 minutes each, that is ≈ 4.1 h a week. The promise: acknowledged within 48 h (the auto-reply covers that) and resolved within 30 days (C-3).
- **Together ≈ 8 of your 10 hours a week (N-23).** Building stops first. Then the **48-hour review reply (U-4)** is the first promise missed, and it is the one competitors don't keep, so missing it costs the difference too.
- **What then — a decision for you, not built now:**
  - reply templates in both languages, using Play Console's reply feature;
  - answering within 48 h only reviews of 3★ or below and questions, and the rest weekly. That changes U-4.
  - At 10×, the likely case earns ≈ ₹38,600 a month (4,440 × 30 × ₹0.29, IDEA §4). That meets AR-13's revisit trigger: "revenue that pays for help".

**The second thing: AR-3's trigger.** At 10×, ≈ 237 purchases a month × ₹84 net ≈ ₹20,000 a month passes AR-3's ~₹10,000. Refunds and fake orders then become worth a server check: a free-tier serverless function calling Google's Play Developer API. That would need a new DATA TABLE row and a new decision.

**The third thing: per-model crash visibility.** More phone models cross Play's per-model threshold (8%, TS-23). A crash on one cheap model then lowers the game's visibility on that model. The fix is in the weekly check: look at vitals per model.

**Not breaking:**
- GitHub Pages: ≈ 27 MB a month against 100 GB (4,440 × 1% opening a 20 KB page each day [A] × 30).
- Auto Backup: per player.
- Gmail: 15 GB (from memory).
- The save: it doesn't grow with the number of players.

---

## Knock-on edits to other docs — apply on your yes to TD-2 and TD-8

| File | Now says | Change to |
|---|---|---|
| PRD §8, DT-1, "Who else receives it" | "libGDX sends nothing" | "The game's own code and its AndroidX and Kotlin libraries send nothing: v1 has no INTERNET permission" |
| PRD §8, "SDKs, by name" | "v1 — libGDX only, which sends nothing." | "v1 — AndroidX (Jetpack Compose, Navigation 3, Core), the Kotlin standard library, kotlinx.coroutines and kotlinx.serialization; none sends anything (no INTERNET permission)." |
| PRD C-9 | "the engine's Apache-2.0 licence and NOTICE; the FreeType credit line, if FreeType is used" | "the Apache-2.0 licence and NOTICE texts of AndroidX, Kotlin and kotlinx; no FreeType" |
| PRD F13, F14's Help answer, DR-18, AR-6 | "phones without a screen lock" | "phones without a screen lock, or on Android 7–8" (TD-9) |
| PRD table, Platform | "Android phones and tablets, Google Play only" | add "Android 7.0 or newer" (TD-8) |
| IDEA table, Engine | "libGDX (Java) [F]" | "Superseded by TRD TD-2 (Kotlin + Jetpack Compose) on <date>" |
| RESEARCH R-02, R-18, R-20, R-25, R-35 | libGDX risks | "Closed by TRD TD-2: no libGDX" |

---

## Open questions (TRD)

| ID | Question | Default if you say nothing |
|---|---|---|
| TQ-1 | **TD-2:** Kotlin + Jetpack Compose instead of libGDX? | Needs your yes before M0; nothing is built until then |
| TQ-2 | **TD-8:** minSdk 24 (Android 7–8 phones play, without cloud backup) or minSdk 28 (every phone that can install it can back up; a few percent fewer phones, from memory)? | 24 |
| TQ-3 | Portrait only, on phones and tablets [A]? One-handed play; half the layout work; games may keep it on Android 16's large screens (TS-28) | portrait only |
| TQ-4 | OK to install on this PC: the Android Studio update (Rabbit 3, 2026.2.3), an Android 7.0 emulator image, and the libraries Gradle downloads at the first build? | nothing is installed without your yes |
| TQ-5 | Backup spacing (10 min and 6 h) and Reset deleting unreadable saves [A] | as written |
| TQ-6 | (v1.1) Which Google Mobile Ads SDK artifact, "legacy" or Google's newer one? | decided at v1.1, with its DT-8 check |
| TQ-7 | (v1.2) The Help answer for F-4: items hidden while another Google account is active | written at v1.2 |

**Lookups that need your phone or your login (ME):**
- **ME-1:** Your test phone: Settings → About phone → model, RAM and Android version. Also: is a screen lock set, and is Google backup on (Settings → System → Backup)? Needed for N-20 and the E-3 test.
- **ME-2:** Play Console → Account details: the date the account was created. If it is after 13 Nov 2023, the 12-tester rule applies (Q-12).

---

## Decision log

Appended, never overwritten. A later change gets a new entry that names the one it replaces.

| ID | Date | Decision | Options considered | Why | Forecloses | Status |
|---|---|---|---|---|---|---|
| TD-1 | 2026-12-09 | **Android only**: phones and tablets, Google Play, India | Android · iOS · both | PRD Platform row; US$99 a year for iOS (TS-38) breaks ₹0; no Mac or iPhone | iOS without new screen code | Follows from the PRD |
| TD-2 | 2026-12-09 | **Kotlin + Jetpack Compose**, no game engine | libGDX (IDEA [F]) · Expo/React Native (your default) · Flutter + Flame · Godot | F1/F11: Tamil shaping and typing are Android's job, not ours (R-02, the top risk, exists only with libGDX); 16 KB rule met with no work (TS-19); Google's SDKs called directly; N-18 smallest | libGDX's desktop play and game tooling; cheap iOS | **Needs your yes (TQ-1)** |
| TD-3 | 2026-12-09 | **No server, no accounts, in any version**; Google is the only server | Supabase (your default) · Firebase · our own server | F18, DR-30, DR-31; N-8 = 0; ₹0; DPDP children's duties (L-01, L-05) | cloud save, leaderboards, server purchase checks, remote config | Follows from the PRD and Hardening |
| TD-4 | 2026-12-09 | **No crash or analytics SDK**; Android vitals and Play Console instead | Sentry (your default) · Firebase Crashlytics | H-2; PRD §5 "Dropped" | per-event crash detail, funnels (AR-12) | Follows from the PRD |
| TD-5 | 2026-12-09 | **No over-the-air updates**; every change ships through Play | EAS Update (your default) | F18 (no network in v1); trust: Google reviewed what runs; Play's code policy (TS-39) | fixes within hours (Play review usually takes hours to days) | Decided here |
| TD-6 | 2026-12-09 | **One versioned JSON save document** in a checksummed envelope; atomic writes; 2 time-spread backups; an `unreadable/` folder; our own SaveStore | SQLite/Room · DataStore · event log · protobuf | DR-13 – DR-17, DR-21, DR-22; N-14; one file for Auto Backup | partial queries (none needed) | Decided here |
| TD-7 | 2026-12-09 | **Coins as Long**, saturating at 9 × 10¹⁸; multipliers in Int basis points; time as UTC epoch ms + time since boot + boot count; no floats in the economy | Double · BigDecimal · BigInteger · mantissa/exponent | DR-3, DR-7, DR-10; exact maths | values above 9 × 10¹⁸ without a format migration | Decided here |
| TD-8 | 2026-12-09 | **minSdk 24, targetSdk 36, compileSdk 36; `appCategory="game"`** | minSdk 23 · 26 · 28 | 24 is the ads SDK's floor (TS-15); 36 is Play's rule (TS-18); reach on cheap phones | Android 6 and older | Default; **your call (TQ-2)** |
| TD-9 | 2026-12-09 | **A backup agent decides on every Android level:** back up only the main save, only when end-to-end encrypted or device-to-device; nothing below Android 9 | XML rules only (not enforced below Android 9) · minSdk 28 | DR-18, P-4: "no data collected" must stay true (TS-20, TS-21) | backup on Android 7–8 (AR-6 grows) | Decided here; the PRD text change awaits TQ-2 |
| TD-10 | 2026-12-09 | **Navigation 3** with a single activity | Navigation Compose 2.x · hand-rolled | predictive back and a saved back stack (F17, R-12); stable (TS-5) | — | Decided here |
| TD-11 | 2026-12-09 | **Strings in Android resources** (`values/`, `values-ta/`), switched in place through a localised context | AppCompat per-app languages (recreates the screen) · our own string tables | F1: "switch at once, without a restart"; lint catches missing Tamil (G-10) | — | Decided here |
| TD-12 | 2026-12-09 | **Tests:** JVM unit tests + simulator; Robolectric + Roborazzi screenshots; on-device instrumented tests and Macrobenchmark; Play pre-launch report | Paparazzi · paid device clouds | F1, F13, F17; ₹0 | — | Decided here |
| TD-13 | 2026-12-09 | **CI on GitHub Actions without secrets; release AABs built and signed on this PC**; Play App Signing | EAS Build (your default) · signing in CI | ₹0 (TS-30); keys never near a public repo (C-12) | fully automated releases (not needed) | Decided here |
| TD-14 | 2026-12-09 | **(v1.1) The ads SDK in its own module**, created only after the age and choice gates (DR-33); no UMP | UMP · ad mediation | DR-33, E-4; India only (P-1) | EEA or UK without adding UMP | Decided now, built at v1.1 |
| TD-15 | 2026-12-09 | **(v1.2) Play Billing Library directly**, one-time non-consumables only; ownership from `queryPurchasesAsync`; signature check on the phone; tokens stored as SHA-256 | RevenueCat · our own server check | H-11, DR-34, C-33; ₹0; no new processor | server fraud checks (AR-3); consumables | Decided now, built at v1.2 |
| TD-16 | 2026-12-09 | **No dependency-injection framework**: one hand-written app container | Hilt · Koin | a small app; fewer libraries; faster builds | — | Decided here |
| TD-17 | 2026-12-09 | **Build guards G-1 – G-10** fail the build | a manual checklist only | F18, C-11, C-13, DR-37, E-1 – E-3 | — | Decided here |

---

## Sources

All read on 2026-12-09. T1 means the vendor's own documentation or release page.

| ID | Source | What it says here |
|---|---|---|
| TS-1 | [Compose BOM mapping](https://developer.android.com/develop/ui/compose/bom/bom-mapping) | BOM 2026.12.00 → Compose UI 1.13.1 |
| TS-2 | [Kotlin releases](https://kotlinlang.org/docs/releases.html) | 2.5.0 released 2 Dec 2026; the 2.4 line's latest is 2.4.21 |
| TS-3 | [Android Gradle Plugin release notes](https://developer.android.com/build/releases/gradle-plugin) | AGP 9.5.0 (Oct 2026); needs Gradle 9.6.0; up to API 37 |
| TS-4 | [Android Studio releases](https://developer.android.com/studio/releases) | Stable: Rabbit 3, 2026.2.3 |
| TS-5 | [Navigation 3 releases](https://developer.android.com/jetpack/androidx/releases/navigation3) | 1.2.2 stable (2 Dec 2026) |
| TS-6 | [kotlinx.serialization releases](https://github.com/Kotlin/kotlinx.serialization/releases) | 1.13.0 (11 Nov 2026) |
| TS-7 | [Robolectric releases](https://github.com/robolectric/robolectric/releases) | 4.18.1 (18 Nov 2026) |
| TS-8 | [Roborazzi releases](https://github.com/takahirom/roborazzi/releases) | 1.81.0 (2 Dec 2026) |
| TS-9 | [libGDX releases](https://github.com/libgdx/libgdx/releases) | 1.14.2 (5 Jun 2026), for comparison |
| TS-10 | [React Native releases](https://github.com/facebook/react-native/releases) | 0.88.2 (7 Dec 2026), for comparison |
| TS-11 | [Play Billing Library release notes](https://developer.android.com/google/play/billing/release-notes) | 9.2.1 (8 Dec 2026); minSdk 23 since 8.1.0 |
| TS-12 | [Play Billing Library deprecation](https://developer.android.com/google/play/billing/deprecation-faq) | for new apps and updates: version 8 until 31 Aug 2027, version 9 until 31 Aug 2028 |
| TS-13 | [Integrate Play Billing](https://developer.android.com/google/play/billing/integrate) | pending purchases; automatic reconnection; check purchases on connect; acknowledge within 3 days or they are refunded |
| TS-14 | [Play Billing security](https://developer.android.com/google/play/billing/security) | recommends verifying purchases on a backend |
| TS-15 | [Google Mobile Ads SDK release notes](https://developers.google.com/admob/android/rel-notes) | 25.5.0 (17 Sep 2026): minSdk 24; 25.3.0 added `setAgeRestrictedTreatment` |
| TS-16 | [Google Mobile Ads quick start (legacy)](https://developers.google.com/admob/android/quick-start) | minSdk 24, compileSdk 35+; initialise only after consent and request flags are handled |
| TS-17 | [Google Mobile Ads targeting](https://developers.google.com/admob/android/targeting) | `setMaxAdContentRating`; age-restricted treatment |
| TS-18 | [Play target API level](https://support.google.com/googleplay/android-developer/answer/11926878) | from 31 Aug 2026, new apps and updates must target API 36 |
| TS-19 | [16 KB page sizes](https://developer.android.com/guide/practices/page-sizes) | Kotlin/Java-only apps already support it; from 1 Feb 2027, updates that don't can't be released |
| TS-20 | [Auto Backup](https://developer.android.com/identity/data/autobackup) | 25 MB per app; end-to-end encrypted on Android 9+ with a screen lock; schedule; `requireFlags` from Android 9; `disableIfNoEncryptionCapabilities` |
| TS-21 | [FullBackupDataOutput](https://developer.android.com/reference/android/app/backup/FullBackupDataOutput) | `getTransportFlags()` |
| TS-22 | [Settings.Global](https://developer.android.com/reference/android/provider/Settings.Global) | `BOOT_COUNT`, from API 24 |
| TS-23 | [Android vitals](https://developer.android.com/topic/performance/vitals) | crash 1.09%, ANR 0.47% overall; 8% per phone model |
| TS-24 | [Slow rendering](https://developer.android.com/topic/performance/vitals/render) | 16 ms frames; frozen frames > 700 ms |
| TS-25 | [Play Console: Android vitals](https://support.google.com/googleplay/android-developer/answer/9844486) | email notifications only for anomalies; data from opted-in phones; low-memory-kill rate; excessive slow frames |
| TS-26 | [Play Console statistics](https://support.google.com/googleplay/android-developer/answer/139628) | daily users, 28-day users, retention, time per daily user |
| TS-27 | [Play app size limits](https://support.google.com/googleplay/android-developer/answer/9859372) | base module 500 MB compressed download |
| TS-28 | [Android 16 behaviour changes](https://developer.android.com/about/versions/16/behavior-changes-16) | edge-to-edge can't be opted out of; predictive back; large screens ignore orientation, except games (`appCategory`) |
| TS-29 | [Play testing requirements](https://support.google.com/googleplay/android-developer/answer/14151465) | 12 testers, opted in for 14 days in a row |
| TS-30 | [GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions) | standard runners are free in public repos |
| TS-31 | [GitHub Pages limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits) | 1 GB site; 100 GB a month soft bandwidth; not for e-commerce sites |
| TS-32 | [Expo pricing](https://expo.dev/pricing) | Free: 15 Android + 15 iOS builds, low-priority queue, updates to 1,000 monthly users; Starter US$19 a month |
| TS-33 | [EAS local builds](https://docs.expo.dev/build-reference/local-builds/) | Windows not supported |
| TS-34 | [Supabase pricing](https://supabase.com/pricing) | Free: paused after 1 week of inactivity; 50,000 monthly users; 500 MB; 5 GB egress; 1 GB storage |
| TS-35 | [Billing on Supabase](https://supabase.com/docs/guides/platform/billing-on-supabase) | two free projects |
| TS-36 | [Sentry pricing](https://sentry.io/pricing/) | Developer: free, 1 user, 5,000 errors, no extra volume; Team US$29 a month |
| TS-37 | [RevenueCat pricing](https://www.revenuecat.com/pricing/) | free up to US$2,500 monthly tracked revenue, then 1% |
| TS-38 | [Apple Developer Program](https://developer.apple.com/programs/) | US$99 a year |
| TS-39 | [Play policy: device and network abuse](https://support.google.com/googleplay/android-developer/answer/9888379) | no executable code from outside Play, except interpreted code such as JavaScript |
| TS-40 | [Play service fees](https://support.google.com/googleplay/android-developer/answer/112622) | 15% of the first US$1M a year, when enrolled |
| TS-41 | This PC, checked locally | Windows 11; Ryzen 7 7435HS (8 cores, 16 threads); 15.8 GB RAM; 94 GB free; Studio build 253.30387.90; SDK 35/36/36.1; emulators LowEnd_A9 (API 28, 2 GB, 192 MB heap, 720×1280) and Medium_Phone_API_36.1 |
