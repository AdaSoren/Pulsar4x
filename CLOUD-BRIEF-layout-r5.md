# Cloud brief: colony layout round 5 (Pulsar4X)

You are working in the cloud on branch `layout-r5-base` of AdaSoren/Pulsar4x. Work on a new branch `layout-r5` off it. Commit often (author AdaSoren <ada-se5a@mail.grokbot.com>, no Co-Authored-By trailers). Do NOT edit `.github/`, `lib/DamageSim3D` or `lib/OrbitalMath`. If `git push` fails (403 or workflow scope), write `git bundle create /tmp/layout-r5.bundle layout-r5-base..layout-r5` and say so in your final message along with the commit list.

Read first: `AGENTS.md` (repo root), the notes it points to, and the plan `Pulsar4X/docs/plans/colony-layout-r5-plan.md` (Decisions 1-11 are binding).

## Goal
Make colony layouts look like a real, built town on real terrain, using the game's existing facility models, with simple rules that can't contradict each other.

## Do, in this order
1. **Every facility gets a reserved plot of known size** (Decision 10). Derive each facility type's footprint (length, width, height) from its existing 3D model (`ColonySite3DBuilder` / facility templates). Produce a table of footprints in the report. If a footprint is huge, prefer building taller over wider where the template allows; list oversized ones rather than silently shrinking.
2. **Layout = packing known rectangles** (Decisions 7, 8). A complex (spaceport + yard + airfield, shared runway) is one big footprint placed on one edge of the colony; the town grows away from it in the other three directions. Reserve plots at founding. No background/placeholder/lazy-sizing system: delete the special cases this replaces. NPCs follow the same rules.
3. **Earthworks** (Decisions 9, 11). Replace `GroundGrid.Level`'s "lowest pad wins on shared grid points" in `Pulsar4X.Client/Rendering/ColonyGroundPatch.cs`. Cut/fill each plot's true turned footprint (not its axis-aligned bounding box) to its pad height; slope ground between neighbouring plots; retaining wall only where the slope is too steep; grade roads into the slope so each entrance is level with its road. Add entrance nodes to facility models if needed; a model may include a bit of driveway/car park to join the road. Use a finer ground grid under the town if needed. Result: no building standing on a platform of walls on gentle ground.
4. **Map close-up uses the real facility models.** The close-up (`ColonyGroundPatch` / `ColonyPatchSkin`) currently draws generic boxes; build each plot's building from `ColonySite3DBuilder` (same as designer preview, 3D layout view and sieges). Add a drift test that fails if the close-up and `ColonySite3DBuilder` disagree on a facility's footprint/height.
5. Known bugs to fix in the same pass: north-edge stripes in the 3D ground; the ~2.5 s ground bake (aim < 300 ms warm); in the v6-small layout a regional road crosses the runway; roads must not cross lakes (keep that fix).

## Rules
- Before changing a number or a test, check how the system actually works; flag any overlapping/contradictory systems in the report instead of stacking fixes.
- Tests: run focused tests for this work plus the FastCheck category (`dotnet test Pulsar4X/Pulsar4X.Tests --filter "Category=FastCheck"`). Don't run the whole suite. Two spice-harvester ArmyTests already fail on the base; ignore them.
- Visual check is mandatory: render the 3D colony close-up (near and close) for at least three layouts (small, mid, large incl. a hilly site) before and after, save PNGs under `Pulsar4X/docs/screenshots/layout-r5/`, and look at them yourself. 2D previews alone don't count.
- Save compatibility is not needed.

## Final message
Branch/commits (or bundle path), footprint table, what changed per item 1-5, test counts, screenshot paths, anything you couldn't do, and any overlaps you found.
