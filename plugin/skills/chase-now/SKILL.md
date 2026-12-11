---
name: chase-now
description: Evaluate an on-demand powder trip to Utah's Cottonwoods. Use when skiers or snowboarders ask if a storm is worth a trip or want candidate dates and fare options for Alta, Snowbird, Brighton, or Solitude.
---

# Chase Now

This prototype covers the four Cottonwoods resorts. Use the [Cottonwoods source guide](references/cottonwoods.md) for forecast points, resort eligibility, and access checks.

1. Use the user's dates and snowfall threshold. If omitted, look at the upcoming seven days where forecasts are available and use 12 inches in 72 hours as a labeled prototype threshold. Ask for a travel origin only if needed to evaluate a trip. Accept user-specified departure airports without assuming that a fallback airport is practical for them.
2. Evaluate resort eligibility before deciding whether the trip can qualify. For snowboarders and mixed groups who want to ride together, exclude Alta Ski Area and continue evaluating Snowbird, Brighton, and Solitude. With activity unspecified, label Alta as ski-only. Ask about activity if Alta is the only resort supporting a qualifying trip. When the user supplies a pass, verify coverage for the exact product, season, and dates against the issuer or resort. Treat coverage as a preference unless the user asks for pass-only results. Report unverified coverage as unknown.
3. Compare new snowfall over the same stated period. Include forecast point, elevation, update time, and source. Sum nonoverlapping periods only. Keep base and upper-mountain estimates separate and leave an unquantified period unknown. Use shared canyon points as regional evidence. If a regional point near an excluded resort reports snow, confirm the forecast applies to an eligible resort before it drives the travel decision.
4. For the prototype, an eligible forecast qualifies when the lower end of the reported or defensibly combined range meets the threshold. Treat a range that crosses the threshold as possible and incomplete or stale evidence as unknown. If comparable, credible forecasts disagree on qualification, show both and treat the result as uncertain. When qualification is unestablished, report the best supported outlook and skip fare research.
5. For a qualifying forecast, identify feasible departure, return, and on-snow dates around the storm. If the dates have already passed or no trip fits the user's constraints, explain the mismatch. For a feasible trip, use permitted host tools to look for date-specific round-trip fares. Report the route, dates, price per person and currency, source, and lookup time when available. Note any material exclusions or uncertainty. If there is no reliable price, give the search link and the exact route and dates to enter. Keep budget status unknown when a fare cannot be verified.

Lead the chat response with the result, followed by **Snow and eligible resorts**, **Candidate dates**, and **Fare options** as applicable. Include source links and any access or operating constraints that materially affect the trip. The user decides whether to travel and book.
