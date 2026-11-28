# Delt Arena: concept and prototype record

This file records the original idea for the app (as the founder described it), the direction it was turned into, and exactly what the first prototype contains. Read it with [`PLAN.md`](PLAN.md), which has the research, system design and roadmap, and [`prototype.html`](prototype.html), the interactive two-screen prototype. Open the HTML file in any browser.

- Published preview: https://claude.ai/artifact/GXiYGDn8zqSRE9geFKWeuB (private until shared)
- Created: 22 Nov 2026 · Recorded: 28 Nov 2026
- Status: design direction 0.1. No app code yet.

---

## 1. The original idea, in the founder's words (summarised)

A gym logging app that is the newest way people track their fitness goals, covering both the gym and all cardio. It should sit somewhere between **Strava, Hevy, Strong** and everything else, with a **futuristic UI/UX** well ahead of current apps, good enough to win design awards and "App of the Year", and it should top every ranking for usability too.

### Tracking
- **Strength:** while working out, the user enters weight and reps for each exercise.
- **Cardio machines:** the same for cardio. Example: on a **StairMaster**, the user records speed or level, time and steps.
- **Running and swimming:** running uses the phone's live location to track direction, route and speed. Swimming is tracked too.
- **One tap:** tracking should be automated and start with a single tap.

### Statistics and the AI agent
- An **AI agent works on the user's behalf**. There is a chat, but chat is *not* the main feature.
- It shows statistics for every workout and exercise and points out **where the user is lacking**.
- The user can **go back and forth** with it. Example: *"My left shoulder hurts in this particular exercise. Can you give me some drills?"* The answer must include an **AI safety disclaimer**.
- It checks **muscle balance**. Example: hamstrings under-worked and quads over-worked → suggest adding mobility work and rebalancing.
- It tells the user **how much weight or how many reps to add next session** for proper **progressive overload**.

### Onboarding and programs
- On first open, the app asks for the **goal**: weight loss, bulking, muscle retention, hypertrophy (and similar).
- It asks for **weight, height** and **how many days a week** the user can train.
- It then **creates a customised program**.
- Users can also **build their own programs** (exercises, sets, reps). If what they build is **well above normal ranges**, the app **warns them**.

### The brief to the designer
- Think out of the box, go wide on assumptions, and be creative.
- Focus on what can be built easily and tracked correctly, so the upgrade is something users feel, not buzzwords.
- First research competitors and conventional approaches, then create the system and design plan, then show **two design screens** to judge whether the direction is right.

---

## 2. How the idea was shaped

| Founder's idea | Became |
|---|---|
| AI agent that isn't primarily a chat | **Spotter**, an agent whose output is a daily verdict line plus action cards. Chat sits behind an "Ask Spotter" button. |
| "Which part I'm lacking", hams vs quads | **Balance Ring**: 12 muscle groups with antagonists mirrored (quads ↔ hamstrings, chest ↔ upper back, front ↔ rear delts, side delts ↔ lats, triceps ↔ biceps, abs ↔ lower back). A lopsided week looks lopsided. |
| Progressive overload suggestions | A deterministic **engine** (Epley estimated max with reps in reserve, double progression). Spotter explains the result but never calculates it. |
| Warn when a custom program is above average | A **program linter** that flags over/under volume, antagonist imbalance, oversized sessions, long sessions and leg/run clashes. |
| Shoulder pain + drills + disclaimer | **Pain flags** on sets, a check-in card with a 0 / 1–3 / 4–6 / 7+ rating that changes the plan, drills, and a red-flag safety note. |
| StairMaster speed/time/steps | A **cardio capture ladder**: Bluetooth FTMS pairing → photo of the machine console read by a vision model → steps counted from the phone in your pocket → manual entry. |
| Live location for running | One-tap GPS with auto-pause, splits and route. Swimming comes from a watch, because a phone can't track it. |
| Goal → customised program | About 90 seconds of onboarding: goal, body, week, limits, then a calibration week. |
| Futuristic, award-level design | The **Thermal** design language: body data shown as a heat map (cold → ember → white-hot), chalk-white action buttons, and load-weighted numerals. |
| Strava-style social | **Arena**: crews, weekly duels scored on adherence, route segments, share cards. |

**Core rule:** the engine computes, Spotter explains and proposes, the user approves. Spotter never shows a number the engine didn't produce.

The name **Delt Arena** comes from the repository name. "Delt" as the app with "Arena" as the social tab is an open option.

---

## 3. The prototype

One HTML page (`prototype.html`) with two working phone screens at the top and the full plan below them. Both phones run on illustrative example data, not real user data.

### Screen A: Today (Spotter's home screen)

Top to bottom:

1. **Header:** `SAT 22 NOV · WEEK 3 OF 6 · HYPERTROPHY`.
2. **Verdict line**, written by Spotter: *"Recovered and ready. Your hamstrings are this week's weak link."* ("hamstrings" is shown in cold blue.)
3. **Readiness chips:** 82 ready · HRV 64 ms ↑ · slept 7h 40m.
4. **Balance Ring**, labelled PUSH · FRONT on the left and BACK · PULL on the right. Each wedge shows weekly hard sets against that muscle's own target band (dashed). The centre shows a balance score of **64/100**. Tapping a wedge shows that muscle's sets and range. Example data:

   | Muscle | Sets | Range | State |
   |---|---|---|---|
   | Rear delts | 6 | 8–14 | cool |
   | Upper back | 12 | 10–18 | in range |
   | Lats | 11 | 10–16 | in range |
   | Biceps | 9 | 8–14 | in range |
   | Lower back | 5 | 3–8 | in range |
   | **Hamstrings** | **6** | 10–16 | **cold** |
   | **Quads** | **19** | 10–16 | **hot** |
   | Abs | 7 | 6–12 | in range |
   | Triceps | 10 | 8–14 | in range |
   | Side delts | 12 | 10–20 | in range |
   | Chest | 14 | 10–18 | in range |
   | Front delts | 8 | 6–12 | in range |

   Below the ring: glutes 8, calves 5, forearms 4.
5. **Card · Balance:** "Hamstrings are running cold". Quads at 19 and hamstrings at 6 give a 3.2 : 1 ratio against a 1.5 : 1 limit. It shows comparison bars and a proposed plan diff for Tuesday:
   - \+ Romanian deadlift 3 × 8 (hams +3)
   - \+ Nordic curl, lowering only, 2 × 5 (hams +2)
   - − Leg extension 4 → 1 sets (quads −3)
   - = Hams 11 · Quads 16 · 1.45 : 1

   **Apply to Tuesday** animates the ring (score 64 → 89), updates the verdict line and becomes **Undo**. **Show the math** lists the counted sets: leg curl 4 × 1.0, hip thrust 4 × 0.5, squat 4 × 0.0 for hamstrings, which counts zero because squats barely lengthen the hamstrings under load.
6. **Card · Today's targets:** "Three lifts are ready to move"
   - Incline DB press 30 → 32.5 kg (hit 12, 12, 11 at 1 in reserve)
   - Chest-supported row 27.5 kg × 12 (one more rep)
   - Cable lateral raise 10 kg, hold (two sets went to failure)
7. **Card · Left shoulder:** overhead press swapped for landmine press after Thursday's 3/10 pain flag. Drills: band external rotation 2 × 15, wall slides 2 × 10, side-lying external rotation 2 × 12. "How does it feel today?" offers None / 1–3 / 4–6 / 7+, and each answer gives a different plan response. Safety note: *Spotter isn't a clinician; get checked if pain is sharp, worsening, wakes you at night, or comes with numbness, tingling or weakness.*
8. **Card · Cardio:** zone 2 at 84 of 150 min, with +12 from today's StairMaster and an incline walk suggested for Sunday. Steps average 7.9k against a 10k goal.
9. **Ask Spotter** bar (hint: "my left shoulder hurts on incline press") opens a chat sheet. Spotter asks where and when it hurts, offering Front · bottom / Top · overhead / Back · lowering. Each choice returns specific changes, drills, an "Apply today's changes" button and a disclaimer.
10. **Tab bar:** Today · Plan · **Start Upper A** (chalk pill) · Arena · You.

### Screen B: Live session (in-gym logger)

1. **Header:** "UPPER A · LIVE", a running session timer (from 34:12), live heart rate in bpm, an End button, and a progress strip with 6 lift segments plus a dashed segment for the cardio finisher.
2. **Current lift:** *Incline dumbbell press*, lift 3 of 6, set 3 of 3. Tags: chest · upper, front delt, triceps, 8–10 reps · 1–2 in reserve.
3. **Set rail:** done sets (32.5 × 9, 2 left; 32.5 × 8, 1 left), the current ghost set, and last week's numbers on each row.
4. **Input card:** large **32.5** kg/hand × **8** reps, the engine's target. Drag either number (or use −/+ or the arrow keys) to change it. **Load-weighted numerals:** the weight's font gets heavier and wider as it approaches your estimated max ("76% of est. max").
5. **Left in the tank:** 0 / 1 / 2 / 3+ (defaults to 1). **Flag pain** opens body-area chips. Flagging a shoulder or the chest drops the load by one step.
6. **Inline Spotter line:** *"Set 2: 8 reps with 1 left. Hold 32.5 and own all 8."*
7. **Log set** (one tap) starts the **rest timer**: a countdown ring with −15s / +30s / Skip. It shows the logged set, the estimated max and whether it's a new best, Spotter's verdict on the set, and what's next. The note says the timer also runs on the lock screen and Dynamic Island.
8. **This session · hard sets by muscle:** live bars for 8 muscles, done vs planned today.
9. **Up next:** cable lateral raise 3 × 12–15 @ 10 kg; overhead cable triceps extension 3 × 10–12 @ 25 kg; lat pulldown 3 × 10–12 @ 60 kg.
10. **Finisher · StairMaster 12 min · level 8** with three capture buttons:
    - **Pair machine:** finds a stepmill broadcasting FTMS data and streams level, step rate and floors.
    - **Snap console:** "12:04 · 71 floors · 1,136 steps · level 8 · 143 kcal", with each number editable.
    - **Steps from pocket:** phone pedometer for steps; floors come from the console, because a barometer can't see stairs that never climb.

The session logic runs the whole workout: 20 sets in total, auto-advancing through the lifts, then a "lifts done" card that leads into the finisher.

### Below the phones (the plan)

Market research (four camps and a capability matrix), six upgrades users can feel, the system diagram and trust contract, Spotter's triggers, tools and limits, engine details, onboarding steps and goal table, program-linter examples, the cardio capture ladder, a feasibility split, the Thermal design language (including a working load-weighted numeral slider), the 4-phase roadmap, open decisions and sources. All of it is mirrored in text in [`PLAN.md`](PLAN.md).

---

## 4. Design system snapshot

- **App ground:** carbon `#060709`, surfaces `#0E1013` / `#15181C` / `#1E2227`, ink `#F2F3F5`, secondary `#9BA2AC`.
- **Thermal scale (data only):** cold `#5468FF`, cool `#9B74FF`, ember/in range `#FF7A3D`, high `#FFB547`, hot `#FFEEC0`.
- **Action color:** chalk `#F1EFEA` on `#0A0B0D`.
- **Type:** Archivo (variable width and weight) for numerals and headlines, Geist for UI, Geist Mono for labels and math.
- **Wordmark:** "DELT ARENA" with each letter heavier and wider than the last, which is progressive overload applied to type.
- **Rules:** numbers ≥ 7:1 contrast, touch targets ≥ 48 px, primary action in the bottom 40% of the screen, one tap per on-target set, motion only when data changes.

---

## 5. Open decisions

1. Native iOS first (recommended) or cross-platform from the start?
2. Is nutrition in scope, or should the app read from an existing tracker?
3. Arena scoring: adherence (fair) or performance (exciting, needs verification)?
4. Name: "Delt Arena" as the product, or "Delt" with "Arena" as the social tab?
5. Business model: free logger plus a paid Spotter tier?

## 6. Next steps

- Founder reviews the two screens and confirms or redirects the direction.
- Then: onboarding flow, Plan tab, run tracking screen, and the program builder with the linter.
- Then: pick the platform and start Phase 1 (the core loop) in this repo.
