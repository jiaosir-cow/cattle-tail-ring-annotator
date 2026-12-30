# User Guide

Step-by-step workflow for [`annotator.html`](annotator.html). The page runs offline in Chrome or Edge with zero installation. Operational behaviour definitions are listed in [`ANNOTATION_PROTOCOL.md`](ANNOTATION_PROTOCOL.md) and appear as hover tooltips on every label in the palette.

Workflow: **Load JSON -> Load MP4 -> Align once -> Select label -> Annotate -> Check integrity -> Save project -> Export CSV.**

---

## 1. Setup

Fill two fields in the top bar before annotating:

- **Annotator**: name or ID written into every exported row and project file for inter-rater reliability (IRR) tracking.
- **Protocol**: ethogram version tag (e.g. `v1`). Increment this tag whenever a class boundary or minimum duration rule changes.

Verify the **Acc raw/** divisor (`4096` vs `8192`). On a stationary segment, the **Resting |a|** tag in the top bar should read close to `1.00 g` (highlighted in green). If `4096` reads `~2.1 g` and `8192` reads `~1.05 g`, switch to `8192` before annotating; the chosen divisor is recorded in exported metadata.

---

## 2. Loading files

Click **Open 9-Axis JSON** to load the sensor recording and **Open Video MP4** to load the matching barn video. The header displays device ID, JSON version, sample count, duration, empirical sampling rate, packet-loss gap count, and maximum gap duration. Packet-loss gaps are rendered as broken segments on the waveform canvas.

Waveforms occupy the main pane and reference video sits on the side; drag the vertical splitter to resize.

---

## 3. Time alignment (once per session)

Sensor JSON carries absolute timestamps (`create_time`, UTC+8 display) while MP4 video uses a relative timeline. Align them using one of three methods:

1. **By filename**: parses `YYYY-MM-DD HH_MM_SS` (or `HH_MM_SS`) directly from the MP4 filename.
2. **Corner clock**: pause on a clear video frame, enter the burned-in `HH:MM:SS.mmm` timestamp (UTC+8), and click **Set Frame**.
3. **Pin Frame = Playhead**: position the video and the IMU playhead on the same sharp motion event (e.g. a manual sync tap) and click **Pin Frame=Playhead**. Use the `±0.1 s`, `±1 s`, and `±10 s` buttons for fine adjustment.

Once aligned, scrubbing either the video timeline or the waveform canvas moves both together. Note that alignment applies a single constant offset; over multi-hour recordings, independent camera and IMU crystal drift (`~1–2 s/h`) should be re-checked near the end of the clip.

---

## 4. Two-pass annotation

1. **Pass 1 — States**: mutually exclusive background states (`resting`, `walking`, `grazing`, `head nodding`) should tile the continuous timeline without gaps (except across packet-loss dropouts). Either press a label's hotkey twice while playing to mark onset and offset, or drag directly across the waveform canvas.
2. **Pass 2 — Events**: discrete or transient behaviours (`active mount`, `tail up`, `urination`, `posture transition`, `calving`) overlay on top of states and may overlap one another. Point anchors (`sync anchor`) are placed with a single click in their swimlane or a single hotkey press.
3. **Boundary refinement**: in the swimlanes below the waveforms, drag a segment's left or right edge to trim onset/offset, drag its body to shift the interval, or press `Delete` to remove it.

---

## 5. Evidence source and confidence

For each row in the event table, record:

- **Evidence**: `Both`, `Video only`, or `Curve only` — indicates whether the behaviour is discernible from the nine-axis waveform alone, video alone, or both.
- **Confidence**: `High`, `Medium`, or `Low` — flags ambiguous intervals for sample down-weighting or stratified reporting.

---

## 6. Pre-export check

Clicking **Export CSV** runs an automatic check for reversed timestamps, out-of-range bounds, intervals shorter than the class minimum duration, overlapping states, unlabelled state gaps (`> 2 s`), and unaligned video. Review any warnings before confirming export.

---

## 7. Blind dual-annotation and IRR

Give a second annotator the same JSON and MP4 without sharing the first annotator's project file. Once both `annotation_project.json` files are saved, click **Compare (IRR)** and select both files:

- Verifies that `device` and `create_time` match before computing metrics.
- Computes event-level F1 (greedy matching at configurable interval IoU, default `0.50`, and point tolerance, default `1000 ms`) and frame-level Cohen's $\kappa$ (`100 ms` grid).
- Exports `IRR_report.csv` (`\kappa > 0.80` strong, `0.60–0.80` acceptable, `< 0.60` revise ethogram definitions and re-annotate).

---

## 8. Saving and export files

- **Save Project** (`annotation_project.json`): stores label definitions, alignment offset, and annotations. Reload via **Load Project**, then re-select the local JSON and MP4 files.
- **Export CSV** (`events.csv` + `events_meta.json`): full annotation table with relative milliseconds, sample indices, reconstructed UTC+8 wall-clock timestamps, evidence source, confidence, and session metadata.
- **Export BORIS CSV** (`events_BORIS.csv`): downstream-compatible six-column table (`Observation id`, `Behavior`, `Behavioral category`, `Start (s)`, `Stop (s)`, `Duration (s)`).
