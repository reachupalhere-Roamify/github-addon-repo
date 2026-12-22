# Pega Infinity 26-1 skills add-on

This add-on gives the [Infinity Authoring](https://github.com/pegasystems/infinity-ai-plugins) Claude Code plugin 48 new Pega Infinity 26-1 skills, and an updated `rules-rule-decision-dataset` skill. It comes with an installer that checks and backs up before it changes anything.

| | |
|---|---|
| Download | [`Pega-Infinity-26-1-Skills-AddOn.zip`](Pega-Infinity-26-1-Skills-AddOn.zip) (1.0 MB) |
| Built for | `@pega/infinity-authoring-plugin` 0.2.4, with stock skills `infinity-skills-0.1.19.zip` |
| Adds | 17 rule-type authoring skills, 26 read-only reviewers and methods, 5 data-instance skills |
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

### Upgrading from the previous version (44 skills)

If you installed the earlier version of this add-on, a plain `node install.js` stops: four skills it added now have links to the new skills, so they would be replaced. Download and unzip this version, then, in its folder, undo the old version and install the new one:

```
cd Pega-Infinity-26-1-Skills-AddOn
node install.js --uninstall --dry-run
node install.js --uninstall
node install.js --dry-run
node install.js
node install.js --verify
```

- The first dry run should say `remove 44 skill folders the add-on added`.
- `--verify` should report `1100 manifest entries, 49 add-on skills present`.
- Then reconnect the plugin or restart Claude Code, and `list-skills` should return 120 skills.

If you added skills of your own after installing the earlier version, use `node install.js --dry-run --force` and then `node install.js --force` instead, which keeps them. The guide inside the zip explains both ways under "Upgrade from the previous version".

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
