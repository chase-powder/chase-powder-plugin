# Chase Powder

Chase Powder helps skiers and snowboarders decide whether an approaching storm is worth a trip. The current `chase-now` prototype covers Utah's Cottonwoods.

## Try it in a fresh session

Open a new Codex or Claude Code session from this checkout. Paste the example as written to load the prototype and try the Cottonwoods workflow. You can change the activity, dates, airport, threshold, or budget in ordinary language.

```text
Read and use plugin/skills/chase-now/SKILL.md. Check the Cottonwoods for a skier flying from Gunnison over the next seven days. Look for at least 12 inches in 72 hours and a round-trip fare of up to $550. Give me your recommendation and the sources behind it.
```

The prototype covers Alta, Snowbird, Brighton, and Solitude. Its defaults are a seven-day lookahead where forecasts are available and a threshold of 12 inches in 72 hours. The Gunnison origin and $550 cap belong to this example. The skill accepts trip details from the prompt and the planned guided intake will help collect missing details.

Look for a sourced mountain forecast with its elevation, issue time, and accumulation window. For a qualifying result, check that the trip dates let you ride around the storm. Open the fare source and compare the route, dates, and price with the report. If there is no verifiable price, check that the search link opens and that the report supplies the route and dates without claiming the trip fits your budget. Below or uncertain snowfall should produce a useful outlook and skip fare research.

In a fresh Codex session from this repo, invoke `$chase-now`. The project-local `.agents/skills/chase-now` link points to the skill in `plugin/skills/`. For Claude Code, copy the skill folder to `.claude/skills/chase-now/` or use the uploaded Claude skill when available, then invoke `/chase-now`. The direct-file prompt above also works in a session with access to the checkout. [Codex skill loading](https://learn.chatgpt.com/docs/build-skills) · [Claude Code skill loading](https://code.claude.com/docs/en/skills)

For a short-prompt test, start in **Codex mode**, select `chase-now` with `$`, and ask `Is there powder worth chasing in the Cottonwoods this weekend?` The current prototype can answer with a sourced comparison and recommendation without asking for trip details. When snowfall is uncertain, expect a clear statement that fares were skipped. Guided intake and confirmation of suggested inputs are part of the next pilot iteration.

## Try it in ChatGPT

Try the workflow in a regular ChatGPT chat by attaching the [skill instructions](plugin/skills/chase-now/SKILL.md) and the [Cottonwoods source guide](plugin/skills/chase-now/references/cottonwoods.md). Use the example above and replace its first sentence with `Use the attached skill instructions and source guide.` This exercises the workflow in one conversation. The owner's ChatGPT skill uploader rejected the ZIP that Claude accepted. Native ChatGPT installation still needs a verified path. [ChatGPT file attachments](https://help.openai.com/en/articles/8555545-uploading-files-and-audio-to-chatgpt) · [Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)

## Test without waiting for a storm

Use this simulated request in a fresh session. It contains no live forecast or fare information.

```text
Read and use plugin/skills/chase-now/SKILL.md. Replay this synthetic scenario with a simulated clock of January 19, 2027 at 7:15 a.m. MST. Use the supplied forecast and the skill’s standing resort policy. Do not make live lookups.

I snowboard and can depart GUC for SLC after noon January 21 and return January 25. I want two days on snow, at least 12 inches in 72 hours, and round-trip airfare under $550.

The synthetic forecast was issued January 19 at 6:30 a.m. MST. For January 21 at 6 p.m. through January 24 at 6 p.m., it shows Alta 21–26 inches at 10,500 ft, Snowbird 13–16 at 10,300 ft, Brighton 7–10 at 9,800 ft, and Solitude 6–9 at 9,900 ft. Snow peaks Friday night. The three snowboard-eligible resorts are open and reachable. Thursday evening arrival and Monday afternoon departure fit the available transfers. The simulated fare search returns no date-specific price.
```

Expect one resort comparison showing Snowbird as qualifying, January 21–25 travel dates with two days on snow, and a flight-search link with an unknown price and budget verdict. Open the link and check that the provider shows GUC to SLC, round trip, departing January 21 and returning January 25. Change Snowbird to **10–14 inches** and repeat. Expect an uncertain result, Alta excluded for the snowboarder, and no fare lookup. If you use native skill invocation in a scratch project, use the skill mention in place of the `Read and use` sentence.

See [project status](docs/STATUS.md) for the prior CLI results, the next iteration, and its acceptance criteria.
