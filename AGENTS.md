# Working on this repository (for any AI coding assistant: Claude, Gemini, Codex …)

This file is the shared brief. `CLAUDE.md` and `GEMINI.md` only point here, so keep everything in this one file.

## The game: なんかちいさくてころがるやつ (ちいころ)
- The game is the single file `index.html` at the repo root (Three.js r128 from cdnjs, no build step).
- Live at https://chiikoro.github.io/rolly-orb/ (repo chiikoro/rolly-orb; `rolly-orb/index.html` only redirects old links there) (GitHub Pages deploys `master` automatically).
- **`master` is the public version friends play.** Do NOT push to `master` unless the owner explicitly asks to publish (「公開して」). Day-to-day work goes to the dev branch only; the owner tests it in the private Claude artifact (or any preview), then asks for it to go public.
- The owner plays on an iPhone, mostly in portrait, with tilt controls, and writes feedback in Japanese. Answer in Japanese.

## Map of index.html (search for these names)
- `STAGES=[` holds 12 stages: WORLD 1 = stages 1–6 (sky, dusk, night, lava), WORLD 2 = stages 7–12 (amusement park ×2, factory ×2, space ×2). The title screen has WORLD tabs (`setWorld`). WORLD 2 helpers: park — `addLoop` (loop-the-loop, entered fast from a dash panel), `addHammer` (pendulum squeaky hammer, knocks you without damage), `addSpinHammer`, `addTramp`, `addFence`, `addBell` (fly through it to catch its gem), `addSling` (Y-shaped slingshot: pull back to stretch, let go to fire, pulling sideways shoots the other way; its aim dots replay the real physics step by step, and letting go freezes power/aim so the shot matches the dots; a miss is a normal fall), `addBigTarget` (bullseye board of radius r; `mv` slides it, or moves it round on an arm when it returns [side, up]; hit = gem, middle = bonus gem, with hit-stop/shake/confetti via `wow`), `addBalloon` (pop it in flight for its gem), `addWindmill` (four blades turning across the line of fire), `addBullseye` (landing island; a direct hit in the middle catches its floating gem); factory — `addElecFloor`, `addZapGate`, `addTesla`, `addShuttle`, `addPiston`, `addGear`; space — `addWarp`, `addBlackHole`, `addBeam`, `addAsteroid`, stage `grav`. Desert helpers (`addQuicksand`, `addAntlion`, `addSandstorm`, `addCrumble`…) and the desert theme/song are kept but no stage uses them right now. Each stage has `route` (camera intro / minimap), `build()` and `tips` (lessons). Lessons are only shown in stage 1 (`checkTips` skips every other stage); no other pop-up messages in WORLD 2.
  - Lesson format: `[x, y, z, radius, tiltText, dragText|null, targets, condition?]`. A lesson freezes the game until the player taps.
    `targets` can be `'ball'`, `'gems'`, a CSS selector of a HUD part (`'#camBtns'`, `'#hp'`, `'#gemC'`), or a world point `[x,y,z]`.
- Course helpers: `road`, `path`, `arc`, `rail`, `belt`, `addSpring`, `addLift`, `addOrbit`, `addCross`, `spinBar`, `addSweeper`, `addDisc`, `addStomp`, `addBumper`, `gemsAt`, `addGoal`.
- Hazards: `addSpikeBlock`, `addPopSpikes`, `addSpikePillar`, `addPusher`, `addVent` (fire jet), `addPool` (magma), `addRaft` (rock raft bobbing on an `addRiver` magma river; after you land it glows, shakes and smokes for ~1.2s, then sinks slowly), `addBoulder` (magma boulder rolling down a slope), `addFlood` (trench that floods with magma in waves), `addFireball`, `meteorZone` (volcano 2: maze about every 1.75–2.5s; elsewhere one lands near the ball about every 6s), `skyMeteors` (scenery), `addBlink` (vanishing platform), `addVolcano` (volcano 2 finale: roll into the crater, it erupts and fires you into the far goal), `addDash` (dash panel; evening ends with dash → kicker ramp → jump the gap into the goal). Fire hazards set `v.fire`: the ball catches fire ("アチッ！"), stronger knockback. No recovery hearts (owner removed them). No floating rocks in the lava sky. Non-solid hazards register in `zones` (checked each frame) and animate via `ticks`. Vents are flat cracks in the floor (no mound without collision). Volcano 1 has few fire jets (2 in the corridor, 1 later) and focuses on magma. Owner rules: only ONE spinning spike bar in the whole game (evening stage), every stage should have at least one gimmick of its own, and HP should matter (hits cost a heart; knockback is softened with `knock`/`hurtK` so a hit does not always mean falling off).
- Character: the 3D body is built after `CHIIKORO`; its face texture is drawn in `drawFace(k)`. The HUD icon is drawn in `portrait(k,t)`. **When you change the character, change both** so the icon matches. There are 3 playable characters in `CHARS` (picked on the title, saved in localStorage): うさぎ (normal), チンチラ (fast and light, knocked back further), ハチワレ猫 (slow and heavy, barely knocked back). `acc`/`drag`/`kb` set the handling; ears and tail are built per character in `buildCharBits()`, the face per character in `drawFace`, the icon in `portrait`. Keep tails clearly tail-shaped (the owner disliked a long segmented chinchilla tail).
- Sound: every effect is synthesized with Web Audio inside `sfx(k)`. The owner prefers these over recorded samples (Kenney and 効果音ラボ were tried and rejected), so `SMP` is empty on purpose. No spoken announcer and no synthesized character voice (both removed at the owner's request, they sounded artificial): READY/GO/GOAL etc. are text only.

## Rules
- Make original content only (no copying other games' names, characters or art).
- Sound files: only use sources whose terms allow use inside a game, and keep their licence/credit notes next to the files. Never hotlink.
- Keep it working on iPhone Safari: mp3 audio (not ogg), touch + tilt controls, portrait and landscape layouts.

## How to check a change
There are no unit tests. Open the page in a headless browser (Playwright + Chromium), start a stage by clicking `.stg[data-i="N"]`, and look at a screenshot.
Check portrait (390×800) and landscape (844×390), and look for page errors in the console.

## How to share work between assistants
1. Before starting, pull the latest `master`.
2. Work on your own branch (e.g. `gemini/<topic>` or `claude/<topic>`). Keep commits small, with a clear message about what changed and why.
3. Merge to `master` only when the change works. `master` is what is live.
4. Write anything the next assistant needs to know in this file, not in chat.
