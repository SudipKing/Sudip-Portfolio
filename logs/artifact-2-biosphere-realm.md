# Artifact 2 Log: The Biosphere Realm

The Biosphere Realm is a WorldBox-style god simulation that runs entirely in the browser. You shape land, drop in peoples and animals, and watch kingdoms grow, pray, make art, sail, fight and fall on their own, while each people develops its own faith, culture, language and history. It is plain HTML, CSS and JavaScript with no dependencies, and all the art, music and sound is generated in code. The repo is [SudipKing/The-Biosphere-Realm](https://github.com/SudipKing/The-Biosphere-Realm) and it is live at <https://sudipking.github.io/The-Biosphere-Realm/>. It is Artifact 2 for TCSS 490 (Generative AI & Software Development), the card titled "The Biosphere Realm" on my portfolio's Artifacts page.

**Sources.** I rebuilt this log from:

- the git history of `main` (67 commits, 53 of them non-merge, Oct 12 to Nov 4), plus the side branches `realm-overhaul`, `ai-chronicler`, `units-draw-speed`, `seasons-in-year`, `claude/boat-sprites-831ed0`, `claude/kingdom-borders-e4af82` and ten `worktree-agent-*` branches (all of them are merged into `main`);
- my own prompts in 16 Claude Code session transcripts for this repo (Oct 12 to Nov 4), plus the two sidebar sessions that ran in the `boat-sprites` and `kingdom-borders` worktrees on Oct 16;
- the Nov 1 session (started from a scratch folder) where I had agents write a log for every artifact;
- the repo's own docs: `BIOSPHERE_LOG.md` (my first log for this project, committed Oct 31), `CLAUDE.md`, `README.md` and `tools/chronicler/LOG.md`;
- [PR #1](https://github.com/SudipKing/The-Biosphere-Realm/pull/1), the only pull request. There are no GitHub issues.

**Gaps.** The first version of the game was brainstormed and built in an earlier Claude chat outside Claude Code. I don't have those prompts, so section 1 and Phase 0 describe that version from the code and docs it handed over. Some of my prompts were long and I quote only parts of them. Times are Pacific, matching the commit dates.

**Last updated:** 2026-12-12 (through `c50ec47` on `main`)

---

## 1. Origin: what started it and why

I wanted a god simulation like WorldBox that runs in a browser tab: a living world I could shape and poke at while peoples, animals and kingdoms grow on their own. I also wanted it to be more than a sandbox. Each people should have its own gods, faith, culture, language and history, so the world tells stories.

The first version came out of an earlier Claude conversation, not Claude Code. That chat produced a git bundle (`the-biosphere-realm.bundle`) of 16 commits, authored as "Claude" and all stamped Oct 12, 14:23 PT (`2d05258` through `d1d7c68`), ending with `500f738`, *"Add CLAUDE.md: project handoff for continuing in Claude Code"*. So the project started with a handoff document written so I could keep building it in Claude Code.

Version 1, per its README and code, had:

- four peoples (humans, elves, dwarves, orcs), each with its own pantheon: dwarven stone gods, elven season spirits, human gods of order and trade, orcish war gods;
- faith mechanics: sects with doctrines (Orthodox, Zealous, Contemplative, Syncretic), devotion, temples and festivals;
- society: stability and rebellion, alliances, holy wars, missionaries, omens, cultural values, works of art and a history per kingdom (the Realm Codex);
- procedural pixel art, synthesized music, creature voices and babbling race languages;
- a chunked terrain renderer, a camera with interpolated drawing, day and night, and weather.

The rules I held to from the start are written in `CLAUDE.md`:

- **Plain HTML, CSS and JavaScript.** No dependencies and no build step to play. `build.py` can optionally bundle everything into one HTML file.
- **Everything generated in code,** and the art is original. It must never copy WorldBox assets or names.
- **Smoothness is a hard requirement.** Fixed-rate simulation, interpolated rendering, no per-frame allocation.
- **It must run as a static page** on GitHub Pages: no network calls and no `localStorage`.

## 2. Planning and analysis

**The handoff backlog (Oct 12).** The handoff `CLAUDE.md` kept a list of ideas I had liked or asked about that weren't built yet. It worked as my first brainstorm list: kingdom borders on the map, more creatures, plagues and disasters, race-specific music, trade and caravans, following one person's life, mobile polish, save and load, and "WorldBox-level detail: visible units, animals and homes". It also listed known problems: rebellions were rare, and there was only one kingdom per race at the start.

**Retention review (Oct 16, `/frontend-design`).** I asked: *"do a through review of the game and find areas to improve or add to increas user retention and engagement"*. Claude played a world to year 125 and came back with a ranked list:

- layout bugs: the map collapsed to 0px on short landscape phones and got only a third of the screen on phone portrait;
- first-run problems: no guidance for new players, and a one-click "New world" that wiped everything;
- big events were invisible, listed only in a side log;
- following a person ended at their death;
- the mid-game went quiet: ages froze around year 95, with no new kingdoms and no wars;
- no save/load or seeds;
- further ideas: optional goals, a shareable world postcard, map presets.

**Feature plan (Oct 16, `/feature-dev`).** I asked Claude to *"do a through review of Frontend Review chat, then the game and find areas to improve or add new feautures so the game runs smoothy and is visually and game-ically appealing"*. It offered four bundles (Smoothness, Mid-game life, First-session polish, Save/load + seeds) and asked clarifying questions. I picked all four, a "gentle, always on" storyteller, and "build all four" in one go.

**Measurements Claude took along the way.** These come from commit messages, `BIOSPHERE_LOG.md` and session reports:

- `computeDomains` went from about 30 ms to about 3 ms, and a 9× frame from about 30 ms (with 120 ms spikes) to about 16 ms (`cf45c8b`).
- Sim steps got about 13% cheaper (`80fc075`).
- Whole-map frames went from about 56 ms to about 17 ms with the WebGL batch (`63fe652`), and whole-map frame rate from about 16 fps to about 56 fps at 1× after the realm-overhaul merge.
- On Nov 4, in Chrome at 1600×900 on a year-40 world: close view at 1× stayed at 59 fps, while the whole map at 9× went from 28 to 25 fps even though the world held about 1,200 units instead of about 520.
- Population: before Nov 4, kingdoms had 10 to 40 people and were in eras 2 to 3 by year 60. After `dad7ebe` they reached 80 to 180 people and eras 3 to 7 by year 80, across four test worlds.

**The test routine.** Claude checked each change with `node --check` on every file, headless runs of 60 to 160 years on several seeds, the save/load parity test (save, run 300 steps; load, run 300 steps; the results must match) and browser frame-rate checks with Playwright or Chrome.

**Rendering engine question (Oct 16).** I suggested: *"Something to consider is using something like Babylon.js or Three.js or Phaser to render the games better"*. Claude's analysis: Three.js and Babylon are 3D engines, so I would have to rebuild the art; Phaser wants to own the game loop; and all three add a large dependency to a project that has none. Its plan was to measure first and then try a small hand-written WebGL sprite batcher. That became `63fe652`.

**Artifact 3 options (Oct 19).** I pasted the Artifact 3 ("AI Inside It") brief and asked: *"My Artifact 2 is The Biosphere Realm, how can you be part of that"*. Claude's answer started from one limit: the game is a static page with no network calls, and the Claude API costs money, so Claude has to sit next to the game and talk to it through save files. It offered:

1. an AI chronicler (a `claude -p` script that writes lore from a save, which code then checks), which it recommended;
2. an MCP server, "a god you can talk to";
3. a `/balance-check` slash command;
4. "a narrated replay" (the transcript cuts off there).

I picked the chronicler.

## 3. Timeline

### Phase 0: Getting it onto GitHub (Oct 12)

I opened Claude Code and pasted the commands to clone `SudipKing/The-Biosphere-Realm` and pull the bundle into it. The bundle wasn't on my PC yet, so Claude asked how to proceed and I chose "Push folder as new commit". It made a single "Initial commit". Then I copied the bundle in (*"in the Fun Project folder, the bundle should be there now"*). Claude asked before force-pushing over its own commit, and I said yes.

- **Changed:** GitHub got the real 16-commit history (`2d05258` to `500f738`) instead of one squashed commit.

### Phase 1: The six-tab power tray, biomes, ores, ages and domains (Oct 12, `ed9d57c`)

My first real request came with a screenshot of the tray style I wanted: *"utilize this section style. their is a separate tab for 1. landscaping/world shaping ... 2. animals, monster, creatures ... 3. diplomacy/noosephere. 4. Nature and diaster ... 5. Chaos ... 6. random power/ stuff, surprise me"*. In the same message I asked to lock a season (*"i wanna be able to pause a season"*), for a colour layer showing each kingdom's domain with no overlap, and to *"Just commit all changes directly to github."* I switched between Sonnet and Opus with `/model` during this session.

- **Added:** a six-tab power tray (keys 1 to 6, hover descriptions).
- **Added:** world shaping: soils, hills, mountains and three sea depths.
- **Added:** creatures: birds and pets, plus monsters (skeletons, zombies that convert their victims, dragons that burn villages, wraiths, spiders, ogres).
- **Added:** biome seeds with their own trees and buffs or curses, ores, and metal ages that upgrade buildings.
- **Added:** bombs in the Chaos tab, a season lock, and a kingdom domain overlay where each tile has one owner.

This commit added 1,269 lines across 16 files.

### Phase 2: Dashboard back on the left, jobs, immigrants, colonies (Oct 14, `77e2afd`)

After playing it I pushed back: *"keep the dashboard on the left handside like in the previous version. Also the season was also bette in the prev version. I dont like the bottom to top, it should feel natural."* I also asked to place sapients in other kingdoms, for kingdoms to expand, and for job classes.

- **Changed:** the tray went back to a left column.
- **Changed:** the season change used to repaint the map in a bottom-to-top sweep. Now it dissolves in at random across the map.
- **Added:** immigrants (a person of one race dropped into another kingdom joins it), job classes, and colonies.

### Phase 3: Colonies stay in the kingdom, the Chronicle book, the registry (Oct 14, `f5fee63`)

The colonies from Phase 2 became separate kingdoms, which wasn't what I meant: *"when they send a settlement out, it should still be part of the kingdom. If the kingdom;s color is yellow, that colony is still yellow."* I also asked for kingdom info when clicking at full zoom-out, a book button for the Chronicle, and editable names for kingdoms, religions, cultures and languages.

- **Changed:** settlers now found a village of the same kingdom. It keeps the kingdom's colour, stores and territory, and only the capital builds the great hall and temple.
- **Added:** clicking a kingdom at far zoom opens its codex.
- **Added:** a 📖 Chronicle button and a registry of all kingdoms, religions, cultures and languages with editable names.

### Phase 4: War arrows, banners, new peoples and the monolith (Oct 14, `ec49a92`)

*"when kingdoms are fighting, make a red arrow pointed towards the nation thier attacking. kingdom should also show their numbers in this fashion: total population/the amount of soldiers."* I also asked for more wonders and chaos items that work on all beings, more sapient peoples, and *"a monolith that i can place anywhere"* whose beam turns non-sapient beings into a new sapient species.

- **Added:** animated red war arrows from attacker to target, and banners like `Evershire 23/1⚔`.
- **Added:** gnomes, goblins and saurians.
- **Added:** the monolith. Any animal or monster in its beam becomes a new "uplifted" people (sheep become Woolfolk, wolves Wolfkin, dragons Drakari), with its own look, language, kingdom and faith.
- **Added:** more wonders and chaos items.

### Phase 5: Retention review and event callouts (Oct 16 morning, `af05486`)

I ran the retention review described in section 2. Then: *"Build the on-map event callouts with a Go there button first."*

- **Added:** big events show up as cards over the map with a button that flies the camera there (`af05486`).
- **Analysis:** the layout bug went to a separate side session. I stopped it and told Claude: *"Make sure all sub agents run on Sonnet, remeber that for every sub-agent in this enviroment."* That became a standing rule. I had it *"restart it on sonnet"*, and the fix shipped inside `cf45c8b`.

The callouts were removed that same afternoon (Phase 7).

### Phase 6: Smoothness, a storyteller, save/load and seeds (Oct 16, `cf45c8b`, `80fc075`)

I ran `/feature-dev` (section 2), picked all four bundles, and said *"commit to main"*.

- **Changed:** smoothness. `computeDomains` went from 30 ms to about 3 ms. The sim got a frame-time budget, the terrain and domain layers redraw in budgeted slices, and sprites are pre-baked.
- **Added:** a domain cap and a land squeeze that keep 15 to 25% of land free, so migrants and villages always find a frontier.
- **Changed:** rebellions were retuned so they actually happen.
- **Added:** a storyteller that steps in after 15 quiet years with a migration, a pretender, a sickness, a golden age or a border war.
- **Added:** a World panel with seed, save, load and a confirmed new world; a first-run card and a `?` help card; following a dead person's child; kingdoms visible at night.
- **Added:** seeded world generation (mulberry32, with a separate random source for visuals) and gzipped `.biosphere` save files.
- **Fixed:** the map no longer collapses on short landscape phones.

Claude suggested two follow-ups, and I said *"do both suggested task first"*. They ran as side sessions and became `80fc075`:

- **Fixed:** ages stalled at year 80 because every ore vein on the map got mined out. A yearly `prospect()` now opens new veins when a metal runs low, and miners reach further.
- **Fixed:** sim steps got about 13% cheaper, and saves now carry borders and buffs, so a loaded world continues exactly like the original.

### Phase 7: The WorldBox pass (Oct 16 afternoon)

I ran `/design` with a WorldBox screenshot: *"Use the game WorldBox as a refrence point, add alot of the features and items they have. Also i dont like how the events pop up on the screen. get rid of that."* I also said that in battle *"one will just disappear"* and asked for combat that looks like a real fight, then *"Sepearte the task to sub-agents to focus on diffrent aspect. Once its done u merge and commit everything."*

Four sub-agents worked in their own worktrees, and Claude merged them (`3f15aae`, `e5a0367`, `db361b5`):

- **Removed:** the on-map event callouts from Phase 5 (`a44f297`). Events now go to the Chronicle with a Go there link and to a 3-line mini log in the tray.
- **Changed:** the interface was restyled with chunky pixel-art panels (`a44f297`).
- **Added:** visible combat with lunges, slash arcs, hit flashes, health bars, damage numbers, toppling and fading corpses, and a death sound (`2a23ac0`).
- **Added:** village look with kingdom-colour roofs, dirt roads, seasonal crop fields, bonfires that glow at night, and crisper water (`ee33a55`).
- **Added:** 26 new creatures in `src/fauna.js` (slimes that split, demons, sand worms, a walking tree and more) and 11 new god powers (`bdf0db1`).

It was slow. I wrote *"can we speed it up, its been like 2 hours"*, then *"Max power, get everything done and commit as soon as you can"* and *"hurry"*. Follow-ups in the same push:

- **Fixed:** `cc64373` re-added the dev server config (`.claude/launch.json`) and made git ignore the agent worktrees. The commit doesn't say how the config went missing.
- **Changed:** `520408b` toned down the new giants (soldiers stopped hunting rhinos, grove guardians and crystal golems) and lowered the new species caps so the sim stays fast.
- **Fixed:** `7f960ca`. The new fauna broke exact save/load on one test seed. A side session found that units chasing a target that had just died lost it on reload. Dead targets are now saved as "ghosts".
- **Added:** `f8bee39` (merged in `d9b2681`). The village agent had skipped new building types, so a second agent added the forge, dock, watchtower and windmill. `4a57737` documented them.

Then: *"Yes, push main to GitHub."*

### Phase 8: Technology eras, generals and distinct race art (Oct 16, `d893876`)

*"Focus on making all units look more detailed. The user can clearly diffrentiate between all races without seeing a label."* I also asked for boats that vary by species, a fix for the Hear it button, a general that soldiers follow, and technology that advances from the stone age to modern at a different speed for each people. Then: *"create subagents to help break up the task and get it done faster."*

- **Added:** eight eras (Stone to Future), driven by research and ore, at a different pace per race. Gnomes are fastest; elves and orcs are slowest.
- **Added:** gear by era, firearms from the Gunpowder Age, and farm fields that change with the era.
- **Added:** `people.js` with a distinct silhouette for every race, and `architecture.js` with buildings and boats per race and era.
- **Added:** generals who lead soldiers in formation and march on the enemy in war.
- **Fixed:** the Hear it button did nothing because the inspector rebuilt itself every half second, so clicks were lost.

This commit added 1,677 lines across 16 files.

### Phase 9: Day and weather locks, city revolts, falling bombs, the magnet (Oct 16, `777f6be`)

*"Just like how the seasons can be paused, do the same for the day and weather. Also when a city revolts, i should become its own kingdom."* I also asked for bolder domain colours when zoomed out, more chaos and wonder items, more animals, bombs that fall from the sky, and *"a magnet in Wonders that allows the user to pick up any creatures"*.

- **Added:** time-of-day and weather locks, saved with the world.
- **Changed:** a revolting village breaks away whole as a new kingdom named after it.
- **Changed:** domain colours are bold when zoomed out and fade as you zoom in.
- **Changed:** bombs whistle down with a growing shadow instead of appearing.
- **Added:** sinkhole, lava fissure, locusts, gravity flip and other chaos; the lifting magnet, rainbow, healing spring and other wonders; 17 new animals.

### Phase 10: Crash fixes, the Divine hand and "feel like a God" (Oct 16, `3c628f0`)

*"Repeated use of the hourglass caused the game to crash. I couldnt even make a new world and had to refresh the browser."* I also reported that the screen shook and went black while hovering over items, asked for the game to start fully zoomed out, for clicking elsewhere to close popups, for every name to be editable, and for filters by age, population, soldiers and size. I ended with: *"The User should feel like a God when he plays the game."*

- **Fixed:** the hourglass now queues a fast-forward that runs a slice per frame instead of blocking the page.
- **Fixed:** the main loop can no longer die from one error, and lasting effects are capped.
- **Fixed:** the hover flicker. The hint bar's height changed with its text, which resized the map. It now has a fixed height.
- **Changed:** new worlds open fully zoomed out, and tapping bare ground closes the inspector.
- **Added:** in-place renaming of every name, and a full Registry with filters and sorting.
- **Added:** the Divine hand tab (`divine.js`): smite, resurrect, crown, unite kingdoms, summon army, baby boom, prophet, awaken and more.

### Phase 11: The realm-overhaul branch (Oct 16 night, merged to `main` as `c4f12eb`)

This was my biggest single request. It opened with *"The speed buttons don't work usually after year 50. Sometimes every civilization and species/building disappear and nothing loads. But the chronicle keeps updating"*. It went on to ask for a new earthquake style that raises or lowers land, fewer and bigger trees, no buildings on trees or ore, *"lets try making the pixels 3d"*, a 1 to 12 month bar, a burrowing sand worm, and bosses that fight back, with Dragon's Dogma, Dragon Age: Origins, Skyrim and The Witcher 3 as reference points. Kingdoms should feel threatened and send their armies. It ended *"Make sure al subagents are on sonnet"*.

Five Sonnet agents worked in their own worktrees on a new `realm-overhaul` branch (merges `93467d8`, `f239a07`, `053032a`, `ef7ee9a`):

- **Fixed:** the frozen picture (`d8002ef`). The domain overlay kept a stale colour table, so a newly founded kingdom made `draw()` throw every frame while the sim kept logging. That explains why the chronicle kept updating.
- **Added:** a lasting earthquake with a fault scarp that raises one side and sinks the other, plus shockwaves, fissures, dust, camera shake and rumble (`ffdb952`).
- **Fixed:** the header no longer wraps to two lines on "Always Summer" or "Always Autumn". It has a fixed height and a month 1 to 12 progress bar (`de49e41`).
- **Added:** bigger 3D-shaded trees, rocks and ore drawn as y-sorted sprites with shadows, clumpy forests, and no building on trees or ore (`af130ba`).
- **Added:** great beasts (`94135f1`). Bosses get real HP, armour and signature moves, the sand worm burrows away to heal, and kingdoms raise general-led hunts against them.

While these ran I asked: *"can you show the work the subagents are doing? like i should be able to see their chat as well in the sidebar"*. They were background agents and couldn't be shown there. I let them finish and asked that future helpers run as visible sidebar sessions. I also said to keep everything on `realm-overhaul` until I had play-tested it.

**Changed:** `6c39128` draws props from a cached layer at far zoom and spreads sprite baking across frames, and `c5db1d0` fits the full title in the header at 1280px by showing Domains as an icon.

After play-testing I wrote: *"half the size of the rocks/ores ... also animals spawn too fast and too many, like why are penguins spawing in the desert?"*, then *"fix the border for kingdoms, draw a solid outline of the whole kingdom ... the boats dont look like boats at all. Like in 1 run, by year 60 theres only 200 people but over a 1K animals."* That became four visible Sonnet sessions, each on its own branch, plus one fix on `realm-overhaul`:

- **Changed:** `63fe652` (`units-draw-speed`). A hand-written WebGL batch draws units, buildings and boats at far zoom from one shared sprite atlas. Whole-map frames went from about 56 ms to about 17 ms.
- **Changed:** `0ed6965` (`seasons-in-year`). The four seasons now pass within each year (months 1 to 3 are spring, and so on). Before, one season lasted a whole year, so "Month 5" could be spring or autumn.
- **Added:** `84dcaa4` (`claude/kingdom-borders-e4af82`). A solid outline around each kingdom, with village tints and divider lines when zoomed in.
- **Changed:** `b374aa6` (`claude/boat-sprites-831ed0`). Side-view hulls for every era, from dugout canoe to container ship, with kingdom-colour sails, bow wake and shimmer.
- **Changed:** `edca8a1`. Ore rocks were halved and sized by how much ore is left. Animals stay in their habitats under a budget scaled to the number of people.

I asked Claude to merge the four branches into `realm-overhaul` *"then test everything together"* (`a0fd0ab`, `6f69f24`, `52ccc31`, `49cb8ff`).

- **Fixed:** the merge exposed one crash. Borders read village owners before the first domain pass had set them (`c4f12eb`).
- **Analysis:** after the merge, the whole map ran at about 56 fps at 1× (from about 16), and save/load stayed identical, including with a burrowed sand worm and a beast hunt in progress.

Then: *"is everything done? if so commit"*, *"merge"* and *"Push. are the subagents done with their tasks?"*. `main` was fast-forwarded to `c4f12eb`.

### Phase 12: Claude inside the game, the Chronicler and the Ruler (Oct 19 to 21)

I did this for the Artifact 3 assignment ("AI Inside It"), but it lives in this repo and changed the game. Its own build notes are in `tools/chronicler/LOG.md`. After the options in section 2, I said *"start building"*.

- **Added:** the Chronicler (`85e7694`, Oct 20). `tools/chronicler` turns a `.biosphere` save into a fact sheet per kingdom and asks `claude -p` for a short chronicle in that people's voice, citing event IDs. Code checks every name, year, citation and length, retries with the errors (up to 3 tries) and writes the passing chronicles into the save.
- **Analysis:** per `tools/chronicler/LOG.md`, running `claude -p` from a temp folder with no tools or settings cut each call from about 27k tokens of context to about 800. Run 1 wrote 8 of 8 chronicles, with 2 retries for names the facts didn't contain. The log also records two bugs in my own checker (years written as words, and a name ending in `'`), both fixed with tests.
- I merged it through [PR #1](https://github.com/SudipKing/The-Biosphere-Realm/pull/1) (`8a1784b`, Oct 20). When Claude brought up the turn-in, I said: *"dont worry about the turn in, focus on the project itself. Push the code and commit and ill run the game to test it"*.
- **Added:** chronicles on GitHub Pages (`ae25ee0`, Oct 21). I asked to *"make this usuable when i run it from the github page"*. A static page can't run `claude -p`, so the History tab now has a copy-the-prompt, paste-the-reply flow. The prompt, fact sheet and validator moved into `src/chronicle.js`, which the game and the Node tool share, so the two checks can never disagree. The game freezes the fact sheet when you press Ask, because new events would renumber the event IDs. `3206ddd` brought `main` into the branch first.
- **Added:** Claude rules a kingdom (`c69d290`, Oct 21). I asked: *"Can you act as a civilization or be part of the game itself thru an api call"*. Claude offered the paid API from the browser or a free local `claude -p` bridge, and I said *"do 2"*. Every 3 in-game years, a kingdom set to "👑 Let Claude rule" sends a situation report to `tools/ruler-bridge` on 127.0.0.1. Claude picks one of 7 moves and writes a decree. `src/ruler.js` checks the move twice, against the report and then against the live world, which may have changed while Claude was thinking. The bridge accepts only situation reports, only from localhost or my GitHub Pages site.

Then I had Claude merge `ai-chronicler` into `main` and push so it went live.

### Phase 13: The first project log (Oct 31, `53b940a`)

The course asked each artifact's repo to keep a log of what I planned and what changed. In a session on the night of Oct 31, I pasted that requirement and said *"For all the artifacts in portfolio repo need a log"*. Four agents wrote one log per repo. The Biosphere one became `BIOSPHERE_LOG.md`, rebuilt from the git history, my transcripts and `CLAUDE.md`, and committed as `53b940a`. I said *"Yes, push all"*.

### Phase 14: Faster kingdoms, smoother busy worlds and surf (Nov 4, `dad7ebe`)

I asked Claude to *"develop better visuals, improve performace issues and increae civilization development and smoothness"*. It found kingdoms sitting on hundreds of unused food and materials with only 2 or 3 births a year: only one person per step could have a child, and nobody could at night, which lasts years of game time.

- **Changed:** births rise with the number of people, are faster with a full larder, and only slow down at night. The kingdom cap grows with villages, up to 180 people. Research gains from the temple, villages and a full storehouse.
- **Changed:** sprite baking keeps its pixels instead of reading the GPU canvas back. That readback was the biggest cost of drawing a new building.
- **Changed:** at most 3 new person sprites bake per frame, so a new era no longer freezes a frame for up to 150 ms.
- **Fixed:** 9× no longer spirals into slow frames. The old 30 ms sim budget let one slow frame queue more steps.
- **Changed:** at 9×, the season repaint, chunk uploads and domain layer get half their usual time per frame, and off-screen corpses are skipped.
- **Changed:** ore search uses per-type lists of ore tiles (it had been a quarter of the sim time), and peacetime enemy search skips grid cells with no threat. Both gave exactly the old answers on every test case.
- **Added:** animated surf along every coast, three cross-faded foam layers.
- **Analysis:** tested on four worlds over 80 years, in real Chrome, and with the save/load parity check. Mid zoom and whole-map views at 9× still run at 20 to 30 fps, mostly because there are far more people.

Claude updated `CLAUDE.md` and left `BIOSPHERE_LOG.md` alone because it is my course write-up. On *"Commit them"* and *"Push it"*, it committed and pushed `dad7ebe`. This is the last commit on `main`.

### Phase 15: Saving the full session history (Dec 12, `c50ec47`)

I asked Claude to go through my Claude Code chats and sessions and save everything I said, everything it said and everything it did into a history file in each project's repo, because *"soon i wont have acess to this account and i want to pick it up again from the moment its at rather than starting new."*

Claude converted the saved session transcripts on my PC into Markdown with a script: every prompt and reply in order, every tool call with its input, and each result (long output cut to its start). Images were dropped, and emails, tokens, AWS account IDs and the Supabase project ref were redacted. Each file opens with a "How to pick this up again" section (repo, branch, latest commit, and the prompt to give a new account), a table of the sessions, and where each one ended.

- **Added:** `HISTORY.md` (2.9 MB) with all 18 Claude Code sessions on this game, from the Oct 12 repo setup through the Nov 4 visuals and performance pass, including the sessions Claude started for side tasks (save/load divergence, sim speed, seasons, unit drawing, boat sprites, kingdom borders). Committed to `main` as `c50ec47` and pushed.

## 4. Features

| Feature | What it does | Added (date, commit) |
|---|---|---|
| Core simulation | People with genetics, animals, kingdoms, boats, fire, day/night and weather on a 240×150 tile map | Oct 12, `975a5b0` |
| Faith and culture | Pantheons per people, doctrines, rites, art, legends, diplomacy, unrest | Oct 12, `69aa76d` |
| Realm Codex | Overview, Faith, Culture and Art, and History for each kingdom | Oct 12, `2b025b7` |
| Generated art and sound | Procedural pixel sprites, synthesized music, creature voices, race languages | Oct 12, `b2ff965`, `85d1ce3` |
| Single-file build | `build.py` bundles the game into one HTML file | Oct 12, `3320a81` |
| Six-tab power tray | World shaping, creatures, diplomacy, nature, chaos and random powers | Oct 12, `ed9d57c` |
| Biomes, ores, metal ages | Biome seeds with their own trees and effects; ores that upgrade buildings | Oct 12, `ed9d57c` |
| Season lock and domain overlay | Hold one season; colour each kingdom's land with no overlap | Oct 12, `ed9d57c` |
| Jobs and immigrants | Farmers, soldiers, miners, teachers and more; any race can join any kingdom | Oct 14, `77e2afd` |
| Villages | Settlers found villages that stay part of their kingdom | Oct 14, `f5fee63` |
| Chronicle and registry | Book button for the world chronicle; registry with editable names | Oct 14, `f5fee63` |
| War arrows and banners | Red arrows from attacker to target; `population/soldiers` banners | Oct 14, `ec49a92` |
| Gnomes, goblins, saurians | Three more starting peoples | Oct 14, `ec49a92` |
| The monolith | Its beam uplifts animals into new sapient peoples | Oct 14, `ec49a92` |
| Storyteller | Steps in after quiet years with migrations, pretenders, sickness, golden ages, border wars | Oct 16, `cf45c8b` |
| Seeds and save/load | Seeded worlds; gzipped `.biosphere` saves that continue exactly | Oct 16, `cf45c8b` |
| First-run and help cards | Guidance for new players; confirmed new world | Oct 16, `cf45c8b` |
| Follow a life | Following a person who dies passes to their oldest living child | Oct 16, `cf45c8b` |
| Visible combat | Lunges, slash arcs, health bars, damage numbers, fading corpses | Oct 16, `2a23ac0` |
| Village look | Kingdom-colour roofs, roads, crop fields, night bonfires | Oct 16, `ee33a55` |
| WorldBox-style creatures | 26 creatures and 11 god powers in `fauna.js` | Oct 16, `bdf0db1` |
| Village work buildings | Forge, dock, watchtower, windmill | Oct 16, `f8bee39` |
| Technology eras | Eight eras, Stone to Future, at a different pace per people | Oct 16, `d893876` |
| Distinct race art | A different silhouette per race; buildings and boats per race and era | Oct 16, `d893876` |
| Generals | Lead soldiers in formation and march on the enemy in war | Oct 16, `d893876` |
| Day and weather locks | Hold a time of day or the current weather | Oct 16, `777f6be` |
| City revolts | A revolting village becomes its own kingdom | Oct 16, `777f6be` |
| Falling bombs and magnet | Bombs drop from the sky; the magnet lifts creatures | Oct 16, `777f6be` |
| Divine hand tab | Smite, resurrect, crown, unite, summon army, baby boom, prophet, awaken | Oct 16, `3c628f0` |
| Registry filters and renaming | Filter and sort; rename anything in place | Oct 16, `3c628f0` |
| Lasting earthquake | Fault scarp that changes terrain, shockwaves, fissures, camera shake | Oct 16, `ffdb952` |
| Month bar | Month 1 to 12 progress bar under the year | Oct 16, `de49e41` |
| 3D-shaded props | Bigger shaded trees, rocks and ore with shadows | Oct 16, `af130ba` |
| Great beasts and hunts | Bosses with signature moves; kingdoms raise hunts | Oct 16, `94135f1` |
| WebGL far-zoom batch | Draws units, buildings and boats in one batch at far zoom | Oct 16, `63fe652` |
| Seasons within a year | Four seasons per year, in step with the months | Oct 16, `0ed6965` |
| Kingdom borders | Solid outline per kingdom, village divisions when zoomed in | Oct 16, `84dcaa4` |
| Era boats | Side-view hulls from dugout to container ship, kingdom-colour sails | Oct 16, `b374aa6` |
| Habitats and animal budget | Animals stay in their habitats under a budget scaled to people | Oct 16, `edca8a1` |
| The Chronicler | `claude -p` writes kingdom chronicles; code validates them | Oct 20, `85e7694` |
| Chronicles on GitHub Pages | Copy-prompt, paste-reply flow on the History tab | Oct 21, `ae25ee0` |
| Let Claude rule | A local bridge lets Claude pick moves and decrees for a kingdom | Oct 21, `c69d290` |
| Faster kingdom growth | Births and research scale with population, larder and villages | Nov 4, `dad7ebe` |
| Rolling surf | Animated foam and breakers along every coast | Nov 4, `dad7ebe` |

## 5. Bug fixes

| Bug | Cause | Fix | Date / commit |
|---|---|---|---|
| Map collapsed to 0px on short landscape phones; a third of the screen on phone portrait | Layout rules for small screens | New layout rules for short landscape and portrait | Oct 16, `cf45c8b` |
| Ages froze around year 80 | Every ore vein on the map got mined out | Yearly `prospect()` opens new veins; longer mining reach | Oct 16, `80fc075` |
| Loaded worlds drifted from the original | Borders and buffs weren't saved | Save `own`, `T.fx` and related state | Oct 16, `80fc075` |
| Dev server config missing from the repo during the sub-agent merges | Not recorded in the commit message | Re-added `.claude/launch.json`; `.gitignore` now skips agent worktrees | Oct 16, `cc64373` |
| Save/load broke on one seed after the fauna pass | A hunter's target that had just died was lost on reload | Dead targets are saved as "ghosts" | Oct 16, `7f960ca` |
| Hear it button did nothing | The inspector rebuilt every half second, so clicks were lost | Rebuild only when the HTML changed, never while a pointer is held | Oct 16, `d893876` |
| Repeated hourglass use crashed the game | Fast-forward ran as one blocking loop | Queued warp, a slice per frame; loop wrapped in try/catch | Oct 16, `3c628f0` |
| Screen shook and went black while hovering over tools | The hint bar's height changed with its text and resized the map | Fixed-height hint bar; no-op resizes skipped | Oct 16, `3c628f0` |
| Everything disappeared after about year 50 but the chronicle kept updating | Stale domain colour table made `draw()` throw every frame after a new kingdom appeared, while the sim kept running | Extend colours per job, guard lookups, isolate `draw()` errors, scale the sim budget with the speed button | Oct 16, `d8002ef` |
| Header wrapped to two lines on Always Summer/Autumn | Long season label | Fixed header height and short season label | Oct 16, `de49e41` |
| "Month 5" could be spring or autumn | One season lasted a whole year | Four seasons within each year | Oct 16, `0ed6965` |
| Crash after merging realm-overhaul | Borders read village owners before the first domain pass set them | Skip borders until then | Oct 16, `c4f12eb` |
| Chronicle checker rejected years written as words, and names ending in `'` | Gaps in my own validator | Number-word parser and name normalising, with tests | Oct 20, `85e7694` |
| Few births despite full stores | One birth per step at most, none at night | Births scale with population and larder; continue at night | Nov 4, `dad7ebe` |
| 9× spiralled into slow frames in crowded worlds | A 30 ms sim budget let a slow frame queue more steps | Smaller 9× budget and half budgets for repaint work | Nov 4, `dad7ebe` |

## 6. Removed and abandoned

- **On-map event callouts.** Built on the morning of Oct 16 (`af05486`) as the top idea from the retention review. By that afternoon I had said *"i dont like how the events pop up on the screen. get rid of that"*, and `a44f297` replaced them with Chronicle Go there links and a tray mini log.
- **The bottom-to-top season repaint** (Oct 14, `77e2afd`). It didn't feel natural, so it became a random dissolve. The one-season-per-year model itself was replaced on Oct 16 (`0ed6965`).
- **Colonies as separate kingdoms** (Oct 14). Reversed the same day in `f5fee63`.
- **The tray layout from Phase 1.** Moved back to a left column in `77e2afd`.
- **Three.js, Babylon.js and Phaser** (Oct 16). Considered and rejected for a hand-written WebGL batcher.
- **Moving the running background agents into the sidebar** (Oct 16). I let that batch finish and asked for visible sessions from then on.
- **The paid Claude API route** for the ruler (Oct 21). I took the free local bridge.
- **Other Artifact 3 shapes:** the MCP "god you can talk to", the `/balance-check` command and the narrated replay were never built.
- **Retention-review ideas never built:** a director camera, optional goals or feats, a shareable world postcard, map presets and a world-size option. I found no code for them.
- **Scaled back after play-testing:** soldiers hunting the new giants (`520408b`), house-sized ore rocks (`edca8a1`), and animals spawning everywhere, such as penguins in the desert and over 1,000 animals to 200 people (`edca8a1`).

## 7. Decisions

- **Keep the original bundle history.** I force-pushed the 16 bundle commits over Claude's single "Initial commit" so GitHub shows how version 1 was built.
- **Stay dependency-free and static.** The game has to run on GitHub Pages as plain files. When drawing got slow, I took a small hand-written WebGL batcher instead of a game engine.
- **Smooth frames over raw speed.** At 9× in big late-game worlds, the sim runs below its nominal speed instead of dropping frames.
- **Colonies are villages of the same kingdom.** A kingdom keeps its colour across its villages. Revolts break a village off as a new kingdom.
- **Seasons pass within each year,** and season, time of day and weather can each be locked.
- **Exact save/load is a rule.** Save, run 300 steps; load, run 300 steps; the results must match. This caught real bugs twice (border state, then dead targets).
- **World randomness is separate from visual randomness.** `R()` is seeded and drives the world; `RC()` is cosmetic, so visuals never change the simulation.
- **All sub-agents run on Sonnet.** I set that rule on Oct 16 and repeated it for the overhaul. I also wanted helper work visible as sidebar sessions.
- **Split big requests across sub-agents in worktrees,** and have Claude merge and re-test the result.
- **Risky work goes on a branch.** The Oct 16 night overhaul stayed on `realm-overhaul` until I had play-tested it.
- **Beasts should be scary.** Stone-age armies usually lose to a troll or dragon, and from the gun era on armies mostly win. I kept that as intended.
- **For AI inside the game, the model writes and the code decides what's true.** Claude writes chronicle prose and picks ruler moves; code checks names, years, citations and move legality.
- **Free local `claude -p` instead of the paid API,** because my class access covers Claude Code but not the API.
- **The project log stays mine.** On Nov 4 Claude updated the technical notes in `CLAUDE.md` but did not edit `BIOSPHERE_LOG.md`, my course write-up.

- **Keep the full session history in the repo (Dec 12).** I'm losing access to this Claude account, so `HISTORY.md` lets a new account pick the game up from where it stands instead of starting over.

## 8. Where it stands / next

**Session history:** `HISTORY.md` on `main` (`c50ec47`, pushed) holds every session so far.

**Live now** (`main` at `dad7ebe`, Nov 4): 21 source files in `src/`, still with no dependencies. Seven starting peoples plus monolith-uplifted ones; eight tech eras, generals, villages, revolts, great beasts and kingdom hunts, the storyteller, seeded worlds with exact save/load; six power tabs plus the Divine hand; animated surf. On the AI side: chronicles from Claude (headless or through copy and paste on the live page) and a kingdom Claude can rule through a local bridge.

The game also went into my Artifact 5 work: on Nov 15 I added a playable copy to the GameTime team repo as a candidate original game ([rresnik2/gametime PR #5](https://github.com/rresnik2/gametime/pull/5)). That is logged in the portfolio and GameTime logs, not here.

My portfolio's Artifact 3 card is Mind Map Canvas, so the Chronicler and Ruler stay part of this game.

**Known gaps:**

- At 9× in late-game worlds, mid zoom and whole-map views run at about 20 to 30 fps.
- In seeded tests, rebellions came out slightly above the target of 1 to 3 per 160 years (per `BIOSPHERE_LOG.md`).
- The ruler bridge was only tested from the local server. The browser's local-network permission prompt on the GitHub Pages site was never checked.
- Merged worktree branches (`worktree-agent-*`, `seasons-in-year`, `units-draw-speed`, `realm-overhaul` and the two `claude/*` branches) are still in the local repo.
- `BIOSPHERE_LOG.md` stops at Oct 21 and does not cover `dad7ebe`. The "Next" section of `tools/chronicler/LOG.md` is empty.
- 36 of the commits Claude Code made here, from `ed9d57c` (Oct 12) through `dad7ebe` (Nov 4), carry a "Co-Authored-By: Claude" line in the message. My sole-authorship rule (no AI co-author lines) started with the portfolio on Oct 25, but `dad7ebe` came after it. The lines are still in the history; removing them would mean rewriting commits that are already pushed.

**Ideas still open:** race-specific music, trade and caravans, following a person's whole life story, more starting kingdoms or a world-size option, goals or feats, and a world postcard.

## 9. Update history

| Date | Change to this log |
|---|---|
| 2026-12-06 | Log created as one of five per-artifact logs |
| 2026-12-12 | Phase 15: `HISTORY.md` with all 18 sessions (`c50ec47`) |
| 2026-12-12 | Phase 15: noted that `c50ec47` was pushed |
