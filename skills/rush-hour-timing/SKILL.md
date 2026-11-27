---
name: rush-hour-timing
description: >-
  Find the best time to leave for a drive with Rush Hour Planner. Use when
  the user asks when to leave, how traffic changes by hour, or how long a
  drive takes at different times, for a road route in the US, UK or Canada,
  today, tomorrow, or a chosen day up to 7 days ahead.
---

# Rush Hour timing

Call `rushhour_departure_forecast` with `origin` and `destination` as the user said them (a city, address or place such as an airport). Omit `date` for the next 24 hours from now, hour by hour, in local time at the starting point. For today, tomorrow, or a chosen day up to 7 days ahead, pass `date` as `YYYY-MM-DD` in local time at the starting point. Convert a phrase such as "next Wednesday" to that date.

- Default `response_format` `concise` returns the best departure, its drive time, and when the forecast was made. Use `detailed` when the user wants each hour.
- Say when the forecast was made (`freshness`). Cite the result's `citation` (Rush Hour Planner and the route page, `source_url`). If the user asks about a past day or a day more than 7 days ahead, say the supported range from the tool's error.
- If a place cannot be found, the tool names it; ask the user for a more specific place.
- If the service is busy it returns the latest stored curve marked `stale`, or asks you to retry later; say so rather than guessing.

It does not give turn-by-turn directions, transit or walking times, or routes outside the United States, the United Kingdom and Canada.
