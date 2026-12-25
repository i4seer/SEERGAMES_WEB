# Hollowseam v2 — universal rules (development)
Shuffle 52 cards without Jokers. No test draw. Start with the scenario's supplies, rooms, traps, cuts and defenses. Play 12 weeks. At the start of each week, lose if both Pelts and Ore are zero.

## Draw
Draw one card. A=1, J=11, Q=12, K=13; other ranks use printed value. Heart: hunt for rank (+2 with active Tannery) or spend one trap for exactly 4 Pelts. Diamond: mine for rank, spend one mining cut to double rank, or spend one trap for exactly 4 Pelts. Traps and cuts never replenish. Club: build one room for 2 Ore + 2 Pelts, repair one breach for 3 Ore, or pass. All Club ranks have the same costs. Every Spade triggers a raid at rank strength, unless a scenario defense cancels it. Scenario rules override general rules.

## Prepare
One trade: 5 Pelts for 4 Rep or 5 Ore for 3 Pelts, or scenario trade. One wall order: 2 Ore (1 with active Kiln). Choose unbreached room without a wall. Activates after combat if still unbreached. Supply cap always 40 each; Rep unlimited. Existing storage rooms have no capacity bonus.

## Heat
Pay one Pelt per three active rooms, rounded up (zero if none). If short, spend remaining Pelts and breach one active room of your choice; remove its wall. Heating and combat breaches are identical. Only active rooms provide benefits. Repair restores active status.

## Defend
Resolve advancing Raiders first, then new ones, individually. Follow printed path, skipping breached rooms; Hall is final target even if already breached. An advancing Raider never moves backward. Ready wall absorbs up to 3 strength and is consumed. Pay remaining strength entirely in Ore or Pelts if active Watchpost covers target (itself or one direct link). Zero remaining stops free. Otherwise accept breach. Remove wall; remaining strength minus 5 (minimum zero) advances next week, except after Hall or week 12. Second lifetime Hall breach loses immediately, including heating breaches. Finish pending wall, scenario effects and week. After week 12 win only with active Hall and all scenario goals met.

## Removed mechanics
No Deep Frost, DARK, relighting, variable storage, face-card trap/vein creation or legacy save migration. Provisional costs and scenario quantities require balance testing.

### Automated Watchpost coverage
Frostgate's starting Watchpost covers itself and Barracks. Cinderhollow's Heat-Shield Watchpost covers itself, Great Kiln and Smeltery. A newly constructed Watchpost in the automated companion is linked to Hall; existing saves without a link use Hall. Breached Watchposts provide no coverage. Green P markers identify covered rooms. No manual confirmation is required.
