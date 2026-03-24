# Regent Strategy

> Updated 2026-03-22.

## Starter Deck
- 3 Strike, 3 Defend, 1 Falling Star (0E 2-star, 12dmg+Weak+Vuln), 1 Venerate (gain 2 stars)

## Key Mechanics
- Stars = unique resource; some cards cost stars AND energy
- `stars` field in combat state shows current count
- Play non-star cards first, star cards as finishers
- Falling Star most valuable early — 0E free 12dmg + Weak + Vuln on turn 1
- Venerate early to build star pool
- Stratagem triggers card_select on shuffle — handle mid-combat

## Star Cost Reference

| Card | Stars |
|------|-------|
| Crescent Spear | 1 |
| Falling Star / Guiding Star | 2 |
| Alignment / Astral Pulse / Dying Star / Gamma Blast | 3 |
| Neutron Aegis | 5 |
| Seven Stars | 7 |

## Card Pick Priorities
**Top Picks**: Black Hole, Orbit, Monarch's Gaze, Neutron Aegis, Dying Star, Seven Stars, Gamma Blast, Astral Pulse, Alignment, Star Shield

**Key Powers**: Venerate, Orbit, Black Hole, Monarch's Gaze, Pillar of Creation, Child of the Stars, Parry

## Combat Priority System

### LETHAL MODE
- Block only (p=10-20), skip powers (p=600), 0-cost damage OK

### DANGER MODE (block_gap > 10 or hp < 50%)
- Free block, paid block, Falling Star (Weak), free cards, damage

### SAFE MODE
- 0-cost/0-star first (p=10-40), Falling Star (p=45), Venerate (p=55), Powers (p=65-75), energy cards (p=150-250), star cards (p=300-400)

## Boss Modifiers
- Ceremonial Beast: big damage +10; Ringing debuff +1 cost ALL cards
- Kin Priest: AoE +15, Gamma Blast +20
- Vantom: block >= 8 cards +5
- Bygone Effigy: block >= 10 +8, damage >= 15 +5

## Card Notes
- **Astral Pulse**: verify stars >= 3 before playing; omit target_index (AllEnemies)
- See `agent/bug.md` for known bugged cards (Particle Wall, etc.)

## Key Insights
- Fogmog drains 37-40+ HP with starter deck — focus boss, ignore minion
- Entering boss < 50 HP very risky (Kin Priest 43 dmg R3)
- Ceremonial Beast: Plow 150 triggers stun; Ringing +1 cost is lethal at low HP — must have 0-cost attacks
- **Ceremonial Beast requires sustained DPS**: 252 HP + Str scaling means ~12 turns. Need 2+ damage engines
- **Black Hole is critical vs Ceremonial Beast**: 4 dmg/turn passive = ~48 free dmg
- Seven Stars: 7x7=49 dmg triggers Plow stun; Duplicator on Venerate for 6 stars combo
- Collision Course: 0-cost 11 dmg but adds Debris status card
- Crescent Spear: 6 + 2 per star-cost card in deck, scales well
- Devastate: 30 dmg for 1E + 4 stars, very powerful
- Alignment: 0E + 3 stars = +2 energy, essential for burst
- Comet: 0 cost, 33 dmg + 3 Weak + 3 Vuln — game-winning rare
- Orbit + Parry = core defensive engine
- Peck (2dmgx3): weak normally but strips Slippery — essential vs Vantom
- **The Smith** (1E 4-star): nearly unplayable, 4-star cost too high, dead hand card
- **Cloak of Stars** (0-cost 7 block): strictly better than Defend + free Panache counter
- **CHARGE!!** (1E draw 2): core cycling card for Panache builds — accelerates triggers
- **Panache** (0-cost Power): 10 dmg/all every 5 cards. More 0-cost cards = more triggers. Deploy R1

## Dangerous Enemies
- **Byrdonis** (94hp): multi-hit deals 54-90 dmg, kill in 5-6 turns
- **Shrinker Beetle + Fuzzy Wurm**: kill Beetle within 3 turns
- **Mawler** (72hp): Vuln then 12-21/hit, costs 30+ HP
- **Cubex Construct** (65hp): +2 Str/turn, 22x2 by R4, kill in 4 turns
- **Flyconid** (48hp): Frail + Vuln combo, block loses value. **MUST kill by R2 or Weak Potion**; Vuln ×1.5 dmg snowballs hard
- **Slithering Strangler** (53hp): Constrict stacks unblockable 3+/turn — speed-kill at low HP

## Events & Relics
- Unrest Site: heal 27 HP - 8 maxHP, take when HP < 60%
- Chosen Cheese: +1 maxHP/combat, compounding value
- Galactic Dust: 10 stars = 10 block
- Wood Carvings "Bird": gives Peck — take if Vantom boss
- Slippery Bridge: costs 1 random card — AVOID when deck has key cards
- Byrdonis Nest "Eat Egg": +7 maxHP — always take

## Shop
- Remove max 1 card/visit; keep 1-2 Strikes
- Buy threshold: TOP_PICKS score >= 40
- Field is `card_removal_cost` (not `remove_cost`)
- **Cosmic Indifference**: shuffle triggers card_select — LETHAL vs StatusCard enemies (Slimes). Slimed cards accumulate and drown your deck
- **Wood Carvings Snake**: curses Venerate with unstable cost — pick Bird or Torus instead
- **Comet** (5-star): needs Venerate + Gather Light or start-of-combat 3★. Powerful but slow startup
- vs Leaf Slime: **kill the StatusCard-intent one FIRST**, or Slimed cards will bury you
