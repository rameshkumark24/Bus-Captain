# Bus Captain — Product Requirements (PRD)

> **Status:** written 2026-11-24. **This file is the source of truth for what Bus Captain is and does.** [IDEA.md](IDEA.md) (including its Hardening decisions), [RESEARCH.md](RESEARCH.md) and [COMPETITORS.md](COMPETITORS.md) are the background it was built from. Read them for evidence, not for decisions. Where they disagree with this file, this file wins.
> **Scope:** what and why. How it is built (engine, code structure, file formats, libraries) belongs in the TRD.
> **Changing it:** a product decision is written here first, dated, then built. If this file says nothing about something, ask the owner before building it.
> **Every session reads this file before touching code.**

**Labels.** Unmarked = decided by the owner. **[A]** = an assumption made while writing; correct it if wrong. **[Q]** = undecided, listed in §10. Bracketed IDs (P-, U-, H-, B-, E-, DT-, AR-, L-, R-, X-) name the rule or finding in the background files that a line comes from. Every rule is restated here in full, so nothing needs looking up.

| | |
|---|---|
| Name | **Bus Captain**. "Captain" means the driver, as Indian mobility apps use it (Rapido Captain). Tamil display name பஸ் கேப்டன் [A] |
| Platform | Android phones and tablets, Google Play only. No iOS |
| Where | **India only** (P-1). Any other country only after a legal check of that country |
| Package name | `io.github.rameshkumark24.busgame`, permanent from the first upload |
| Languages | English and Tamil, switchable at any time |
| Price | Free. v1 has no ads and no purchases |
| Network | v1 works with no connection and cannot send anything (H-1) |
| Audience | 13 and over; never marketed to children |
| Running cost | ₹0. Free tools and free tiers only; any paid item needs the owner's explicit yes, with its price and the free alternative |
| Owner | One person with a personal Google Play developer account; up to 10 hours a week |

---

## 1. What this is

Bus Captain is an offline idle tycoon game for Android in which you run your own bus company in Tamil Nadu: you start with one old town bus in Coimbatore, watch it fill, depart and pay out, and reinvest in upgrades, buses, routes and cities until managers run it for you. It is for Tamil Nadu bus fans and Tamil-speaking idle-game players on ordinary Indian phones, in Tamil or English, with fictional companies, a coin currency, no sign-up and no network. Its promise, in the words a player would use to a friend: **"It's a bus company game that's actually Tamil Nadu — in Tamil, with real towns like Kovai and Ooty, and you paint your own buses."**

**Why v1 exists:** to learn whether Tamil players **come back** and **share their bus**, and whether enough of them find it to justify more work (§12). Money comes later, in two steps: rewarded ads for adults (v1.1), then cosmetic purchases (v1.2).

**Positioning (internal only, never in public text):** for Tamil Nadu bus fans who never find their own towns, boards and buses in a bus game, Bus Captain is the bus-company tycoon that is genuinely Tamil Nadu — in Tamil, from Coimbatore to Ooty, with buses you paint yourself — unlike all-India simulators that put Hindi signs on Coimbatore's shops. Store text never names or compares other apps (U-2).

---

## 2. The user

**Who**
- **Tamil Nadu bus fans.** They love the state's buses (town buses, mofussil buses, the Ooty ghat road), play Indian bus *driving* games, and paint Tamil Nadu liveries for them. Many are school-age: Tamil Nadu searches for "bus livery" and "bus simulator" spike in school holidays. A large share will be **under 18, whom Indian law treats as children** (§8).
- **Tamil-speaking idle-game players** tired of ad-heavy tycoons. How many there are is unknown.
- **On cheap phones:** 2–3 GB RAM Android, often short of storage, often with patchy data.

**Not for:** children under 13; players who want to steer a bus; players outside India (not targeted).

**The moment of need**
- A few spare minutes (on a bus, between classes, at a tea break) and a wish for something that grows without effort.
- Wanting to see *their own place* in a bus game and not finding it: "when I choose tamilnadu side coimbatore there are so many hindi letters are in the shops" (a review of an all-India bus sim, 7 Nov 2026).
- Wanting to show friends a bus they made, in WhatsApp groups and Instagram stories.

**What they do today instead**
1. **Play all-India or Indonesian driving sims** (the biggest has over 10 crore installs). The maps don't feel like Tamil Nadu, and requests for Tamil Nadu keep appearing in 2026 reviews, at about 1% of review text.
2. **Paint Tamil Nadu liveries through livery-mod apps** for those sims: templates, folders and downloads that fail ("This app can only use who knows coding"). That wave is fading: "bus livery" searches in India are down about 70% since 2022.
3. **Play foreign idle bus tycoons**, set in other countries' cities, where forced ads are the top complaint (51% of the leader's 3-star reviews).
4. **Do nothing.**

**What they want that we will not give:** real operators and political liveries (TNSTC, MTC, SRS, Komban, a party's bus). The law and the owner's rules forbid it. Bus Captain removes the *friction* of making a bus your own, not that wish, and gives each fan their *own* company instead.

**The unproven bet:** Indian bus fans search "bus simulator" far more than "idle game" or "tycoon game" (Google Trends, India: 61 against 1–2). Whether a sim fan enjoys running the company instead of driving the bus is the biggest unknown. v1 is the test (§12).

---

## 3. The core loop

**Watch a bus pay out → spend on whatever makes the next payout bigger → watch it pay out bigger.**

It turns at three speeds:

| Speed | What repeats |
|---|---|
| Every few seconds, while playing | A trip: passengers board, the bus departs, returns and pays; the player spends |
| Each return visit | Offline earnings are collected on Welcome back, then spent |
| Every few days | Prestige: the company starts again, earning faster for good (Reputation Stars) |

**As a new player experiences it:**
1. First launch: choose **English** or **தமிழ்**. The Coimbatore depot appears.
2. One old town bus stands in a bay. Passengers queue and board, and the count climbs. The destination board reads, for example, காந்திபுரம் / Gandhipuram.
3. A one-line hint says to tap the whistle. The bus departs and moves along the route strip.
4. It returns, and coins burst out with a sound. **The first payout lands within 10 seconds of the depot appearing.**
5. The player spends: an upgrade, another bus, a new route.
6. **Within the first minute, "Paint your bus":** pick one of 6 colours and put a company name on the board; the bus leaves in the new colours (U-1).
7. **Within the first session**, the Coimbatore manager becomes affordable. Once hired, buses leave on their own, and the city earns while the player is away.
8. **After about 30–60 minutes**, the second city (Tiruppur) unlocks with a celebration, followed once by "Share your bus" (U-1).
9. The player leaves. On return, **Welcome back** shows the time away and the coins earned, up to 4 hours' worth.
10. **Around day 3: prestige.** The company restarts in Coimbatore with a permanent multiplier.

**The difference lives inside the loop:** the buses that fill up are the ones the player painted, and the boards, places and sounds are Tamil Nadu's.

**The game day** (D1): one in-game day lasts about 20 real minutes. Demand rises and falls through it, so every session sees its **peak hours**. Offline earnings use the day's average demand.

**Pacing targets**, checked by the balance simulator before each release: 2nd bus ≈ 2 min · 1st new route ≈ 5 min · 2nd city ≈ 30–60 min · 1st prestige ≈ day 3.

---

## 4. Features — v1

v1 is the first version as the Business verdict sized it: **15 screens; Coimbatore → Tiruppur → Ooty; livery v1 and the share card; prestige; no ads, no purchases**, plus the trust work from the Hardening decisions. Each feature gives what it does, acceptance criteria to check by hand, what the player sees when it fails, and what it does not do. The rules behind the features are in §7.

### F1. Language
**Does:** asks once, at first launch, for English or Tamil. Every word the game shows (menus, hints, boards, signs, help) appears in that language. It can be changed at any time in Settings.
**Acceptance criteria**
- Given a fresh install, when the game first opens, then after the splash the player sees two equal buttons, "English" and "தமிழ்", and nothing else is asked.
- Given தமிழ் is chosen, when any screen shows, then all its text is Tamil and correctly joined: கொ, கோ, கௌ, க்ஷ, ஸ்ரீ and "பேருந்து நிலையம்" look right to a native reader.
- Given any screen, when the language is changed in Settings, then all text switches at once, without a restart, and nothing else changes.
- Given the game went to the background and came back (including after Android reclaimed its graphics memory), then every Tamil word is still drawn: no blanks, no boxes.
- Given a release candidate, when a native speaker has not signed off every Tamil string and sign (U-5), then it does not ship.

**When it fails:** the player should never see it fail. Broken Tamil is a release blocker, caught before release.
**Does NOT:** choose a language by itself; offer other Indian languages; ship machine-translated Tamil.

### F2. Depot and the bus cycle
**Does:** the home screen: bays, a passenger queue, buses, a route strip, coins and income per second. Each trip: the bus arrives → passengers board (the count climbs) → it departs → travels the route strip → returns → coins burst with a sound. Until the city has a manager, the player taps the whistle to send each bus.
**Acceptance criteria**
- Given a fresh install, when the depot first appears, then the first payout lands within 10 seconds and needs at most one tap (the whistle).
- Given a bus leaves with W passengers waiting and S seats, then on return it pays min(W, S) × the route's fare, times any multipliers.
- Given a breakdown, then the bus is visibly delayed for a short time, then finishes the trip and pays in full.
- Given the depot is idle on screen, then it runs at 30 fps or better on the 2–3 GB test phone.
- Given a hint is showing, then it is one line, and it disappears once the hinted action is done.

**When it fails:** nothing fails visibly here. A breakdown is a short, visible delay, never a loss.
**Does NOT:** let the player drive or steer; show real timetables, fares or route numbers; give passengers names or stories.

### F3. Routes and demand
**Does:** each route has a fare, a trip time, a capacity and a demand that rises and falls through the game day. v1 has **9 routes, 3 per city**, in two tiers, **town** and **mofussil**, including the **Ooty ghat route**: slower, with a bonus fare. Routes are named after real local places, such as bus stands and localities [A]. The Routes panel also assigns buses and hires the city's manager (F6).
**Acceptance criteria**
- Given the Routes panel, then each route shows its fare, trip time, demand by hour of the game day, and the buses on it.
- Given 20 real minutes of play, then demand completes one full game day with visible peak hours.
- Given the Ooty ghat route, then its trips take longer than a comparable mofussil route's and pay a bonus fare.
- Given a locked route, then it shows its unlock cost, and once affordable it unlocks in one tap.

**When it fails:** a route the player can't afford shows its cost and how many coins are missing; the button stays disabled. No pop-up.
**Does NOT:** show real timetables or fares; offer the express or night sleeper/AC tiers (later).

### F4. Upgrades
**Does:** five upgrades, each bought ×1, ×10 or Max: **Seats** (more passengers per trip), **Engine** (shorter trips), **Boarding**, the conductor (faster boarding), **Bays** (more buses boarding at once), **Maintenance** (fewer and shorter breakdowns).
**Acceptance criteria**
- Given any upgrade, then its cost and its effect show before buying.
- Given coins for k more levels, when Max is tapped, then exactly k levels are bought and coins stay at 0 or above.
- Given fewer coins than 10 levels cost, then ×10 is disabled [A].
- Given a purchase, then the next trip shows its effect, and income per second updates.

**When it fails:** an unaffordable option is disabled and shows how many coins are missing.
**Does NOT:** sell upgrades for real money. Upgrades are bought with coins only.

### F5. Garage — buses
**Does:** lists the player's buses (model, route, livery) and the models for sale, grouped by tier. Buying a bus adds it to the company; assigning it puts it on a route. v1 has **4 fictional bus models** across the town and mofussil tiers.
**Acceptance criteria**
- Given a bus, when it is assigned to a route, then it runs that route from its next departure.
- Given a model in a tier not yet reached, then it shows what unlocks it.
- Given a bus is bought, then it arrives in the company livery (DR-23).
- Given a release, then every model name and badge is fictional and has had a quick web and Play Store search (L-14).

**When it fails:** an unaffordable model shows the missing coins.
**Does NOT:** use any real manufacturer's name, logo or badge (Ashok Leyland, Tata, Volvo, BharatBenz…).

### F6. Managers
**Does:** each city has one manager, hired with coins from that city's Routes panel. With a manager, the city's buses leave as soon as boarding ends, and **the city keeps earning while the player is away**. The Coimbatore manager is affordable within the first session.
**Acceptance criteria**
- Given a city without a manager, then a boarded bus waits in its bay until the whistle is tapped.
- Given the manager is hired, then buses leave on their own, with no taps.
- Given the player leaves with no manager hired anywhere, then nothing is earned offline.
- Given the balance simulator, then the Coimbatore manager is affordable within the first session.

**When it fails:** unaffordable → the cost and the missing coins.
**Does NOT:** have its own screen in v1 (the cross-city Managers screen comes later); show managers modelled on real people.

### F7. Tamil Nadu map and new cities
**Does:** a map of Tamil Nadu with its 12 cities. In v1 the player starts in **Coimbatore** and can unlock **Tiruppur** and **Ooty** with coins; each unlock opens that city's depot and routes, with a celebration. The other 9 (Erode, Salem, Madurai, Trichy, Thanjavur, Tirunelveli, Chennai, Kanyakumari, Vellore) are shown locked.
**Acceptance criteria**
- Given the map, then it shows Tamil Nadu only, never an outline of India, drawn from public-domain data (Natural Earth) and not traced from OpenStreetMap or Google Maps (P-11).
- Given enough coins, when Tiruppur is unlocked, then a celebration plays, its depot and routes open, and, at the first unlock only, "Share your bus" appears (F10).
- Given one of the 9 cities locked in v1, when it is tapped, then it says it comes in a later update and shows no price (DR-24).
- Given the balance simulator, then the 2nd city arrives about 30–60 minutes into play.

**When it fails:** an unaffordable city shows its cost and the missing coins.
**Does NOT:** show government emblems or the Tamil Nadu state seal; let the 9 cities be bought in v1.

### F8. Offline earnings and Welcome back
**Does:** while the player is away, every city with a manager keeps earning at its game-day average, up to **4 hours' worth**. On return, Welcome back shows the time away, the coins earned and whether the 4-hour cap was reached.
**Acceptance criteria**
- Given a managed city, when the player is away 1 hour, then the coins paid are within 5% of what 1 hour of live play would have paid.
- Given 10 hours away, then exactly 4 hours' worth is paid, and the screen says the cap was reached.
- Given the phone's clock was moved backwards, then that absence pays nothing, and nothing is taken away.
- Given the clock was moved forward 3 days, or the phone restarted with a changed clock, then at most 4 hours' worth is paid.
- Given a change of time zone or daylight saving, then the real time away is paid (up to the cap).
- Given the game is killed straight after Welcome back, when it reopens, then the same absence is not paid again.

**When it fails:** when an absence earns nothing (no manager, or the clock went backwards), Welcome back is not shown [A]. The game never accuses anyone of cheating.
**Does NOT:** offer 2× (that comes with ads and the free daily boost in v1.1); extend the cap [Q]; send notifications.

### F9. Prestige
**Does:** once a run has earned enough, the player can start the company again for **Reputation Stars**, a permanent income multiplier. The Prestige screen shows the stars on offer, the new multiplier, what resets and what stays, and asks for confirmation.
**Acceptance criteria**
- Given a run that would earn 0 stars, then the prestige button is disabled and shows how far away the first star is (DR-19).
- Given at least 1 star on offer, when Prestige opens, then it shows the exact number of stars, the new multiplier, and two lists: what resets and what stays (DR-20).
- Given the player confirms, then the stars are added, the company restarts at the Coimbatore start, and the multiplier shows in income per second.
- Given the game is killed during a prestige, when it reopens, then the player is wholly before or wholly after it, with the stars counted once.
- Given the balance simulator, then the first prestige comes around day 3.

**When it fails:** nothing to fail; Cancel leaves everything as it was.
**Does NOT:** sell stars; let a prestige be undone.

### F10. First-minute paint and the share prompt (U-1)
**Does:** two one-time moments that show every new player the promise. **"Paint your bus"**, within the first minute: pick one of 6 colours and put a company name on the board, and the bus leaves in the new colours. **"Share your bus"**, after the first city unlock: an invitation to make the share card (F12).
**Acceptance criteria**
- Given a fresh install, when about 40–60 seconds of play have passed, then "Paint your bus" appears once.
- Given the moment is open, then the bus changes colour within 3 taps.
- Given "Suggest a name" is tapped, then a fictional name fills the board and can be accepted in one tap.
- Given the player skips either moment, then play carries on, the bus keeps its colours and a suggested name [A], and the moment does not come back (only Reset progress starts it over). The editor (F11) and Share (F12) stay one tap away.
- Given either moment, then "Not now" is as visible as the main button (P-7).

**When it fails:** a refused name gets the friendly message from F11.
**Does NOT:** require a name; block play; ask anything personal; repeat itself.

### F11. Livery editor and company name
**Does:** paints a bus in layers (body, stripes, roof, window frame, bumper) using our palettes and **6 patterns, 2 of them kolam-style**. Sets the **company name** on the name board, in Tamil or English. Picks a **fictional number plate** from a list. Applies the design to **one bus or all buses**. Name entry uses the phone's own keyboard, so every Tamil keyboard works.
**Acceptance criteria**
- Given any change, then the preview updates at once, and "Apply to this bus" and "Apply to all buses" both work.
- Given name entry, then the phone's own keyboard opens, and composed Tamil letters type correctly.
- Given a name reaching 20 letters, counted as a reader counts Tamil letters rather than as computer characters, then no more can be typed.
- Given a name containing a blocked word (DR-25) in English, Tamil or Tanglish, including spaced-out, look-alike-letter or hidden-character spellings, then it is refused with a friendly message in the player's language and the "Suggest a name" button.
- Given names that must pass, such as "Tatabad Travels" and everyday Tamil names, then they are accepted.
- Given a plate, then it can only be picked from fictional plates, never typed.

**When it fails:** "This name can't be used. Try another, or tap Suggest a name." in the player's language; the previous name stays.
**Does NOT:** import photos, allow free drawing, or read or write files; offer real operators' liveries or logos, deities, or religious or political symbols; let the player edit the destination board (it shows the route's destination [A]); keep a library of saved designs, a horn picker or livery codes (all later).

### F12. Share card
**Does:** makes a square or story-shaped picture of the player's bus with the company name, the game's name and the Play Store link, and hands it to Android's share sheet for whatever app the player picks (WhatsApp, Instagram…).
**Acceptance criteria**
- Given the Share preview, when Share is tapped, then Android's share sheet opens with the picture and a caption holding the Play link tagged `utm_source=share`.
- Given any two players, then their links are identical: no player code of any kind.
- Given a share finishes or is cancelled, then the picture is deleted, and it is never in a backup.

**When it fails:** if the share is cancelled or no app can take it, the player is back on the preview with nothing lost.
**Does NOT:** keep a gallery or feed inside the game; upload anything anywhere.

### F13. Saves and backups
**Does:** saves progress automatically and detects damage. Keeps 2 backup copies on the phone. Android's Auto Backup restores the save on a new phone, end-to-end encrypted, on phones with a screen lock. Tells the player when a backup was used, and never touches a save from a newer version.
**Acceptance criteria**
- Given the game is killed in the middle of saving, again and again, when it reopens, then the last complete save loads.
- Given a damaged main save, when the game starts, then the newest good backup loads and dialog #31 says "Your save was damaged; restored from 10:42" (the backup's time).
- Given a save written by a newer version, when an older version starts, then dialog #32 says "Update the game to load this save", and nothing is written.
- Given a save from an older version, when the new version starts, then it loads with nothing lost.
- Given a phone with a screen lock and Google backup turned on, when the game is installed on a new phone with the same Google account, then the progress is back.

**When it fails:** #31 or #32, as above. If no readable save or backup exists, a new game starts and the unreadable files are left untouched (DR-15).
**Does NOT:** offer cloud save, accounts, or sync between two phones; back up phones without a screen lock (AR-6; the Help answer says so).

### F14. Settings, help and reset
**Does:** one Settings screen: language · sound, music and vibration · number format · battery saver · privacy policy · **Help & complaints** · credits and licences · app version · **Reset progress**.
**Acceptance criteria**
- Given each number format (Indian: L, Cr · international: K, M, B · scientific), then every number on every screen follows it, and the Indian format switches to letter suffixes past about 1,000 Cr. The default is Indian [A].
- Given battery saver is on, then the game draws less often and earns exactly the same (DR-6).
- Given "Privacy policy" is tapped, then the policy opens in the browser, in the game's language, showing the same version as THE DATA TABLE (§8).
- Given Help & complaints, then it shows: an email button that opens the mail app to the support address with only the app version filled in; the grievance contact's name and role; "We reply within 48 hours and resolve within 30 days"; how to escalate to the Online Gaming Authority; and the help answers (offline earnings stop at 4 hours; a new phone gets the progress back only with a screen lock and Google backup turned on).
- Given Reset progress, then it asks twice, then removes everything DR-22 lists, and the game starts fresh at the depot.
- Given Credits & licences, then it shows every asset credit and every open-source notice §8 (C-9) requires.

**When it fails:** no mail app → the support address is shown to copy [A]; no browser → the policy's address is shown [A].
**Does NOT:** offer account deletion (there are no accounts), Ads & privacy (v1.1) or restore purchases (v1.2).

### F15. Stats
**Does:** lifetime playtime, trips, coins earned, cities unlocked and prestiges. Testers screenshot it to report their progress.
**Acceptance criteria**
- Given play, then the numbers match what happened, survive prestige, and clear only with Reset progress.

**When it fails:** a new game shows zeros and the line "Your first trip will show here" [A].
**Does NOT:** leave the phone; compare or rank players.

### F16. Sound and feel
**Does:** a coin sound on every payout; **one original horn tune**; **recorded conductor calls** ("Gandhipuram! Gandhipuram!") [A]; vibration on payouts and purchases. Sound, music and vibration each switch off separately.
**Acceptance criteria**
- Given each switch, then it takes effect at once and is remembered.
- Given a release, then every recorded voice in it has the speaker's signed one-page permission on file (H-12, B-8).

**When it fails:** if no signed voice exists, the release ships without conductor calls rather than with an unsigned one [A].
**Does NOT:** use film songs or film melodies; imitate any real person's voice; refer to Vijayakanth (P-9).

### F17. Cheap phones, every screen
**Does:** runs smoothly on 2–3 GB RAM phones and fits every screen shape.
**Acceptance criteria** (on the owner's 2–3 GB test phone)
- The splash lasts under 3 seconds; idle screens hold 30 fps; the download (AAB) is under about 40 MB.
- On notched, tall and tablet screens, nothing important sits under a notch or a system bar, and the game fills the screen edge to edge.
- The system back gesture closes the open panel or dialog; on the depot it leaves the game [A].
- Tap targets are large, and no information is carried by red versus green alone.
- In Play Console, the crash rate stays under 1.09% and the ANR rate under 0.47% (Play's bad-behaviour thresholds).

**When it fails:** a build that misses these doesn't ship.
**Does NOT:** download anything after install, or need a network.

### F18. Sends nothing (v1)
**Does:** v1 cannot reach the internet. It ships without the internet permission, and the release build fails if any library adds that permission or any other permission outside the allow-list (H-1, B-1). The only things that leave the phone are Android's end-to-end-encrypted backup of the save, and the share card when the player shares it.
**Acceptance criteria**
- Given airplane mode, then a full session plays exactly as it does online.
- Given the release build, then the internet permission is absent, and adding it makes the build fail.
- Given the backup rules, then they cover only the save and require end-to-end encryption; anything else makes the build fail.

**When it fails:** the player never sees it; the build stops.
**Does NOT:** contain analytics, crash reporting, remote settings, an events file, ads or billing.

---

## 5. Not in v1

Everything below is in IDEA.md's full plan. **Most of it waits for one reason: v1 is the cheapest test of whether players come back, share the game and find it, and every extra feature delays that answer.** Money also waits for the stop rule (§12), because legal advice is the first real cost.

| Item | Why it waits | What brings it in |
|---|---|---|
| **Rewarded ads (v1.1):** "watch a short ad" for 2× offline earnings, a Rush Hour boost (#20) or a free upgrade; the neutral age screen (#37); the ad choice at the first ad tap (#38); Ads & privacy in Settings (#39) | Needs paid legal advice first (India's DPDP law, children, consent) | The stop rule passes on day 90 → advice → v1.1 |
| **Free daily boost for everyone (v1.1):** one free Rush Hour or 2× per real day (H-6) | It exists so players without ads aren't far behind, so it arrives with ads | v1.1 |
| **In-app purchases (v1.2):** pattern packs ₹49, a starter pack ₹79 (cosmetics and a permanent time boost, never coins), a ₹99 "skip the ad" pass [Q]; the shop (#22), pending payments (#24), restore, Terms & refunds (#40), seller details | Needs advice on India's e-commerce rules; makes the owner's home address public on Google Play (accepted, AR-5) | v1.1 is live and the advice is in |
| **The other 9 cities**, about 30 routes in all, the **express** and **night sleeper/AC** tiers, 11 more bus models (15 in all), a cross-city **Managers** screen (#9) | Content costs the most time. v1 carries the least content that still has prestige | v1 passes its checks (§12); players report running out of content |
| **Festival events:** Pongal and Deepavali rush, monsoon week, temple-festival crowds, from a calendar inside the app (#17, #35) | Reasons to return come after we learn whether the core loop alone brings people back. Event art shows crowds, kolams, lights, sugarcane and rain, **never deities, temples or religious symbols** (H-4) | v1 passes its checks (the rest of M4) |
| **Daily reward** (7-day calendar), **3 daily tasks**, **achievements** as our own in-game list (#18, #19, #21) | Same | Same |
| **Notifications:** local, opt-in, introduced by a priming screen (#4) | Indian phone makers kill background work, so notifications can't be relied on. When they come: no push service and no token, ever (H-15) | v1 passes its checks |
| **Livery library** (#14), **horn picker**, more patterns, editing the destination board | v1's livery shows first whether players' energy goes there | Closed-test and share numbers show the painter is used |
| **Rating prompt** (#36): Google's review card after a happy moment, with no question first and never tied to a reward (H-13). **In-app update prompt** (#34) | Each is a new Google library: it needs a DATA TABLE row and a Data safety check first (E-2) | A row added in §8 |
| **Extending the 4-hour offline cap** | How it is extended is undecided [Q] | A decision recorded here |
| **Later:** livery codes (colours and pattern IDs only, never free text, P-10); a home-screen income widget; new regions (Kerala, Karnataka) as prestige content; livery contests on Instagram (no prize with money value without advice, H-14); more Indian languages; iOS (its own Tamil text path, US$99 a year); more countries (a legal check for each) | Not needed to test the idea; several cost money or legal work | An owner decision, recorded here first |

**Dropped, not waiting.** Reopening any of these is a new owner decision, recorded here first:
- **Interstitial ads and banner ads**, ever (U-3). Rewarded ads only, opt-in, never blocking progress.
- **Analytics and crash-reporting SDKs**, Firebase included, in every version (H-2).
- **Google Play Games:** achievements, cloud save, leaderboards (H-3).
- **A remote events file** (H-4).
- **Accounts, chat, multiplayer, an in-app gallery or feed:** no server, so nothing to moderate.
- **Selling coins or anything random** (P-6).
- **Photo import and free drawing** in the livery editor (H-8); **typed plates and destination boards** (H-7).
- **Per-player share links** and install-referrer tracking (H-10).
- **Paid user acquisition:** an install costs about ₹7.50–₹19 and earns about ₹1.16 in the likely case.
- **Google's EU consent tool (UMP):** needed only if the EEA or UK is ever added.

---

## 6. Screens — v1

Numbers follow IDEA.md's full screen list, so later screens keep theirs. v1 has **15 screens**, plus the Help & complaints panel and the privacy-policy link inside Settings, two save dialogs, and two one-time moments shown over the depot.

| # | Screen | Purpose | With no data (first time) |
|---|---|---|---|
| 1 | Splash | The logo while the art loads; under 3 s on a cheap phone | The same every time |
| 2 | Language picker | First launch only: two big buttons, English / தமிழ் | — |
| 5 | **Depot** (home) | Bays, queue, buses, route strip, coins, income per second, one hint | One old town bus in bay 1, a short queue, 0 coins, the hint "Tap the whistle" |
| 6 | Routes panel | Per city: each route's fare, trip time and demand by hour; assign buses; unlock routes; hire the manager | Coimbatore's first route with the starter bus on it; the other routes locked with their costs; the manager's cost |
| 7 | Upgrades panel | Seats, Engine, Boarding, Bays, Maintenance; ×1 / ×10 / Max | Every upgrade at its first level with its cost; unaffordable buttons disabled, showing the missing coins |
| 8 | Garage | The player's buses (model, route, livery) and the models to buy, by tier | The starter bus; the other 3 models, the mofussil ones showing what unlocks them |
| 10 | Tamil Nadu map | The 12 cities: open or locked, unlock cost, income; a celebration on unlock | Coimbatore open; Tiruppur and Ooty with their costs; 9 cities marked "coming in a later update" |
| 11 | Welcome back | Time away, coins earned, whether the 4-hour cap was reached | Not shown when nothing was earned [A] |
| 12 | Livery editor | Layers, palettes, patterns, name board, plate; apply to one bus or all | The starter livery, and the company name or a suggested one |
| 13 | Name entry | The phone's own keyboard, the 20-letter limit, "Suggest a name" | An empty box with a hint |
| 15 | Share preview | The square or story card, then Android's share sheet | Never empty: the player always owns at least the starter bus |
| 16 | Prestige | Stars on offer, the new multiplier, what resets and what stays; confirm | Before the first star: the button disabled, with the distance to the first star |
| 25 | Settings | The rows in F14, with the Help & complaints panel, the privacy-policy link and Reset progress (asks twice) | Defaults: the chosen language, sound on, Indian numbers [A], battery saver off |
| 27 | Credits & licences | Asset credits and open-source notices | Always full |
| 29 | Stats | Lifetime playtime, trips, coins earned, cities, prestiges | Zeros and "Your first trip will show here" [A] |
| 31 | Save restored (dialog) | "Your save was damaged; restored from 10:42" | Only after a restore |
| 32 | Save from a newer version (dialog) | "Update the game to load this save"; nothing is written | Only in that case |
| — | "Paint your bus" moment | U-1, within the first minute | Once per save |
| — | "Share your bus" prompt | U-1, after the first city unlock | Once per save; not repeated after prestige |

**Standard screens that don't apply in v1:** sign-in, session expiry and account deletion (there are no accounts; Reset progress covers deletion); offline states (the game is offline); permission requests (v1 asks for none); age and ad-choice screens (v1.1, #37–#39).

---

## 7. ⭐ The rules of the domain

The business logic that isn't obvious. Each rule has an ID (DR-) so code, tests and later decisions can name it. Rules tagged (v1.1) or (v1.2) are decided now and apply from that version.

### Coins and numbers
- **DR-1** The currency is **coins**, shown with a coin icon, never with ₹, "Rs" or "rupees". Coins are never sold, never bought, and never turn into anything outside the game (P-6).
- **DR-2** A trip pays **min(passengers waiting, seats) × the route's fare**, times the multipliers (upgrades, Reputation Stars). It pays when the bus returns, exactly once.
- **DR-3** No number ever goes negative, overflows or becomes NaN. Amounts stop at the largest value the game can hold instead of wrapping round. Every value is checked before it is saved.
- **DR-4** No purchase can take coins below 0. Max buys as many levels as the coins cover, and no more.
- **DR-5** A breakdown is only a delay. It never removes coins, buses, boarded passengers or progress.
- **DR-6** Battery saver, language, sound and number format never change what is earned.
- **DR-7** Live play and offline earnings come from one set of rules. For the same city and the same time, they agree within 5%.

### Time
- **DR-8** There are two clocks. The **game day** (about 20 real minutes) drives demand and its peak hours. **Real time** drives offline earnings and, later, the free daily boost (v1.1), daily rewards and festival dates.
- **DR-9** Only cities with a hired manager earn offline. One absence pays at most **4 hours' worth**. In v1 the cap is fixed; how it is later extended is open (Q-7).
- **DR-10** Time away is measured by the phone's time-since-start whenever the phone hasn't restarted. After a restart it falls back to the wall clock, still capped at 4 hours. A clock moved backwards pays nothing for that absence and takes nothing away. A jump forward pays at most 4 hours.
- **DR-11** Honest cases are never punished: time-zone changes, travel, daylight saving and ordinary restarts pay the real time away, up to the cap. The game never accuses anyone of cheating.
- **DR-12** (v1.1) Anything given "once per real day" needs both a new local date **and** at least 20 hours since the last one.

### Saves
- **DR-13** One save per phone: one company, no save slots, no profiles [A].
- **DR-14** A save is written so that an interruption at any moment leaves either the old save or the new one complete, never a mix. Offline earnings and the new time checkpoint are saved together, in one write.
- **DR-15** Two backup copies are kept on the phone. **A save the game can't read is never overwritten or deleted.** The newest good backup loads instead, and dialog #31 tells the player, with the backup's time. If nothing is readable, a new game starts in a new file and the unreadable files stay where they are [A].
- **DR-16** A save from a newer version is never written to. The game shows #32 and writes nothing until it is updated.
- **DR-17** Older saves are carried forward to the new version and never lose anything the player earned or made. Every save format that has shipped must load in every later version.
- **DR-18** Android's Auto Backup copies only the save, and only end-to-end encrypted (P-4). Phones without a screen lock get no backup (AR-6).

### Progress, prestige and reset
- **DR-19** Prestige is offered only when it would earn at least 1 Reputation Star [A]. Stars only ever grow; nothing in v1 spends them [A].
- **DR-20** Prestige **resets** coins, buses, upgrades, routes, managers and unlocked cities (back to the Coimbatore start). It **keeps** Reputation Stars, the company name, the company livery (the design last applied to all buses) [A], lifetime stats and settings; from v1.1 the age band and ad choice; from v1.2 purchases.
- **DR-21** A prestige is all or nothing. If the game dies in the middle, the player is wholly before or wholly after it, and the stars are added once.
- **DR-22** **Reset progress** asks twice. It deletes everything the player made (progress, Reputation Stars, the company name, liveries, stats) plus the backups on the phone and the share cache. It keeps the settings (language, sound, number format) [A]; from v1.1 the age band and ad choice; from v1.2 purchases, since Google's record decides those. The encrypted copy in the player's Google Drive is replaced on Android's own schedule.
- **DR-23** A new bus arrives in the company livery. A bus painted on its own keeps its design until it is repainted [A].
- **DR-24** Nothing is shown with a price unless it can be bought now or later in this version. The 9 cities locked in v1 say "coming in a later update", with no price [A].

### Names, liveries and sharing
- **DR-25** **The company name:** one per save; at most **20 letters, counted as a reader counts Tamil letters**, not as computer characters; typed in Tamil or English, or taken from "Suggest a name". Control and direction-changing characters are removed. **A whole word on the blocklist is refused** in English, Tamil or Tanglish, including spaced-out, look-alike-letter and hidden-character spellings. The blocklist covers slurs; real operators and transport corporations (TNSTC, SETC, MTC, KSRTC…); manufacturers (Ashok Leyland, Tata, Volvo, BharatBenz…); and political parties. Matching is by whole word, so "Tatabad Travels" passes.
- **DR-26** "Suggest a name" offers only fictional names that pass DR-25 and have been checked against real operators before release.
- **DR-27** Plates and destination boards are never typed. Plates are picked from fictional plates; destination boards show the route's destination.
- **DR-28** Liveries use only our colours and patterns: no photos, no free drawing, no files in or out.
- **DR-29** The share link is one fixed link, the same for everyone, tagged `utm_source=share`. The share picture lives only in the cache, is deleted after sharing and is never backed up.

### Who can see what
- **DR-30** Nothing a player makes reaches another player inside the game. The only way out is the player's own tap on Share, to the app they choose. The company name appears only on the player's screen and on cards they share.
- **DR-31** In v1 the developer sees no player's data. Nothing leaves the phone except the encrypted Auto Backup copy, which neither Google nor the developer can read. The developer sees only: Play Console totals (installs, active users, ratings, store visits by source), crash summaries from Android vitals, public reviews, and emails players choose to send.
- **DR-32** Support emails are read by the owner only; the complaints log keeps dates, category and outcome, never names. Testers can't see each other; the feedback form is anonymous; notes use tester numbers.
- **DR-33** (v1.1) Google's ad servers get data (DT-8) **only from players whose age band is 18+ and who chose Personalised or Basic, and only from their first ad tap.** Players under 18, of unknown age, or who chose No ads send nothing: no ad code ever starts for them.
- **DR-34** (v1.2) Payment details stay with Google. The phone keeps only what was bought and a fingerprint of each purchase, never the purchase token itself. The owner sees orders in Play Console. The owner's home address shows on the store page.

### What is irreversible
- **DR-35**
  - The package name, from the first upload.
  - A confirmed prestige.
  - A confirmed Reset progress.
  - A shared card: once sent, it is out of our hands. That is why the name is checked when it is typed, not when it is shared.
  - A shipped save format (DR-17).
  - (v1.1) The age answer. It is asked once and kept through Reset; only clearing the app's data or reinstalling asks again (AR-2, Q-16).
  - (v1.2) The home address on Google Play: copies scraped earlier stay out there even if it is removed later.
  - A country added to the store list brings its laws from that day (P-1).

### What must never happen twice
- **DR-36**
  - A trip's payout; an absence's offline earnings; a prestige's stars.
  - The language picker (first launch only; afterwards it lives in Settings).
  - "Paint your bus" and "Share your bus" (once per save; P-7, no nagging).
  - Dialog #31 for the same restore.
  - (v1.1) The age question. The ad-choice question (afterwards it lives in Settings). An ad's reward: once for a finished ad, nothing for one closed early, once even if Google reports it twice. The free daily boost (DR-12).
  - (v1.2) A purchase's grant: once per purchase, across reinstalls and restores. Each purchase is acknowledged in the session it arrives, because Google refunds it after 3 days without one.

### What must never happen at all
- **DR-37**
  - An interstitial or banner ad, or an ad that blocks progress (U-3).
  - (v1.1) An ad, ad code or ad data for anyone under 18, of unknown age, or who chose No ads.
  - Selling coins, anything random, or anything that can be risked for a chance at more: no spins, bets, mystery boxes, double-or-nothing (P-6).
  - Fake countdown timers, guilt-trip "No thanks" text, or repeated nagging. "No thanks" is always as visible as "Yes" (P-7).
  - Real operators, transport corporations, manufacturers, logos or badges; real celebrities; film songs or film melodies; deities, temples or religious symbols; political parties, colours or symbols; Vijayakanth, his films or slogans, or DMDK colours or symbols (P-9).
  - An outline of India; government emblems; the Tamil Nadu state seal.
  - Real timetables or real fares: real place names only.
  - A question about the player's real name, phone, email, location, contacts, photos or files, or a permission to reach them.
  - A network call in v1.
  - A save lost or silently overwritten.
  - A GPL or AGPL dependency (P-12).

---

## 8. Compliance requirements

From RESEARCH.md, restated as product requirements. **Not legal advice.** v1 needs no lawyer: it collects no data and sells nothing (L-16). Professional advice is needed **before v1.1 (ads)** and **before v1.2 (purchases)**, and is bought only after the stop rule passes (§12).

### Before the first tester (v1)
- **C-1 Privacy policy** (L-15, B-5): at a public web address (GitHub Pages), in English and Tamil, written from THE DATA TABLE and showing its version. Linked in Play Console and inside the game (Settings → opens the browser). The site uses no cookies, analytics or outside fonts. v1 says: who the developer is; that the game collects no personal data; that game data stays on the phone and Android may back it up, encrypted, to the player's own Google account; that sharing happens only when the player taps Share; children; contact; effective date; how changes are announced. It has one short section per DATA TABLE row.
- **C-2 Data safety form** (L-06, S04): "No data collected, none shared". This is true only because the backup is end-to-end encrypted (DT-1) and the player starts every share (DT-2). Deletion answer: no accounts; Reset progress or uninstalling deletes everything. The form is updated **before** any upload that changes data (E-19).
- **C-3 Help & complaints** (P-2, P-3; India's online gaming Rules 2026, r.20, in force since 1 May 2026): a Settings row with a **dedicated free support email** (never a personal one), a named grievance contact with their role, "we acknowledge within 48 hours and resolve within 30 days", and the escalation route: a player who is unhappy with our answer may go to the Online Gaming Authority within 30 days. The same text is on the website.
- **C-4 Complaints routine** (B-6): a Gmail filter with an automatic acknowledgement; a private log (dates, category, outcome; no names); a weekly check; reply templates for data questions ("what do you hold about me?", "delete my emails"). A test complaint before each release must get the automatic reply (E-18).
- **C-5 Content rating and audience** (X-04, L-05): the rating questionnaire answered honestly (no violence, no gambling, no user interaction). Target audience 13–15, 16–17 and 18+. Icon, screenshots and text in a business-tycoon tone, nothing that suggests a children's app.
- **C-6 Ads declaration:** "No" in v1.
- **C-7 Store listing** (X-03, U-2): title at most 30 characters; no emoji, ALL CAPS, or "#1 / best / top"; keywords ("bus tycoon", "bus game", "idle bus", "Tamil bus game", "bus company") woven into sentences in English and Tamil, never listed. First line, in Tamil and English: **"Run your own Tamil Nadu bus company"**. The icon and screenshots 1–2 show a player-painted bus at a Tamil-signed bus stand. It says tycoon, not simulator. It never names or compares other apps.
- **C-8 India only** (P-1, E-17): the store's country list is India. Adding any other country needs a legal check of that country first: the EU, UK and Switzerland need Google's certified consent tool and possibly a paid EU representative; the US brings COPPA; the Tamil-diaspora countries haven't been researched.
- **C-9 Licences** (P-12, L-13): the Credits & licences screen and CREDITS.md list every asset and its licence; the engine's Apache-2.0 licence and NOTICE; the FreeType credit line, if FreeType is used; the OFL text for each font (Noto Sans Tamil and the Latin font). CC0 packs keep their licence file. **No GPL or AGPL dependency, ever.** The map comes from Natural Earth (public domain), never traced from OpenStreetMap or Google Maps (P-11).
- **C-10 Names and marks** (P-8, L-14): an IP India trademark search for "BUS CAPTAIN" and "CAPTAIN" in classes 9, 28 and 41 before the first upload (owner task). Every fictional company, manufacturer and model name gets a quick web and Play Store search before it ships.
- **C-11 Permissions and libraries** (E-1, E-2): v1 asks for no permission that reaches the network, and the build enforces it. A new library ships only after it has a DATA TABLE row.
- **C-12 Repository** (B-10, E-20): no signing keys, passwords, personal data or tester emails in the public repository; GitHub secret scanning with push protection on; the release checklist searches for keystores and email addresses before each release.
- **C-13 Release checklist** (B-7), filled in for every release: permissions; backup rules; DATA TABLE version = privacy policy version = Data safety answers; country list = India; content rating; no keys or personal data in the repository; Google Play's current technical rules (target API level, 16 KB page-size alignment).
- **C-14 Testers** (B-9, DT-4): a Google Group whose members can't see each other; an anonymous feedback form that says at the top who reads the answers and why; answers and notes deleted 90 days after public launch.
- **C-15 Voices** (B-8, DT-5): a signed one-page permission for every recorded voice, kept privately, never in the repository.
- **C-16 Review replies** (U-4): every Play review answered within 48 hours. Not a legal duty; a promise competitors don't keep.

**Ongoing:** check MeitY and Online Gaming Authority notices each quarter, in case social games like ours are required to register (R-33); keep a maintenance window each July–August for Google Play's yearly requirements (R-14).

### v1.1 — ads (decided now, built later)
- **C-20 Advice first:** India's DPDP law (whether we are a Data Fiduciary; the notice and consent wording); whether a self-declared 18+ is enough; whether no-ID contextual ads may go to under-18s (Q-13). Bought only after the stop rule passes.
- **C-21 Neutral age screen** (#37; B-11, E-5): once, at the first v1.1 launch, before the depot. Year of birth (month only for the borderline year); no default; no hint that any answer unlocks anything. Stores only the band and the date asked. Unknown = under 18. Kept through Reset.
- **C-22 Ad choice** (#38; B-12, L-04): at the player's first tap on "watch an ad", never at launch. A short notice in Tamil and English saying what Google receives; three equal buttons, **Personalised / Basic / No ads**; nothing pre-selected. Recorded on the phone: notice version, choice, date, app version. Each notice text is versioned in the repository.
- **C-23 The ads SDK starts only for 18+ players who chose Personalised or Basic, and only after the choice** (H-5, E-4). A network capture on a real phone shows no ad traffic for anyone else, and none before the choice. This is a release gate (B-17).
- **C-24 Taking the choice back is as easy as giving it** (#39; B-14, E-6): Settings → Ads & privacy changes it in at most 2 taps, with a pointer to Android's "Delete advertising ID".
- **C-25 Rewarded ads only** (U-3, E-8, E-9): never interstitials or banners, never blocking progress. A reward only after a finished ad, once. Everyone gets one free boost per real day. In the simulator, a player who never watches ads reaches the first prestige within 1.25× the ad-watcher's time.
- **C-26 AdMob account settings** (P-14, E-7): gambling and real-money-game ad categories blocked; an ad-rating limit that matches the game's rating; dated screenshots of both in the release checklist; a monthly look at the ad review centre; anything that slips through is blocked on sight.
- **C-27 Test ads only** in every build that isn't the production release; never ask anyone to tap an ad (R-13).
- **C-28 Store forms before the upload:** privacy policy and Data safety v2 from THE DATA TABLE; ads declaration "Yes"; the advertising-ID declaration; app-ads.txt on the developer site [A].
- **C-29 DPDP duties** (L-01): a published contact for data questions; answers within 90 days; breach notification. They apply from about May 2027, but v1.1 is designed to them from the start.
- **C-30** Before enabling ads, check Play Console's developer profile page to confirm that an ads-only account shows no address (Q-15).

### v1.2 — purchases (decided now, built later)
- **C-31 Advice first:** which category of India's e-commerce rules applies, what must be displayed, and the wording of the Terms and refunds.
- **C-32 Google Play Billing only**, with no other way to pay. Enrol in the 15% service-fee tier; add the PAN to the payments profile (0.1% tax withheld instead of 5%).
- **C-33 Google Play's records are the truth** (H-11, E-15): ownership is re-read from Google Play at each launch when online. The phone keeps only product IDs and fingerprints of the tokens. Pending payments (UPI) grant nothing until paid and show "waiting for Google to confirm". Every purchase is acknowledged in the session it arrives. Refunded items disappear at the next launch. All items are permanent (none are used up). Restore is available.
- **C-34 Nothing sold is coins, random, or riskable** (P-6, E-16). At each release, the Play Console catalogue is compared with what each product grants.
- **C-35 Seller details** (L-11, B-19) in Help & complaints: legal name, the public address, support email, grievance officer. A Terms & refunds page (#40). Any purchase that doesn't work as described is refunded.
- **C-36** The owner's home address shows on the store page (decided 2026-11-24, AR-5).
- **C-37** A chartered accountant once revenue starts (GST, income tax).

### THE DATA TABLE

> **DT v1, 2026-11-24.** Moved here from IDEA.md (Hardening §3) on 2026-11-24. **This is the only copy kept current from now on.** The privacy policy and the Play Data safety form are written from this table. When a row changes, both change in the same release (B-7, E-19).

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

---

## 9. Vocabulary

One word for each thing, in the game, the store listing, the code and these documents. The Tamil words are set by the native speaker's glossary (Q-1) and recorded here once it exists.

| Use | Meaning | Never |
|---|---|---|
| **Bus Captain** | The game. "Captain" = the driver | "Bus Mudhalali" (old working name) |
| **company** · **company name** | The player's bus business · the name on its name board | "corporation" (sounds like the government transport corporations), "username", "profile" |
| **coins** | The currency, with a coin icon | ₹, "Rs", "rupees", "cash", "money" |
| **depot** | The player's base in a city, where buses board | "terminal", "station" |
| **bay** | A boarding place in the depot | "platform", "slot" |
| **bus stand** | A real place a route goes to, e.g. Gandhipuram | "bus station", "terminal" |
| **route** · **trip** | A line between two places · one departure and return | "line" · "run", "ride", "journey" |
| **whistle** · **dispatch** | The tap that sends a bus · sending it | "launch", "go" |
| **passengers** · **fare** | People on board · the coins one passenger pays | "customers", "users" · "ticket price" |
| **town** · **mofussil** · **ghat** | The two v1 route tiers · the Ooty hill route. Later: **express**, **night sleeper / AC** | "intercity", "level" |
| **bus model** · **bus** | A type for sale · one the player owns | "vehicle", "skin" |
| **Seats · Engine · Boarding · Bays · Maintenance** | The five upgrades. Boarding is the conductor | "speed boost", "capacity +" |
| **manager** | Hired per city; sends buses automatically | "bot", "AI", "auto-play" |
| **breakdown** | A short delay, never a loss | "crash", "accident" |
| **game day** · **peak hours** | The 20-minute day · its busy times | "Rush Hour" (kept for the later boost) |
| **offline earnings** · **Welcome back** | What managed cities earn while the player is away · the screen that shows it | "idle income", "AFK" |
| **prestige** · **Reputation Stars** | Starting again for a permanent multiplier · its reward. The player-facing name for prestige is open (Q-6) | "rebirth", "ascend", "reset" (Reset means Reset progress) |
| **Reset progress** | Wiping the save (DR-22) | "delete account" |
| **livery** · **paint** | A bus's design · the verb for making one | "skin", "mod", "wrap", "template" |
| **name board** · **number plate** · **destination board** | The parts of a bus that carry words | "sticker", "banner" |
| **share card** · **Share your bus** | The picture · the action | "post", "upload", "publish" |
| **Suggest a name** | The button that offers a fictional name | "random name" |
| **Help & complaints** | The Settings row and panel | "Contact us" alone |
| **player** | Whoever plays, in every text | "user" in game text |
| (v1.1) **watch a short ad**, **free daily boost**, **Personalised / Basic / No ads**, **Ads & privacy** | The ad offer, the daily freebie, the three choices, the Settings row | "consent wall", "free coins" |
| (v1.2) **pattern pack**, **starter pack**, **skip-the-ad pass** [Q] | The planned items | "Remove Ads" (there are no forced ads to remove), "VIP", "coin pack" |

**Never, anywhere** (game, listing, social posts):
- Gambling words: "win", "bet", "jackpot", "spin", "lucky", "mystery box", "prize", "double or nothing", "cash out", "withdraw".
- Pressure words: "hurry", "last chance", "limited time", "only today".
- "#1", "best", "top" in the listing.
- "simulator" or "driving game" for this game: it is a **bus company tycoon**.
- "kids", "for children".
- Real operators, manufacturers, parties or people, and other apps' names in public text.

---

## 10. Open questions

Genuinely undecided. Each one is left open here, not covered by a guess.

**Before the build reaches them (v1)**
- **Q-1 Who writes and checks the Tamil?** The native-speaker check is a release gate (U-5), so v1 can't ship without a named person. The same person writes the Tamil glossary for §9.
- **Q-2 Who records the conductor calls?** Each voice needs a signed permission (H-12). If nobody signs, v1 ships without voices (F16).
- **Q-3 Trademark.** The IP India search for "BUS CAPTAIN" and "CAPTAIN" (classes 9, 28, 41) hasn't been done; it must come before the first upload. On a clash only the title changes, because the package name is neutral.
- **Q-4 The store title and the Tamil name**, e.g. "Bus Captain: Bus Tycoon" (23 characters) and பஸ் கேப்டன்.
- **Q-5 Number plate format.** A realistic "TN 38 …" plate could match a real bus; a clearly fictional format costs authenticity.
- **Q-6 What prestige is called on screen.** IDEA's "Expand to a new region" doesn't fit v1, where Tamil Nadu is the only region.
- **Q-7 How the 4-hour offline cap becomes extendable** (an upgrade? stars? a boost?). v1 ships a fixed 4 hours.
- **Q-8 Whether each upgrade applies per city, per route or per bus.** The economy design decides; record it here.
- **Q-9 The support address and the grievance contact's published name and role** (P-2, P-3): not yet created or chosen.
- **Q-10 Retention periods:** support emails 12 months after a case closes; complaints log 3 years. Proposed in the Hardening pass; the owner hasn't confirmed them.
- **Q-11 How much share traffic success check 2 can see.** Play fills the UTM field only for some traffic sources.
- **Q-12 The Play account's creation date.** Assumed after 13 Nov 2023, so the rule of 12 testers for 14 days applies.

**v1.1 (ads)**
- **Q-13** Is a self-declared 18+ enough to treat a player as an adult? May no-ID contextual ads go to under-18s? (Legal advice, C-20.) If self-declaration isn't enough: no ads in India, purchases only (AR-2).
- **Q-14** Does the ads SDK send anything before it is started? UNVERIFIED; the network capture (C-23) answers it.
- **Q-15** Does an ads-only Play account show the owner's address? Check before enabling ads (C-30).
- **Q-16** A player who answered "under 18" and later turns 18 stays ad-free until they clear the app's data, because only the band is stored. Accept that, or store the year?

**v1.2 (purchases)**
- **Q-17** A ₹99 "skip the ad" pass instead of "Remove Ads": the owner to confirm.
- **Q-18** E-commerce classification, Terms and refund wording (legal advice, C-31).
- **Q-19** How Data safety treats purchase history: recheck at v1.2.

---

## 11. Accepted risks

Decisions dated 2026-11-24 (Hardening decisions). If a "revisit" event happens, the risk comes back here first. **Where the safe option costs too much, the honest trade is to accept.** AR-1 to AR-4 each have a safe option (a server, ID checks, a backend, central consent records) that would cost money, collect more personal data, or both. For a single-player offline game earning ₹0 so far, that's the wrong trade today.

| ID | We accept | Why — and what the safe option would cost | We revisit if |
|---|---|---|---|
| AR-1 | Players can cheat their own game: edited saves, clock tricks, modded APKs | Stopping it needs a server; nobody else is affected (no rankings, trading or chat) | We add anything shared between players |
| AR-2 (v1.1) | Age is self-declared: a child can say "18+", see ads, and send AdMob the data in DT-8 | ID-based checks collect far more than the game itself and cost money. Softened by a neutral question, asked once, with nothing visible to gain (C-21, free daily boost) | The v1.1 advice says self-declaration isn't enough → no ads in India, purchases only |
| AR-3 (v1.1, v1.2) | Free rewards and cosmetics on rooted or modded phones | Server checks need a paid backend and storing purchase tokens; only cosmetics and boosts are at stake | Purchase revenue above ~₹10,000/month, and refunds or fake orders appear |
| AR-4 (v1.1) | No central record of consent. Our proof is the dated notice text in git, the release tags and the on-device record | No server. Under DPDP the burden of proof is ours | The v1.1 advice says it isn't enough |
| AR-5 (v1.2) | The owner's home address is public on Google Play | Decided 2026-11-24 (L-12); the organisation route costs ~₹9,500–₹22,000 in the first year | The owner changes their mind |
| AR-6 | Phones without a screen lock get no backup, so a reset or a new phone loses progress | Encryption keeps "no data collected" true (P-4); the Help answer tells players | Lost-progress complaints pile up |
| AR-7 | Uninstalling loses progress, apart from Auto Backup | No accounts and no cloud save (H-3) | Same |
| AR-8 | People outside India play through VPNs or APK mirror sites | Not targeted and nothing sold to them; no GDPR or COPPA work (P-1) | We add a country (a legal check first) |
| AR-9 | Clones, re-uploads and reskins on other stores | Can't be prevented; Play's IP complaint form is free for copies on Play | A clone appears on Google Play |
| AR-10 | The name filter misses things, so a rude or real-brand name can reach a shared card | Only the player shares it; the filter catches the common cases | A complaint from a real company or the public |
| AR-11 (v1.1) | A money-game ad slips past AdMob's blocks, which is an offence under India's 2025 gaming law | Blocks and monthly checks are what ad networks offer; only "no ads" is certain | Any such ad is seen: block it at once and recheck the categories |
| AR-12 | We see little: no funnels, no first-session drop-off, the 18+ share only estimated, crash detail only from opted-in phones | Each extra insight means another SDK and more data, much of it from children (H-2) | The §12 checks fail and Play Console plus the closed test can't say why |
| AR-13 | One person, one personal Play account, one inbox | Zero cost. The auto-reply covers the 48-hour acknowledgement; resolving within 30 days still needs the owner | Revenue that pays for help or an organisation account |

---

## 12. Success

**The bet:** Tamil Nadu bus fans, who search for driving sims, will play, return to and share a bus-*company* tycoon that is genuinely theirs. v1 is the test. The owner's bar is **₹10,000 a month by month 12 after public launch**; the Business verdict's likely case reaches about ₹3,900 (39%) and needs about 260 organic installs a day to reach the bar (likely: about 100).

**The v1 checks** — one month after public launch, all free in Play Console:

| # | Check | Pass | How it is measured |
|---|---|---|---|
| 1 | **They come back** | Daily ÷ 28-day active users ≥ 15%, and at or above similar games | Play Console statistics: daily and 28-day active users; the peer comparison |
| 2 | **They share it** | ≥ 10% of store-listing visitors arrive from share-card links tagged `utm_source=share` | Play Console store-listing acquisition, by UTM source. The softest check (Q-11) |
| 3 | **They like it, and it's stable** | ≥ 4.3★ from ≥ 30 ratings; crash rate < 1.09%, ANR rate < 0.47% | Play Console ratings; Android vitals |

**If all three pass**, the owner puts in more time: v1.1, then the rest of the plan. **If any fails**, fix the weakest one or stop. No money is spent either way.

**Also watched:**
- **The promise is noticed** (U-6): the closed test asks every tester "How would you describe this game to a friend?" Answers like "a Tamil Nadu bus game where you paint buses" mean it works.
- **One-week early warning**, run alongside the first milestone: once the first side-view bus exists, testers post three "my bus" cards in Tamil Nadu bus-fan WhatsApp groups and Instagram stories, and the owner holds ten conversations with fans ("Would you play a game where you *run* the bus company instead of driving?"). **Go:** at least 30 people outside the testers' own circles ask to join the test within 7 days, **and** at least 6 of 10 fans say yes and name what they'd want. If both fail, rethink the format before the livery milestone; don't stop the build on this alone.

**The STOP RULE** — from the Business verdict, word for word:

> **STOP RULE:** on **day 90 after public launch** (about early June 2027 if launch is early March 2027), look at Play Console. **If new installs average under 100 a day over the last 30 days, stop:**
> - no paid legal advice;
> - no v1.1 or v1.2 work;
> - the game stays up at ₹0 a month.
>
> Otherwise continue to ads (v1.1), and check the bar itself at **month 12** (about March 2028).

---

## Change log

| Date | Change |
|---|---|
| 2026-11-24 | PRD created from IDEA.md (with the Hardening decisions), RESEARCH.md and COMPETITORS.md. It becomes the source of truth; THE DATA TABLE moves here. |
