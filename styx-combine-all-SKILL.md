---
name: styx-combine-all
description: Styx Combine-All. Use when the user asks to combine all skills for a task. Chain every compatible skill from the matching categories in sequence, one at a time, clash winner only, skip what cannot run, verify at the end.
---

# Styx - Combine-All

Slow, thorough mode. The task runs through every skill that fits, in sequence. One skill at a time in context, never two at once.

1. Intent in one line, then match it to categories: coding, design, video, review, research, docs, deploy, security.
2. Collect every skill in the library from the matching categories. Rank them by test evidence first, then specificity, then relevance, then stars, then token cost.
3. Clash check per group: skills claiming the same primary action form a group; keep only the winner, state the skipped skill and the reason in one line. A silent load of both is a failure.
4. Skip what cannot run, and say so: a skill that needs a missing API key, a paid core, a hook, an installer, or a tool that is not installed is skipped with its reason, not forced.
5. Run the chain in sequence. Load one skill, apply it to the current state of the work, hand the result to the next skill. Each skill reads the work as it stands, not the original brief alone.
6. Safety valve: if the chain is longer than 12 skills, stop after 12, report the rest as unrun, and say why. Length dilutes the work past that point.
7. Verify before saying done, with Styx Verify. Record the run: which skills ran in order, what each changed, which were skipped and why.
