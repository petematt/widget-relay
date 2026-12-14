# Widget Relay — Mobile UI & Touch Layout Wireframe

> [!NOTE]
> Companion UI & ergonomics specification to **Widget Relay GDD v1.2**. Designed around a portrait-first handheld baseline (`375×812` / `390×844`) for single-handed or braced-thumb play in frantic 60–90s standalone shifts.

---

## 1. Portrait-First Phone Architecture (`375×812` / `390×844` Baseline)

The vertical screen budget separates **read-only awareness**, **social targeting**, **moving supply**, and **precision assembly** into non-overlapping horizontal bands so thumbs never fight UI chrome during high-speed sorting.

### Vertical Zone Allocation

| Zone | Screen Share (`~812px` ref) | Primary Function | Ergonomic Rationale |
| :--- | :--- | :--- | :--- |
| **Top HUD** | `~9%` (`~72px`) | Shift timer, Level & Quota counter, Factory Integrity bar | Eyes-only peripheral status; zero touch targets to mis-tap |
| **Upper Pass / Comms Zone** | `~18%` (`~146px`) | **MP:** 1–5 Teammate Pass Dock<br>**Solo:** AI Callout Bubble + Pass-to-AI Chute | Clear upward flick/drag vector away from blueprint bench |
| **Middle Conveyor Zone** | `~31%` (`~252px`) | Left-to-Right moving belt, Chain-of-Custody pills, Right Trash Chute | Sits right at natural thumb resting sweep for effortless pickup |
| **Lower Blueprint Bench** | `~42%` (`~342px`) | Active Widget Blueprint Card (3–5 any-order slots, `>=76×76px` each) | Prime lower thumb zone; largest targets for rapid clutch socketing |

---

### Screen Wireframes: Multiplayer (6P / 5-Target Dock) vs. Solo Mode

```text
  MULTIPLAYER (6 PLAYERS = 5 PASS TARGETS)          SOLO MODE (AI ASSEMBLY ASSISTANT)
 +---------------------------------------+         +---------------------------------------+
 | 00:54     LVL 2 • 3/6     [█████░ 84%]|  ~9%    | 00:54     LVL 2 • 3/6     [█████░ 84%]|
 +---------------------------------------+         +---------------------------------------+
 |   PASS TO TEAMMATE (LOBBY ARC ORDER)  |         |  AI PARTNER          |   PASS TO AI   |
 |  (ALX)  (MAY)   (SAM)   (JUL)  (KAI)  |  ~18%   |  [o_o] "NEED: spiky  |   +--------+   |
 |  [ A ]  [ M ]   [ S ]   [ J ]  [ K ]  |         |        GREEN + FIRE!"|   |  AI    |   |
 |   Red   Blue    Amber   Teal   Lime   |         |  Patience: [███░░]   |   |  DROP  |   |
 +---------------------------------------+         +----------------------+----------------+
 |  [From Sam]                           |         |  [From AI]                            |
 | ==|   (P1)      (P2)      (P3)  |/////|         | ==|   (P1)      (P2)      (P3)  |/////|
 | ->|===[====]====[====]====[====]|TRASH|  ~31%   | ->|===[====]====[====]====[====]|TRASH|
 | ==|           ~~Ghost~~>        |/////|         | ==|           ~~Ghost~~>        |/////|
 +---------------------------------------+         +---------------------------------------+
 |         ACTIVE WIDGET BLUEPRINT       |         |         ACTIVE WIDGET BLUEPRINT       |
 |       (Any Order • Tap/Drop Here)     |         |       (Any Order • Tap/Drop Here)     |
 |     +---------+ +---------+ +---------+  ~42%   |     +---------+ +---------+ +---------+
 |     | [Slot1] | | [Slot2] | | [Slot3] |         |     | [Slot1] | | [Slot2] | | [Slot3] |
 |     | 76x76px | | 76x76px | | 76x76px |         |     | 76x76px | | 76x76px | | 76x76px |
 |     +---------+ +---------+ +---------+         |     +---------+ +---------+ +---------+
 +---------------------------------------+         +---------------------------------------+
```

### Zone-by-Zone Geometry & Behavior

1. **Top HUD (`~9%` height):**
   * **Left — Shift Timer:** Monospace tabular countdown (`01:15` → `00:00`). Shifts to amber during the **Final 20s Crunch** (`1.2x` linear belt ramp) and pulses red under `00:10`.
   * **Center — Quota & Level Badge:** Compact `LVL X • built/target` readout (e.g., `LVL 2 • 3/6`) with subtle tick animation on widget completion.
   * **Right — Shared Factory Integrity Bar:** `100% → 0%` segmented health meter synced across all players/AI. Flashes crimson on needed-part trashes or belt jams.

2. **Upper Pass / Comms Zone (`~18%` height):**
   * **Multiplayer Adaptive Pass Dock (2–6 Players = 1–5 Teammates):**
     * Arranged along a shallow ergonomic top arc mirroring seating/lobby order so physical circle orientation matches screen layout.
     * Each target displays a **high-contrast color badge + short name/initials** (`ALX`, `MAY`, `SAM`, `JUL`, `KAI`) and an optional `"HOT!"` indicator if a teammate is requesting urgently.
     * **5-Target Sizing Math (`375px` baseline):** With `8px` outer margins (`16px`) and `6px` gaps (`4 × 6px = 24px`), `335px / 5 = 67px` wide × `64px` tall per lane—comfortably above the `48dp` minimum touch target.
     * **Magnetic Hover & Narrow-Screen Fallback:** Picking up a belt part scales pass lanes up subtly (`1.06x` idle, `1.12x` magnetic snap on hover). Below `350px` viewport width, the 5-target dock automatically switches to a staggered **3-top + 2-bottom** brick formation to preserve `>=64px` lane width.
   * **Solo Mode AI Comms Bar:**
     * **Left `~70%`:** Expressive AI avatar (Calm → Urgent → Frantic face states), scannable highlighted keyword burst (`NEED: spiky GREEN + FIRE!`), and compact impatience bar.
     * **Right `~30%`:** Dedicated **Pass-to-AI** magnetic drop chute styled identically to a multiplayer pass target so Solo Mode teaches the exact same upward-pass muscle memory.

3. **Middle Conveyor Zone (`~31%` height):**
   * **Feed Shutter (Left Edge):** Parts emerge from an armored left shutter; passed items display a pinned **Chain-of-Custody pill** (`From Sam`, `From AI`) floating cleanly above the part icon for easy reading.
   * **Conveyor Track:** Smooth left-to-right animated rollers/chevrons giving continuous speed perception (especially during the final 20s `1.2x` ramp).
   * **Hazard-Striped Trash Chute (Right `~16%`):** Diagonal yellow/black hazard border with a reactive lid flap that opens wider as parts approach or when a held part hovers over it.

4. **Lower Blueprint Bench (`~42%` height — Prime Thumb Zone):**
   * Displays the active widget card with **any-order** socket slots sized `>= 76×76px` across all blueprint sizes:
     * **3 Slots (Levels 1–2):** `1 × 3` centered row.
     * **4 Slots (Levels 3–4):** `2 × 2` grid (or wide `1 × 4` on tablets).
     * **5 Slots (Levels 5+):** `3 + 2` staggered honeycomb row so slots never shrink below comfortable thumb targets.

### The Orthogonal Drag Vector Principle

Every primary decision maps to a **distinct compass direction** from the middle conveyor belt, eliminating cross-action misfires even when players move blindly at high speed:

* **Drag UP (`↑`)** → **Pass** to a teammate or the AI partner.
* **Drag DOWN (`↓`)** → **Socket** into any matching blueprint slot.
* **Let Ride / Drop RIGHT (`→`)** → **Trash** into the right-edge bin.

---

## 2. Ghost Mechanic & Touch Micro-Interaction State Machine

```mermaid
stateDiagram-v2
    [*] --> RidingBelt : "Part enters from feed or pass"
    RidingBelt --> HeldWithGhost : "pointerdown (spawn Ghost, lift +48px, 1.15x scale)"
    RidingBelt --> Trashed : "Part crosses into Trash Chute untouched"

    HeldWithGhost --> HeldWithGhost : "pointermove (update tether color: cyan -> amber)"
    HeldWithGhost --> GracePeriod : "Belt Ghost crosses Trash Chute (>95% progress)"
    HeldWithGhost --> SocketLocked : "pointerup over matching empty slot"
    HeldWithGhost --> BounceToGhost : "pointerup over wrong slot or empty air"
    HeldWithGhost --> PassedOut : "pointerup over teammate or AI dock"
    HeldWithGhost --> Trashed : "pointerup explicitly inside Trash Chute"

    GracePeriod --> ClutchSaved : "pointerup over matching slot or pass dock"
    GracePeriod --> Trashed : "pointerup over wrong slot, bin, or empty air"

    BounceToGhost --> RidingBelt : "Part snaps back onto moving Ghost"
    SocketLocked --> [*] : "Increment progress / Complete widget"
    ClutchSaved --> [*] : "Bonus CLUTCH SAVE burst + socket/pass"
    PassedOut --> [*] : "Tag From Player; check jam if bounces >= 4"
    Trashed --> [*] : "0% damage if junk / -Integrity if needed"
```

### Interaction Details & Edge-Case Rules

1. **Pickup (`pointerdown`) & Thumb Occlusion Offset:**
   * Touching a moving part immediately spawns a translucent dashed **Ghost** that continues riding the conveyor belt at full belt velocity.
   * The physical dragged part offsets **`44–52px` above the fingertip** (configurable toggle for desktop mouse testing) and scales to **`1.15x`** so the player's thumb never blocks the abstract shape while shouting descriptors.
   * **No Auto-Hint Spoiling:** Picking up a part illuminates *all* empty blueprint slots with a neutral dashed outline—**never** highlighting which specific slot matches—so visual pattern recognition stays challenging. Teammate/AI pass targets expand gently (`1.06x`) to invite upward drags.

2. **Stretchy Ghost Tether (Peripheral Urgency):**
   * A live curved tether links the held part back to its moving belt Ghost, shifting state continuously by Ghost belt progress:
     * **`0%–70%` Belt Progress:** Cool cyan tether (safe hold & describe window).
     * **`70%–95%` Belt Progress:** Pulsing amber tether + subtle warning haptic tick.
     * **`>95%` / Entered Trash Chute (Trash Grace Period):** Pulsing crimson tether + urgent heartbeat haptic tick; Trash Chute flashes `"GRACE HOLD"`.

3. **Trash Grace Period & Mis-Socket Edge Cases:**
   * Per **GDD v1.2**, a held part is **never trashed while held** (`pointerup` decides its fate).
   * **Clutch Save:** Releasing a Grace-Period part onto a valid matching blueprint slot or a teammate/AI pass zone triggers a `"CLUTCH SAVE!"` gold burst and awards a Clutch Save stat.
   * **Wrong Blueprint Slot:** Dropping onto a mismatched blueprint slot plays a red shake + buzzer thud:
     * If the Ghost is **still on the belt**, the part springs cleanly back onto its Ghost (keeping the part alive).
     * If the Ghost is **already in the Trash Grace Period**, releasing onto a wrong slot drops it into the trash—preventing players from infinitely bouncing a bad guess on a dead part to stall forever.
   * **Optional Playtest Tuning Knob:** If playtests reveal players holding 1–2 parts indefinitely with multi-touch to stall the belt, introduce a generous `4.5s` Grace Fuse (burn-down ring around the held part once the Ghost hits the bin) without hurting normal 1–2s shout-and-save clutches.

4. **Spam-Pass / Hot Potato Visuals:**
   * Every pass increments the part's hidden `passCount`.
   * At **`passCount >= 3`**, the part gains a glowing amber/red **`"HOT!"`** warning pill and rising sizzle particles.
   * On the **4th unproductive bounce** (or when a belt exceeds max slot capacity), the receiving belt suffers a **Belt Jam** (`-10%` Factory Integrity + 1.5s stutter warning) so teams cannot treat passing as a free infinite trash bypass.

---

## 3. Haptics & Audio Feedback Table

| Game Event | Visual Cue | Audio Cue | Haptic Pattern (Mobile) |
| :--- | :--- | :--- | :--- |
| **Part Pickup** | Ghost spawns on belt; part pops `+48px` at `1.15x`; neutral slot outlines | Crisp mechanical *pop / suction click* | Light single tap (`10ms`) |
| **Ghost Nears Trash (`70%+`)** | Tether turns pulsing amber → crimson; chute lid jitters | Rising ticking pulse (`tick-tick`) | Double warning pulse (`12ms - 40ms - 12ms`) |
| **Magnetic Pass Hover** | Target lane scales `1.12x` with bright border glow | Soft pneumatic *whoosh-lock* blip | Micro detent tick (`8ms`) |
| **Valid Pass Released** | Card zips into target badge; recipient belt queued | Pneumatic *thwump* + AI/teammate chirp | Crisp medium pulse (`18ms`) |
| **Socket Lock** | Part snaps flush into slot; bolt flare + checkmark | Heavy satisfying *KA-CHUNK* | Firm lock thud (`25ms`) |
| **Clutch Save!** | Gold starburst `"CLUTCH SAVE!"` over slot or pass dock | Ascending bright chime + *KA-CHUNK* | Double celebration snap (`15ms - 30ms - 30ms`) |
| **Wrong Blueprint Slot** | Slot shakes red; part springs back to Ghost (or bin) | Low muted buzzer (`bonk`) | Sharp short buzz (`45ms`) |
| **Widget Completed** | Blueprint card slams shut, Quota counter increments, fresh card deals | Triumphant 3-note chord + stamp slam | Heavy ratchet burst (`30ms - 40ms - 50ms`) |
| **Safe Junk Trashed** | Muted gray puff `"SAFE JUNK • 0 DMG"` | Soft metallic *clink* | None (non-intrusive) |
| **Needed Part Trashed** | Screen border crimson flash; Integrity bar drops; `"-15%"` popup | Industrial klaxon blare | Heavy error rumble (`80ms - 40ms - 80ms`) |
| **Hot Potato / Belt Jam** | `"HOT!"` badge → `"BELT JAM! -10%"` sparks on conveyor | Grinding gear screech + klaxon | Triple stutter buzz (`40ms × 3`) |
