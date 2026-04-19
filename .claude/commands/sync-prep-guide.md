---
description: Write a tracker's macro adjustments back into its paired prep-guide HTML — with downstream propagation to meal plan, grocery list, and portioning tables. Interactive: asks the user how to break each phase's macro delta across specific foods.
---

You are syncing a tracker's accumulated macro adjustments back into its paired prep-guide HTML. The adjustments in the tracker are root-cause deltas like "−15g carbs Phase 2". Your job is to translate them into specific food-weight changes and regenerate every downstream artifact in the prep guide: phase targets, meal plan tables, grocery totals, and portioning guides. This is an interactive, user-guided flow — do not improvise the breakdown choices.

## Inputs

1. **Tracker folder** — `trackers/<name>/`. Infer from cwd; otherwise ask.
2. **Plan-state JSON** — emitted by the tracker's Settings → "Export plan state (JSON)" button. Pattern: `plan-state-<name>-YYYY-MM-DD.json`. If they don't have one, tell them to export and re-run.

If either is ambiguous, use AskUserQuestion to clarify. Don't guess.

---

## Step 1 — Validate

- Read the plan-state JSON. Required keys: `tracker`, `plan`, `phasesBase`, `phasesEffective`, `macroAdjustments`, `foods`, `meals`. If any are missing, stop — the JSON was exported from an older tracker build. Tell the user to re-export.
- Read the prep-guide HTML. Identify it as the `.html` file in `trackers/<name>/Source Data/` that isn't under `revisions/`.
- Confirm SYNC markers exist: `<!-- SYNC:current-plan --> ... <!-- /SYNC:current-plan -->` and `<!-- SYNC:changelog --> ... <!-- /SYNC:changelog -->`. If missing, stop and tell user to retrofit.
- If `macroAdjustments` is empty: "Nothing to sync — no adjustments applied since baseline." Stop.

---

## Step 2 — Aggregate adjustments per phase

For each phase in `phasesEffective`:
- `deltaP = sum of adjustments in that phase where macro === 'protein'/'p'`
- `deltaC = sum for carbs/c`
- `deltaF = sum for fat/f`

Build a mental table:

| Phase | ΔP | ΔC | ΔF |
|-------|----|----|----|
| P1    | 0  | -15| 0  |
| P2    | 0  | -10| 0  |
| P3    | 0  | 0  | 0  |

If all deltas are zero across all phases, say "No net adjustments — nothing to propagate" and stop.

---

## Step 3 — Identify adjustable foods per phase per macro

For each phase P with a non-zero `deltaC` (or similar), scan the meal compositions for that phase (from `meals[].foodsByPhase[P]` and `meals[].rotation.days[dow].foodsByPhase[P]`):

- **Carb-source foods**: any food where `c >= 15` AND `p <= 5` per 100g. Look these up in the `foods` library.
- **Protein-source foods**: foods where `p >= 15` per 100g.
- **Fat-source foods**: foods where `f >= 20` per 100g OR the food's sole purpose is fat (oil).

List the candidate foods by meal, e.g. for Phase 2 carbs:

```
Lunch           → rice_white_cooked (120g), cauliflower_rice_cooked (75g — negligible carbs, skip)
Pre-Workout     → rice_white_cooked (165g)
Dinner (Mon=Salmon) → russet_baked (170g)
Dinner (Tue=Beef)   → russet_baked (170g)
... (all 7 DOWs)
```

Note: dinner's food weight varies by DOW. For sync, treat each DOW independently — the user's cut might affect only some dinner variants.

---

## Step 4 — Propose default breakdown

Apply this default rule (aligned with typical cutting-phase guidance):

- **Carb cuts**: reduce dinner potato first (most flexible, no training impact). If dinner can't absorb the full cut (would drop below 50g potato), split remainder to lunch rice. Pre-workout is the last to touch (carbs before training matter most).
- **Carb adds** (if trajectory says ADD): mirror the above — add to dinner potato first.
- **Fat cuts**: reduce olive oil first, then nuts (almonds), then avocado.
- **Fat adds**: the reverse.
- **Protein cuts/adds**: proportionally scale the meat portion of each meal (rare in practice — flag for user).

For each phase, compute the proposed new food weights.

---

## Step 5 — Preview and confirm

Show the user a single concise preview per phase:

```
Phase 2 (ΔC = −15g)
──────────────────
  Dinner potato: 170g → 100g  (−70g russet, −14.7g carbs)
  Lunch rice:    120g → 120g  (unchanged)
  Pre-workout:   165g → 165g  (unchanged)

  Weekly grocery delta: −490g russet potato (7 days × 70g)
```

Ask via AskUserQuestion whether to:
1. **Apply the proposed breakdown** (recommended)
2. **Modify Phase N specifically** (if they have a phase with a non-default preference)
3. **Cancel**

If they pick "modify", ask for that phase:

> "Phase 2 needs to cut 15g carbs. How should that break down?
>  (a) All from dinner potato
>  (b) All from lunch rice
>  (c) All from pre-workout rice
>  (d) Split 50/50 lunch + dinner
>  (e) Custom — tell me grams to cut from each"

Recompute, show preview again, ask to apply. Iterate until they approve or cancel.

---

## Step 6 — Snapshot before writing

Create `trackers/<name>/Source Data/revisions/` if not present. Copy the current prep-guide HTML to `revisions/<basename>-<YYYY-MM-DD>.html` (append `-HHMMSS` if a snapshot exists for today). **Do this before any modification.** The snapshot is the safety net.

---

## Step 7 — Regenerate content between SYNC:current-plan markers

Replace the content between `<!-- SYNC:current-plan -->` and `<!-- /SYNC:current-plan -->` with a comprehensive adjusted-reality section. Use the prep guide's existing CSS classes (`.sec`, `.sec-title`, `.phase`, `.ph`, `.pb`, `.pg`, `.mb`, `.mb-t`, `.mr`, `.mt`, `.tbl`, `.note`) so the new content visually blends in.

Render **four subsections** in this order:

### 7a. Revised target tables (per phase)

```html
<div class="sec" style="border-top:2px solid var(--gold);margin-top:28px;padding-top:16px">
  <div class="sec-title" style="color:var(--gold)">Current Effective Plan <span class="verified">Revised YYYY-MM-DD</span></div>
  <div class="sec-intro">These tables reflect tracker adjustments applied since the original plan. The original sections below are kept as the baseline reference.</div>

  <!-- one .phase block per phase with adjusted targets -->
  <div class="phase">
    <div class="ph"><div class="ph-t">Phase 1 — Establishing Deficit</div><div class="ph-w">Adjusted (ΔC −15g)</div></div>
    <div class="pb"><div class="pg">
      <div class="mb">
        <div class="mb-t him">Jackson</div>  <!-- use shortName; class "him" or "her" based on the prep guide convention -->
        <div class="mr"><span>Protein</span><span>200g</span></div>
        <div class="mr"><span>Carbs</span><span>200g</span></div>
        <div class="mr"><span>Fat</span><span>56g</span></div>
        <div class="mr mt"><span>Calories</span><span>~2,104</span></div>
      </div>
    </div></div>
  </div>
  <!-- repeat for P2, P3 -->
</div>
```

### 7b. Revised daily meal plan (per phase, per meal)

For each phase, render the effective meal plan with the new food weights. Mirror the layout used in the prep guide's original "Daily Meal Plan" section so it looks familiar:

```html
<div class="sub-title">Phase 1 — Revised meal plan</div>
<div class="meals-wrap" style="border-radius:8px;overflow:hidden">
  <div class="m">
    <div class="m-top"><div class="m-time">11:30 AM</div><div class="m-name">Lunch</div></div>
    <div class="m-food">160g chicken · 150g rice · 150g veggies · 2g oil</div>
    <div class="m-macros">
      <span class="pill pill-p">P 49.6</span>
      <span class="pill pill-c">C 42</span>
      <span class="pill pill-f">F 5.8</span>
      <span class="pill pill-cal">530 cal</span>
    </div>
  </div>
  <!-- repeat for each meal; for dinner, render one row per DOW with rotation labels -->
</div>
```

Compute the meal's macros by summing `food.per_100g × (weightG / 100)` across foods. Round P/C/F to 1 decimal, cal to integer.

If a food's weight is unchanged from baseline, render it normally. If changed, emphasize the change inline, e.g. `170g → 100g russet`.

### 7c. Revised weekly grocery totals

For each phase, compute weekly totals assuming 7 days/week:

- For static meals (breakfast, lunch, preworkout, snack): `weekly = foodWeightG × 7`
- For rotating meals (dinner): sum across the 7 DOWs.

Collapse by food across meals. Render as a table:

```html
<div class="sub-title">Phase 1 — Revised weekly grocery (cooked weights)</div>
<div style="background:var(--surface);border:1px solid var(--border);border-radius:8px;padding:16px">
<table class="tbl">
  <tr><th>Food</th><th>Weekly cooked</th><th>vs baseline</th></tr>
  <tr><td>Chicken breast (cooked)</td><td>1,120g</td><td>same</td></tr>
  <tr><td>Russet potato (baked)</td><td>700g</td><td><span class="v-warn">−490g</span></td></tr>
  <!-- ... -->
</table>
</div>
```

**For raw-weight conversion**: most proteins lose ~20% during cooking. Note this at the bottom of the grocery table as a footnote (`"Raw = cooked / 0.80 for proteins"`). Don't try to compute raw weights precisely per food — too brittle.

### 7d. Revised portioning guide (optional)

If the original prep guide had a "Portioning" section (look for `.ptbl` or similar), regenerate it with updated per-container weights. If not present in the original, skip this subsection.

---

## Step 8 — Append to SYNC:changelog

Preserve any existing content between the changelog markers. Append a new entry at the end:

```html
<div class="note" style="margin-top:14px"><strong>Synced YYYY-MM-DD</strong></div>
<ul class="ck">
  <li>Phase 1: −15g carbs (reason: stall, applied 2026-04-27)
    <ul>
      <li>Dinner russet: 200g → 130g (all 7 DOWs)</li>
    </ul>
  </li>
  <li>Phase 2: −10g carbs (reason: trajectory, applied 2026-05-12)
    <ul>
      <li>Dinner russet: 170g → 120g (all 7 DOWs)</li>
    </ul>
  </li>
</ul>
```

One bullet per adjustment; nested sub-bullets show the food-weight changes that implemented it.

---

## Step 9 — Write and report

- Write the modified prep-guide HTML (only the content inside the SYNC markers changed).
- Tell the user:
  - Path to the updated file
  - Path to the revision snapshot
  - One-line summary: "X phases synced, Y food-weight changes applied, Z new grocery totals computed."
  - A reminder: "The tracker's CONFIG.meals was NOT modified — it stays at baseline. If you want the tracker's Today view to show the reduced weights by default, we'd need a second step to write the overrides into the tracker itself. Tell me if you want that."

---

## What you do NOT do

- **Do not modify the tracker's `index.html` or `<Name> Tracker.html`.** The tracker's CONFIG + macroAdjustments stays the source of truth.
- **Do not modify content outside the SYNC markers.** Cooking instructions, training plan, cardio guide, USDA tables — all untouched.
- **Do not overwrite a revision snapshot.** If today's snapshot exists, append a `-HHMMSS` suffix.
- **Do not skip the user-confirmation step.** Option 2 is interactive by design. Defaults are a starting point, not a fait accompli.

---

## Edge cases

- **Adjustment would drive a food below reasonable minimums** (e.g., −100g of dinner potato when only 140g is there). Cap the reduction at 50g for russet/sweet potato, 30g for rice — if the requested delta can't be absorbed, tell the user "Phase N adjustment too large for chosen food(s) — cut spills to [next food]. Confirm?"
- **Multiple adjustments in one phase compound**. Apply them cumulatively in date order before proposing the breakdown.
- **Dinner rotation means one food may appear across all 7 DOWs** (russet is in every day's dinner). Cutting "dinner russet by 50g" applies to all 7 days — but the user sees it as one conceptual change.
- **Custom foods** (from `customFoods` array). Treat them like built-in foods — use their per-100g values from the JSON.
