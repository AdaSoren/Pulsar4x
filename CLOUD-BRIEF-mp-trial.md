# Cloud brief: Pulsar4X multiplayer trial merge (item 76 / K1)

Branches on AdaSoren/Pulsar4x (origin):
- `mp-trial-base`: snapshot of team DevBranch `a22177c20` plus this brief. **Work on a new branch `mp-trial` off it.**
- `mp-experiments-snap`: snapshot of upstream `MultiplayerExperiments` at `0721083c8` (120 commits squashed into one; their subjects are listed in `CLOUD-MP-COMMITS.md` on this base branch).
- Both share the parent commit `mp-common-ancestor` (a snapshot of their real common ancestor `2639226ff`), so `git merge` gets a proper 3-way base. `.github/` on all of these is the mirror's own; never change it.

## Rules
- Read `AGENTS.md` first. Match surrounding code, prefer plain code, remove code the change replaces.
- `git fetch origin mp-trial-base mp-experiments-snap && git switch -c mp-trial origin/mp-trial-base && git merge --no-ff origin/mp-experiments-snap`. Resolve conflicts, then keep committing on `mp-trial`. Commit as AdaSoren <ada-se5a@mail.grokbot.com>, **no Co-Authored-By or other AI trailers**. When done, push `mp-trial` to origin; if pushing fails (403 or workflow scope), `git bundle create /tmp/mp-trial.bundle mp-trial-base..mp-trial` and attach the bundle, listing commits.
- You are explicitly asked to commit and push this work branch. Do not push to any other branch or repository.
- Do NOT edit `.github/`, `Pulsar4X/lib/DamageSim3D` or `Pulsar4X/lib/OrbitalMath`.
- NPCs follow the same rules as the player. Save compatibility is not needed.
- Before changing a number or a test, check how the system actually works. Flag overlapping or contradictory systems (two ways of doing the same thing after the merge) in the report instead of stacking fixes.
- Tests: Release builds, focused tests for areas touched plus `--filter "TestCategory=FastCheck"`. Don't run the whole suite. Run dotnet from a directory outside the repo. Report all failures, including pre-existing ones. Don't disable tests.
- Update `Pulsar4X/docs/agent-notes.md` (collaborative "we" language).
- Don't stall on small questions: pick a default, note it, list questions with defaults at the end.
- Remove `CLOUD-BRIEF-mp-trial.md` and `CLOUD-MP-COMMITS.md` in your final commit.

## Context
DevBranch has moved a long way (about 406 commits since the common ancestor) while MultiplayerExperiments added about 120: browser UI, a host console, host-only games, new empires on join, and more. Expected conflicting files include EngineGameServer.cs, Game.cs, GameSetup.cs, Ledger.cs, InProcessAdapter.cs, SMWindow.cs, GlobalUIState.cs and docs/agent-notes.md; there will be more semantic conflicts beyond textual ones.
DevBranch recently added `Game.IsHumanFaction(...)` everywhere and `Game.HasHumanFaction`, replacing older player-faction checks; the multiplayer branch has its own notion of human/host factions. **Unify on one human-faction check** rather than keeping both. DevBranch currently lets only the host's events pause the clock; the multiplayer branch's game-setup rules (pause options chosen at setup) should decide this after the merge. If an NPC faction becomes human, its AI should stop.

## What we want
1. A clean trial merge of MultiplayerExperiments into DevBranch's current state, keeping DevBranch's behaviour for single player. Where the two branches do the same job differently, keep one shared way and flag the choice.
2. **Hide all multiplayer UI by default.** Add one setting, tucked away in the game settings (an advanced/experimental section, off by default), that turns the multiplayer UI on: host/join menus, host console, browser-UI entry points, multiplayer setup options and any multiplayer-only windows or buttons. With it off, single player looks as it does on DevBranch today. Engine/server code can stay; it's the UI that's hidden.
3. Build everything (the solution, including any new projects from the branch) in Release.
4. Focused tests for conflicted areas plus FastCheck, and whatever multiplayer tests the branch added. If practical headlessly, run a hosted in-process game with two human factions joining and a few days of game time, and report what happened.

## Final summary
- Branch and commits or bundle path.
- How each conflict was resolved (file by file, one line each), and the overlaps found and which side won.
- Where the hide-multiplayer setting lives and what it hides.
- Build result, test counts and failures, the two-human hosted run result.
- What to test, and questions with defaults.
