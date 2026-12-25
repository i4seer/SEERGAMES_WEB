# Seer Games — Hollowseam v2 development build
Deploy the contents at the site root. No v1 save migration. Automated scenarios I and II only. III–XX are listed but unavailable pending rule audit and balance testing. Old map illustrations are retained as temporary art and may contain obsolete labels. No revised PDF or guided sequence included. Starting traps/cuts: Frostgate 4/4, Cinderhollow 3/3. Fixed cap 40; breach cost 5; Club repair 4 Ore (1 Blueprint). Syntax checks only; browser and balance validation outstanding.

## Follow-up review
All-Spades wording corrected in both references and combat guidance. Removed obsolete guided reset and old Frost/room-state guidance where found. Chromium launch succeeded but navigation to localhost and file URLs was blocked by administrator policy; live gameplay not verified. No balance results or scenario III–XX implementation claimed.

## v5.2
See docs/design.md, docs/rules.md and docs/scenarios.md for the revised rules and provisional 20-scenario audit. New save key starts a fresh winter. Run `node tests/check.cjs` from site root for source checks. Original images unchanged. No browser or balance validation claimed.

Map overlay: ordinary non-raid rooms no longer show empty wall indicators; relevant Smeltery objective and existing/pending walls remain visible.


Fixed Club costs update: every Club allows one project; build costs 2 Ore + 2 Pelts, repair costs 3 Ore. No rank discount. Existing saves retained; balance and browser testing pending.


### Construction dropdown labels
Construction options display 2 Ore + 2 Pelts and the room benefit before purchase.

## Automatic Watchpost coverage
Pelt defense now checks the target against active Watchposts. New Watchposts link to Hall in the automated companion. Green P map markers indicate coverage.
