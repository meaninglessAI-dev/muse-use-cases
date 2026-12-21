# Food, Places and Travel

For people who save places they never visit and plan trips in scattered tabs. Copy a prompt, fill in the bracketed inputs, and get a shortlist, itinerary, or list you can verify before spending anything.

### 011. Saved-places rescue shortlist
**Outcome:** Your forgotten saved places turned into a short, visitable shortlist matched to an occasion.
```text
Review my saved places from [source, e.g. maps list, screenshots, notes] and rescue the ones worth visiting for [occasion, area, and date]. Check each place still exists and note its current opening hours from a named source, marking anything you cannot verify. Remove duplicates and places that no longer fit my criteria, explaining each cut briefly. Rank the survivors by fit, distance, and effort, then present a shortlist of [number] with one line on why each made it. Do not book tables or tickets; ask which ones I want to act on.
```
**You get:** A ranked shortlist with verified hours and reasons for cuts. **Boundary:** No reservations or ticket purchases without your approval.

### 012. Weekend city itinerary
**Outcome:** A realistic two-day city plan that clusters sights by area and leaves breathing room.
```text
Plan a weekend in [city] on [dates] for [travellers], with interests in [interests], a budget of [amount], and a pace of [relaxed or packed]. Cluster activities by neighbourhood to minimise backtracking, check opening days and hours against named sources, and flag anything needing advance tickets. Build in travel time between stops and at least one unscheduled block each day. Where sources disagree on hours or prices, show both rather than picking one silently. Present a day-by-day itinerary with a map-friendly order, and ask before booking or buying anything.
```
**You get:** A day-by-day itinerary clustered by area, with ticket flags. **Boundary:** Planning only; no bookings or purchases without explicit approval.

### 013. Trip planner with booking boundary
**Outcome:** A complete trip plan where research, decisions, and bookings stay clearly separated.
```text
Plan a trip to [destination] from [dates] for [travellers] with a total budget of [amount] and priorities of [priorities]. Research transport, stays, and key activities, presenting options with sources, observed prices, and the date you checked them. Separate the plan into decided, shortlisted, and still-to-research, and ask me to confirm each major choice before moving it to decided. Prices are observations, not guarantees or reservations, so label them that way. Prepare a booking checklist with exact details I would need, but do not book, hold, or pay for anything without my explicit approval.
```
**You get:** A staged trip plan with sourced options and a booking checklist. **Boundary:** Nothing booked, held, or paid for without your explicit approval.

### 014. Flight and hotel total-price comparison
**Outcome:** Flight and hotel options compared on true total cost, not headline prices.
```text
Compare flights and hotels for [route or destination] on [dates] for [travellers], within [budget] and constraints such as [baggage, arrival time, cancellation needs]. For each option show the total price including taxes, baggage, seat or resort fees, and transfers where relevant, with the source and time checked. Note cancellation and change terms in plain language, and flag options where the total could not be fully verified. Rank by total cost and by convenience separately. These are observed prices, not held fares, so do not book or hold anything; ask which option I want to pursue.
```
**You get:** A total-price comparison table with terms and verification flags. **Boundary:** Observed prices only; no booking or fare holds without your approval.

### 015. Packing list from itinerary and weather
**Outcome:** A packing list derived from your actual itinerary and forecast, not a generic template.
```text
Build a packing list for [trip and dates] from [my itinerary] and the forecast for [destination]. Group items by clothing, documents, tech, toiletries, and activity-specific gear, tying each non-obvious item to the day or activity that needs it. Check the forecast from a named source and note the date checked, since it may change; ask me about laundry access, dress codes, or equipment I already own instead of assuming. Mark carry-on essentials separately and flag anything restricted by airline rules you can cite. Deliver a tick-off list I can reuse.
```
**You get:** A grouped, tick-off packing list tied to itinerary days. **Boundary:** Advisory only; verify restricted items against your airline's current rules.

### 016. Grocery list from a meal plan
**Outcome:** A consolidated shopping list that merges a week's meals and respects what you already have.
```text
Turn this meal plan for [number] people, [meals or link], into a grocery list, checking first what I already have in [pantry or fridge list]. Consolidate duplicate ingredients with total quantities, group items by store section, and note substitutions for anything seasonal or hard to find. Ask about dietary requirements, brands I insist on, and budget limits rather than guessing them. Flag quantities you estimated from recipes so I can adjust. Present the list in a format I can tick off in store, and do not place an order or delivery without my approval.
```
**You get:** A consolidated, section-grouped shopping list with estimates flagged. **Boundary:** No grocery order or delivery placed without explicit approval.

### 017. Pantry-to-recipe planner
**Outcome:** Meals built around ingredients you already own, prioritising what expires soonest.
```text
Using [pantry, fridge, and freezer contents] and anything expiring by [date], suggest [number] meals for [people] within [time and skill limits]. Prioritise ingredients that expire soonest and show, for each recipe, what it uses up and what extra items it needs, keeping extras to a short list. Respect [dietary requirements and dislikes] and ask if a key ingredient or piece of equipment is missing rather than substituting silently. Present the plan as a few days of meals with a combined extras list, and do not order ingredients without my approval.
```
**You get:** A meal plan that uses up expiring stock, plus a short extras list. **Boundary:** Suggestions only; no ingredient orders without your approval.

### 018. Food/coffee crawl map
**Outcome:** A walkable crawl route through food or coffee stops, sequenced to avoid queues and backtracking.
```text
Design a [food or coffee] crawl in [area] on [day] for [group size], visiting [number] stops within [budget per person] and [dietary needs]. Choose stops that form a sensible walking route, check opening hours and any booking requirements against named sources, and note signature items worth ordering at each. Sequence stops to avoid peak queues where you have evidence for them, and include a backup for any stop that might be closed. Present the route in order with walking times between stops, and ask before reserving anything or contacting a venue.
```
**You get:** An ordered crawl route with hours, signature items, and backups. **Boundary:** No reservations or venue contact without explicit approval.

### 019. Travel disruption watch
**Outcome:** Advance warning of strikes, closures, and severe weather that could affect a specific trip.
```text
Watch for disruptions affecting my trip to [destination] on [dates], travelling by [transport and route]. Check official sources such as [airline, rail operator, airport, or weather service] for strikes, engineering works, closures, and severe weather, respecting each source's access rules and rate limits. Report only items that overlap my dates and route, quoting the source, its update time, and what remains uncertain. Suggest practical alternatives with trade-offs, but do not rebook, cancel, or buy replacements without my approval. Ask whether I want this checked again on a schedule before departure.
```
**You get:** A sourced disruption report limited to your dates and route. **Boundary:** No rebooking, cancellations, or purchases without explicit approval.

### 020. Local events radar
**Outcome:** A filtered digest of local events matched to your interests, budget, and free time.
```text
Build a local events radar for [area] over the next [number] weeks, matched to my interests in [interests], budget of [amount], and availability of [days or times]. Use legitimate public listings and official venue pages, respecting access rules and rate limits, and cite the source for each event's date, time, and price. Filter out anything clashing with [my calendar], flag events likely to sell out based on stated capacity or past demand, and separate free from paid options. Present a weekly digest I can scan quickly, and do not buy tickets without my approval.
```
**You get:** A weekly events digest filtered by interest, budget, and availability. **Boundary:** No ticket purchases without approval; sources accessed legitimately within rate limits.
