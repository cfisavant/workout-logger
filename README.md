# Workout Logger – plan format for Hans
Single page `index.html`. It loads `plan.json` (same folder) by default; `index.html?plan=other.json` loads another file. The embedded JSON in `index.html` is only an offline fallback. To publish a new workout, replace `plan.json` and push.
```json
{ "title": "Heavy Legs",             // required; with date, forms the save key
  "date": "2026-10-22",              // optional, YYYY-MM-DD (new title/date = fresh log)
  "unit": "lb", "notes": "optional",
  "exercises": [
    { "name": "RDL",                 // required
      "weight": 155,                 // exact number; 0 = bodyweight (shown "BW")
      "sets": 3, "reps": 12,         // exact integers, no ranges
      "repsBySet": [12, 11, 10],     // optional per-set targets; overrides sets/reps
      "rest": 120,                   // seconds, default 90
      "last": "145: 14/12/10",       // optional text shown as "Last:"
      "note": "slow eccentric" },    // optional cue
    { "name": "Farmer Carry (sec)",  // "(sec)" in name, or "unit": "sec" -> reps are seconds
      "weight": 70, "sets": 1, "reps": 50, "rest": 60 }
  ] }
```
Target display: `155 x 12/11/10` (repsBySet) or `175 x 1 x 8`; seconds add ` sec`.
Log output (Copy log): `Squat: 160 x 2 x 10`; same weight, varied reps: `RDL: 155 x 12/11/9 (target 12/11/10)`;
varied weight: `160x10-2/165x9-1`.
RIR (reps in reserve, optional 0–5 tap buttons per set) is logged as `reps-RIR`, e.g. `RDL: 155 x 12-2/11-2/9-1 (target 12/11/10)`; omitted when not tapped.
Weight and reps are editable per set before tapping Set Complete; the log shows the actual load.
Session notes box (end of page) is appended as a final line `Notes: …`. `(target …)` appears only when a set fell short; `(planned N sets)` if sets were missing; unlogged = `skipped`.

Plate calculator: barbell lifts show plates **per side** under the weight (45 lb bar; plates 45/35/25/10/5/2.5/1.25), updating live as the weight is edited.
Optional exercise field `"barbell": true` forces the calculator on (`"barbell": false` forces it off). Without the field, names containing squat/bench/deadlift/RDL/barbell/OHP/good morning/hip thrust are treated as barbell, except dumbbell/DB/cable/machine/Smith/split squat/goblet/BW/kettlebell.
When the last set of an exercise is completed, the page scrolls the next unfinished exercise to the middle of the screen; undo scrolls back to that exercise.
"↻ Load latest workout" (top right) re-fetches plan.json bypassing caches — use it in the home-screen app where pull-to-refresh doesn't work. Logs for other sessions stay saved (stored per title+date). The plan also auto-refreshes when the app returns to the foreground, but only before any set is logged.

Workout and Shoulder are tabs on the same page. Workout logs are unchanged (`localStorage` key `wl:<title>:<date>`). Shoulder checks and measurements use a separate key, `wl:shoulder`, so editing either file does not clear the other.

**Share to Hans** (workout log, after Finish, and on the Shoulder tab) sends the same text as Copy log — or the shoulder text below — through the iPhone share sheet (`navigator.share`). If that isn't available, it copies the text and shows "Copied – paste to Hans". Copy log is unchanged. Cancelling the share sheet does not copy.

Shoulder share text:
```
Right Shoulder Mobility – 2026-12-06

Daily
Wall slides with lift-off: 2/2
Open book: R 2/2, L 1/2

Measurements (inches, gap = right − left)
Reach up the back: 2026-12-06 R 8 L 10 (gap -2)
Next retest for Reach up the back: 2026-12-20
```
Set status is `done/planned`. `R` / `L` appear when the exercise is tracked per side. Gap is right minus left.

## shoulder.json (Hans)
`index.html` loads `shoulder.json` the same way it loads `plan.json` (cache-busted). The embedded copy in `index.html` is only an offline fallback. Keep each exercise and test `id` stable — the phone stores history by id. `link` is optional; leave it out unless you have a real http(s) URL.
```json
{ "title": "Right Shoulder Mobility",
  "rules": ["No weights.", "Move slowly.", "Stop short of any pinch or loose, unstable feeling."],
  "retestDays": 14,
  "sections": [
    { "id": "daily",
      "title": "Daily",
      "detail": "About 8 min. Both sides, with extra attention to the right.",
      "exercises": [
        { "id": "wall-slides",
          "name": "Wall slides with lift-off",
          "sets": 2, "reps": 10,
          "focus": "Serratus",
          "howto": "Two or three plain sentences: setup, movement, cue, and what to avoid." }
      ] }
  ],
  "tests": [
    { "id": "reach-up-back",
      "name": "Reach up the back",
      "unit": "in",
      "howto": "How to measure, in two or three sentences.",
      "gapHelp": "What a negative right-minus-left gap means." }
  ] }
```
Dose line: `sets x reps`, or `sets x holdSec sec` when there is no `reps`, or `sets x reps, hold holdSec sec` when both are set. `perSide: true` tracks right and left separately (the set count is for each side; right is listed first). `side`: `"right"` or `"left"` when only one side is prescribed; omit it for both arms together. `focus` is an optional short label. `howto` is the on-screen how-to. Omit `link` or leave it empty to show no link.

Tests are the right-vs-left checks. Each saved entry is a date plus right and left inches. The page shows the gap (right − left) and a small chart of that gap over time. Next retest is `retestDays` after that test's latest entry (default 14).
