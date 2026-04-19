---
description: Build a new person's tracker from a prep-guide file dropped in trackers/intake/
---

You are building a new personalized meal tracker from a source prep-guide document the user dropped into `trackers/intake/`. This is a repeatable, well-defined workflow — follow the steps in order and do not improvise.

## Context you need

- **Template**: `trackers/jackson/index.html` is the canonical template. Its CONFIG block holds all person-specific data; everything below is generic machinery.
- **Schema spec**: `CONFIG_SCHEMA.md` (at the repo root) is the source of truth for the CONFIG shape. Read it if you're unsure about a field.
- **Existing trackers**: `trackers/<person>/` — don't touch these; each is independent.

## Step 1 — Discover the intake file

Run `ls trackers/intake/` via Bash. Ignore `README.md`. Expect exactly 1 source doc (HTML, MD, or PDF). If there are multiple, ask the user which one to process first. If there are none, say "Nothing in trackers/intake/ — drop a prep-guide file in there and run this command again."

## Step 2 — Setup questions (use AskUserQuestion)

Ask these in a single AskUserQuestion call:

1. **"Who is this tracker for?"** — free text answer. You'll use their first name for branding (e.g., "Sarah's Tracker").
2. **"Folder name (short, lowercase, no spaces)"** — suggest one derived from the name. Used as the folder under `trackers/`. Also used as the storage key suffix.
3. **If the source doc has both Him AND Her columns**: "Which column should I extract?" — options: Him, Her.
4. **Anything specific to watch for** — free-text, optional. They might say "she can't eat eggs" or "he's lactose intolerant" — worth capturing before you extract.

If the source filename obviously belongs to one person already (e.g., `sarah-meal-plan.html`), still ask to confirm — light-touch does not mean zero-touch on identity.

## Step 3 — Read the source document

Read the full file. For an HTML prep doc, you're looking for:

- **Plan window** — "9-Week Mini Prep" and explicit start/end dates (often in the header: "April 13 — June 14, 2026").
- **Phases** — usually 3 phases with dates + macro targets per phase. Verify by reading the targets carefully — they vary per person.
- **Daily meal plan** — breakfast / lunch / pre-workout / dinner / snack (or whatever structure). For each meal, each food, record its weight AND whether it's cooked or raw.
- **Dinner rotation** — usually a day-of-week table (Mon=Salmon, Tue=Beef, ...).
- **Refeed schedule** — per phase cadence (e.g., P1 weekly on Saturday, P2 every 5 days, P3 every 4 days).
- **Step / water targets** — usually listed under the person's profile.
- **Phase-by-phase portion changes** — often the only thing that varies between phases is carb amounts (rice, potato grams).

If the doc is for multiple people (Him/Her), extract ONLY the chosen column.

## Step 4 — Clone the template and rename the output file

```bash
cp -r "trackers/jackson" "trackers/<short-name>"
mkdir -p "trackers/<short-name>/Source Data"
rm -rf "trackers/<short-name>/Source Data"/*  # remove Jackson's source docs; they go in his own folder, not the new tracker's
mv "trackers/<short-name>/index.html" "trackers/<short-name>/<Display Name> Tracker.html"
```

**Filename rule**: the final HTML file should be named `<Display Name> Tracker.html`, NOT `index.html`. Use the person's display name exactly as it appears in branding — hyphenated, spaced, or as the user specified. Example: `Anne-Marie Tracker.html`, `Sarah Tracker.html`, `John Smith Tracker.html`. Reason: the user emails/shares this file directly, and `index.html` is anonymous — the filename should identify whose tracker it is.

## Step 5 — Rewrite the CONFIG block

Open `trackers/<short-name>/<Display Name> Tracker.html`. Using the Edit tool, replace the entire `CONFIG = { ... };` object with one built from what you extracted.

Field-by-field (refer to `CONFIG_SCHEMA.md` for the canonical shape):

- `app.name` → "`<Name>`'s Tracker" (e.g., "Sarah's Tracker")
- `app.shortName` → first name or user's short-name answer
- `app.subtitle` → one-liner from the prep doc header (e.g., "9-Week Mini Prep" or "12-Week Cut")
- `app.storageKey` → `"miniPrepTracker-<short-name>"` — this must be unique per tracker or data will collide
- `app.version` → "1.0.0"
- `app.buildDate` → today's date in YYYY-MM-DD
- `plan.startDate` / `plan.endDate` — from the prep doc header
- `phases[]` — one entry per phase in chronological order, with `id`, `name`, `short`, `startDate`, `endDate`, `targets: {p, c, f, cal}`. `cal` can match `p*4 + c*4 + f*9` or use the prep doc's stated value.
- `refeed.targets` → refeed macro targets (usually specified in a "Refeeds" section)
- `refeed.schedule` → one entry per phase id:
  - weekly-by-day: `{ kind: 'dow', dow: 0-6 }` (0=Sun)
  - cadence: `{ kind: 'cadence', anchor: 'YYYY-MM-DD', every: N }`
  - or `null` if no refeeds that phase
- `extras.stepTargetByPhase` → keyed by phase id (fallback to phase 1 if missing)
- `extras.waterTargetOz` → from the prep doc
- `foods` → replace with this person's food library. For each food used in their meals, define per-100g macros. Start from Jackson's list, delete what they don't eat, add what they do. Ids are snake_case (e.g., `salmon_cooked`, `quinoa_cooked`).
- `meals[]` — this is the biggest section. Declare meals in the order they appear on Today. For each meal:
  - If composition varies only per phase: use `foodsByPhase: { 1:[...], 2:[...], 3:[...] }`. Every phase id from `phases[]` MUST be present.
  - If it rotates day-of-week (usually dinner): use `rotation: { by:'dayOfWeek', days: { 0:..., 1:..., ..., 6:... } }`. Each day has `nameSuffix` (e.g., "Salmon") and its own `foodsByPhase` with one entry per phase.
  - Every food entry is `{ foodId: '<id from foods>', weightG: <number> }`.

## Step 6 — Update hand-coded branding (outside CONFIG)

In `trackers/<short-name>/<Display Name> Tracker.html`:

- `<title>` tag — set to `<Name>'s Tracker`
- `<link rel="icon">` data URI — change the single letter (the `>J<` in the SVG) to the person's first initial
- `<link rel="manifest">` data URI — URL-encoded JSON has `name=Jackson's Tracker` and `short_name=Jackson`. Replace with the new name and short name. (Quotes in the name need URL-encoding: `%27` for `'`, `%20` for space. Keep the full icon SVG encoding intact unless you're also changing the icon letter — in which case change `%3EJ%3C` to `%3E<new letter>%3C`.)
- README comment at the top of the file — update the name and the `miniPrepTracker-jackson` storage key reference to match.

## Step 7 — Move source doc AND add SYNC markers

Move the intake file into the new tracker's source folder:

```bash
mv "trackers/intake/<the source file>" "trackers/<short-name>/Source Data/"
```

Intake folder should now be empty of source files (only README.md remains).

**Then add SYNC markers** so `/sync-prep-guide` can write tracker adjustments back into this doc later. Insert two marker pairs:

- **Right after the header stats section** (before any body content like "How To Read Weights"):
  ```html
  <!-- SYNC:current-plan -->
  <!-- This section is rewritten by /sync-prep-guide in Claude Code. Do not hand-edit between the SYNC markers.
       Populated with Current Effective Plan tables reflecting macroAdjustments applied in the tracker.
       Empty by default; appears only after first sync. -->
  <!-- /SYNC:current-plan -->
  ```
- **At the very end of body content** (before `</body>`):
  ```html
  <!-- SYNC:changelog -->
  <!-- This section is appended to by /sync-prep-guide in Claude Code. Do not hand-edit between the SYNC markers.
       Each sync appends a timestamped entry listing adjustments applied since the last sync. -->
  <!-- /SYNC:changelog -->
  ```

These markers are HTML comments — they cause zero visual change to the rendered doc. Do not skip this step; without markers, the tracker's future adjustments can't propagate back to the prep guide.

## Step 8 — Update launch.json (optional but recommended)

Add a new configuration to `.claude/launch.json` so the new tracker can be served:

```json
{
  "name": "<short-name>",
  "cwd": "trackers/<short-name>",
  "runtimeExecutable": "python3",
  "runtimeArgs": ["-m", "http.server", "8766"],
  "port": 8766
}
```

Use port 8765 + N where N is the number of trackers. Each tracker gets its own port so they can all be served side-by-side.

## Step 9 — Verify

Use `mcp__Claude_Preview__preview_start` with the new launch config name. Because the HTML file is NOT named `index.html`, `python3 -m http.server` won't serve it at `/` — navigate directly to the named file, URL-encoded: `/<Display%20Name>%20Tracker.html?selfTest=1` (spaces become `%20`). Check that all assertions pass. If any fail, read the failure and either fix the CONFIG (most likely — bad phase dates, wrong refeed cadence, food ids mismatched between meals and foods library) or adjust the self-test tolerance ONLY if it's a known-tolerable deviation (fat variance on salmon days, etc.).

Then navigate to `/<Display%20Name>%20Tracker.html` (no params), dismiss welcome, verify the Today view renders with the right phase, right meal names, right DOW rotation. Take a screenshot for visual confirmation.

## Step 10 — Report

Tell the user:
- Where the new tracker lives (`trackers/<short-name>/<Display Name> Tracker.html`)
- Self-test pass/fail count
- Any extraction decisions you had to make that might need review (e.g., "I mapped 'quinoa' to a custom food id `quinoa_cooked` with USDA-standard macros" — flag things like this so they can double-check).

Do NOT pitch Netlify Drop, GitHub Pages, or "install as a PWA" as distribution options. The user doesn't care about the fake-native-app experience — they just email/download the HTML file and open it in a browser. A one-liner like "open the file in Chrome" is enough; no deployment instructions needed.

## Failure modes — ask, don't guess

- **Meal structure doesn't match 5-meal pattern** — ask. ("Her plan has 4 meals + 2 snacks. Want me to declare them all as separate meals or combine the snacks?")
- **Refeed schedule is irregular or unclear** — ask.
- **Targets don't add up** — if stated calories differ from `p*4 + c*4 + f*9` by more than 30, flag it and ask which value to trust.
- **Foods not in Jackson's library** — define them fresh with USDA per-100g macros; flag each one in your final report.

Do not invent data. If the prep doc is silent on something important (refeed cadence, phase dates), ask the user.
