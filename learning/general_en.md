# General Strategy Learnings

> Compiled from 590+ games. Updated 2026-03-22.

## Combat Principles

### Play Order
1. **0-cost cards first** — free value before spending energy
2. **Powers next** — persistent scaling
3. **EXCEPTION**: Facing lethal — block/survive only, skip powers

### Damage & Block
- Calculate total incoming from enemy intents; cap per enemy at 60
- If `intends_attack=true` but no explicit intent, assume 8 dmg
- Block when: incoming > 15 OR > 30% HP
- Don't over-block when block_gap <= 0 and damage cards available
- Lethal check: `unblocked >= HP` — block is king

### Targeting
1. One-shottable threatening enemies first
2. Highest-damage enemy (not lowest HP)
3. **Fogmog** (74hp): ignore Eye With Teeth (respawns), focus boss
4. **Kin Priest**: kill Followers first

### Potions
- Boss: use ALL potions
- Elite at HP < 50%: use immediately
- HP < 25%: use ALL in any fight
- Healing potions at HP < 40%

## Map Navigation

| HP | Strategy |
|----|----------|
| < 40% | RestSite ONLY |
| 40-65% | Monster OK, NO Elite |
| > 65% | Elite OK |

- Before boss (floor 15-17): REST even at 70% HP
- **Use `get_map` before EVERY choice**
- Avoid 4+ consecutive monster floors with no rest
- Act 2 entry at HP < 30% = near-certain death

## Rest Site
- HP < 75%: HEAL
- HP >= 75%: SMITH (upgrade)
- Pre-boss (floor >= 15): ALWAYS HEAL

## Card Rewards & Deck Management
1. Powers (scaling) > Block > AoE > Single-target
2. Skip when deck > 15; skip all when deck > 18
3. Early (floors 1-8): favor raw damage for fast kills
4. 3-cost Powers are traps early — 0 block that turn
5. **Deck thinning is critical** — remove Strikes/Defends at shops to see core cards more often
6. **Exhaust cards** (Corruption, Feel No Pain, Fiend Fire) thin deck mid-combat for infinite combos
7. Ideal deck size: 10-15 cards. At 10 cards with a power engine, you cycle every 2 turns
8. Shop card removal > buying mediocre cards. A 10-card deck with 3 powers beats a 20-card deck with 5

## Bosses

| Boss | HP | Key |
|------|-----|-----|
| Ceremonial Beast | 252 | Long DPS check, Plow-Stun cycle |
| Kin Priest | 190+2x60 | AoE critical, kill followers fast |
| Vantom | 173 | Slippery 9, multi-hit cards essential |
| Bygone Effigy | 127 | Sleeps then 23/turn, strong block needed |

- Enter boss with 60+ HP minimum
- Vantom: multi-hit cards strip Slippery fast

## Dangerous Enemies
- **Byrdonis** (91-94hp): Str scales 17-36-54, kill in 4-5 turns
- **Phrog Parasite** (62hp): spawns 4 Wrigglers on death
- **Raider combos**: 3-enemy, 20-30 dmg/turn
- **Shrinker Beetle + Fuzzy Wurm**: kill Beetle first
- **Mawler** (72hp): applies Vulnerable, high damage
- **Double Nibbit**: 40+ HP loss, near-elite difficulty
- **Vine Shambler**: Tangled increases card costs by 1
- **Cubex Construct** (65hp): buffs Str, kill in 4 turns or unblockable
- **Snek Strangler** (53hp): Constrict stacks self-damage

## Error Recovery
- On error response: try `proceed` → `leave_room` → `end_turn`
- Status/Curse cards (Slimed, Burn, Wound, Infection): never play these
- See `agent/bug.md` for known simulator bugs
