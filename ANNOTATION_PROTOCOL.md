# Annotation Scope and Operational Definitions

Operational ethogram for synchronised video and tail-root nine-axis IMU annotation. **Primary rule: identify the behaviour in video, place onset and offset boundaries on the 50 Hz IMU waveform.**

Angle, amplitude, and minimum-duration thresholds below are baseline defaults and must be calibrated on pilot recordings before locking a protocol version.

---

## 1. Two-layer hierarchy: States vs Events

- **States** (`grazing`, `walking`, `resting`, `head nodding`) are mutually exclusive and exhaustive across valid sensor coverage. At any valid timestamp, an animal occupies one state.
- **Events** (`active mount`, `tail up`, `urination`, `posture transition`, `calving`) are discrete behaviours superimposed on the active state and may overlap both states and other events (e.g. `tail up` overlapping `urination` during `resting`).
- **Sync anchor** (`sync anchor`) is a point timestamp from a manual tap used solely for video–IMU clock alignment.

---

## 2. General rules

1. **Video for semantics, waveform for boundaries**: video frame rates (`15–25 fps`) and codec buffering introduce jitter; align interval starts and ends to the `50 Hz` change-point on the IMU curves.
2. **Observable change-points**: follow each label's explicit onset and offset rule rather than subjective mid-action estimates.
3. **Minimum duration**: intervals shorter than the class minimum duration are treated as transient jitter unless explicitly justified in a note.
4. **Short-gap merging**: bridge brief pauses (`< 1 s`) within the same continuous state (e.g. a momentary head lift during grazing) into a single interval.
5. **Never bridge packet-loss gaps**: broken curve segments mark missing sensor packets; do not annotate across missing data.
6. **Record evidence source and confidence**: mark ambiguous cases as `Low` confidence and specify `Both`, `Video only`, or `Curve only`.

---

## 3. State classes (mutually exclusive)

| Label | Dataset folder | Video criterion | Onset | Offset | Min dur. | Nine-axis signature | Disambiguation |
|---|---|---|---|---|---|---|---|
| `grazing` | `grazing` | Muzzle lowered to forage or trough with continuous biting/intake | Head reaches intake position and biting begins | Head lifts away from forage/trough for `> 2 s` or transitions to another state | `~5 s` | Sustained downward pitch with low-frequency rhythmic jaw/head motion | Unlike `head nodding`, head stays lowered with active intake |
| `walking` | `walking` | Forward locomotion with continuous strides | First stride of sustained displacement | Locomotion stops for `> 2 s` | `~2 s` | Periodic stride-frequency acceleration peaks | Requires forward displacement; stationary head motion is `head nodding` |
| `resting` | `resting` | Standing still or lying without locomotion or intake | Cessation of active movement | Onset of any active state | `~10 s` | Near-static acceleration; gravity vector reflects standing vs lying posture | Rumination during rest is merged into `resting` unless a dedicated rule is added |
| `head nodding` | `head nodding` | Repetitive head tossing or swinging in place (fly-flicking, exploration, agitation) | First repetitive head swing | Swinging ceases | `~1 s` | Periodic oscillation without stride translation | Zero whole-body displacement; no forage intake |

> **Standing vs lying**: projects requiring posture budgets split `resting` into `standing` and `lying`, separable via the static gravity projection on the tail-root axes.

---

## 4. Event classes (superimposed, overlap allowed)

| Label | Dataset folder | Video criterion | Onset | Offset | Min dur. | Nine-axis signature | Notes |
|---|---|---|---|---|---|---|---|
| `active mount` | `active mount` | Forequarters lifted onto another cow's rump | Forelegs leave ground | Forelegs return to ground | `~1 s` | High-amplitude transient impact (`~4 s` typical) | Secondary oestrus sign; standing-to-be-mounted can be added separately if required |
| `tail up` | `tail up` | Tail root elevated clear of perineum | Elevation exceeds calibrated angle threshold | Tail root drops below return threshold | `~0.5 s` | Sustained pitch/orientation deflection at tail ring | Calibrate onset/return angles (draft: `> 30°` / `< 15°`) on pilot clips |
| `urination` | `urination` | Arched-back urination posture with visible stream | Stream starts | Stream ends | `~2 s` | Posture shift paired with tail-elevation deflection | Often overlaps `tail up`; annotate both |
| `posture transition` | `posture transition` | Lying-down or rising movement | Body descent/ascent begins | New posture stabilises | `~0.5 s` | Large-angle orientation swing and acceleration burst | May be split into `lying down` vs `rising` |
| `calving` | `calving` | Parturition sequence (amniotic sac visible, abdominal straining, expulsion) | First observable parturition sign | Foetus expelled and straining subsides | `~5 s` | Extended multi-stage activity with straining bouts | Annotate full episode as an interval; mark expulsion instant as a point if needed |
| `sync anchor` | — | Deliberate manual tap on sensor housing | Tap frame | — | Point | Sharp single-sample acceleration spike | Alignment anchor only, not a behaviour |

---

## 5. Pre-annotation calibration checklist

Calibrate and freeze these parameters in the protocol version before production labelling:

- `tail up` onset and return pitch thresholds (`30°` / `15°` draft)
- State minimum durations (`grazing 5 s`, `walking 2 s`, `resting 10 s`, `head nodding 1 s` draft)
- Same-state short-gap merge threshold (`1 s` draft)
- Minimum duration floor for rapid `active mount` and `posture transition` events
- Optional split of `resting` into `standing` vs `lying` (or separate `rumination`)

---

## References

Operational criteria synthesized from published cattle accelerometer and oestrus ethograms: free-ranging IoT collar IMU dataset (*Front. Vet. Sci.* 2025, `10.3389/fvets.2025.1630083`); visual and triaxial cattle behaviour ethograms (`PMC8506399`, `PMID:38794023`); embedded mutual-exclusion state schemes (`arXiv:2111.12295`); and oestrus mounting kinematics (`S1751731117001975`, `PMC10520869`).
