# Artifact 1 Log: The Portfolio

This is the project history for my portfolio site, [SudipKing/Sudip-Portfolio](https://github.com/SudipKing/Sudip-Portfolio) (live at <https://sudipking.github.io/Sudip-Portfolio/>). It is Artifact 1 for TCSS 490 (Generative AI & Software Development) at UW Tacoma, and it is also the site that collects all five artifacts on one Artifacts page, the link I submit on Canvas. This log records what I set out to build, what I asked the agents for, what I decided, and what I dropped along the way. Each of the other four artifacts now has its own log next to this one in `logs/`.

**Sources.** I rebuilt this log from:

- the git history on `main` and `origin/main` (every commit's diff, with dates),
- my own prompts saved in Claude Code session transcripts (Oct 23 to Dec 6; several of those sessions were about GameTime, and I only used their portfolio parts),
- one GitHub Copilot session (Oct 8),
- the old `ARTIFACT_LOG.md` (Oct 18), which became `PORTFOLIO_LOG.md` on Oct 31, which became this file on Dec 6,
- `gh pr view` / `gh pr list` for PR states.

Gap: most of the early site (Oct 7 to Oct 9 and Oct 18) was built in a web chat with an agent connected to my GitHub. No transcript survives from those chats. For those phases I describe what changed from the diffs and don't quote prompts I can't recover.

**How to read the commit authors.** The history has three kinds of commits, and the metadata shows which is which:

| Commit author / committer | What it means |
|---|---|
| `Sudip Chaudhary` with my GitHub noreply address as committer, usually one file per commit, seconds apart | The web-chat agent pushed files to the repo through its GitHub connection. |
| `Sudip Chaudhary` with committer `GitHub` | I edited or uploaded files myself in GitHub's web editor. |
| `sudip` (local git) | Committed from my own computer: the theme script on Oct 9, then Claude Code on Oct 25, Oct 31 and Nov 15. |

**Last updated:** 2026-12-30 (Artifacts page: eleven projects, no reflections)

---

## 1. Origin: what started it and why

I wanted one public place that explains who I am to recruiters and to the class: a UW Tacoma Computer Science student looking for internships and entry-level software roles, along with my work, my club, and my research. My reflection on the Artifacts page puts the starting point this way: *"I started with creating a txt document of who i am, what ive built, what im looking for, my skills and combined it with my resume."* That text document and my resume were the raw material. I handed them to an agent to turn into a site.

My goals:

- A static site (HTML, CSS, JS, no build step, no backend) that runs on GitHub Pages straight from the repo.
- Sections for About, Skills, Experience, Projects, Research (my cellular automaton work with Dr. Chris Marriott), Currently learning, and Contact.
- Something that looks personal rather than like a template.
- Later, for the class: a place to collect all five course artifacts behind one link I can submit on Canvas each time.

## 2. Planning and analysis

**The first draft as a checklist (Oct 7).** The first version went in as four commits two seconds apart (`c32de16`, `b127c8e`, `4d306f9`, `66ac974`, Oct 7 14:37): `index.html`, `css/style.css`, `js/main.js`, and `README.md`. It was a safe, conventional first pass:

- Dark navy palette with a blue accent and IBM Plex Sans, a sticky top nav, and a hero with a "Right now" card (school, work, club, research, what I'm looking for).
- Project cards for File System Watcher, Text Insight Studio, Smart Safety Risk Analyzer, GameRank, and LEAP. Each had a **"My part: [Add what you built]"** line.
- Anything I hadn't provided yet (email, LinkedIn, resume PDF, project links, org names) was marked with a `data-placeholder` attribute. The CSS showed these as amber dashed links, and `main.js` disabled clicks on them. The README told me how to fill each one in.

The draft was useful mostly as a list of what the agent still needed from me. Most of the next two days went into replacing those placeholders with real content.

**The Artifacts page plan (Oct 18).** When the course started asking for one portfolio link that collects all five artifacts, the original `ARTIFACT_LOG.md` recorded the plan: *"Extend the existing portfolio with a dedicated Artifacts page that serves as a public record of five builds. Keep the current visual design and add an Artifacts link in the top navigation before GitHub."* The request list from that log:

- Add a separate Artifacts page with five cards.
- Link Artifact 1 to this repository and the live site.
- Link Artifact 2 to The Biosphere Realm repository.
- Leave Artifacts 3 to 5 as clear placeholders.
- Explain that each repository should document the plan, agent prompts, decisions, changes, and abandoned ideas.

No other written specs, comparisons, or measurements exist for this artifact. Design choices were made by looking at the live site and iterating.

## 3. Timeline

### Phase 1: First draft (Oct 7, 14:37)

**Added:** the placeholder-driven first draft described in section 2 (`c32de16`, `b127c8e`, `4d306f9`, `66ac974`).

### Phase 2: Mountain theme and horizontal scrolling (Oct 7, 14:50 to 14:52)

About 13 minutes after the first draft, I had the agent restyle the site into something with more personality (`d8820dc`, `a70fc3d`, `3dc077d`, `aee2ef5`, `a782b86`):

- **Added:** a custom "mountain" theme. Deep teal and green palette, DM Sans plus Space Mono, a fixed `mountain-bg` with stars and two ridge layers, an "SC" monogram in the nav, and hover lift on buttons and cards.
- **Changed:** horizontal layout. Every section became a full-screen `.panel` inside a `main.horizontal` flex row. New JS scrolled sideways between panels when you clicked a nav link.
- **Changed:** real links. LinkedIn and GitHub replaced their placeholders. The hero buttons became "See what I've built →" and "Let's connect ↗". **Removed:** the resume button, for now, because I had no PDF.
- **Fixed:** the first theme commit (`a70fc3d`) deleted the whole original stylesheet, so `3dc077d` ("Restore styles and add mountain horizontal theme") put the base styles back and layered the theme on top.
- `1173667` added my real email, and **Fixed:** `dd39a4a` adjusted the scroll behavior for mobile (an `isMobile()` check at 900px in `main.js`).

### Phase 3: Back to vertical scrolling, plus a resume page (Oct 7, 15:11)

The horizontal layout didn't last. Twenty minutes later the agent pushed three commits with "fluid" and "readable" in their titles (`2bae67a`, `589df1c`, `487dbb7`), and `a6f0853` added a resume page:

- **Changed:** `2bae67a`, "Make portfolio fluid, readable, and mobile friendly", rewrote the CSS so panels stack **vertically** with soft scroll-snap, a fixed translucent nav, and breakpoints at 900px and 560px.
- **Changed:** `487dbb7`, "Simplify navigation for fluid vertical scrolling", replaced the horizontal-scroll JS with a short smooth-scroll-to-section handler that respects `prefers-reduced-motion`.
- **Changed:** `589df1c` simplified the nav (dropped the monogram) and added **Resume ↗**.
- **Added:** `a6f0853` added `resume.html`, a dedicated resume page with education, skills, experience, and projects, plus a **Print / Save as PDF** button. It replaced the missing `assets/resume.pdf` placeholder.

### Phase 4: Photo-based redesign and profile picture (Oct 7 15:41 to Oct 8 10:19)

Next I edited the site myself in GitHub's web editor (`6761d42`, `0413b53`):

- **Changed:** new header. My name as the logo on the left, centered nav links, and GitHub ↗ and Resume ↗ pill buttons on the right.
- **Changed:** new hero. A "Computer Science student" pill, the tagline, a "Looking for internships… Tools I use:" strip, and a **photo of me** with two floating chips (school and GPA; intern and club president). These replaced the old "Right now" card.
- **Changed:** Contact became a plain list of full links.
- **Changed:** theme v2. In the CSS I swapped the teal mountain palette for one taken from my photo. The stylesheet comment says: *"palette from the photo (navy vest, sand shirt, gold watch, soft blue backdrop)"*. That meant a warm navy background, a gold accent, and an italic name in the hero. **Removed:** the `mountain-bg` element from the page.

**Fixed:** getting the photo to show up took several tries (Oct 7 15:43 to Oct 8 10:19). I uploaded it through the web UI into a folder I'd misspelled as `assests/`, first as a placeholder file named `self` and then as `sudip.png`. I deleted both and re-uploaded it as `sudip.jpg`. Then I pointed `index.html` at `assests/sudip.jpg` (`1473a74`), changed it to `./assests/sudip.jpg` for GitHub Pages (`ed2dbed`), and added CSS so the image always renders (`78c5c9b`). I kept the `assests` spelling instead of renaming the folder, because the paths worked and renaming would have broken them again.

### Phase 5: Real content from my resume (Oct 8, 19:55)

`3e06deb`, `761f541`, and `d6426b7` replaced the rest of the placeholder content with my real history, drawn from two versions of my resume:

- **Changed:** Experience & Leadership now lists six roles with places and dates: Software Engineer Intern (UW), President of the Tech Startup Club, Retail Business Intern (Indian Bazaar), Social Justice Summer Intern (Food Is Free Tacoma), Legislative Intern (Mi Centro), and Social Media Coordinator (UW Tacoma).
- **Changed:** Projects became "Selected Projects" with a real description, tech tags, and a "Built:" line for each project: Smart Safety Risk Analyzer, Text Insight Studio, Digital Gallery Web Application, LEAP, and File System Watcher. **Removed:** GameRank, and all the "[Add what you built]" and dead-link placeholders.
- **Changed:** About me was rewritten. It mentions the Business minor and covers web, APIs, AI integrations, and hardware.
- **Changed:** Skills were aligned with both resume versions: Python, Go, and TypeScript added to Languages, and WordPress and Vercel added to Tools.
- **Changed:** `resume.html` was expanded to the full experience and project list.

### Phase 6: The pixel parakeet (Oct 8, 20:19 to 23:18)

This is the feature that makes the site mine: a small bird that lives in the header.

- **Added (20:19 to 20:20, `bd75053`, `4cfff07`, `eaea24f`, `2711661`, `b0f82a0`):** a 16×19 pixel-art parakeet drawn on a `<canvas>`, sitting on a CSS branch next to my name. On desktop it **follows the mouse**. After a few seconds of idle it **flies back and perches** on the branch. On mobile it stays perched. (`2711661` is an empty duplicate commit from the agent's push.)
- **Changed (20:27, `a0c95f2`):** "Slow parakeet movement and animate flapping wings". The bird got slower easing and a trailing offset so it doesn't snap to the cursor. It also got a two-frame wing flap, a tail that moves with each flap, and a small mid-flight flutter.
- **Added (20:27, `92b7e4a`):** colorful pixel flowers along the branch.
- **Changed (23:16 to 23:18, `bf45ba2`, `19cd5ea`, `c69a20c`, my own uploads through the web editor):** I replaced the pixel version with a more detailed bird. The CSS comment calls it a *"Budgie companion and flowering perch"*:
  - The branch is now an inline SVG with leaves and blossoms that sway gently (`blossom-sway`, turned off under reduced motion).
  - The bird is drawn at twice the display resolution "to keep the feather details crisp". It has a long blue-green tail ("a budgie's distinctive silhouette"), nape stripes, a violet cheek patch, and throat spots, and its wings are drawn at an angle.
  - The canvas grew from 64×64 to 240×200.
- **Changed:** `0885f41` renamed "Selected Projects" to just "Projects" and dropped the "links can be added later" note.

That night I also asked GitHub Copilot in VS Code, working in my local copy in `Downloads/Sudip-Portfolio`: *"commit all these files into my github repo. i made a couple changes so upadte and commit all"*. When it asked, I gave it the repo URL. It found that GitHub already had exactly the same files (identical git trees), so it pushed nothing.

### Phase 7: Light/dark theme toggle and skill cards (Oct 9, 11:56)

`b245199` ("Update HTML, CSS, and add theme.js") was committed from my laptop. It applied a patch script, `update_portfolio.py`, that an agent wrote for me. The script is in the repo, and its header says to run it "from your Sudip-Portfolio repository root". It makes these edits and refuses to run if it can't find the anchors it expects:

- **Added:** a **☀ / ☾ theme toggle** button in the nav, plus `js/theme.js`, which flips `data-theme="light"` on `<html>` and remembers the choice in `localStorage` (`portfolio-theme`).
- **Added:** an inline script in `<head>` that applies the saved theme before the stylesheet renders, so the page doesn't flash dark before switching to light.
- **Added:** a full **light palette** (cream background, darker gold, slate blue) that overrides the hard-coded dark colors from the original design.
- **Changed:** skills as cards. Each skill category became a card that lifts on hover, with hover states on the individual tags. The grid drops to two columns at ≤900px and one column at ≤560px.

### Phase 8: The Artifacts page (Oct 18, 22:30 to 23:23)

I extended this site for the course rather than start a new one, following the plan in section 2. What the agent built (`284921c`, `3a9243a`, `9f1dc5d`, `131ff19`, `e6a34f2`):

- **Added:** `artifacts.html`, a standalone page in the existing style. It has a "BUILD LOG · WEEK 1–10" eyebrow, five cards (1 The Portfolio, 2 The Biosphere Realm, 3 AI Inside It, 4 For Someone Else, 5 The Moonshot) with "Not built yet" tags on 3 to 5, and a "Build log" note at the bottom.
- **Added:** an **Artifacts** pill in the nav, before GitHub, on both `index.html` and `resume.html`.
- **Added:** card grid styles: 3, then 2, then 1 column, with a light-mode variant.
- **Added:** `ARTIFACT_LOG.md`, the first version of this log.

Then I edited the page myself in the GitHub web editor the same night:

- **Changed:** `50c26a9` changed "Artifact 01" to "Artifact 1". I cut the agent's wordier intro and descriptions down to one line each, replaced the vague Biosphere text with a real description of the game, and **Removed:** the agent-written reflection and the "Build log" note. I wanted the reflections in my own words.
- **Added:** `342cf05` added the Biosphere Realm live link.
- **Added:** `e9c2fbf` and `a3a0833` ("Fix reflection formatting") wrote my own reflections for Artifacts 1 and 2. I also added repo and live-link slots plus a `___` reflection for 3 to 5 so they were ready to fill in.
- **Changed:** `fd9a3ea` changed my resume title to "President · UWT Tech Startup Company".

The Biosphere Realm itself is covered in `logs/artifact-2-biosphere-realm.md`.

### Phase 9: Artifact 3 card, through a pull request (Oct 25)

After building Mind Map Canvas in Claude Code, I told Claude: *"add this repo as artifact 3 in my portfolio repo, do it as a pr and ill merge (make sure only my name stays on github, for this and future commits/push/merge, i will be the sole author)"*.

- Claude found my local copy was 10 commits behind GitHub and pulled it up to date. It checked that the app was live at `sudipking.github.io/Mind-Map-Canvas/mindmap.html` (the repo root has no `index.html`). **Changed:** it filled in the Artifact 3 card: title "AI Inside It: Mind Map Canvas", a one-line description, repo and "Live app" links, and the "Not built yet" tag removed.
- It pushed the branch `artifact-3-mind-map` (`dffc1ec`), but the GitHub CLI wasn't signed in, so I opened and merged [PR #1](https://github.com/SudipKing/Sudip-Portfolio/pull/1) myself (`90c698c`).
- It left the reflection as `___` because that's mine to write. I then wrote it in the web editor (`6e59a39`).

Mind Map Canvas itself is covered in `logs/artifact-3-mind-map-canvas.md`.

### Phase 10: Artifact 4 card (Oct 31)

I asked Claude Code: *"add the genome repo to artifact 4 on my portfolio"*, and then *"Commit and push"*.

- **Changed:** it filled in the "For Someone Else" card as **Genome Phase Transition**, a research tool I built for Dr. Chris Marriott. It added repo and "Live simulation" links and checked that both return 200.
- **Fixed:** the first push was rejected because GitHub had the PR merge and my reflection edit that my local branch lacked. Claude rebased onto `origin/main` and pushed `8701879` without overwriting either. (`e87332a` on the local `artifact-4-genome` branch is the pre-rebase copy of the same change.)
- **Added:** I wrote the Artifact 4 reflection myself in the web editor (`3ba2277`, Nov 1).

Genome Phase Transition itself is covered in `logs/artifact-4-genome-phase-transition.md`.

### Phase 11: The full log, and link label cleanup (Oct 31 to Nov 1)

- **Changed:** `d463bee` (Oct 31) renamed `ARTIFACT_LOG.md` to `PORTFOLIO_LOG.md`, so the name says which artifact it belongs to, and expanded it from the short Oct 18 note into a full history.
- **Changed:** `bd298cc` (Nov 1, web editor) relabeled two card links: the Biosphere Realm's "Live portfolio ↗" became "Live Game ↗", and Mind Map Canvas's "Live app ↗" became "Live App ↗".

### Phase 12: Artifact 5 card, GameTime (Nov 15)

The Moonshot is a team project, not a solo repo: **GameTime** ([rresnik2/gametime](https://github.com/rresnik2/gametime)), my teammate's swipe-to-discover feed of live gaming streams. My GameTime work (analyzing the repo, bringing The Biosphere Realm in through GameTime PR #5, and everything after) is covered in `logs/artifact-5-gametime.md`. The portfolio side:

- I asked: *"Add this repo as Artifact 5 on my portfolio repo and update the links, reflection and its content"*. **Changed:** Claude filled in the card as **The Moonshot: GameTime** with links to the repo, the live app and my GameTime PR, and drafted the reflection from what I did in the session, for me to edit.
- **Fixed:** Claude noticed that its GameTime commit and PR description carried AI co-author and "Generated with" lines, against my sole-authorship rule. On my *"Yes, remove it"*, it rewrote the commit under my name only and removed the footer.
- On *"push it and open a PR"*, Claude pushed `artifact-5-gametime` (commit `16bd35f`) and opened [PR #2](https://github.com/SudipKing/Sudip-Portfolio/pull/2) with no AI footer. On *"merge and commit the portfolio PR"*, it merged PR #2 (`58670a0`) and checked that the GitHub Pages build finished and the live Artifacts page shows the GameTime card.
- **Removed:** when the session moved into this folder, the app had copied its scratch files in with it (a full `gametime/` working copy and an `npm-ci.log`). Claude kept them out of the commit, and on my *"Delete them"* deleted them.
- `f74bd2b`: on *"update the portfolio log for the Artifact 5 merge"*, Claude logged all of the above in `PORTFOLIO_LOG.md`.

### Phase 13: Dropping the PR link from the GameTime card (Nov 29)

- **Removed:** `be26ca4` (web editor) removed the "My pull request ↗" link from the GameTime card, leaving the repository and live app links. My GameTime PR #5 had been merged on Nov 16, so the card no longer needed to point at it. This commit is on `origin/main` but not yet pulled into my local `main`.

### Phase 14: Per-artifact logs (Dec 6)

I asked Claude: *"can you make 5 separate logs, so each artifact has its own. Then write the entire timeline of what started, how, why, any analysis, what was implemented, anything deleted, new feature, bug fixes and such. And everytime any one of the artifacts gets updated, the log for it does too."*

- **Changed:** on the branch `artifact-logs`, `PORTFOLIO_LOG.md` was moved to `logs/artifact-1-portfolio.md` (this file) and restructured into the shared nine-section layout. Deep detail about the other artifacts moved to their own logs: `logs/artifact-2-biosphere-realm.md`, `logs/artifact-3-mind-map-canvas.md`, `logs/artifact-4-genome-phase-transition.md`, and `logs/artifact-5-gametime.md`. Not yet committed at the time of writing.

### Phase 15: Saving my session history before losing access (Dec 12)

I asked Claude to go through my Claude Code chats and sessions and save everything I said, everything it said and everything it did into a history file in each project's repo, because *"soon i wont have acess to this account and i want to pick it up again from the moment its at rather than starting new."*

Claude converted the saved session transcripts on my PC into Markdown with a script: every prompt and reply in order, every tool call with its input, and each result (long output cut to its start). Images were dropped, and emails, tokens, AWS account IDs and the Supabase project ref were redacted. Each file opens with a "How to pick this up again" section (repo, branch, latest commit, and the prompt to give a new account), a table of the sessions, and where each one ended.

- **Added:** `HISTORY.md` in this repo (`5e70a26`, on `artifact-logs`) with the three sessions run here about the portfolio itself: adding the Genome repo to the Artifact 4 card, building the Mind Map Canvas (Artifact 3), and splitting out the per-artifact logs. My GameTime sessions also ran from this folder, but their history went into the GameTime repo instead.
- **Added (other repos):** the same kind of file in The Biosphere Realm, GameTime, Cat-Cradle, NPC-Manipulation (The Gate at Harrowmere), 3-minutes-to-midnight and underwater_explorer. All except GameTime were pushed to GitHub on Dec 12.
- **Changed:** then I asked to *"merge everything after so its in main"*. The history and log commits went into `main` here through [PR #5](https://github.com/SudipKing/Sudip-Portfolio/pull/5) (`d0ba699`), and Harrowmere's `HISTORY.md` went into its `main` through [SudipKing/The-Gates-At-Harrowmere PR #3](https://github.com/SudipKing/The-Gates-At-Harrowmere/pull/3). The other repos already had it on `main`. GameTime's copy stays on its local `sudip/history` branch.
- **Removed:** the local branch `artifact-4-genome` (Dec 12). Its one commit, `e87332a` from Oct 31, added the Artifact 4 card, which `main` already has. It was never pushed, and merging it would have deleted the newer logs, so Claude deleted only the local branch. `main` wasn't touched.
- **Added (other repos):** `HISTORY.md` for Hex Phase Transition Research ([Genome-Phase-Transition PR #18](https://github.com/SudipKing/Genome-Phase-Transition/pull/18)) and for Simulation-Based-Story, which GitHub now calls The-Chronicle ([SudipKing/The-Chronicle PR #6](https://github.com/SudipKing/The-Chronicle/pull/6)). Both are merged into `main`.

### Phase 16: Personal info out of my public repos (Dec 12)

I switched my git email to GitHub's noreply address and asked that my public repos only hold information about the projects. Claude scanned my 10 project repos for my emails, my Windows username and the AWS IDs.

- **Fixed:** this repo's `HISTORY.md` still had an AWS policy ID, so I redacted it (`9e031b3`). The history script now catches policy IDs and my email name on its own.
- **Analysis:** what's left is my Gmail as the author on past commits in every repo, the `C:\Users\sncha` paths in the `HISTORY.md` files, and the mailto links on `index.html` and `resume.html`. I kept those. The contact links are meant to be there, and rewriting commit history would break old links and clones. Genome's `CLAUDE.md` is fixed in its own PR (Artifact 4 log, Phase 15).

### Phase 17: Eleven projects, no reflections (Dec 30)

I asked Claude to expand the Artifacts page with Bird on the Bike, The Chronicle, The Gates at Harrowmere, underwater_explorer, 3 Minutes Till Midnight and Cat Cradle, and to take the reflections out: *"the only thing needed is the project name, link to the repo and its live, and a short detailed description of each artifact."*

- **Added:** six cards (`74e7954`), each with its repo link, live link and a description Claude wrote from the project's README, or from its code and in-game text where there is no README (Underwater Explorer, 3 Minutes Till Midnight). The page now has eleven.
- **Changed:** The Portfolio's description says more about the site. The intro and page description no longer say "five", and the links line up at the bottom of each card.
- **Removed:** the reflections, the "Artifact 1" to "Artifact 5" labels, and the assignment prefixes in the titles ("AI Inside It", "For Someone Else", "The Moonshot"), so a card is only name, description and links.
- **Fixed:** two unclosed `<div>` tags at the end of the page.
- **Analysis:** all 22 repo and live links returned 200, and the page fit without sideways scrolling at desktop and phone widths.
- **Added:** [PR #8](https://github.com/SudipKing/Sudip-Portfolio/pull/8) into `main`. I had Claude merge it the same night (`03a2e09`), and the live page showed all eleven cards about a minute later.

## 4. Features

| Feature | What it does | Added (date, commit) |
|---|---|---|
| Static single-page site | HTML/CSS/JS with no build step, served by GitHub Pages | Oct 7, `c32de16` |
| Vertical fluid layout | Stacked sections with soft scroll-snap, fixed translucent nav, 900px and 560px breakpoints | Oct 7, `2bae67a` |
| Smooth section scrolling | Nav links scroll to sections, respects `prefers-reduced-motion` | Oct 7, `487dbb7` |
| Printable resume page | `resume.html` with a Print / Save as PDF button | Oct 7, `a6f0853` |
| Photo hero and photo palette | My photo with two info chips; navy and gold palette drawn from it | Oct 7 to Oct 8, `6761d42`, `0413b53`, `78c5c9b` |
| Real resume content | Six experience entries, five projects, rewritten About and Skills | Oct 8, `3e06deb`, `761f541`, `d6426b7` |
| Header budgie | Canvas bird that follows the cursor on desktop, perches on a swaying SVG flowering branch when idle, stays put on mobile | Oct 8, `bd75053` (pixel), `bf45ba2`/`19cd5ea`/`c69a20c` (budgie) |
| Light/dark toggle | ☀ / ☾ button, saved in `localStorage`, applied before first paint | Oct 9, `b245199` |
| Skill cards | Skill categories as hover cards in a responsive grid | Oct 9, `b245199` |
| Artifacts page | `artifacts.html` with five artifact cards, links and my reflections, plus an Artifacts nav pill | Oct 18, `284921c` to `e6a34f2` |
| All five artifact cards filled | Repo and live links for Artifacts 1 to 5 | Oct 18 to Nov 15, `342cf05`, `dffc1ec`, `8701879`, `16bd35f` |
| Project log | `ARTIFACT_LOG.md`, then `PORTFOLIO_LOG.md`, then `logs/artifact-1-portfolio.md` | Oct 18 `e6a34f2`; Oct 31 `d463bee`; Dec 6 (uncommitted) |
| Six more project cards | Bird on the Bike, The Chronicle, The Gates at Harrowmere, Underwater Explorer, 3 Minutes Till Midnight and Cat Cradle, with repo and live links | Dec 30, `74e7954` |

## 5. Bug fixes

| Bug | Cause | Fix | Date / commit |
|---|---|---|---|
| Whole stylesheet missing after the mountain theme | The first theme commit replaced `css/style.css` entirely | Restored base styles and layered the theme on top | Oct 7, `3dc077d` |
| Horizontal scrolling misbehaved on mobile | Sideways panel scrolling applied at every width | Added a mobile check at 900px in `main.js` | Oct 7, `dd39a4a` |
| Profile photo not showing | Placeholder uploads, a misspelled `assests/` folder, and a relative path that didn't resolve on GitHub Pages | Re-uploaded as `sudip.jpg`, pointed to `./assests/sudip.jpg`, added CSS forcing the image to render | Oct 8, `1473a74`, `ed2dbed`, `78c5c9b` |
| Reflection formatting on the Artifacts page | Formatting of my first hand-written reflections (diff only; no stated reason) | Reformatted the reflection paragraphs | Oct 18, `a3a0833` |
| Artifact 4 push rejected | Local branch was behind GitHub (PR #1 merge and my reflection edit) | Rebased onto `origin/main` and pushed without overwriting | Oct 31, `8701879` |
| AI attribution lines on the GameTime commit and PR | Claude's default commit and PR footers, against my sole-authorship rule | Rewrote the commit under my name and removed the footer before the portfolio PR | Nov 15, before `16bd35f` |
| Unclosed tags on the Artifacts page | The grid and wrapper `<div>`s were never closed | Closed both | Dec 30, `74e7954` |

## 6. Removed and abandoned

- **The horizontal side-scrolling layout** (Oct 7, 14:50 to 15:11). Each section was a full-screen panel in a sideways row. It lasted about 20 minutes before I switched to vertical scrolling. The `class="horizontal"` on `<main>` is still there but no longer does anything.
- **The teal "mountain" theme** with stars and ridge silhouettes. It was replaced by the palette from my photo, and the `mountain-bg` markup was removed (some unused `.mountain-bg` and `.ridge` CSS is still in the stylesheet).
- **The "SC" monogram logo** (Oct 7, `589df1c`). Dropped in favor of my full name.
- **The "Right now" at-a-glance card** in the hero (Oct 7). Replaced by my photo and two info chips.
- **A downloadable `assets/resume.pdf`.** Never added. `resume.html` with print-to-PDF replaced it.
- **The GameRank project card** (Oct 8). Removed when real project details went in, because I couldn't describe it properly.
- **The original 16×19 pixel-art parakeet and CSS pixel flowers** (Oct 8). Replaced the same night by the detailed canvas budgie and the SVG flowering branch. The idea stayed; the art style changed.
- **The "Selected Projects" title and the "links can be added later" note** (Oct 8, `0885f41`). Shortened to "Projects".
- **Agent-written reflections and the "Build log" note on the Artifacts page** (Oct 18, `50c26a9`). Deleted in favor of my own reflections.
- **"Artifact 01" numbering** (Oct 18, `50c26a9`). Changed to "Artifact 1".
- **Scratch files copied into the repo folder** (Nov 15): a `gametime/` working copy and `npm-ci.log`, never committed, deleted on my go-ahead.
- **The "My pull request" link on the GameTime card** (Nov 29, `be26ca4`). Dropped once the PR was merged.
- **All reflections, artifact numbers and assignment prefixes on the Artifacts page** (Dec 30, `74e7954`). I only want the name, links and description there. The text is still in the git history.

## 7. Decisions

- **Static HTML/CSS/JS on GitHub Pages.** No framework and no build step, so the agent's output could be pushed and go live as-is.
- **Placeholders that look like placeholders.** In the first draft, missing info was visibly marked with dashed amber links instead of fake content, so I could see what the agent still needed from me.
- **Vertical, fluid scrolling over the horizontal panel layout.** It's more readable, it works on phones, and it's the normal way people browse a portfolio.
- **A palette drawn from my own photo** instead of the generic mountain theme, so the site matches the picture in the hero.
- **A printable `resume.html` instead of a PDF.** One HTML source of truth that can still be saved as a PDF.
- **Keep the misspelled `assests/` folder.** The paths worked, and renaming would have broken them again.
- **Real content only.** I replaced every "[Add …]" line with real experience and project text and dropped projects (GameRank) I couldn't describe properly.
- **A personal touch.** The parakeet/budgie that follows the cursor and perches by my name. I iterated on it until it felt alive: slower movement, flapping, flowers, then a detailed budgie with a swaying SVG branch. It respects reduced motion and stays put on mobile.
- **Light/dark toggle saved in `localStorage`,** applied before the first paint to avoid a flash of the wrong theme.
- **Extend this site for the course** instead of building a separate artifacts site. The Artifacts page reuses the same stylesheet, nav, and theme script.
- **Reflections in my own words.** I deleted the agent's draft reflections and let the agent fill in only titles, descriptions, and links.
- **Sole authorship on GitHub.** From Oct 25 on, I told Claude that only my name goes on commits, pushes, PRs, and merges. No AI co-author lines.
- **Changes as a PR I merge myself** (Artifacts 3 and 5), so I review each change to the live site before it goes up.
- **One log per artifact** (Dec 6). This file covers the portfolio and the Artifacts page; each artifact's own build history lives in its own log in `logs/`.

- **Keep a full session history in each repo (Dec 12).** I'm losing access to this Claude account, so each project carries its own `HISTORY.md` that a new account can read to pick up where I left off. Secrets and personal details are redacted because these repos are on GitHub.
- **The Artifacts page covers more of my projects, not only the five course artifacts (Dec 30).** Each card is just a name, a description and two links.

## 8. Where it stands / next

**Session history:** on 2026-12-12 `HISTORY.md` was committed here and in my other project repos, pushed, and on `main` for all of them except GameTime.

**Live now:** the home page (hero with photo, About, skill cards, six experience entries, five projects, Research, Currently learning, Contact), the light/dark toggle, the budgie in the header, `resume.html`, and `artifacts.html` with eleven projects linked to repos and live sites.

**Artifacts page:** the eleven-project version (`74e7954`) went live on Dec 30 through [PR #8](https://github.com/SudipKing/Sudip-Portfolio/pull/8) (merge `03a2e09`).

**Logs:** on 2026-12-06 the per-artifact logs were split out. `PORTFOLIO_LOG.md` became this file, and Artifacts 2 to 5 each got their own file in `logs/`. The plan is that whenever an artifact is updated, its log is updated too. The `artifact-logs` branch was not yet committed or merged when this was written.

**Still to do:**

- **Pull `be26ca4` locally.** My local `main` is one commit behind `origin/main` (the Nov 29 web-editor change).
- **Stale README.** `README.md` still describes the Oct 7 placeholder workflow (`data-placeholder`, `assets/resume.pdf`), which no longer applies.
- **Leftover patch script.** `update_portfolio.py` is still in the repo. It could be removed now that its changes are applied.
- **Theme toggle on `resume.html`.** The resume page doesn't load `theme.js`, so it ignores the toggle.
- **Commit names.** Local commits show "sudip" instead of "Sudip Chaudhary". GitHub links both to my account, but I may set my full name in git config.
- **Leftover code from abandoned layouts.** The stylesheet still has unused mountain-theme rules (`.mountain-bg`, `.ridge`), and `<main>` still carries the `horizontal` class. Both could be cleaned up.

## 9. Update history

| Date | Change to this log |
|---|---|
| 2026-10-18 | `ARTIFACT_LOG.md` created with the Artifacts page plan (`e6a34f2`) |
| 2026-10-31 | Renamed to `PORTFOLIO_LOG.md` and expanded into a full history (`d463bee`) |
| 2026-11-15 | Logged the Artifact 5 merge, attribution fix and scratch-file cleanup (`f74bd2b`) |
| 2026-12-06 | Split out of `PORTFOLIO_LOG.md` into `logs/artifact-1-portfolio.md`; restructured into the shared nine-section layout; added Nov 1 and Nov 29 web-editor commits (`3ba2277`, `bd298cc`, `be26ca4`); trimmed other artifacts' detail into their own logs |
| 2026-12-12 | Phase 15: `HISTORY.md` session records for this repo and the other projects (`5e70a26`) |
| 2026-12-12 | Phase 15: noted that the history commits were pushed (all except GameTime) |
| 2026-12-12 | Phase 15: history merged into `main` (PR #5) and Harrowmere's PR #3 |
| 2026-12-12 | Phase 15: deleted the local `artifact-4-genome` branch; history files for Hex research (PR #18) and The-Chronicle (PR #6) |
| 2026-12-12 | Phase 16: noreply git email, AWS policy ID redacted from `HISTORY.md` |
| 2026-12-30 | Phase 17: Artifacts page expanded to eleven projects, reflections removed (`74e7954`) |
| 2026-12-30 | Phase 17: PR #8 opened and merged, page live |
