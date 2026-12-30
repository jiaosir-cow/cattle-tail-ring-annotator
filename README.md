<p align="center">
  <a href="https://www.cowmata.com/">
    <img src="assets/brand/company-logo.svg" height="48" alt="YuanShangYuan"><img src="assets/brand/cowmata-pro.svg" height="48" alt="COWMATA Pro">
  </a>
</p>

<h1 align="center">cattle-tail-ring-annotator</h1>

<p align="center"><b>Offline single-page HTML annotator for tail-root nine-axis IMU recordings.</b></p>

<p align="center">
  <a href="README.md"><b>English</b></a>
  &nbsp;·&nbsp;
  <a href="https://www.cowmata.com/"><b>COWMATA Pro</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/jiaosir-cow/cowtail"><b>CowTail</b></a>
</p>

<p align="center">
  <img alt="mode" src="https://img.shields.io/badge/mode-offline%20HTML-2ea44f">
  <img alt="browser" src="https://img.shields.io/badge/browser-Chrome%20%7C%20Edge-1f6feb">
  <img alt="channels" src="https://img.shields.io/badge/IMU-9--axis%20%2B%20temp-555555">
  <img alt="sampling" src="https://img.shields.io/badge/sampling-50%20Hz-555555">
</p>

Standalone manual annotation page for tail-root sensor JSON and synchronised barn video. All files stay on the local machine. For the desktop suite with installer and model-assisted labelling, see [COWMATA Pro](https://www.cowmata.com/).

## Quick start

1. Open [`annotator.html`](annotator.html) in Chrome or Edge.
2. Enter the annotator ID and protocol version in the top bar.
3. Load the nine-axis JSON file and the matching MP4 video.
4. Align the video clock once, annotate on the waveform timeline, and run the pre-export check before saving CSV.

An earlier dark-theme build is preserved as [`annotator_legacy.html`](annotator_legacy.html). Full step-by-step instructions are in [`USER_GUIDE.md`](USER_GUIDE.md); operational state and event definitions are in [`ANNOTATION_PROTOCOL.md`](ANNOTATION_PROTOCOL.md).

Convert H.265/HEVC or surveillance PS recordings to H.264 MP4 locally if the browser cannot decode them directly. Check the resting resultant acceleration readout (`~1 g`) before starting and switch the raw accelerometer divisor (`4096` vs `8192`) if required.

## Capabilities

| Feature | Behaviour |
|---|---|
| Playback | Shared playhead across video and nine-axis waveforms (`0.25×`, `0.5×`, `1×`, `2×`, `4×`) |
| Alignment | Sync by video filename timestamp, burned-in corner clock, or manual frame pin; offset is saved in metadata |
| Labels | Mutually exclusive state intervals and overlapping point or interval events, each with evidence source and confidence |
| Agreement (IRR) | Compares two blind-annotated project files by interval IoU and point tolerance, reporting event F1 and frame-level Cohen's $\kappa$ |
| Export | Metadata-headed `events.csv`, `events_meta.json`, project JSON, and a BORIS-style `events_BORIS.csv` table |

Input JSON fields: `version`, `device`, `create_time`, and base64 `imu` (`temperature` and `motion` buckets are plotted automatically when present).

## Shortcuts

Shortcuts are inactive while typing in an input field.

| Key | Action |
|---|---|
| `Space` | Play / pause |
| `[` `]` | Step one video frame backward / forward |
| `←` `→` | Move playhead by `100 ms` (`1 s` with `Shift`) |
| `+` `-` | Zoom timeline in / out |
| `f` | Fit full recording |
| `n` `p` | Jump to next / previous high-activity segment |
| `Esc` | Cancel open interval |
| `Delete` / `Backspace` | Delete selected annotation |
| `Ctrl+Z` / `Ctrl+S` | Undo / save project JSON |
| Single label key (`0`–`9`) | Start/end interval or drop point event |

## Notes

- No data leave the browser and no account is used. For dual-annotator blind labelling, each annotator saves a separate project JSON and compares both files locally via **Compare (IRR)**.
- Unexported work for the active `(device, create_time)` recording is cached in browser `localStorage` for crash recovery on the same machine.
- Before CSV export, the page flags reversed bounds, out-of-range timestamps, intervals shorter than the class minimum duration, overlapping states, unlabelled state gaps (`> 2 s`), and unaligned video.

## Licence

All rights reserved; contact the corresponding author for reuse permissions. The COWMATA name and the files in [`assets/brand/`](assets/brand/) remain company brand assets.

## Contact

Xiangqing Zhang (corresponding author) — jiaosirty@stu.yau.edu.cn
