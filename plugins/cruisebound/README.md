# Cruisebound for Claude

Cruisebound helps you find a cruise and book it. Ask Claude a question like "Find 7-night Caribbean cruises from Miami in March" or "Find Danube river cruises next spring." Claude searches Cruisebound's live ocean and river cruise sailings from the major cruise lines and shows the ones that match, with the dates, ship, ports of call and price per person by cabin type, taxes and fees included. When you pick a sailing, Claude gives you a link to it on cruisebound.com with your party and cabin type filled in.

## What is in this plugin

- **MCP server:** one remote server, `https://mcp.cruisebound.com/claude/mcp`, which Cruisebound operates. It needs no account or sign-in. It has six read-only tools:
  - `search_destinations`: finds regions, countries, ports of call and rivers by name
  - `search_departure_ports`: finds departure ports by name
  - `search_cruise_lines`: finds cruise lines by name
  - `search_ships`: finds ships by name
  - `search_cruises`: searches sailings by destination, river, departure port, cruise line, ship, dates and length
  - `get_booking_deep_link`: makes a link to one sailing on cruisebound.com with the party and cabin type filled in
- **Skill:** `find-a-cruise` tells Claude how to use the tools well: look up each place, line or ship, run one search with every filter, show the best matches, and make a booking link when you pick a sailing.

## Example prompts

- "Find 7-night Caribbean cruises from Miami in March."
- "Compare Alaska cruises from Seattle next summer."
- "Find Danube river cruises next spring."
- "I like the first one. Two adults, balcony cabin. How do I book?"

## Install

In Claude, find **Cruisebound** in the plugin directory and select **Install**.

In Claude Code:

```
/plugin marketplace add cruisebound/cruisebound-claude-plugin
/plugin install cruisebound@cruisebound
```

## Support

[Docs](https://www.cruisebound.com/ai-assistants) · [Support](https://www.cruisebound.com/contact-us) · [Privacy](https://www.cruisebound.com/privacy) · [Terms](https://www.cruisebound.com/terms-of-service)

## Your data

The plugin sends your search details (places, cruise line, ship, dates and number of nights) to Cruisebound's server, and to no other place. For a booking link, it also sends the number of cabins, adults and children, each child's age and the cabin type. Cruisebound never gets your name, contact details or conversation. Cruisebound logs each tool call to run and improve the service. See the [privacy policy](https://www.cruisebound.com/privacy).

License: MIT
