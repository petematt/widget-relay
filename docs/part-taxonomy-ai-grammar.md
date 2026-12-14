# Widget Relay — Part Taxonomy & AI Callout Grammar

> [!NOTE]
> Companion visual & linguistic specification to **Widget Relay GDD v1.2**. Defines the exact **100-part combinatorial matrix**, progressive part-pool unlock schedule, colorblind accessibility patterns, and the **4-Tier AI Callout Grammar** for Solo Mode.

---

## 1. The 100-Part Combinatorial Matrix

To sit squarely in the *Spaceteam* comedy sweet spot—where **1-word callouts collide**, forcing players into frantic 2–3 word improvisation without blaming messy artwork—every part is generated from three orthogonal visual axes:

$$\mathbf{5\text{ Silhouettes}} \times \mathbf{4\text{ Color-Pattern Pairs}} \times \mathbf{5\text{ Interior Motifs}} = \mathbf{100\text{ Unique Parts}}$$

### Axis A: 5 Distinct Outer Silhouettes
Chosen so every silhouette reads clearly at `48–64px` moving across a belt and behind a `From X` custody badge:

| ID | Canonical Name | Silhouette Shape | Visual Distinguisher |
| :--- | :--- | :--- | :--- |
| `spiky` | **Spiky** | 8-Point Sawtooth Burst | Sharp radial teeth around perimeter |
| `pod` | **Pod** | Rounded Pill / Bean | Smooth horizontal capsule with beveled shine |
| `hex` | **Hex** | Chunky Hex Nut | Crisp 6-sided industrial fastener outline |
| `fin` | **Fin** | Twin-Fin Rocket / Kite | Pointed nose + flared lower stabilizer fins |
| `ring` | **Ring** | Notched C-Clamp / Donut | Thick outer arc with an upper-right wrench notch |

### Axis B: 4 Colorblind-Safe Color + Texture Pairs
Per **GDD v1.2**, no two parts ever rely on hue alone. Every color carries a high-contrast surface pattern inside the body fill:

| ID | Hue & Hex | Redundant Surface Pattern | Accessibility Rationale |
| :--- | :--- | :--- | :--- |
| `vermilion` | **Red** (`#EF4444`) | **Diagonal Hazard Stripes** (`45°` bands) | Instantly distinct from green even under deuteranopia |
| `cobalt` | **Blue** (`#2563EB`) | **Polka Dots / Rivets** (staggered circles) | High-contrast cool tone + unmistakable dotted grain |
| `emerald` | **Green** (`#10B981`) | **Wavy Contour Lines** (organic ripples) | Distinct organic ripple vs. red diagonal slash |
| `amber` | **Yellow/Gold** (`#F59E0B`) | **Checker / Crosshatch Grid** (crisp squares) | Brightest luminance + orthogonal grid texture |

### Axis C: 5 Bold Interior Motifs
Centered inside a high-contrast dark/cream badge plate (`28–34px` core) so the interior icon stays razor-sharp against any surface pattern:

| ID | Canonical Name | Icon Description |
| :--- | :--- | :--- |
| `flame` | **Fireball** | Three-tongue flame silhouette |
| `eye` | **Cyclops Eye** | Wide almond outline + large iris & pupil |
| `bolt` | **Lightning Bolt** | Sharp jagged high-voltage zig-zag |
| `spiral` | **Hypno Swirl** | Thick concentric vortex coil |
| `fangs` | **Jagged Fangs** | Grinning chomper teeth / spiky jaw |

### Why Combinatorial Parts Drive Great Co-op Comedy
* Example part: `(spiky, emerald, flame)` → Players shout *"Need the pointy green one with the fireball!"*
* Because `(pod, emerald, flame)` and `(spiky, cobalt, flame)` also exist in the pool, yelling *"Pass the green one!"* or *"Pass the fireball!"* creates immediate hilarious collisions: *"NO, the **SPIKY** green fireball, not the bean!"*

---

## 2. Progressive Part-Pool Unlock Schedule (Hidden Onboarding)

Rather than exposing all 100 parts on Level 1, the Smart Director unlocks subsets silently across levels so communication complexity scales naturally without tutorial popups:

| Stage | Pool Size | Combinatorial Scope | Communication Behavior Taught |
| :--- | :--- | :--- | :--- |
| **First Shift (0–60s)** | **6 Curated Parts** | 4 zero-overlap core parts + 2 sequenced Beat-3 parts (never co-spawning same color/motif) | Pure touch confidence, safe junk trash, Ghost tether, and first AI callout |
| **Level 1** | **12 Curated Parts** | Selected across all 4 colors & 4 silhouettes (`>= 2` trait differences between most pairs) | 1–2 word callouts (`"Blue Bolt!"`, `"Green Spiky!"`) work fast and build momentum |
| **Levels 2–3** | **36 Parts** | `3 Silhouettes (spiky, pod, hex)` × `4 Colors` × `3 Motifs (flame, eye, bolt)` | **Deliberate single-trait collisions:** multiple green parts or multiple eyeballs appear on belt together, teaching 3-trait callouts naturally |
| **Levels 4+** | **All 100 Parts** | Full `5 × 4 × 5` matrix (adds `fin`, `ring`, `spiral`, `fangs`) | High-ambiguity chaos where teams & AI invent funny nicknames |

### Curated First Shift & Level 1 Subsets
* **First Shift 6-Part Set:**
  1. `(pod, cobalt, bolt)` — Beat 1 Blueprint #1
  2. `(hex, amber, eye)` — Beat 1 Blueprint #1
  3. `(spiky, emerald, flame)` — Beat 2 Junk / Beat 3 Subjective AI target (*"pointy GREEN guy"*)
  4. `(ring, vermilion, spiral)` — Beat 2 Ghost Clutch Save target
  5. `(fin, amber, flame)` — Beat 3 Unmistakable AI target (*"STAR/ROCKET"*) *(note: Beat 3 uses `(fin, cobalt, spiral)` or `(hex, amber, eye)` so Beat 3's two AI targets never collide!)*
  6. `(pod, vermilion, fangs)` — Safe Junk filler
* **Level 1 12-Part Set:** 3 parts per color family chosen so every part inside the same color has a unique silhouette **and** unique motif, guaranteeing zero tricky twin lookalikes until Level 2.

---

## 3. AI Callout Grammar (Solo Mode Assembly Assistant)

In Solo Mode, the AI's speech bubble competes with the conveyor belt for the player's eyes. Callouts therefore follow strict **scannability rules** (`<= 7` words, ALL-CAPS highlighted keywords) while escalating in personality and vagueness across levels.

### Trait Lexicon Across 4 Vagueness Tiers

| Axis | Trait ID | Tier 1: Explicit (First Shift / L1) | Tier 2: Colloquial (Level 2) | Tier 3: Subjective / Figurative (Level 3) | Tier 4: Frantic / Slang (Level 4+) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Shape** | `spiky` | `SPIKY` | `pointy` / `starburst` | `sawblade` / `urchin` | `ouch-wheel` / `puffer` |
| **Shape** | `pod` | `POD` / `PILL` | `bean` / `capsule` | `potato` / `tic-tac` | `sausage` / `jellybean` |
| **Shape** | `hex` | `HEX` / `HEXAGON` | `nut` / `6-sided` | `honeycomb` / `stop-sign` | `lugnut` / `beehive` |
| **Shape** | `fin` | `ROCKET` / `FIN` | `arrow` / `dart` | `spaceship` / `squid` | `zoomer` / `dart-fish` |
| **Shape** | `ring` | `RING` / `CLAMP` | `donut` / `C-shape` | `horseshoe` / `bagel` | `wrench-bite` / `toilet-seat` |
| **Color** | `vermilion` | `RED` (`striped`) | `crimson` / `striped red` | `cherry` / `hot sauce` | `danger-candy` / `lava` |
| **Color** | `cobalt` | `BLUE` (`dotted`) | `cobalt` / `polka blue` | `blueberry` / `ocean` | `bubble-blue` / `denim` |
| **Color** | `emerald` | `GREEN` (`wavy`) | `lime` / `wavy green` | `slime` / `pickle` | `radioactive` / `frog` |
| **Color** | `amber` | `YELLOW` (`checkered`) | `gold` / `checker yellow` | `mustard` / `taxi` | `cheese-grid` / `banana` |
| **Motif** | `flame` | `FIREBALL` | `flame` / `fire` | `campfire` / `spicy` | `arson` / `hot-head` |
| **Motif** | `eye` | `EYE` | `eyeball` / `peeper` | `cyclops` / `watch-me` | `creepy-stare` / `blink` |
| **Motif** | `bolt` | `LIGHTNING` / `BOLT` | `zap` / `spark` | `shocky` / `thunder` | `pikachu-juice` / `static` |
| **Motif** | `spiral` | `SWIRL` / `SPIRAL` | `vortex` / `hypno` | `cinnamon roll` / `snail` | `dizzy-brain` / `whirlpool` |
| **Motif** | `fangs` | `FANGS` / `TEETH` | `jaws` / `chomp` | `shark mouth` / `bitey` | `dentures` / `nom-nom` |

### Callout Composition Rules by Tier

1. **Tier 1 (Explicit — First Shift & Level 1):**
   * Always includes all 3 canonical traits (or 2 unambiguous ones in First Shift) with consistent order:
   * Template: `NEED: [SHAPE] [COLOR] + [MOTIF]!`
   * Example: `NEED: SPIKY GREEN + FIREBALL!`
2. **Tier 2 (Colloquial — Level 2):**
   * Mixes casual shape/motif synonyms while keeping color readable:
   * Template: `PASS: [t2_shape] [t2_color] w/ [t2_motif]!`
   * Example: `PASS: pointy GREEN w/ flame!`
3. **Tier 3 (Subjective / Figurative — Level 3):**
   * Substitutes playful metaphors across 2–3 traits:
   * Template: `TOSS THE [t3_color] [t3_shape] ([t3_motif])!`
   * Example: `TOSS THE SLIME SAWBLADE (campfire)!`
4. **Tier 4 (Frantic / Partial — Level 4+):**
   * Initial callout drops **one** of the 3 traits (2-clue burst) for speed and comedic panic:
   * Initial Template (`0–4s`): `GIMME [t4_color] [t4_motif]!!` (e.g., `GIMME SLIME ARSON!!`)
   * **Auto-Clarification Escalation (`>= 4s` or after wrong pass):** Automatically expands to add the omitted shape + clearer fallback anchor: `NO, THE SAWBLADE!! SPIKY GREEN FIRE!!`

---

## 4. Contrastive Comedic Reactions, Mood States & Fairness Guardrails

### Impatience Mood State Machine
Every active AI request tracks elapsed wait time (`t`) so players *feel* rising pressure via avatar faces and audio chirps without needing to read long sentences:

| Wait Time | AI Mood State | Avatar & Audio Cue | Text Behavior |
| :--- | :--- | :--- | :--- |
| **`0.0s – 4.0s`** | **Calm / Focused** | Neutral perked brow; clean chime | Displays tier-appropriate callout |
| **`4.0s – 8.0s`** | **Urgent** | Sweating brow; rising double chirp | Tier 4 requests auto-append missing trait (`"THE SAWBLADE ONE!"`) |
| **`> 8.0s`** | **Frantic** | Wide panicked eyes + jitter; rapid warning pulse | Bolds clearest keywords + flashes Pass-to-AI chute |

### Contrastive Rejection Templates (Never Unhelpful!)
When the player passes the wrong part to the AI, the AI bounces it back onto the belt tagged `"From AI"` and immediately gives a **contrastive clue** explaining *which* trait missed so the player never feels cheated:

* **Wrong Color, Right Shape/Motif:** `"That's BLUE! I need GREEN + SPIKY!"`
* **Right Color, Wrong Shape:** `"Close! Right color, wrong shape—need the HEX nut!"`
* **Right Color & Shape, Wrong Motif:** `"Almost! That's an EYE—I need FIREBALL!"`
* **Completely Off:** `"Uh, that's a BLUE potato! Need SPIKY GREEN FIRE!"`
* **Correct Delivery:** Snappy micro-celebrations (`"YES! Locked!"`, `"CLUTCH! Next up:"`, `"BOOM! Spot on!"`) before dealing the next request after a `0.8s` beat.

### Fairness Guardrails (Zero-Frustration Rules)
1. **Zero False Clues:** Every Tier 3/4 nickname must visually map to the actual trait (no arbitrary pop-culture trivia or opposite colors).
2. **Guaranteed Spawn Window:** The Smart Director checks every `3.5s` that the AI's currently requested part has either spawned recently on the player's belt or is queued to spawn within the next 2 belt slots—preventing unwinnable RNG droughts.
3. **Guaranteed Clarification Cap:** No request stays vague past `4.0s` or `1` wrong pass; the AI always clarifies down toward Tier 1/2 anchors when pressure spikes.
