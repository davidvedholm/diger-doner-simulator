# Diger Döner Simulator — Implementation Plan

> **Vision:** Simulate opening **Diger Döner** in Stockholm — an authentic Berlin-style Döner shop with a Swedish menu and `kr` pricing, built by David & Niklas. Grow step-by-step from the current single-file 3D prototype (`index.html`) into a tactile first-person restaurant management sim, starting small with a physical backroom stock room, morning salad-bar & kebab-spit prep, and expanding toward PC supply ordering, deliveries, cleaning, eat-in & rider pickups, upgrades, full menu unlocks, and Niklas as an in-shop co-worker.

---

## Core Design Principles

- **Start small, keep every step playable:** Every checkbox should be an incremental, verifiable change that leaves the game runnable in a local static server.
- **Zero-build modular ES architecture:** Split `index.html` into clean native ES modules under `src/` while keeping the existing Three.js CDN importmap (no bundler/npm required to run).
- **Theme & Branding:** **Diger Döner** — Berlin-inspired Döner craft (Fladenbrot, stacked veal/chicken spits, three classic sauces, Ayran/Club-Mate/Uludağ/Cola) set in Stockholm with **Swedish signage, menu labels, and `kr` prices**.
- **Forgiving first, realistic later:** Early phases focus on the tactile prep, restocking, and service loop. Mistakes reduce tips/satisfaction (never instant game-over); harsher cooking realism (burning, raw-meat checks, spoilage) is deferred to Phase 7.
- **Lean persistence & controls:** Simple `localStorage` save for cash, day number, unlocks, and stock counts; minimal settings (audio mute + mouse sensitivity).

## Current Baseline (`index.html`)

Already built in the existing 3,030-line prototype:
- First-person 3D Imbiss shop with PBR procedural textures, PMREM lighting, shadows, and optional `UnrealBloomPass`.
- Front counter (`z = -1.48` to `-0.62`): 4-pan chilled salad vitrine (lettuce, red cabbage, tomato/cucumber, onion/feta), 3 sauce squeeze bottles, cutting board + foil sheet, Fladenbrot rack & hinged Kontaktgrill, POS till + cash drawer + tip jar.
- Backline (`z = 1.09` to `1.91`): dual rotating spits (Veal with live vertex-carving & re-browning `spitGrid`/`spitCarve`, plus decorative Chicken spit), electric rotary knife, exhaust hood, takeaway bags/foil/spices, 4-shelf illuminated glass beverage fridge, backlit menu & header signs.
- Storefront & seating: evening streetscape, neon sign, customer-side oak eat-in shelf + 2 bar stools, animated procedural customers (active + 1 in queue).
- Gameplay: strictly linear 8-step single-recipe Veal Döner loop (`ORDER_GOAL = 4`), 2D distance checks (`inReach`) without crosshair raycasting.

---

## Phase 0: Foundation, Modular Refactor & Stockholm Rebrand

**Milestone Goal:** Clean project docs, modular zero-build `src/` layout, crosshair raycast interaction + held-item system, lean settings/save scaffolding, and **Diger Döner** Stockholm Swedish branding — while keeping the existing game fully playable.

- [ ] **0.1 Repo docs (`README.md` & `AGENTS.md`)** — Add concise run instructions (local static server), project overview, and coding/architecture conventions in `diger-doner-simulator`.
- [ ] **0.2 Modularize `index.html` into zero-build ES modules (`src/`)** — Split the 3,030-line script into clean modules while keeping behavior identical:
  - `src/main.js` (boot, loop, resize, input wiring)
  - `src/state.js` (game state, constants, `localStorage` save/load helpers)
  - `src/graphics/materials.js` & `src/graphics/geometry.js` (procedural textures, PBR mats, custom geometries)
  - `src/world/shop.js` (room, front counter, backline, live spit, lighting, effects)
  - `src/world/customers.js` (procedural customer builder & animations)
  - `src/world/viewmodels.js` (first-person held items & station animations)
  - `src/gameplay/shift.js` (interaction & order logic)
  - `src/audio/sfx.js` (Web Audio procedural soundscape & mute toggle)
  - `src/ui/hud.js` (Canvas 2D HUD, title, pause, settings, overlays)
- [ ] **0.3 Rebrand to "Diger Döner" (Stockholm / Swedish Menu)** — Update title screen, backlit header sign, menu board, POS screen, tip jar ("DRICKS"), neon sign, HUD labels, and customer dialogue to **Diger Döner** with Swedish menu items & sauces (e.g. *Döner Kebab, Dürüm Döner, Döner Box, Halloumi Döner, Falafel Döner*; sauces *Örtsås, Vitlökssås, Stark sås*; drinks *Ayran, Club-Mate, Uludağ, Cola*; `kr` prices).
- [ ] **0.4 Crosshair raycast targeting & freeform interactables** — Replace the scripted `currentTask()`-only distance check with Three.js `Raycaster` from screen center against tagged interactable meshes (with hover highlight / crisp prompt showing what you're looking at and available action).
- [ ] **0.5 Generic carry / hold / place hand system** — Refactor `heldScoop` / `carriedBread` into a clean single-item (or tool) hand slot so the player can pick up, carry, and place physical objects (salad tubs, raw kebab spit, bread, drinks, boxes, trash) and drop/cancel with right-click or `Q`.
- [ ] **0.6 Lean settings & `localStorage` persistence scaffold** — Add audio mute toggle and mouse sensitivity slider to the Pause menu, plus a `localStorage` save/load module (with a "Reset Shop" option on the title screen) storing `day`, `cash`, `unlocks`, and `inventory`.

**Verification:** Game boots cleanly from a local HTTP server via ES modules with zero console errors, Swedish "Diger Döner" signage displays crisply, looking at any station highlights its interact prompt, and pause settings persist.

---

## Phase 1: Backroom Stock Room & Morning Prep Loop

**Milestone Goal:** Walk through a door behind the counter into the backroom stock room, physically carry ingredients out to fill the empty salad bar and mount the kebab spit, then flip the **OPEN / ÖPPET** sign to begin service!

- [ ] **1.1 Expand player movement & collision bounds** — Replace the single rectangular `clamp(x, z)` box with walkable zone rectangles / simple AABB collision so the player can walk behind the counter, through the doorway into the stock room, and later into the front customer area (for cleaning / flipping the door sign).
- [ ] **1.2 Build the Backroom Stock Room & swinging door** — Add a kitchen doorway on the side/back wall behind the counter leading into a tiled stock room containing:
  - Walk-in cold fridge area (shelves for raw kebab spits, salad prep tubs, drink crates)
  - Dry storage racks (Fladenbrot crates, sauce bottles, foil rolls)
  - Space reserved for the office PC desk (Phase 3) and back delivery door (Phase 3)
  - Interactive hinged door (`E` to open/close, auto-swings smoothly)
- [ ] **1.3 Morning Prep state: Empty Salad Bar & Empty Spit Mount** — At the start of a day (Prep Phase):
  - Salad vitrine GN pans start empty (or low from previous day's saved stock).
  - Veal spit skewer starts bare (empty steel spike) until mounted.
  - Spit infrared burners & Kontaktgrill have an interactive ON/OFF switch.
- [ ] **1.4 Physical Salad Bar Refilling** — Spawn grabbable GN salad tubs in the stock room fridge (Isbergssallad, Rödkål, Tomat & Gurka, Lök & Feta). Pick up a tub, carry it in first-person view to the matching salad vitrine slot, and press `E` to pour/load it into the chilled counter pan (updating pan fill visual & portion count).
- [ ] **1.5 Physical Kebab Spit Mounting** — Spawn a wrapped/raw veal kebab cone on a rack in the stock room fridge. Pick it up (heavy two-handed carry viewmodel), carry it to the backline rotisserie mount, press `E` to slide it onto the skewer, and switch on the gas burners to start rotating & browning.
- [ ] **1.6 Prep -> OPEN Sign -> Service -> Closing daily loop** — Add an interactive **STÄNGT / ÖPPET** sign (or door/counter switch) with a morning Prep checklist HUD (e.g., *Mount spit, Fill salad pans, Turn on grill*). Flipping to **ÖPPET** starts customer arrivals for the day; when closing time hits (and remaining customers finish), show an End-of-Day Summary (orders served, revenue, tips, remaining stock) and auto-save to `localStorage` before starting the next day.

**Verification:** Start Day 1 closed -> open backroom door -> carry & load salad tubs into all 4 pans -> mount veal spit & turn on burners -> flip sign to ÖPPET -> serve customers -> close day -> refresh browser and resume Day 2 with saved cash & stock.

---

## Phase 2: Depleting Stock, Custom Döner Orders, Chicken & Drinks

**Milestone Goal:** Ingredients physically deplete as you serve, customers order customized Kebabs (Veal or Chicken, specific salad picks, specific sauces, and cold drinks from the fridge), and mistakes are handled forgivingly.

- [ ] **2.1 Live stock depletion across all core ingredients** — Serving decrements real stock counts and updates 3D visuals:
  - Salad pans visibly lower as portions are scooped (refillable mid-shift from stock room).
  - Veal spit visually shrinks (`spitCarve` / remaining portions) until bare and needs a fresh cone from the stock room.
  - Bread rack loaves, sauce bottles, and fridge drinks visibly deplete as used and can be restocked from the backroom.
- [ ] **2.2 Activate the second spit (Kyckling / Chicken Döner)** — Give `chickenSpit` its own live dynamic carving/re-browning mesh, rotary knife targeting, stock room raw chicken cones, and portion counter alongside Kalvkött (Veal).
- [ ] **2.3 Individual Salad & Sauce Assembly** — Replace the single "Scoop all salad" and "Sauce & wrap" clicks with direct raycast interaction on the prep counter:
  - Look at individual salad pans to scoop specific toppings (*Sallad, Rödkål, Tomat/Gurka, Lök & Feta*) into the open Fladenbrot.
  - Look at individual squeeze bottles (*Örtsås, Vitlökssås, Stark sås*) to drizzle the requested sauce(s).
  - Look at foil sheet / prep board to wrap the finished Döner.
- [ ] **2.4 Functional Beverage Fridge** — Make the glass door openable (`E`) and stock individual grab-and-serve drinks (*Ayran, Club-Mate, Uludağ, Cola*) that can be placed on the counter/handover zone alongside the Döner and restocked from stock room crates.
- [ ] **2.5 Custom Customer Orders & Order Ticket HUD** — Generate varied Swedish/English customer requests (e.g., *"En kycklingdöner, utan lök, vitlökssås + en Ayran"*) with a clear icon/tag ticket on the HUD showing meat, toppings, sauces, and drink.
- [ ] **2.6 Forgiving Order Grading, Trash Bin & Walkouts** — Add a counter/under-counter trash bin to discard botched builds. Compare served order against the ticket:
  - Exact match + fast service = full payment + bonus tip + happy reaction.
  - Partial mistake (wrong sauce/missing topping) = reduced tip / mild complaint (forgiving, still pays base price).
  - Patience runs out = customer sighs and leaves (no instant game-over; small daily satisfaction penalty).

**Verification:** Serve mixed custom orders (Veal/Chicken, "utan lök", spicy/garlic sauce, Ayran/Club-Mate), watch pans & spit run low mid-shift, restock from the backroom, toss a mistake in the trash bin, and verify no instant game-over occurs on a walkout.

---

## Phase 3: Backroom PC, Wholesale Ordering & Supply Deliveries

**Milestone Goal:** Complete the management economy loop — manage inventory from the backroom office computer, buy wholesale supplies with earned `kr`, and unpack delivery crates arriving at the back door.

- [ ] **3.1 Backroom Office Desk & Interactive PC** — Add a desk, chair, and glowing monitor inside the stock room. Looking at the PC and pressing `E` opens a crisp full-screen **Diger Döner OS** UI overlay (unlocking cursor cleanly; `Esc` exits back to first-person).
- [ ] **3.2 Wholesale Store App ("Grossist")** — Let the player browse & add supply packs to a cart using earned `kr`:
  - Raw Veal Spit, Raw Chicken Spit
  - Salad Prep Crates (Lettuce, Red Cabbage, Tomato/Cucumber, Onion/Feta)
  - Fladenbrot Packs, Sauce Bottle 3-Packs, Foil & Paper Bag Packs
  - Beverage Crates (Ayran, Club-Mate, Uludağ, Cola)
  - Show current stock count per item so you can see what is running low.
- [ ] **3.3 Back Delivery Door & Unpackable Crates** — Add a back delivery door in the stock room. When an order is placed (arriving either shortly after ordering with a delivery knock/bell, or first thing next morning), physical cardboard boxes / crates spawn by the back door.
- [ ] **3.4 Hands-On Unpacking to Shelves & Fridge** — Pick up a delivery crate, look at the matching fridge shelf or dry storage rack, and press `E` to stock its contents neatly onto the shelf (with an empty cardboard box to toss in the backroom recycling bin).
- [ ] **3.5 Simple Daily Ledger App on PC** — Show today's and past days' summary (gross sales, tips, wholesale spend, net profit, orders served) persisted in `localStorage`.

**Verification:** Run low on lettuce and Ayran -> open backroom PC -> order crates with earned `kr` -> hear delivery knock -> carry crates from back delivery door to walk-in fridge & dry shelves -> unpack & verify stock persists across reloads.

---

## Phase 4: Cleaning, Maintenance, Eat-In Customers & Delivery Riders

**Milestone Goal:** Bring the Stockholm storefront alive beyond the pickup counter — customers sit and eat inside, delivery riders drop by for bagged orders, and keeping the shop clean becomes part of running the place.

- [ ] **4.1 Walkable Front-of-House Access** — Add a hinged counter flap / pass-through gate so the player can step out into the customer area to wipe tables, collect trays, sweep, and flip the front door sign.
- [ ] **4.2 Cleaning Tools & Shop Hygiene Loop** — Add a cleaning station in the stock room (cloth/spray bottle + broom/trash bag):
  - Prep cutting board & counter accumulate grease/crumbs after several orders (`E` with cloth to wipe clean).
  - Spit drip pan builds up fat over the shift (`E` to empty/clean during closing or downtime).
  - Trash bin fills up when discarding mistakes/boxes (`E` to bag & take to backdoor bin).
  - Cleanliness meter gives a gentle tip/satisfaction bonus when tidy (forgiving, never instant fail).
- [ ] **4.3 Eat-In Customers & Table Clearing** — Allow a percentage of customers to dine in at the existing oak wall shelf & bar stools (and optionally a small 2-seat window table):
  - Customers walk to an open seat after receiving their Döner, eat for ~25–40s, and leave a crumpled foil/napkin tray behind.
  - Player clears trays into the trash and wipes the spot so new eat-in customers can sit.
- [ ] **4.4 Delivery App Rider Pickups (Stockholm Courier Orders)** — Add an incoming tablet/ticket chime by the till for online delivery orders:
  - Bag the completed Döner(s) + drink into a brown paper takeaway bag (`mats.paperBag`, already on the backline!).
  - Place sealed order bag on a dedicated **Avhämtning / Delivery** counter zone.
  - An animated courier with a helmet & insulated backpack walks in through the front door, grabs the matching bag, and triggers automatic digital payout.

**Verification:** Serve a mix of walk-in takeaway, eat-in (sitting on stools & leaving trays), and bagged delivery rider pickups; step through the counter flap to clear trays, wipe the counter, and empty the trash.

---

## Phase 5: Upgrades & Full Stockholm Menu Expansion

**Milestone Goal:** Spend profits on the backroom PC to unlock every remaining dish on the menu board and upgrade kitchen equipment to handle busier evenings.

- [ ] **5.1 Upgrades & Menu Unlocks App on Backroom PC** — Add an "Uppgraderingar" tab in the PC UI showing locked equipment & menu licenses with `kr` prices and instant installation on purchase (persisted in `localStorage`).
- [ ] **5.2 Menu Unlock: Dürüm Döner (99 kr)** — Unlock Yufka flatbread stacks (dry storage + counter slot), rolling animation on the prep board, and Dürüm customer orders.
- [ ] **5.3 Menu Unlock: Döner Box & Deep Fryer (85 kr)** — Install a stainless countertop deep fryer (Pommes frites) + frozen fries in stock room freezer + cardboard Döner Boxes; dip fryer basket, shake crispy fries into box, top with shaved meat & sauce.
- [ ] **5.4 Menu Unlock: Falafel & Halloumi (79 kr / 89 kr)** — Unlock vegetarian prep (pre-made falafel batch for the fryer + halloumi slices grilled on the Kontaktgrill) plus stock room supplies and vegetarian customer orders.
- [ ] **5.5 Kitchen Equipment Upgrades** — Purchasable throughput & QoL upgrades:
  - **Pro Rotary Dönermesser** (faster meat shaving)
  - **Double Kontaktgrill** (toast 2 breads / bread + halloumi simultaneously)
  - **Deep GN Salad Pans** (+50% salad capacity before refilling)
  - **Expanded Drink Fridge & Extra Bar Seating** (higher stock + more eat-in capacity)
- [ ] **5.6 Escalating Rush Waves** — As days & menu unlocks grow, introduce natural Stockholm rhythm (calm opening -> lunch/evening rush -> late-night *Sen kväll* hungry crowd) tuned to your unlocked capacity.

**Verification:** Earn `kr` -> buy Dürüm & Deep Fryer upgrades on PC -> stock Yufka/fries/boxes -> serve Dürüm, Döner Box, Falafel, and Halloumi orders smoothly alongside classic Döner.

---

## Phase 6: Co-Worker Niklas

**Milestone Goal:** Bring **Niklas** into Diger Döner as a real in-shop AI co-worker to share the shift with you!

- [ ] **6.1 Niklas 3D Character & Shop Presence** — Create a distinct, recognizable 3D character model for Niklas (Diger Döner apron/t-shirt, custom look, expressive idle animations) standing behind the counter or hanging out in the stock room.
- [ ] **6.2 Interactive Banter & Dialogue** — Talk to Niklas (`E`) for fun contextual Stockholm/Berlin Döner one-liners (commenting on rushes, low stock, big tips, or closing time).
- [ ] **6.3 Assignable Co-Worker Role** — Let the player assign Niklas a simple, reliable role via quick radial/prompt or PC:
  - **Kassan (Cashier):** Automatically rings up served customers at the till and hands over drinks.
  - **Lager & Påfyllning (Restocker):** Automatically fetches low salad tubs / bread from the stock room when stock is available on shelves.
  - **Städ & Disk (Runner/Cleaner):** Clears eat-in trays, wipes counters, and empties trash.
- [ ] **6.4 Simple Shift Teamwork Polish** — Smooth pathing between behind-counter stations and stock room so Niklas avoids blocking the player and reacts with a quick wave/comment when the shift wraps up.

**Verification:** Toggle Niklas between Cashier, Restocker, and Cleaner roles during a busy evening shift and confirm he completes tasks reliably without getting stuck or blocking doorways.

---

## Phase 7: Future Realism & Polish (Stretch / Later Versions)

**Milestone Goal:** Optional deeper culinary realism and Stockholm atmosphere upgrades once the full management loop feels great.

- [ ] **7.1 Deeper Cooking Realism (Optional / Toggleable)** — Make grilling and spit roasting skill-based:
  - Kontaktgrill toasting progress bar (under-toasted -> golden crispy -> burnt if forgotten).
  - Live spit roast-level quality check (shaving crispy browned sectors from `spitGrid` yields top quality; shaving pale freshly-cut inner meat lowers quality).
  - Cold-chain / food freshness warnings if raw meat sits out unrefrigerated overnight.
- [ ] **7.2 Stockholm Streetscape & Audio Polish** — Stockholm-inspired street facade outside the window (warm brick, subtle Tunnelbana/city night glow), door entrance bell chime, optional toggleable shop radio/lo-fi music, and richer customer voices/reactions.
- [ ] **7.3 Optional Economy Depth** — Revisit if desired later: daily rent/utility bills, adjustable menu pricing, and a 5-star Stockholm food review feed.

---

## Out of Scope for Initial Roadmap

Kept intentionally out of Phases 0–6 so the game stays fun, fast to build, and uncluttered:
- Daily rent/electricity bills and bankruptcy game-over states
- Menu price-elasticity micromanagement
- Hiring generic anonymous staff rosters (Niklas is our dedicated co-worker!)
- Multiplayer networking (single-player first-person sim)
- Heavy build toolchains / bundlers (staying zero-build ES modules)
