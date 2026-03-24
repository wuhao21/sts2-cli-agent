# Silent Strategy

> Updated 2026-03-22. Reached boss at 68hp but lost to Kin Priest R10 (16 poison stacked but 4hp entry too low).

## Starter Deck
- 5 Defend, 4 Strike, 1 Neutralize (3dmg + 1 Weak, 0-cost), 1 Survivor (8blk), 1 Burst

## Key Mechanics
- Neutralize: 0-cost Weak — play turn 1 always
- Poison = best win condition, scales over time
- Burst doubles next skill — combo with Catalyst or Footwork

## Card Pick Priorities

| Card | Score | Notes |
|------|-------|-------|
| Noxious Fumes | 105 | #1 win condition, 2 poison/turn to all |
| Footwork | 95 | +2 Dex, stacks |
| Wraith Form | 88 | Intangible |
| After Image | 85 | Block per card played |
| Envenom | 82 | Poison on unblocked damage |
| Catalyst | 78 | Double/triple poison |
| Adrenaline | 76 | Draw 2 + 1E, 0-cost |
| Bullet Time | 74 | All cards cost 0 this turn |
| Piercing Wail | 72 | Reduce all enemy Str by 6 |

## Boss-Specific Modifiers

| Boss | Boost |
|------|-------|
| Ceremonial Beast | Catalyst +35, Noxious Fumes +25, Deadly Poison +20 |
| Kin Priest | Noxious Fumes +30, Piercing Wail +25, Bouncing Flask +20 |
| Vantom | Acrobatics +25, Calculated Gamble +25, Adrenaline +25 |
| Bygone Effigy | Footwork +30, After Image +25, Wraith Form +25 |

## Combat Play Order
1. Neutralize (0-cost Weak) turn 1
2. Piercing Wail in multi-enemy fights
3. Powers (Noxious Fumes, Footwork, etc.)
4. 0-cost cards
5. Catalyst — ONLY after enemies have poison
6. Block when incoming > 15
7. Attack cards

## Deck Management
- Shop: remove Curses first, then Strikes
- Skip cards when deck > 16
- Buy potions under 100 gold

## Dangerous Enemies
- **Raider trio**: near-elite difficulty, kill Tracker first, Piercing Wail R1
- **Shrinker Beetle**: Shrink reduces per-hit dmg, use poison instead
- **Shrinker Beetle + Fuzzy Wurm**: kill Beetle first, use AoE potion
- **Fuzzy Wurm**: +7 Str per buff turn, kill fast
- **Phrog Parasite** (61hp): spawns Infection cards, focus boss fast
- **Mawler** (72hp): Vulnerable 3 turns + 21 dmg hit, NEVER fight pre-boss
- **Double Nibbit**: -25-35 HP even with potions
- **Vine Shambler**: Tangled +1 card cost
- **Cubex Construct** (65hp): ramps to 22+, never enter at HP < 15
- **Flyconid** (48-49hp): applies Frail+Vulnerable, 16 dmg burst, kill early

## Boss Strategy
- **Ceremonial Beast** (252hp): needs Noxious Fumes + Catalyst + Deadly Poison
- **Kin Priest** (190 + 2x58hp): needs 65+ HP, AoE/poison required
  - Followers buff Str every other turn — kill before they stack
  - Piercing Wail R1 buys time but wears off fast (1 turn only)
  - Malaise on Priest for sustained Str/Weak debuff
  - Total damage ramps to 30+/turn by R5
  - Kill Follower with Str first (deals most damage)
- **Vantom**: use Malaise/Neutralize for debuffs, not Piercing Wail
- NEVER take Elite in Act 1 — starter deck cannot handle 93+ HP elites

## Pre-Boss HP Management
- Mawler before boss = run-ending, costs 20-30 HP
- Avoid Unknown rooms on floor 14-15 — can spawn Mawler
- Enter Kin Priest at 65+ HP minimum (not 60) — 3-enemy damage ramps fast

## Key Insights
- **Bubble Bubble is CONDITIONAL**: only applies 9 poison if target ALREADY HAS poison! Combo: Deadly Poison first → then Bubble Bubble. Never play BB alone
- Snakebite (7 poison 2E) has Retain, can wait for best turn
- Outbreak: every 3 poison applications deals 11 AoE
- Fan of Knives + Accuracy: 4 AoE shivs at 8 dmg = 32 AoE/turn
- Anticipate: +2 Dex is TEMPORARY (1 turn only), not permanent like Footwork
- Shrinker Beetle Shrink: devastating for shiv builds
- Stone Humidifier: +5 Max HP per rest, can reach 85+

## Card Traps (avoid)
- Slice: 0 damage. Precise Cut: 13 displayed, 3-5 actual. Phantom Blades: unreliable trigger

## Enemy Mechanics
- **Slippery**: Absorbs first attack hit (reduces to 1 dmg), then consumed. Multi-hit wastes first hit
- **Constrict**: Unblockable damage per turn — must kill the Strangler ASAP
- **Slimed cards**: 1-cost status cards clog hand. Exhaust them to clear deck

## Event Pitfalls
- **The Legends Were True**: both options cost 8 HP + add unplayable Spoils Map quest card. At low HP, this is run-ending
- **Fogmog Eye With Teeth**: Dazed cards clog hand every turn; Eye revives so don't waste damage on it. Pure poison+block strategy

## Simulator Notes
- Poison ticks correctly. Tools of the Trade: BUG-024 — end_turn first to trigger discard select
