# Pega Infinity 26-1 skills add-on

This add-on gives the [Infinity Authoring](https://github.com/pegasystems/infinity-ai-plugins) Claude Code plugin 55 new Pega Infinity 26-1 skills. It also updates two stock skills, `rules-rule-decision-dataset` and `rules-rule-admin-system-settings`. Its installer checks your setup and takes a backup before it changes anything.

| | |
|---|---|
| Download | [`Pega-Infinity-26-1-Skills-AddOn.zip`](Pega-Infinity-26-1-Skills-AddOn.zip) (1.2 MB) |
| Built for | `@pega/infinity-authoring-plugin` 0.2.4, with stock skills `infinity-skills-0.1.19.zip` |
| Adds | 19 rule-type authoring skills, 26 read-only reviewers and methods, 10 data-instance and packaging skills |
| Replaces | 2 stock skills: `rules-rule-decision-dataset` and `rules-rule-admin-system-settings` |
| Result | 127 top-level skills for 26-1 (stock has 72), and 1,186 manifest entries |
| Needs | Node.js 18 or later, and the plugin installed and started once |

The 19 authoring skills cover these rule types:

| Group | Rule types |
|---|---|
| Decisions | Map Value, Decision Tree, Decision Strategy |
| Declaratives | Declare Constraints, Declare Expressions, Declare Index, Declare Trigger, Declare OnChange |
| Integration | Connect SOAP, Connect SQL, Connect File, Service REST, Service SOAP, Service File |
| Data mapping | Parse Delimited, Parse XML, Map Structured, XML Stream |
| Input | Edit Input |

Each one comes with:
- a `create-rule` schema and a starting stub;
- more examples, including one `update-rule` example that shows which list merge mode to use;
- topic references, and a troubleshooting page listing the real errors seen in testing.

Every write needs your explicit approval and a branch.

The 10 data-instance and packaging skills are guidance only, because `create-rule` can't save data instances. They give the field values and the Dev Studio steps, and a person saves the record. They never ask for or handle secrets. They cover:
- Dynamic System Settings, authentication profiles, service packages and authentication services;
- database tables and repositories;
- OAuth 2.0 client registrations, keystores and access groups;
- Product rules, which are how data instances get into a package.

The seven security reviewers (access roles, role configuration, privileges, access deny, Access When, access groups, and operator access groups) are full review skills. Each has a severity-rated checklist, an example report and test scenarios.

## Quick start

1. **Get the plugin ready.** Enable the Infinity Authoring plugin in Claude Code, connect it to your Pega server, and start it once. That first start creates the plugin's skills cache.
2. **Install the add-on.** Download and unzip the add-on, then run:

   ```
   cd Pega-Infinity-26-1-Skills-AddOn
   node install.js --dry-run
   node install.js
   node install.js --verify
   ```

   `--verify` should report `1186 manifest entries, 57 add-on skills present, 341 skill files match`.
3. **Reload.** Quit Claude Code completely and start it again, or reconnect the plugin. `list-skills` should now return 127 skills.

The plugin reads skill schemas only when its server starts. If `create-rule` says a new rule type such as `Rule-Obj-XML` isn't supported, the old server is still running; quit Claude Code completely so it restarts.

### Upgrading from an earlier version

Many skills changed since the earlier versions, so a plain install over any of them stops and lists them:

| Installed version | Skills listed |
|---|---|
| Third (48 skills, DSS search fix) | 30 |
| Second (48 skills) | 31 |
| First (44 skills) | 28 |

Pick one of two ways. Run every command in the new add-on's folder.

**Option 1 (recommended): undo the earlier version, then install.** This gives the same result as installing on stock.

```
cd Pega-Infinity-26-1-Skills-AddOn
node install.js --uninstall --dry-run
node install.js --uninstall
node install.js --dry-run
node install.js
node install.js --verify
```

The first dry run should say `remove 48 skill folders the add-on added` (or `remove 44` from the first version). Any skill you added yourself after the earlier install is removed with it, so copy it somewhere first.

**Option 2: install over it with `--force`.** This keeps anything you added yourself.

```
node install.js --dry-run --force
node install.js --force
node install.js --verify
```

The dry run should show `Plugin skills: match the add-on base` and the plan `add 7 skill folders, replace 50` (or `add 11 …, replace 46` from the first version). In this version, a `--force` install first removes what the earlier version's skills owned, so the result has the same entries and links as an exact install. In earlier versions it could leave a few old links behind.

Either way, `--verify` should report 1,186 manifest entries, and `list-skills` should return 127 skills. The full guide is `README.md` inside the zip. It covers prerequisites, how the install works, upgrading, checks, undo, plugin updates and troubleshooting.

## Status

Tested on a Pega 26-1 server, in a branch:
- **Creates:** 16 of the 19 rule types were create-tested.
- **Updates:** the update examples for Map Value, XML Stream and Edit Input were tested.
- **Reads:** the security reviewers were run read-only.

Not yet tested, or limited:
- **The 3 Service types:** not create-tested yet, because they need a service package made in Dev Studio first.
- **Map Structured:** saves without its field map, which you finish in Dev Studio.
- **Connect File:** deprecated in 26-1. Its skill recommends a repository instead (`rules-data-repository`).
- **The other 16 update examples:** checked against their schemas, but not run.

## Licence

This is a derivative of the Pega Infinity AI Plugins skills. It is distributed under the **Pega Infinity AI Plugins License 1.0** ([LICENSE.txt](LICENSE.txt)), which allows use **only in connection with Pegasystems Software**. [NOTICE.md](NOTICE.md) lists the Pega files that were changed.

This project is not made, endorsed or supported by Pegasystems Inc.
