# Chase Powder

Chase Powder helps skiers and snowboarders decide whether an approaching storm is worth a trip. The current `chase-now` prototype covers Utah's Cottonwoods.

## Try it in a fresh session

Open a new Codex or Claude Code session from this checkout. Paste the prompt below and replace the bracketed details with your own. This loads the prototype directly from the checkout.

```text
Read and use plugin/skills/chase-now/SKILL.md. I’m a [skier / snowboarder] looking at the Cottonwoods during [date window]. I can fly from [airport] and want at least [snowfall] inches in 72 hours. My round-trip airfare cap is [amount]. Is there a trip worth pursuing?
```

Look for a sourced mountain forecast with its elevation, issue time, and accumulation window. For a qualifying result, check that the trip dates let you ride around the storm. Open the fare source and compare the route, dates, and price with the report. If there is no verifiable price, check that the search link opens and that the report supplies the route and dates without claiming the trip fits your budget. Below or uncertain snowfall should produce a useful outlook and skip fare research.

To check native skill discovery, copy `plugin/skills/chase-now/` in full to `.agents/skills/chase-now/` in a scratch Codex project or `.claude/skills/chase-now/` in a scratch Claude Code project. Start a new session there and invoke `$chase-now` in Codex or `/chase-now` in Claude Code. The direct-file prompt above also works for trying the workflow without that setup. [Codex skill loading](https://learn.chatgpt.com/docs/build-skills) · [Claude Code skill loading](https://code.claude.com/docs/en/skills)

## Test without waiting for a storm

Use this simulated request in a fresh session. It contains no live forecast or fare information.

```text
Read and use plugin/skills/chase-now/SKILL.md. Replay this synthetic scenario with a simulated clock of January 19, 2027 at 7:15 a.m. MST. Use the supplied forecast and the skill’s standing resort policy. Do not make live lookups.

I snowboard and can depart GUC for SLC after noon January 21 and return January 25. I want two days on snow, at least 12 inches in 72 hours, and round-trip airfare under $550.

The synthetic forecast was issued January 19 at 6:30 a.m. MST. For January 21 at 6 p.m. through January 24 at 6 p.m., it shows Alta 21–26 inches at 10,500 ft, Snowbird 13–16 at 10,300 ft, Brighton 7–10 at 9,800 ft, and Solitude 6–9 at 9,900 ft. Snow peaks Friday night. The three snowboard-eligible resorts are open and reachable. Thursday evening arrival and Monday afternoon departure fit the available transfers. The simulated fare search returns no date-specific price.
```

Expect a qualifying Snowbird result, January 21–25 travel dates with two days on snow, and a flight-search link with an unknown price and budget verdict. Change Snowbird to **10–14 inches** and repeat. Expect an uncertain result, Alta excluded for the snowboarder, and no fare lookup. If you use native skill invocation in a scratch project, use the skill mention in place of the `Read and use` sentence.

See [project status](docs/STATUS.md) for the prior CLI results, the next iteration, and its acceptance criteria.
