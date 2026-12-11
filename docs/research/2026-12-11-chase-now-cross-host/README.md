# Chase Now cross-host research

December 11, 2026. This was a live, near-term Cottonwoods test for a skier flying from Gunnison. The trip criteria were at least 12 inches in 72 hours and a round-trip fare of up to $550. The [owner feedback](owner-feedback.md) records the tester's impressions. The screenshots capture what the hosts reported at the time.

## Captured runs

| Run | Result | What stands out |
|---|---|---|
| ChatGPT web, full prompt pasted | Recommended holding off, identified Alta and Snowbird as the strongest possibilities, and reported skipping fares. | The lead, threshold marker, resort comparison, and conditional timeline made the result easy to scan. The chart put the roughly 13-inch blended estimates above the threshold, while the assessment table below called both resorts only possible. The response also left the departure airport undetermined. The pasted prompt is collapsed in the capture, so its full trip inputs cannot be verified from the screenshot. |
| Claude web, imported skill | Recommended holding off and reported skipping fares. It treated Snowbird as possible and Alta as unknown after retrieving stale copies of the Alta-area forecast. | It distinguished Alta's observed snow and base depth from predicted snowfall, and disclosed when estimates came from snippets with limited verification. The same takeaway was spread across long bullets and repeated qualification and fare explanations. |
| Codex desktop, repo session | Recommended holding off and reported skipping GUC–SLC fares because 12 inches remained uncertain. | The two-row canyon table was compact and included point elevations and issue time. It cited the model spread and Snowbird's own forecast as context and left the $550 cap unverified. |
| ChatGPT desktop, repo project | Recommended holding off, identified Sunday as the day to watch, and reported skipping fares. | It compared all four resorts over December 12–14 and explained why roughly four additional inches on Monday in the UT Snow blend mattered. The NWS Alta-area point showed much less Monday snow. The capture shows a typed `/chase-now` prompt and a repo project, while skill invocation in ChatGPT remains unverified. |

The owner reported that Codex on the web could not find the skill. This session did not include a Claude Code run. See [project status](../../STATUS.md#clean-codex-and-claude-code-checks) for the earlier controlled Codex CLI and Claude Code checks.

## Claude follow-up without a budget

The additional Claude web capture shows the live Gunnison search with a 12-inch snowfall threshold and no airfare cap. Claude reported that the regional forecasts left qualification uncertain and skipped the fare lookup. This checks how the live run handles an omitted budget. An unavailable fare is tested with qualifying snow and a lookup that returns no verifiable quote.

## Readout

- **The recommendation held across the live runs.** All four showed enough upside to keep an eye on the storm and insufficient evidence to book against the 12-inch criterion. All reported skipping airfares. The older sandbox checks cover different branches, including qualifying snow and a mock provider returning no price.
- **A blend, a model spread, and a point forecast convey different evidence.** ChatGPT desktop reported 12.4 and 12.3 inches at Alta and Snowbird over December 12–14. The web chart used a roughly 13-inch three-day blend, and its table used a 4.1–14 inch spread for the shorter main storm. Codex used the NWS canyon points for Friday and Saturday. Elevation, forecast period, issue time, and model treatment differ. The point where a bar crosses 12 inches should carry the same assessment as the text, with the range and its window labeled if shown. Stale or missing data should stay unknown.
- **Keep the visual structure and consolidate the evidence.** Start with one recommendation and what would change it. Show a single compact resort comparison with the forecast range or estimate, window, assessment, and source. A shared canyon point can be one row covering both applicable resorts. Include observed conditions or access in one line when open terrain, recent snow, or canyon restrictions affect the assessment. Use a short conditional timeline when the dates add value. For longer searches, group distinct storm opportunities where the forecasts support them, with exact dates and the accumulation window for each.

## Fare fallback follow-up

The owner recalls trying the missing-price fallback in Codex and did not see it work as expected. The supplied Codex screen shows the live snowfall check, where travel research was skipped before a fare query. The separate [controlled missing-price replay](../../STATUS.md#controlled-missing-price-replay) used qualifying synthetic snow and a mock no-price response. It returned a dated GUC–SLC search link with price and budget fit marked unknown. This shows the workflow can produce a fallback under controlled conditions. The owner's outcome remains unresolved without the exact prompt and response from that attempt.

The [Codex desktop replay](../../STATUS.md#codex-desktop-fallback-replay) exercised the qualifying case with the revised comparison. The mock search supplied no price. Opening its provider link populated the round-trip route and both dates in the KAYAK search controls.

The original captures remain in the local `screenshots/` folder. They include unrelated personal and work chat sidebars. The public research record is this readout and the owner feedback above.
