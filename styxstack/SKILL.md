---
name: styxstack
description: Styxstack master skill. The one skill that links Tri's whole skill library: every locally installed skill plus every vetted legit GitHub skill (upstream link, stars, license, category, flags) in REGISTRY.md. Use to find, pick, combine, audit, expand, or update skills in the library.
---

# Styxstack — one skill, whole library linked

`REGISTRY.md` in this folder is the single linked index:
- Section 1: every skill installed locally (`~/workspace/custom-skills/`),
  folder name + skill name + description.
- Section 2: 209 vetted legit GitHub skill repos (2026-12-12 sweep),
  each linked to its real upstream repo with stars, license, skill
  count, category, tier, purpose, and flags (hooks / API key / paid
  core / scripts). Full sweep evidence with per-repo skill names and
  rejected/parked reasons: `references/candidates-*.md` in this folder.
  Upstream skills are linked with credit, never copied into the styx
  repo, per the repo rule. 28 focused repos were installed locally in
  the 2026-12-12 expansion (337 new skills, library 246 → 583); the
  rest are link-only / install-on-pick.

## Picking skills for a task
1. Intent in one line, match to categories in the registry.
2. Rank: test evidence first, then specificity, relevance, stars, token cost.
3. Clash rule: one winner per primary action; state skipped + reason.
   Default at most 3 in sequence; Combine-All mode (`styx-combine-all`)
   chains every compatible skill, safety valve 12.
4. Skip what cannot run (missing key, paid core, hook, installer) and say why.
5. A registry entry that is link-only is not loadable until installed;
   install from the upstream link first, then load it.

## Expanding the library (adding GitHub skills)
A skill is "legit" only if all hold, or the exception is flagged:
1. Real upstream repo, original author, not a copy/fork farm.
2. Actual `SKILL.md` in the repo, path recorded.
3. License stated, or official vendor repo; flag if none.
4. Alive: pushed within ~12 months, or high stars with maintenance.
5. Hooks / installers / paid core / API keys recorded as flags.
6. Not a duplicate of an existing registry entry (check name variants).

GitHub has no complete skill registry, so "all legit skills" means a
maximal verified sweep (official collections, awesome lists, topic and
code search), deduplicated, with rejected candidates and reasons kept.
Never run a candidate repo's installer or scripts during vetting.
Install locally only after vetting; push to `DarthSandD/styx` only with
Tri's explicit yes.
