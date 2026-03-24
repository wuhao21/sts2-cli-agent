# Defect Strategy

> Updated 2026-03-22. Compiled from 12 games.

## Starter Deck
- 4 Strike, 4 Defend, 1 Zap (channel 1 Lightning), 1 Dualcast (evoke 2x)
- Cracked Core: channels 1 Lightning at combat start

## Key Mechanics
- **Focus is THE most critical stat** — Defragment always #1 pick
- Orbs: Frost=defense, Lightning=offense, Dark=scaling, Plasma=energy, Glass=AoE
- Frost passive block = `max(2 + focus, 0)` per orb
- Without Focus, Frost gives only 2 block — effectively useless
- **11 consecutive games without Defragment offered** — run is much harder without it

## Card Pick Priorities

| Card | Score | Notes |
|------|-------|-------|
| Defragment | 100 | +1 Focus, always #1 |
| Biased Cognition | 97 | +4 Focus (-1/turn) |
| Echo Form | 95 | Double first card each turn |
| Capacitor | 92 | +2 orb slots |
| Glacier | 91 | 7blk + 2 Frost |
| Creative AI | 90 | Random power each turn |
| Coolheaded | 85 | Channel Frost + draw 1 |
| Loop | 82 | Extra passive trigger |

Any Focus card: score >= 80. Any Frost card: score >= 70.

## Boss-Specific Weights

| Boss | Key Weights |
|------|-------------|
| Ceremonial Beast | Focus x1.5, Dark x1.5 |
| Kin Priest | Lightning x1.4, AoE x1.6 |
| Vantom | Focus x1.4, Frost x1.4, Draw x1.5 |
| Bygone Effigy | Focus x1.6, Frost x1.6 |

## Combat Play Order
- Powers base 900+ (Defragment 900+250)
- 0-cost cards get +200 bonus
- Facing lethal: only 0-cost powers, skip costly ones
- HP < 40%: deprioritize costly powers (-200)

## Critical Insights

### Survivability
- Act 1 survivability extremely low — only 2 Defend (10 block max)
- Boss fights consume 38-55 HP — enter with maximum HP
- Act 2 Floor 2 is death trap at < 15 HP

### Card Evaluation
- **Hotfix**: temporary +2 Focus, Exhaust — TRAP pick, permanent Focus far superior
- **Hyperbeam**: -6 Focus penalty irrelevant if no Focus sources — spam freely then
- **TURBO**: Void status card costs 1E when drawn — catastrophic in boss fights
- **Cold Snap**: most commonly offered Act 1, but 3+ copies = deck bloat
- **Barrage**: 3 orbs = 15-18 dmg for 1E, weak with 1 orb
- **Sunder**: 3-cost 24dmg, refunds energy on kill — excellent speed-kill
- **Feral + Beam Cell**: 0-cost combo, Beam Cell returns each turn
- **Tempest**: X-cost, channels X Lightning — consumes ALL energy, no block that turn
- **Tempest timing**: play ONLY when safe or with leftover energy, never first

### Enemy Knowledge
- **Phrog Parasite**: 4 Wrigglers on death + Infection cards = real threat
- **Strangler**: Constrict stacks 3→6→9→12 per debuff, 3-4 turns without speed-kill = guaranteed death
- **Inklets**: Slippery reduces per-hit, not per-attack
- **Flyconid**: applies Frail + Vulnerable — devastating combo, kill ASAP
- Room Full of Cheese: NO skip option, both cost 14 HP, +1 MaxHP

### Strategic Lessons
- Must acquire >= 1 Focus source before boss or fight is unwinnable
- Entering boss at < 30 HP nearly unwinnable — need 60+
- Raider trio hardest Act 1 regular — 22+ incoming/round
- Loop + 3 Frost without Focus = 10 block/turn, insufficient for boss
- Focused Strike: +1 Focus is TEMPORARY (1 combat), not permanent
- Against Vantom: Focus+4 with Loop makes Lightning passive (7) break Slippery 3
- At HP < 30%, avoid extra monster fights — prioritize rest sites
- **Don't fight Phrog Parasite elite below 60% HP** — 4 Wrigglers + Infection hand-clog takes 40-50 HP
- **Bulk Up** (2-cost): +2 Str/+2 Dex/+1 orb slot — top-tier value but 2E steep in Act 1
- **Without Focus, orb passive can't outpace enemy scaling** — 3dmg/orb/turn vs Constrict 9/turn = death

