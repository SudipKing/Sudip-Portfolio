# Artifact 5 Log: The Moonshot: GameTime

GameTime is a vertical, swipe-to-discover feed of live gaming streams: one Expo (React Native) codebase for iOS, Android and web, with Supabase for the database, auth and Realtime. It is a two-person team project. My teammate Reece (GitHub `rresnik2`) owns the repo, [rresnik2/gametime](https://github.com/rresnik2/gametime), leads the project and builds the app. I build the original browser games and the streaming backend. The web app is live at <https://gametime-gold.vercel.app/>, and our first original game, Ringward, is live at <https://ringward-umber.vercel.app>. It fills the Artifact 5 slot ("The Moonshot") on my portfolio's Artifacts page.

**Sources.** I rebuilt this log from:

- the repo's git history and GitHub's PR and issue lists (`gh pr list`, `gh issue list`, read-only), including who opened, reviewed and merged each PR,
- the decision records in `docs/decisions/` (001 to 019 on `main`), `PHASE_1_PLAN.md` and the README,
- my Claude Code session transcripts from Nov 15 to Dec 6 (my prompts and Claude's end-of-session summaries),
- Phase 11 of my portfolio log (`logs/artifact-1-portfolio.md`) for the portfolio card.

Gaps: I have no transcript for the session that opened [#116](https://github.com/rresnik2/gametime/pull/116) and [#117](https://github.com/rresnik2/gametime/pull/117) on Nov 26, so that part comes from the PR descriptions only. I don't have Reece's own prompts or sessions, so his work is described from his commits, PRs and decision records. I have no source saying whether the Dec 4 gate demo took place or how it went. GitHub dates are UTC; I converted them to Pacific time, so a few PRs show a day later on GitHub than here.

**Last updated:** 2026-12-14 (no-IVS demo running with both replays live; IVS still pending)

---

## 1. Origin: what started it and why

GameTime is Reece's project. He wrote the product plan (`GameTime — Product Plan.pdf`, Nov 15) and set up the repo the same day: the Expo skeleton, design tokens and CI (`e46a11f`), then Supabase schema v1 with row-level security tests (`4ee2830`). The plan sets four class phases: (1) plan and design, (2) watch the feed, (3) go live and chat, (4) polish and demo. It also calls for one original browser game that streamers can play and stream inside the app.

I joined with push access the same night. I had already built a browser game, The Biosphere Realm (my Artifact 2), so my first idea was to use it to test how the live and game features might work. I told Claude: *"could you push my game The Biospshere Realm, to test how the live feature or the game feauture might work"*. That became my first PR, [#5](https://github.com/rresnik2/gametime/pull/5). I picked GameTime as my Moonshot because it is the largest, most ambitious thing I'm part of: a real multi-platform product with live video, a database, two people and a real review process.

## 2. Planning and analysis

Most of the planning was Reece's, written as decision records and a phase plan. The parts that shaped my work:

- **Phase 1 plan (Reece, Nov 15).** The goal for weeks 1–2 is that nobody is blocked on a decision, a design or setup, and that the riskiest path (OBS → video service → playback in the app on iOS, Android and web) is proven end to end. The gate demo was set for Fri Nov 27 and later moved to **Fri Dec 4** (Reece, Nov 30).
- **Backlog (Reece, Nov 16, [#7](https://github.com/rresnik2/gametime/pull/7)).** 90 tickets for Phases 2–4 in `docs/backlog.md`, filed as issues #9–#90 and #93–#94, plus six game-networking tickets #102–#107 on Nov 17 (decision 010).
- **Game concept scoring (Reece, decision 009, Nov 16–17).** My Biosphere Realm (PR #5) was weighed against three new concepts on eight criteria out of 40. Ringward scored 37; Biosphere scored 24 as is and 25 in a streaming mode, and failed "readable on a phone stream" and "clear on swipe-in". Reece picked **Ringward re-themed as "shooting fish in a barrel"**: a goldfish turns a shield to block cannonballs, and viewers fire the cannonballs.
- **D1 streaming spike (decision 001).** Reece did the playback half on Nov 17 ([#113](https://github.com/rresnik2/gametime/pull/113)): `expo-video` plays live HLS on the iOS Simulator and in Chrome, `hls.js` covers browsers without native HLS, first frame around 0.7–1.6 s on web. His cost estimate favored Amazon IVS. The ingest half (an IVS channel, OBS ingest, start/end events, latency, Android) is mine.
- **Team split (Reece, decision 015, Nov 22).** Reece builds the app (feed, playback, auth, profiles, chat, Go Live screens, design, QA, demo). I build the original game and everything that happens when someone goes live (provider and ingest, webhooks, viewer counts, OBS settings and guide, the game's sessions and Realtime policies). By folder: he owns `src/`, I own `games/` and `supabase/functions/`. The backlog split 59 issues (100 points) to him and 31 (53 points) to me. Each side's changes go through a PR the other reviews.
- **My own priority rankings.** On Nov 28 and Dec 2 I asked Claude to rank my assigned issues: *"rank all these issues on the order to work on... consider how many issues its unblocks"*. The Dec 2 analysis counted every open issue downstream of each one through the "Depends on" fields. It found that my top priority wasn't any of my 35 issues but the D1 spike: the gate demo depended on it, and it blocked 6 of my issues and 21 downstream issues, 8 of them Reece's. After D1, #59 (the create-ingest Edge Function) unblocked the most (21).
- **Scope changes (Reece).** Decision 016 (Nov 29) moved seven tickets to Phase 3, including my online duo (#105). Decisions 017 and 018 (Nov 30) put The Biosphere Realm back into the MVP alongside Ringward, with networked viewer "omens", which added six tickets (#127–#132), five of them mine.

## 3. Timeline

### Phase 1: Repo setup and my first PR (Nov 15–16)

**Reece:** the Expo skeleton and CI (`e46a11f`), Supabase schema, seed and RLS tests (`4ee2830`), then four PRs that evening: Vercel preview deploys ([#1](https://github.com/rresnik2/gametime/pull/1)), EAS build profiles ([#2](https://github.com/rresnik2/gametime/pull/2)), the hosted Supabase project ([#3](https://github.com/rresnik2/gametime/pull/3)) and handover notes for agents and teammates ([#4](https://github.com/rresnik2/gametime/pull/4)).

**Me:** I asked Claude to *"analyze everything in this repo and tell me about it"*, then to push The Biosphere Realm as a test game.

- **Added:** [#5](https://github.com/rresnik2/gametime/pull/5), "Add The Biosphere Realm as a candidate original game" (`946a974`). Claude copied the playable game into `games/the-biosphere-realm/`, added a local test-data row, had the linter skip `games/`, and updated the handover notes. All four CI checks passed, and Reece merged it on Nov 16.
- **Changed:** the first commit and PR description carried Claude co-author and "Generated with" lines. On *"Yes, remove it"*, Claude rewrote the commit under my name only and force-pushed with a lease. Since then every GameTime commit and PR goes out under my name only.
- **Added (portfolio):** the same night I added GameTime as Artifact 5 on my portfolio ([Sudip-Portfolio PR #2](https://github.com/SudipKing/Sudip-Portfolio/pull/2), `16bd35f`, merged as `58670a0`).

### Phase 2: Reece's design sprint and the game pick (Nov 16–17)

All of this was Reece's work:

- **Added:** the GameTime mark, app icons and splash ([#6](https://github.com/rresnik2/gametime/pull/6)), the Phases 2–4 backlog and issue-filing script ([#7](https://github.com/rresnik2/gametime/pull/7)), low-fidelity wireframes for every MVP screen ([#91](https://github.com/rresnik2/gametime/pull/91)).
- **Analysis:** game concepts, the Ringward design and a greybox with viewer raids and duo ([#8](https://github.com/rresnik2/gametime/pull/8)), mockups of the top three concepts ([#98](https://github.com/rresnik2/gametime/pull/98)), and decision 009 picking Ringward as fish in a barrel ([#108](https://github.com/rresnik2/gametime/pull/108), [#109](https://github.com/rresnik2/gametime/pull/109)).
- **Changed:** vertical feed with landscape streams rotating when joined (decision 011, [#92](https://github.com/rresnik2/gametime/pull/92)); the game may be quick or long-form, replacing the 1–3 minute round limit (decision 012, [#96](https://github.com/rresnik2/gametime/pull/96)); game networking tickets (decision 010, [#100](https://github.com/rresnik2/gametime/pull/100)).
- **Added:** Jev (TypeSafe) as a dev-time judgment tool and CI failure triage (decision 013, [#99](https://github.com/rresnik2/gametime/pull/99), [#101](https://github.com/rresnik2/gametime/pull/101)).
- **Analysis:** D1 playback spike and cost estimate ([#113](https://github.com/rresnik2/gametime/pull/113)).

### Phase 3: A shared session engine (Nov 22)

My Biosphere Realm lost the game pick, but I still wanted both games, and any future game, to follow the same rules for who can act. I asked Claude: *"Can you come up with a framework and engin, with rules that can be reused for each game. I'd like there to be an optional role or host, players, viewers, and AI's... run a test by applying it to the Biosphere Realm."* I reviewed it locally first, then said *"push it"*.

- **Added:** [#114](https://github.com/rresnik2/gametime/pull/114) (`a0cbc88`): `games/engine/gametime-engine.js` with four roles (optional host, players, viewers, AIs) and twelve house rules: actions applied between simulation steps, every action checked twice, refusals as plain sentences, one viewer budget that doesn't grow with the audience, choices instead of free text, signed-out viewers watch only, host safety controls, AIs under the same rules as people, a one-line status for swipe-ins, and a log. Each game supplies a small adapter.
- **Analysis:** applied to The Biosphere Realm as the test. Players and AIs rule kingdoms, viewers send omens, the host holds the controls, and a `?session` demo mode simulates people. 31 tests ran in a new CI job; 5 viewers and 500 viewers produced the same 12 omens; in a 10-year AI run every AI move was accepted.
- Because the repo froze scope at the MVP, Claude wrote it up as decision 014 marked **Proposed** for Reece to decide. Reece's answer on Nov 30 was "maybe", and it is still Proposed.
- **Reece**, same day: decision 015, the team-of-two split ([#115](https://github.com/rresnik2/gametime/pull/115)).

### Phase 4: Ringward deploy, CI and core loop (Nov 26–28)

- **Added:** [#116](https://github.com/rresnik2/gametime/pull/116), a standalone Vercel config for Ringward, and [#117](https://github.com/rresnik2/gametime/pull/117), CI that publishes the Ringward build and docs for Vercel previews. Both opened Nov 26 (no transcript survives) and merged Nov 28.
- **Fixed:** #117 had been stacked on #116's branch, and its base was never switched to `main`, so it merged into `chore/ringward-vercel` instead of `main`. Claude caught this on Nov 28. A direct PR ([#118](https://github.com/rresnik2/gametime/pull/118)) had conflicts because `main` held the squashed version of #116, so it was closed and replaced by [#119](https://github.com/rresnik2/gametime/pull/119), which applied only #117's commit onto `main` (`3c34fbf`).
- **Fixed / Added:** [#120](https://github.com/rresnik2/gametime/pull/120), Ringward core loop (`caf4a77`) for issue [#28](https://github.com/rresnik2/gametime/issues/28). Most of the loop already existed in Reece's greybox, so the work was the 60 fps target. On my laptop at 1080p it ran at 55–57 fps. Testing one effect at a time found the cause: a full-screen `multiply` fill for the old-film sepia wash on every frame. Moving the wash to a CSS layer over the canvas gave a steady 60 fps for solo, duo and FRENZY! with 20 simulated viewers. It also added an fps meter (`F` or `?fps`) and a raid win card that says how many throwers you beat.

### Phase 5: Game sessions, OBS guide, and reviewing Reece's PRs (Nov 29–Dec 1)

I said *"start on the next issue"*. Claude took [#102](https://github.com/rresnik2/gametime/issues/102) itself and handed [#68](https://github.com/rresnik2/gametime/issues/68), a docs-only task with no shared files, to a subagent.

- **Added:** [#123](https://github.com/rresnik2/gametime/pull/123) (`0aef789`): a `game_sessions` table (one row per Ringward stream) and Realtime channel policies. On `ringward:<stream_id>`, signed-in users receive while live and only the streamer sends. `ringward-duo:<stream_id>` is limited to the streamer and their partner. 26 database tests. Docker can't run on my PC (virtualization is off in firmware), so the generated types were written by hand and CI was the first place the tests ran.
- **Fixed:** the first CI run failed on a typo in the test fixtures, not the migration (`6ee4f59`). Auto-fix watched the PR after that.
- **Added:** [#124](https://github.com/rresnik2/gametime/pull/124) (`ea48a11`): `docs/obs-setup.md` with OBS settings (1280×720, 2,500 Kbps, 2 s keyframes), seven steps of in-app guide copy for Reece's Go Live screen, error copy, eight values marked as waiting on D1, and six questions for Reece.
- On Nov 30 I asked which of the eight open PRs needed merging first. I reviewed, approved and merged Reece's [#122](https://github.com/rresnik2/gametime/pull/122) (sign-up, log-in, session), [#125](https://github.com/rresnik2/gametime/pull/125) (Ringward production URL), [#133](https://github.com/rresnik2/gametime/pull/133) (Terms of Service and Community Guidelines), [#126](https://github.com/rresnik2/gametime/pull/126) (decisions 017 and the Dec 4 gate), [#134](https://github.com/rresnik2/gametime/pull/134) (decision 019, the AWS account) and [#121](https://github.com/rresnik2/gametime/pull/121) (one required approval, auto-delete merged branches, the stacked-PR pitfall). Claude rebased the ones that conflicted. Reece merged my #123 and #124 that night.
- **Reece**, same days: decision 016 (Phase 2 scope cut), decisions 017 and 018 (Biosphere back in the MVP with viewer omens), decision 019 (a separate AWS member account, `gametime-streaming`, in us-west-2, with IAM Identity Center sign-in).

### Phase 6: Closing issues properly and a batch of game PRs (Dec 2)

- I merged Reece's [#135](https://github.com/rresnik2/gametime/pull/135), which recorded pushing my game-sessions migration to the hosted database, closing [#102](https://github.com/rresnik2/gametime/issues/102).
- **Analysis:** the issue ranking described in section 2, with D1 at the top.
- **Changed:** I asked Claude to close #27, #28 and #36. It closed them by hand while some checklist items were still open. I pushed back: *"make sure to do a pr to close each issue? U are doing/fixing the issue right rather than close and forget?"* Claude reopened them and opened [#136](https://github.com/rresnik2/gametime/pull/136) (#27), [#137](https://github.com/rresnik2/gametime/pull/137) (#28, waiting on a 60 fps check on the OBS capture machine) and [#138](https://github.com/rresnik2/gametime/pull/138) (#36, waiting on confirming the Supabase variables in Vercel). Since then issues only close through a PR with "Closes #N".
- Then I said: *"start working on #29 round flow, also have subagents start working on the low priority issues"*. Claude did #29, subagents did the others, and Claude checked each PR's CI and diff itself:
  - **Added:** [#142](https://github.com/rresnik2/gametime/pull/142), round flow for [#29](https://github.com/rresnik2/gametime/issues/29): a session best score with "NEW BEST!", R to restart at once, and the controls on the title card. **Changed:** the best score used to be saved in the browser, which broke the ticket's "no saves" rule, so it now lasts for the session only; the PR asks Reece to confirm.
  - **Added:** [#139](https://github.com/rresnik2/gametime/pull/139), a deployable static build of The Biosphere Realm for its own Vercel project (#130).
  - **Added:** [#140](https://github.com/rresnik2/gametime/pull/140), the production games list and `games.play_url` (#58). It flagged that the other nine games are placeholders, two colors clash, and there's no cover art yet.
  - **Added:** [#141](https://github.com/rresnik2/gametime/pull/141), Biosphere session switches and Realtime channel policies (#128).
- In the evening, *"start on the next issuses and minor ones"*:
  - **Added:** [#143](https://github.com/rresnik2/gametime/pull/143), Ringward host sign-in and stream channel (#103): press H, sign in, and the game finds your stream, creates or reuses its `game_sessions` row and joins the channel, retrying from 1 s to 30 s if the connection drops.
  - **Fixed:** on #143, adding the Supabase library on Windows made npm drop Linux-only optional packages from the lockfile, which broke CI's install (`8ac934e`). Also on #143, the host panel's sign-in form still showed when it should have been hidden, because a CSS rule overrode the hide (`b3bf809`).
  - **Added:** [#144](https://github.com/rresnik2/gametime/pull/144), Ringward sound (#64): every sound synthesized in code (cannon thump, shield clang, BONK, win fanfare, slide whistle, a ragtime loop that speeds up in FRENZY!), a limiter so bursts can't clip in OBS, and mute and volume keys.
  - **Added:** [#145](https://github.com/rresnik2/gametime/pull/145), viewer raids on the host (#104): launches checked against the round state, a 4 s cooldown and a queue of 8, with a Viewer raids switch in the host panel.
  - **Added:** [#146](https://github.com/rresnik2/gametime/pull/146), online duo partner (#105): invite links in a locked table, partner input at about 30 Hz and host state at about 20 Hz, under 1 KB per update, and a round won under 75 ms of simulated delay each way. Kept as a draft after Reece's decision 021 (merged Dec 4) parked online duo and moved sound into Phase 2.
- Claude then posted a summary of all 11 open PRs on [#142](https://github.com/rresnik2/gametime/pull/142), tagging Reece, with merge order and what each needed first. Reece reviewed the batch on Dec 3 and requested changes on #137, #138, #140, #143 and #145.

### Phase 7: The D1 streaming spike (Dec 2–6)

This is my part of the Phase 1 gate: prove that OBS can push video into a provider and that start/end events come back.

- **Dec 2.** *"start on the D1 streaming spike"*. Claude installed the AWS CLI and OBS Studio and started the AWS SSO sign-in in a terminal tab. I didn't have the access portal URL handy and had to leave (*"i have to leave, well resume tis later"*), so it paused at the sign-in with nothing created in AWS.
- **Dec 4 (gate demo day).** Two fresh sign-in attempts. The browser step worked, but AWS reported no accounts available to me, so the problem was access on Reece's side. Claude drafted a message for me to send him. I don't have a record of the gate demo itself.
- **Dec 6, morning.** After Reece said he'd fixed the access, the sign-in worked and the `gametime` CLI profile was saved, set to us-west-2. Then every IVS, EventBridge and CloudWatch Logs call in us-west-2 failed with an explicit deny from an organization service control policy. I asked why Claude was testing in another region; it had run read-only list calls in us-east-1 and us-east-2 to diagnose, and only us-east-2 was allowed, which showed a region lock. IVS isn't offered in us-east-2, so switching regions wasn't an option. Reece changed the policy the same morning.
- **Added (AWS, us-west-2, tagged `project=gametime`, `purpose=d1-spike`):** an EventBridge rule `gametime-d1-spike-stream-state` that catches every IVS Stream State Change event, a CloudWatch log group `/aws/events/gametime-d1-spike` with 7-day retention, and a resource policy letting EventBridge write to it.
- **Not created:** the IVS channel. AWS rejected `create-channel` with `PendingVerification` because the new account is still being verified. That evening I was told the account was verified and Claude retried, but AWS still returned the same error. So there is still no channel, no OBS ingest test and no latency number.

### Phase 8: Merging Reece's app PRs and a privacy fix (Dec 4–6)

- **Dec 4.** I asked which of Reece's open PRs were good to merge and had Claude review them. I posted approvals on [#147](https://github.com/rresnik2/gametime/pull/147), [#148](https://github.com/rresnik2/gametime/pull/148), [#150](https://github.com/rresnik2/gametime/pull/150), [#151](https://github.com/rresnik2/gametime/pull/151) and [#152](https://github.com/rresnik2/gametime/pull/152), and requested changes on [#149](https://github.com/rresnik2/gametime/pull/149) (StreamPlayer reported "playing" when stuck on its first frame) and [#153](https://github.com/rresnik2/gametime/pull/153) (device game picks copied into the account again on every sign-in, including onto a different account on a shared device). #147 merged. Claude stopped at #148: updating it from `main` dismissed my approval, and re-approving its own conflict fix would have skipped the review the rule exists for.
- **Dec 6, evening.** *"review all the open PRs that reece opened and merge them in order. make sure its safe to merge and breaks nothing."* After checking Reece's fixes on #149 and #153, I merged seven in dependency order: [#148](https://github.com/rresnik2/gametime/pull/148) (decision 023), [#150](https://github.com/rresnik2/gametime/pull/150) (remove the Squads tab), [#149](https://github.com/rresnik2/gametime/pull/149) (StreamPlayer), [#151](https://github.com/rresnik2/gametime/pull/151) (feed data), [#152](https://github.com/rresnik2/gametime/pull/152) (age gate), [#153](https://github.com/rresnik2/gametime/pull/153) (onboarding and device favorites) and [#155](https://github.com/rresnik2/gametime/pull/155) (AWS access notes). Only doc tables conflicted, and each passed CI before merging. `main` ended at `4660b79`.
- I requested changes on [#154](https://github.com/rresnik2/gametime/pull/154) (live feed: a refresh loop with no limit and an off-screen stream playing after a refresh), [#156](https://github.com/rresnik2/gametime/pull/156) (profiles) and [#157](https://github.com/rresnik2/gametime/pull/157) (app tests).
- I couldn't push #151's database changes to the hosted project because my Supabase account isn't in the GameTime org, so I asked Reece on #151 to run the push.
- **Fixed:** a reviewer had noticed that `is_blocked_by` was callable through the public API, so anyone could check whether any user had blocked any other. I opened issue [#158](https://github.com/rresnik2/gametime/issues/158) and the fix, [#159](https://github.com/rresnik2/gametime/pull/159), which moves the check into a private schema the API doesn't serve while chat and the feeds still use it. All seven CI checks pass; it is waiting on Reece's approval and a database push after merge.

### Phase 9: The create-ingest function and the video webhook while IVS waits (Dec 7)

- *"while we wait on the case to be openeded, start working on the next issue"*. IVS was still refusing to make a channel while AWS verifies the account, so I moved to [#59](https://github.com/rresnik2/gametime/issues/59) (P3-VID-01), the next thing on my critical path and most of which doesn't need a live channel.
- **Added:** [#163](https://github.com/rresnik2/gametime/pull/163) (`d21274e`), the `create-live-stream` Edge Function. A streamer's first call creates an IVS Basic low-latency channel and stores the OBS server, stream key and playback URL in `stream_keys`; later calls just return them. A reset action stops any live broadcast and rotates the key. Only signed-in users who are 16+ get one, and provider errors stay in the function log. IVS calls are signed with SigV4 written against Web Crypto, so there's no AWS SDK and the code runs under Node for tests as well as in Deno.
- **Added:** a migration giving `stream_keys` `ingest_url` and `playback_url` columns, pgTAP tests that only the owner can read them, and 21 Node tests (`npm run test:functions`, now in CI), including AWS's published SigV4 test vectors.
- **Changed:** the app's lint, typecheck and Jest now skip `supabase/functions/`.
- Not done: running it against a real channel, the IAM secrets (#71), the database push and a deploy step (#70). So the PR says "Part of #59" instead of closing it. CI passed on all checks, including the database job, so my hand-edited types were right.
- *"start on the next issue, #60 the webhook"*. **Added:** [#164](https://github.com/rresnik2/gametime/pull/164) (`02e18bd`), stacked on #163 because it needs the new `playback_url` column. The `video-webhook` function takes IVS stream start/end events from EventBridge and refuses anything without a shared secret header. EventBridge can't sign requests, so a secret over HTTPS stands in for a signature. The rules live in one database function, `apply_stream_event`, that only the service role can call: pending → live → ended, with repeats, an end that arrives before its start, and delayed events from older broadcasts all leaving the stream alone. 24 pgTAP checks and 11 more Node tests on example payloads shaped like the IVS docs.
- Found a gap for Reece's Go Live screen: if a streamer starts OBS before tapping Go Live, the start event comes before the stream exists, so it stays pending. I flagged it in the PR; for now the guide should say to tap Go Live first.
- Not done for #60: the EventBridge connection and API destination in AWS (I'll approve those first), the secret (#71), real recorded events and the database push.

### Phase 10: Looking for small issues, and share a stream (Dec 10)

- *"can u start fixing some of the minor issues, then commit and merge to close it"*. I picked the small (`size:S`) GameTime issues. Every small issue of mine was already in an open PR waiting on Reece, or needed hands-on OBS, phone or playtest work. I thought [#58](https://github.com/rresnik2/gametime/issues/58) still had an unpushed commit, but the games list had already merged on Dec 8 as [#140](https://github.com/rresnik2/gametime/pull/140), and #58 is only open again for cover art, which waits on #63. I left that old worktree as it was.
- *"Yes, do #50"*. That's one of Reece's small app tickets. Partway through I found that Reece's decision 032, from the same day, had cut #50 to v2. I chose to finish it anyway and leave the call to him.
- **Added:** [#189](https://github.com/rresnik2/gametime/pull/189) (`99b490d`), "Share a stream". There's a Share button on the feed card's action rail: the system share sheet on iOS and Android, and on web the browser's share sheet or a copied link with "Link copied". Links are `/stream/<id>`. The new `/stream/[id]` route opens a live stream in the Live tab, opens an ended one on the streamer's profile, and shows "Stream not found" for a bad id. A first-time visitor keeps the stream through onboarding, and `vercel.json` rewrites `/stream/:id` to the static page. There are 9 new tests.
- Not done: https links don't open the native app yet (that needs universal/app links and a new build), and I haven't tried it by hand on a device. On my Windows checkout the legal-docs test fails, on `main` too, because of CRLF line endings, not this change. The PR can't merge without Reece's approval, and he has to decide whether share comes back into Phase 3.
- *"Their are 45 issues assigned to Reece. Go thru them and make a list on what to prioritize first ... Reece is tking a break"*. **Analysis:** I ranked Reece's 45 open issues against PHASE_3_PLAN.md's order of work and each ticket's dependencies. What blocks us most while he's away isn't a ticket. It's that `main` needs his approval to merge, and only he can reach the Supabase org (deploys, secrets, SMTP for #186). Of his tickets, the Go Live chain (#39 → #40 → #41 → #42) comes first, since it calls my functions and unblocks my own #62 and #67. Next come chat and the safety tickets before the usability test, then Discover and the Raid/Omen sheets. #32, #17, #15/#20 and #93 are the first to cut. Phase 4 waits until after Jan 8.
- *"Yes, start #39"*. **Added:** [#191](https://github.com/rresnik2/gametime/pull/191) (`93d546e`), Go Live setup (P3-APP-01), the first of Reece's tickets I've taken. Behind the existing 16+ gate, the Go Live tab now takes a title (1–140 characters), one game (favorites first, a search box, and `?game=` to pre-fill it) and the orientation (landscape by default, decision 011), then creates a `pending` stream. If I already have a pending or live stream, it shows that one. If another device makes one in between, the insert hits the one-active-stream index and the screen shows that stream instead of an error. There are 8 new tests. Not done: I haven't run it against a database or tried it by hand (no Docker on my PC), and the stream key and OBS guide are #40.
- *"Yes, start #40"*. **Added:** [#192](https://github.com/rresnik2/gametime/pull/192) (`b17df24`), stacked on #191: Connect OBS (P3-APP-02). While the stream waits for OBS, the Go Live screen shows the server and stream key from my `create-live-stream` function. The key is hidden until you tap Show, and Reset stream key asks first and then calls the function's reset. Under that are the seven OBS steps from `docs/obs-setup.md`, sized for the orientation picked in setup (1920×1080 or 1080×1920). The key is never logged, and a test checks that. Copy buttons are web only, because the apps have no clipboard module yet and adding one means a new build. The PR says "Part of #40" because it hasn't run against a real IVS channel, the D1 values aren't final, and the screenshots (#68) aren't taken.
- *"Yes, start #41"*. **Added:** [#193](https://github.com/rresnik2/gametime/pull/193) (`00ba62a`), stacked on #192: the live dashboard (P3-APP-03). Go Live now follows the stream over Realtime. It shows "Waiting for OBS…" until my webhook marks it live, then LIVE with a duration timer and the viewer count, then "Stream ended". End stream asks first, with "Keep streaming" as the first button, and a stream that's still waiting can be cancelled. The Go Live tab button pulses red while I'm live, and stays still with reduced motion. Clients can't change a stream's status, so I added a migration with `end_my_stream()`, which ends only the caller's own stream, plus 9 pgTAP checks. I edited the database types by hand because Docker doesn't run here. It doesn't stop the broadcast at IVS; the screen tells the streamer to stop OBS too. Not done: chat on the dashboard waits for #43, so the PR says "Part of #41", and nothing has run live yet.

### Phase 11: Six agents on every open issue of mine (Dec 9–10)

- *"start on the next issue, open its pr, then keep working on the next ones till all of them are closed … Use subagents to keep working"*. By then #163 and #164 had merged (Dec 8), and so had #140, #141 and #144. I had 27 open issues left. Claude split them into six workstreams, each run by an agent in its own worktree under the same rules: notes updated in the same PR, "Closes #N" only when every checklist item is done, no attribution lines, nothing pushed to the hosted database or created in AWS or Vercel, and no merging.
- Mid-way I said *"if the pr doesnt need reece's review, merge it. If not just merge and keep working."* My account has push access but not admin, and `main` needs one approval, so nothing could merge without Reece. Every PR below is waiting on his review.
- Retried the approved D1 channel on Dec 9. AWS still said `PendingVerification`, so nothing was created and every live test is still blocked.
- **Fixed (process):** the agents picked numbers in parallel, so three PRs used migration `20261209000100` and three used decision 028. Claude gave each workstream its own range and the agents renamed theirs. Reece's Phase 3 plan (#187, Dec 10) then took 032. All six agents also stopped once when I hit my usage limit and were resumed after it reset.
- **Changed:** [#143](https://github.com/rresnik2/gametime/pull/143), [#145](https://github.com/rresnik2/gametime/pull/145) and [#146](https://github.com/rresnik2/gametime/pull/146), Ringward host sign-in, raids and duo, with every point of Reece's Dec 3 reviews fixed. **Fixed:** a viewer named `__proto__` could skip the raid cooldown and fill the queue (now `Map`s, with tests); a revoked session looped "Reconnecting" forever instead of going back to sign-in. #146 stays a draft (decision 021) and decision 020 now has the Realtime budget: steady duo play uses about Supabase Free's whole per-second limit, which is for Reece to weigh.
- **Added:** [#173](https://github.com/rresnik2/gametime/pull/173) (#70) Deno lint and type checks for Edge Functions in CI, plus the deploy runbook. The new check caught a real type error in my SigV4 code that the Node tests had missed. [#176](https://github.com/rresnik2/gametime/pull/176) (#107) the `ringward-launch` function and [#179](https://github.com/rresnik2/gametime/pull/179) (#129) `biosphere-omen`: signed-in viewers only, refused when the stream isn't live, raids or omens are off, or the streamer blocked them; a cooldown kept in the database; the name always taken from `profiles` (decision 030).
- **Added:** [#174](https://github.com/rresnik2/gametime/pull/174) (#53, part of #61) decision 028's caps (Basic channel, 720p30 at about 2.6 Mbps, 4 hours a stream) and a pg_cron job that ends stale pending streams and over-cap live ones, with a `stop-streams` function to cut the broadcast at IVS. [#175](https://github.com/rresnik2/gametime/pull/175) (#57) `get_stream_summary` for the stream's owner. [#184](https://github.com/rresnik2/gametime/pull/184) (follow-up to #60) stops any broadcast that has no Go Live in the app, which also fixes the "OBS before Go Live" gap: OBS's own reconnect brings the stream up once the streamer taps Go Live.
- **Added:** [#188](https://github.com/rresnik2/gametime/pull/188) (#63, part of #65, #30 and #58) Ringward's final art drawn in code, a title screen with its own logo, a cover image and migration, hit and score effects, and a phone-size readability pass. It held 60 fps at 1080p in headless Chrome on my laptop's GPU.
- **Added:** [#180](https://github.com/rresnik2/gametime/pull/180) (#71) a runbook and scripts for the IAM user, function secrets and EventBridge webhook (decision 029); [#182](https://github.com/rresnik2/gametime/pull/182) (#68) the OBS error copy and an exact screenshot list; [#177](https://github.com/rresnik2/gametime/pull/177) (#79) the replay-loop script that stops when two real streams are live; [#183](https://github.com/rresnik2/gametime/pull/183) (#88) read-only cost scripts and a budget report template. **Changed:** [#137](https://github.com/rresnik2/gametime/pull/137) now leaves #28's 60 fps line unticked, as Reece asked.
- **Changed:** [#139](https://github.com/rresnik2/gametime/pull/139) (#130) with Reece's review fixed: it now says "Part of #130" because the Vercel project is Reece's to create, and the ruler bridge is only called on localhost, since it always failed on the https page. **Added:** [#181](https://github.com/rresnik2/gametime/pull/181) (closes #132), Biosphere's host side: the streamer signs in, the page joins `biosphere:<stream_id>`, omens go through the session adapter's checks, the viewer's name shows only as the function sent it, and the host panel opens in its own window so OBS doesn't capture it (decision 031). It hasn't run against a real Supabase yet. **Added:** [#190](https://github.com/rresnik2/gametime/pull/190) (part of #131 and #58), a `?stream` view for phones (a status banner and labels about twice as large; map labels were 3–6 px in the feed card before) and Biosphere's cover image. Its migration waits for the Vercel URL.
- **Removed:** a scratch draft PR, [#178](https://github.com/rresnik2/gametime/pull/178), used once to run the Deno checks across stacked branches, then closed.

### Phase 12: Saving my session history (Dec 12)

I asked Claude to go through my Claude Code chats and sessions and save everything I said, everything it said and everything it did into a history file in each project's repo, because *"soon i wont have acess to this account and i want to pick it up again from the moment its at rather than starting new."*

Claude converted the saved session transcripts on my PC into Markdown with a script: every prompt and reply in order, every tool call with its input, and each result (long output cut to its start). Images were dropped, and emails, tokens, AWS account IDs and the Supabase project ref were redacted. Each file opens with a "How to pick this up again" section (repo, branch, latest commit, and the prompt to give a new account), a table of the sessions, and where each one ended.

- **Added:** `HISTORY.md` with my 10 GameTime sessions, from the Nov 16 repo analysis through the Dec 11 "Minor issues" and "Next issue" sessions. They ran from my Sudip-Portfolio folder, so the file notes that. It's committed as `1624c05` on its own branch, `sudip/history`, cut from `origin/main` in a separate worktree (`gametime-wt-history`), so it doesn't touch my feature branches or any open PR.
- **Changed:** later the same day I said to push it and open a PR. It's [#196](https://github.com/rresnik2/gametime/pull/196), docs only, and needs Reece's review before it can go into `main`.

### Phase 13: D1 still waiting, so Reece's demo workaround goes in (Dec 12)

- *"check if the aws vericaation is done. and if so lets do the d1 spike again"*. My SSO sign-in still worked, and there were no IVS channels. The approved `create-channel` for `gametime-d1-spike` came back `PendingVerification` again, so nothing was created. Reece had already opened an AWS Support case.
- **Analysis:** I asked whether the spike still matters. It does: the 21 downstream issues and decision 001's latency numbers wait on it. But the Dec 4 gate demo it was meant for has passed, and the only blocker now is AWS's verification.
- **Analysis:** I said we'd work on what isn't blocked, so Claude went through all 63 open issues. Six of mine are blocked by D1 directly (#59, #60, #61, #71, #79, #88), and about five more need those (#41, #62, #67, #80, #131). Seven of my PRs are waiting on Reece. Six issues (#30, #58, #65, #68, #130, #131) looked done because their PRs merged Dec 11, but each PR said "Part of" on purpose: what's left is in-person work (OBS on a phone, the 5-second test, the OBS screenshots), playtest #1's tuning, Biosphere's Vercel project and its cover art migration. So I didn't open a PR to close them. The only one of mine not blocked and not started is #81, and Reece's `record-clip.mjs` covers most of it.
- **Changed (review):** I asked Claude to review Reece's [#194](https://github.com/rresnik2/gametime/pull/194) and [#195](https://github.com/rresnik2/gametime/pull/195) and merge them if they were good. #194 is notes only: my 14 PRs from Dec 11 marked merged and their 5 migrations confirmed on the hosted project. #195 is decision 033: for the Dec 13 demo, OBS publishes to MediaMTX on Reece's Mac, a Cloudflare quick tunnel serves the HLS, and a script writes the `streams` rows in production, with two looping replays from house accounts so the feed isn't empty. All the ports are local, and the tunnel only exposes HLS. I approved both and left one non-blocking note on #195: if a database call fails mid-run, the script exits without ending its rows, so they stay live with a dead URL until `--clean` is run. Then I squash-merged #195 (`04a7df0`), updated #194's branch, waited for CI and squash-merged it (`981ad98`).
- **Analysis:** *"Rank all of reece's issues by priority, the same way u did mine"*. Claude counted every open issue downstream of each of Reece's 42 open issues through the "Depends on" fields, then checked the result against PHASE_3_PLAN.md and decision 032. The work that unblocks me most isn't a ticket: reviewing my open PRs, the Biosphere Vercel project, adding me to the Supabase org and deploying the functions. Of his tickets, playtest #1 (#31) comes first because of its Dec 15 date, then #35 hi-fi screens (18 downstream), #43 chat (9, including 5 of mine through #41), #186 SMTP, and the safety pair (#54, #49). #35's field says it depends on #32, but the plan does #35 first and cuts #32 first, so I went with the plan. #48 and #50 are already cut to v2, and Phase 4 waits until after Jan 8.

### Phase 14: Starting on Reece's top three, #31, #35 and #43 (Dec 12–13)

I asked Claude to start on Reece's three top-ranked issues in order: #31, then #35, then #43. Running playtest #1 is in-person work, so #31's part was the kit. #35 went to a subagent in its own worktree. Partway through I said to start the chat UI without waiting for #35 if it was safe. It was, because the wireframes already settle the layout, so Claude built it and then matched it to the mockups when they arrived.

- **Changed:** [#197](https://github.com/rresnik2/gametime/pull/197) (part of #31). The playtest kit now has the phone viewer watch Ringward in the real GameTime feed through Reece's demo setup (decision 033), with the video call as the fallback.
- **Added:** [#199](https://github.com/rresnik2/gametime/pull/199) (closes #35). `docs/hifi/index.html` is one page with 44 phone frames, plus landscape and desktop frames: Go Live, chat, reactions and the action rail, Discover and the game page, report and block, chat filters, and the raid and omen sheets. Search results are drawn and marked v2. `docs/hifi/REVIEW.md` lists the decisions and Reece's open questions. White on the violet and red buttons, and violet text on cards, fall below 4.5:1, so the mockups propose three new colours instead.
- **Added:** [#198](https://github.com/rresnik2/gametime/pull/198) (part of #43), chat:
  - The collapsed chat shows the newest 4 messages over the lower third, each fading after 6 seconds.
  - On phones the panel is a sheet, and swiping to another stream pauses while it's open. From 1024 px wide it's a docked column. The rail has a Chat button.
  - It loads history and then live messages over Realtime for the card on screen only, and closes the channel when the card leaves the screen.
  - It hides blocked accounts' messages, has a 300-character limit counted the way Postgres counts characters, and handles signed-out and ended streams. A chat filter's rejection message is shown to the sender.
  - It adds `colors.primaryText` (`#9B82FF`, 6.0:1). After the mockups came in, I matched it to them: the rail button and their violet.
  - 167 tests. **Left:** the landscape placement (needs #93), long-press to report (#49), an emoji picker, and a run against a real Supabase.
- **Fixed (process):** Prettier rewrote whole files in its default style, and this repo doesn't use it. I reverted those files and reapplied only my changes. The two legal-document tests fail on this PC only because Windows checks those files out with CRLF line endings; they pass on CI.
- All three PRs have required CI green and wait on Reece's review.

### Phase 15: Running the no-IVS demo from my Windows PC (Dec 13)

Reece opened [#200](https://github.com/rresnik2/gametime/pull/200), which makes decision 033's demo script run on Windows too, and asked me to set it up from its README's "Windows" section and approve the PR.

- **Analysis (review):** I checked the PR out in its own worktree (`gametime-wt-demo`, `d830bb8`) so my other branches stayed as they were. `run.mjs` now looks for `mediamtx.exe` and the other tools in `scripts/demo-live/bin/` before PATH, and runs the repo's Supabase CLI through Node instead of `npx`, which avoids the shell problem on Windows. `record-clip.mjs` finds Chrome on Windows. The README says only one person can present at a time, because each run ends the earlier demo streams. All 8 checks were green, so I approved it.
- **Changed (setup):** `npm install` in the worktree, cloudflared from winget (ffmpeg was already installed), and MediaMTX v1.22.1 from its GitHub release in `scripts/demo-live/bin/`.
- Not done yet: the Supabase CLI login and link (a browser sign-in), the two replay clips from Reece, the run itself and the OBS settings.
- *"start the demo with run.mjs, i also signed into supabase in the terminal"*. My Supabase login worked, but `supabase link` was refused for lack of privileges: my account only sees my own project, not GameTime's, so `run.mjs` can't write the stream rows. The clips weren't on my PC yet either, so I didn't start it. Claude drafted a message asking Reece to add me to the GameTime org and send the clips. The demo is blocked until he does.

### Phase 16: Chat filters while I wait on Supabase (Dec 13)

*"which of reece's issue can we start while we wait for supabase"*. Claude sorted Reece's 39 open issues by whether they need the GameTime Supabase org. CI runs migrations and pgTAP tests against its own database, so backend work can still go on a branch. Next were #54 chat filters, then #49 report and block and #51 the filter settings screen. #186 SMTP, #77 and #78 need the org.

- **Added:** [#201](https://github.com/rresnik2/gametime/pull/201) (`be9b0aa`, closes #54), streamer chat filters. A `chat_filters` row per streamer (built-in list on and links allowed by default, as in the hi-fi mockup; RLS: the streamer's own row only), and a `before insert` trigger on `chat_messages` that refuses a filtered message with "Not sent: blocked by the streamer's chat filters", which #198's chat already shows. The 34-term list is in a private table no client can read. Matching is on whole words, ignoring case, with number and symbol swaps undone, stretched letters and plurals, so "Scunthorpe", "therapist" and "retardant" pass. Links are a scheme, `www.` or a common top-level domain. I wrote the choices up as decision 034 (proposed) for Reece.
- **Analysis:** my first idea squeezed repeated letters to catch "retaaard", but it would also have turned "Niger" into a slur match. Instead each letter in a term may repeat (`r+e+t+a+r+d+`). I also dropped `!` from the swaps, since it made "retard!" read as "retardi" and slip through.
- **Verification:** 26 pgTAP checks. Docker isn't set up on my PC (finishing it means accepting Docker's terms), so CI ran the migration and tests for the first time: all checks passed, and its type generation matched my hand-edited `database.types.ts`. It waits on Reece's review.
- I merged the log branch into Sudip-Portfolio's `main` again ([SudipKing/Sudip-Portfolio#7](https://github.com/SudipKing/Sudip-Portfolio/pull/7)).
- *"start on the next issue"*. **Added:** [#202](https://github.com/rresnik2/gametime/pull/202) (`7f07aec`, part of #49), report and block. It's stacked on #198 because a long-press on a chat message builds on that branch. One shared safety provider owns the ⋯ menu, the two-step report flow (the seven reasons, optional details, "Also block") and the block confirm, so the feed's new More button, a profile's ⋯ and a chat message all behave the same, and signed-out viewers go to sign up. Blocking tells the feed to drop that streamer's cards, the chat to hide their messages, and an open profile to refresh. Settings (a gear on your own profile) has Blocked accounts with Unblock and Undo, the terms and Log out. 16 new tests; CI green.
- Left for later: the chat filters row in Settings (#51), the "Blocked · Undo" toast, Copy on your own messages (no clipboard module yet), and a run against a real Supabase.
- *"Start #51"* (Dec 13–14). **Added:** [#203](https://github.com/rresnik2/gametime/pull/203) (`c593f9d`, part of #51), the streamer's chat filter screen: the two switches from the mockup, each saved at once and flipped back with "Couldn't save. Try again." if the save fails, plus a "Chat filters for my streams" row in Settings shown only to 16+ accounts (the same birth-date check as Go Live). It needed both #202's Settings and #201's table, so I branched from #202 and merged #201 in; the merge only conflicted where both PRs had added a line to the same notes. Merge order: #198 → #202 → #201 → #203. 4 new tests; CI green. Left: the live dashboard's "Filters" link, which waits until #193 and this are both in `main`.
- **Fixed (tests):** the new switch tests passed on their own but failed when they ran after a test that mounted Settings twice in one test, so I split that test in two.

### Phase 17: Supabase access and the clips arrive, AWS still pending (Dec 14)

*"Reece has given me access to Gametime in Supabase and also the biosphere and rigward.mp4, which is in the downloads folder. He also set up the payment method so AWS should be verified by now."*

- **Changed (setup, not in git):** I copied Reece's two replay clips into `gametime-wt-demo/scripts/demo-live/clips/` (git-ignored). Both are 150 s with sound: Ringward 720x1280, Biosphere 1280x720.
- **Changed (setup):** `supabase link` to the GameTime project now works. A read-only query found 7 `streams` rows, all ended, so `run.mjs` can reach the database. ffmpeg, cloudflared and `mediamtx.exe` are all in place, so the demo is ready to run. I didn't start it yet, because it puts live streams on the production feed and needs me at OBS.
- *"Start the demo"*. I started `run.mjs --streamer sudip --title "The Biosphere Realm: live" --game the-biosphere-realm --orientation landscape` in a terminal tab at 3:43 PM. MediaMTX and the Cloudflare tunnel came up, and both replays went live (Ringward at 3:45, Biosphere a few seconds later). Both HLS playlists answered through the tunnel, and the only two live `streams` rows in production point at this run's tunnel. My own stream starts when I press Start Streaming in OBS (Custom server `rtmp://127.0.0.1:1935`, key `sudip`). Ctrl-C in that tab ends everything.
- *"i started streaming in obs, check if im live"*. Yes: at 3:49:57 PM the script printed "you're live", a third live `streams` row (`sudip`, "The Biosphere Realm: live", landscape) appeared, and my playlist answered through the tunnel at 1280x720, 30 fps, H.264 and AAC. It reported about 6.4 Mbps, well above the guide's 2,500 Kbps, so OBS's output wasn't set to `docs/obs-setup.md` yet.
- **Fixed (setup):** *"the screen in black"*. A frame grabbed from my stream was pure black, and my OBS "Biosphere" scene turned out to have no sources at all. I served `games/` on 127.0.0.1:8092 so the game can go in as an OBS Browser source.
- After I added the game as a Browser source, a new frame showed the Biosphere map, so the stream works. *"on mobile ... its like 20sec behind"*. **Analysis:** my stream's segments were 8.3 s long while the replays' are 2 s. OBS was in Simple output mode at 6,000 Kbps, where the keyframe interval falls back to 250 frames (8.3 s at 30 fps), and players start about three segments back from the live edge. The fix is OBS's Advanced output mode with the guide's settings (CBR, 2,500 Kbps, 2 s keyframes), which should bring it to about the 10 s the README expects.
- **Analysis (D1):** my AWS sign-in still works and there are no IVS channels, but the approved `create-channel` for `gametime-d1-spike` came back `PendingVerification` again, even with the payment method in. Nothing was created. The spike stays blocked on AWS Support.

## 4. Features

Mine first, then Reece's main features for context.

| Feature | What it does | Added (date, commit) |
|---|---|---|
| Chat overlay and panel (Reece's #43, in review) | Collapsed chat, a phone sheet and a docked column; Realtime for the card on screen; blocked accounts hidden; 300-character limit | Dec 13, `e4adb17` ([#198](https://github.com/rresnik2/gametime/pull/198)) |
| Chat filter settings (Reece's #51, in review) | The streamer's two switches, saved at once; Settings row for 16+ | Dec 14, `c593f9d` ([#203](https://github.com/rresnik2/gametime/pull/203), stacked on #202 with #201) |
| Report and block (Reece's #49, in review) | ⋯ menu on streams, profiles and chat messages; report flow; block with confirm; Settings and Blocked accounts | Dec 13, `7f07aec` ([#202](https://github.com/rresnik2/gametime/pull/202), stacked on #198) |
| Chat filters (Reece's #54, in review) | Built-in word list and "block links" per streamer, enforced by an insert trigger; private list; decision 034 | Dec 13, `be9b0aa` ([#201](https://github.com/rresnik2/gametime/pull/201)) |
| Phase 3 hi-fi mockups (Reece's #35, in review) | 44 phone frames for Go Live, chat, Discover, safety, raids and omens, with contrast fixes | Dec 13, `5900f5b` ([#199](https://github.com/rresnik2/gametime/pull/199)) |
| The Biosphere Realm in the repo | My god-sim game as a candidate original game in `games/` | Nov 16, `946a974` ([#5](https://github.com/rresnik2/gametime/pull/5)) |
| Shared session engine | Roles (host, players, viewers, AIs) and twelve house rules any game can use through an adapter; tested on Biosphere | Nov 22, `a0cbc88` ([#114](https://github.com/rresnik2/gametime/pull/114)) |
| Ringward standalone deploy and CI build | Own Vercel project and a CI job that tests and publishes the game build | Nov 28, `e9d6526`, `3c34fbf` ([#116](https://github.com/rresnik2/gametime/pull/116), [#119](https://github.com/rresnik2/gametime/pull/119)) |
| Ringward 60 fps, fps meter, raid win card | Steady 60 fps at 1080p; `?fps` meter; win card shows throwers beaten | Nov 28, `caf4a77` ([#120](https://github.com/rresnik2/gametime/pull/120)) |
| Game sessions and channel policies | `game_sessions` table, raid and duo channel rules, 26 tests | Nov 30, `0aef789` ([#123](https://github.com/rresnik2/gametime/pull/123)) |
| OBS setup guide | OBS settings, in-app guide copy and error copy | Nov 30, `ea48a11` ([#124](https://github.com/rresnik2/gametime/pull/124)) |
| Ringward round flow | Session best, R to restart, controls on title card | Dec 2, `2daf2c7` ([#142](https://github.com/rresnik2/gametime/pull/142), open) |
| Biosphere deploy, games list, Biosphere channels | Static build for Vercel; production `games` rows and `play_url`; Biosphere session switches and policies | Dec 2, `534163f`, `6b3a316`, `69f8ed8` ([#139](https://github.com/rresnik2/gametime/pull/139)–[#141](https://github.com/rresnik2/gametime/pull/141), open) |
| Host sign-in, sound, raids, online duo | Host joins its stream's channel; synthesized audio; networked viewer raids; invite-link duo | Dec 2, `8cb251b`, `73cc337`, `03d5bd2`, `74145a8` ([#143](https://github.com/rresnik2/gametime/pull/143)–[#146](https://github.com/rresnik2/gametime/pull/146), open) |
| D1 spike event logging (AWS) | EventBridge rule and log group for IVS stream start/end in us-west-2 | Dec 6 (AWS, not in git) |
| Private `is_blocked_by` | Moves the block check out of the public API | Dec 6, [#159](https://github.com/rresnik2/gametime/pull/159) (open) |
| Share a stream | Share button on the feed's action rail; `/stream/<id>` links open a live stream in the feed or an ended one on the profile | Dec 10, `99b490d` ([#189](https://github.com/rresnik2/gametime/pull/189), open; #50 was cut to v2 by decision 032) |
| Go Live setup | Title, game and orientation; creates a pending stream or resumes the one already pending or live | Dec 10, `93d546e` ([#191](https://github.com/rresnik2/gametime/pull/191), open) |
| Connect OBS | Stream key (hidden, show, copy on web, reset with confirmation) and the OBS steps for the stream's orientation | Dec 10, `b17df24` ([#192](https://github.com/rresnik2/gametime/pull/192), open, stacked on #191) |
| Live dashboard and `end_my_stream()` | Waiting → LIVE (duration, viewers) → ended over Realtime; End/Cancel stream with confirmation; pulsing Go Live tab | Dec 10, `00ba62a` ([#193](https://github.com/rresnik2/gametime/pull/193), open, stacked on #192) |
| App skeleton, CI, schema (Reece) | Expo app with five tabs, CI, Supabase schema v1 with RLS | Nov 15, `e46a11f`, `4ee2830` |
| Sign-up, log-in, session (Reece) | Auth for the app | Nov 30, `d4aa6dc` ([#122](https://github.com/rresnik2/gametime/pull/122)) |
| `create-live-stream` Edge Function | A streamer's persistent IVS ingest and stream key, plus key reset; 16+ only | Dec 7, `d21274e` ([#163](https://github.com/rresnik2/gametime/pull/163), open) |
| `video-webhook` Edge Function | IVS start/end events move a stream pending → live → ended; idempotent, secret-checked | Dec 7, `02e18bd` ([#164](https://github.com/rresnik2/gametime/pull/164), open) |
| Stream caps and housekeeping | 4-hour cap, pending streams ended after 30 min, over-cap broadcasts stopped at IVS | Dec 9, [#174](https://github.com/rresnik2/gametime/pull/174) (open) |
| Stop unclaimed broadcasts | A broadcast with no Go Live is stopped; OBS reconnects once Go Live is tapped | Dec 9, [#184](https://github.com/rresnik2/gametime/pull/184) (open) |
| Stream summary | Duration, peak viewers, new followers, chat and reactions for the owner | Dec 9, [#175](https://github.com/rresnik2/gametime/pull/175) (open) |
| Viewer launch and omen functions | Server-checked raids and omens with cooldowns and real usernames | Dec 9, [#176](https://github.com/rresnik2/gametime/pull/176), [#179](https://github.com/rresnik2/gametime/pull/179) (open) |
| Edge Functions in CI | Deno lint and type checks, deploy runbook | Dec 9, [#173](https://github.com/rresnik2/gametime/pull/173) (open) |
| Biosphere host and omens | Streamer sign-in, omens checked by the session adapter, host panel kept out of OBS | Dec 10, [#181](https://github.com/rresnik2/gametime/pull/181) (open) |
| Biosphere stream view and cover | Status banner and larger labels for phones; cover image | Dec 10, [#190](https://github.com/rresnik2/gametime/pull/190) (open) |
| Ringward final art | Art drawn in code, title screen, cover image, hit and score effects | Dec 10, [#188](https://github.com/rresnik2/gametime/pull/188) (open) |
| Streaming runbooks and scripts | IAM user and secrets, EventBridge webhook, replay loop, cost check | Dec 10, [#180](https://github.com/rresnik2/gametime/pull/180), [#177](https://github.com/rresnik2/gametime/pull/177), [#183](https://github.com/rresnik2/gametime/pull/183) (open) |
| StreamPlayer, feed data, age gate, onboarding (Reece) | HLS playback on iOS/Android/web; ranked feed RPCs; 13+ age gate; device favorites | Dec 6, `34703a3`, `192d591`, `3fdabfc`, `18dbbc8` ([#149](https://github.com/rresnik2/gametime/pull/149), [#151](https://github.com/rresnik2/gametime/pull/151)–[#153](https://github.com/rresnik2/gametime/pull/153)) |

## 5. Bug fixes

| Bug | Cause | Fix | Date / commit |
|---|---|---|---|
| Ringward at 55–57 fps at 1080p | Full-screen `multiply` blend for the sepia wash every frame | Moved the wash to a CSS layer over the canvas | Nov 28, `caf4a77` ([#120](https://github.com/rresnik2/gametime/pull/120)) |
| CI build work landed on the wrong branch | #117 was stacked on #116 and never retargeted to `main` | Replayed #117's commit onto `main` in #119; closed the conflicting #118 | Nov 28, `3c34fbf` ([#119](https://github.com/rresnik2/gametime/pull/119)) |
| Game-sessions test run failed in CI | Typo in the test fixtures from a find-and-replace | Qualified the last fixture insert, no bare select | Nov 29, `6ee4f59` ([#123](https://github.com/rresnik2/gametime/pull/123)) |
| Best score saved in the browser | Went against the ticket's "no saves" rule | Best score kept for the session only | Dec 2, `2daf2c7` ([#142](https://github.com/rresnik2/gametime/pull/142), open) |
| CI install failed on #143 | npm on Windows dropped Linux-only optional packages from the lockfile | Rebuilt the lockfile from the base copy plus the new entries; noted in `AGENTS.md` | Dec 2, `8ac934e` |
| Host panel sign-in form showed when hidden | A CSS rule overrode the hide | Fixed the rule | Dec 2, `b3bf809` |
| A viewer named `__proto__` skipped the raid cooldown | Per-viewer state kept in a plain object keyed by username | `Map`s keyed by viewer id, with tests | Dec 9, [#145](https://github.com/rresnik2/gametime/pull/145) (open) |
| Expired host session looped "Reconnecting" forever | No auth-state listener | Back to sign-in on sign-out; session checked before each retry | Dec 9, [#143](https://github.com/rresnik2/gametime/pull/143) (open) |
| SigV4 helper failed Deno's type check | `hmac()` took a type Deno rejects; Node tests didn't type-check | Takes a `BufferSource` | Dec 9, [#173](https://github.com/rresnik2/gametime/pull/173) (open) |
| Anyone could read anyone's block list | `is_blocked_by` was exposed through the public API | Moved it to a private schema | Dec 6, [#158](https://github.com/rresnik2/gametime/issues/158) / [#159](https://github.com/rresnik2/gametime/pull/159) (open) |
| StreamPlayer said "playing" on a stuck first frame; onboarding re-copied device picks (Reece's code) | Found in my review on Dec 4 | Reece fixed both before I merged | Dec 6, `34703a3`, `18dbbc8` |

## 6. Removed and abandoned

- **The Biosphere Realm as the one MVP game** (Nov 17). It scored 24/40 and lost to Ringward in decision 009. It came back as a second MVP game in decisions 017 and 018 (Nov 30), with viewer omens.
- **The 1–3 minute round limit** (Nov 16, decision 012). Reece dropped it for "a viewer who swipes in can tell what's happening within a few seconds".
- **Caching full-screen gradients** (Nov 28). Tried as an fps fix; it ran slower (about 50 fps), so it was reverted.
- **PR #118** (Nov 28). Closed because of conflicts and replaced by #119.
- **Closing issues by hand** (Dec 2). Claude closed #27, #28 and #36 directly; I had them reopened and closed through PRs #136–#138 instead.
- **The saved best score** in Ringward (Dec 2, #142). Replaced with a per-session best.
- **Online duo for the MVP** (Nov 29 and Dec 4, decisions 016 and 021, Reece). Moved out of Phase 2 and parked; my #146 stays a draft. Local keyboard duo stays.
- **The Squads tab** (Reece, decision 023, [#150](https://github.com/rresnik2/gametime/pull/150), Dec 6).
- **"Second original game" on the v2 list** (decision 017). Removed because Biosphere is now in the MVP.
- **Reece's test PR [#112](https://github.com/rresnik2/gametime/pull/112)** (Nov 17), a CI triage check, closed by design.

## 7. Decisions

- **Split by area and folder (decision 015, Reece).** Reece owns the app and `src/`; I own the games, `games/`, `supabase/functions/` and the streaming backend. Two people rarely edit the same files, and each reviews the other's PRs.
- **Ringward, re-themed as fish in a barrel, as the main game (decision 009, Reece).** It scored highest on readability on a phone stream and clarity on swipe-in.
- **Propose the session engine instead of just shipping it (decision 014, mine).** The repo freezes scope at the MVP, so I wrote it as "Proposed" and left the call to the project lead. It is still open.
- **Amazon IVS in a separate AWS member account, us-west-2 (decisions 001 and 019, Reece).** Cheaper by his estimate, closest IVS region to the database, and nothing runs in the management account.
- **Close issues only through a PR with "Closes #N" (mine, Dec 2).** Closing by hand hid unfinished checklist items.
- **Sole authorship on GitHub (mine).** No Claude co-author or "Generated with" lines in commits or PRs.
- **Rank my issues by how much they unblock (mine).** That's why D1 and #59 moved to the top, ahead of game polish.
- **Don't let Claude re-approve its own conflict fixes (Dec 4).** When updating a branch dismissed my approval, a fresh approval had to be given for the new commit instead of being skipped.
- **Build #59 and #60 before D1 clears (Dec 7).** Both only need IVS's documented API and event format, so I wrote and tested them against that and left the live checks for when the account is verified.
- **A shared secret header for the webhook (Dec 7).** IVS events come through EventBridge, which can't sign requests, so the API destination sends a secret that the function checks.
- **Leave hosted database pushes and AWS changes to an explicit go-ahead.** Pushes to the hosted Supabase project and anything created in AWS were done only after I approved them, and Reece runs the pushes I can't.
- **Two MVP games, with Ringward first (decisions 017 and 018, Reece).** If the games fall behind, Biosphere's networked omens are cut first.
- **Let agents work every issue in parallel, but no merging and no hosted changes (Dec 9).** Speed without giving up Reece's review or the go-ahead rule for the database, AWS and Vercel.
- **One owner for migration and decision numbers (Dec 9).** Parallel agents collided twice, so numbers are handed out per workstream.
- **Stop broadcasts that have no Go Live (Dec 9, decision 028 amendment).** It closes a billing leak and the "OBS before Go Live" gap at once; it never stops a stream that's already pending or live.
- **Build #50 even though decision 032 cut it (Dec 10).** It was small and already half written when I found the cut, so I opened the PR and said up front that Reece decides whether it comes back into Phase 3 or waits for v2.

- **Merge Reece's demo workaround without waiting for D1 (Dec 12, decision 033).** The demo needed live video tomorrow, the script only touches its own `trycloudflare.com` rows, and it gets deleted once IVS works.
- **One shared safety provider for report and block (Dec 13).** Every place that offers report and block opens the same menu and flow, and a block event updates the feed, chat and profiles, instead of each screen keeping its own modals and state.
- **Whole-word chat filtering with a private list (Dec 13, decision 034, proposed).** It catches the common dodges without blocking ordinary words, and nobody can read the list to find what gets past it. Spaced-out letters and look-alike Unicode still get through; report and block cover those.
- **Put my session history on its own branch (Dec 12).** It's a team repo, so the history file stays off `main` and out of my PRs unless Reece and I decide it belongs there. AWS account IDs and the Supabase project ref are redacted in it.

## 8. Where it stands / next

**Demo without IVS (Dec 14):** running from `gametime-wt-demo` since 3:43 PM, with both replays live in the production feed. Next: stream from OBS as `sudip`, then Ctrl-C (or `run.mjs --clean`) to end it. Only one of us can run it at a time.

**While I wait on Supabase:** [#201](https://github.com/rresnik2/gametime/pull/201) chat filters (closes #54, CI green, in review). [#202](https://github.com/rresnik2/gametime/pull/202) report and block (part of #49, stacked on #198, CI green). [#203](https://github.com/rresnik2/gametime/pull/203) chat filter settings (part of #51, CI green). Merge order: #198 → #202 → #201 → #203. Next in the ranking: #56 the moderation runbook, #185 the contact row, #52 signed-out prompts.

**Reece's tickets I opened PRs for (Dec 13, CI green):** [#197](https://github.com/rresnik2/gametime/pull/197) playtest kit (#31; the playtest itself is Reece's, before Dec 15), [#199](https://github.com/rresnik2/gametime/pull/199) hi-fi (closes #35), [#198](https://github.com/rresnik2/gametime/pull/198) chat (part of #43). Next in the ranking: #186 SMTP, then the safety pair #54 and #49.

**Session history:** `HISTORY.md` is in [#196](https://github.com/rresnik2/gametime/pull/196) (branch `sudip/history`, `1624c05`), waiting on Reece's review.

**Live now:** the app's web build at <https://gametime-gold.vercel.app/> with auth, age gate, onboarding, the live feed, profiles and viewer counts; Ringward at <https://ringward-umber.vercel.app>. My create-live-stream and video-webhook functions (#163, #164) are merged and their migrations are on the hosted database, but neither is deployed or has run against IVS.

**Blocked on AWS:** IVS still says the account is pending verification (checked Dec 14, after Reece added the payment method; his AWS Support case is open). Decision 033's Mac-and-tunnel setup (#195, merged) stands in for the Dec 13 demo. Until it clears there's no channel, no OBS ingest test, no latency number, and no live check of the caps, the cut-off or the webhook (#59, #60, #61, #62).

**Waiting on Reece's review (as of Dec 12, most of this list merged Dec 11; still open: #143 → #145 → #146, #177, #180, #181, #193, #196):** [#137](https://github.com/rresnik2/gametime/pull/137), [#143](https://github.com/rresnik2/gametime/pull/143) → [#145](https://github.com/rresnik2/gametime/pull/145), [#173](https://github.com/rresnik2/gametime/pull/173) → [#176](https://github.com/rresnik2/gametime/pull/176) → [#179](https://github.com/rresnik2/gametime/pull/179), [#174](https://github.com/rresnik2/gametime/pull/174) → [#184](https://github.com/rresnik2/gametime/pull/184), [#175](https://github.com/rresnik2/gametime/pull/175), [#177](https://github.com/rresnik2/gametime/pull/177), [#180](https://github.com/rresnik2/gametime/pull/180), [#139](https://github.com/rresnik2/gametime/pull/139) → [#181](https://github.com/rresnik2/gametime/pull/181) and [#190](https://github.com/rresnik2/gametime/pull/190), [#182](https://github.com/rresnik2/gametime/pull/182), [#183](https://github.com/rresnik2/gametime/pull/183), [#188](https://github.com/rresnik2/gametime/pull/188) and [#189](https://github.com/rresnik2/gametime/pull/189); #146 stays a draft. After merging he pushes the new migrations, deploys the functions and sets their secrets using the runbooks.

**Mine, in person:** the 60 fps check on the OBS machine (#28), OBS and phone readability tests and the 5-second test (#30, #131), the 10 OBS screenshots (#68), the gameplay recording (#81), and end-to-end runs of host sign-in and raids against local Supabase before #143 and #145 merge.

**While Reece is on a break:** I take his Go Live chain first (#39 → #40 → #41 → #42; #39 is in review as [#191](https://github.com/rresnik2/gametime/pull/191) #40 as [#192](https://github.com/rresnik2/gametime/pull/192) and #41 as [#193](https://github.com/rresnik2/gametime/pull/193), each stacked on the one before), then chat (#54, #43) and the safety tickets. Before he goes, he needs to say how my PRs get merged without his review, and add me to the Supabase org.

**Needs people:** playtest #1 (Reece, before Dec 15) for #65's tuning, then playtest #2 (#67) and the freeze (#80).

## 9. Update history

| Date | Change to this log |
|---|---|
| 2026-12-06 | Log created as one of five per-artifact logs |
| 2026-12-07 | Phase 9: #59's create-live-stream function (PR #163) |
| 2026-12-07 | Phase 9: #60's video webhook (PR #164) |
| 2026-12-10 | Phase 10: the small-issues check and #50's share a stream (PR #189) |
| 2026-12-10 | Phase 11: six agents on every open issue; 15 PRs; section 8 rewritten |
| 2026-12-10 | Phase 10: priority list for Reece's 45 open issues while he's on a break |
| 2026-12-10 | Phase 10: #39's Go Live setup (PR #191) |
| 2026-12-10 | Phase 10: #40's Connect OBS screen (PR #192) |
| 2026-12-10 | Phase 10: #41's live dashboard and `end_my_stream()` (PR #193) |
| 2026-12-12 | Phase 12: `HISTORY.md` with my 10 sessions on `sudip/history` (`1624c05`) |
| 2026-12-12 | Phase 12: pushed `sudip/history` and opened PR #196 |
| 2026-12-12 | Phase 13: D1 retry, unblocked-issue sort, merged Reece's #195 (`04a7df0`) and #194 (`981ad98`) |
| 2026-12-12 | Phase 13: priority ranking of Reece's 42 open issues |
| 2026-12-13 | Phase 14: #197 (playtest kit), #199 (hi-fi), #198 (chat) for Reece's #31, #35, #43 |
| 2026-12-13 | Phase 15: approved Reece's #200 and set up the Windows demo tools |
| 2026-12-13 | Phase 15–16: demo blocked on Supabase org access; #201 chat filters for Reece's #54 |
| 2026-12-13 | Phase 16: #202 report and block for Reece's #49 |
| 2026-12-14 | Phase 16: #203 chat filter settings for Reece's #51 |
| 2026-12-14 | Phase 17: Supabase link and demo clips in place, demo started with both replays live; IVS still pending verification |
