# Tracker CONFIG schema

Every tracker in `trackers/<person>/index.html` is the same ~2400 lines of code — only the `CONFIG` object near the top of the `<script>` block differs per person. Swap the CONFIG, everything else stays byte-identical.

This doc explains each CONFIG field so you (or Claude) can build a new tracker from a prep guide.

---

## Top-level shape

```js
const CONFIG = {
  app:    { /* branding + storage */ },
  plan:   { /* overall date window */ },
  phases: [ /* 1..N phases with target macros */ ],
  refeed: { /* refeed targets + schedule per phase */ },
  extras: { /* step/water targets */ },
  foods:  { /* food library, per-100g macros */ },
  meals:  [ /* meal slots in order they show on Today */ ]
};
```

---

## `app`

```js
app: {
  name:       "Sarah's Tracker",           // visible title + PWA name
  shortName:  "Sarah",                     // PWA short_name (home-screen icon label)
  subtitle:   "12-Week Cut",               // shown on welcome screen under the name
  storageKey: "miniPrepTracker-sarah",     // MUST be unique per tracker — otherwise
                                           // two trackers on the same domain share data
  version:    "1.0.0",
  buildDate:  "2026-04-18"
}
```

Also update (outside CONFIG — they're hand-coded in the HTML head, match them):
- `<title>` tag → person's tracker name
- `<link rel="icon">` SVG → change the single letter inside
- `<link rel="manifest">` data URI → change `name` and `short_name` (URL-encoded)
- The README comment block at the top of the file

---

## `plan`

```js
plan: {
  startDate:   "2026-09-01",  // inclusive
  endDate:     "2026-12-24",  // inclusive
  startWeight: 180,           // optional — enables trajectory forecast
  goalWeight:  171            // optional — enables trajectory forecast
}
```

Dates before `startDate` show "Plan hasn't started yet". Dates after `endDate` show "Plan complete".

**`startWeight` and `goalWeight`** are optional but strongly recommended. When both are set, the Body view shows a "Trajectory" card: linear regression of logged weights projected to `endDate`, compared against `goalWeight`, with a 95% confidence band. If the goal sits outside the band, the tracker proposes a daily-carb adjustment to close the gap. Leave either `null` to disable the trajectory feature (the card will say "Set start/goal weight to enable projection").

Extract these values from the prep guide's "Starting Profiles" section (e.g., `180 lbs` starting weight, `~170-172 lbs` target → use the midpoint `171`).

---

## `phases`

Array of phase objects in chronological order. Must cover the full `plan` window without gaps or overlap.

```js
phases: [
  {
    id: 1,
    name:      "Phase 1 — Establishing Deficit",
    short:     "Phase 1",               // for badges on Today
    startDate: "2026-09-01",
    endDate:   "2026-09-21",
    targets:   { p: 145, c: 155, f: 47, cal: 1615 }
  },
  // ...
]
```

`cal` can be computed from p/c/f (p*4 + c*4 + f*9) or stated explicitly. The app uses the stated value as-is.

You can have 1 phase, 3 phases, 5 phases — whatever the plan says.

---

## `refeed`

```js
refeed: {
  targets: { p: 145, c: 220, f: 30, cal: 1730 },
  schedule: {
    // keyed by phase id
    1: { kind: 'dow',     dow: 6 },                              // every Saturday
    2: { kind: 'cadence', anchor: '2026-09-22', every: 5 },      // every 5th day from anchor
    3: null                                                       // no refeeds this phase
  }
}
```

`dow`: 0=Sun, 1=Mon, 2=Tue, 3=Wed, 4=Thu, 5=Fri, 6=Sat.

`cadence`: refeed fires on the anchor date and every Nth day after (within the phase range).

Set a phase's entry to `null` or omit it entirely to disable refeeds for that phase.

---

## `extras`

```js
extras: {
  stepTargetByPhase: { 1: 8000, 2: 9000, 3: 10000 },
  waterTargetOz:     90
}
```

`stepTargetByPhase` falls back to phase 1's value if a given phase isn't listed.

---

## `foods`

Object keyed by food id. Each food has per-100g macros:

```js
foods: {
  chicken_breast_cooked: { name: "Chicken breast (cooked)", p: 31,   c: 0,    f: 3.6, cal: 165 },
  rice_jasmine_cooked:   { name: "Jasmine rice (cooked)",   p: 2.7,  c: 28,   f: 0.3, cal: 130 },
  // ...
}
```

Food ids can be anything (snake_case is the convention). You reference these ids in `meals[].foodsByPhase[phase].foodId`.

The auto-adjust heuristic flags a food as a "carb source" if `c >= 15` AND `p <= 5` per 100g — so rice, potatoes, oats, pasta are picked up automatically; veggies and protein sources are not. No hand-labeling required.

---

## `meals`

Array in display order. Each meal uses **either** `foodsByPhase` (static per phase) **or** `rotation` (day-of-week varying).

### Static meal (same composition every day, may vary per phase):

```js
{
  id:   'lunch',
  name: 'Lunch',
  time: '12:00 PM',
  foodsByPhase: {
    1: [ {foodId:'chicken_breast_cooked', weightG:140}, {foodId:'rice_jasmine_cooked', weightG:150}, ... ],
    2: [ ... ],
    3: [ ... ]
  }
}
```

Every phase listed in `phases[]` must have an entry in `foodsByPhase` (copy the same list if the meal doesn't vary by phase).

### Rotating meal (dinner-style, varies by day of week):

```js
{
  id:   'dinner',
  name: 'Dinner',
  time: '7:00 PM',
  rotation: {
    by: 'dayOfWeek',
    days: {
      // 0=Sun..6=Sat
      1: { nameSuffix: 'Salmon',     foodsByPhase: { 1:[...], 2:[...], 3:[...] } },
      2: { nameSuffix: 'Ground Beef',foodsByPhase: { 1:[...], 2:[...], 3:[...] } },
      3: { nameSuffix: 'Tilapia',    foodsByPhase: { 1:[...], 2:[...], 3:[...] } },
      4: { nameSuffix: 'Salmon',     foodsByPhase: { 1:[...], 2:[...], 3:[...] } },
      5: { nameSuffix: 'Steak',      foodsByPhase: { 1:[...], 2:[...], 3:[...] } },
      6: { nameSuffix: 'Ground Beef',foodsByPhase: { 1:[...], 2:[...], 3:[...] } },
      0: { nameSuffix: 'Flex',       foodsByPhase: { 1:[...], 2:[...], 3:[...] } }
    }
  }
}
```

`nameSuffix` appends to the meal name: "Dinner — Salmon". Leave as `null` or omit for no suffix.

The `meals` array can be any length (3 meals, 5, 6, whatever). The bottom-of-Today "Remaining" summary and Week dots automatically reflect whatever meals you declare.

---

## SYNC markers in the prep guide

The prep-guide HTML paired with each tracker must contain two HTML-comment marker pairs so that `/sync-prep-guide` can write the tracker's current effective targets back to the doc:

```html
<!-- SYNC:current-plan -->
<!-- /SYNC:current-plan -->

<!-- SYNC:changelog -->
<!-- /SYNC:changelog -->
```

Placement:
- `current-plan` markers go right after the header stats section (before the body content).
- `changelog` markers go at the very end of body content, right before `</body>`.

When a user has applied macro adjustments in the tracker and runs `/sync-prep-guide`, Claude propagates those adjustments through the entire prep guide:

1. **Phase target tables** — updated to reflect effective macros per phase
2. **Daily meal plan** — food weights adjusted so the macros actually net to the new targets
3. **Weekly grocery totals** — recomputed from adjusted meal weights × 7 days
4. **Portioning guide** — per-container weights updated

All of this goes into the `current-plan` SYNC section. A dated entry is appended to the `changelog` section summarizing what changed and why. Content *outside* the markers — cooking instructions, training plan, cardio guide, USDA reference, original baseline tables — is never touched.

**The sync is interactive.** Claude proposes a default breakdown ("cut dinner potato first") and asks for your approval before writing. You can override per-phase if you want a different split (e.g., all from lunch rice).

`/new-tracker` automatically inserts the SYNC markers when building a new tracker, so you never need to retrofit them by hand.

### Plan-state JSON shape (what the tracker exports)

The tracker's **Settings → "Export plan state (JSON)"** button emits a structured snapshot that `/sync-prep-guide` consumes:

```js
{
  tracker:      "Jackson",           // from CONFIG.app.shortName
  trackerName:  "Jackson's Tracker",
  exportedAt:   "2026-04-18T21:52:40Z",
  planVersion:  "1.1.0",
  plan:         CONFIG.plan,         // start/end dates + start/goal weights
  phasesBase:   CONFIG.phases,       // unmodified baseline targets
  phasesEffective: [                 // baseline + applied adjustments per phase
    { ...phase, targets: { p, c, f, cal }, adjustmentsApplied: [...] }
  ],
  macroAdjustments: [...],           // audit log: { date, macro, delta, reason }
  foods:        CONFIG.foods,        // per-100g macro library
  meals:        CONFIG.meals,        // meal compositions (with rotation)
  refeed:       CONFIG.refeed,
  extras:       CONFIG.extras,
  customFoods:  [...],               // any custom foods the user defined at runtime
  weightsLogged: 25,                 // count; not full history
  trajectory:   { ... }              // null if insufficient data
}
```

Sync uses `foods` + `meals` + `phasesEffective` to regenerate the adjusted meal-plan tables. It does not need the raw weight history — only the aggregated effective plan matters for the prep-guide doc.

## Worked example — making a new tracker

1. Copy `trackers/jackson/` to `trackers/sarah/`.
2. Open `trackers/sarah/index.html`.
3. In the CONFIG block at the top of the `<script>`:
   - Change `app.name` → "Sarah's Tracker", `app.shortName` → "Sarah", `app.storageKey` → "miniPrepTracker-sarah".
   - Update `plan.startDate` / `plan.endDate` to her window.
   - Rewrite `phases[]` for her phases and targets.
   - Rewrite `refeed` with her schedule.
   - Update `extras` step/water targets.
   - Remove foods she doesn't use; add new ones from her grocery list.
   - Rewrite `meals[]` with her meal structure and day-of-week rotation if any.
4. Above CONFIG, update the hand-coded branding (title tag, icon SVG letter, manifest data URI `name` / `short_name`).
5. Update `Source Data/` with her prep-guide doc.
6. Open `?selfTest=1` to verify — 40 assertions should still pass (or you'll see exactly which broke).
7. Visual smoke test at 390px width.
