# Cloud brief: Pulsar4X item 47 R6, raise bridges instead of sinking the hull, and one hull outline everywhere

You are working in the cloud on branch `item47r6-base` of AdaSoren/Pulsar4x, a snapshot of team DevBranch at `a22177c20`. Work on a new branch `item47r6` off it.

## Rules
- Read `AGENTS.md` (repo root) first. Match the surrounding code, prefer plain code, and remove code that this change replaces.
- `git fetch origin item47r6-base && git switch -c item47r6 origin/item47r6-base`. Commit often as AdaSoren <ada-se5a@mail.grokbot.com>, with **no Co-Authored-By or other AI trailers**. When done, push `item47r6` to `origin`. If pushing fails (403 or workflow scope), run `git bundle create /tmp/item47r6.bundle item47r6-base..item47r6` and attach the bundle, listing the commits in your final message.
- You are explicitly asked to commit and push this work branch, which overrides the general note in AGENTS.md for this task only. Do not merge, and do not push to `item47r6-base`, DevBranch, Master or any repository other than AdaSoren/Pulsar4x.
- Do NOT edit `.github/`, `Pulsar4X/lib/DamageSim3D` or `Pulsar4X/lib/OrbitalMath`.
- NPCs follow the same rules as the player. Use one shared calculation.
- Before changing a number or a test, check how the system actually works. Flag overlapping or contradictory systems in the report instead of stacking fixes.
- Save compatibility is not needed.
- Tests: Release builds, focused tests for the code you changed plus `--filter "TestCategory=FastCheck"`. Don't run the whole suite. Run dotnet from a directory outside the repo. Report all failures, including ones that look pre-existing. Don't disable tests.
- Update `Pulsar4X/docs/agent-notes.md` (collaborative "we" language).
- Don't stall on small questions: pick a default, note it, and list questions with defaults in the final summary.
- Delete temporary measurement code before finishing. Remove the root file `CLOUD-BRIEF-item47r6.md` in your final commit.

## Background (item 47 R5, just merged)
`Pulsar4X/GameEngine/Damage/ShipSceneBuilder.Bridge.cs` wraps the lower block of an exposed Command Room (fore, dorsal, port, starboard) in the shared hull so only the raised cab shows. To expose the cab it **lowers the hull roof / nose down to the lower block's roof**, then ramps and fairs the skin back up to neighbouring parts. On large hulls (Expanse Xerxes, Donnager, Truman, Morrigan) this sinks a visible recess / jagged folds into the armour around the cab, especially on the map. The designer, map (`GameEngine/Api/GameProjector.cs`, `ShipMapModels.cs`) and armour mass use this hull. Tests: `Pulsar4X.Tests/BridgeHullWrapTests.cs`, `Damage/HullWrapTests.cs`, `ShipPartFigureTests.cs`; preview renders in `CloseUpShipPreviews.cs`.

## What we want
1. **Never sink the hull for a bridge.** Instead of lowering the roof to the lower block, **shift the bridge up** (outward from its mounted face) so its lower block's top sits at or just above the surrounding hull roofline and the cab stands proud above the unbroken skin. The hull around the bridge keeps the height its other parts need: no recess, no hole, no folds. Remove the roof-lowering and the fairing passes that only existed to repair it.
2. **Dorsal bridges may stack.** If a dorsal Command Room would otherwise float or leave a gap, it can sit on top of another smaller component underneath (the hull wraps both). Pick a sensible rule for which part it stacks on and document it; don't change the design's part list.
3. Fore bridges: keep M1's behaviour (the nose closes in front of the whole lower block), but by extending/raising, not by lowering the nose roof.
4. Side bridges: same principle, shift outward rather than pulling the side skin in.
5. Hardened (internal) Command Rooms stay fully enclosed and unchanged.
6. **One hull outline everywhere (M2).** The 2D layout contour still includes only part of a straddling bridge, and the separate damage armour plates are still extruded from that 2D plan outline, so they can differ from the 3D hull. Make the 2D plan outline and the damage armour plates derive from the same wrapped hull used by the designer, map and armour mass (check `LayoutValidator`, `DesignModel3D`, `ShipArmorDamageDB`, `DamageService`, `SimpleDamageEngine`, `DamageResultApplier` for where plates and contours come from). One source of truth; remove the duplicate outline code.
7. Check the earlier hull wrapping pass still excludes straddling parts correctly now that bridges move, and that spine panels and dorsal parts placed before the bridge pass still line up.

## Checks
- Re-render the close-up previews (designer and map) for the Freighter (fore, dorsal, port, starboard, hardened bridge), Expanse Xerxes, Tachi, Donnager and Truman, before and after. Look at them yourself: the skin around each cab must be smooth with no recess. Commit nothing from the renders except any test fixtures that already exist; attach or list the PNGs.
- Armour mass and Δv table for every stock ship in WarpTech, EarlyTech and Expanse scenarios, before (a22177c20) and after.
- Tests: update `BridgeHullWrapTests` so a bridge never lowers the hull below the height the neighbouring parts need, add a test that the 2D outline, the damage plates and the 3D hull agree, then focused tests plus FastCheck.

## Final summary
- Branch and commits, or the bundle path.
- How bridges are now placed (raise/stack rule), and how the outline and plates are unified.
- Screenshot paths, the mass/Δv table, test counts and failures, overlaps found, what to test, and questions with defaults.
