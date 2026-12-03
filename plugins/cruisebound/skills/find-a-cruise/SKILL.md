---
name: find-a-cruise
description: Find and compare cruises with Cruisebound. Use when someone wants cruise options, prices or a sailing to book, by destination, departure port, cruise line, ship, dates or length of trip, including river cruises (Danube, Rhine, Seine, Douro, Nile, Mekong) and cruises for an occasion such as a family trip, honeymoon, anniversary, first cruise or weekend getaway.
---

# Find a cruise

Use the Cruisebound tools to turn what the traveler wants into real sailings with prices.

## Steps

1. Work out what the traveler has already said: where they want to go, where they want to
   leave from, a cruise line or ship, dates, and how many nights. Do not ask for anything
   they have not mentioned unless the search needs it. A search with only dates or only a
   length is fine.
2. Look up an ID for each place, port, line or ship they named:
   - destination, or a river by name (Danube, Rhine): `search_destinations`
   - departure port: `search_departure_ports`
   - cruise line: `search_cruise_lines`
   - ship: `search_ships`
   Each result has a `type`. Put its `id` in the `search_cruises` parameter that matches
   that type, as the tool describes.
3. Call `search_cruises` with those IDs plus any dates (`startDate`, `endDate`) and length
   (`minNights`, `maxNights`). Prices are per person.
4. Present the sailings that best fit what the traveler asked for. Say what you searched
   for, and offer one useful way to narrow or widen it (other dates, a nearby port, a
   different length).
5. When the traveler picks a sailing, ask who is travelling (adults, children and each
   child's age) and which cabin type they want (inside, oceanview, balcony or suite), then
   call `get_booking_deep_link`. Share the link: live pricing for their party is shown on
   cruisebound.com, and any booking is completed there.

## Limits

- No payment is taken in the conversation, and no booking is made in the conversation.
- These tools cannot look up, change or cancel an existing booking. Point the traveler to
  https://www.cruisebound.com/contact-us for that.
- If a search returns nothing, say so and suggest a wider search. Do not invent sailings,
  prices or availability.
