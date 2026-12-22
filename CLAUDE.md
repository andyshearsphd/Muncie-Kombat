# Muncie Kombat: notes for Claude

Andy Shears's Mortal Kombat homage set in Muncie, Indiana: a landscape phone game in plain JavaScript and canvas, served by GitHub Pages from `main` (https://andyshearsphd.github.io/Muncie-Kombat/). Andy designs, Claude codes. The work happens in the claude.ai project "Kombat", alongside POTUS Kombat and the shared engine.

## Working with Andy

- Wait for Andy's go before coding. Design first: pitch options (tap choices work well on his phone), agree, then build. A direct request to change or fix something counts as the go for that change.
- No em-dashes anywhere: code comments, commit messages, README, in-game text and replies.
- Never guess. If something can't be confirmed (a fact, how something sounds, how it plays on a real phone), say so.
- Commit and push straight to `main`; Pages deploys from it.
- Keep `README.md` up to date with every change that touches what's in the game.
- Finish with a short plain-language summary of what changed in play, what was tested and what wasn't.

## Layout

- `js/fighters.js` roster, `js/stages.js` arenas, `js/fatalities.js` fatalities and boss deaths, `js/config.js` settings, titles and victory poses.
- `engine/` is a pinned copy of Kombat Engine (version in `engine/VERSION`). Never edit it here. Change the engine in `andyshearsphd/kombat-engine`, then copy a release in with that repo's `tools/sync.sh <path to this repo>`, test, commit, and update the engine README's "Games on this engine" table.
- `voice/` holds the announcer clips (`manifest.json` plus one .mp3 per phrase slug). `tools/make_voice.py` needs espeak-ng and ffmpeg and rebuilds every clip, so after a name change rebuild in a scratch copy and bring over only the changed clips and manifest entries, leaving the rest byte for byte.

## Every change

- The `?v=` cache stamp in `index.html` is also the version number on the title screen: every push raises it (the release tool does it), so phones fetch the new files. Tell Andy the new one.
- Ship with `python3 ../kombat-engine/tools/release.py --game . "what changed" --footer "<attribution lines>"` (engine repo cloned next to this one). It raises the version number, runs the tests, commits and pushes. `python3 ../kombat-engine/tools/check_game.py .` lists anything broken or missing.

## Testing

- `?lab=1&p=<fighter id>` opens the Playtest Lab on a fighter: a button for every special, finisher and win pose. Give Andy these links when he needs to look at something.
- Serve the repo (`python3 -m http.server`) and use Playwright Chromium at 844x390 (phone landscape). Watch for page errors.
- `?auto&p=<index>&o=<opponent id>&s=<arena id>` jumps into a fight. `p` indexes `ROSTER.FIGHTERS`, which is sorted by name.
- Set before load: `window.MK_P1AI = 1` (computer plays you), `window.MK_NOAI = 1` (opponent stands still), `window.MK_SPEED = n` (fast forward).
- To watch a fatality: P1AI against a NOAI opponent; wrap `FATAL.start` after load to note when it begins and drop `MK_SPEED` to 1, then screenshot at script times. The computer sometimes skips its finisher, so retry.
- Real-phone play can't be checked from here; say so. Andy can open the game with a link ending in `?perf=1` for the engine's speed meter (frames per second, slowest frame, digitizer time, sound memory) and read the numbers off his phone; it shows only on that link, never on a normal visit.

## Standing design decisions

- One player against the computer (arcade ladder and single match). No two-player mode.
- Blood always on. The computer always performs a fatality when it wins.
- Difficulty, the 20-second demo, firm spacing, ladder keep, words over the fighter, full-health flawless and aimed strikes are standard in the engine since 1.26 (no settings). Engine options turned on in `js/config.js`: `projScale: 1.25`, `cloudScale: 1.5`. Others stay off unless Andy picks them.
- Fatality camera push-ins (slow, dramatic) on eight highlights through `pushIn()` at the top of `js/fatalities.js`. More only when Andy asks.
- Arenas are inspired by the matching Muncie Hippo Hole Patrol locations, redrawn in a dark MK style, not copied.
- Becky's name is BECKY HACK (the hacked BEC/KY HA/CK spelling was dropped Dec 14, 2026). She is based on Rebecca Hackley (Pimihsaahkwa), a Myaamia woman of the 1820s; keep her portrayal culturally accurate.
- The game is listed on the Purple Hippo Arcade (repo `andyshearsphd/Arcade`).
- Wally World Karen is an unplayable boss (Dec 2026), between the Fruit Jar Golem and Slum Lord, at South Wally World, finished with normal fatalities (`plainFinish`).
- Pizza Royal, the Deep Dish Duke, took her spot on the roster: an original design, not based on any restaurant chain's mascot or any film character. Since Dec 14 he's a short, skinny, wimpy Renaissance-faire king (Andy's ask: shaped and sized like Farquaad, but not looking like him): big cartoonish gold crown with jewels and an ermine band, purple doublet with puffy gold sleeves, tabard with a pizza-slice crest, white ruff, gold pumpkin pants, red cape, bald with a ginger fringe, waxed curly mustache, goatee. Hot Pie Toss, Crown Boomerang (the crown leaves his head while it flies), Tavern Cut (rectangle slices), eats a square slice to win.
- Coke Wolf's win pose howls like Dogman's in Legendary Kombat.
