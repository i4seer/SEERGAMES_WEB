# Seer Games
Static website for games.i4seer.com. Serve the folder root (python -m http.server 8000). Deploy to static hosting and configure DNS separately. Each game has its own directory and theme; add a card on the home page for future games. Shared family navigation copied from Let It In with Games added; add the Games link to the master i4Seer and other sites separately. Artwork is derived from Hollowseam-Complete.zip, optimized for web. No full game PDF or unconfirmed purchase links included. Frostgate examples follow the published guided play; Cinderhollow and Rustwater examples are newly calculated single turns.

## v3 play companion
Open `/hollowseam/#companion`. The deck supports a shuffled 52-card deck with ignored test draw, or the fixed Frostgate guided sequence. Counters and phase navigation are manual; use the printed map and scenario rules to adjudicate actions. Starting record loads printed supply values; non-Frostgate room and map counters require manual setup. Local storage saves the deck and winter record on the same browser. Seven independent tutorial lessons and search across the full rulebook and 20 scenario entries are included. No server required.

## v4
Smart Frostgate companion: phase-based actions, ledger, undo, local save, mobile layout. Other scenarios retain manual companion. Watchpost coverage requires map confirmation; not independently playtested.

## v4 two-scenario update
Shared companion uses assets/scenarios.js for Frostgate Watch and Cinderhollow. New save key avoids incompatible old saves. Existing manual companion remains. Browser and full playthrough tests outstanding. Map coverage and individual vein markings remain player responsibilities.

## Game window UI revision
The Smart Companion opens in a native dialog with vertical phase progression, map and room panels, and account ledger tabs. Existing scenario rules and save key are unchanged. Debit increases a resource account and credit decreases it; journal shows running balances. Browser testing remains outstanding.

## Gameplay guidance revision
Paired dropdown/action controls, contextual action tips, disabled-action explanations, combat status and a tips toggle. Existing rules engine unchanged.

Frostgate spread revision: original PDF plate 17, live round labels and map overlay; Cinderhollow unchanged. Map room placements are schematic; printed-map placement remains player-managed. Browser testing outstanding.

## Frostgate live board update
Uses the author-supplied 1536 × 2048 WebP unchanged. Overlay coordinates calibrated to the supplied artwork; Map popup clones the live board and provides zoom controls. New mining transactions record cut consumption explicitly. Existing saves use inferred historical cut consumption. Room placements and individual trail positions remain schematic; no changes to the shared game rules.

### Guidance and map update
Pending wall orders now appear on the map immediately and become ### after combat if the room survives. Dynamic action requirements, card descriptions, room benefits and heating equations are included. Browser testing outstanding.

### Campaign spread update
Campaign controls left, map right; Frostgate round cards recorded from new draws. Expanded window uses viewport-sized CSS (not native browser fullscreen). Older saves may lack card history. Cinderhollow map remains static.

### Compact campaign layout
Heat reference grid, toolbar above balances, round cards above the Frostgate map, and viewport-fit map sizing.

## Command center revision
Fixed phase panel, anchored continuation, compact action tiles and contextual hover/focus/tap explanations. Mobile map is accessed via Map. Existing engine and save key unchanged. Browser interaction testing outstanding.

### Header and map layout revision
Moved resources to map sheet, removed duplicate headings, consolidated header controls. Mobile retains resource balances and a scenario-map view toggle.

## Victory planner revision
Compact scenario-specific status strip with separate icon/value help, dynamic trade planner, strategic warnings and basic end-of-game ledger summary. No rules or save schema changes. Browser testing outstanding.

### Playing-card interface

Traditional CSS card faces, numbered pips, stylized court cards, face-down future rounds, draw animation and compact card history for both automated scenarios. No save or rule changes.

### Combat clarity update
Combat distinguishes the current card from new and advancing Raiders, records previous breach strength and target, and labels carryover map markers. Older saves may lack original raid provenance; the display does not invent missing details. Raid rules and numeric queues are unchanged.

### Signal tower clarity
Frostgate shows shared signal availability in the status strip, marks the other tower unavailable on the map after use, and provides a collapsible tower explanation. Pelts use a custom hide silhouette SVG. No rules or save schema changed.

### Winter results and strategy
Automatic victory/defeat dialog, condition-specific explanations, ledger review, and persistent planner expansion during the session. Dismiss results to inspect the final map or reopen from Victory Planner & Strategy.

### Combat audit update
Results now include individual resolved Raider records, origin when available, wall absorption, remaining strength, outcome, advancement and Hall breach count. Older ledger entries are explicitly identified as incomplete. Detached combat controls cannot resolve a Raider again. Distinct Raiders can still hit the Hall in the same round; existing targeting and combat rules are unchanged.

### Threat forecast update
Victory Planner now shows current and confirmed next-week threats, heating reserves, Hall risk and post-Reputation survival guidance. Forecasts are advisory and do not inspect undrawn cards or change combat rules.

## Quick reference
Added `/hollowseam/quick-reference/`, a responsive HTML version of the supplied cheat sheet, with the original PDF download and links from the game page and companion menu. No gameplay logic changed.

### Geothermal heating clarity
Cinderhollow upkeep now explains the geothermal heat bonus, with a calculation and tooltip. Existing heating logic and save format are unchanged.

### Cinderhollow live map
Scenario II now renders live SVG room, raid, lava, trail and mining marks from saved state and ledger. New rooms appear in the map record below the illustration rather than invented map coordinates. Older saves may lack precise mining-cut metadata.

### Defense indicators
Removed redundant week status; added sword-number map markers and sorted fortification controls for both automated scenarios. Room markers open defense details. No rules changed.

### Victory Planner popup
The target button immediately after Undo opens the strategy panel. Its color reflects current warnings or met objectives. Critical guidance remains visible as a compact clickable message; the winter results link opens the same panel. No rule or save changes.

### Defense guidance update
Fortification choices show raid-path rooms plus uncredited Cinderhollow objective rooms until two distinct rooms have been fortified. Combat displays payment balances, wall consumption, free defense, and breach consequences. Pelt coverage still requires map confirmation; projected targets may change. No combat arithmetic changed.

### Ledger layout update
All four ledger views separate week, named phase and drawn card; transaction numbers are hidden. CSV and clipboard exports use the displayed columns. The original JSON save export is retained. Older card history is recovered where recorded, otherwise shown as a dash.

### Popup icon toolbar
Ledger account tabs, export actions, planner/results navigation and menu actions use labeled SVG icons in a fixed header. Popup contents scroll independently. Existing rules and saves are unchanged.

### Winter navigation
Nested popups return to the originating panel. Finished winters expose Start New Winter in the planner, results and main game, with scenario selection and confirmation.

### Split map status
Supplies & Conditions and Victory Requirements now occupy separate compact rows. Click the victory heading or row background to open the planner; individual icon/value tooltips remain independent. No rules or save changes.

### Combat queue and journal
General Journal opens first by default. Combat displays pending Raiders, projected wall use and Ore-only costs; ledger descriptions include recorded origin and payment. Historical entries without metadata remain unchanged.

## Winter management dashboard
Victory Planner offers ledger, combat history, room defenses and winter review during play and after completion. Existing popup back navigation is reused. Pending objectives are neutral. No charts or rules changes.

### New Winter dialog
- Redesigned replay and scenario selection as separate responsive cards, with a parchment selector and dynamic launch label. Existing confirmation and reset logic retained.
- Shared selector styling applies to the automated companion and its popups. Native option menus may vary by browser.

### Digital rulebook redesign
Reformatted the existing complete playing reference into navigable sections, integrated numbered headings, natural paragraphs and suit cards. Gameplay source unchanged.
