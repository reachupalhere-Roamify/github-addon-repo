# Pega Infinity 26-1 skills add-on

This add-on gives the [Infinity Authoring](https://github.com/pegasystems/infinity-ai-plugins) Claude Code plugin 48 new Pega Infinity 26-1 skills, and updates two stock skills, `rules-rule-decision-dataset` and `rules-rule-admin-system-settings`. It comes with an installer that checks and backs up before it changes anything.

| | |
|---|---|
| Download | [`Pega-Infinity-26-1-Skills-AddOn.zip`](Pega-Infinity-26-1-Skills-AddOn.zip) (1.0 MB) |
| Built for | `@pega/infinity-authoring-plugin` 0.2.4, with stock skills `infinity-skills-0.1.19.zip` |
| Adds | 17 rule-type authoring skills, 26 read-only reviewers and methods, 5 data-instance skills |
| Replaces | 2 stock skills: `rules-rule-decision-dataset` and `rules-rule-admin-system-settings` |
| Result | 120 top-level skills for 26-1 (stock has 72) |
| Needs | Node.js 18 or later, and the plugin installed and started once |

The 17 authoring skills cover these rule types:

| Group | Rule types |
|---|---|
| Decisions | Map Value, Decision Tree, Decision Strategy |
| Declaratives | Declare Constraints, Declare Expressions, Declare Index, Declare Trigger, Declare OnChange |
| Integration | Connect SOAP, Connect SQL, Connect File, Service REST, Service SOAP, Service File |
| Data mapping | Parse Delimited, Parse XML, Map Structured |

Each one ships with a `create-rule` schema, a starting stub, more examples and topic references. A write always needs your explicit approval and a branch.

The 5 data-instance skills are guidance only, because `create-rule` cannot save data instances. `rules-data-admin-db-table` covers database table mappings. The four others design and review Dynamic System Settings, authentication profiles, service packages and authentication services: they give the field values and the Dev Studio steps, a person saves the record, and they never ask for or handle secrets.

## Quick start

1. **Get the plugin ready.** Enable the Infinity Authoring plugin in Claude Code, connect it to your Pega server, and start it once. That first start creates the plugin's skills cache.
2. **Install the add-on.** Download and unzip the add-on, then run:

   ```
   cd Pega-Infinity-26-1-Skills-AddOn
   node install.js --dry-run
   node install.js
   ```

3. **Reload.** Reconnect the plugin, or restart Claude Code. `list-skills` should now return 120 skills.

### Upgrading from an earlier version

This version adds no skills. It makes `search-skills` rank the Dynamic System Settings skill first for "dynamic system setting". Download and unzip it, then run these in its folder.

**From the 48-skill version:** install as usual. The installer sees its own earlier install and reinstalls.

```
cd Pega-Infinity-26-1-Skills-AddOn
node install.js --dry-run
node install.js
node install.js --verify
```

**From the first, 44-skill version:** a plain install stops, because five skills it added have changed. Undo the old version first, then install:

```
cd Pega-Infinity-26-1-Skills-AddOn
node install.js --uninstall --dry-run
node install.js --uninstall
node install.js --dry-run
node install.js
node install.js --verify
```

- The first dry run should say `remove 44 skill folders the add-on added`.
- If you added skills of your own after installing the first version, use `node install.js --dry-run --force` and then `node install.js --force` instead, which keeps them.

Either way, `--verify` should report `1100 manifest entries, 50 add-on skills present`. Reconnect the plugin or restart Claude Code, and `list-skills` should return 120 skills. The guide inside the zip covers both cases under "Upgrade from an earlier version".

The full guide is `README.md` inside the zip. It covers prerequisites, how the install works, upgrading, how to check it, undo, plugin updates and troubleshooting.

## Status

- **14 of the 17 rule types** were create-tested on a Pega 26-1 server.
- **The 3 Service types** are not tested, because they need an existing service package.
- **Map Structured** saves without its field map, which you finish in Dev Studio.
- **Connect File** is deprecated in 26-1. Its skill recommends a File system repository instead.
- **The example payloads** have not been run.

## Licence

This is a derivative of the Pega Infinity AI Plugins skills. It is distributed under the **Pega Infinity AI Plugins License 1.0** ([LICENSE.txt](LICENSE.txt)), which allows use **only in connection with Pegasystems Software**. [NOTICE.md](NOTICE.md) lists the Pega files that were changed.

This project is not made, endorsed or supported by Pegasystems Inc.
