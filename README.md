# Pega Infinity 26-1 skills add-on

This add-on gives the [Infinity Authoring](https://github.com/pegasystems/infinity-ai-plugins) Claude Code plugin 57 more Pega Infinity 26-1 skills. You install it by unzipping a folder and adding one line to a settings file. **There is no installer, no script and no command to run.**

| | |
|---|---|
| Download | [`Pega-Infinity-26-1-Skills-AddOn.zip`](Pega-Infinity-26-1-Skills-AddOn.zip) (0.6 MB) |
| Checked with | Infinity Authoring plugin **0.2.7** (recommended) and 0.2.4 |
| Pega version | Infinity **26-1** |
| Adds | **57 skills**: 21 rule types, 24 reviewers and methods, 12 for data instances and packaging |
| Result | `list-skills` shows **135** skills with plugin 0.2.7 (Pega's own: 78), or 129 with 0.2.4 (Pega's own: 72) |
| Changes to Pega's files | None |

## How it works

Pega's server can read extra skills folders, listed under `pega_custom_skills_paths` in its settings file, `config.json`. Your add-on folder and `config.json` are both outside the folder that plugin updates replace, so a plugin update doesn't remove the add-on.

If Pega ships a skill with the same name as one in the add-on, the server uses Pega's.

## Before you start

The Infinity Authoring plugin must already work on this PC: ask Claude to run `list-skills`, and you should get a list. If the plugin isn't installed yet, see "Installing the plugin without a command prompt" below.

## Install

1. **Quit Claude Code completely.**
2. **Download and unzip.** Open [`Pega-Infinity-26-1-Skills-AddOn.zip`](Pega-Infinity-26-1-Skills-AddOn.zip) on GitHub and choose **Download raw file**. In File Explorer, right-click `Pega-Infinity-26-1-Skills-AddOn.zip` and choose **Extract All**. Change the destination to a permanent folder in your user folder, for example:

   ```
   C:\Users\<you>\PegaAddOn
   ```

   Open that folder. You should see `manifest.json` and a `skills` folder directly inside it. If you see only another folder, use that inner folder's path in step 4.
3. **Open the settings file.** In File Explorer's address bar, type `%USERPROFILE%\.infinity-rules-mcp` and press Enter. Make a copy of `config.json`, then open `config.json` in Notepad.
4. **Add the `pega_custom_skills_paths` line**, with your own path. Keep your existing values, and put a comma at the end of the line before it:

   ```json
   {
     "pega_base_url": "https://your-pega-server.example.com",
     "pega_oauth_client_id": "34233104330833666523",
     "pega_infinity_version": "26-1",
     "pega_custom_skills_paths": ["C:/Users/<you>/PegaAddOn"]
   }
   ```

   Use forward slashes (`/`), as shown. Keep the square brackets.
5. **Save, then start Claude Code.**

> **Important:** if the path is wrong, or the folder is later moved, renamed or deleted, Pega's server doesn't start at all, and its tools disappear from Claude. To fix it, correct the path or remove the line, then restart Claude Code.

## Check that it worked

Ask Claude:

1. "Run `list-skills`. How many skills are there?" Expect **135** with plugin 0.2.7, or 129 with 0.2.4.
2. "Run `get-skill` for `rules-rule-obj-mapvalue`." Expect the full Map Value guide.

## Recommended: add the skills guide for Claude

Pega's `search-skills` only searches Pega's own skills. It doesn't find the add-on's, although `list-skills` and `get-skill` do. The add-on folder includes a small Claude Code plugin, `pega-skills-guide`, that tells Claude which extra skills exist. It contains only text, and runs nothing.

1. In File Explorer, go to `%USERPROFILE%\.claude` and make a copy of `settings.json`. Then open `settings.json` in Notepad.
2. Add these entries, with your own path. If `extraKnownMarketplaces` or `enabledPlugins` is already there, add only the inner line to it:

   ```json
   {
     "extraKnownMarketplaces": {
       "pega-addon": { "source": { "source": "directory", "path": "C:/Users/<you>/PegaAddOn" } }
     },
     "enabledPlugins": {
       "pega-skills-guide@pega-addon": true
     }
   }
   ```
3. Save, then restart Claude Code.
4. To check, ask Claude: "Do you have a skill called `pega-addon-skills`?" If it doesn't, type these two lines into Claude Code's message box, one at a time, with your own path, and then restart Claude Code:

   ```
   /plugin marketplace add C:/Users/<you>/PegaAddOn
   /plugin install pega-skills-guide@pega-addon
   ```

Without this step, name the skill yourself, for example: "use `rules-rule-obj-mapvalue`".

## When Pega updates the plugin

You don't need to reinstall the add-on. After an update, repeat the two checks above. The total can change, because Pega may add skills of its own.

If Pega's tools are missing after an update, remove the `pega_custom_skills_paths` line and restart. If that brings them back, the new version no longer accepts the add-on, and the add-on needs a new build. Pega's README doesn't document this setting, so a future version could change it.

## When the add-on itself gets a new version

1. Quit Claude Code.
2. Delete the contents of your `PegaAddOn` folder, but keep the folder.
3. Extract the new zip into it, and start Claude Code. The settings stay the same.

## Upgrading from the version that used `install.js`

You don't have to uninstall it first. That version copied its skills into the plugin's cache, and those copies are used until the plugin next updates. Follow "Install" above, then update the Infinity Authoring plugin. The updated plugin starts from a clean copy of Pega's skills, and the add-on comes from your folder.

Until you update the plugin, `list-skills` shows 131.

## Remove

Delete the `pega_custom_skills_paths` line from `config.json` (and the comma before it), and restart Claude Code. **Do this before you delete the add-on folder.** If you added the skills guide, remove its lines from `settings.json` too.

## Installing the plugin without a command prompt

1. **Node.js 22.14 or newer** and **Java 17 or newer** must be on the PC. Get them from your company's software portal if you can't install software yourself.
2. Open `%USERPROFILE%\.claude\settings.json` in Notepad (create it if it doesn't exist) and add these entries, keeping anything already there:

   ```json
   {
     "extraKnownMarketplaces": {
       "Pega": { "source": { "source": "git", "url": "https://github.com/pegasystems/infinity-ai-plugins.git" }, "autoUpdate": true }
     },
     "enabledPlugins": { "infinity-authoring@Pega": true },
     "env": { "MCP_TIMEOUT": "300000" }
   }
   ```

   `autoUpdate` lets Claude Code update the plugin by itself. `MCP_TIMEOUT` gives the slow first start 5 minutes.
3. Restart Claude Code. The first start downloads about 40 MB from npm and GitHub, so both must be allowed on your network.
4. In File Explorer, create the folder `%USERPROFILE%\.infinity-rules-mcp` if it isn't there. Create `config.json` in it with Notepad, as in step 4 of "Install" but without the `pega_custom_skills_paths` line. Use your Pega server's root address, without `/prweb`. In Notepad's Save dialog, choose **All files**, so that the name doesn't become `config.json.txt`.
5. Restart Claude Code, and sign in to Pega in the browser when asked.

The plugin starts its own server in the background with Node.js and Java. If your company's policy blocks that as well, the plugin can't run, with or without this add-on. Ask your IT team to allow it.

## Troubleshooting

| What you see | What to do |
|---|---|
| Pega's tools are gone after installing | The path in `pega_custom_skills_paths` is wrong, or `config.json` has a missing comma or bracket. Check that the folder contains `manifest.json`, or put your copy of `config.json` back. |
| Still 78 skills (or 72) | Claude Code wasn't fully closed, or the line is missing. Quit it from the system tray too, then start it again. |
| Claude says it can't find a Map Value, SOAP or Kafka skill | It used `search-skills`. Add the skills guide above, or name the skill. |
| The plugin times out on first start | Set `MCP_TIMEOUT` as shown above and restart. |

The server's log is `%USERPROFILE%\.infinity-rules-mcp\logs\infinity-rules-mcp.log`.

## What's in the add-on

**Rule types (21).** Each has a schema for `create-rule`, a starting stub, examples and references. Every write needs your approval and a branch.

| Group | Rule types |
|---|---|
| Decisions | Map Value, Decision Tree, Decision Strategy, Scorecard |
| Declaratives | Declare Constraints, Declare Expressions, Declare Index, Declare Trigger, Declare OnChange |
| Integration | Connect SOAP, Connect SQL, Connect File, Service REST, Service SOAP, Service File |
| Data mapping | Parse Delimited, Parse XML, XML Stream, Map Structured |
| Input and cases | Edit Input, Work Parties |

- All 21 were create-tested on a Pega 26-1 server with plugin 0.2.4. With 0.2.7, all 21 were created again in a branch, with these limits:
  - 14 were saved as available, and all 14 read back as sent.
  - 7 were tested only as **not available**, so that they couldn't affect a live application: Declare Constraints, Declare Expressions, Declare Index, Declare OnChange, Declare Trigger, Service SOAP and Service File. All 7 read back as sent. Pega seems to check such rules less, so this is a weaker test than the one on 0.2.4. Declare Constraints, Declare Expressions, Declare OnChange and Declare Trigger were later switched on for a short run (see below).
  - Service REST reads back normally when it's saved as available. Saved as not available, it can't be read back: on the test server, Pega returned an empty page for it. The rule still exists.
  - `update-rule` was tested once on each of the 21 types, and Pega accepted every update. 20 read back as sent. On XML Stream, the root node's caption was saved, but the copy of it in `pyUserData` went back to the node's name. Strategy and Trigger only had label changes.
  - 15 of the 21 types were run: Map Value, Decision Tree, Scorecard, Decision Strategy, Declare Expressions, Edit Input, XML Stream, Declare Trigger, Declare OnChange, Parse XML, Parse Delimited, Map Structured, Work Parties, Declare Constraints and Connect SQL. All five Map Value rows, the default row included, returned the right result. The Decision Tree returned the right result for three scores, but only false, because the test app always calculates that score as 0; its true result was seen on a test copy that reads the score from a parameter. The Scorecard returned the right band and score for three numbers, but only Medium, for the same reason; High was seen only on a test copy that reads another field. That run also showed that a band's limit is not part of the band, and the Scorecard guide now says so. The Decision Strategy test rule is empty and returned no results, as expected; a test copy with one Set Property step returned the right values for two inputs, so the Strategy guide now shows how to create that step. It was run with an older Pega activity that Pega no longer supports, not through a data flow, and no other kind of step was tested. The Declare Expression was switched on for under a minute: it set its target from two fields and recalculated when one of them changed, then it was switched off again. Conditions and list counts were not run. The Edit Input converted three texts correctly, by name and through a property, but not on a real form; Property-Set doesn't run it. The XML Stream returned the right XML for three sets of values, special characters and a blank included, but only after two missing settings were added (see below); page lists, namespaces and SOAP were not run. The last eight:
    - **Declare Trigger** ran its activity once when a save was queued, before any commit. A committed save, property filters and conditions were not run.
    - **Declare OnChange** ran its activity once for each watched field that changed.
    - **Parse XML** read one element. Nested pages and lists were not run.
    - **Parse Delimited** split on commas and on `|`, and **Map Structured** worked in both directions, but only after settings were corrected (see below).
    - **Work Parties** accepted a role that only the new rule defines, on an evaluation held in memory.
    - **Declare Constraints** refused only the bad values, with the right message for each of its two rows, one free-form and one Math (`lessThanEqualTo`). It stayed silent for a good value and while switched off. It was run on an evaluation held in memory, not on a real form.
    - **Connect SQL** ran a read query on a table in the Pega database: it found a known record, returned no rows for an unknown name, and handled an apostrophe in the value. Only one record was available, so several rows and sorting were not run. Neither were the open, save and delete SQL, values from a named page, and vendor-specific rules.
  - **Not run:** Declare Index, Connect SOAP, Connect File, Service REST, Service SOAP and Service File.
  - **Check the columns in your SQL connectors.** The earlier examples used `pyID` and `pyLabel`, which many data classes don't have. Pega saves such a query without a warning, and it fails only when it runs.
  - **If you created Declare Constraints rules with an earlier zip,** they lack two blocks on each row, `pyFunctionData` and `pyRequiredConditionFunctionData`. Pega saves them empty, and a later update can be refused with "Empty/null string has been passed without """ when the rule is available. To repair a rule, fill both blocks with `update-rule`; the skill's `constraint-rows` page shows how. This was done on one test rule, which then worked. The schema now refuses a new constraint without them. The Math functions accept only numeric properties; Pega refuses a text one.
  - **If you created Map Structured or Parse Delimited rules with an earlier zip,** check them:
    - **Map Structured:** set the rule's `pyPadCharacter` to `Space`. Left blank, the rule saves but fails when it runs ("Invalid default pad character value"). Also clear `pyPadCharacter` on the rows: the earlier examples used `1`, which fills the fields with ones. New rules now get encoding `Default`, justification `Left` and padding `Space`; that filling was tested offline only.
    - **Parse Delimited:** when each field goes to its own property, set `pyProcessingMethod` to `details`. The earlier examples used `build-value`, which only works with a Value List and otherwise returns nothing, without an error. For any delimiter other than a comma, set `pyFieldFormat` to `Custom`, because `CSV` ignores the delimiter. Several one-field steps in a row, and `Custom` with a Value List, were not run.
  - **If you created Edit Input or XML Stream rules with an earlier zip,** repair them with `update-rule`. For both types, set `pyRuleAvailable` to `Yes`; without it, Pega can't find the rule by name. For XML Stream, also set `pyJavaGenerateAPIVersion` to `04-02`; without it, the XML contains `<pega:…>` tags instead of the values, and Pega shows the warning "Deprecated HTML directives". This zip's schemas fill these in. A new XML Stream created with the fixed schema was saved with both settings and no warning; the fixed Edit Input schema has not been create-tested yet.
  - **New Connect SOAP, Connect File and Declare Trigger rules now get defaults that Pega's own form sets.** They are added only to new rules, never by `update-rule`, and a value you send yourself wins.
    - **Connect SOAP:** `pyHttpVersion` `1` and `pyEnableMTOM` `true`. Without them, Pega probably calls with HTTP 1.0 and MTOM off.
    - **Connect File:** `pyIsOverwrite` `Fail`, plus the status and message properties. With `Fail`, writing to a file that already exists probably returns an error.
    - **Declare Trigger:** `pzImplRuleSetVersion` `07-01-01`. Pega should then refuse a trigger whose activity isn't of type Trigger.
    - **Tested:** one rule of each type was created with these values, saved as not available, and read back as sent. The trigger was later switched on and ran. The filling itself was tested offline with the plugin's own validator. The other effects come from Pega's code and form, not from a run.
    - **Rules made with an earlier zip** don't have these values. The three skills explain what to do about them.
- For the service types, the service package must already exist, and its access group must be able to see the rule's ruleset.
- Connect File is deprecated in 26-1. The skill recommends a File system repository instead.

**Reviewers and methods (24), read-only.** Access roles, groups, privileges, When and Deny rules, operators, authentication services, OAuth clients, HTTP and JMS connectors, databases, file and email listeners, data flows, Constellation, legacy list and summary views, rule filters and functions, system and cloud-migration settings, and impact analysis.

**Data instances and packaging (12), guidance only.** Dynamic System Settings, authentication profiles and services, service packages, database tables, repositories, OAuth 2.0 client registrations, keystores, access groups, Kafka, email accounts, and Product rules. A person saves the record. These skills never ask for or handle secrets.

### Changes from the previous version

- **No installer.** `install.js` is gone.
- **Four skills left out, because Pega now ships them:** `rules-rule-decision-dataset`, `rules-rule-admin-system-settings`, `methodology-browser-assist` and `methodology-data-admin-googlebigquery`. The Kafka and Dynamic System Settings pointers that the add-on had put in the first two are gone with them; the skills they pointed to are still here.
- **Overlap to know about:** Pega 0.2.7 has its own new access group and authentication service skills, `methodology-data-admin-accessgroup` and `methodology-data-admin-authservice`. Where they disagree with the add-on's, follow Pega's.
- **24-2 and 25-1:** the add-on's skills are now also listed when the server is set to these versions, but they were written and tested only for 26-1.

## Status

**Loading the add-on:** checked with plugin 0.2.4 and 0.2.7, including a plugin update from one to the other. All 21 rule types were created with 0.2.7; see "What's in the add-on" for the limits of that test. The add-on has not been tried on a PC where the command prompt is blocked.

**The skills** were tested on a Pega 26-1 server with plugin 0.2.4, in a branch:
- **Creates:** all 21 rule types were create-tested, all three Service types included. For Scorecard, only a true/false predictor and the `SUM` combiner were tested.
- **Updates:** the update examples for Map Value, XML Stream, Edit Input and Map Structured were tested. Map Structured's update saved its field map rows.
- **Reads:** the security reviewers were run read-only. The other reviewers' scenarios were run against live records and pasted View XML where the records exist.

Not yet tested, or limited:
- **Service types:** the service package must already exist, and its access group must be able to see the rule's ruleset, or the save is refused.
- **Connect File:** deprecated in 26-1. Its skill recommends a repository instead (`rules-data-repository`).
- **The other 17 update examples:** checked against their schemas, but not run.
- **Some reviewer scenarios:** they need records the test server doesn't have, such as a SAML service, a JMS connector or a proposition filter. Each skill's `tests/scenarios.json` lists them.

## Licence

This add-on is based on the Pega Infinity AI Plugins skills. It is distributed under the **Pega Infinity AI Plugins License 1.0** ([LICENSE.txt](LICENSE.txt)), which allows use **only in connection with Pegasystems Software**. [NOTICE.md](NOTICE.md) says what the add-on contains.

This project is not made, endorsed or supported by Pegasystems Inc.
