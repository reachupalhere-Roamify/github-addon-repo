# Pega Infinity 26-1 skills add-on

This add-on gives the [Infinity Authoring](https://github.com/pegasystems/infinity-ai-plugins) Claude Code plugin 59 new Pega Infinity 26-1 skills. It also updates two stock skills, `rules-rule-decision-dataset` and `rules-rule-admin-system-settings`. Its installer checks your setup and takes a backup before it changes anything.

| | |
|---|---|
| Download | [`Pega-Infinity-26-1-Skills-AddOn.zip`](Pega-Infinity-26-1-Skills-AddOn.zip) (1.3 MB) |
| Built for | `@pega/infinity-authoring-plugin` 0.2.4, with stock skills `infinity-skills-0.1.19.zip` |
| Adds | 21 rule-type authoring skills, 26 read-only reviewers and methods, 12 data-instance and packaging skills |
| Replaces | 2 stock skills: `rules-rule-decision-dataset` and `rules-rule-admin-system-settings` |
| Result | 131 top-level skills for 26-1 (stock has 72), and 1,240 manifest entries |
| Needs | The Infinity Authoring plugin 0.2.4, set up and started once; Node.js 22.14 or newer and Java 17 or newer, as the plugin requires. No command prompt needed: see [Installing on a new machine](#installing-on-a-new-machine) |

The 21 authoring skills cover these rule types:

| Group | Rule types |
|---|---|
| Decisions | Map Value, Decision Tree, Decision Strategy, Scorecard |
| Declaratives | Declare Constraints, Declare Expressions, Declare Index, Declare Trigger, Declare OnChange |
| Integration | Connect SOAP, Connect SQL, Connect File, Service REST, Service SOAP, Service File |
| Data mapping | Parse Delimited, Parse XML, Map Structured, XML Stream |
| Input | Edit Input |
| Case management | Work Parties |

Each one comes with:
- a `create-rule` schema and a starting stub;
- more examples, including one `update-rule` example that shows which list merge mode to use;
- topic references, and a troubleshooting page listing the real errors seen in testing.

Every write needs your explicit approval and a branch.

The 12 data-instance and packaging skills are guidance only, because `create-rule` can't save data instances. They give the field values and the Dev Studio steps, and a person saves the record. They never ask for or handle secrets. They cover:
- Dynamic System Settings, authentication profiles, service packages and authentication services;
- database tables and repositories;
- OAuth 2.0 client registrations, keystores and access groups;
- Kafka instances and data sets, and email accounts and listeners;
- Product rules, which are how data instances get into a package.

The reviewers are full review skills: the seven security reviewers (access roles, role configuration, privileges, access deny, Access When, access groups, and operator access groups), and 17 more for integration, platform and legacy rules, such as authentication services, HTTP and JMS connections, file and email listeners, data flows, Constellation, legacy list and summary views, rule filters and functions, and system and cloud-migration settings. Each has the fields to read, a severity-rated checklist, an example report and test scenarios. This version corrects 14 of them after their scenarios were run on a 26-1 server and on pasted View XML.

## Installing on a new machine

These steps follow the same order as Pega's [Infinity Authoring plugins README](https://github.com/pegasystems/infinity-ai-plugins):
1. prerequisites;
2. install the plugin;
3. set it up with `pega-setup`;
4. then add this add-on, and restart and check.

**No command prompt needed.** Every step can be done without opening `cmd` or a terminal:
- edit settings in Notepad;
- download and unzip in the browser and File Explorer;
- let Claude Code run the commands.

Claude Code asks you before it runs each command; approve it in the Claude window. If you do have a terminal, the commands are shown too.

If the plugin already works on the machine, skip to step 4.

### 1. Prerequisites

- **Claude Code**, the desktop app or the CLI.
- **Node.js 22.14 or newer**, which the plugin needs to start its server.
- **Java 17 or newer**, which runs the plugin's server.

Install them from your company's software portal if you can't install software yourself. To check them without a terminal, open Claude Code and ask: "run `node --version` and `java -version` and tell me the results".

The plugin's first start downloads its server and skills (about 40 MB) from npm and GitHub. If your network blocks either one, ask your IT team to allow them.

### 2. Install the plugin

**Without a terminal:**
1. In File Explorer, go to `%USERPROFILE%\.claude` and open `settings.json` in Notepad. Create the file if it doesn't exist.
2. Add these entries, keeping anything already there:

   ```json
   {
     "extraKnownMarketplaces": {
       "Pega": { "source": { "source": "git", "url": "https://github.com/pegasystems/infinity-ai-plugins.git" } }
     },
     "enabledPlugins": { "infinity-authoring@Pega": true },
     "env": { "MCP_TIMEOUT": "300000" }
   }
   ```

   `MCP_TIMEOUT` gives the plugin's first start 5 minutes, because it unpacks about 1,000 skills.
3. Save the file, then quit Claude Code completely and start it again.

**With a terminal**, Pega's commands do the same:

```
claude plugin marketplace add https://github.com/pegasystems/infinity-ai-plugins.git
claude plugin install infinity-authoring@Pega
```

Still add the `MCP_TIMEOUT` line above to `settings.json`.

### 3. Set up the plugin

1. Start a new Claude Code session and ask it to run **`pega-setup`**. The skill asks for:
   - your Pega environment's base URL: the root URL only, without `/prweb` or any other path;
   - the OAuth client ID, which your Pega administrator gives you;
   - the Infinity version: `26-1`.
2. Sign in to Pega in the browser yourself when Claude shows the authorize link. Never paste a password or token into the chat.
3. Ask Claude to run `list-skills`. The stock 0.2.4 plugin returns **72** skills. This first start also creates the plugin's cache, `%USERPROFILE%\.infinity-rules-mcp`, which the add-on installs into.

If you're moving from another machine, don't copy its `.infinity-rules-mcp` folder: it can hold sign-in data. Set the plugin up fresh instead.

### 4. Download and unzip the add-on

1. In your browser, download [`Pega-Infinity-26-1-Skills-AddOn.zip`](https://github.com/reachupalhere-Roamify/github-addon-repo/raw/main/Pega-Infinity-26-1-Skills-AddOn.zip).
2. In File Explorer, right-click the zip, choose **Extract All**, and extract it to your Downloads folder. You get the folder `Downloads\Pega-Infinity-26-1-Skills-AddOn`.

### 5. Install the add-on

**Without a terminal**, ask Claude Code to run the installer for you. Paste this into Claude Code, changing the path if you extracted the zip somewhere else:

> In the folder `%USERPROFILE%\Downloads\Pega-Infinity-26-1-Skills-AddOn`, run `node install.js --dry-run` and show me the plan. If it says `Target state: stock (unchanged)`, run `node install.js`, then `node install.js --verify`, and show me the results.

**With a terminal**, run the same commands yourself in that folder:

```
node install.js --dry-run
node install.js
node install.js --verify
```

What to expect:
- The dry run changes nothing. On a fresh plugin it shows `Target state: stock (unchanged)`.
- The install takes a backup first.
- `--verify` should end with `Verify: OK. 1240 manifest entries, 61 add-on skills present, 397 skill files match.`

### 6. Restart and check

1. Quit Claude Code completely and start it again. The plugin reads the new skills and schemas only when its server starts. (Pega's equivalent is `/reload-plugins` or a new session.)
2. Ask Claude to run `list-skills`. It should now return **131** skills.
3. Ask Claude to search skills for "Map Value rule authoring". `rules-rule-obj-mapvalue` should come first.

If something's off:
- **`list-skills` still returns 72, or `create-rule` says a new rule type such as `Rule-Obj-WorkParties` isn't supported:** the old server is still running. Quit Claude Code completely and start it again.
- **Step 3 gave a number other than 72:** your plugin isn't version 0.2.4. Read "Other plugin versions" in the `README.md` inside the zip before installing.
- **Claude can't run commands on the machine:** ask your IT team whether Claude Code is allowed to start `node`. The plugin itself starts its server through `npx`, so if the plugin works, the installer can usually run too.
- **To undo:** ask Claude to run `node install.js --uninstall` in the add-on folder. It puts the plugin back as it was.

### Updating the plugin later

When Pega publishes a new plugin version, update the plugin first, then install the add-on again: an update replaces the skills cache. With a terminal, Pega's commands are:

```
claude plugin marketplace update Pega
claude plugin update infinity-authoring@Pega
```

Then repeat steps 5 and 6. The add-on is built for plugin 0.2.4. If the new version lists a number other than 72 skills, read "Other plugin versions" in the `README.md` inside the zip first.

The `README.md` inside the zip is the full guide. It covers how the installer works, its options, checks, undo, plugin updates and troubleshooting.

### Upgrading from an earlier version

Skills changed since every earlier version, so a plain install over any of them stops and lists them:

| Installed version | Skills listed |
|---|---|
| Fifth (59 skills) | 16 |
| Fourth (55 skills) | 22 |
| Third (48 skills, DSS search fix) | 46 |
| Second (48 skills) | 46 |
| First (44 skills) | 43 |

Pick one of two ways. Run every command in the new add-on's folder. Without a terminal, ask Claude Code to run them there one at a time and show you each result, as in step 5.

**Option 1 (recommended): undo the earlier version, then install.** This gives the same result as installing on stock.

```
cd Pega-Infinity-26-1-Skills-AddOn
node install.js --uninstall --dry-run
node install.js --uninstall
node install.js --dry-run
node install.js
node install.js --verify
```

The first dry run should say `remove 59 skill folders the add-on added` from the fifth version, `remove 55` from the fourth, `remove 48` from the second or third, or `remove 44` from the first. Any skill you added yourself after the earlier install is removed with it, so copy it somewhere first.

**Option 2: install over it with `--force`.** This keeps anything you added yourself.

```
node install.js --dry-run --force
node install.js --force
node install.js --verify
```

The dry run should show `Plugin skills: match the add-on base` and the plan `add 0 skill folders, replace 61` from the fifth version, `add 4 …, replace 57` from the fourth, `add 11 …, replace 50` from the second or third, or `add 15 …, replace 46` from the first. A `--force` install first removes what the earlier version's skills owned, so the result has the same entries and links as an exact install.

Either way, `--verify` should report 1,240 manifest entries, and `list-skills` should return 131 skills. The full guide is `README.md` inside the zip. It covers prerequisites, how the install works, upgrading, checks, undo, plugin updates and troubleshooting.

## Status

Tested on a Pega 26-1 server, in a branch:
- **Creates:** all 21 rule types were create-tested, all three Service types included. For Scorecard, only a true/false predictor and the `SUM` combiner were tested.
- **Updates:** the update examples for Map Value, XML Stream, Edit Input and Map Structured were tested. Map Structured's update saved its field map rows.
- **Reads:** the security reviewers were run read-only. The other reviewers' scenarios were run against live records and pasted View XML where the records exist.

Not yet tested, or limited:
- **Service types:** the service package must already exist, and its access group must be able to see the rule's ruleset, or the save is refused.
- **Connect File:** deprecated in 26-1. Its skill recommends a repository instead (`rules-data-repository`).
- **The other 17 update examples:** checked against their schemas, but not run.
- **Some reviewer scenarios:** they need records the test server doesn't have, such as a SAML service, a JMS connector or a proposition filter. Each skill's `tests/scenarios.json` lists them.

## Licence

This is a derivative of the Pega Infinity AI Plugins skills. It is distributed under the **Pega Infinity AI Plugins License 1.0** ([LICENSE.txt](LICENSE.txt)), which allows use **only in connection with Pegasystems Software**. [NOTICE.md](NOTICE.md) lists the Pega files that were changed.

This project is not made, endorsed or supported by Pegasystems Inc.
