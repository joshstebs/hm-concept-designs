# Bruno Simon — interactive teardown

**Reviewed:** 2026-09-27 · **Live:** https://bruno-simon.com/ ("Bruno's"; 2019 original archived at 2019.bruno-simon.com)
**Why it matters:** the famous driveable-WebGL portfolio, recommended via r/web_design's most-loved thread. Open source (github.com/brunosimon/folio-2025, MIT) — the interaction model below is verified against the actual code.

## The gimmick
The portfolio is a miniature **open-world video game** in the browser (Three.js with TSL shading, WebGPU auto-select, Rapier physics). You drive a small car around a low-poly island of ~13 themed areas; his work lives in the world as physical places. Welcome copy: *"Please drive around to learn more about me and discover the many secrets of this world. And don't break anything!"*

## Interaction model
- **Controls:** WASD/arrows drive & steer, Shift boost (speed-lines), Space jump (hydraulics!), 1–4 per-wheel hydraulics, Enter/E/F interact, H honk, R respawn, **M fast-travel map**, T post a "whisper," L mute. Full gamepad + full touch (nipple joystick, on-screen Interact/Unstuck). Left-drag detaches the camera to scout; any drive input re-engages tracking.
- **Camera:** third-person follow rig (25° FOV, spherical arm), auto-zooms with speed, banks into corners on a spring, scripted "cinematic" flights with depth-of-field shifts when opening content.
- **Portfolio pieces** are floating diamond markers — drive within range and they "reveal" with an elastic pop, paper-swish sound, and a hand-lettered label unfurling beside them. Drive away: concealed. Enter/click opens the piece.
- **You never have to drive:** the M-key map shows a stylized day/night map with 12 pinned locations; clicking a pin teleports you with a shader-wipe transition.
- **Easter eggs (all in code):** Konami code swaps your car for the 2019 model with confetti; 38 comedy achievements ("Honk me like one of your french driver") unlocking 6 car paints; working bowling alley; race circuit with daily leaderboard; 20 exploding crates; cookie stand with clicker progression; knockable latrine; topple-able statue; sacrificial altar; treasure-less waterfall ("Gamer instinct: what did you expect, a treasure?"); lightning that can strike YOU; tornado; day/night + seasons + rain/snow; time machine to the 2019 portfolio; ram-able TV; jukebox; **the browser tab title is a live emoji diorama** ("Bruno 🚗 🌳 🌳" — the car drives past trees as you move).
- **Sound (Howler.js):** composed original music + procedural vehicle audio (engine pitch follows throttle, tire loops, brake screech, suspension squeaks), paper swishes, achievement chimes. Mute via L key. Nothing meaningful plays before user interaction.

## Does the content survive the gimmick?
Yes, by design. The game never obscures the resume — it funnels you in: (a) map + menu give instant conventional access to everything with zero driving; (b) each project is a complete case-study stub (title, live URL, role, studio, collaborators, award badges, screenshots); (c) the Career area is his CV as a driveable timeline; (d) an achievement requires checking every project; (e) a "Behind the scene" panel documents the stack. Honest tradeoff: a hurried visitor could bounce, and the multiplayer bits show "Server currently offline" — the maintenance burden of the gimmick is real. **Verdict: the play is a layer on top, never a gate.**

## Performance / loading / mobile
Loading is diegetic: a 3D ring on the ground fills as the progress bar while the world streams in. Weight mitigations: GPU-compressed textures, compressed GLBs, WebGPU-with-fallback, pixel-ratio-aware rendering. Still brutal — it defeated a headless observation pipeline, which is itself a data point: this demands a real GPU. Mobile gets the **full game with reduced effects** (UA-detected quality + manual toggle) and touch controls — graceful degradation done right, though low-end devices struggle.

## Type, color
Amatic SC (hand-lettered condensed) for 3D labels/titles — the "hand-built diorama" feel; Nunito for UI body. UI chrome in dark plum (#251f2b → #1d1721); the world bright saturated low-poly.

## Steal-able ideas for trade businesses (NO WebGL required)
1. **Proximity-reveal project hotspots** — illustrated "shop yard / service map" hero (SVG); hotspots on completed-job locations; cursor within ~120px unfurls a hand-lettered label (Amatic SC via Google Fonts) with elastic ease + subtle paper-swish. Click opens the case study. (Absolutely positioned divs + mousemove distance check + GSAP.)
2. **Fast-travel map modal** — "Explore our work" button opens a stylized SVG service-area map with pins; clicking a pin flies to that case study with a fade-wipe. Kills the "gimmick wastes time" objection the way Bruno's map does. (Inline SVG + dialog + GSAP.)
3. **Achievement-style lead-gen loop** — "Tour all 6 services to unlock a free inspection" — localStorage progress, confetti toast per unlock (canvas-confetti CDN), reward = discount code. Turns browsing into a game with a conversion payoff.
4. **Cinematic section transitions** — GSAP ScrollTrigger dolly/scale between sections (slight scale-up + focus-blur pull, ~1.2s). Makes a services page feel directed rather than scrolled.
5. **Playful physics micro-details** — magnetic cursor on CTAs, elastic button overshoot, a chirp on "Get a quote" hover (with visible mute toggle), a tab title that reacts on blur ("🔧 Mike's Plumbing — come back, your pipes miss you"). Near-zero cost, high memorability.

**Bottom line:** steal the patterns (hotspots, fast-travel map, unlock loop, cinematic transitions, micro-details), not the engine. The game is the navigation, never the gate — every piece of content keeps a boring, reliable path.
