# Cloud brief: Pulsar4X new ship designer, phase 1 (TRIAL)

You are working in the cloud on branch `ship-designer-v2-base` of AdaSoren/Pulsar4x, a snapshot of team DevBranch at `1d863c0de` plus the agreed design plan from `76b7bea14` and this brief. Work only on a new branch `ship-designer-v2` off it.

This is a **trial**. We agreed on 2 Jan 2027 to build a new 3D ship designer from scratch, taking what works from the existing designers. The new designer will replace the old ship designer on this trial branch, with one set of rules and clean templates. There is no toggle between designers and there are no per-mode drafts. The old designer remains on DevBranch until we merge. Keep this work on `ship-designer-v2`; do not merge it anywhere.

**This job is phase 1 only:** the in-memory data model for groups, stacks, arrangement, roll, rotate and offsets; a one-time conversion from the existing parts list; the shared placement pipeline that records a per-part trace of each step, implemented through step 9; and tests. No UI is needed for this phase. Do not build the hull loft yet. The full plan is `Pulsar4X/docs/plans/ship-designer-v2.md`; later phases there are context only.

## Rules
- Read `AGENTS.md` (repo root) first. Match the surrounding code, prefer plain code, and remove code that this change replaces. This job is the task to do; don't switch to another item in the work queue.
- Work only on `ship-designer-v2`: `git fetch origin ship-designer-v2-base && git switch -c ship-designer-v2 origin/ship-designer-v2-base`. Commit often as AdaSoren <ada-se5a@mail.grokbot.com>, with **no Co-Authored-By or other AI trailers**. You are explicitly asked to commit this work, which overrides the general note in AGENTS.md for this task only.
- Do not merge, and do not change `ship-designer-v2-base`, DevBranch, Master or any repository other than AdaSoren/Pulsar4x.
- Do NOT edit `.github/`, `Pulsar4X/lib/DamageSim3D` or `Pulsar4X/lib/OrbitalMath`.
- Leave the player-built **hull sections** mode (designed by BehindCurtain) untouched. Do not delete it or merge it into the new designer. We will compare both on the same ships once the new designer works and then decide. You may read its code and reuse existing maths without changing its behaviour. Leave the ground designer alone too.
- NPCs follow the same rules as the player. Put the pipeline in GameEngine so the designer, server, stock ships and NPCs can all use one shared calculation, without giving NPCs placement exceptions.
- Check how the system actually works before changing a number or a test. Flag any overlapping or contradictory systems in the report instead of stacking fixes or silently changing them.
- No save compatibility is needed; don't spend effort keeping old saves or old saved designs loading.
- Build and test in Release (`-c Release`). Run only focused tests for the new work and any existing code you changed, plus FastCheck. Don't run the whole suite. Don't run a baseline pass on the untouched base; known pre-existing failures are listed in `Pulsar4X/docs/agent-notes.md`. Run dotnet from a directory outside the repo (`Pulsar4X/global.json` pins .NET 10):
  - `dotnet test <repo>/Pulsar4X/Pulsar4X.Tests/Pulsar4X.Tests.csproj -c Release --filter <ClassName>`
  - `dotnet test <repo>/Pulsar4X/Pulsar4X.Tests/Pulsar4X.Tests.csproj -c Release --filter "TestCategory=FastCheck"`
  - Report all failures, including ones that look pre-existing. Don't disable tests to get a pass. Don't tag slow tests as FastCheck; only quick invariant checks belong there.
- JSON mod data: edit basemod only if needed, and leave sol-trade unchanged. This phase should not need template changes.
- Write design docs and `Pulsar4X/docs/agent-notes.md` in collaborative language ("we", "if we want").
- Don't stall on small, reversible questions: pick a sensible default, note that it is a default, and list questions with defaults in the final summary.
- Delete temporary code before finishing. Remove the root file `CLOUD-BRIEF-ship-designer-v2.md` in your final commit.

## Current code
Paths below are relative to `Pulsar4X/`. Check the current code before using these; the suggestions are starting points.

- `GameEngine/Ships/ShipDesign.cs`: `ShipDesign.Components` is the ordered list of component designs and counts. `ShipDesign.Layout` holds one layout; `RefreshLayout`, `GetOrCreateLayout`, `Relayout` and `RelayoutInListOrder` compute it with the old solver.
- `GameEngine/Ships/ShipDesignLayout.cs`: `OwnSizeOf` gives component dimensions, and `SlotInputs` expands each row into slots with `ShipFactory.SlotIdFor` ids, keeping `ListOrder`. `Solve` is the old solver. `StackOf` rediscovers stacks from positions; store groups explicitly instead.
- `GameEngine/Ships/Layout/LayoutInputs.cs`: `LayoutSlotInput`, `CoreCategory`, `LayoutMountKind`, `LayoutSettings` and `LayoutHullInput`.
- `GameEngine/Ships/Layout/LayoutRules.cs`: `ClassifyKind` is the starting point for inside/outside classification; `EffectiveArc` gives no-go zone sizes (later phase). Sensors and the bridge need to be treated as exterior in the new designer.
- `GameEngine/Ships/Layout/ShipLayout.cs`: `SlotPlacement` mixes several partial 3D fields (`RotationDeg`, `TiltDeg`, `RadialDeg`, `Spine`, `SideBySide`, `Pose`). Don't build the new model on more of those.
- `GameEngine/Ships/Layout/LayoutStyle.cs` and `LayoutStyleRules.cs`: existing gaps between parts and default layout settings. Reuse sensible existing gap values.
- `GameEngine/Ships/Hulls/HullPose.cs`: exact 3D poses (`Position`, `Fore`, `Up`, and `Rotate`, `Place`, `Turn`). `GameEngine/Ships/Hulls/HullEdits.cs` has even radial spacing. Use these without changing hull sections.
- `GameEngine/Ships/Layout/AutoLayoutSolver.cs`, `SpineMounts.cs`: old auto layout. Three separate arrangement controls exist today: internal deck or side-by-side (`ShipDesignLayout.SetSideBySide`, `SlotPlacement.SideBySide`), the design-wide engine cluster (`LayoutStyle.EnginesSideBySide`), and solar mounts (`ShipDesign.SetSideMountSlots`). The new per-stack arrangement replaces all three.
- `Pulsar4X.Tests/Layout/LayoutTestData.cs` has test helpers for layout slots and designs.

The old auto layout still runs the game during this early phase. Leave it working until a later phase can replace and delete it. This is only a temporary build step: **do not add a designer toggle, a mode field, alternate drafts, or a fallback from the new pipeline to the old solver.** Don't delete the old code yet either, because that would break the game before the new designer can run it.

## Coordinate frame
Everything is 3D, starting from the centreline on an XYZ grid. There is no 2D plan in the new designer.

- Use metres and the existing ship frame: +X is the nose, −X is the stern, +Y is port, −Y is starboard and +Z is up. The X axis is the centreline (Y = 0, Z = 0).
- Angles around the centreline: 0° port, 90° up, 180° starboard, 270° down.
- Stations come in a much later phase (vertical main axis, short and squat, rings within rings). Don't implement them now.

## What we want

### 1. In-memory data model
- The parts list is strict: the first row is at the front and the last is at the back. Reordering the list is the only way for two groups to swap places. Every part obeys this, including guns, sensors and solar panels.
- Each list row is one locked group. A row with one copy is a single part; a row with several copies is a stack.
- Each stored group has a stable group id, its row and ordered slot ids (with each part's component and size available to the pipeline), arrangement, spacing, `RollDeg`, `RotateDeg`, fore/aft offset, vertical offset, and whether the player pinned it. Derived results hold an exact 3D pose for every part.
- **Arrangement:** most stacks can be **radial** or **in a line**.
  - Radial copies are evenly spaced, 360°/n apart, each facing outward. Rings of 3 or 5 are valid even though roll uses 45° steps. Spacing is the radius.
  - In a line, copies form mirrored pairs on either side of the centre, starting along Y at zero roll. An odd copy stays centred. Spacing moves the mirrored copies closer together or further apart.
  - Shuttle bays stay centred and cannot be rolled. A part whose template forbids stacking doesn't offer the choice. Record the reason in the trace.
  - Cargo holds **can** roll. A later phase checks their doors and fixes them as needed, for example with a door passage through the skin. Don't refuse a cargo roll.
- **Movement:** a single part moves only forward/back (X) and up/down (Z), with no sideways move. A stack moves as one locked group: forward/back, and in/out by changing spacing. Copies never move independently.
- **Automatic versus manual:** automatic rules only choose starting positions. Any manual edit pins the whole group; releasing a group ("Place it automatically") returns only that group to automatic placement. Never move neighbours out of the way or silently displace another part.
- **Edits** apply to the whole group or not at all. Provide engine-level operations for moving, setting arrangement, rolling, rotating, releasing and reordering, so the later UI can call them. Reordering carries every group's manual settings along as offsets from its new automatic position. If a carried offset cannot fit, keep the pin and record what was limited; never clear settings silently.
- Invalid input (missing or duplicate slots, negative or non-finite spacing, non-finite offsets, roll outside 45° steps, rotate outside 90° steps, members that disagree) must be reported clearly. An initially invalid design can still return its trace and errors; it cannot be built until fixed.
- The same input must give the same output. Use deterministic ordering.

### 2. Roll and rotate
- **Roll** turns the **whole stack**, radial or in a line, around the ship's centreline, in 45° steps (0, 45, 90, …, 315). Each part keeps its orientation relative to the rest of the stack, so radial solar panels still point outward. A pair of side-by-side tanks rolled 90° ends up one above the other. For a rolled line, the in/out spacing follows the rolled line. The hull itself does not roll.
- Single parts do not roll, because rolling around the centreline would move them off their plane.
- **Rotate** turns each part about its own radius line, the line from the ship's centreline out through that part, in 90° steps (0, 90, 180, 270). It doesn't move the part's centre or change its outward face. Its directional no-go box starts tangential (around the ring) and turns to forward, the other tangential direction, then aft. All copies rotate together. Mirrored twins in a line rotate as mirror images, so a forward box on one is a forward box on the other.
- A part on the centreline has no radius line: use +Z, turned by the group's roll, as its rotate axis. A single part can rotate about its own vertical axis.
- Engines point aft. Rolling an engine stack around the centreline keeps them pointing aft; if an engine would no longer point aft, report an error.

### 3. One-time conversion
Add a conversion from an existing `ShipDesign` to the new model. Keep list order and carry over arrangements where they map, then let the new pipeline compute positions. Report any previous arrangement, position or angle that could not be carried over. Converting the same input twice must give identical results, and conversion must not mutate the source design. Don't change stock templates or switch existing game layouts in this phase.

### 4. Shared placement pipeline and trace
One pipeline runs for every edit and, later, for stock ships and NPCs. It records a trace entry **for each part at each step**: step number, plain-language rule, status (**applied**, **overridden**, **failed**, or **not applicable**), the resulting position or size where relevant, and any blocking part. The UI in a later phase will only read this trace and never recalculate placement separately.

Steps, in order:
1. **Read the list.** Expand rows front to back into slots and groups, with each part's size. Fail on missing or duplicate slots.
2. **Classify inside or outside.** Decide whether the main hull wraps the part. Bridge/cab, turrets, sensors, engine bells, solar panels, radiators and antennas are exterior; Hardened Command Rooms stay internal.
3. **Choose the arrangement.** Pick radial or in a line for each stack, or use the player's choice.
4. **Set the starting fore/aft position.** Place groups front to back in list order with the normal gap.
5. **Set the starting cross-section position.** Put a single part on the centreline and spread a stack into its arrangement. The bridge starts on top.
6. **Apply manual movement and pinning.** Apply fore/aft and vertical offsets and spacing; record overridden automatic choices.
7. **Apply roll.** Turn the whole group around the centreline.
8. **Apply rotate.** Turn each part about its own outward axis.
9. **Check list order and neighbours.** Verify that groups are still front to back.

Later phases add: 10 fit and smooth the hull; 11 mount exterior parts; 12 generate fairings, doors and supports; 13 check containment and overlaps; 14 create and check no-go boxes; 15 finish and compute mass. Keep these numbers stable. If you include later steps in the trace, mark them not applicable because they are not implemented yet; never report them as applied.

- A fore/aft move stops at the neighbouring list rows. Internal groups themselves do not overlap along X and stop against neighbouring internal groups. Exterior groups stop against neighbouring exterior groups that share their side of the skin. Exterior parts keep their centre between the centres of the groups before and after them in the list, but may sit on the skin above an internal neighbour's span. Engines keep to the tail when they are last in the list.
- Exterior parts in this phase only get provisional 3D positions; phase 2 mounts them on the hull.
- Moving or editing into a neighbour stops the whole group at the last valid position. Reject an invalid roll, rotate or arrangement change and keep the previous state. Show the blocking part in the trace. Cargo door blocking is not a reason to reject a roll.
- If a step fails, later steps still record what they can, so the trace shows the whole sequence.

### Out of scope
UI changes, hull rings and lofting, mounting exterior parts on the skin, fairings, doors, supports, full 3D no-go validation, persistence and export, damage, removing the old designer, and stations. Don't add speculative code for these beyond a simple way to add later pipeline steps.

## Tests
Add focused NUnit tests under `Pulsar4X/Pulsar4X.Tests/Layout/` covering:
- An empty design, single parts, and stacks of 2, 3 and 5 in both radial and linear arrangements.
- Strict front-to-back list order, including guns, sensors and panels.
- Single parts cannot move sideways; mirrored copies move together; the odd member stays centred.
- Roll at 45° and 90° for radial and linear stacks; radial panels still face outward; a side-by-side pair rolled 90° becomes one above the other; cargo holds can roll; single parts and shuttle bays cannot roll.
- Rotate in 90° steps leaves centres and outward faces unchanged, and mirrored twins stay mirrored.
- Pinning, releasing one group, stopping at neighbours without moving them, and reordering while keeping manual settings.
- Deterministic conversion, including converting twice.
- Trace order, one entry per part per step, and applied, overridden, failed and not-applicable statuses, including later steps continuing after a failure.
- Invalid values are reported.
- NPC and player inputs give the same result through the shared pipeline.

Run your new test classes individually, plus any existing classes covering shared code you change (for example `DesignerListOrderTests`, `LayoutArrangementTests` or `RadialGroupingTests` if you touch their code), then FastCheck. Don't run broad subsystem filters. No screenshots are needed because there is no UI.

Update `Pulsar4X/docs/plans/ship-designer-v2.md` briefly to say what phase 1 implemented, and add a short note to `Pulsar4X/docs/agent-notes.md` if appropriate.

## Finish with a git bundle
Pushing from the cloud is expected to fail with 403. Don't rely on pushing. Always finish by creating a git bundle.

1. Commit all work, remove `CLOUD-BRIEF-ship-designer-v2.md` in the final commit, and check that `git status` is clean.
2. Check that none of your commits contain Co-Authored-By or other AI trailers: `git log --format=full origin/ship-designer-v2-base..ship-designer-v2`.
3. Create the bundle containing only your new commits:
   `git bundle create /tmp/ship-designer-v2-phase1.bundle origin/ship-designer-v2-base..ship-designer-v2`
   If that range doesn't resolve, use the base branch's commit hash instead of `origin/ship-designer-v2-base`, or create a local `ship-designer-v2-base` ref at that commit, keeping the same range.
4. Verify it: `git bundle verify /tmp/ship-designer-v2-phase1.bundle` and `git bundle list-heads /tmp/ship-designer-v2-phase1.bundle`.
5. Attach the bundle file to your final message so we can download it, and list the commits. Don't commit the bundle itself.

## Final summary
- Branch and commits, and the bundle path.
- What changed: the data model, conversion, placement pipeline and trace.
- Test counts and failures, saying which known failures still fail and which are new.
- Overlapping or contradictory systems found.
- Anything left for phase 2.
- Questions, each with its default (up to about 5).
