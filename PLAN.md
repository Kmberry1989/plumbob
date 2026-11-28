# Plumbob — build-on plan

Source: the user's pasted export (Plumbob, Sims-style builder, React + Three.js r171,
v54-patched, patches v52–v57 appended as classic scripts on top of the minified bundle).
Working copy: `~/workspace/plumbob/plumbob-v55-fixed.html`
Original (untouched): `~/workspace/user/files/Pasted_text.txt`

## v55 fixes (applied 2026-11-28, in the working copy only)

1. **Room 1 door** — default lot is an 8×8m square (walls −4..4) with no door.
   Split the south wall (z=4) into two wall segments (4→0.5 and −0.5→−4) plus a
   1m `type:"door"` segment (0.5→−0.5) at the centre. Grounded in the code:
   room detection counts a door segment on the room boundary as `hasDoor`,
   the navmesh builder skips `type:"door"` segments, and the renderer draws
   two door panels for a door segment. Door corridor (x −1..1, z 2..4) kept clear.
2. **Pet count sync** — React state has Mochi (cat) + Biscuit (dog), but the
   V5.7 Pet Collection panel reads `window.hkPets`, which v52 initialised to `[]`,
   so it showed 0 / "No pets yet". Seeded `window.hkPets` in the v53 patch via
   `hkCreateCustomPet('cat','tabby','#f5e6d3','Mochi')` and
   `hkCreateCustomPet('dog','labrador','#c49a6c','Biscuit')` — the exact shape
   the v53 panel renders (species, breedName, trait, state, habitat, needs).
   Note: a preset household also has a third cat, Sesame — deliberately NOT
   seeded, because Sesame is not in the live household.
3. **Furnish Room 1** — starting lot had 6 objects (sofa, TV, bed, cat tower,
   dog bed, phone). Added 8, verified zero footprint overlaps against the
   catalog sizes, door corridor clear: dining table + 2 chairs, fridge, desk,
   litter box, food bowls, plant. Total 14 objects. Money left at $20,000
   (starting-lot furniture is not deducted, same as the original 6 objects).

## How to keep building on this (do NOT rewrite from scratch)

- The game is a minified React bundle + appended patch scripts. Edit by
  surgical string replacement on unique anchors (each anchor verified to
  occur exactly once), never by hand-editing minified code blind.
- New features go in a NEW patch script (`hk-v58-patch`, etc.) appended before
  `</body>`, in the v52–v57 style — that keeps the bundle intact and the
  change reviewable. Only touch the bundle for default-lot data (walls,
  objects, Sims, pets, money).
- After every change: upload, open live in a browser, check the Rooms panel,
  pet count, and footer wall/object counts. A served file is not proof —
  the live interaction is.

## Next steps, in order (pick one per round)

1. **Permanent home** — the remote-storage link expires (Nov 30, 2026 ~02:26 EST).
   Put the file in a repo + GitHub Pages, or a Muse web artifact, so the link
   stops expiring. Keep `Pasted_text.txt` as the v54 original.
2. **Live-mode door test** — Sims walk through the new door in Live mode;
   confirm no "Blocked doorway!" flag and the navmesh count changes.
3. **Save/Load round-trip** — Save exports JSON (walls/objects/pets/money);
   confirm the door + 14 objects + 2 pets survive a Load, and that the
   pet panel still says 2 after a Load (it re-seeds only when `hkPets` is empty).
4. **Second room** — split Room 1 with an interior wall + door into
   bedroom / living room; rooms then get separate moodlets.
5. **Create Sim + Live needs** — Sims currently idle; wire Live-mode needs
   (hunger → fridge/dining table, fun → TV, energy → bed) to the new furniture.
6. **Lots** — Restaurant / Mall / Park / Vet lots exist as presets; make the
   Map travel actually switch the lot instead of only the Home lot being live.

## Known quirks (do not "fix" without Kyle's tap)

- The v52 `hkCreatePet(type, name)` signature and the v53 `hkCreateCustomPet`
  signature disagree; the old pet panel's Adopt button calls the old shape.
- The trailing DOM in the file is a serialized snapshot (pet count 0, "No door");
  React re-renders on load, so live state is what counts, not the snapshot text.
- Money: starting furniture is free (preset-style). Deducting furniture cost
  would change the economy — ask first.

## v58 quiet start (2026-11-28, Kyle: "Remove all the random things that pop up at the beginning")

Start-up popup inventory (all timed, no user action):
- React banner "Fixed & Enhanced!" (on load, until Got it)
- Pet Collection V5.7 panel (~1s, always visible, covered the Rooms card)
- Old v52 Pets panel (~1.5s, shows at 3s when pets exist)
- Material Variants panel (auto-open ~2.5s)
- Presets panel (auto-open ~3.2s)
- Color Tint panel (auto-open ~3.5s)
- NOT at load: the "Camera Move Tool" toast (only when a build tool is unselected)

Fix = new appended patch script `hk-v58-patch` (no bundle edits):
- Banner dismissed via its own Got it button (poll + click).
- The three panels' createUI calls are gated for the first 10s unless they
  follow a tap/keypress, so the auto-opens are skipped but FAB taps and
  keyboard T/P still open them.
- Both pet panels hidden on load; a single green Pets FAB (bottom-left)
  toggles the Pet Collection panel back. The old v52 panel stays hidden
  (superseded by v53).
- FABs (tint/presets/pets) stay visible — they are the way back in.

## v59 FAB cleanup (2026-11-28, Kyle: yes to cleaning up the overlapping buttons)

Root cause: v55 injectFAB and v56 updateFABV56 both created a button with
id "hk-tint-fab" at right:20px. The v56 one (52px, opens Material Variants,
restyled to sparkle by v57) sat hidden under the v55 one (48px, opens Color
Tint); the Presets button crowded them at right:80px. Two buttons shared one
id, so getElementById only ever found the first.

Fix = new appended patch script `hk-v59-patch` (runs at 2.5s + 5s, idempotent):
identifies the two duplicate-id buttons by icon/DOM order, then gives each
tool its own id, icon and slot — Tint (palette) right:20px, Variants
(sparkle) right:80px, Presets (box) right:140px, all 48x48 with 12px gaps.
Each keeps its original toggle behaviour; the Presets button is only moved.
Keyboard T still toggles the Variants panel (pre-existing v56/v57 behaviour).

## v60 FABs above footer (2026-11-28, same cleanup, fixing what the v59 check caught)

The v59 live check found two things v59 missed:
- The footer is 68px tall (Sim chips, Clear Lot, Live button) and the FABs at
  bottom:20px sat inside it, covering Clear Lot / the Live button. All four
  FABs now sit just above the footer at bottom:88px.
- The old v52 Pets panel flashed back: v52 has a 1s interval that sets its
  display to block whenever pets exist, racing v58's hide loop. v60 injects
  `#hk-pet-panel{display:none !important}` so it stays hidden for good (the
  v53 Pet Collection panel is the live one).
- What v59 DID get right: three separate buttons, each opening its own panel
  (Tint -> Color Tint System V5.7, sparkle -> Material Variants V5.7,
  box -> Material Presets V5.7). The "Build + Lots" card is the app's own
  right-sidebar help, not a popup — left alone.

## v61 one live button per tool (2026-11-28, same cleanup, fixing what the v60 check caught)

The v60 live check's clean retest (after a reload) confirmed: quiet load, and
all four buttons open the right panel. But it also caught a leftover the
earlier checks missed:
- The file's static HTML snapshot already holds TWO hk-tint-fab buttons and
  v55 adds a third. v59 renamed two; the leftover static palette button is
  dead (its JS onclick was never serialized) and still sat at bottom:20px on
  the footer, covering the Live button. v61 removes every extra tint button,
  keeping the one live button v59 rewired. It runs late (6s/9s) so it never
  fights the v55-v59 creation chain.
- The Pet Collection panel opens at bottom:20px and covers its own paw button,
  which has no close X, so it can't be toggled shut. The panel now opens at
  bottom:150px, leaving the paw button visible and clickable.
- Note for future checks: the cloud browser reuses tabs across tasks, so a
  check's first load can inherit open panels from the previous check. Judge
  the quiet load only after a fresh reload with nothing open.

## v62 paw beside the sidebar (2026-11-28, Kyle: "Move the paw right of the sidebar")

The left sidebar is 300px wide and `hidden md:flex` (gone below 768px, so
phones have no sidebar). The paw at left:20px overlapped its lower Rooms
rows on desktop. v62 measures the sidebar's real right edge and puts the paw
20px to its right when the sidebar is visible, left:20px when it is not, and
moves the Pet Collection panel with the button so they stay together.
Re-checked on a timer and on resize.
