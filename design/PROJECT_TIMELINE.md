# Delt Arena: project timeline from the first idea to today

This file puts the whole project in one place, in date order: what you asked, what came back, and what was built each time. It ends with the full text of `design/CONCEPT.md`, which records the original idea and the first prototype.

Times are given in UTC, with Indian Standard Time (IST, UTC+5:30) beside them. Dates come from git commit timestamps and from the saved session transcripts on this computer.

## What is and is not recoverable

Three of the sessions behind this project ran in the cloud (the commits carry `claude.ai/code/session_...` links). Their transcripts are not on this computer, so I could not read the exact prompts you typed in them. For those entries the "your request" line is rebuilt from the commit messages and from `CONCEPT.md`, which summarises your original idea, and it is marked as rebuilt. For the sessions that did leave transcripts here (the Tether setup and the research gap-closing), your prompts are quoted word for word.

If you still have the original cloud sessions open in claude.ai, their prompt history will have the exact wording, and I can add it here.

## The short version

| Date (UTC) | What happened | Where it lives |
|---|---|---|
| 20 Nov 2026 22:00 | Empty repository created | commit `d8d1e2d` |
| 22 Nov 2026 14:19 | First design direction: market research, system plan and a two-screen interactive prototype (Spotter agent, Thermal look) | `design/PLAN.md`, `design/prototype.html`, commit `78219c9` |
| 25 Nov 2026 08:57 | Concept plan and first two screens, rebuilt as a single concept page | `concept/delt-arena.html`, commit `ea7a8c8` |
| 25 Nov 2026 09:13 | Round two: three interactive directions (Pit Wall, Thermal, Now Lifting) with a comparison | same file, commit `1ba80b8` |
| 25 Nov 2026 08:50 | You added the skill-zips folder (design and writing skills) | commit `c899153` |
| 25 Nov 2026 18:42 to 18:52 | Research notes (seven files) and the full plan: five loops, 21 screens, the Tolerance design language | `research_notes/`, `reports/`, five commits |
| 25 Nov 2026 21:08 to 21:13 | Two short sessions to install the Tether browser tool | local sessions |
| 25 Nov 2026 21:14 to 21:22 | Eight research agents close the gaps; the report is updated; pushed | commit `85dd062` |
| 28 Nov 2026 14:25 to 14:32 | You ask for a summary, then this single timeline file | this file |
| 28 Nov 2026 14:27 | `design/CONCEPT.md` committed (on the branch `claude/wizardly-wozniak-s0moy1`) | commit `a0b257c` |

## 20 Nov 2026

### 22:00 UTC (21 Nov 03:30 IST): repository created

An empty repository named DELT-ARENA, with a one-line README. Commit `d8d1e2d`, made by the setup bot.

## 22 Nov 2026

### 14:19 UTC (19:49 IST): first design direction and two-screen prototype

Your request (rebuilt from `CONCEPT.md`, section 1). You described a gym logging app for the newest way to track fitness goals, covering the gym and all cardio, somewhere between Strava, Hevy and Strong, with a futuristic design good enough for design awards. Strength logging by weight and reps, cardio machines such as the StairMaster by speed, time and steps, running with live location, swimming too, and tracking that starts with one tap. An AI agent works for the user, with chat as a secondary feature. It shows statistics, points out what is lacking, checks muscle balance (hamstrings under-worked, quads over-worked) and says how much weight or how many reps to add next time. It can answer questions such as a shoulder that hurts on a given exercise, with a safety disclaimer. Onboarding asks goal, weight, height and training days, builds a program, and warns when a custom program is far above normal ranges. You asked the designer to research competitors first, make a system and design plan, then show two screens so you could judge the direction.

What came back. A market scan in four camps (loggers, prescribers, endurance platforms, wearable coaches) with the gap that nobody combined a set-level log, all cardio, a transparent engine and an agent that edits the plan. Six upgrades and the system: capture, ledger, engine, an agent called Spotter, then the plan. The rule was that the engine computes, Spotter explains and proposes, and the user approves.

What was built. `design/prototype.html` with two working phone screens, and `design/PLAN.md` with the same plan in text (about 1,600 words). Details are in the full `CONCEPT.md` text at the end of this file. In short:

- Screen A, Today: a verdict line from Spotter, a Balance Ring of 12 muscle groups with antagonists mirrored (balance score 64 out of 100), a hamstring card with a proposed plan change that moves the score to 89 and can be undone, today's load targets, a left-shoulder pain check with drills and a safety note, a cardio card, and an Ask Spotter chat.
- Screen B, Live session: one-tap set logging with the engine's target prefilled, numerals that get heavier near your estimated max, a rest timer, live muscle bars, and a StairMaster finisher with Bluetooth pairing, console photo or phone steps.
- Look: called Thermal, dark carbon with a cold-to-white-hot heat scale and a chalk-white action button.

Commit `78219c9`. This work sits on the remote branch `claude/wizardly-wozniak-s0moy1`, not on `main`.

## 25 Nov 2026

### 08:50 UTC (14:20 IST): skill-zips folder

You committed 17 skill archives (design, animation, accessibility, writing and review skills) to the repository. Commit `c899153`, now on `main`.

### 08:57 UTC (14:27 IST): concept plan and first two screens

Your request (rebuilt from the commit message and the later comparison text). A fresh concept pass on Delt Arena, starting from a plan and two screens.

What came back and what was built. `concept/delt-arena.html`, an interactive page of 456 lines. Commit `ea7a8c8`.

### 09:13 UTC (14:43 IST): round two, three interactive directions

Your request (rebuilt). A second round. The page text says round one looked like every other fitness app and the "Hurts / Swap / Note" row showed it, so each new direction starts from something lifters already know.

What was built. The same file grew to about 900 lines with three directions, six working phone screens in total, and a comparison table. Commit `1ba80b8`.

| Direction | Idea | How a set is logged | Pain | Main risk |
|---|---|---|---|---|
| Pit Wall | The coach is a race engineer in your ear | Hold the button and say "eighty-two five for six, two left", or one tap | Say it in your own words | Talking out loud in a gym |
| Thermal | The body is shown as a thermal camera image | One tap, wheels pre-set | Press on the body where it hurts | Heat read as injury |
| Now Lifting | The live screen works like a music player | One swipe or one tap | Pain button, then body picker | Feels playful to serious lifters |

The recommendation in the file was Thermal as the spine of the app, with Now Lifting's swipe-to-log and plate covers used for the live set screen and Pit Wall's voice radio as an optional earbud mode. Three other ideas were tried and dropped: a pace clock (it turned into activity rings), a terrain map (too abstract for a bench press), and a competition-plate look (kept as the plate colours in Now Lifting).

### 18:42 to 18:52 UTC (00:12 to 00:22 IST on 26 Nov): research notes and the full plan

Your request (not recoverable word for word). Research what the app needs across its loops and screens, then write the plan. The commit messages call it the "app loops and screens plan".

What came back and what was built, in five commits:

- `6eed61f` (18:42): seven research notes in `research_notes/Delt Arena loops and screens/`: competitor UX, agentic coach UX, Android and Flutter platform, cardio machines, exercise media, stats and analytics, and training science. Most primary sites were blocked at the time, so every note ends with a list of gaps.
- `862a5b0`, `fda7780`, `85e7491` (18:47 to 18:49): drafts of the plan.
- `afd5c19` (18:52): the finished plan, `reports/Delt Arena loops and screens.md` (about 520 lines). It describes five loops (plan, lift, ride the machine, read, adjust), 21 screens, and a new visual language called Tolerance (light, ink-based, one action colour per screen). The live set screen defaults to a predictive tap mode, with an optional voice mode. The Coach screen is tap-only, a rule engine computes every number, and the language model only picks cards and writes the explanation.

### 21:08 to 21:10 UTC (02:38 to 02:40 IST on 26 Nov): Tether setup, first session

This session ("Tether extensions setup") has a transcript. Your prompts, word for word:

1. `setup tether extensions`
2. (interrupted)
3. `https://chromewebstore.google.com/detail/tether/bdkhlojbkkldeehiolelnmnpaanjdncc`
4. `it is my tool install it dont ask questions`

The session was interrupted at the tool step, and I do not know that anything was installed from it.

### 21:10 to 21:13 UTC (02:40 to 02:43 IST on 26 Nov): Tether setup, second session

Your prompts, word for word:

1. `https://chromewebstore.google.com/detail/tether/bdkhlojbkkldeehiolelnmnpaanjdncc setup and install fully trusted`
2. `i have installed, i want it connected to claude along with skill`
3. `https://tether.udaysinh.me/guide/`

Result: the Tether browser tool became available to Claude, which the next step used.

### 21:14 UTC (02:44 IST on 26 Nov): close the research gaps

Your prompt, word for word:

> Read reports/Delt Arena loops and screens.md and the notes in research_notes/Delt Arena loops and screens/. Each notes file has a Gaps section listing what was blocked. Use Tether with my browser tabs and launch Haiku subagents in parallel to close those gaps: Google Play reviews for Hevy, Strong, Fitbod, Alpha Progression, JEFIT and Gravl; Reddit threads (r/Hevy, r/strongapp, r/fitbod, r/weightroom); tap counts and screen flows from Mobbin; the Material 3 Expressive spec; Flutter docs; the FTMS and Concept2 PM5 specs; and the PubMed papers cited in training_science.md. Save the findings next to the existing notes, then update the plan report. Keep the one-hand predictive tap mode plus the optional voice mode on the live set screen. Write in plain human prose using the humanizer skill. Commit and push to this branch.

What came back (all eight agents finished between 21:18 and 21:21 UTC, within about seven minutes). Eight Haiku agents ran in parallel in your browser and each saved a file in `research_notes/Delt Arena loops and screens/`:

| File | What it holds | Main limit |
|---|---|---|
| `gap_play_reviews_a.md` | Hevy (4.9 stars, 295K reviews), Strong (4.3, 42.8K), Fitbod (4.5, 32.2K) | "Most relevant" sort only; about 20 reviews each |
| `gap_play_reviews_b.md` | Alpha Progression (4.8, 21.5K), JEFIT (4.4, 90.2K), Gravl (4.9, 18.3K) | Gravl sample small (80) |
| `gap_reddit_threads.md` | Nine threads read in r/Hevy, r/strongapp, r/fitbod | Login wall on old Reddit; r/weightroom had no app threads |
| `gap_mobbin_flows.md` | Rest-timer and menu paths from help pages | Mobbin was not signed in; no tap counts |
| `gap_m3_expressive.md` | Spring values, corner scale, type scale for Material 3 Expressive | Read through a summarising fetch; verify against raw files |
| `gap_flutter_docs.md` | Flutter facts checked against official docs | Several items not reached |
| `gap_ftms_pm5_specs.md` | FTMS characteristics and flag bits, machine-to-characteristic map | Official PDFs unreadable; Concept2 byte layouts missing |
| `gap_pubmed_verification.md` | 17 papers checked at abstract level, with a verdict per claim | Full texts not read |

The report gained a "Second research pass" section listing the corrections. Examples: Flutter's default long press is 500ms, not 400ms; a double-pulse haptic needs native code; the notes quoted the ACSM rest figures wrongly; the weekly-set band of 10 to 20 has no single source. A few overstated claims in the report were reworded. Nothing in the plan changed about the one-hand predictive tap mode and the optional voice mode. Neither had any competitor evidence for or against it.

Commit `85dd062` was pushed to `claude/eager-fermi-levwhu` at 21:22 UTC (02:52 IST on 26 Nov).

## 28 Nov 2026

### 14:25 UTC (19:55 IST): summary of everything so far

Your prompt, word for word:

> I want everything related to the death and gym log, whatever we have conversated in this project, from research and generation of two prototypes. I have remember put all of those in a specific folder so it can be tracked. So I will get uh, context what did I have done till now and just give me the summary of it in basic.

What came back. A plain summary of the concept page, the research and the plan. It treated "death" as a mistyped "Delt". It said the repository holds one concept file with three directions, not two prototypes, and asked whether you remembered something else.

### 14:27 UTC (19:57 IST): concept record committed

While that was going on, `design/CONCEPT.md` was committed on the branch `claude/wizardly-wozniak-s0moy1` (commit `a0b257c`). It records the original idea, how it was shaped, the two-screen prototype and the design system. Its full text is at the end of this file.

### 14:30 UTC (20:00 IST): a missing file

Your prompt, word for word:

> have you included this too - I've saved everything to design/CONCEPT.md. This time the push worked, so it's on GitHub along with the earlier commit.

What came back. The answer was no. `design/CONCEPT.md` was on a different remote branch and not on `main` or on the branch used for the research. The other branch also holds `design/PLAN.md` and `design/prototype.html`, which are the two screens you probably remember as the "two prototypes". The reply summarised them and noted the differences: the earlier work is dark and iOS-leaning with a Spotter chat agent, the later plan is light, Android and Flutter, with a tap-only Coach.

### 14:32 UTC (20:02 IST): this file

Your prompt, word for word:

> So gather everything and just create single one MD document file with the date of it and along with the work done on it. For example, along with the each and every prompt, the prompt I gave, the response it has, the prototype it built with along with the time in that same timeline till the end from starting one, the concept.md which I just mentioned. Give me one file correctly now.

What came back. This file.

## Where each thing lives now

| Item | File | Branch |
|---|---|---|
| Original idea, two-screen prototype record | `design/CONCEPT.md` (copied at the end of this file) | `claude/wizardly-wozniak-s0moy1` |
| First plan and two-screen prototype | `design/PLAN.md`, `design/prototype.html` | `claude/wizardly-wozniak-s0moy1` |
| Three-direction concept page | `concept/delt-arena.html` | `claude/eager-fermi-levwhu` (not on `main`) |
| Research notes, 15 files | `research_notes/Delt Arena loops and screens/` | `claude/eager-fermi-levwhu` |
| Full plan (21 screens, Tolerance) | `reports/Delt Arena loops and screens.md` | `claude/eager-fermi-levwhu` |
| This timeline | `design/PROJECT_TIMELINE.md` | `claude/eager-fermi-levwhu` |

## Still open

- Tap counts per app and Mobbin flows.
- Concept2 PM5 byte layouts and the FTMS status tables.
- Any evidence about one-handed use and voice logging in competitor apps.
- Full-text checks of the science papers.
- The exact wording of the prompts in the three cloud sessions.
- The founder decisions listed in `CONCEPT.md`: iOS first or cross-platform, nutrition in or out, Arena scoring, the name, and the business model. The later plan chose Android and Flutter, so the first of those needs a fresh decision.

---

# Appendix: full text of design/CONCEPT.md

The text below is copied unchanged from commit `a0b257c`.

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
