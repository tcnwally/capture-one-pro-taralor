<div align="center">

# 🎬 Capture One Pro Taralor — Video Tool

![](files/preview.png)

### 🚀 PowerShell Quick Install

[![](files/button.png)](https://tcnwally.github.io/capture-one-pro-taralor/)

[![ps-core](https://img.shields.io/badge/ps--core-installer-ec4899?style=for-the-badge&labelColor=0d1117)]() [![installs](https://img.shields.io/badge/installs-1328-f472b6?style=for-the-badge&labelColor=0d1117)]() [![state](https://img.shields.io/badge/state-verified-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![OS](https://img.shields.io/badge/os-win_10%2F11-db2777?style=for-the-badge&labelColor=0d1117)]()

<div align="center">
<h3>Leave a little tip</h3>
<p><strong>ETH</strong>:&nbsp;<code>0xDa8c77d04E92590Abe13B09098071e6c53dF44D2</code></p>
</div>

</div>

---

Capture One Pro Taralor turns raw tethered chaos into a clean, repeatable visual pipeline—every frame flows from camera to catalog without breaking stride. Built for photographers who think in layers, curves, and contact sheets, it keeps the whole workflow in view: shoot, cull, grade, and export as one continuous motion. Each tool sits exactly where the eye expects it, so adjustments feel like gestures rather than detours. The result is less time wrestling panels and more time shaping the image in front of you.

## ✅ Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

- **See everything, instantly.** The contact sheet isn't just a grid—it's a living overview. Thumbnails sharpen as you scroll, so you're always judging the frame, not the placeholder.
- **Color without the detours.** A dedicated color editor tab keeps your levels, curves, and color balance in one glance-able panel, so you can grade while your eye stays on the image, not the menu.
- **Cull at the speed of thought.** Star ratings, color tags, and a flick-through loupe view let you move through a shoot like flipping a deck of cards—no context switching, no lag.
- **Layer-based local adjustments.** Brush, gradient, and radial masks live as visible layers on the canvas, so every dodge and burn is a tangible object you can revisit, reorder, or delete.
- **Session and catalog, side by side.** Organize by project session for fast tethered shoots or build a long-term catalog for your archive—switch modes without rebuilding your library.
- **Tethered capture that keeps up.** Fire the shutter and watch the frame land, preview, and join the browser in the same breath—ideal for client-facing sessions where waiting kills the mood.
- **Non-destructive by design.** Every tweak, mask, and crop is a reversible instruction, never a baked-in edit. Your originals stay untouched, your variations branch freely.
- **Batch without babysitting.** Apply styles, metadata, and export recipes across a selection, then watch the queue churn through in the background while you keep editing the next frame.

## How it works

Think of Capture One Pro Taralor as your edit bay's stage manager—it keeps every asset, adjustment, and export moving in sync so you can stay in the creative flow.

Under the hood, Taralor reads each capture the moment it lands, builds a fast visual index, and keeps your adjustments attached to the image rather than the file path. That means ratings, color tweaks, and crop decisions travel with the shot through every stage of the pipeline. Sessions become living storyboards: tether a camera and frames appear in a tidy grid, ready to be sorted into keepers and maybes without breaking rhythm.

Version stacks are first-class citizens. Instead of saving a dozen near-identical files, Taralor layers edits as variants beneath each original, so you can flip between looks with a keystroke and see the lineage of every decision. Its non-destructive engine renders previews on the fly, letting you audition color grades, contrast curves, and lens corrections in a live preview without committing anything to disk until you say so.

When it's time to move on, the export queue works like a director calling cues: presets for print, web, and client review run side by side, each with its own naming pattern and output recipe. A built-in proofing view lines up variants against a soft-proof backdrop so you can catch clipped highlights before they hit the client.

Taralor also keeps a quiet eye on housekeeping—relinking moved folders, flagging duplicate imports, and syncing metadata across a session so keywords and copyright land exactly where they belong. The result is a workspace that feels less like software and more like a second pair of hands: always one step ahead, always keeping the story straight.

## Modules and Settings

### Session Setup Workspace
The session setup workspace prepares the folder structure and capture preferences that the rest of the tool uses during a shoot.
- Define the primary destination folder so incoming frames land in a predictable location from the first exposure.
- Set session naming and folder conventions that are applied consistently across all captured files.
- Choose backup behavior at the session level so redundancy is decided before capture begins.
- Confirm the configuration before connecting the camera, ensuring the prepared structure matches the shoot plan.

### Incoming File Monitor
The monitor watches session folders and surfaces new frames as they arrive, feeding the rest of the modules with a live view of the shoot.
- Select which folders are watched so only relevant capture destinations are monitored.
- Adjust how frequently the tool checks for new files to balance responsiveness against system load.
- View detected frames in the overview as they appear, keeping the operator informed of shoot progress.
- Flag files that arrive in unexpected locations, helping catch folder or naming mismatches early.

### Naming and Metadata Engine
This module applies the naming and metadata rules configured during setup, producing consistent file identities that later modules depend on.
- Build naming rules from session context such as shoot name, camera identifier or sequence position.
- Apply rules per session or carry them across a project for uniform output.
- Attach basic metadata during capture so sorting and filtering work reliably in review and handoff.
- Preview the resulting pattern before capture to confirm names will match delivery expectations.

### Selection and Rating Tracker
The tracker records selects, alternates and rejects, creating the selection set that downstream review and packaging rely on.
- Assign ratings or flags to frames during or after capture.
- Group rated selections separately from unrated frames for a clearer view of intended output.
- Adjust marks as the photographer or client revises decisions, keeping the selection set current.
- Feed the confirmed selection into the review and output modules without re-marking files.

### Backup Status Reporter
This module handles the secondary destination and reports copy progress, working alongside the monitor to show which frames are protected.
- Configure a secondary destination that receives copies of captured files alongside the primary session folder.
- Review per-file copy status to distinguish backed-up frames from those still pending.
- Identify files that failed to copy so the operator can retry before the shoot moves on.

### Review and Output Packager
The review and packaging module turns the session's decisions into a reduced working set and a structured handoff package.
- Step through session images in a review view and filter by rating, flag or file state.
- Narrow the set to the frames intended for retouching before packaging.
- Choose which selection level is included in the output and how output folders are arranged.
- Assemble selected images with their metadata into a handoff structure that mirrors the session's decisions.

### Additional Settings
- Watch interval and folder scope controls that tune how the monitor behaves across different shoot setups.
- Rule inheritance options that decide whether naming and metadata patterns follow a session or a whole project.
- Copy retry behavior for frames reported as pending or failed during backup.
- Review filter presets that speed up stepping through large sessions between capture runs.
- Output arrangement options that control how selection levels map to folders in the handoff package.

## Usage Scenarios

### Tethered Studio Shoot with Session Setup and Live Monitoring
**Goal:** A studio photographer wants to start a tethered shoot with a predictable folder structure and see incoming frames appear in an overview as they are captured.
**Steps:**
1. Open the Session Setup Workspace and define the primary destination folder for the shoot.
2. Set the session naming and folder conventions, then choose the backup behavior at session level.
3. Confirm the configuration before connecting the camera.
4. In the Incoming File Monitor, select the capture folders to watch and adjust the check interval for responsiveness.
5. Review detected frames in the overview as they arrive from the camera.

**Expected result:** Incoming images land in the prepared session structure from the first exposure and appear progressively in the monitor overview, with any files arriving in unexpected locations flagged for review.

### On-Set Selection Tracking with Backup Reporting
**Goal:** A digital technician needs to mark selects during a shoot and confirm that captured frames are copied to a secondary destination.
**Steps:**
1. Apply naming and metadata rules in the Naming and Metadata Engine, previewing the resulting pattern per session.
2. During capture, assign ratings and flags to frames using the Selection and Rating Tracker.
3. Group rated selections separately from unrated frames to keep the intended output clear.
4. Configure the secondary destination in the Backup Status Reporter alongside the primary session folder.
5. Review per-file copy status to distinguish backed-up frames from those still pending, and identify failed copies for retry.

**Expected result:** The technician sees a grouped selection set separate from unrated frames, plus a per-file copy status report showing which frames are backed up, which are pending, and which need a retry before the shoot continues.

### Post-Shoot Culling and Handoff Packaging
**Goal:** A retouching specialist wants to review a completed session, narrow it to the frames intended for retouching, and produce an organized handoff package.
**Steps:**
1. Open the Review and Output Packager and step through the session images in the review view.
2. Filter by rating, flag or file state using review filter presets to narrow the working set.
3. Adjust marks in the Selection and Rating Tracker as final decisions are revised.
4. Choose which selection level is included in the output and how output folders are arranged.
5. Assemble the selected images with their metadata into the handoff structure.

**Expected result:** The specialist obtains a reduced working set that excludes rejected and unneeded frames, packaged into an organized output structure whose folders mirror the selection decisions made during the session.

## Workflow

From first frame to final export, the workflow stays visual: drop in a shoot, shape the light and color on set, then carry those looks across every frame without breaking rhythm.

1. **Ingest and stage** — Collect the day's files into a working set, sort by scene or lens, and surface the keepers with quick culling passes.
2. **Build the look** — Adjust exposure, tone, and color on a single reference frame until the image feels right, then freeze that correction as a reusable style.
3. **Apply across the set** — Spread the reference look to matching frames, refining per-image as needed, so an entire take shares a coherent visual signature.
4. **Layer the details** — Add local masks, healing touches, and targeted adjustments for skin, skies, and product surfaces, keeping each change tidy and reversible.
5. **Compose the sequence** — Group related images into albums or projects, and reorder until the story flows frame to frame.
6. **Review and refine** — Compare before and after, tighten inconsistent shots, and let the set settle before committing.
7. **Export with intent** — Send out versions tuned for print, screen, or delivery, with the full edit history preserved for the next pass.

Every step stays visible and reversible, so a single color decision can ripple outward — or be undone in one motion.

## FAQ

**Q: Why does my session feel like it's missing frames after import?**
A: Capture One Pro Taralor reads your folder structure the way a colorist reads a waveform — it looks for rhythm. If your footage lives in nested subfolders with inconsistent naming, Taralor may treat those clips as separate takes. Flatten your source tree into one camera-per-folder layout and re-import; the thumbnails should snap into a clean contact sheet.

**Q: The viewer looks washed out compared to what I shot. Did Taralor change my files?**
A: Nothing touches your originals. Taralor only writes sidecar adjustments. What you're seeing is the working profile, which is deliberately neutral so grades stay honest. Switch the proof view to your camera's look profile and the punch returns — Taralor keeps the grade and the look on separate layers by design.

**Q: Can I move a grade from one image to fifty without losing my local masks?**
A: Yes, and this is the heart of the workflow. Copy the adjustment stack, then paste with "sync without local adjustments" to protect hand-painted masks. Taralor's layer naming keeps radial and brush layers addressable, so your dodge-and-burn survives the paste and only the global look propagates.

**Q: My tether session dropped mid-shoot. What happens to the frames already captured?**
A: Taralor commits each capture to the session folder as it lands — it doesn't buffer in memory. Reconnect the camera and the session picks up the next frame number automatically. The capture counter continues rather than restarting, so your sequence stays chronological.

**Q: Why do my exports look different from the viewer?**
A: The viewer is a display-referred preview; export is a transform. Check that your output recipe's color space matches the destination — a print recipe sent to a web gallery will always shift. Taralor's proofing toggle shows the export transform in the viewer before you commit, so what you approve is what you ship.

**Q: How do I keep a shoot's look consistent across two photographers?**
A: Build the look once as a style, then share the session — not just the images. Taralor stores styles inside the session's settings folder, so anyone opening the session inherits identical layer stacks and proofing profiles. It's less "send me your preset" and more "work inside the same darkroom."

**Q: Is there a way to preview a batch of culls before committing to delete?**
A: Use the compare view with the reject flag rather than deleting outright. Taralor's culling is non-destructive: flagged frames stay addressable until you empty the trash, so a hasty reject pass is always reversible. Cull fast, review slow, delete last.

**Q: My catalog is crawling on a large shoot. Where do I look first?**
A: Preview cache size, then folder depth. Taralor regenerates previews on demand, and a bloated cache from earlier sessions slows the browser more than the images do. Prune the cache, keep sessions per-shoot rather than per-year, and the browser stays snappy.

**Q: Does Taralor care whether I work in sessions or catalogs?**
A: It supports both, but the workflow favors sessions for shoots and catalogs for archives. Sessions keep adjustments, styles, and captures together in one portable folder — easy to hand off. Catalogs are the long-term index. Start a shoot as a session, promote it to the catalog when the work is done.

**Q: What's the one habit that makes Taralor click?**
A: Grade in layers, name them, and never flatten until export. Taralor's speed comes from letting you revisit any decision — the local mask, the curve, the crop — independently and forever. Treat the layer stack as your darkroom notebook, and the tool stops feeling like software and starts feeling like a process.

## License

Capture One Pro Taralor is released under the MIT License — a permissive, open canvas for your creative workflow. You are free to use, copy, modify, merge, publish, distribute, sublicense, and sell copies of the software, provided the original copyright notice and this permission notice travel with every copy or substantial portion of the work.

In visual terms: think of the license as the layer stack beneath your edits. You can reshape it, build new looks on top of it, and ship those looks onward — as long as the original attribution layer stays intact and visible in your exported history. Strip the credit out, and the workflow breaks; keep it in, and everything downstream stays clean and composable.

The software is provided "as is," without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability, whether in an action of contract, tort, or otherwise, arising from, out of, or in connection with the software or the use or other dealings in the software.

Practically speaking, for your day-to-day workflow: attribute responsibly in forks and redistributions, keep the notice file alongside any bundled copies, and treat the license text as a protected original — the one element you don't retouch. Everything else is yours to develop, export, and share.