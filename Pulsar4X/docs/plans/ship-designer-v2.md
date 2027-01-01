# Ship designer v2: 3D placement and ring-loft hulls

Status: plan only, updated 2 Jan 2027. No game code yet. Checked against DevBranch `1d863c0de`. Paths below are relative to `Pulsar4X/` unless they start with `Pulsar4X/`.

**Decided:** the design in this plan was agreed on 2 Jan 2027. Section 14 records the decisions.

## 1. Goal

Build a new ship designer from scratch, taking the parts of the existing designers that work. The player arranges components in 3D along a fixed centreline, and one smooth hull grows around the internal parts. The bridge, turrets, sensors, solar panels and engine bells stay visible on the outside. We build it on its own trial branch, where it replaces the old ship designer. That branch has only one set of placement rules and clean templates. The old designer remains on DevBranch until we merge.

There is no 2D plan in the new designer. Everything is 3D, starting from a centreline on an XYZ grid. One result from one placement pipeline drives the drawing, placement checks, armour mass, supports, map model and damage scene.

## 2. What we keep from each existing designer

| Existing designer | Keep | Replace in the new designer |
|---|---|---|
| Ship auto layout | The ordered parts list in `ShipDesign.Components` (front to back), component sizes from `ShipDesignLayout.OwnSizeOf`, slot inputs from `ShipDesignLayout.SlotInputs`, inside/outside classification from `LayoutRules.ClassifyKind`, no-go sizes from `LayoutRules.EffectiveArc`, and the 3D views and picking in `Model3DView` and `Model3DPicking`. | `AutoLayoutSolver`, `ShipDesignLayout.Solve` and `HullContour`, which build `ShipLayout.ArmorOutlineM`. Remove them once the new designer replaces them, keeping only code that hull sections or the ground designer still need. |
| Player-built hull sections | `HullPose` (`Rotate`, `Place`, `Apply`) for exact 3D poses, the 45° step in `HullAssemblyEditor`, even radial spacing from `HullEdits.Put` and its private `Round`, and oriented 3D overlap checks from `HullAssembly.Overlap`, used without changing the hull sections mode itself. `HullEdits.Roll` turns a part about its joint, so we reuse the step and the maths but roll groups about the ship's centreline. | Nothing for now. Leave the mode untouched until we compare it with the new designer. |
| Ground designer | A 3D view with no plan, the axis arrows (`GroundDesignViewer.PickAndDrag`, `GroundDesignViewer.DrawArrows`), numeric fields and step sizes (`GroundHullEditor.Place`, `GroundHullEditor.StepM`), locked movement of a mount and its parts (`GroundHullEditor.MoveTo`), and "Place it automatically" (`GroundHullEditor.Release`). Use ship-sized steps. | Nothing in the ground designer itself. Extract the shared widget only as far as both designers need. |

Overlaps in the current code:

- **Hull sections.** The existing switch offers Auto layout and Hull sections (`ShipDesignWindow.SetOnSections`). Hull sections, designed by BehindCurtain, also build stations and branched ships with ports, spheres and disks, which a single ring loft does not cover. Hull sections have not yet had a fair trial. We leave that mode untouched on the trial branch: we neither delete it nor merge it into the new designer. Once the new designer works, we compare both on the same ships and then decide. The new designer takes the place of the auto layout, so the existing switch can still open hull sections as before.
- **Arrangement controls.** Three controls exist today: internal deck or side-by-side (`ShipDesignLayout.SetSideBySide`, `SlotPlacement.SideBySide`), the design-wide engine cluster (`LayoutStyle.EnginesSideBySide`, button in `ShipLayoutEditor`), and solar mounts (`ShipDesign.SetSideMountSlots`). The new designer replaces all three with one toggle per stack.
- **List order exceptions.** `ShipDesignLayout.Solve` can let guns, sensors and panels ignore list order to clear fields of fire. `SpineMounts` centres solar rings on the fuel tanks. In the new designer, list order always wins; any such preference is only a starting hint within the group's place in the list.
- **R6.** The separate branch `ada/item47r6-20270101` (commit `5906baed2`) gives the current designer one hull outline. We do not need that slope work for the new hull. We keep R6's separate aerobraking fix (`755f3bb37`, "Aerobraking: finish with the engines when the orbit is too low for another pass").

## 3. Coordinate frame

Use the existing ship frame from `ShipLayout` and `ShipSceneBuilder`, in metres: +X is the nose, −X is the stern, +Y is port, −Y is starboard and +Z is up. The X axis is the centreline, and an empty designer shows it with labelled XYZ axes and a grid through the origin.

Angles around the centreline follow `SlotPlacement.RadialDeg`: 0° port, 90° up, 180° starboard, 270° down. The ground designer's `GroundHullEditor.Place` uses the same axis directions, but measures Z from the floor. On a ship, Z = 0 is the centreline.

## 4. Groups and stacks

- The parts list stays strict: the first row is at the front and the last is at the back. Reordering the list is the only way for two groups to swap places.
- Each list row is one locked group. A row with one copy is a single part; a row with several copies is a stack. Store the group instead of rediscovering it from positions as `ShipDesignLayout.StackOf` does.
- Most stacks offer **radial** or **in a line**. Radial copies sit evenly spaced, 360°/n apart, each facing outward. The count sets this spacing, so rings of 3 or 5 are fine even though roll uses 45° steps. In a line, copies form mirrored pairs on either side of the centre, and an odd copy stays centred.
- Some parts keep a fixed arrangement: shuttle bays stay centred, and a part whose template forbids stacking would offer no toggle. In those cases the rules tab says why.
- Each stored group holds a stable group id, its row and slot ids, arrangement, spacing, roll, rotate, fore/aft offset, vertical offset and whether the player pinned it. Derived positions and orientations are exact 3D poses stored in `SlotPlacement.Pose`.
- Auto rules only choose starting positions. Any manual edit pins the whole group, and "Place it automatically" releases that group only.
- A fore/aft move stops at the neighbouring list rows. Internal groups stop against the neighbouring internal groups. Exterior groups stop against neighbouring exterior groups that share their side of the skin.
- A reorder carries every group's manual settings along as offsets from its new automatic position. If the carried offsets cannot fit, keep the pin and show the settings that were limited in the rules tab; never clear them silently. Today `ShipDesign.RelayoutInListOrder` unpins internal parts and engines and releases exterior parts that no longer fit.

## 5. Move, roll and rotate controls

The widget shows arrows in the 3D view, matching numeric fields and a choice of step size. One drag, one typed value or one button press is one undo step.

| Control | Single part | Stack |
|---|---|---|
| X | Forward and back | The whole locked group forward and back |
| Y | Not available | In and out: mirrored copies move closer together or further apart |
| Z | Up and down | Radial copies also move in and out together; for a line, the same spacing control |
| Roll | Not offered at first | Whole stack around the ship's centreline, in 45° steps |
| Rotate | Each part about its own outward axis, in 90° steps | All copies together, each about its own outward axis, in 90° steps |

For a line that has been rolled, the in/out arrows follow the rolled line.

**Roll** turns the whole stack, radial or in a line, around the ship's centreline. Each part keeps its orientation relative to the rest of the stack, so radial solar panels still point outward. A pair of side-by-side tanks rolled 90° ends up one above the other. The hull itself does not roll.

**Rotate** turns each part about the line from the ship's centreline out through that part. It does not move the part's centre or change its outward face. Its steps are 0°, 90°, 180° and 270°: the no-go box points around the ring (tangential), then forward, then the other way around the ring, then aft. Mirrored twins in a line rotate as mirror images, so a forward box on one is a forward box on the other.

~~~text
ROLL, looking along the centreline           ROTATE, looking down on a panel on top
                                             (the nose is toward the top of the page)

Before:  [panel] --- O --- [panel]           0 degrees:   [zone] <-- [panel]

After 90 degrees:                            90 degrees:       [zone]
                     [panel]                                      ^
                        |                                      [panel]
                        O
                        |
                     [panel]

O = ship's centreline
~~~

A part on the centreline has no radius line. Use the straight-up axis for it, turned by the group's roll.

Today's `SlotPlacement.RotationDeg` and `LayoutRules.IsValidRotation` describe quarter turns in the plan view. The new pipeline replaces them with separate `RollDeg` and `RotateDeg` values per group and validates them itself. `CommandTranslator` and `ShipDesignFromJson.ApplyLayoutPlacements` use the same validation, preserving any existing behaviour that hull sections need.

**Edits are all or nothing.** Build a candidate for the whole group and run the pipeline. For a continuous move, stop the whole group at the first collision and keep the last valid position. For roll, rotate or a change of arrangement, reject the change and keep the previous state, except that rolling a cargo hold is allowed and we check and fix its doors as described below. In either case, show the blocking part in the 3D view and the rules tab. Never move neighbours out of the way. Today `ShipDesignLayout.Settle` pushes overlapping parts along the ship and can let the solver place exterior parts again.

If an initial arrangement or a changed count is invalid, show the proposed group as a red ghost with an error. In particular, an odd count in a line is an error when its rotation makes a no-go box hit a neighbour or the hull. The design can be kept as a draft but cannot be built until the error is fixed.

## 6. Hull ring loft

The hull wraps the internal components.

1. Along X, take stations at the ends of every internal part and at regular intervals between them.
2. At each station, fit a rounded rectangle centred on the centreline around the internal parts there, plus the bulkhead gap and armour thickness. Use the design's side and top/bottom armour thicknesses. Moving an internal part up or down therefore changes the rings; the rings stay centred.
3. Smooth the half-widths and half-heights along the ship. Compute a smoothed profile and keep, at every station, the larger of the smoothed size and the required size. Smoothing only enlarges rings. One number per ship class sets how far smoothing spreads: for example, one value for angular warships and another for boxier freighters.
4. Before the first internal part and after the last, add the chosen nose and tail profile: pointed, rounded or blunt. The tapers start beyond those parts, so a sensor on the nose has room and no block edge defines the snout.
5. Join corresponding points of successive rings into one closed skin. Every ring has the same number of points. Check containment against the actual triangles, which are slightly inside the ideal rounded rectangle, and enlarge the rings if the triangles cut into a part.

Store this one set of rings with the layout result. On the trial branch, it replaces the 2D contour and the separate 3D shaping in `ShipSceneCache.ShapedHull` (`ShipSceneBuilder.Wrap`, `Slopes`, `Mould`, `SmoothNose`). `ShipSceneBuilder.Mould` mostly brings the skin in around parts and then applies an outward-only pass; the new loft does not need either pass. We can reuse the idea of checking the drawn polygon from `HullSection.Unit` and `HullSection.Gauge`, and reuse `HullPokeThrough.Measure` to test the result.

Exterior parts are placed after the hull exists and do not change its rings, so there is no loop between the hull and the exterior parts. An empty design shows only the grid.

## 7. Exterior parts and fairings

- Bridge/cab, turrets, sensors, engine bells and solar panels are not wrapped by the main hull. Use `LayoutRules.ClassifyKind` as the starting point and make an explicit internal/external table for the new designer; radiators and antennas are exterior too.
- The bridge sits on top of the hull in its own fairing. Hardened Command Rooms stay internal. This replaces `ShipSceneBuilder.WrapBridgeInternals`, which wraps the lower block of an exposed Command Room into the main hull.
- Find the skin by intersecting each part's outward ray with the stored rings. The part's base passes through the skin, by enough to reach the inside of the armour, and the main body stays outside.
- Generate a small fairing around the base, blending from the part down to the skin. It must not cover bridge windows, turret barrels or sensor faces.
- Moving a single internal part up or down moves it along Z. Moving a single exterior part up moves it away from the skin, lengthening its base and fairing; moving it down brings it back until only the base passes through.
- Engines mount on the tail and point aft. If a rotated or rolled engine would no longer point aft, show an error.
- This replaces `SpineMounts.HullTop`, which estimates hull height from the 2D outline's half-width, the hull diameter and the height of internal parts.

Supports: generate them from the saved groups, in deterministic order. Today `ShipSupports.Of` calls `ShipSupports.RingsOf`, which infers radial rings from positions. Keep the sizing and mass rules of `ShipSupports.For`, but read the stored arrangement. A fairing can hold an exterior part in place of struts; charge for one or the other, not both. Supports must avoid doors and no-go boxes.

## 8. No-go boxes

Keep the no-go zones for engine exhaust, weapon and sensor arcs, and cargo and shuttle doors. Each zone is an oriented 3D box attached to its part: owner slot, kind, centre in the part's frame, three axes and three half-sizes. The same pose that places the part places its boxes.

What exists now:

- `ShuttleClearance.Zones` and `ShuttleClearance.DockZones` make axis-aligned boxes for shuttle bays, cargo holds and fuel tanks. `ShuttleClearance.AddBoxes` draws them through `Model3DView`. `ShuttleClearance.Blocking` checks a plan footprint plus a height range.
- Engine, weapon and sensor arcs are 2D polygons on DevBranch: `LayoutRules.ArcPolygon`, drawn on the plan by `ShipLayoutShapes.Cones`. We found no existing 3D drawing of those three kinds. For the new designer we create 3D boxes from the same `LayoutRules.EffectiveArc` data and draw them with the same overlay.

Move box generation out of the client so the server and NPC layouts use the same checks. Draw and validate exactly the same boxes.

Rules:

- In a stack, a directional zone starts tangential. Rotate switches it to fore/aft, the opposite tangential direction, or the other fore/aft direction.
- Some current zones point straight out from the part, such as a dorsal scanner's arc and the cargo and shuttle clearance boxes. Turning about the outward radius line also turns the shape of these boxes, but an outward direction stays outward. See the discussion of doors below.
- A zone fails if it intersects another part, another part's fairing, a support, or the hull. Allow the zone owner's own base and the intended opening through the hull for its own door.
- Keep the current rule that cones may cross other cones and docking zones (`LayoutValidator.Validate`).
- Check every count. An odd count in a line is only the case where the centred part makes a tangential zone most likely to hit both neighbours.

### Doors

Current doors assume port and starboard:

- `BayDoorSpans.Of` drops a door without reporting it when the part is tilted or turned across, or when the armour is too far from the door.
- `CargoShuttles.BaysOf` uses the widest side of the 2D outline for both sides of a shuttle bay.
- `CargoShuttles.DockingPointsOf` places docking points at ±Y.

For the new designer, store each door as a 3D point on the skin, an outward normal and an opening size. Generate the skin opening, the door armour plate, the no-go box and the docking points from that one record. Directional side zones are tangential at 0° and fore/aft after 90°. Cargo and shuttle doors currently open outward through the hull (`BayDoorSpans.CargoDoors` gives each hold a door on both long sides). We start by keeping those door passages outward, with Rotate turning the door opening, and review after the first renders whether their zones should instead be tangential.

There are two slightly different descriptions of these zones: a stack's cargo and shuttle no-go zones are tangential or fore/aft, while the starting door implementation keeps the door passage outward through the hull. We should keep the no-go zone directions agreed for stacks and use the first renders to settle how the outward door passage connects to them.

Cargo holds can roll. After a roll or another edit, check their doors and fix them as needed, for example by adding a door passage from the hold through the skin and moving the skin opening and docking points to match. Record any such fix in the trace. If a door still cannot open after fixing it, report an error; do not silently drop the door. Shuttle bays stay centred and unrolled.

## 9. Placement pipeline and rules tab

One shared pipeline runs for every edit, and later for stock ships and NPCs. It records a trace entry for each part at each step: step number, plain-language rule, status (**applied**, **overridden**, **failed**, or **not applicable**), the resulting position or size where relevant, and any blocking part. The UI only reads this trace; it never recalculates placement separately.

Steps, in order:

1. **Read the list.** Expand rows front to back into slots and groups, with each part's size. Fail on missing or duplicate slots.
2. **Classify inside or outside.** Decide whether the main hull wraps the part.
3. **Choose the arrangement.** Pick radial or in a line for each stack, or use the player's choice.
4. **Set the starting fore/aft position.** Place groups front to back in list order with the normal gap.
5. **Set the starting cross-section position.** Put a single part on the centreline and spread a stack into its arrangement.
6. **Apply manual movement and pinning.** Apply fore/aft and vertical offsets and spacing; record overridden automatic choices.
7. **Apply roll.** Turn the whole group around the centreline.
8. **Apply rotate.** Turn each part about its own outward axis.
9. **Check list order and neighbours.** Verify that groups are still front to back.
10. **Fit and smooth the hull.** Build the rings around internal parts and add the nose and tail.
11. **Mount exterior parts.** Put each on the skin with its base through it.
12. **Generate fairings, doors and supports.** Check doors and fix them as needed. Supports generated here must not block doors.
13. **Check containment and overlaps.** Internal parts are inside the armour; parts do not overlap except where a mount or base is meant to overlap.
14. **Create and check no-go boxes.** Include door opening errors and odd-count line errors.
15. **Finish.** Compute armour, fairing and support mass, and return the placements, rings, zones, errors and trace.

Doors and supports need the final hull, and exterior parts need the final hull too. None of them changes the main rings. If a step fails, later steps still record what they can, so the tab shows the whole sequence.

The right-side tab lists these steps for the selected part, numbered and in order. Selecting a part in the list or the 3D view updates it. Selecting a failed entry highlights the blocking part or zone. A "show errors only" filter is optional. Keep `PartInspector` for component stats.

## 10. Saves and templates

On the trial branch, the new designer replaces the old ship designer. Each design has one layout and one set of group settings. Templates and saved designs only describe the new layout; there is no designer-mode field or duplicate layout data.

- Convert each existing design and stock template once: keep list order and carry over arrangements where they map. The new pipeline computes positions. Record any previous position or angle that could not be carried over.
- Saving a built design makes a copy if only its layout changed, since that changes armour and damage.

Current data and changes:

- `ShipDesign.Layout` stays the single layout. Store the new groups there in place of the old layout settings.
- `ShipDesign.RefreshLayout` keeps the old layout when `ShipDesignLayout.SamePlan` says they are the same. Despite its name, `SamePlan` also compares every slot, but it would not compare a new set of group fields unless we add them. Make `ShipDesign.RefreshLayout`, `ShipDesign.GetOrCreateLayout`, `ShipDesign.Relayout` and `ShipDesign.RelayoutInListOrder` use the new pipeline, and compare the full result, including roll, spacing and rings. Preserve the separate hull sections path.
- `ShipDesignEdit.IsDesignChange` does not look at layout at all, so a layout-only edit does not count. Include the new group settings, and make `ShipDesignEdit.SavesAsCopy` save a built design as a copy when its layout changes.
- Extend `ShipLayoutPin` (`Pulsar4X.Api/Commands.cs`) with group id, arrangement, spacing, roll, rotate and offsets. Store hull end profiles once per design in `SaveShipDesignCommand`, `SavedShipDesign`, `ShipDesignBlueprint` and `ShipDesignFromJson.ApplyLayoutPlacements`. Update `FactionProfileLibrary.AutoSaveShipDesign` and its loader, and the save handling in `CommandTranslator`, so no path drops the new fields.
- Replace obsolete layout fields in templates and stock designs when we convert them. Remove the old layout code when nothing needs it, keeping any shared code required by the untouched hull sections mode or the ground designer.
- Reject non-finite values, negative spacing, roll values outside 45° steps, rotate values outside 90° steps, and groups whose members disagree.
- Write groups in list order and slots by ordinal id, as `ShipLayout` and `ShipSceneBuilder` already do. The same input must give the same output.
- `ShipFactory.SlotIdFor` numbers copies of a component design down the list, so removing one copy renumbers later copies. Remap surviving members explicitly to their new slot ids, in the design and in every reference (mounts, doors, supports), instead of leaving settings attached to the old id.
- We do not need to load old saves during development.

To keep early phases small, the in-memory model comes first and full persistence comes in phase 7, before anyone is asked to keep a design.

## 11. Stock ships and NPCs

While we build the early phases, generate previews of stock ships for side-by-side renders: the same ships as the bridge/hull trials (Skiff, Leonidas, Xerxes, Truman and Tynan, plus the starting Freighter), from the front, side, rear, above and a three-quarter view. Get the "before" renders from DevBranch. Compare armour mass and errors as well as appearance.

Once the new pipeline is complete, switch the trial branch's stock ships and NPCs to it, clean up their templates, and remove the old auto-layout rules. NPCs use the same pipeline and the same rules as the player, with no placement exceptions. We merge into DevBranch only after approving the trial.

## 12. Damage and armour

- Build the designer's mesh, `ShipMapModels.Of`, armour plates and both the hull and parts of `ShipSceneBuilder.Build` and `ShipSceneBuilder.BuildForDesign` from the stored rings.
- Today the 2D outline and the 3D hull can disagree. `LayoutValidator.Validate` checks inside, burial and blocked arcs against `ShipLayout.ArmorOutlineM`. The 3D hull is then reshaped by `ShipSceneCache.ShapedHull`. The 2D armour plates in `ShipSceneBuilder` also follow the 2D outline, while `ShipDesign.LayoutArmorMass` measures the 3D hull through `ShipDesign.HullSkinAreaM2`. If an old consumer still needs a 2D outline, derive it as a projection of the new skin and use it only for display or as a derived value.
- Calculate armour mass from the new skin, including nose and tail, with `ArmorFaces.IsTopOrBottom` choosing side or top/bottom thickness. Fairings count as armour and have mass. Never count a door or a fairing overlap twice.
- `docs/plans/hull-sections.md` records that DamageSim3D does not hurt a part when a shot misses the hull and only passes through what stands outside it, including solar panels. A local source checkout of DamageSim3D shows the same rule: `BallisticSolver3D.SolveKinetic` skips module hits while `entered` is false, that is, before the shot has entered the hull. That source checkout was not confirmed to be the same version as the committed library, so test the committed engine before changing it. The plugin also translates the scene into DamageSim3D's own hull and modules (see `docs/plans/damage-damagesim3d-plugin-notes.md`).
- Exterior parts can be hit through their fairing, so putting a part outside is not a free dodge. A hit on a fairing damages or passes through the fairing before reaching the part, and a shot that only hits an exterior part still damages that part. Apply this to kinetic and beam hits. DamageSim3D is a separate library: any change needed there goes through its own repository and `tools/update-damagesim3d.sh`. Check the simple engine as well.
- When an exterior part is destroyed, remove its fairing with it. Include the new rings and fairings in the scene cache keys and scene hash.

## 13. Current conflicts checked

| Current code | What DevBranch does | Change for the new designer |
|---|---|---|
| `GameEngine/Ships/Layout/LayoutValidator.cs`, `LayoutValidator.Validate` | Checks against the 2D `ArmorOutlineM`, with some height checks for overlaps. | New 3D validation in pipeline steps 13 and 14. |
| `GameEngine/Ships/Layout/ShipLayout.cs`, `SlotPlacement.RotationDeg`; `LayoutRules.IsValidRotation` | Only 0°, 90°, 180°, 270° in the plan view. Other current fields (`TiltDeg`, `RadialDeg`, `Pose`) add partial 3D cases. | Per-group roll and rotate, producing exact poses. |
| `GameEngine/Ships/Layout/SpineMounts.cs`, `SpineMounts.HullTop` | Estimates height symmetrically above and below the centreline. | Intersect rays with stored rings. |
| `BayDoorSpans.Of`, `CargoShuttles.BaysOf`, `CargoShuttles.DockingPointsOf` | Port and starboard doors; `BayDoorSpans.Of` silently omits doors that do not open. | 3D doors with normals; fix doors as needed and report those that still cannot open. |
| `ShipDesign.Layout`, `ShipDesign.RefreshLayout`, `ShipDesignEdit.IsDesignChange` | One layout; refresh compares with `SamePlan`; saving ignores layout changes. | One layout stored; refresh uses the new pipeline; saving detects layout changes. See section 10 for the detail on `SamePlan`. |
| `GameEngine/Damage/ShipSceneBuilder.cs`, `ShipSceneBuilder.Mould` | Moulds the skin inward, then uses an outward-only pass around each ring. | Loft smoothing is outward-only from the required size. |
| 2D outline and 3D hull | Different geometry for checks, plates, drawing and mass. | One stored set of rings. |
| `ShipDesign.HullDiameterM` and `ShipDesignLayout.HullFor` | A design can fix its hull diameter. | Ignore a fixed diameter for the new loft and show that in the rules tab. |

## 14. Decisions

All of these were agreed on 2 Jan 2027.

- The hull wraps the components; the player does not pick a hull shape first.
- One smoothness number per ship class.
- The bridge sits outside, on top, with a fairing. Hardened Command Rooms stay internal.
- Build on a separate trial branch, where the new designer replaces the old ship designer, keep R6's aerobraking fix, and render the same stock ships before and after.
- Leave hull sections, designed by BehindCurtain, untouched: neither delete them nor merge them in. Compare both on the same ships once the new designer works, then decide.
- Exterior parts can be hit through their fairing.
- Cargo holds can roll. Check their doors and fix them as needed, for example with a door passage through the skin. Shuttle bays stay centred and unrolled. A door that still cannot open is an error.
- A fore/aft move stops at neighbouring list rows; reordering swaps groups and carries manual offsets along.
- Group edits apply to the whole group or not at all, stopping at the first collision. The odd member of a stack stays centred.
- Auto rules only pick starting positions. A manual edit pins the group, and neighbours are never moved silently.
- Saving a built design makes a copy if its layout changed, since that changes armour and damage.
- Stock and NPC designs use the same single set of rules on the trial branch once the new pipeline is complete.
- Saves and exports store per-group arrangement, spacing, roll, rotate and offsets. Extend `ShipLayoutPin` and `ShipDesignFromJson`, keep deterministic ordering, and remap slot ids when copies are removed.
- Generate supports from saved groups. A fairing can hold an exterior part instead of struts.
- Ship movement steps are 0.1 m, 0.5 m, 1 m and 5 m. The ground designer's steps are 1 cm to 50 cm.
- Exterior parts keep their centre between the centres of the groups before and after them in the list, but may sit on the skin above an internal neighbour's span. Internal groups themselves do not overlap along X. Engines keep to the tail when they are last in the list.
- Roll turns a whole stack, radial or in a line, around the centreline in 45° steps. A line stack rolled 90° turns side-by-side parts into parts one above the other.
- Rotate turns each part about its radius line in 90° steps.
- Single parts do not roll, because rolling around the centreline would move them off their plane; they can rotate about their own vertical axis. A centred part uses +Z, turned by the group's roll, as its rotate axis.
- No 2D plan: everything is 3D from a centreline on an XYZ grid.
- An invalid design can be saved as a draft but cannot be built, as with loose parts in hull sections.
- Every ring is centred on the centreline and symmetric left/right and top/bottom.
- Up/down on an exterior part changes how far it stands off the skin.
- Directional side zones are tangential at 0° and fore/aft after 90°. Start by keeping cargo and shuttle door passages outward, with Rotate turning the door opening (see section 8).
- The rules tab shows every step, including those that do not apply, and has an optional errors-only filter.
- Fairings use the ship's armour and add mass. Destroying an exterior part removes its fairing too.
- The new designer ignores a fixed `ShipDesign.HullDiameterM`, because the hull always wraps the components.
- Stations come in a later phase: rotate the layout so the main axis is up/down, favour short and squat over long, and nest rotationally symmetrical parts inside others, such as rings within rings.

## 15. Build order

Each phase is a small change on the trial branch. Run the focused tests for the phase and FastCheck, in Release, and include a short "what to test" list with each build. Update tests that describe replaced auto-layout behaviour when we replace it. Hull sections and ground designer tests should still pass where shared code changes. Early phases build the new pipeline while the old auto layout still runs the game; this is temporary, with no option to switch between them. Remove the old code as soon as the new designer can take over.

| Phase | Work | What to test | Who |
|---|---|---|---|
| 1 | In-memory data model, conversion from the current list, and the placement pipeline with a trace, through step 9. No UI. | Single parts and stacks of 2, 3 and 5; list order; converting twice gives identical results; trace order and statuses. | Claude Code: self-contained. |
| 2 | Ring loft, basic placement of exterior parts, and showing the new layout in the existing ship designer's 3D view. Render before/after comparisons. | Every internal part is inside the actual mesh after smoothing; all three nose and tail profiles; empty design; compare renders and mass. | Claude Code for the loft and rendering; Ada reviews the renders. |
| 3 | 3D validation and shared no-go boxes, drawn in the 3D view. | Overlaps at different heights; a part rolled 45°; exhaust, weapon, sensor and door zones blocked and clear; odd count in a line. | Claude Code: self-contained. |
| 4 | Move widget, arrangement toggle, roll and rotate, pinning, reordering and undo. | Single part has no sideways move; mirrored copies move together; whole group stops at the first collision; roll keeps solar panels facing out; rotate in 90° steps; reorder keeps offsets. | Claude Code, possibly split into movement first and roll/rotate second; Ada reviews the UI. |
| 5 | Right-side rules tab. | The tab matches the trace for selected parts; applied, overridden, failed and not applicable; clicking an error highlights the blocker. | Claude Code: self-contained after phase 1, best after phase 4. |
| 6 | Doors and docking points, then supports and finished fairings. Split into two jobs if needed: 6a doors, 6b supports and fairings. | Cargo holds can roll; doors are checked and fixed with passages where needed; a door that still cannot open is an error; shuttle bay stays centred; supports follow saved groups; no double mass where a fairing replaces struts. | Claude Code: two self-contained jobs, 6a then 6b. |
| 7 | Saves, copies and export, including slot remapping and change detection. | Round trip through game save, faction profile, blueprint JSON and server command; saving a built design with a changed layout makes a copy; removing a copy keeps the other copies' settings. | Claude Code: self-contained once the data model is stable. |
| 8 | Damage and armour integration, including exterior hits. | Armour mass matches the drawn skin; a shot through the hull hits internal parts; a shot that hits only an exterior part or its fairing damages it, in each damage engine. | Ada scopes it first because DamageSim3D is a separate library; Claude Code can do the game-side scene changes. |
| 9 | Convert stock ships, templates and NPCs to the new rules and remove the old auto layout. Trial review with stock-ship and hull-section comparisons. | Same stock ships before and after; NPC and player designs give the same layout for the same input; templates contain only the new layout fields; hull sections still work unchanged; compare hull sections on the same ships. | Claude Code converts stock data; Ada reviews before we consider merging into DevBranch. |
| 10 | Stations, after the ship designer works. Rotate the layout so the main axis is up/down, favour short and squat stations over long ones, and nest rotationally symmetrical parts inside other rotationally symmetrical parts, such as rings within rings. Branched ships need their own later support too. | A station stands along the vertical axis; nested rings share a centre and do not overlap; roll and the rules trace behave the same way. | Ada scopes it first; Claude Code implements. |

The prototype stays on its own branch until we agree to merge it.
