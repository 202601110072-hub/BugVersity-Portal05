# AOE International Airport: Student Portal (Parody Edition)

A cinematic, self-contained 3D **Ragebait UI** hackathon entry for **"[Ragebait UI] The Confusing Campus Portal & Navigation Maze."**

Styled as **Indrayani River Terminal** for a fictional parody of MIT Academy of Engineering, Pune (Alandi), this portal disguises the student experience as an airport terminal where your Hall Ticket is the boarding pass for **Flight EXAM-101**. Every annoyance is **100% deterministic and discoverable**—designed to test patience while guaranteeing completion through fair rules (and a built-in Pity Mode).

> **Disclaimer:** Unofficial hackathon parody. Not affiliated with MIT Academy of Engineering. All names, flights, circulars, and data (`Aarav Demo` · `AOE-DEMO-0000`) are entirely fictional.

---

## Highlights

- **Single self-contained `index.html`**: HTML, CSS, vanilla JS, procedural inline SVGs, and Three.js (`0.158.0` via CDN) with an automatic **2D Canvas runway/concourse/jet fallback** when offline or if WebGL is unavailable.
- **3D Airport Concourse & Takeoff**: Glass terminal arches, pulsing cyan/saffron runway lights, distant control tower, floating terminal signage, procedural PMREM studio reflections, mouse-parallax camera flights, software-WebGL guard, and a composite 3D jet that **takes off across the runway** when Flight EXAM-101 is cleared.
- **Captain Registrar (PA Announcer)**: Text-only ding-dong PA bar with **94 unique, non-repeating roast lines** across 14 trigger categories (`boot`, `decoy`, `wrongTab`, `backMisuse`, `mirroredArrow`, `dodged`, `failedGate`, `idle`, `repetition`, `rageTier`, `nearSuccess`, `reset`, `pity`, `success`). Zero profanity, zero audio.
- **Flight Status Rage Gauge**: Escalates **Calm (0–3) → Delayed (4–7) → Cancelled (8–13) → Legendary (14+)**, dynamically tinting the 3D scene from neon cyan to saffron to crimson.
- **Real File Download**: Clears via browser `Blob` download (`hall-ticket-sample.html` printable boarding pass, plus optional `hall-ticket-sample.txt`), 360° holographic pass spin, confetti burst, and screenshot-friendly summary card.
- **Accessible & Motion-Aware**: Keyboard navigable (`:focus-visible` outlines, `Escape` closes modals cleanly), ARIA labels, mobile-responsive touch targets (`>= 44px`), and full `prefers-reduced-motion` support.

---

## The 4 Views

| Portal View | Airport Zone | Key Mechanic |
| :--- | :--- | :--- |
| **Home** | Terminal Lobby | Concourse stats, glossy chrome decoy gems, and a progress bar that stalls at 99% and restarts. |
| **Timetable** | Departures Board | Mechanical **split-flap display** of fictional department airlines. Every **10 seconds away** from Timetable (or with the tab hidden) shifts all gates **+1** (`G01`–`G12`). |
| **Notices** | Baggage Claim Belt 4 | **8 circulars across 5 rotating laps** (1–2 items per lap). **Mirrored arrows**: `◀` advances to the next lap, `▶` rewinds. Lap 5 reveals the plain `Open Hall Ticket` link. |
| **Hall Ticket** | Gate B-404 | Holographic 3D boarding pass (cursor-tilt, shimmer strip, fake QR) guarded by 3 boss gates. |

---

## The Gauntlet Rules (Spoilers)

### Layer 1: Lying Directory Navigation
- Each top **Airport Directory** tab is labeled with the zone you are **leaving** and opens the **next** zone in the cycle:
  `Home → Timetable → Notices → Hall Ticket → Home`
- `← Back` moves **forward** in the cycle; `⌂ Home` always opens **Timetable** (both carry honest hover tooltips).
- The breadcrumb is decorative, and `Skip security` is a chrome decoy gem.

### Layer 2: Decoy Chaos
- Glossy chrome gem buttons (`★ CHECK-IN NOW`, `FAST TRACK`, `UPGRADE TO BUSINESS`, `VERIFIED ✔`, `Skip security`, `NEXT LAP →`) only trigger a roast, glitch flash, screen shake, and `+1` frustration.
- **Duty-Free popup**: shiny `Accept` is a decoy; plain underlined `Close` dismisses it.
- **Fake boarding countdown** (`Boarding in 00:30`): resets at zero; plain `Ignore this` dismisses it.
- **Help-Desk chatbot** (`Need help?`): gives useless bureaucratic replies for asks 1–4, then drops an **honest hint on ask #5**.
- At most **one** extra fake popup can appear on screen at a time, never blocking `Reset Portal` or real links.

### Layer 3: Baggage Claim Carousel
- 8 fictional campus circulars ride 5 laps (`[2, 2, 2, 1, 1]` items per lap) with a rule clue on every lap.
- Arrows are explicitly captioned **"Arrows are mirrored here."** (`◀` Next, `▶` Previous).

### Layer 4: Final Boss Gates (`Gate B-404`)
- **Gate A — Security Dodge**: The `Download Boarding Pass` button slides away in 3D from fast cursors. Move **slowly**, or **hold steady / long-press 1.5 s** until the SVG progress ring completes.
- **Gate B — Immigration (3 steps)**:
  1. Select the circular **not** on the carousel: **`Circular 99: Free Business Class & 100% Attendance Waiver`**
  2. Type the booking ref backwards: **`0000-OMED-EOA`**
  3. Drag the **passport-stamp slider slowly** to `100%` (rushing resets it to `0%`; keyboard arrows step cleanly).
- **Gate C — Final Boarding Call**: Buttons are swapped (**"Buttons are mirrored here too."**). Click **`Cancel`** to confirm and launch Flight EXAM-101; `Confirm` cancels with a roast. `Esc` and backdrop click close normally.

### Pity Mode & Reset
- **Pity Mode (14 frustration points)**: Triggers a glitch storm, Captain Registrar runs out of sarcasm, Gate A stops dodging, and Gate B shrinks to **Step 1 only**—guaranteeing every user can finish.
- **Reset Portal**: Plain, always-visible button in the directory bar that wipes all state, resets the jet, and replays the boot sequence (*"Welcome back to terminal. Again."*).

### 2-Click Cheat Route (`< 30 seconds`)
1. From **Home**, click the **`Notices`** tab (jumps straight to **Hall Ticket / Gate B-404**).
2. Clear **Gate A** (hold 1.5 s), **Gate B** (`Circular 99`, `0000-OMED-EOA`, slow slider), and **Gate C** (click **`Cancel`**).

*(All rules and the cheat route are also available inside the collapsed-by-default **Judge's Guide (spoiler)** accordion at the bottom of the app.)*

---

## 5-Line Demo Script for Judges

1. Watch the AOE airline crest boot sequence into the Indrayani Terminal concourse, then click `★ CHECK-IN NOW` and `← Back` (note its honest tooltip) to trigger Captain Registrar's PA caption, screen shake, glitch flash, and the flight-status Rage Gauge.
2. Open **Timetable** (click `⌂ Home` or `Home` tab) to show the mechanical **split-flap Departures Board**, then leave for 10 seconds and return to prove every gate shifts `+1` by rule.
3. Click the **`Timetable`** tab to visit **Baggage Claim (Notices)** and step through the 5-lap carousel using the mirrored `◀` arrow (`▶` rewinds), or dismiss the Duty-Free popup with its plain `Close` link and ask `Need help?` 5 times for the honest hint.
4. Enter **Hall Ticket** (directly via the **`Notices`** tab, or `Open Hall Ticket` on Lap 5) and clear **Gate A** (rush once to see the 3D dodge, then hold 1.5 s), **Gate B** (`Circular 99`, `0000-OMED-EOA`, slow stamp slider), and **Gate C** (click `Cancel`).
5. Celebrate the real `hall-ticket-sample.html` Blob download, 360° boarding pass spin, confetti burst, and **Flight EXAM-101 taking off across the 3D runway**—then click **Reset Portal** to replay the boot sequence cleanly.

---

## How to Run

### Option 1: Standalone (zero build step)
Open `index.html` directly in any modern browser. Everything works offline; if the Three.js CDN or WebGL is unavailable, the 2D Canvas airport corridor and jet takeoff fallback activates automatically.

### Option 2: With Vite Dev Server
```bash
npm install
npm run dev
```
Build for production:
```bash
npm run build
```

---

## Project Structure

```text
.
├── index.html       # Complete self-contained app (HTML + CSS + JS + Three.js + 2D fallback)
├── README.md        # Project overview, rules, cheat route, and judge demo script
├── metadata.json    # App name, description, and capability metadata
├── package.json     # Vite workspace scripts
└── vite.config.ts   # Vite build configuration
```

## Tech Stack

- **Core:** Vanilla HTML5, CSS3, ES2020 JavaScript (zero runtime framework required for `index.html`)
- **3D Engine:** Three.js `0.158.0` (CDN) with procedural `PMREMGenerator` environment lighting, software-WebGL guard, and HTML5 2D Canvas fallback
- **Typography:** `Sora`, `Inter`, and `JetBrains Mono` (Google Fonts with local system fallbacks)
