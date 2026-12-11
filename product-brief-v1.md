# Chase Powder — Product & Development Brief

## 1. About this document

This document captures the initial product discovery, brainstorming, architectural discussions, branding decisions, and proposed functionality for Chase Powder.

It is intended to provide a Codex development agent with sufficient context to begin planning and developing the product without requiring the original conversation.

Some decisions have been finalized. Others are proposals, illustrative examples, or opportunities for future development. Do not interpret every idea in this document as an approved implementation requirement.

The project owner is a Senior UX Designer, avid skier, and mountain biker who intends to develop this as a publicly distributed product. User experience, simplicity, clarity, portability, and practical utility are important.

## 2. Product identity and branding

### Finalized branding

**Product name:** Chase Powder

**GitHub organization:** chase-powder

**Initial repository:** chase-powder-plugin

**Organization description:**

An AI-powered powder-chasing toolkit for finding upcoming snowstorms, evaluating travel options, and automating personalized powder alerts.

**Plugin repository description:**

Give your AI the skills to chase powder. Less searching, more face shots.

The plugin description is intentionally more playful and brand-oriented than the organization description.

### Brand personality

- Authentic ski culture.
- Adventurous and enthusiastic.
- Approachable rather than overly technical.
- Occasionally irreverent.
- Practical and trustworthy when communicating forecasts, costs, and travel logistics.
- Avoid generic AI marketing language.

The name Chase Powder was chosen over Powder Chase because it is an imperative. It describes an action someone wants their AI agent to perform.

### Additional branding ideas

These are available for future use but are not finalized:

- Find your next powder day, or let it find you.
- Find the snow. Figure out how to get there.
- Find storms, plan trips, and score more powder days.
- Turbocharge your ski season.

The preferred tagline is **Less searching, more face shots.**

No trademark, domain availability, or competitive naming investigation has been completed.

## 3. Product origin

The project originated from a personal use case: finding affordable flights from Gunnison, Colorado, to Salt Lake City that align with significant snowfall events in Utah.

The original request was to evaluate potential trips throughout December 2026, January 2027, and February 2027, incorporating weekends with flexibility of a day or two on either end.

The motivation is that traditional ski trip planning requires a person to independently:

1. Monitor mountain-specific weather forecasts.
2. Identify significant upcoming snowfall events.
3. Determine which resorts are likely to benefit.
4. Identify travel dates that maximize powder skiing opportunities.
5. Search for affordable flights or other transportation.
6. Repeatedly reassess forecasts and travel costs as conditions evolve.

This is tedious, repetitive, and particularly well suited to AI agents and scheduled tasks.

The product should automate much of this work while leaving actual travel and booking decisions to the user.

## 4. Core product principle

**Snowfall first. Airfare second.**

This is a foundational product decision.

The product should not simply search for inexpensive travel and then check whether skiing conditions happen to be good.

Instead, it should:

1. Identify a potentially worthwhile snowfall event.
2. Determine whether it meets the user's criteria.
3. Identify appropriate travel windows.
4. Evaluate transportation options and costs.
5. Present actionable opportunities.

If there is no qualifying snowfall event, there is generally no reason to perform an airfare search.

A cheap flight is not necessarily valuable to a powder skier. A somewhat more expensive flight that provides access to several excellent powder days may represent a much better opportunity.

The product should optimize for the overall skiing opportunity, not merely the lowest airfare.

## 5. Product vision

Chase Powder is an AI-native toolkit that helps skiers discover, evaluate, and act on powder skiing opportunities.

It should support both immediate searches and proactive monitoring.

The product combines available weather information, snowfall forecasts, travel options, user preferences, and scheduling capabilities to identify actionable opportunities.

Chase Powder is not itself:

- A weather forecasting service.
- A travel agency.
- An airline booking platform.
- An avalanche forecasting service.
- A guarantee of skiing conditions.

It synthesizes information from available sources and helps users make informed decisions.

### Long-term vision

The initial product is an AI plugin consisting of reusable agent skills.

A standalone website, application, API, MCP server, or dedicated monitoring service may eventually be developed.

However, the plugin is a legitimate product in its own right, not merely a temporary backend for a future graphical interface.

The intention is to validate the product's usefulness through real-world usage before investing in additional infrastructure or interfaces.

## 6. Product use cases

There are two independent dimensions to the product's primary use cases.

### Execution mode

#### On-demand search

The user wants to find a powder skiing opportunity immediately.

Example requests:

- I've got a four-day weekend. Where's the powder?
- Find me somewhere to ski next weekend.
- I want to chase some damn powder.
- Is there enough snow coming to Utah to justify a trip?
- Find the best powder skiing opportunity within my travel budget.

The agent performs a search immediately and presents its findings.

#### Recurring monitoring

The user wants the agent to monitor conditions over time and notify them when an opportunity meets their criteria.

Example requests:

- Let me know when Utah is getting hammered.
- Watch the Cottonwoods through February.
- Alert me when I can fly somewhere for a powder weekend for under $500.
- Monitor Japan for significant snowfall during my vacation window.

The agent helps configure a recurring watch and establishes a scheduled task using the capabilities of the host platform.

### Search orientation

#### Destination-driven

The user knows where they want to ski but is flexible about when.

Example:

Watch Alta, Snowbird, Brighton, and Solitude throughout January and February. Let me know when a significant storm aligns with a long weekend.

#### Storm-driven

The user knows when they can ski but is flexible about where.

Example:

I have next Friday and Monday off. Find the best powder skiing opportunity in the western United States for under $600 in airfare.

### Combined use cases

The product should ultimately support all four combinations:

| Execution | Orientation | Example |
|---|---|---|
| On demand | Destination-driven | Should I go to Utah next weekend? |
| On demand | Storm-driven | Where should I ski next weekend? |
| Recurring | Destination-driven | Watch Utah for significant storms. |
| Recurring | Storm-driven | Watch for affordable powder weekends anywhere in the western US. |

These should use shared search and evaluation logic rather than four independently implemented search engines.

Destination-driven monitoring is the initial real-world validation use case. Broad storm-driven searches may require additional data-source and destination-discovery capabilities.

## 7. Product architecture

### Architectural direction

The product should be a plugin containing a collection of related AI agent skills.

The skills should share underlying search logic, configuration definitions, data-source strategies, and reporting conventions.

The core product logic should be as platform-independent as practical.

Platform-specific functionality, particularly scheduling, notifications, persistence, and plugin packaging, should be isolated from the core search logic.

### Why multiple skills?

A single skill with a mode parameter was considered.

However, configuring a recurring search, managing an existing watch, and executing a search are fundamentally different workflows. They have different inputs, interaction patterns, permissions, and outputs.

The preferred architectural direction is therefore multiple focused skills with shared underlying functionality.

This remains subject to investigation of actual skill and plugin packaging conventions.

### Proposed skill inventory

| Skill | Responsibility |
|---|---|
| menu | Discover available capabilities and learn how to use them. |
| chase-now | Execute an immediate powder-chasing search. |
| create-watch | Configure and schedule a recurring powder watch. |
| manage-watches | View, edit, pause, resume, or remove existing watches. |
| changelog | Display recent product changes and releases. |
| powder-search | Shared core search and opportunity evaluation logic. |

The first five skills are primarily user-facing.

The powder-search skill is primarily an internal, reusable capability that can be invoked by other skills or scheduled tasks.

Whether powder-search should technically be implemented as an independently discoverable skill, shared instructions, executable code, or another reusable component requires investigation.

Avoid duplicating search logic across skills.

## 8. Skill definitions

### menu

Purpose: provide discoverability and act as the conversational equivalent of a product home screen.

The menu should explain what the plugin can do without requiring the user to memorize skill names or slash commands.

Suggested presentation:

**Chase Powder**

Less searching, more face shots.

**Chase now**

Find upcoming storms and travel opportunities.

Example: I've got a long weekend. Where's the powder?

**Create a powder watch**

Get notified when conditions match your preferences.

Example: Let me know when Utah is getting hammered.

**Manage powder watches**

Review and modify your existing alerts.

Example: Increase my Utah snowfall threshold to 18 inches.

**What's new**

See recent improvements, features, and fixes.

The menu may also display the installed plugin version.

Natural-language discovery should work wherever supported by the host platform.

### chase-now

Purpose: execute an immediate powder-chasing search.

Responsibilities:

- Interpret the user's request.
- Identify whether the search is destination-driven or storm-driven.
- Gather essential missing parameters.
- Apply sensible defaults where appropriate.
- Invoke the shared powder-search functionality.
- Present actionable opportunities and relevant limitations.

The skill should not create a scheduled task unless the user requests one.

### create-watch

Purpose: help users configure recurring powder monitoring.

This is a helper or setup skill.

Responsibilities:

- Understand what the user wants to monitor.
- Gather relevant preferences conversationally.
- Apply appropriate defaults.
- Generate a reusable watch configuration.
- Present the configuration clearly.
- Establish a scheduled task using the host platform's supported scheduling capabilities.
- Confirm whether the task was actually created.

The scheduled task should invoke the shared powder-search functionality using the saved runtime parameters.

The user should be able to create multiple independent watches.

If the host platform does not support scheduling, the skill should explain the limitation and provide a portable configuration and task instructions that the user can use elsewhere.

It must not claim to have created a task when it has not.

### manage-watches

Purpose: manage existing recurring powder watches.

Potential capabilities:

- List existing watches.
- Inspect a watch's configuration.
- Modify snowfall thresholds.
- Modify travel preferences and budgets.
- Change execution frequency.
- Change notification preferences.
- Pause or resume a watch.
- Remove a watch.

Implementation depends on the host platform's ability to discover and modify scheduled tasks.

The skill should not imply that watches created on one platform are automatically visible or manageable on another.

### changelog

Purpose: communicate recent product changes.

Responsibilities:

- Display the current installed version where available.
- Present recent releases, features, improvements, and fixes.
- Communicate important breaking changes or configuration migrations.

The skill should read from a canonical CHANGELOG.md file rather than maintain its own duplicate release information.

### powder-search

Purpose: implement the shared search and evaluation workflow.

This capability should be reusable by immediate searches and scheduled monitoring.

It should accept a normalized configuration rather than contain hardcoded user-specific preferences.

Its responsibilities are described in the following sections.

## 9. Shared search workflow

### Step 1: Validate configuration

Interpret the supplied runtime parameters.

Determine:

- Search orientation.
- Target geography.
- Relevant ski resorts or ski regions.
- Travel constraints.
- Snowfall requirements.
- Transportation preferences.
- Budget.
- Notification requirements, if applicable.

Apply documented defaults where appropriate.

Identify missing essential information and unsupported parameter combinations.

Scheduled executions should not depend on the user being present to answer clarification questions.

### Step 2: Gather snowfall forecasts

Retrieve relevant mountain-specific snowfall information from available sources.

Where possible, account for:

- Forecast issue time.
- Forecast validity period.
- Resort elevation.
- Snowfall accumulation.
- Storm timing.
- Snow levels.
- Forecast uncertainty.
- Agreement or disagreement between sources.

Do not substitute city-level weather forecasts for mountain forecasts without clearly communicating the limitation.

### Step 3: Identify qualifying storm events

Evaluate forecast snowfall against the configured thresholds and accumulation windows.

Consider whether the storm falls within the user's permitted travel dates.

Distinguish between emerging long-range signals and sufficiently developed forecasts.

If no storm qualifies, generally terminate the search before performing airfare retrieval.

### Step 4: Determine appropriate travel windows

Work backward and forward from the storm.

Consider:

- Arrival before or during the storm.
- Departure after the desired skiing period.
- Available skiing days.
- Preferred travel days.
- Weekend requirements.
- Trip duration.
- Travel time.
- Flight arrival and departure times.
- Ground transportation.
- Potential weather-related travel disruptions.

The goal is to maximize useful skiing time, not simply maximize trip duration.

### Step 5: Evaluate transportation

Only proceed after identifying a qualifying or sufficiently promising snowfall opportunity.

Depending on configuration and available capabilities, evaluate:

- Round-trip airfare.
- Alternative origin or destination airports.
- Flight connections.
- Airline preferences.
- Travel duration.
- Driving feasibility.
- Ground transportation requirements.

Air travel is the initial focus. Driving support is a desirable expansion.

### Step 6: Evaluate and rank opportunities

Consider the overall quality of the opportunity.

Relevant factors may include:

- Forecast snowfall.
- Forecast confidence.
- Expected powder skiing days.
- Travel cost.
- Travel duration.
- Convenience.
- Timing.
- User preferences.
- Potential operational or access limitations.

The ranking methodology is not finalized.

Avoid inventing numerical precision or confidence scores unsupported by the underlying data.

### Step 7: Present results

For on-demand searches, provide useful findings even when no opportunity fully qualifies.

For recurring monitoring, follow the configured notification policy.

Include source links, forecast timestamps, fare freshness, relevant assumptions, and known limitations.

Do not fabricate missing weather or travel information.

## 10. Runtime configuration

### Configuration philosophy

The skill should contain reusable instructions and evaluation logic.

Individual user preferences should be supplied at runtime.

A user should be able to establish multiple independent configurations without modifying the underlying skill.

YAML was proposed as a human-readable configuration format. JSON or another structured representation may be appropriate internally or for platform integrations.

The final schema and validation strategy have not been decided.

### Destination parameters

Potential parameters:

- Watch or search name.
- Search orientation.
- Origin airports.
- Origin location for driving.
- Destination airports.
- Target resorts.
- Target ski regions.
- Geographic search boundaries.

### Snowfall parameters

Potential parameters:

- Minimum snowfall accumulation.
- Preferred snowfall accumulation.
- Accumulation window.
- Forecast lookahead.
- Minimum acceptable forecast confidence.
- Preferred forecast sources.
- Relevant elevation, where supported.

### Travel parameters

Potential parameters:

- Earliest travel date.
- Latest travel date.
- Minimum trip duration.
- Maximum trip duration.
- Preferred departure days.
- Preferred return days.
- Weekend requirement.
- Date flexibility.
- Minimum skiing days.
- Transportation mode.
- Maximum driving duration.
- Maximum flight connections.
- Preferred airlines.

### Cost parameters

Potential parameters:

- Target airfare.
- Maximum airfare.
- Currency.
- Number of travelers.
- Whether costs are per person or total.
- Potential future total-trip budget.

The initial use case focuses on round-trip airfare per person.

Lodging, rental cars, lift tickets, baggage, and other costs may be incorporated later. Do not imply that airfare represents the total trip cost.

### Notification parameters

Potential parameters:

- Notify about emerging storms.
- Notify about qualifying opportunities.
- Notify about material forecast changes.
- Notify about material price changes.
- Notify when a previously qualifying opportunity deteriorates.
- Notify when no matches are found.
- Minimum forecast confidence for alerts.

### Scheduling parameters

Potential parameters:

- Execution frequency.
- Execution time.
- Time zone.
- Start date.
- End date.

Scheduling parameters may belong to a separate scheduling configuration rather than the core search schema.

### Progressive configuration

Users should not need to configure dozens of parameters to perform a simple search.

Provide sensible defaults and allow users to progressively refine their preferences.

Clearly distinguish defaults from user-specified requirements.

Avoid silently applying consequential assumptions.

## 11. Initial real-world test case

### Utah Powder Watch

The first intended real-world test is the project owner's original Gunnison-to-Salt-Lake-City use case.

Proposed configuration:

- Origin: Gunnison-Crested Butte Regional Airport (GUC).
- Destination: Salt Lake City International Airport (SLC).
- Resorts: Alta, Snowbird, Brighton, and Solitude.
- Travel season: December 2026 through February 2027.
- Trip duration: 3–5 nights.
- Include a weekend.
- Typical baseline: Thursday departure, Monday return.
- Flexible travel dates by approximately two days.
- Minimum skiing days: 2.
- Preferred airline: United, but not exclusively.
- Maximum flight connections: 1.
- Minimum snowfall: 12 inches.
- Preferred snowfall: 18 inches or more.
- Particularly interesting storms: 18–24 inches or more.
- Snowfall accumulation window: 72 hours.
- Forecast lookahead: up to 14 days, where available.
- Target airfare: $400 round trip per person.
- Illustrative maximum airfare: $600 round trip per person.
- Proposed schedule: daily at 6 AM Mountain Time.
- Monitoring end date: February 28, 2027.

These are proposed initial test parameters, not universal product defaults. The precise snowfall thresholds, budget, and schedule remain adjustable.

United is preferred because the project owner participates in MileagePlus.

### Illustrative YAML configuration

```yaml
name: Utah Powder Watch

destination:
  origin_airports: [GUC]
  destination_airports: [SLC]
  resorts:
    - Alta
    - Snowbird
    - Brighton
    - Solitude

snowfall:
  minimum_inches: 12
  preferred_inches: 18
  accumulation_hours: 72
  forecast_days: 14

travel:
  start_date: 2026-12-10
  end_date: 2027-02-28
  nights: [3, 5]
  include_weekend: true
  flexibility_days: 2
  minimum_ski_days: 2

airfare:
  target_usd: 400
  maximum_usd: 600
  preferred_airlines: [United]
  maximum_connections: 1

notifications:
  emerging_storms: true
  qualifying_opportunities: true
  material_changes: true
  no_matches: false
```

This is an illustrative configuration, not a finalized schema.

Some values, including the maximum airfare and whether emerging storms should generate alerts, may be adjusted during testing.

### Illustrative scheduled task

Every morning at 6 AM Mountain Time, execute the Chase Powder search functionality using the supplied Utah Powder Watch configuration. Notify the user only when the configured notification criteria are met.

No recurring Chase Powder automation has been established during the original product discovery conversation.

### Initial airfare context

Earlier exploratory research suggested that round-trip Gunnison-to-Salt-Lake-City fares could sometimes be available around $350–$450, generally connecting through Denver.

The January 28–February 1, 2027 travel window was identified as an illustrative Thursday-to-Monday trip with previously reported fares around $392–$449.

These were not checkout-verified prices. The original research did not establish a complete fare calendar, and the figures must not be treated as current or reliable production data.

### Illustrative airfare evaluation

The following thresholds were proposed during brainstorming:

| Round-trip airfare | Evaluation |
|---|---|
| Under $400 | Excellent |
| $400–$500 | Good |
| $500–$650 | Powder-dependent |
| Over $650 | Expensive |

These are subjective example thresholds, not historical fare percentiles or universal recommendations.

They also differ slightly from the illustrative $600 maximum airfare in the YAML configuration. The eventual implementation should distinguish hard budget constraints from qualitative price assessments.

### Baseline travel windows

Thursday-to-Monday windows were initially considered as useful starting points:

- December 10–14
- December 17–21
- December 24–28
- December 31–January 4
- January 7–11
- January 14–18
- January 21–25
- January 28–February 1
- February 4–8
- February 11–15
- February 18–22
- February 25–March 1

These were planning examples, not recommended trips or verified snowfall opportunities.

Christmas, New Year's, MLK weekend, and Presidents' Day weekend may introduce additional cost and crowd considerations.

The final example extends into March, so the configuration must eventually clarify whether the travel end date constrains departure, return, or both.

The product should generate appropriate travel windows dynamically rather than hardcode these dates.

## 12. Multiple independent watches

A key product requirement is the ability to reuse the same underlying skill for different scheduled watches.

For example:

### Utah Powder Watch

- Origin: GUC.
- Destination: SLC.
- Minimum snowfall: 12 inches.
- Weekend-oriented travel.
- Airfare target: approximately $400–$500.

### Japan Powder Watch

- Origin: DEN.
- Destination: CTS.
- Minimum snowfall: 24 inches.
- Trip duration: 7–10 days.
- Illustrative airfare target: $1,200.

The Japan example is conceptual, not an actual configured watch or a verified travel budget.

Both watches should use the same search and evaluation functionality while supplying different runtime parameters.

Users should not need to install or maintain a separate copy of the plugin for each watch.

## 13. Progressive storm monitoring

A potentially valuable feature is treating storms as evolving events rather than independent daily searches.

### Illustrative storm lifecycle

| Stage | Approximate lead time | Behavior |
|---|---|---|
| Emerging | 10–14 days | Identify potential long-range storm signals. Monitor or optionally send an early heads-up. |
| Developing | 5–9 days | Evaluate improving forecast agreement and begin searching travel options when justified. |
| Actionable | 3–5 days | Identify qualifying snowfall and travel opportunities suitable for a booking decision. |
| Reassessment | 1–3 days | Reevaluate snowfall, timing, prices, and disruptions. Notify when changes are material. |

These time ranges are illustrative, not guaranteed forecast-confidence thresholds.

Forecast confidence depends on the weather event, available models, location, and source agreement.

### Persistent storm state

Tracking an evolving storm across executions could allow the product to:

- Recognize that successive forecasts describe the same event.
- Avoid duplicate notifications.
- Identify meaningful increases or decreases in snowfall.
- Identify changes in storm timing.
- Track airfare changes.
- Notify when an opportunity becomes actionable.
- Notify when a previously promising opportunity deteriorates.

This requires some form of persistent state.

Possible approaches include:

- Accessible scheduled-task history.
- Platform-provided memory or storage.
- Local structured state files.
- A future dedicated database.

Do not assume that scheduled AI executions automatically have reliable access to previous execution results.

Persistent state is a technical investigation item and may not be required for the simplest MVP.

If persistence is unavailable, communicate the limitation and avoid promising reliable change detection or deduplication.

## 14. Notification philosophy

The product should avoid unnecessary notifications.

A recurring watch should not send a daily message simply to say that nothing interesting is happening.

Potential notification triggers include:

- A significant emerging storm.
- A qualifying snowfall event.
- A qualifying snowfall event with acceptable travel options.
- A meaningful improvement in forecast snowfall.
- A meaningful reduction in airfare.
- A material change in storm timing.
- Deterioration of a previously reported opportunity.

Users should be able to choose which types of notifications they receive.

The definition of a material change is not finalized.

Conditional notification support must be investigated for each host platform.

If a platform cannot suppress notifications for scheduled executions, the plugin should explain this rather than promise silent monitoring.

## 15. Reporting and user experience

### General principles

Reports should be concise, actionable, transparent, and easy to scan.

Prioritize the information that helps a skier decide whether an opportunity is worth pursuing.

Use standard Markdown as a portable presentation format. Avoid relying on proprietary interface components for essential information.

The experience should work across different AI tools and clients.

### Suggested opportunity report

A report may include:

**Opportunity summary**

Destination, storm timing, expected snowfall, and an overall assessment.

**Snowfall forecast**

- Relevant resorts.
- Forecast snowfall totals.
- Accumulation period.
- Forecast issue time.
- Forecast confidence and uncertainty.
- Relevant source links.

**Recommended travel window**

- Departure date.
- Return date.
- Potential skiing days.
- Explanation of why the dates align with the storm.

**Transportation options**

- Origin and destination.
- Airline or transportation provider.
- Departure and arrival times, when available.
- Connections.
- Estimated or verified cost.
- Price freshness.
- Booking or search links.

**Important considerations**

- Forecast uncertainty.
- Road access.
- Resort operations.
- Ground transportation.
- Potential storm-related travel disruption.
- Other costs not included.

**Next steps**

Useful actions or links for independently verifying and pursuing the opportunity.

This is a proposed reporting structure, not a finalized presentation specification.

### Data transparency

Always distinguish between:

- Forecast and observed snowfall.
- Published forecasts and inferred estimates.
- Live airfare and previously published prices.
- Confirmed availability and unverified search results.
- User-specified requirements and system assumptions.
- Missing information and genuinely negative findings.

Never fabricate a fare, flight itinerary, forecast, source, or booking link.

## 16. Weather data sources

### OpenSnow

OpenSnow was identified as a particularly desirable weather data source because of its focus on mountain-specific snowfall forecasts and skiing conditions.

Preliminary research during the original discussion suggested:

- OpenSnow has an official API.
- Access may be restricted to commercial partners.
- Pricing may be customized.
- The documented API forecast window may be five days.
- No verified public OpenSnow MCP server was identified.

These findings require independent verification before implementation. They should not be treated as current contractual or technical facts.

Relevant starting points:

- https://opensnow.com/
- https://opensnow.com/api/start
- https://opensnow.com/api/index.html

Investigate whether OpenSnow offers:

- Public or partner API access.
- An official MCP server.
- Appropriate commercial licensing.
- Access suitable for an open-source distributed plugin.
- Resort-specific forecast endpoints.
- Forecast horizons appropriate for storm monitoring.

Do not assume that a consumer OpenSnow subscription authorizes programmatic access, scraping, or redistribution.

### Alternative sources

| Source | Potential role |
|---|---|
| Open-Meteo | Structured weather and snowfall forecast data. |
| National Weather Service | Official US weather forecasts and winter storm warnings. |
| OpenSnow | Mountain-specific forecasts and expert analysis, where access is permitted. |
| SnowBrains | Ski-oriented storm and snowfall reporting. |
| Powderchasers | Expert powder and storm analysis. |

Starting points:

- https://open-meteo.com/
- https://www.weather.gov/
- https://opensnow.com/
- https://snowbrains.com/
- https://powderchasers.com/

Open-Meteo was identified as a promising structured data source, with forecast horizons potentially extending to 16 days depending on the model.

Its licensing, usage limits, snowfall units, elevation handling, and suitability for commercial or publicly distributed software must be verified.

### Weather source strategy

The MVP may use the host AI platform's available web research capabilities.

Future implementations may integrate structured APIs for improved reliability.

Consider a source hierarchy that prioritizes:

- Mountain-specific forecasts.
- Authoritative and current data.
- Appropriate forecast elevations.
- Structured and reproducible information.
- Transparent uncertainty.
- Independent corroboration where available.

Multiple sources may disagree. The product should communicate disagreement rather than arbitrarily presenting one forecast as certain.

The ability to access a forecast 14 days in advance does not imply that its snowfall totals are reliable enough for booking travel.

## 17. Airfare and travel data sources

### Initial strategy

Use available AI web search and travel research capabilities to identify relevant airfare options after qualifying snowfall has been identified.

Potential starting points include:

- Google Flights.
- Airline websites.
- Expedia.
- Other reputable flight search providers.

Example links:

- https://www.google.com/travel/flights
- https://www.expedia.com/lp/flights/guc/slc/gunnison-to-salt-lake-city

### Known limitations

AI web search may retrieve:

- Cached prices.
- Previously published fares.
- Incomplete date ranges.
- Advertised starting prices.
- Results that are no longer available.
- Prices without complete baggage or fare-class information.

A complete flexible-date airfare matrix may not be accessible.

The plugin should explicitly distinguish indicative prices from live, verified inventory.

It should not claim that a fare can be booked unless the available data supports that claim.

### Future opportunities

Investigate:

- Live airfare APIs.
- Flight search MCP servers.
- Flexible-date search capabilities.
- Airline-specific integrations.
- Ground transportation APIs.
- Driving route and travel-time services.

Access, licensing, cost, and reliability should be evaluated before adopting any provider.

The initial product does not need to purchase tickets or complete bookings.

## 18. Platform independence

The intention is to distribute Chase Powder widely rather than restrict it to a single AI platform.

Potential target environments include:

- ChatGPT.
- Claude.
- Codex.
- Other AI tools supporting agent skills, plugins, or scheduled execution.

### Core versus platform-specific capabilities

Keep the following as portable as practical:

- Product instructions.
- Parameter definitions.
- Search workflows.
- Weather evaluation.
- Travel evaluation.
- Reporting conventions.
- Example configurations.

Isolate platform-specific functionality such as:

- Plugin manifests.
- Skill discovery and invocation.
- Scheduled-task creation.
- Scheduled-task management.
- Notifications.
- Persistent storage.
- Available web and API tools.

### Agent Skills convention

The emerging Agent Skills convention, centered around SKILL.md files, was proposed as the starting point.

Investigate current specifications and supported packaging conventions before implementation.

Do not assume that a single plugin manifest or installation procedure works identically across ChatGPT, Claude, Codex, and other tools.

A portable collection of skill instructions and platform-specific distribution adapters may be more practical than a universally compatible plugin package.

### Capability detection and graceful degradation

Where possible, the plugin should recognize which capabilities are available in its current environment.

Examples:

- If scheduling is available, create a recurring watch.
- If scheduling is unavailable, generate reusable task instructions.
- If airfare data is unavailable, present the qualifying snowfall opportunity and explain the limitation.
- If persistent state is unavailable, avoid claiming reliable change detection.
- If a preferred weather source is unavailable, use an appropriate alternative and disclose the substitution.

The plugin should remain useful even when some capabilities are missing.

## 19. Internationalization and accessibility

Public distribution introduces requirements beyond the initial Colorado-to-Utah use case.

Account for these in the architecture without necessarily implementing every feature in the first release.

### Internationalization considerations

- Inches and centimeters.
- Miles and kilometers.
- Multiple currencies.
- International airports.
- International ski destinations.
- Local time zones.
- Date and time formats.
- Different weather data providers.
- Different travel infrastructure.

Avoid hardcoding US-specific assumptions into the shared search engine.

### Transportation flexibility

Potential transportation modes:

- Flying.
- Driving.
- Either, based on the opportunity.

A skier living near multiple resorts may want to chase powder by car rather than fly.

Driving support introduces additional considerations such as mountain road conditions, closures, winter driving requirements, and travel duration.

### Accessibility and presentation

Use clear language and predictable report structures.

Essential information should not depend on color, graphical components, or proprietary UI rendering.

The product should remain usable through ordinary conversational interfaces and Markdown.

## 20. GitHub organization and repository structure

### Finalized direction

Use a GitHub Organization as the umbrella for Chase Powder.

**Organization:** chase-powder

**Initial repository:** chase-powder-plugin

Expected repository URL:

https://github.com/chase-powder/chase-powder-plugin

The actual organization and repository availability and creation status should be confirmed in the development environment.

### Repository naming convention

Use lowercase kebab-case.

The project prefix should be retained in individual repository names, even though it also appears in the organization name.

Reasons:

- Recognizable local folder names.
- Meaningful names outside the organization.
- Improved discoverability.
- Consistency across development environments.
- Portability if repositories move.

### Potential future repositories

| Repository | Purpose |
|---|---|
| chase-powder-plugin | Initial AI plugin and skills. |
| chase-powder-web | Potential website or web application. |
| chase-powder-api | Potential backend services. |
| chase-powder-mcp | Potential MCP server. |
| chase-powder-docs | Standalone documentation, if eventually necessary. |

Do not create future repositories before there is a demonstrated need.

### No separate main repository for now

A separate umbrella repository was initially proposed for product documentation, architecture, and roadmap.

That proposal was subsequently rejected as unnecessary complexity.

The GitHub Organization already provides the umbrella structure.

The plugin is currently the product, so product documentation should live in the plugin repository.

A separate documentation or umbrella repository can be introduced later if multiple products create a genuine need for shared documentation.

## 21. Local development and Codex setup

### Local folder structure

Use a parent directory named chase-powder.

The parent directory is a container for independent Git repositories.

Initial structure:

- Development/
  - chase-powder/
    - chase-powder-plugin/

Potential future structure:

- Development/
  - chase-powder/
    - chase-powder-plugin/
    - chase-powder-web/
    - chase-powder-api/
    - chase-powder-mcp/

The actual location of the Development directory is determined by the project owner.

Do not initialize Git in the parent chase-powder directory.

Each child repository should remain an independent Git repository.

Do not introduce Git submodules or nested repository dependencies without a demonstrated need.

### Codex project

The Codex project should be named Chase Powder.

Initially, the chase-powder-plugin repository should be its primary working folder.

Future repositories may be associated with the same Codex project if supported by the installed Codex client.

Verify current Codex project and multi-folder capabilities rather than relying on assumptions about the UI.

### Development documentation

Potential initial documentation files:

- README.md — public-facing product overview, installation, and usage.
- AGENTS.md — development instructions for AI coding agents.
- CHANGELOG.md — canonical release history.
- docs/product.md — maintained product definition.
- docs/roadmap.md — prioritized development roadmap.
- docs/architecture.md — architectural decisions and implementation approach.

This brief may serve as the starting point for those documents.

Avoid unnecessary duplication between documentation files.

Do not prematurely create a complex documentation hierarchy.

## 22. Proposed plugin directory structure

The following is conceptual, not an approved or verified platform-specific plugin layout.

- chase-powder-plugin/
  - README.md
  - AGENTS.md
  - CHANGELOG.md
  - LICENSE
  - skills/
    - menu/
      - SKILL.md
    - chase-now/
      - SKILL.md
    - create-watch/
      - SKILL.md
    - manage-watches/
      - SKILL.md
    - changelog/
      - SKILL.md
    - powder-search/
      - SKILL.md
  - shared/
    - parameters.yaml
    - data-sources.md
    - evaluation.md
    - reporting.md
  - examples/
    - utah.yaml
    - japan.yaml
  - docs/

The exact directory structure should follow the verified requirements of the selected Agent Skills specification and initial plugin distribution platform.

Shared references may need to live within skill directories or another supported location.

Do not assume that arbitrary relative references, shared directories, or inter-skill invocation mechanisms will work across platforms.

The software license has not yet been selected.

## 23. Public distribution

The project owner intends to distribute Chase Powder far and wide.

The product should therefore be designed with public users and potential contributors in mind.

### Distribution considerations

- Clear installation instructions.
- Clear platform compatibility information.
- Discoverable capabilities.
- Example configurations.
- Sensible defaults.
- Documented limitations.
- Reproducible behavior.
- Versioned releases.
- Configuration compatibility.
- Responsible data-source usage.
- Appropriate licensing.
- Contribution guidance when useful.

### Versioning

Semantic versioning was proposed.

Maintain a canonical CHANGELOG.md.

The changelog skill should present information from that file.

Consider versioning the configuration schema independently if saved watch configurations need migration or backward compatibility.

Do not imply that an update automatically migrates existing scheduled tasks unless that capability is implemented and verified.

### Potential website

A future website could initially be limited to:

- Product branding.
- Product overview.
- Installation instructions.
- Platform compatibility.
- Documentation.
- Example use cases.
- Release information.

A standalone web application is not required for the MVP.

## 24. MVP philosophy

Keep the first version lightweight.

The objective is to validate whether AI-assisted powder chasing provides useful, actionable results in real-world situations.

Avoid building infrastructure before it is necessary.

The original architectural discussion favored:

- AI agent skills.
- Existing AI web research capabilities.
- Existing scheduled-task capabilities.
- Human-readable runtime configurations.
- Existing AI notification mechanisms.
- Minimal dedicated infrastructure.

The first version should ideally require no dedicated server, database, frontend, or paid API integration.

This is an architectural preference, not a guarantee that every desired capability can be implemented without those dependencies.

### MVP versus future development

| Capability | Initial direction | Potential future |
|---|---|---|
| Execution | AI agent skills | Dedicated application or service |
| Weather | Available public forecast sources | Structured weather APIs |
| Flights | AI-assisted web searches | Live airfare API |
| Configuration | YAML or conversational input | Configuration UI |
| Scheduling | Host AI scheduled tasks | Dedicated scheduler |
| Storm history | Task history where accessible | Persistent database |
| Alerts | Host AI notifications | Push, email, SMS |
| Interface | Conversational | Web or mobile application |
| Distribution | Skill/plugin package | Broader platform integrations |

### Proposed initial validation sequence

1. Establish a reliable destination-driven snowfall search.
2. Validate snowfall thresholds and accumulation windows.
3. Identify useful travel windows.
4. Evaluate airfare retrieval reliability.
5. Produce actionable on-demand reports.
6. Establish reusable runtime configuration.
7. Validate recurring monitoring on a supported platform.
8. Test notification behavior.
9. Improve storm tracking and change detection where feasible.
10. Expand toward broader storm-driven searches and additional platforms.

This sequence is a proposal for development planning, not a finalized implementation roadmap.

The Utah Powder Watch should serve as the first real-world test.

## 25. Open technical questions

The development agent should investigate the following before making consequential architectural decisions.

### Skills and plugin packaging

- What is the current Agent Skills specification?
- Which target platforms support it?
- How do those platforms package and distribute multiple skills?
- Can skills invoke other skills reliably?
- How should shared references and reusable logic be organized?
- Can internal skills be hidden from user-facing discovery?
- How should platform-specific manifests be maintained?

### Scheduling

- Which platforms support recurring tasks?
- Can scheduled tasks invoke installed skills?
- Can they supply structured runtime parameters?
- Can skills create, modify, pause, and delete scheduled tasks?
- Can scheduled tasks access weather and airfare search capabilities?
- Can notifications be suppressed when there are no qualifying opportunities?
- Can tasks reliably stop on a specified end date?

### Persistent state

- Can recurring executions access previous results?
- Can individual watches maintain independent state?
- How can evolving storm events be identified?
- How can duplicate alerts be prevented?
- How can meaningful changes be detected?
- What is the simplest portable persistence strategy?

### Weather

- Which sources provide appropriate mountain-specific snowfall forecasts?
- Which sources offer programmatic access?
- What are their licensing and usage restrictions?
- Is OpenSnow accessible through an official API or MCP integration?
- How should elevation differences be handled?
- How should forecast disagreement be communicated?
- How should snowfall accumulation windows be normalized?
- How should forecast confidence be evaluated?

### Travel

- Can the host AI reliably retrieve airfare?
- Can it search flexible dates?
- Can it distinguish current inventory from cached prices?
- Can it provide useful booking links?
- How should travel time and connections affect opportunity ranking?
- How should ski baggage and other relevant fees be handled?
- How should ground transportation and weather-related disruptions be represented?

### Configuration

- What is the appropriate canonical schema?
- Which parameters are required?
- Which defaults are appropriate?
- Which preferences are hard constraints versus ranking factors?
- How should units, currencies, and time zones be represented?
- How should saved configurations be versioned?
- How should travel date boundaries be interpreted?

### Public distribution

- Which platform should be supported first?
- What software license should be used?
- What data-source terms affect public distribution?
- Is the Chase Powder name available and appropriate?
- What installation and update mechanisms are supported?

## 26. Guardrails and non-goals

The product must not:

- Invent weather forecasts.
- Invent snowfall totals.
- Invent flight availability or prices.
- Misrepresent cached information as live data.
- Guarantee powder skiing conditions.
- Treat long-range weather forecasts as certain.
- Claim to have scheduled a task when it has not.
- Promise reliable notifications or persistence without verified platform support.
- Circumvent data-source access restrictions.
- Purchase travel without explicit authorization.
- Present itself as an avalanche safety authority.

Where relevant, communicate that significant storms can affect road access, flight reliability, resort operations, and skiing safety.

The user remains responsible for verifying current conditions and making travel decisions.

## 27. Product decisions versus proposals

### Established decisions

- Product name: Chase Powder.
- Brand tagline: Less searching, more face shots.
- Repository description: Give your AI the skills to chase powder. Less searching, more face shots.
- Snowfall first, airfare second.
- Support both immediate searches and recurring monitoring.
- Use reusable runtime configurations.
- Allow multiple independent watches.
- Package the product as a collection of related agent skills.
- Include menu and changelog capabilities.
- Design for portability and public distribution.
- Use a GitHub Organization as the umbrella.
- Name the initial repository chase-powder-plugin.
- Use lowercase kebab-case repository names.
- Do not create a separate main repository at this stage.
- Avoid unnecessary infrastructure and premature expansion.

### Preferred architectural directions

- Multiple focused skills rather than a single monolithic skill.
- Shared search and evaluation functionality.
- Agent Skills conventions where appropriate.
- Human-readable structured configurations.
- Platform-specific adapters for scheduling and distribution.
- Progressive storm monitoring.
- Conditional, meaningful notifications.
- Semantic versioning and a canonical changelog.

### Illustrative or unfinalized items

- Exact skill directory layout.
- Exact runtime parameter schema.
- YAML as the final canonical format.
- Default snowfall thresholds.
- Default airfare thresholds.
- Storm lifecycle timing.
- Opportunity ranking methodology.
- Persistent state implementation.
- Supported weather providers.
- Supported airfare providers.
- Initial distribution platform.
- Software license.
- Final MVP feature boundary.
- Future website, application, API, or MCP server.

## 28. Instructions for the development agent

Use this document as the foundation for product planning and implementation.

Do not immediately implement every proposed feature.

Begin by:

1. Inspecting the existing repository and development environment.
2. Identifying current, verified Agent Skills and plugin packaging conventions.
3. Investigating relevant capabilities and limitations of the intended initial host platform.
4. Identifying the simplest viable architecture that preserves the product's long-term portability.
5. Proposing an initial MVP scope.
6. Identifying dependencies, blockers, assumptions, and technical risks.
7. Proposing an appropriate repository and documentation structure.
8. Establishing a prioritized implementation plan.

Present the proposed architecture, MVP scope, and consequential decisions to the project owner for review before committing to a substantial implementation.

Distinguish verified technical capabilities from assumptions.

Do not silently resolve important product decisions that remain open.

Avoid unnecessary questions about minor implementation details. Use reasonable, reversible defaults where appropriate and document them.

Favor simplicity, maintainability, clarity, and real-world usefulness over architectural sophistication.

The initial objective is not to build the world's most comprehensive ski travel platform.

The initial objective is to help someone get more powder days with less effort.

**Less searching, more face shots.**
