# Notice

This add-on is based on, and adds to, the Pega Infinity AI Plugins skills: `infinity-skills-0.1.19.zip`, released with
[pegasystems/infinity-ai-plugins](https://github.com/pegasystems/infinity-ai-plugins) release-0.2.4 for the
`@pega/infinity-authoring-plugin` 0.2.4.

The Pega material, and this add-on as a derivative work, are distributed under the **Pega Infinity AI Plugins License,
Version 1.0** (see `LICENSE.txt`). Under that licence, they may be used, modified and distributed **solely in connection
with Pegasystems Software**.

This add-on is not made, endorsed or supported by Pegasystems Inc. "Pega" and "Pega Infinity" are trademarks of
Pegasystems Inc. and are used here only to describe where the work comes from.

## Files changed from the Pega originals

These files are modified copies of files in `infinity-skills-0.1.19.zip`. They were changed on 22 and 23 December 2026 to
add the new skills listed in `addon.json`:

- `payload/26-1/manifest.json`: entries added for the new skills, their examples and references; the
  `rules-rule-decision-dataset` entry was updated.
- `payload/26-1/graphs/skills-graph.json`, `payload/26-1/graphs/graph.html` and
  `payload/26-1/graphs/SKILLS_GRAPH_REPORT.md`: nodes and edges added for the new skills; degree counts and some cluster
  assignments recalculated.
- `payload/delta/*`: the same changes in delta form, so they can be merged into an existing install.
- `payload/26-1/skills/rules-rule-decision-dataset/`: `SKILL.md` updated (its Kafka row now points to the new `rules-data-admin-kafka` skill), and `schema/`, more
  `examples/` and `references/` added.
- `payload/26-1/skills/rules-rule-admin-system-settings/SKILL.md`: the Dynamic System Setting row of its comparison
  table now points to the new `rules-data-admin-system-settings` skill instead of saying "Do not author". In the graph,
  this skill gained a link to that skill.

## Files added

- 57 of the 59 skill folders listed under `addedSkills` in `addon.json` are new work. They follow the format of the Pega
  skills and are distributed under the same licence and the same Permitted Use restriction.
- The other two come from Pega's later `infinity-skills-0.1.22.zip`, which isn't in 0.1.19:
  - `methodology-data-admin-googlebigquery` is unchanged.
  - `methodology-browser-assist` was reorganised on 22 December 2026, without changing its text. Most sections of its
    `SKILL.md` were kept. "When something goes wrong", "Pega UI hints" and "Case type workflow: stages and steps" were
    moved to `references/`, and the four examples to `examples/`. `SKILL.md` gained a short pointer where the first
    section was, and a table of the new files.
- `install.js`, `README.md`, `addon.json` and this notice are new files for installing and describing the add-on.
