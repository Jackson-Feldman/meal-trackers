# Intake folder

Drop a new person's prep-guide HTML file (or any rich source doc — Markdown / PDF also work) here.

Then, in Claude Code, run `/new-tracker`. Claude will:

1. Find the new file(s) in this folder.
2. Ask who the tracker is for (name + short name for the folder).
3. If the source has Him/Her columns, ask which one to extract.
4. Clone `trackers/jackson/` to `trackers/<short-name>/`.
5. Rewrite the CONFIG block from what it read in the prep doc.
6. Update branding (title, icon, manifest, README, storage key).
7. Move the source file into the new tracker's `Source Data/` subfolder (so this intake folder stays empty).
8. Run the self-test + a quick UI smoke test.
9. Report what was built and flag anything ambiguous.

Files are moved out of `intake/` once processed — so if something is still sitting here, it's unprocessed.
