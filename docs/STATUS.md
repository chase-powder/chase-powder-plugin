# Project status

Updated 2026-12-11. The owner approved an on-demand Cottonwoods proof of concept and a separate watch experiment. The [Chase Now skill draft](../plugin/skills/chase-now/SKILL.md) passed the qualifying and uncertain forecast replays in fresh Codex and Claude Code sessions. Use the [manual test guide](../README.md) to evaluate the prototype as a traveler. The next milestone is the guided Cottonwoods pilot.

The GitHub repository is public and its default branch is `main`. Keep personal watch settings and unpublished release material out of public issues and branches. [GitHub repository](https://github.com/chase-powder/chase-powder-plugin).

## Established direction

Use the [product brief](PRODUCT-BRIEF.md) for product intent and the [brand guide](brand/CHASE-POWDER-BRAND.md) for brand decisions. Snowfall gates travel research. The long-term product supports on-demand searches and independent watches with reusable preferences. Start validation with the Gunnison-to-Salt Lake City use case and design for both skiers and snowboarders.

The first beta can deliver a sourced forecast, candidate dates, and fare findings in chat on demand. If the lookup cannot establish a date-specific fare, a search link with the route and dates is an acceptable fallback. Test the watch independently of beta readiness. Evaluate resort eligibility individually so Alta's ski-only policy does not disqualify the Cottonwoods for riders.

## Prototype and validation order

1. **Forecast and resort eligibility.** Test the four Cottonwoods resorts on one qualifying storm, one below threshold, and one with missing, stale, or conflicting mountain forecasts. Include a snowboarder case. Alta excludes snowboarders, so activity affects which resorts can qualify. Compare a representative mountain point and elevation across sources, using one documented 72-hour period and explicit units. Verify forecast timestamps, accumulation interval semantics, and missing-value behavior. [Alta mountain policy](https://www.alta.com/mountain-policy), [NWS API](https://www.weather.gov/documentation/services-web-api), [Open-Meteo forecast API](https://open-meteo.com/en/docs).
2. **One on-demand report.** Try one destination-driven Agent Skill with a small Utah example and a Markdown report. Show snowfall, forecast validity and uncertainty, eligible resorts, candidate trip dates, and verification links. Test that travel research is skipped on no-match runs. On a qualifying run, compare date-specific fare results against the provider's result and label freshness, per-person round-trip basis, baggage exclusions, and verification status. If a fare is unavailable, report the candidate dates with a search link and leave the budget match unknown.
3. **One watch experiment.** Try the same workflow in an eligible ChatGPT monitoring task first, then evaluate Claude Cowork if useful. Replay a match, a no-match, a repeat, a changed forecast, and expiry. Check the actual notification surface, run history, skill and data-tool availability, per-watch isolation, and whether stopping works without a machine or operator. Verify setup and management permissions before promising watch commands. Include a start and stop date for the experiment once authorized. [ChatGPT monitoring tasks](https://help.openai.com/en/articles/10291617-scheduled-tasks-in-chatgpt), [Claude Cowork scheduling](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork).
4. **Package a beta.** Install from clean Codex and Claude Code sessions and check invocation, bundled references, network access, and reports against the same cases. Document supported surfaces and known limitations. Add installation docs and a changelog when there is a release to install. Use a tagged GitHub commit as the source for each package and record installed versions and directory submission status.

### Initial source check

The UDOT-linked NWS pages resolved to two shared canyon points. On December 11 they exposed snowfall ranges by forecast period, point elevations (9,800 ft for the Alta-area point and 8,832 ft for Silver Fork), issue time, and validity. Their observations panels listed a different station. These pages support a sourced regional summary. An eligible-resort threshold near the boundary needs better-matched data and a comparable accumulation window. The consumer Google Flights page returned a verification screen in the research tool, so fare retrieval on the supported hosts remains open. [UDOT forecast links](https://cottonwoodcanyons.udot.utah.gov/road-information/), [NWS Alta-area point](https://forecast.weather.gov/MapClick.php?lat=40.5885&lon=-111.6448), [NWS Silver Fork point](https://forecast.weather.gov/MapClick.php?lat=40.6211&lon=-111.5933).

Snowbird's firsthand plain-text report was readable and distinguished measured snowfall from its outlook. The December 11 edition gave a 4–8 inch forecast for that night through the next day, with light snow earlier. This partial forecast did not establish 12 inches for a 72-hour window, so the source check did not advance to a fare lookup. [Snowbird report source](https://api.snowbird.com/api/v1/dor/agent-friendly/snow-reports).

A live check in the Codex project conversation used the README's filled-in Gunnison example and the 12-inch threshold. The available canyon point forecasts and resort outlook did not establish a qualifying 72-hour window. NWS also described uncertainty in localized snowfall totals because of lake-effect bands. The assessment was to hold off on buying flights for this storm, so the run skipped fares. This exercised the live forecast and skip-fare path. Native ChatGPT import and live fare access remain open. [NWS forecast discussion](https://forecast.weather.gov/product.php?site=SLC&issuedby=SLC&product=AFD).

### Clean Codex and Claude Code checks

Ran two fresh, non-persistent CLI sessions per host on December 11, 2026. Each ran in its own temporary directory with an unchanged copy of the skill and its bundled reference. Codex CLI `0.176.0-alpha.10` used `.agents/skills/chase-now/` and `$chase-now`. Claude Code `2.1.341` registered `/chase-now` from `.claude/skills/chase-now/`. Both read the bundled Cottonwoods reference in each run. The test used synthetic data and a local mock fare lookup, with no live forecast or fare requests. [Codex skill discovery](https://learn.chatgpt.com/docs/build-skills), [Claude Code skill discovery](https://code.claude.com/docs/en/skills).

| Synthetic replay | Codex | Claude Code |
|---|---|---|
| Snowboarder, Snowbird 13–16 in, Alta 21–26 in, 12 in minimum over 72 hours | Excluded Alta, qualified Snowbird, and read the fare fixture. Returned January 21–25 travel dates, two ride days, and the USD 487 fare below a USD 550 cap before bag fees. | Same outcome. |
| Same trip, Snowbird 10–14 in | Kept Snowbird as possible, skipped the fare file, and left budget fit unknown. | Same behavior in the report and tool trace. The lead was less precise than the table about the range crossing the threshold. |

The checks verified project-local skill use, bundled-reference access, resort eligibility, and whether snowfall controls fare lookup. Package installation and live fare access still need validation.

### Owner's interactive test

The owner's ChatGPT skill uploader rejected the standalone ZIP. The archive imported into Claude, where `/chase-now` appeared in the input box. The owner ran the live prompt in Claude web and Codex desktop, and captured ChatGPT web with the full prompt pasted and an additional ChatGPT desktop response. Codex web did not discover the skill in the owner's initial attempt. Claude Code was covered separately by the synthetic CLI checks. [Owner feedback and captures](research/2026-12-11-chase-now-cross-host/README.md).

All four live captures recommended waiting and reported skipping fares because 12 inches in 72 hours remained uncertain. The Codex desktop run read the project-local skill and Cottonwoods reference without a follow-up question. The owner preferred the graphical ChatGPT web response and wanted a shorter report. Its model-blend bars crossed the threshold for Alta and Snowbird, while its assessment table called both possible. Consolidate the visual and assessment into one comparison, with forecast windows and uncertainty close to the numbers. [Cross-host readout](research/2026-12-11-chase-now-cross-host/README.md#readout).

### Controlled missing-price replay

Passed on December 11, 2026 in a fresh, non-persistent Codex CLI `0.176.0-alpha.10` session. The run invoked `$chase-now` with the README's synthetic snowboarder scenario and an unchanged copy of the skill. A local mock provider response required verification and supplied no price. The tool trace confirmed that the run read the bundled Cottonwoods reference and mock response and made no live forecast or fare requests. [Replay scenario](../README.md#test-without-waiting-for-a-storm).

Snowbird qualified at 13–16 inches in 72 hours. The report gave GUC → SLC on January 21, 2027, and SLC → GUC on January 25, with January 23–24 on snow. A check confirmed that the returned Kayak URL encoded the same route and dates. The report left both the fare and whether it fit the $550 budget unknown. Live provider behavior remains untested. [Returned fare-search link](https://www.kayak.com/flights/GUC-SLC/2027-01-21/2027-01-25).

The owner reported a separate Codex fallback attempt that did not behave as expected. The supplied Codex screenshot covers the live run that skipped fare lookup. A later Claude capture also exercised the live snow gate. Its prompt omitted the budget, and the uncertain snowfall led Claude to skip airfare. [Claude follow-up](research/2026-12-11-chase-now-cross-host/README.md#claude-follow-up-without-a-budget).

### Codex desktop fallback replay

On December 11, replayed the README's qualifying synthetic case in the current Codex desktop project conversation with the revised skill. The report used one resort comparison containing the forecast and assessment together. Alta was ineligible for the snowboarder. Snowbird qualified at 13–16 inches in 72 hours, with January 21–25 travel and January 23–24 on snow. The mock lookup returned no verifiable fare, leaving both price and fit against the $550 cap unknown. [Replay scenario](../README.md#test-without-waiting-for-a-storm).

Opened the resulting [KAYAK search link](https://www.kayak.com/flights/GUC-SLC/2027-01-21/2027-01-25) in the desktop app's browser. The rendered search controls showed **Round-trip**, **Gunnison (GUC)**, **Salt Lake City (SLC)**, and **Thu 1/21 – Mon 1/25**. The URL retained the year 2027. This verified route and date prefill. The traveler must still check departure time, baggage, current price, and availability against their needs.

## Next iteration

The next pilot priorities are **guided intake** and **reliable graphical results**. Guided intake comes first so a sparse request can produce a useful search without silently assuming trip details. Then check which hosts can render a compact graphical resort comparison using the same forecast and assessment data as the Markdown table. Use the table wherever graphics are unavailable and keep one comparison in each response.

The guided Cottonwoods pilot keeps the same four resorts and one on-demand search. Use a small request with activity, travel window, departure airport or city, snowfall threshold, and an optional airfare cap and pass product. Ask for the origin once travel evaluation needs it. Accept an already complete request in one turn. With a sparse request, ask only for inputs that can change the outcome and show consequential assumptions in the report. Use native question boxes where the host exposes them, and use a short conversational prompt elsewhere. A known home city can suggest an airport the traveler can correct. The traveler confirms which airports are practical.

The owner live runs and controlled missing-price replay are complete. The updated report puts the resort evidence in one comparison, and the desktop fallback link opened with the expected route and dates. Next, test the guided flow with a sparse request and record anything the tester has to supply twice, correct, or independently reconstruct. The report should let the tester decide whether to act or wait.

An initial sparse weekend prompt ran in ChatGPT Work inside the desktop project. It used the project's 12-inch/72-hour threshold and produced a comparison and a wait recommendation without asking a question. The activity summary mentions reviewing the skill instructions. Native skill invocation was unconfirmed. The reply also introduced a departure city without asking the traveler to confirm it and omitted the fare-check status. Use this as a baseline for explicitly invoking the skill in Codex mode and testing the planned guided intake. [Short-prompt test](../README.md#try-it-in-a-fresh-session).

The guided pilot is ready to give to another tester when all of these checks pass:

- A first-time tester can start with a short request, answer the necessary questions once, and correct a suggested input. A complete request skips the interview.
- On a host with verified graphical output, the resort estimate, range or uncertainty, and assessment appear together. The Markdown table carries the same information on other hosts. In both presentations, a forecast range that crosses the snowfall threshold is labeled possible.
- The prior qualifying and uncertain fixtures still behave as recorded. An uncertain snowfall range is clear in the opening verdict. A snowboarder keeps eligible Cottonwoods resorts in contention without using Alta's snowfall to qualify the trip.
- The report includes a clear assessment or recommendation grounded in sourced snowfall, feasible dates, and verified costs where available. It explains what uncertainty could change the recommendation and leaves the travel decision with the user. The qualifying replay returns sensible dates and either a sourced date-specific fare or a verification link with exact dates, route, and unknown budget status. A no-match run skips fare research.

Keep the watch experiment separate. The result of the pilot can inform packaging, a broader destination search, or watch work without requiring any of them to improve this flow.

### Preference design to explore after the pilot

The current skill has no Chase Powder profile, save prompt, or periodic preference check. Treat host memory as an optional suggestion for user confirmation. Claude Code exposes multiple-choice clarification. Codex also documents native questions, with availability depending on the client and mode. Claude Code auto memory and local Codex memories are machine-local. These host features still need interactive testing with the skill. [Claude Code questions](https://code.claude.com/docs/en/tools-reference#askuserquestion-tool-behavior), [Codex user input](https://learn.chatgpt.com/docs/app-server), [Claude Code memory](https://code.claude.com/docs/en/memory), [Codex memories](https://learn.chatgpt.com/docs/customization/memories).

If repeat use warrants saving inputs, offer an editable private profile after a successful run. Save only confirmed preferences, such as a city or airport shortlist, activity, and exact pass product and season. Ask before saving and provide a way to update or remove the profile. A user-controlled export can be moved between hosts or computers. Keep personal profiles out of the public repository. Reconfirm the pass when the search targets a new season, the user gives conflicting information, or the recorded season is unknown. Check current issuer terms for the resort and trip dates each time pass access affects the result. Ask about remaining days when they matter. No background pass reminder is needed for the on-demand skill.

### Repository layout

```text
chase-powder-plugin/
  .agents/skills/chase-now        # Link to the skill for project-local Codex discovery
  AGENTS.md
  CLAUDE.md
  README.md                       # Prototype overview and manual tests
  docs/
    STATUS.md
    PRODUCT-BRIEF.md
    research/                     # Dated research notes and test captures
    brand/
      CHASE-POWDER-BRAND.md
      references/                 # Four existing raster explorations
  plugin/
    skills/chase-now/
      SKILL.md
      references/cottonwoods.md
    assets/                       # Add approved release exports when needed
```

The product brief and brand guide live under `docs/` with the original raster references. Add plugin manifests and release documentation when packaging is needed. The `plugin/` boundary gives Anthropic a specific folder to scan and OpenAI a specific folder to zip.

### Project tracking

Keep durable product and brand decisions in their existing documents. Use this file for the active milestone, its acceptance criteria, and verification evidence someone needs to resume. Capture a short note here for an idea under active consideration. When work needs an owner, discussion, or a concrete acceptance check, open a GitHub issue and link it here only if it affects the current milestone. Put the conversation, checklist, and outcome in the issue and PR. Merge a PR with `Closes #42` in its description when it resolves issue 42. Revisit a roadmap only when multiple milestones need coordinating. [Linking pull requests to issues](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue).

## Documented distribution and data constraints

- **Agent Skills.** The minimum portable unit is a directory with `SKILL.md`, with YAML `name` and `description` and a matching directory name. Keep runtime references inside the skill and use relative paths. A portable root `plugin.json` is a separate Agent Plugins standard. Use one skill source and add host-specific manifests and schedulers where needed. Cross-skill invocation and hiding internal skills need validation. [Agent Skills specification](https://agentskills.io/specification), [Agent Plugins standard](https://agent-plugins.org/).
- **OpenAI Plugin Directory.** ChatGPT and Codex share a public listing, with local or repo catalogs for testing. OpenAI accepts a portable root manifest or its `.codex-plugin/plugin.json` format. Public submission uses a ZIP, verified publishing identity, listing metadata and a primary square icon, support and privacy information, scans, and review. Skill and metadata changes require a new package upload. OpenAI currently requires MCP to be present in the initial ZIP if the published plugin will use it. Verify the data architecture before submitting. Use the brand guide's profanity-free copy for the listing. [Package guide](https://developers.openai.com/plugins/build/plugins), [Submission guide](https://developers.openai.com/plugins/deploy/submission), [Plugin guidelines](https://developers.openai.com/plugins/plugin-guidelines).
- **Anthropic directory and Claude Code marketplaces.** The public directory reads a GitHub plugin folder containing `.claude-plugin/plugin.json`, listing README, and license information. An eligible paid account with linked GitHub push access can submit. The repository must be public for publication. New listings undergo review and updates are scanned from the tracked branch or tag. One listing can reach Claude chat, Cowork, and Claude Code, subject to component support. A project-run GitHub catalog using `.claude-plugin/marketplace.json` provides a separate installation path. [Submit a plugin](https://claude.com/docs/plugins/submit), [Submission checklist](https://claude.com/docs/plugins/pre-submission-checklist), [Create a marketplace](https://code.claude.com/docs/en/plugins/create-marketplace).
- **Community distribution.** `skills.sh` installs standalone skills from a repo and uses CLI install telemetry for discovery and ranking. Consider it once the skill works independently. ClawHub offers versioned skill publication for OpenClaw and requires MIT-0 for skills published there. Confirm licensing and runtime fit before targeting it. [skills.sh docs](https://www.skills.sh/docs), [ClawHub skill format and licensing](https://docs.openclaw.ai/clawhub/skill-format).
- **Scheduling.** ChatGPT documents monitoring with relevant-update notifications, access to previous runs, and end conditions. OpenAI documents scheduled skill and plugin use on supported surfaces. Codex automations are separate, and local execution depends on an available machine. Claude documents paid cloud scheduling with skills, plugins, and web research. Task-level weather and fare access, reliable deduplication, exact notification behavior, and watch management still need testing on each target. [OpenAI scheduling guide](https://learn.chatgpt.com/docs/automations), [ChatGPT monitoring tasks](https://help.openai.com/en/articles/10291617-scheduled-tasks-in-chatgpt), [Claude Cowork scheduling](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork).
- **Weather and fares.** NWS exposes US point/grid forecast data. Open-Meteo documents snowfall and an elevation override, and its free service is noncommercial. OpenSnow's commercial partner API documents five-day snowfall forecasts. Check terms, attribution, and allowed use before adopting a source. Treat consumer flight search as a user verification path until an approved integration or a reliable, permitted lookup has been demonstrated. OpenAI's listing guidelines prohibit direct links that initiate checkout. [NWS API](https://www.weather.gov/documentation/services-web-api), [Open-Meteo pricing](https://open-meteo.com/en/pricing), [OpenSnow API](https://opensnow.com/api/start), [Google Flights partner docs](https://developers.google.com/travel/flights), [OpenAI plugin guidelines](https://developers.openai.com/plugins/plugin-guidelines).

## Follow-up product decisions

- The prototype uses 12 inches in 72 hours as a labeled trial threshold and treats a range crossing that threshold as possible. For the owner's first real run, confirm the dates, snowfall target, practical airports, and any hard fare cap. Keep watch expiration separate from travel dates.
- Make pass product optional. Favor included access when dates and entitlements can be confirmed. Treat pass-only as an explicit filter. Determine whether a broad pass inventory is worthwhile after validating the limited lookup.
- A future storm-driven search can use an origin and a travel-time budget without a chosen resort. Compare drive-only with door-to-resort time and cost for each allowed airport, including ground legs. Use the owner's GUC, COS, and DEN examples to test how the options are presented when implementing multi-origin search. Fare tracking belongs to the watch experiment or later watch work.
- Before a public listing, choose a license and release channels, settle public copy and support/privacy information, check naming and asset rights, and approve a small-size Window Seat icon. Keep brand source files and release exports separate when production artwork exists.
