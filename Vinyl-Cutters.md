# USCutter MH721 MK2 Vinyl Cutter

**Cutting vinyl with Inkscape and Inkcut**  
*Hackerspace equipment guide*

> [!TIP]
> **The 30-second version:** Load and square the vinyl, set the origin, open a cut-ready SVG, convert everything to paths, preview in Inkcut, run a small test cut, then send the job. Stay with the machine until it finishes.

This guide assumes the attached touchscreen Raspberry Pi, Inkcut device profile, USB/serial connection, and cutter are already configured. Members should **not** change the device, port, protocol, baud rate, or calibration unless authorized.

## Before you begin

- Use only approved cuttable material. Never cut metal foil, unknown materials, or anything with adhesive exposed to the blade carriage.
- Keep fingers, hair, jewelry, sleeves, tools, and drinks away from the moving carriage and feed rollers.
- Inspect the blade holder, cutting strip, pinch rollers, and work area. Stop if anything is loose, damaged, or contaminated.
- Use scrap or the machine's test area before committing a large piece of material.
- Do not leave the cutter unattended while it is moving.

> [!CAUTION]
> **Emergency stop:** Use **Pause/Offline** if the cut is merely going wrong. Use **Reset** or power off if material jams, the carriage strikes something, or motion is unsafe. A partial job cannot normally be resumed reliably.

## What makes a cut-ready file?

The cutter follows **vector paths**; it does not understand a photograph as an outline. Every line sent to Inkcut is a path the blade may trace.

| Check | What to do in Inkscape |
| --- | --- |
| **Page size** | Set the document page to the intended physical size and use real units (in or mm). |
| **Text** | Select text and use **Path > Object to Path**. Keep an editable copy elsewhere. |
| **Shapes and strokes** | Use **Path > Object to Path** where needed. A thick visible stroke is still normally one centerline unless converted with **Path > Stroke to Path**. |
| **Images** | Use **Trace Bitmap** or redraw the outline, then delete or hide the original raster image. |
| **Groups and clones** | Ungroup repeated selections; unlink clones if Inkcut does not import them correctly. |
| **Overlaps** | Use Path operations deliberately. Overlapping outlines can create duplicate cuts. |
| **Stray objects** | Select All, zoom to selection, and remove tiny or off-page objects. |

## Standard cutting workflow

1. **Open your file.** Use **File > Open** in Inkscape. Confirm the units and physical dimensions before touching the cutter.
2. **Prepare the artwork.** Convert text and required objects to paths. Remove duplicate, hidden, stray, and unnecessary paths. Save an SVG copy.
3. **Load the vinyl.** Raise the pinch rollers, feed the vinyl from the back, and keep it straight. Place pinch rollers only over the grit-roller sections, then lower the levers.
4. **Give the roll slack.** Pull enough material from a roll for the entire job. The cutter should not have to drag a heavy roll during cutting.
5. **Square and track.** In **Offline/Pause** mode, feed the material forward and back over roughly the job length. Reposition it if it walks sideways or wrinkles.
6. **Set the origin.** Jog the blade to the lower-right starting corner of the usable material, leaving a small margin. Press **Origin** according to the posted machine setup. Return the cutter to online/ready mode.
7. **Send to Inkcut.** Select the paths to cut. Use **Extensions > Cutter/Plotter > Inkcut** if the extension is available. If it is not, save the SVG and open it directly in the standalone Inkcut application.
8. **Check the preview.** Verify orientation, scale, copies, spacing, and that the design fits within the loaded material. If the preview looks wrong, cancel and fix the SVG.
9. **Run a test cut.** Use the cutter's **Test** function in an unused corner. Weed the test: the vinyl face should separate cleanly while the backing remains intact except for, at most, a faint mark.
10. **Cut the job.** Confirm the machine is ready and press **Device > Send to device** in Inkcut (often `Ctrl+P`). Keep one hand near **Pause/Offline** and watch the first portion of the cut.
11. **Unload and clean up.** When motion has fully stopped, raise the pinch rollers and remove/cut off the used section. Weed at the designated bench, return tools and material, and leave the machine ready for the next member.

> [!WARNING]
> **Do not "fix" a bad test by cranking up force.** Too much exposed blade or force cuts the backing and damages the cutting strip. Blade depth is mechanical; members should adjust only the approved user controls and ask a steward before changing the blade holder.

## Starting settings and test-cut logic

Material, blade condition, blade angle, detail size, and machine condition all matter. Use the posted hackerspace profile first. The MH-series manual identifies **100 g force** and **16 in/s** as general starting points, not universal correct settings.

| Test result | Likely cause | Next action |
| --- | --- | --- |
| **Vinyl will not weed** | Force too low, blade tip damaged, or too little blade exposure | Increase force only in small approved steps; repeat the test. Ask a steward if several steps do not help. |
| **Backing is cut deeply** | Force too high or too much blade exposed | Reduce force. If it persists, stop and have the blade depth checked. |
| **Corners lift / tiny detail tears** | Speed too high, dull blade, excessive force, or artwork too intricate | Slow down, simplify/enlarge the design, and test again. |
| **Cut depth varies across width** | Pinch/feeding issue, damaged cutting strip, or blade holder problem | Stop. Recheck roller placement and material flatness; report damaged hardware. |

## Inkcut preview checklist

Before sending the job, verify:

- [ ] Only the intended paths appear.
- [ ] Dimensions match Inkscape and the real-world target.
- [ ] The design is **not mirrored** unless making heat-transfer vinyl.
- [ ] Rotation and material width are correct.
- [ ] Copies and spacing are intentional.
- [ ] The origin/start corner leaves a safe margin.
- [ ] The configured MH721 device is selected; port/protocol/baud settings have not been changed.

## Common problems

| Symptom | What to check |
| --- | --- |
| **Nothing happens after Send** | Check cutter power and Online/Ready state, USB cable, and that the correct saved device is selected. Do **not** recreate or edit the port profile. Restart Inkcut once, then ask a steward. |
| **Inkcut shows nothing / rejects selection** | Objects are not paths, the selection is empty, groups/clones remain, or the extension is incompatible. Save as SVG and open it directly in standalone Inkcut. |
| **Wrong size** | Check document units, `viewBox`/page scale, and Inkcut job scale. Cancel before cutting; never "eyeball" a compensation. |
| **Unexpected extra lines** | Look for duplicate paths, overlapping outlines, hidden layers, or thick strokes treated as centerlines. |
| **Vinyl walks sideways** | Material is not square, pinch rollers are misplaced, roll has no slack, or the job is too long for the current loading. **Pause immediately.** |
| **Machine scribbles / runs toward an edge** | **Pause or reset immediately.** Treat it as a bad origin, bad bounds, or communication/configuration problem; do not resend unchanged. |
| **Jagged or lifted cuts** | Slow the machine; check the test cut, blade condition, material adhesion, and design detail. |

## Heat-transfer vinyl (HTV)

> [!IMPORTANT]
> **Mirror the design.** For typical HTV, mirror horizontally before cutting because the design is applied face-down. Load the material with the **carrier/shiny side down** unless the material's instructions say otherwise.

- Do not use ordinary adhesive-vinyl assumptions for HTV pressure, loading, or weeding.
- After cutting, follow the material maker's time, temperature, pressure, peel, and fabric-compatibility instructions at the heat press.

## End-of-job checklist

- [ ] Cutter has stopped and is left online/ready as locally required.
- [ ] Usable vinyl is returned neatly; scraps go in the correct bin.
- [ ] Blade holder, pinch rollers, and cutter settings were not left altered.
- [ ] Weeding tools and cutting tools are returned.
- [ ] Problems, jams, damaged strips/blades, or repeated bad tests are reported and labeled.
- [ ] Your SVG is saved somewhere other than the shared touchscreen desktop if you need it later.

## Configuration notes

| Setting | Known-good value |
| --- | --- |
| Inkcut device/profile |  |
| Connection / port |  |
| Protocol / baud |  |
| Usable cutting width |  |
| Default vinyl speed / force |  |
| HTV speed / force |  |
| Blade type / offset |  |
| Steward contact |  |

## References

- USCutter, **MH Series manual** - control panel, loading, test cuts, speed, and force.
- **Inkcut project documentation and tutorial** - path selection, Inkscape extension, preview, device control, and sending jobs.
- **Inkscape documentation** - paths, object-to-path, stroke-to-path, bitmap tracing, and extensions.

---
