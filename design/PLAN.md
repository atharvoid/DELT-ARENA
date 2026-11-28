# Delt Arena: design direction 0.1

Prepared 22 Nov 2026. The interactive preview of the two screens is in [`prototype.html`](prototype.html). Open it in a browser.

## Thesis

A training app for people who lift, run, climb stairs and swim, and want one place that understands all of it.

- Every rep, step and stroke lands in **one ledger**.
- A deterministic **engine** does the math.
- An agent called **Spotter** reads the results, tells you what's off, and rewrites your plan when you approve.

## Market, November 2026

| Camp | Apps | What they nailed | What's missing |
|---|---|---|---|
| Loggers | Strong, Hevy, MacroFactor Workouts, Alpha Progression | Fast set entry, history, PRs. Hevy Trainer (Feb 2026) and MacroFactor Workouts (Jan 2026) added rule-based progression and say it isn't generative AI. | Cardio is manual, custom programs go unchecked, analytics have no verdict. Strong reviews cite watch-sync problems. |
| Prescribers | Fitbod, RP Hypertrophy, Juggernaut | Tell you what to do. Fitbod scores muscle recovery 0–100%. RP adjusts sets from pump, soreness, workload and joint pain. | Little explanation, custom programs second-class, no way to ask why. |
| Endurance platforms | Strava, Runna, Garmin | GPS, routes, segments, social. Strava rebuilt its strength log in May 2026 with muscle maps and rep tracking. | No set-level programming or progression. Wrist rep counting misses leg work. |
| Wearable coaches | WHOOP, Google Health Coach, Apple Workout Buddy | Readiness and conversation. WHOOP estimates muscular load from wrist motion. | They don't see the set ledger, so advice stays generic. |

**Gap:** nobody combines a set-level ledger, all cardio, a transparent engine, and an agent that edits the plan.

## Six upgrades, each buildable today

| Problem today | What Delt Arena does | Why it's buildable |
|---|---|---|
| Typing numbers between sets | Next set pre-filled with the engine's target; one tap confirms; drag to adjust; voice; watch double-tap | Prefill is engine output; speech recognition runs on-device |
| Gym cardio typed by hand | Bluetooth FTMS pairing, or photograph the console and confirm what was read | FTMS is a published Bluetooth standard; reading a console photo is a routine vision-model task |
| Charts without conclusions | Spotter writes a verdict with the sets behind it and a fix you can apply | Volume per muscle and antagonist ratios are arithmetic over a tagged exercise library |
| Custom programs unchecked | Program linter flags volume, balance, session length, cardio clashes | Rules over the same volume math |
| AI coaches invent numbers | Engine computes every number; Spotter explains and proposes; each figure links to its source | Tool-calling LLMs restricted to quoting tool output; UI refuses unsourced numbers |
| Pain invisible to the app | Flag pain on a set; Spotter swaps exercises, adds drills, checks in, says when to see a professional | Joint-stress tags plus a scripted safety flow |

## System

```
Capture ──▶ Ledger ──▶ Engine ──▶ Spotter ──▶ Plan
   ▲           │                                │
   │           └──▶ Arena (crews, duels, shares) │
   └────────────── tomorrow's session ◀─────────┘
```

**Trust contract:** the engine computes, Spotter explains and proposes, the user approves.

### Capture
Sets/reps/RIR, GPS (one tap, auto-pause), Bluetooth FTMS machines, console photos, HealthKit / Health Connect (HR, HRV, sleep, watch swims), pedometer, voice.

### Ledger
Append-only event timeline for strength and cardio. Edits are new events.

### Engine (deterministic, unit-tested)
- **Exercise library:** muscles (primary 1.0, secondary 0.5), equipment, load step, joint-stress tags.
- **Hard set:** ends within ~4 reps of failure. Weekly volume per muscle = sum of fractional hard sets.
- **Estimated max:** Epley with RIR, `w × (1 + (reps + RIR) / 30)`.
- **Progression:** double progression with RIR. Top of range with reps to spare → smallest load step up, reps reset.
- **Readiness:** HRV, sleep, resting HR can lower a day's targets, never raise them.
- **Personal ranges:** start from goal and training age; Spotter moves each muscle's band from pump, soreness, performance and pain over a block.
- **Program linter:** rules below.

### Spotter (agent)
- **Speaks:** morning verdict + up to 4 cards; post-session debrief; Sunday review; on events (PR, missed sessions, pain flag, readiness drop); chat on request.
- **Tools:** read volume / e1RM history / readiness / cardio load; propose plan diff; constrained exercise swap; log pain flag and schedule check-in; schedule deload.
- **Won't:** diagnose or suggest medication; encourage training through red-flag symptoms; change the plan without approval; set calories below a safe floor; quote a number the engine didn't produce.

### Arena (social)
Crews; weekly duels scored on adherence (sessions hit, sets in range, cardio minutes) so levels are comparable; GPS route segments; share cards from the ledger.

## Onboarding (about 90 seconds)

1. **Goal:** lose fat, keep muscle, build muscle, bulk, get stronger, hybrid.
2. **Body:** height, weight, age, training age (sex optional, energy estimates only).
3. **Week:** days, minutes per session, equipment, preferred cardio.
4. **Limits:** injuries, exercises to avoid → joint-stress constraints.
5. **Calibration week:** log at 2–3 RIR so the engine learns real maxes.

| Goal | Strength days | Sets / muscle / week | Rep focus | Cardio | Progression |
|---|---|---|---|---|---|
| Lose fat | 3–4 | 8–14 | 6–12 | 150+ min zone 2, step goal | Hold loads |
| Keep muscle | 2–3 | 4–8, heavy | 5–10 | By preference | Maintain intensity, cut volume |
| Build muscle | 4–5 | 10–20 | 6–15 | 60–120 min zone 2 | Double progression |
| Bulk | 4–6 | 12–20+ | 6–15 | 60–90 min | Push reps each session |
| Get stronger | 3–5 | 6–12 | 1–6 main, 6–10 accessory | 60–90 min | Top sets + back-offs |
| Hybrid | 3–4 + 3 runs | 8–14 | 6–12 | Run plan | Hard legs and hard runs apart |

Starting defaults only; Spotter tunes per muscle.

## Program linter (default rules)

| Severity | Rule | Example message |
|---|---|---|
| Over | Weekly sets above the muscle's ceiling | Quads: 19 sets/week, above your 16 ceiling |
| Under | Weekly sets below the floor | Hamstrings: 6 sets/week, below your 10 floor |
| Balance | Antagonist ratio over limit (default 1.5 : 1) | Push : pull is 1.8 : 1 |
| Over | Too many sets for one muscle in one session | Mon: 14 chest sets in one session |
| Clash | Heavy legs within ~24 h of hard running | Squats Mon 19:00, intervals Tue 07:00 |
| Info | Session length or total hard sets very high | Thu: 96 min, 31 hard sets |

## Cardio capture ladder

| Activity | Automatic | Assisted | Fallback | Watch out for |
|---|---|---|---|---|
| Outdoor run/walk/ride | GPS + motion, auto-pause | Watch via health data | Manual | GPS drift |
| Treadmill | FTMS | GymKit where Apple allows; console photo | Pedometer | Third-party GymKit access unconfirmed |
| StairMaster / stepmill | FTMS stair-climber where supported | Console photo | Pocket steps | Proprietary protocols; barometer can't count floors on a stepmill |
| Bike / rower / elliptical | FTMS | Console photo | Manual | Brand variance |
| Pool swim | Watch laps, strokes, SWOLF | — | Manual laps | Phone can't track swimming |
| Classes / sport | HR → load | — | Manual | No sets, HR only |

## Feasibility

- **v1 (standard APIs):** logging with ghost targets, rest timer + Live Activity, GPS cardio, health import, pedometer, volume engine + linter, e1RM/PRs/progression, onboarding generator, Spotter briefings + plan diffs, console photo capture, pain flags.
- **Next (known path):** FTMS pairing, watch apps with double-tap, voice logging, readiness targets, Arena, widgets.
- **Bets:** camera form / bar speed, automatic rep counting, GymKit, verified gym leaderboards, nutrition loop.

## Design language: Thermal

- **Color is for body data only.** Cold `#5468FF` → cool `#9B74FF` → ember (in range) `#FF7A3D` → high `#FFB547` → hot `#FFEEC0`.
- **Chalk `#F1EFEA` is the only action color.**
- **Type:** Archivo (variable width + weight) for numerals and headlines; Geist for UI; Geist Mono for labels and math.
- **Load-weighted numerals:** the weight's font weight and width scale with % of estimated max.
- **Balance ring:** 12 muscle groups, antagonists mirrored left/right (front delt ↔ rear delt, chest ↔ upper back, side delt ↔ lats, triceps ↔ biceps, abs ↔ lower back, quads ↔ hamstrings); each wedge = weekly hard sets vs personal band.
- **Ergonomics:** numbers ≥ 7:1 contrast; targets ≥ 48 px; primary action in the bottom 40%; one tap per on-target set; motion only when data changes.

## Roadmap

1. **Core loop:** onboarding, program generator, logger, rest timer, volume engine, linter, GPS, health import. Exit: median set-log time < 3 s.
2. **Spotter:** verdict and cards, plan diffs, pain flow, chat, weekly review. Exit: most diffs applied.
3. **Capture everywhere:** console photos, FTMS, watch apps, voice. Exit: most gym cardio captured without typing.
4. **Arena:** crews, duels, segments, share cards. Exit: organic partner invites.

## Open decisions

- Native iOS first (recommended) or cross-platform from day one?
- Nutrition in scope, or read from an existing tracker?
- Arena scoring: adherence (fair) or performance (exciting, needs verification)?
- Name: "Delt Arena" as product, or "Delt" with "Arena" as the social tab?
- Business model: free logger + paid Spotter tier is the clearest split.

## Sources

- Hevy Trainer: https://help.hevyapp.com/hc/en-us/articles/38385724273047-Hevy-Trainer-Explained-How-It-Builds-Your-Workout-Program
- MacroFactor Workouts: https://macrofactor.com/workouts/ · https://macrofactor.com/mm-jan-2026/
- Strava strength overhaul: https://9to5mac.com/2026/05/21/strava-adds-dedicated-strength-training-support-for-sets-reps-weight-and-muscle-groups/ · https://the5krunner.com/2026/05/21/strava-strength-training/
- WHOOP Strength Trainer: https://www.whoop.com/us/en/thelocker/the-research-and-development-behind-strength-trainer/ · https://the5krunner.com/2026/02/28/new-whoop-strength-trainer-update/
- Fitbod recovery: https://help.fitbod.me/hc/en-us/articles/360006269014-Muscle-Recovery
- RP Hypertrophy: https://help.rpstrength.com/hc/en-us/articles/32600173777815-How-does-the-app-determine-when-to-add-weight-reps-and-sets
- Google Health Coach: https://blog.google/products/fitbit/personal-health-coach-public-preview/ · https://androidauthority.com/google-health-app-coach-rebrand-3664205/
- GymKit on iPhone (iOS 27): https://www.macrumors.com/2026/06/09/apple-expands-gymkit-to-iphone-and-airpods-pro-3/ · https://engadget.com/2252843/ios-27-iphone-airpods-gymkit-compatibility-explained/
- Workout Buddy: https://www.dcrainmaker.com/2025/07/apple-watchos-26-workout-beta-real-world.html
- Garmin strength recording: https://www8.garmin.com/manuals/webhelp/forerunner245/EN-US/GUID-7C8D56F5-E9F5-4825-9F66-3CC9124B2979.html
- Bluetooth FTMS: https://www.fitscope.com/blog/bluetooth-ftms-integration-for-fitness-apps · https://abscreations.netlify.app/apps/ftms/climber
- Volume dose-response (preprint): https://sportrxiv.org/index.php/server/preprint/view/460
- Strong reviews: https://justuseapp.com/en/app/464254577/strong-workout-tracker-gym-log/reviews
