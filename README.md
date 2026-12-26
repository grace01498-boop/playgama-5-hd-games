# Playgama Upload Kit — All 5 HD Games

All 5 games have been rebuilt as clean, Playgama-compliant packages with:
- `index.html` at the ZIP root + `playgama-bridge-config.json` right beside it
- **Playgama Bridge SDK v2** (`https://bridge.playgama.com/v2/stable/playgama-bridge.js`) loaded first in `<head>`
- **Zero external CDNs** (Antigravity Tailwind CDN removed and replaced with self-contained inline CSS)
- Bridge Storage (`bridge.storage.get` / `set`), `game_ready`, `PAUSE_STATE_CHANGED`, `AUDIO_STATE_CHANGED`, `platform.language`, and `showInterstitial()` wired at natural pauses
- **100% PASS** on Playgama's official `precheck.mjs` (0 FAIL, 0 WARN on every build)

## 1. Ready-to-Upload ZIP Files (`v1.2.0` — English UI, `1080 × 1920` Portrait)

| Game | ZIP File | Exact `contentSize` | Suggested Category | Orientation | Language |
| :--- | :--- | ---: | :--- | :--- | :--- |
| **Surgical Theater HD** | `/home/antigravity/playgama-zips/surgical-theater-hd-1.2.0.zip` | `53264` bytes (53 KB) | Simulation | Vertical (`1080×1920`) | English (`en`) |
| **Star Vanguard HD** | `/home/antigravity/playgama-zips/star-vanguard-hd-1.2.0.zip` | `122701` bytes (120 KB) | Action / Shooter | Vertical (`1080×1920`) | English (`en`) |
| **Crystal Relic HD** | `/home/antigravity/playgama-zips/crystal-relic-hd-1.2.0.zip` | `45786` bytes (45 KB) | Puzzle / Match-3 | Vertical (`1080×1920`) | English (`en`) |
| **Royal Blackjack 21 HD** | `/home/antigravity/playgama-zips/royal-blackjack-hd-1.2.0.zip` | `82744` bytes (81 KB) | Card | Vertical (`1080×1920`) | English (`en`) |
| **Apex GP HD** | `/home/antigravity/playgama-zips/apex-gp-hd-1.2.0.zip` | `215620` bytes (211 KB) | Racing | Vertical (`1080×1920`) | English (`en`) |

> [!NOTE]
> - All 5 games now have **100% English UI (`lang="en"`, 0 Hindi characters left)** and a **9:16 (`1080 × 1920`) vertical portrait layout** (`data-platform="1080x1920" data-orientation="portrait"`), stacked cleanly with zero horizontal overflow.
> - Playgama also requires **3 cover images taken from real gameplay screenshots** before publishing for qualification:
>   - **Square:** `800 × 800` px (PNG or JPEG)
>   - **Portrait:** `1080 × 1920` px (PNG or JPEG)
>   - **Landscape:** `1920 × 1080` px (PNG or JPEG)
> - Mark **`en` (English)** in `supportedLanguages` and **Vertical / Portrait** as the orientation on the Playgama form.

---

## 2. Copy-Paste English Form Copy

### Game 1: Surgical Theater HD (`surgical-theater-hd-1.0.0.zip`)
- **Description:** Step into a realistic virtual operating theater and perform three precision trauma surgeries from start to finish. Monitor live ECG, SpO2, blood pressure, and blood loss as you disinfect the wound, make the incision, carefully extract foreign objects with stainless forceps, and close up with silk sutures. Toggle the 2× binocular surgical loupe and sterile gauze sponge whenever you need extra precision.
- **How to Play:** Complete all four steps in each case while keeping patient stability high. 1) Swipe the Betadine swab over green bacteria to sanitize the skin. 2) Trace the surgical scalpel along the dotted guideline to open the incision. 3) Pick up the forceps from the steel tray and guide the object out without nicking the pulsing tissue walls. 4) Tap the highlighted stitch nodes with the curved needle to close the wound. Controls: Mouse or touch drag on the table, `Z` for 2× loupe zoom, `G` for sterile gauze pad to absorb pooled blood.
- **Story:** I built this simulator to capture the calm focus of a multi-stage trauma room, pairing a live ICU vital monitor with a working 2× loupe magnifier and absorbable blood pools. Which of the three cases were you able to finish with an S+ rank?

### Game 2: Star Vanguard HD (`star-vanguard-hd-1.0.0.zip`)
- **Description:** Pilot a sleek sci-fi interceptor across a deep-space battlefield framed by a ringed gas giant and drifting nebulae. Choose between three distinct fighter hulls, shatter cratered asteroids into fragments, outmaneuver alien drones and cruisers, and face massive Dreadnought boss warships every third sector with sweeping telegraphed laser beams.
- **How to Play:** Destroy incoming enemies and dodge plasma fire to build up to an ×8 score combo and advance through sectors. Pick up glowing power-ups for weapon upgrades (plus wingman support drones), shield refills, magnet pickups, and hull repairs. Controls: Arrow keys or `WASD` to fly (or drag anywhere with mouse/touch), `Space` to fire (auto-fire enabled by default), `Shift` for invulnerable barrel-roll dash, `B` to trigger an EMP shockwave bomb, and `V` to toggle the holographic cockpit HUD.
- **Story:** I wanted a classic arcade space shooter that felt grounded in weight and lighting, with banking ship physics, dynamic explosion illumination, and a clean cockpit visor you can toggle anytime. Which fighter hull got you past Sector 3?

### Game 3: Crystal Relic HD (`crystal-relic-hd-1.0.0.zip`)
- **Description:** Match glowing multi-faceted gemstones inside an ancient obsidian-and-gold temple board lit by flickering corner torches. Create Line Blades, 3×3 Nova Bombs, and lightning-shooting Celestial Prisms to trigger explosive chain combos and shatter multi-layered frost blocks before you run out of moves.
- **How to Play:** Swap any two adjacent gems to align three or more of the same kind. Match 4 in a line to forge a Line Blade that blasts an entire row or column, match an L or T shape for a Nova Bomb, and match 5 in a straight line for a Celestial Prism that zaps every gem of the swapped color. Reach the target score and break every ice block before moves hit zero. Controls: Click/tap two adjacent gems or swipe directly with mouse or touch. Use the Hint and Shuffle buttons whenever needed.
- **Story:** I designed the temple lighting so the specular sheen inside every jewel shifts dynamically as you move across the board, paired with shattering frost shards and pentatonic glass-harp chimes. What is the highest combo chain you have triggered so far?

### Game 4: Royal Blackjack 21 HD (`royal-blackjack-hd-1.0.0.zip`)
- **Description:** Take a seat at a private Monte Carlo VIP blackjack table featuring a 3D perspective rail, three switchable wool felt themes, an ambient candlelight lighting toggle, and a 6-deck shoe. Play authentic casino rules including Split, Double Down, Insurance, and Surrender while tracking your bankroll trend on a live earnings sparkline graph.
- **How to Play:** Click the clay poker chips to place your bet and press Deal to receive two cards against the dealer. Aim to reach 21 or finish higher than the dealer without going over 21 (Blackjack pays 3:2, dealer stands on 17). Controls: Use Hit, Stand, Double (×2), Split (matching pair), Insurance (dealer Ace), Surrender (half bet back), and the Strategy Coach button for mathematically optimal move tips.
- **Story:** I focused on recreating the tactile rhythm of a real card table—from staggered dealing and subtle human card angles to live chandelier glare sweeping across the baize felt. Do you prefer playing strictly by the Strategy Coach or trusting your gut?

### Game 5: Apex GP HD (`apex-gp-hd-1.0.0.zip`)
- **Description:** Push a metallic GT3 supercar across three panoramic 2.5D Grand Prix highways: Coastal Sunset, Neon Tokyo Night, and Alpine Pass. Carve through rolling hills and sweeping curves, catch slipstream drafts behind exotic rivals, hit overhead checkpoints before time runs out, and toggle live rain weather with wet-asphalt taillight reflections.
- **How to Play:** Stay on the tarmac, weave past rival supercars, and pass under each green Checkpoint arch before the timer hits zero to earn bonus time and points. Draft closely behind rivals for a slipstream speed boost and collect gold coins and nitro canisters along the road. Controls: Arrow keys / `A-D` or touch/mouse drag to steer, `Space` / `W` / `↑` or the Nitro button for turbo boost, and `R` to toggle clear vs. rainy weather.
- **Story:** I built a custom curved-road and rolling-hill 2.5D engine complete with a working rear-view mirror, gearshift exhaust pops, and wet-road reflections so every overtake feels urgent. Which of the three tracks is your favorite in the rain?

---

## 3. Manual Upload Steps on `developer.playgama.com`
1. Sign in at [developer.playgama.com](https://developer.playgama.com) and click **New Game**.
2. Upload the matching `.zip` file from `/home/antigravity/playgama-zips/` and wait for automated archive verification (`DONE`) and check the **QA Tool**.
3. Upload your 3 gameplay screenshot covers (`800×800`, `1080×1920`, `1920×1080`).
4. Paste the English **Description**, **How to Play**, **Story**, **Category**, **Orientation**, and select **Languages (`hi`)**.
5. Click **Publish for Qualification** to get your live playable link!

---

## Direct ZIP Downloads (from GitHub)
- [surgical-theater-hd-1.2.0.zip](https://github.com/grace01498-boop/playgama-5-hd-games/raw/main/zips/surgical-theater-hd-1.2.0.zip)
- [star-vanguard-hd-1.2.0.zip](https://github.com/grace01498-boop/playgama-5-hd-games/raw/main/zips/star-vanguard-hd-1.2.0.zip)
- [crystal-relic-hd-1.2.0.zip](https://github.com/grace01498-boop/playgama-5-hd-games/raw/main/zips/crystal-relic-hd-1.2.0.zip)
- [royal-blackjack-hd-1.2.0.zip](https://github.com/grace01498-boop/playgama-5-hd-games/raw/main/zips/royal-blackjack-hd-1.2.0.zip)
- [apex-gp-hd-1.2.0.zip](https://github.com/grace01498-boop/playgama-5-hd-games/raw/main/zips/apex-gp-hd-1.2.0.zip)
