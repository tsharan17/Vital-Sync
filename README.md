<div align="center">

<img src="docs/images/banner.svg" alt="Vital Sync" width="100%">

# Vital Sync

## ***"Catch it before it is urgent"***

**Health monitoring for astronauts who are too far from Earth to wait for an answer.**<br>
It helps a crew member with no medical training notice slow, silent changes and decide what to do.

[![Live](https://img.shields.io/badge/live-open%20the%20app-2ea44f?style=for-the-badge)](https://vitalsync-vsync.vercel.app)

[![license: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
![NASA Space Apps: 2026](https://img.shields.io/badge/NASA%20Space%20Apps-2026-0b3d91?logo=nasa&logoColor=white)
![JavaScript: Vite](https://img.shields.io/badge/JavaScript-Vite-646cff?logo=vite&logoColor=white)
![engine tests: 25 passing](https://img.shields.io/badge/engine%20tests-25%20passing-brightgreen)
![data: stays on the device](https://img.shields.io/badge/data-stays%20on%20the%20device-2ea44f)

**[Try it live](#try-it-live-in-two-minutes)** · **[How it works](#how-it-works)** · **[Run it yourself](#run-it-yourself)**

<table>
  <tr>
    <td align="center" width="25%"><h3>🩺 Check in</h3><sub>A guided daily check, with a timer for every measurement</sub></td>
    <td align="center" width="25%"><h3>🧍 Know your normal</h3><sub>Readings are judged against <b>your own</b> baseline</sub></td>
    <td align="center" width="25%"><h3>⏳ See it coming</h3><sub>Estimates the days left before a limit is crossed</sub></td>
    <td align="center" width="25%"><h3>🛰️ Beat the delay</h3><sub>Compares that with how long help from Earth takes</sub></td>
  </tr>
</table>

> **What is new:** the *lead-time margin*. Vital Sync does not only ask “is this reading bad?” It asks
> **“will this become a problem before Earth can help?”**

*NASA Space Apps Challenge 2026 · Team V-Sync*

</div>

---

## Contents

[Achievements](#achievements) · [The problem](#the-problem) · [See it](#see-it) · [Try it live in two minutes](#try-it-live-in-two-minutes) · [How it works](#how-it-works) · [Features](#features) · [Validation on simulated missions](#validation-on-simulated-missions) · [NASA and partner resources](#nasa-and-partner-resources) · [Run it yourself](#run-it-yourself) · [Repository map](#repository-map) · [What is and is not verified](#what-is-and-is-not-verified) · [Use of AI tools](#use-of-ai-tools) · [Team](#team) · [Tech stack](#tech-stack) · [Licence](#licence)

> [!CAUTION]
> Decision support in a prototype. **Not a medical device and not a diagnosis.**

## Achievements

🌍 Selected as a **Global Nominee**, NASA Space Apps Challenge 2026

## The problem

> [!IMPORTANT]
> The health risks of long missions, such as rising blood pressure, sleep debt, low mood or a brewing infection, build slowly and often without symptoms. On the space station, ground doctors watch the data and answer within minutes. From the surface of Mars a one-way signal takes up to 20 minutes, and three message exchanges with flight surgeons take about 38 hours. The crew has to notice and act on its own.

## See it

<table>
  <tr>
    <td colspan="2"><a href="docs/images/clearance.jpg"><img src="docs/images/clearance.jpg" alt="Day 90 clearance mission" width="100%"></a><br><sub><b>The daily clearance.</b> Readings that are drifting come first.</sub></td>
  </tr>
  <tr>
    <td width="50%"><a href="docs/images/body-scan.jpg"><img src="docs/images/body-scan.jpg" alt="Body scan with a 3D human and hotspots"></a><br><sub><b>Body scan.</b> Select a hotspot for readings and guidance.</sub></td>
    <td width="50%"><a href="docs/images/trends.jpg"><img src="docs/images/trends.jpg" alt="Trends and forecasts for each reading"></a><br><sub><b>Trends.</b> Where each reading is heading, and when.</sub></td>
  </tr>
</table>

<sub>Screenshots show the demo crew member, whose history is simulated.</sub>

## Try it live in two minutes

Open **[vitalsync-vsync.vercel.app](https://vitalsync-vsync.vercel.app)**. No account is needed.

1. Complete a step of the **Clearance**, or press *Guided session* to be talked through it.
2. Open **Today** for the readiness score and what to do next.
3. Turn the figure in **Body scan** and select a hotspot.
4. In **Trends**, find the reading that is drifting toward its limit.
5. Change the location from **Mars surface** to **Moon base** and see how the time for help changes.
6. Read the **Ground link** report written for flight surgeons.

## How it works

```mermaid
flowchart LR
    C([Daily check-in]) --> B[Compare with<br/>personal baseline]
    B --> T[Fit a trend]
    T --> D[Days until<br/>a limit]
    L([Location:<br/>signal delay]) --> E[Time for<br/>help to arrive]
    D --> M{Enough<br/>margin?}
    E --> M
    M --> A([Nominal · Watch ·<br/>Tell the medical officer ·<br/>Contact flight surgeons])
```

| Distance from your own normal | Meaning |
|---|---|
| Within 1.5 standard deviations | Nominal |
| Beyond 2.5 standard deviations | Caution |
| Past a textbook alert limit | Always flagged, whatever your baseline |

So 90/60 is normal for someone who always runs low, while a jump to 115/80 is flagged as drift.

**Status always uses shape and colour together:** ● nominal · ◆ watch · ▲ tell the crew medical officer · ■ contact flight surgeons.

## Features

<details open>
<summary><b>Everything it does</b></summary>

1. **Pre-flight health clearance (daily check-in).** Heart rate, blood pressure, blood oxygen (SpO2), breathing rate, temperature, blood sugar when due, sleep, fatigue (Samn-Perelli scale), a short wellbeing check (stress, isolation, confinement) and symptoms. Readings that are drifting come first. Every test has an animated timer with audio cues: a 5-minute seated rest before blood pressure, a 60-second pulse count with tap counting, 20 s for the oximeter, a 60-second breathing count, a 30-second thermometer dwell and a 15-second glucose strip.
2. **Guided technique.** Annotated clinical line diagrams (in `public/assets/guides/`, drawn by `scripts/make-guides.py`) with step-by-step instructions for the blood pressure cuff (posture, heart level, lower edge 2–3 cm above the elbow crease, artery marker over the brachial artery), radial pulse, pulse oximeter, forehead and ear thermometer, glucose lancet and breathing count. An optional voice coach reads the steps, and hands-free voice logging understands phrases like "one eighteen over seventy six" and asks for confirmation.
3. **Personal baselines.** A reading is judged against the astronaut's own normal, entered before flight or learned during the mission: within 1.5 standard deviations is nominal, beyond 2.5 is caution. So 90/60 is normal for someone who always runs low, while a jump to 115/80 is flagged as drift. Textbook alert limits always apply.
4. **Lead-time margin.** For each reading, Vital Sync fits a trend, estimates how many days remain before it crosses a limit, and compares that with how long help from Earth takes at the current location.
5. **Today and mission readiness.** A clearance stamp when you save ("Flight cleared for mission day X") with the readiness breakdown and XP earned; a 0–100% readiness gauge; daily and weekly quests; ranks from Flight Cadet to Mission Commander; and four badges (Immune Fortress, Neuro-Ace under 250 ms, Deep Space Veteran, Zero-G Adapted) shown on Today and Body scan.
6. **Audio everywhere.** Every check-in step has 🔊 Listen to guide and 🎙️ voice entry ("one eighteen over seventy six", "pulse sixty-two", "mood seven") with a confirmation tone. The clearance header has a guided session (four paced breaths, then each technique); Today reads a flight surgeon debrief with the action plan; Ground link reads the report aloud. One floating player handles all of it with play, pause, previous, next, repeat and stop, and shows captions. Volume, voice, speaking rate (0.75× to 1.25×), theme and a sound check live in Crew.
7. **Cognitive battery.** A psychomotor vigilance test (reaction time), a sequence memory test and a 15-second tracking test, combined into a 0–100 score.
8. **Camera input.** The hydration check and ultrasound task take a photo with the device camera or an attached image. For hydration, the app averages the colour at the centre of the photo, matches it to the urine colour chart and suggests a shade for the astronaut to confirm. Photos are shrunk to small JPEGs, kept on the device only (newest 8), and the log still saves without them if storage fills.
9. **Mission protocol.** Daily, weekly (cognitive battery, tumbling-E vision check, grip strength, single-leg balance) and periodic tasks (ECG, ultrasound notes, dosimeter, hydration colour chart), with due tasks highlighted.
10. **Body scan.** A 3D human with hotspots; selecting one zooms the camera in and opens a diagnostic card with readings, guidance and NASA risk links.
11. **Body systems and cabin.** Sleep debt, immune window, radiation passport, bone and muscle budget, plus cabin CO2, O2, radiation, temperature and humidity, with a CO2 alert above 5.0 mmHg.
12. **Ground link.** A report for flight surgeons that states the request first, now including symptoms and wellbeing.

</details>

<details>
<summary><b>Locations, game HUD and themes</b></summary>

**Five locations** change the timing: Earth-orbit station, Moon base, Mars transit spacecraft, Mars surface base, and a pressurized rover away from the Mars base (longer ground loop through the base relay, a smaller cabin with higher CO₂, thinner shielding, and evacuation by driving back to base).

The **left rail is a game HUD**: an avatar with an XP ring and rank level, a 7-item daily clearance quest ring (amber until complete, green when cleared), live status pips on every station (body region status, drifting trends, cognitive score, tasks due, cabin air and radiation) with hover flyouts, soft sound cues, and quick toggles for sound and theme. Check-in streaks earn awards at 3, 7, 14, 30, 60 and 100 days. A first-visit **mission briefing** (three steps) explains the clearance, the body hologram and the audio coach; reopen it from the speech-bubble button. The **theme** picker offers ☀️ Light (the NASA white and blue), 🛰️ Satellite dark, or Auto, which follows the device setting; the choice is saved on the device.

Status always uses shape and colour together: circle (nominal), diamond (watch), triangle (tell the crew medical officer), square (contact flight surgeons).

</details>

## Validation on simulated missions

`npm test` and the in-app **Demo and validation** page run the detection test. Results below are for the Mars surface setting over four random seeds, re-measured after the personal-baseline update. They come from simulated data: they show the method works as designed, not that it works for real crews.

| Scenario | Vital Sync first flag vs fixed threshold |
| --- | --- |
| Silent blood pressure climb (starts day 60) | 43 to 66 days earlier |
| Brewing infection (starts day 100) | Temperature 1 to 6 days earlier; heart-rate rise flagged, never crossed a fixed threshold |
| Sleep and mood slide (starts day 70) | Sleep from 3 days later to 11 days earlier; mood 5 to 34 days earlier |
| Healthy mission | 0.33% of reading-days falsely flagged |

## NASA and partner resources

| Resource | How Vital Sync uses it |
| --- | --- |
| [NASA: 5 Hazards of Human Spaceflight](https://www.nasa.gov/hrp/hazards/) | Hazard links on every reading; distance and gravity for each location |
| [NASA: Risks of Human Spaceflight](https://www.nasa.gov/hrp/risks/) | The NASA risk each reading informs, linked on every detail card |
| [NASA: Ongoing HRP Research](https://www.nasa.gov/hrp/ongoing-hrp-research/) | Daily standard-measures check-in, sleep debt, immune window, exercise log |
| [CSA: Monitoring Radiation for Astronaut Health](https://www.asc-csa.gc.ca/eng/news/articles/2026/2026-02-26-monitoring-radiation-astronaut-health.asp) | Radiation passport |
| [CSA: Why Do We Conduct Science Experiments in Space?](https://www.asc-csa.gc.ca/eng/iss/science/why-do-we-conduct-science-experiments-in-space.asp) | Communication delay reasoning and the benefit on Earth |

All research sources and reference ranges are listed on the app's **About** page.

## Run it yourself

Needs Node.js 18 or later.

```bash
npm install
npm run dev      # development server
npm test         # engine tests
npm run build    # production build in dist/
```

The app opens with a demo crew member whose history up to yesterday is simulated, so the first check-in is mission day 90. Add your own crew member from the crew selector.

<details>
<summary><b>Deploy to Vercel or Firebase</b></summary>

**Vercel:** import this repository at vercel.com/new. `vercel.json` sets the Vite build and the `dist` output; no other settings are needed.

**Firebase Hosting:**

```bash
npm install -g firebase-tools
firebase login
firebase use --add          # choose your Firebase project
npm run build
firebase deploy --only hosting
```

</details>

## Repository map

| Path | What is in it |
|---|---|
| `src/engine/` | Pure, tested functions: indicators, analysis, modules, cognitive scoring, gamification and simulator |
| `src/ui/` | App shell, charts, 3D body, timers, tutorials, sound and voice, with one file per screen in `views/` |
| `src/styles/main.css` | Styling |
| `src/store.js` | Crew profiles and logs in local storage |
| `tests/` | Engine tests (`node:test`) |
| `public/assets/guides/` | Technique diagrams, drawn by `scripts/make-guides.py` |

**Privacy:** all data stays in the browser's local storage on the device. Logs can be downloaded or copied from the *Demo and validation* page.

## What is and is not verified

| Piece | Status |
|---|---|
| Engine | 25 of 25 tests pass, and the production build succeeds (22 Dec 2026) |
| Detection | **Simulated data only.** Not tested with real crews |

- Reference ranges are draft values from general clinical sources for healthy adults on Earth and must be reviewed by a clinician.
- The response-loop review times and safety factors are our assumptions; the signal delays follow published figures.
- The bone and radiation modules are illustrative models, labelled as such in the app.
- Validation so far uses simulated data only.
- A reading that is outside the textbook caution range but normal for the person is shown as normal; personal-only flags go no higher than "tell the crew medical officer".
- Wellbeing uses two validated scales weekly: the Perceived Stress Scale 4-item (Cohen et al., 1983; asked about the last week instead of the last month) and the Three-Item Loneliness Scale (Hughes et al., 2004). The daily confinement item is ours and not validated. None of these is a diagnosis. The vision test is not a calibrated eye chart. The reaction-time test is shortened to 60 seconds (the NASA version runs 3 minutes).
- Cabin telemetry is simulated. Voice logging needs Chrome or Edge and a network connection.
- Breathing rate: a 32-second 4-in/4-out pacer settles breathing first, but the 60-second count itself is unpaced, because pacing during the count would set the result.
- The "Flight cleared for EVA" stamp appears only when every reading is nominal, and is a self-check, not a medical EVA clearance.

## Use of AI tools

The code in this repository was generated with Claude (Anthropic) under the direction of Team V-Sync and reviewed by the team. Research summaries were prepared with the same tool and checked against the linked sources. Sound effects are synthesised in the browser with the Web Audio API. No AI-generated images, audio or video are used, and no NASA logos or mission identifiers appear.

## Team

**Team V-Sync:** Sharan and Vedanti, for the challenge *Create Health Monitoring Software for Astronauts on Space Missions*.

## Tech stack

JavaScript · Vite · Three.js · Web Audio API · Web Speech API · Node test runner · Vercel

## Licence

[MIT](LICENSE).
