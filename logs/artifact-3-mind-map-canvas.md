# Artifact 3 Log: AI Inside It: Mind Map Canvas

Mind Map Canvas is a brainstorming canvas in a single HTML file. I type a topic, an AI model breaks it into bubbles (sub-ideas) on a draggable, zoomable network, and I click whichever bubble I want to explore next. The AI is meant to guide my thinking, not hand me an answer. The repo is [SudipKing/Mind-Map-Canvas](https://github.com/SudipKing/Mind-Map-Canvas) and the live app is at <https://sudipking.github.io/Mind-Map-Canvas/mindmap.html>. It is Artifact 3, "AI Inside It", for TCSS 490 (Generative AI & Software Development), and it is linked from the Artifacts page of my portfolio.

**Sources.** I rebuilt this log from:

- the repo's git history: three commits, all on `main`, all under my name (`c5ba6f3`, `37b94fe`, `069d20e`), with their diffs,
- `MIND_LOG.md` in the repo, the project log I had Claude write on Oct 31 (I checked its claims against the code and transcripts below),
- the source itself, `mindmap.html` (769 lines),
- the Claude Code session where all of the build happened (Oct 22 to Oct 25). It is stored under my portfolio's transcript folder, not a Mind Map one, because it started in a scratch folder and later moved,
- the Oct 31 Claude Code session where I asked for a log for every artifact,
- my portfolio repo: commit `dffc1ec`, [PR #1](https://github.com/SudipKing/Sudip-Portfolio/pull/1) (`90c698c`), my reflection edit `6e59a39`, and Phase 8 of `logs/artifact-1-portfolio.md`,
- `gh repo view` on Mind-Map-Canvas (creation time, GitHub Pages status). The repo has no pull requests and no issues.

Gaps: all testing during the build used mocked AI responses, so nothing in the sources shows a live call with a real key. I have no record of exactly when or how I moved the repo from the course folder into its own `MindMap/` subfolder (some time between Oct 22 and Oct 25), or when GitHub Pages was turned on (it was serving by Oct 25).

**Last updated:** 2026-12-06 (through commit `069d20e` on `main`)

---

## 1. Origin: what started it and why

The prompt for this artifact was "AI Inside It": build something with an AI model working inside it. I wanted to use that to fix something that bothers me about AI brainstorming. My reflection on the portfolio card puts it this way: *"While you can ask any Ai to help brainstorm, it gives you alternatives or a design itself."* You end up taking the AI's idea instead of reaching your own.

A mind map fits what I wanted. The AI only adds bubbles around whatever I point it at. It never gives a conclusion, and I steer by choosing which bubble to expand. In my reflection: it *"breaksdown everyhting without blatantl telling what you should make"* and stays a guide the whole time.

## 2. Planning and analysis

**My spec (Oct 22).** I wrote the spec myself before opening Claude Code and pasted it in as the first prompt of the session. It asked for *"a standalone, high-interactivity visual brainstorming canvas app"* in *"a single HTML file using Tailwind CSS and the Vis.js (or Cytoscape.js) network library via CDN"*, with five features:

1. A fullscreen, draggable, zoomable network canvas.
2. A settings gear to save my Anthropic API key to localStorage.
3. A floating text box at the bottom. Typing a topic calls Claude (`claude-3-5-sonnet`) and tells it to return *"a strict JSON array of nodes and edges"*.
4. Parse that JSON and animate new bubbles and connecting lines onto the canvas.
5. Clicking a node highlights it and points the text box at that node for deeper exploration.

I closed with: *"Provide the complete, production-ready code in a single file so I can save it as 'mindmap.html' and use it forever."*

**Why I scoped it that way** (from `MIND_LOG.md`):

- One file, no build step, no server, so I can double-click it and it works.
- Bring-your-own key in localStorage, because with no backend there is nowhere else to keep a key.
- Structured output (nodes and edges), not prose. The AI's job is to produce structure the canvas can draw, not paragraphs of advice. That is the "guide, not answer" idea built into the data format.
- Click to go deeper, so I decide which branches get explored.

**Claude's plan.** Claude planned two steps, "Write mindmap.html" and "Load it in browser and check for errors", and wrote the whole file in one pass. For the Oct 25 change, its plan was: add a provider picker, add the OpenAI, Gemini, Grok and custom request paths, test each provider with mocked responses, then commit.

**Testing approach.** There is no automated test suite. Both times, Claude served the page locally and drove it in a browser with a fake `fetch` standing in for the AI provider, so every flow could be exercised without spending a real key. Claude said plainly each time that no live calls were made.

## 3. Timeline

### Phase 1: First build (Oct 22, about 10:18 to 10:24 PM)

The session started in a scratch folder with my spec as the first message. Claude wrote `mindmap.html` in one pass and went beyond the spec in several places.

- **Added:** a fullscreen canvas on vis-network 9.1.9 with the Tailwind CDN. Bubbles repel and settle with physics, new bubbles grow out from their parent, and each top-level branch gets its own color from a 10-color palette.
- **Added:** structured output through a forced tool call. Instead of asking for raw JSON text, Claude defined an `add_ideas` tool with a JSON schema and forced the model to call it (`tool_choice`). The app validates each reply, drops duplicate ideas, and links any idea that comes back unconnected to the bubble being explored.
- **Added:** focus mode for my feature 5. Clicking a bubble highlights it and fades unrelated ones, a label above the text box shows the target, and a side card shows its description with **Expand** and **Delete branch** buttons. Enter expands it, or I can type a direction first (for example "focus on costs"). Double-click expands straight away.
- **Added:** the prompt design. An expansion sends the focused node, its description, its neighbors, my optional direction, and the list of existing nodes, and asks for N "new, specific, non-duplicate sub-ideas" plus cross-links only "where genuinely relevant". The system prompt calls the model "a creative brainstorming partner that builds mind maps".
- **Added (not in my spec):** an "Ideas per request" slider (3 to 12, default 6), autosave of the map to localStorage, Export/Import JSON, Save PNG, Clear canvas, a "Forget key" button, and shortcuts (`F` fit, `/` focus the input, `Esc` deselect).
- **Changed:** the model. `claude-3-5-sonnet` had been retired, so Claude defaulted to `claude-sonnet-5-5` and made the model editable in Settings.
- **Analysis:** Claude pointed out that a key in localStorage can be read by anyone using that browser profile, and suggested a key with a spending limit. That warning is in the settings panel.

**Testing and fixes (about 10:20 to 10:24 PM).** Claude ran a mocked session ("Urban Gardening", then expanding "Rooftop Farms") and fixed what it found before handing the file back:

- **Fixed:** orphaned ideas got the wrong color and depth. They were attached to the anchor before depth and color were worked out. Claude rewrote this to walk out from the anchor first and then attach anything it couldn't reach.
- **Fixed:** new bubbles faded out after an expansion because they were dimmed along with everything else. `dimOthers()` now takes the new ids and keeps them highlighted.
- **Fixed:** saving depended on the grow-in animation. In the hidden test pane `requestAnimationFrame` never ran, so the map never saved. Claude called this a test-environment quirk but a real weakness, so saving now happens right after the merge, and the animation is skipped when the tab is hidden.

### Phase 2: Own repo, under my name only (Oct 22, about 10:33 to 10:39 PM)

The GitHub repo `SudipKing/Mind-Map-Canvas` already existed (GitHub records its creation at 10:30 PM). I asked: *"commit - https://github.com/SudipKing/Mind-Map-Canvas.git. Could you make it not say built my me and you? Like on git dont add urself as an author. only my name should be on it... create and move to a folder for this called Mind Map"*.

- **Analysis / decision:** sole authorship. Claude saved this as a lasting preference: no `Co-Authored-By: Claude` or "Generated with Claude Code" lines on my commits or PRs. Every commit since has followed it.
- **Removed (abandoned):** a `Documents\Mind Map` folder. On my *"Put the Mind Map folder in my Documents folder."* Claude created it, but the folder-trust prompt was declined, so the session couldn't move there and the folder was left empty. The session moved to my `490_Generative AI and Software Development` course folder instead.
- That course folder also held my Unit 1 reflection files, so Claude started a git repo there and added only `mindmap.html`, leaving the reflections untracked.
- **Added:** commit `c5ba6f3` (10:39 PM), "Add Mind Map Canvas: AI brainstorming canvas powered by Claude", 609 lines, pushed to `main`.

Between Oct 22 and Oct 25 I moved the project into its own `MindMap/` subfolder, where it lives now.

### Phase 3: Any AI provider, not just Claude (Oct 25, about 8:43 to 8:48 PM)

I asked: *"make it possible to use any AI api key, like gemini, openai, grok instead of just claude"*. I didn't want the tool tied to one company or to people who happen to have an Anthropic key.

- **Added:** a provider picker in Settings: Claude (Anthropic), OpenAI (GPT), Google Gemini, xAI Grok, and "Other (OpenAI-compatible URL)". Other covers services like OpenRouter, Groq, DeepSeek and Mistral, or Ollama and LM Studio running locally. It takes a base URL, and the key is optional for local servers.
- **Changed:** request handling. Each provider maps to one of three request formats (`anthropic`, `gemini`, `openai`), so Grok and Other reuse the OpenAI chat-completions path. The same `add_ideas` schema is sent as a forced tool or function call in each format.
- **Added:** a plain-text fallback. If a model answers in text instead of calling the tool, `extractJSON()` pulls the JSON object out of the reply.
- **Added:** keys and models saved per provider (`mindmap.key.<provider>`, `mindmap.model.<provider>`). Switching to Gemini doesn't erase the Claude key, and unsaved edits survive switching back and forth in the panel.
- **Added:** a "Load list" button that asks the provider which models the key can use. Defaults: `claude-sonnet-5-5`, `gpt-5`, `gemini-2.5-flash`, `grok-4`.
- **Added:** migration. A key and model saved by the first version (`mindmap.apiKey`, `mindmap.model`) carry over automatically.
- **Added:** the top bar shows the active provider and model. Provider errors (for example "Incorrect API key provided") show under the text box, and a blocked browser request shows a "Couldn't reach ... (CORS)" message instead of failing silently.
- **Fixed:** the settings panel didn't scroll on short screens, and the model loader said "1 models found".
- **Analysis:** with mocked responses, all five options built a map and sent the right URL, key header, and model. Claude was clear that it made no live calls and couldn't confirm that every provider (xAI in particular) accepts requests straight from a browser.

I then asked: *"Commit and push the multi-provider change to Mind-Map-Canvas with only my name on it."* That became commit `37b94fe` (8:47 PM), "Support OpenAI, Gemini, Grok, and OpenAI-compatible providers", 206 insertions and 46 deletions in `mindmap.html`.

### Phase 4: Into the portfolio as Artifact 3 (Oct 25, about 9:23 to 9:36 PM)

In the same session I asked: *"add this repo as artifact 3 in my portfolio repo, do it as a pr and ill merge (make sure only my name stays on github, for this and future commits/push/merge, i will be the sole author)"*.

- Claude found my local portfolio copy was 10 commits behind GitHub and brought it up to date first. It checked that the live app loads at `.../Mind-Map-Canvas/mindmap.html` (the repo root 404s because there is no `index.html`).
- **Changed:** the Artifact 3 card in `artifacts.html`: title "AI Inside It: Mind Map Canvas", a one-line description that names the supported providers, repo and "Live App" links, and the "Not built yet" tag removed. Claude left the reflection as `___` for me.
- Claude pushed branch `artifact-3-mind-map` (`dffc1ec`, 9:25 PM). The GitHub CLI wasn't signed in, so I opened and merged [PR #1](https://github.com/SudipKing/Sudip-Portfolio/pull/1) myself (`90c698c`, 9:26 PM).
- I wrote the reflection myself in GitHub's web editor (`6e59a39`, 9:36 PM).

### Phase 5: Project log (Oct 31)

The course asked for a log of plans and changes in each artifact's repo. In one Claude Code session I asked for logs across my artifacts, including *"artifact 3 which is mind map so mind log.md"*, written in first person from my prompts, and to *"make subagents to work on each repo thn commit all"*. A subagent wrote `MIND_LOG.md` from the Oct 22 to Oct 25 transcript, and after I said *"Yes, push all"*, it went in as commit `069d20e` (11:26 PM), "Add project log of plans, prompts, and changes".

### Phase 6: This log (Dec 6)

This file was written as one of five per-artifact logs in the portfolio repo's `logs/` folder. It builds on `MIND_LOG.md`, which stays in the Mind-Map-Canvas repo unchanged.

## 4. Features

| Feature | What it does | Added (date, commit) |
|---|---|---|
| Network canvas | Fullscreen, draggable, zoomable vis-network canvas. Bubbles repel and settle with physics. | Oct 22, `c5ba6f3` |
| Grow-in animation and branch colors | New bubbles grow out from their parent; each top-level branch gets a color from a 10-color palette. Animation is skipped when the tab is hidden. | Oct 22, `c5ba6f3` |
| Topic input | Floating text box: type a topic to create a central node plus sub-ideas. | Oct 22, `c5ba6f3` |
| Forced `add_ideas` tool call | The model must return nodes and edges through a schema-checked tool. Replies are validated, de-duplicated, and unconnected ideas are linked to the focused bubble. | Oct 22, `c5ba6f3` |
| Focus and expand | Click to highlight a bubble and fade the rest; side card with description, **Expand** and **Delete branch**; optional typed direction; double-click to expand. | Oct 22, `c5ba6f3` |
| Ideas per request | Slider from 3 to 12 (default 6). | Oct 22, `c5ba6f3` |
| Autosave | Map saved to localStorage after each change and reloaded on open. | Oct 22, `c5ba6f3` |
| Export / Import / Save PNG / Clear | Save or load the map as JSON, save the canvas as `mindmap.png`, or wipe it. | Oct 22, `c5ba6f3` |
| Key handling | Key stored in localStorage, hidden by default, "Forget key" button, and a warning about browser-profile access. | Oct 22, `c5ba6f3` |
| Keyboard shortcuts | `F` fit view, `/` focus input, `Esc` deselect. | Oct 22, `c5ba6f3` |
| Editable model | Model name editable in Settings (default `claude-sonnet-5-5`). | Oct 22, `c5ba6f3` |
| Provider picker | Claude, OpenAI, Gemini, Grok, or any OpenAI-compatible base URL (key optional for local servers). | Oct 25, `37b94fe` |
| Per-provider keys and models | Each provider keeps its own key and model; switching doesn't erase the others. | Oct 25, `37b94fe` |
| Load list | Fetches the models the key can use. | Oct 25, `37b94fe` |
| Plain-text JSON fallback | `extractJSON()` recovers the JSON if a model answers in text instead of calling the tool. | Oct 25, `37b94fe` |
| Settings migration | Carries over a Claude key and model saved by the first version. | Oct 25, `37b94fe` |
| Provider status and errors | Top bar shows provider and model; provider errors and CORS blocks are shown under the text box. | Oct 25, `37b94fe` |

## 5. Bug fixes

| Bug | Cause | Fix | Date / commit |
|---|---|---|---|
| Orphaned ideas came out with the wrong color and depth | They were attached to the anchor before depth and color were computed | Walk out from the anchor first, then attach anything unreachable | Oct 22, fixed before `c5ba6f3` |
| New bubbles faded after an expansion | `dimOthers()` dimmed everything except the focused bubble | `dimOthers()` takes the new ids and keeps them highlighted | Oct 22, fixed before `c5ba6f3` |
| Map didn't save when the tab was hidden | Saving ran inside the `requestAnimationFrame` animation, which doesn't run in a hidden tab | Save right after the merge; skip the animation when the tab is hidden | Oct 22, fixed before `c5ba6f3` |
| Settings panel cut off on short screens | Panel didn't scroll | Made the panel scrollable | Oct 25, `37b94fe` |
| "1 models found" | No singular case in the message | "1 model found" | Oct 25, `37b94fe` |

All five were found by Claude in mocked browser tests during the build, not by users.

## 6. Removed and abandoned

- **`claude-3-5-sonnet`** (Oct 22). In my spec, but retired. Replaced by `claude-sonnet-5-5` plus an editable model field, and later "Load list".
- **Raw "strict JSON array" text** (Oct 22). Replaced by the forced `add_ideas` tool call. Text parsing only survives as the fallback added on Oct 25.
- **Cytoscape.js** (Oct 22). Allowed by my spec, never used; Claude chose vis-network for its built-in physics.
- **The `Documents\Mind Map` folder** (Oct 22). Created on request but never used, because the folder-trust prompt was declined. It was left empty.
- **Claude-only support** (Oct 25). The first version needed an Anthropic key; three days later the provider picker replaced that.

## 7. Decisions

- **One `mindmap.html` loading libraries from CDNs.** I wanted to double-click it and use it "forever" with no install, build, or server. The cost is that it needs internet for Tailwind and vis-network, which it needs anyway for the AI calls.
- **vis-network over Cytoscape.js.** Claude's pick; its physics gives the drifting bubble layout.
- **Structure through a forced tool call.** The AI breaks a topic into bubbles and links the canvas can draw; it doesn't hand me a conclusion. Forcing the tool call is more reliable than asking for JSON text.
- **I choose what to expand, with an optional direction.** This keeps me in charge of where the thinking goes, which is the point of the project.
- **Bring-your-own key in localStorage, with a visible warning.** No backend to run or pay for. The risk (anyone with the browser profile can read the key) is stated in Settings.
- **Three request formats for five providers.** Claude, Gemini, and the OpenAI format cover OpenAI, Grok, and any compatible endpoint without five separate code paths.
- **Mocked tests instead of live calls.** Every flow could be checked without spending a key. The trade-off is that a real call is the first live test.
- **Sole authorship, and only `mindmap.html` in the repo.** My name only on every commit, and my unrelated coursework files stay out.
- **Portfolio change as a PR I merge myself.** I review the card before it goes live, and I write the reflection.

## 8. Where it stands / next

**Now:** three commits on `main`. The app works with Claude, OpenAI, Gemini, Grok, or any OpenAI-compatible endpoint, is served by GitHub Pages at `/mindmap.html`, and is linked from my portfolio as Artifact 3 with my own reflection. The repo has no open PRs or issues.

**Not yet verified:** every test so far used mocked responses. Live calls with real keys, especially xAI and its browser CORS policy, still need checking.

**Possible next steps** (from `MIND_LOG.md`):

- Make the "guide, not answer" goal more explicit in the system prompt, nudging the AI toward questions and sub-topics rather than recommendations.
- Let me edit and rename bubbles by hand, so my own conclusions live on the map too.
- Bundle the libraries locally so the page works offline apart from the AI calls.
- Small cleanups: the repo root URL (the GitHub homepage link) 404s because there is no `index.html`; a redirect to `mindmap.html` would fix it. `MIND_LOG.md` still says "2 commits on `main`", which was true before the log itself was committed.

## 9. Update history

| Date | Change to this log |
|---|---|
| 2026-12-06 | Log created as one of five per-artifact logs |
