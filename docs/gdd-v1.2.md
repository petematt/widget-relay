# Widget Relay — Game Design Document (v1.2)

> [!NOTE]
> **Updated from v1.1** to lock in direct passing to any player (2–6 players), hybrid win/loss stakes (Quota Timer + Shared Factory Integrity), 60–90 second standalone discrete levels, any-order blueprint assembly, mobile touch ergonomics, and a zero-text onboarding blueprint.

**Status:** Design Locked for Prototyping  
**Primary Target:** Mobile / Touch Devices  
**Modes:** Local/Online Multiplayer (2–6 Players) & Solo Mode (AI Assembly Assistant)

---

## 1. Executive Summary
*Widget Relay* is a fast-paced, cooperative "frantic communication" game designed for group and solo mobile play. Players assemble complex widgets from abstract, unnamed parts moving along individual conveyor belts. Because parts you need frequently spawn on teammates' belts (or your AI partner's belt), players must shout improvised descriptions, clutch-hold parts using the **Ghost** mechanic, pass parts directly to the right teammate, and safely trash junk—all before the shift clock runs out or shared Factory Integrity collapses.

---

## 2. Core Gameplay Loop

```mermaid
flowchart LR
    A["1. Identify Part on Belt"] --> B{"Matches Any Open Slot?"}
    B -- "Yes" --> C["Socket Part (Any Order)"]
    B -- "No" --> D["Hold Ghost & Call Out"]
    D -- "Teammate / AI Needs It" --> E["Pass Directly to Player"]
    D -- "Nobody Needs It" --> F["Let Fall / Release to Trash"]
    C --> G["Complete Widget -> +Quota -> New Blueprint"]
```

1. **Identification:** Scan your moving conveyor belt against your active blueprint slots while listening to teammates (Multiplayer) or scanning AI callouts (Solo).
2. **Decision:**
   * **Socket** a matching part into **any** matching open blueprint slot (slots can always be filled in any order; dragging a wrong part over a slot triggers a gentle bounce-back + buzzer/haptic thud without destroying the part).
   * **Hold & Ask** (using the Ghost mechanic) if an unfamiliar part might belong to someone else.
   * **Pass Directly** to any specific player (or the AI partner) who claims it.
   * **Trash** unneeded junk by letting it fall into the bin (or releasing it over the bin).
3. **Communication:** *(Multiplayer)* Calling out improvised visual descriptors and player names (*"I'm Maya, need the spiky green fireball!"*). *(Solo)* Decoding the AI Partner's subjective text requests and audio mood cues.
4. **Assembly:** Filling all blueprint slots completes a widget, increments the shared **Level Quota**, triggers a tactile payoff, and immediately deals a fresh blueprint.

---

## 3. Level Structure, Win/Loss Stakes & Tuning

### Standalone Discrete Levels (60–90s Shifts)
Instead of continuous 5-minute levels—which cause vocal and cognitive burnout—the game is structured as **standalone, discrete 60–90 second levels** ("Shifts").
* Each level starts fresh with **100% Factory Integrity**, its own target **Widget Quota**, and curated difficulty parameters (belt speed, blueprint size, and active part pool).
* Clearing a level unlocks the next level and awards a quick performance summary (e.g., widgets built, Integrity remaining, clutch saves), giving groups a natural 5–10 second breather to laugh, swap seats, or jump straight into the next shift.
* Shift duration (60–90s) is a starting baseline that can be tuned during playtesting.

### Hybrid Win / Loss Stakes
Victory and failure combine **time pressure** with **shared team accountability**:

* **Win Condition — Meet the Level Quota:** Complete the target number of team widgets before the Shift Timer reaches `0:00`.
* **Loss Condition A — Missed Shipment (Timer):** The Shift Timer expires before the team hits the Widget Quota.
* **Loss Condition B — Factory Meltdown (Shared Integrity):** A shared **Factory Integrity** bar (`100% → 0%`) is visible to all players. If it hits `0%`, the level fails immediately.
  * **Needed Part Trashed (`-Integrity`):** Letting a part fall into the trash that currently matches *any* active blueprint slot (yours, a teammate's, or the AI's) damages Factory Integrity and triggers a shared alarm/flash.
  * **Pure Junk Trashed (`0 Damage`):** Trashing a part nobody currently needs is completely safe—encouraging active cleanup rather than panic-passing.
  * **Belt Jam / Spam-Pass Penalty (`-Integrity`):** Passed parts occupy belt slots on the recipient's belt. Repeatedly bouncing an unclaimed part ("Hot Potato") or overflowing a belt triggers a brief jam and damages Integrity.

### Progression & Tuning Table (Starting Baseline)

| Parameter | Level 1 Start Value | Scaling Logic |
| :--- | :--- | :--- |
| **Level Duration** | `60s` (Level 1) → `75s` (Levels 2–3) → `90s` (Levels 4+) | Tunable 60–90s standalone shifts. |
| **Level Quota** | `4` Widgets (L1) → `5` (L2–3) → `6` (L4) | Calibrated to readable non-overlapping belt cadence. |
| **Starting Integrity** | `100%` | Resets to `100%` at the start of every discrete level. |
| **Base Belt Speed** | `11.5s` (End-to-End) | `+5%` speed increase per level (`11.5s` → `10.5s` → `9.8s` → `9.0s`). |
| **Part Spawn Cadence** | `2.5s` (L1) → `1.85s` (L4) | Enforces pixel-safe non-overlapping spacing (`partWidth + 18px` min gap, max 4 on mobile). |
| **Intra-Level Accel** | `1.0x` steady → `1.2x` Final Crunch | Ramps linearly to `1.2x` during the final `20s` of each level. |
| **Player Input Queue** | `3 Slots` per player / AI | Passed parts enter a FIFO buffer before feeding onto the belt; full queues reject new passes. |
| **Blueprint Size** | `3 Slots` (Any-Order) | `+1 Slot` every 2 levels (L1–2: 3, L3–4: 4, L5+: 5). Always filled in any order. |
| **Smart Director Bias** | ~65% cross-spawn rate | High share of each player's needed parts spawn on *other* belts to guarantee communication. |
| **Part Pool Size** | ~12–15 high-contrast parts | Expands across levels toward full ~100-part pool (see Section 7). |

---

## 4. Multiplayer Interaction & Mobile Ergonomics (2–6 Players)

### Direct Passing & Player Input Queues
Players can pass any held part directly to **any** teammate (1 to 5 possible recipients in a 2–6 player match), paced by a shared **Input Queue** system:

* **Per-Player Input Queue (Capacity: 3):** Every player (and the Solo AI Partner) has a visible **3-slot FIFO Input Queue** for incoming parts passed from teammates.
  * **Zero Belt Overlap:** Passed parts enter the recipient's Input Queue first and feed cleanly onto their conveyor belt one-by-one as soon as pixel-safe spacing opens up—preventing parts from ever stacking on top of each other.
  * **Full-Queue Pass Lock (Natural Anti-Spam):** When a player's Input Queue reaches `3/3 FULL`, their Pass Dock target visibly locks (`FULL`) and **rejects incoming passes** until a queued part drains onto their belt. This naturally prevents spam-dumping junk onto teammates or the AI while creating urgent co-op callouts (*"Clear your queue, Sam—I have your green fireball!"*).
* **Adaptive Pass Dock (1–5 Teammates):** Display teammate drop zones along a dedicated top bar or shallow arc above the conveyor belt, ordered consistently with the lobby/seating arrangement.
  * Each target shows a **high-contrast color badge + short name/initials + live 3-pip Input Queue meter** (`••◦` / `FULL`) so players can spot open vs. clogged teammates peripherally.
  * For 5–6 player lobbies (4–5 targets), keep touch targets generously spaced and avoid nesting buttons near the edges of the screen.
* **Drag-and-Snap Targeting:** Picking up a part subtly enlarges available teammate drop zones (while keeping `FULL` targets locked). Dragging near an open player triggers a magnetic snap highlight and light haptic click.
* **Chain of Custody:** Every passed part carries a `"From [Player]"` (or `"From AI"`) tag on arrival so recipients immediately know who sent it—enabling quick verbal corrections (*"Sam, wrong green one!"*) or direct forwarding to the right teammate.

### The "Ghost" Mechanic & Touch Feel
* **Touch & Drag:** Lifting a part off the conveyor creates a transparent **Ghost** that continues riding the belt toward the trash chute.
* **Thumb Occlusion Offset:** When held, the part shifts slightly **above the fingertip** (and scales up modestly) so the player's thumb never hides the abstract design while they describe it out loud.
* **Trash Grace Period & Clutch Saves:** A held part is never trashed while held. Visually link the held part to its moving Ghost with a stretchy tether that pulses (with a light haptic tick) as the Ghost nears and crosses into the trash bin.
  * Dragging the part into a valid blueprint slot or an open teammate pass zone **saves it**, even after its Ghost entered the bin.
  * Releasing it over the bin, a locked `FULL` queue, or empty space after the Ghost hits the bin **trashes it** (triggering an Integrity hit if someone needed it).

---

## 5. Solo Mode: Assembly Assistant
Solo Mode preserves the frantic communication loop by pairing the player with an off-screen **AI Partner** sharing the same Level Quota and Factory Integrity bar.

### AI Partner Logic
* **Invisible Blueprint:** The AI's active blueprint is never displayed; the player relies entirely on the AI's callouts.
* **Color-Coded Scannable Requests:** Because reading chat bubbles and scanning the belt compete for the same visual attention, AI messages use short keyword bursts with **color-tinted keyword chips** matching the requested part's color family (`RED`, `BLUE`, `GREEN`, `YELLOW`) so players can parse the request peripherally in a fraction of a second. Descriptors still grow quirkier and more subjective in later levels.
* **AI Input Queue (Capacity: 3):** Just like human teammates, the AI's `PASS TO AI` dock displays a 3-pip Input Queue. Correct passes process quickly; wrong passes clog a queue slot longer before bouncing back into your own Input Queue—preventing players from blindly flinging every belt item to the AI.
* **Audio Mood Cues:** New requests, rising impatience, and correct/wrong deliveries trigger distinct audio chirps and avatar expressions so the player can *hear* status shifts without staring at the text box.
* **AI Hand-Me-Downs & Reactions:** The AI passes parts into the player's left-side Input Queue tagged `"From AI"`—a mix of parts the player needs and junk to trash. Passing the right part earns a snappy confirmation (*"YES! Locked it in!"*); passing the wrong part gets a comedic rejection (*"Uh, that's a blob—sending it back!"*).
* **Clog & Integrity Stakes:** Ignoring AI requests causes the AI to bounce unclaimed parts back, and trashing a part the AI actively needs hits shared Factory Integrity just like in multiplayer.

---

## 6. Visual Language & Abstract Part Pool
* **~100 Abstract Parts (No Formal Names):** Players never see official part names, forcing organic improvised nicknames.
* **Combinatorial Visual Grammar:** Build parts from intersecting visual traits—for example, **5 base silhouettes × 4 colors/patterns × 5 interior motifs**.
  * Guarantees that single-word callouts (*"Pass the green one!"*) collide once the pool opens up, naturally producing hilarious 2–3 word descriptors (*"No, the spiky green one with the eye!"*) while keeping art readable under speed.
  * **Colorblind Accessibility:** Never distinguish two parts by color alone; pair every color family with a distinct surface pattern or trim motif.

---

## 7. Onboarding Blueprint: Zero-Text Ramp

New players must absorb **three separate mental models** at once: **Touch Grammar** (drag, socket, pass, trash, Ghost), **Visual Grammar** (matching abstract icons + `"From X"` tags), and **Communication Grammar** (describing/decoding nameless parts and calling out player names). Onboarding layers them progressively without multi-page rule modals:

```mermaid
flowchart LR
    A["Phase A: First Shift (0-60s)"] --> B["Phase B: Multiplayer Ready-Up Lobby"]
    B --> C["Phase C: Progressive Part-Pool Ramp"]
```

### Phase A: Playable "First Shift" (~60 Seconds — Solo & First Launch)
1. **0–15s — Socket Only (No Partner, Slow Belt):**
   * 2-slot blueprint and 3 unmistakable parts on a slow belt.
   * No popup instructions—only a gentle animated hand hint if idle for 3 seconds.
   * First widget completion delivers a punchy audio/haptic *KA-CHUNK* payoff.
2. **15–30s — Safe Trash & Ghost Clutch Save:**
   * Spawn an obviously mismatched junk part and let it fall into the bin harmlessly (zero Integrity loss—teaches that trashing junk is good).
   * Spawn the final needed part close to the bin with a brief gentle slowdown so picking it up naturally reveals the **Ghost tether** and lets the player feel a clutch save.
3. **30–60s — First Relay & Integrity Feedback:**
   * AI Partner sends one unmistakable request (`NEED: the STAR!`) while only one star is on the belt, then one playfully subjective request (`NEED: the pointy GREEN guy!`) to spark the comedic "aha!" moment.

### Phase B: Multiplayer Onboarding ("The Lobby *Is* the Tutorial")
* **Interactive "Ready Up" Belt:** Once 2–6 players join a room, everyone receives a **1-slot "Ready" blueprint** with no timer, no Integrity damage, and a slow belt.
* **The Catch:** Every player's Ready part spawns on a *random teammate's* belt.
* **The Payoff:** To launch Level 1, players must shout both *what they need* and *who they are* (*"Send the blue swirl to Alex!"*) so teammates practice using the **direct player drop zones** and reading `"From X"` tags in ~20 seconds of zero-pressure laughter.

### Phase C: Progressive Part-Pool Ramp (Hidden Onboarding)
* **Level 1 (~12–15 parts):** High-contrast, completely unique color/shape combos so 1-word callouts work early and build confidence.
* **Levels 2–3 (~30–40 parts):** Introduce trait collisions (two green parts, two spiky parts), naturally teaching 2–3 word callouts without a single tooltip.
* **Levels 4+ (Full ~100-part pool):** Unlock asymmetric, ambiguous shapes where groups invent table-specific slang.

---

## 8. Suggested Next Design Artifacts

With core v1.2 rules locked, good next areas to flesh out before prototyping:
1. **Mobile UI & Touch Ergonomics Wireframe:** Exact portrait/landscape screen zones for the 2–6 player pass dock, conveyor belt, blueprint area, trash chute, Integrity bar, and Ghost tether.
2. **Part Taxonomy & AI Callout Grammar:** Concrete breakdown of the ~100 combinatorial parts and how AI descriptors scale from clear (Level 1) to frantic/subjective (Level 4+).
3. **Interactive Playable Prototype:** A lightweight HTML/touch prototype to test the Ghost drag feel, 5-target pass dock, and 60s Solo First Shift onboarding live.

---

## References
* [Designing Cooperative Gameplay Experiences](https://www.gamedeveloper.com/design/designing-cooperative-gameplay-experiences)
* [Spaceteam: A Chaotic & Cooperative Card Game](https://playspaceteam.com/)
