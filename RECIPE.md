## Tools
Claude Code with Claude Opus 5.6 and Claude Fable 5.2. A three-agent team (dev, design, QA) ran as sub-agents under one orchestrating session: Fable 5.2 did the learning review and the design phase (rules, prototype simulation, art direction sheet, module contract), and Opus 5.6 built the game, ran QA and made the fixes. There was no Node on the machine, so the build is a small Python script, pure game logic ran in `jsc`, and browser tests ran in headless Chrome with a standard-library CDP driver for real mouse, touch and key input. The result is one HTML file using Canvas 2D and Web Audio, with no libraries, images, fonts or audio files. The only external tag is the Forkomos save script.

## Concept
TENFALL is a dark, heavy pixel-art side-view shooter set on a dying space station whose gravity flips every ten seconds. You are a rigger in a heavy suit with an industrial rivet gun. There is no walk or jump button: you aim, you fire, and the recoil throws you the other way, so attacking and dodging are the same action. The flip is both the threat and the weapon, because every enemy bullet in the air at that moment turns cyan and flies back at whoever fired it. The reason to play again is the score: collect danger for ten seconds, then pay it all back in one chain.

## Ideas
- One verb. Aim plus one button covers movement, attack and dodge. A ghost outline and a dotted path show where the recoil will push you, computed by the same functions the simulation runs, so what you see is what happens.
- A fixed ten-second clock. The flip never varies, is announced for three seconds, and lines up with the music: four bars at 96 BPM are exactly ten seconds.
- Payback. Enemies fire faster during the warning, which raises the danger and the reward together. Returned bullets home in on the shooter, kills chain within three seconds, and the chain multiplies score.
- Locks that payback cannot hit. Every room except the boss room has at least one seal device that must be shot by hand, so waiting, hiding or mashing cannot clear a room.
- Falling cargo crushes enemies and you alike, shows its landing zone in advance, and falls again on every flip. Coolant pools add a floor that is only safe for a moment and that snuffs out bullets.
- Colour roles in one line: cyan and white are yours, blue-free warm colours are hostile, amber is anything gravity is about to do. Bullets also differ by shape (solid blob, hollow diamond, short bar), so colour is never the only cue.
- Six zones with one new element each, twelve upgrades that mostly change how you play, and a restart in under a second.

## Game flow
Title → escape run or zone select → tutorial room (aim, get pushed, survive a flip, pay bullets back) → rooms with a limit on the number of flips → pick one of three upgrades after each room → next zone → boss in zone six → escape. The mission fails when the suit breaks or when the flips run out and the room seals. The best score is stored after every cleared room, and the leaderboard receives one score at the end of a run. Starting from a later zone grants catch-up upgrades but begins at zero points.

## Implementation tips
- Keep a pure, seeded, fixed-step simulation (60 ticks per second) with no DOM, clock or global random. Bots with reaction delay and aim error can then play hundreds of campaigns outside the browser. Compare clear rates on 160 seeds or more; with 40 seeds one bot measured 98 percent instead of 88.
- Test the core idea by switching it off. In the prototype, the average bot's clear rate fell from 92 to 42 percent without returned bullets, which showed that the flip carries the game.
- Test tutorials with a stubborn player who repeats one action forever, in 24 directions and with every input type. Model players and random mashers both missed a first step that could stall when the player only fired toward the middle of the room.
- Draw the arena on a 384x216 canvas and use only whole-pixel rectangles and baked sprites. Reserve space for banners, touch controls and messages outside the arena so that they can never cover a bullet.
- Write the module contract, stubs and a contract checker first. Art, font, effects and sound were then built at the same time as the game code and dropped in.
- Decorative effects need a review against the real game screen. The reaction-diffusion corrosion first looked like pink smudges, then like bushes, and only worked as thin rust running down from seams and rivets.
- Give gravity a consistent look: light always comes from the current "up", the camera never rotates, and the view outside the windows stays still. This keeps a flip every ten seconds readable instead of dizzying.
- Avoid starting a hit-stop just before the flip, because the next bar of music is already scheduled and the two drift apart.
- For Forkomos saving, load once behind a loading screen with input locked, fall back to localStorage only when the SDK is missing, settle each run through a single function, and test against a mock rather than the real server.
