# Mise agent guidance

Mise is a culinary knowledge base and cooking system with an Astro static site.
Read `CLAUDE.md` for culinary philosophy, recipe review criteria and project
conventions, and `README.md` for the current repository map. For recipe work,
follow `docs/RECIPE_STANDARD.md`, `docs/RECIPE_REVIEW_PIPELINE.md` and the latest
checkpoint in `docs/REVIEW_PROGRESS.md`; reconcile their dated instructions.
Read `KNOWN-GAPS.md` for what is unreviewed, unverifiable, untested or stale.
The coordination guidance below does not replace those culinary standards or
change an active campaign's assignments, integration ownership or release scope.

## Substantial work

Before substantial work, assess expected size and duration, uncertainty, stakes, dependencies and time to the first useful finding. Verify available tools. Favor parallel execution for independent parts when benefits exceed coordination overhead; keep simple or tightly dependent work direct. When a safe, authorized pilot can reduce uncertainty, use it before scaling; otherwise choose an appropriate evidence checkpoint. Reassess after early evidence. Use batch processes and independent review where they improve reliability. Keep one lead accountable for integration, explicit write ownership and checkable completion criteria. Preserve project boundaries and approvals; delegation grants no additional authority. Verify against sources or tests, reconcile disagreements, and report sampled or incomplete coverage honestly. Load adopted coordination guidance when available; otherwise follow this baseline and local instructions, report consequential gaps, and pause only work depending on missing evidence or permission.

This baseline applies to new tasks or an explicitly agreed handoff; it does not
restart or change work already assigned. Existing project instructions and
task-specific constraints remain controlling.

Adopted coordination reference: [central standard](https://github.com/Silton-Strategies/agent/blob/f8863b5aca85bf1920b458a09791611892012d56/practice/core/delegation.md).
This reference is optional; ordinary work does not require access to the private
practice repository. This repository remains independent.

## Verifying work

Verify command, after `pnpm install --frozen-lockfile`:

```sh
npm run verify
```

It runs the same checks as the deploy workflow: the tests, the recipe copy and editorial checks, the build, the built-link, alias and meal-review checks, the recipe validator and the private-metadata check. A pass proves the site builds and the recipe rules hold. It does not judge whether a recipe is good. Use the four-lens critique in `CLAUDE.md` and `npm run culinary-qa` for that. Pull requests run most of these checks in CI only when they touch recipe or build paths. The editorial audit rewrites `docs/recipe-editorial-audit.json` and the meal-review check rewrites `docs/meal-review-register.json`, so review those diffs before you commit.
