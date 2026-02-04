# OdO
A web-based QR ordering app for vendors (restaurants, cafés, tea shops).

## Core product scope (MVP that ships)

### Customer flow (QR → order → pay → wait time)
- Scan QR at table / counter / poster.
- Opens vendor storefront (PWA web page).
- Customer selects items + modifiers (ice/sugar, toppings, size, etc.).
- Pay (card / Apple Pay / Google Pay / local payment later).
- Shows:
  - Live order status (“Received → Preparing → Ready”).
  - Payment simulation for now; real payments added later.
  - Wait time estimation (practical v1).

#### Wait-time estimation (v1)
- Each item has a prep time weight (e.g., coffee 2 min, bubble tea 4 min, hot food 8 min).
- Order prep time = max(item times) or sum with caps.
- Wait estimate = (active queue total workload / number of staff stations) + buffer.

#### Later improvements
- Real average prep time per hour/day.
- Staff count slider.
- “Busy mode” manual multiplier.
- Estimated wait time.
- Optional pickup number + push notifications.

### Vendor flow (no-code setup + operations)
- Vendor registers → creates shop.
- Upload logo, colors, language, hours.
- Create menu: categories, items, modifiers, pricing.
- Generate QR codes (table QR, pickup QR, poster QR).
- Live dashboard:
  - Incoming orders, timers, status.
  - Auto wait-time calculation.
  - Print / kitchen display view (simple).
- Analytics (later): revenue, popular items, busy hours.

### “Drag & drop” scope (avoid overbuild)
For v1, “drag & drop” should be:
- Reorder categories and items.
- Reorder sections on the storefront (Hero, Promotions, Categories, Info, Reviews).
- Choose theme + brand colors + fonts.
- Optional “blocks” (banner, promo, announcement).

Avoid a full Wix/Webflow clone at first. It will destroy the timeline.
