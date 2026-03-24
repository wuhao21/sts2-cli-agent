# STS2 Agent: Play a Character

Play one complete game of Slay the Spire 2 as a single character. The main agent (you) plays directly via HTTP bridge -- one `curl` command per decision.

**Character**: $ARGUMENTS (default: Ironclad). Options: Ironclad, Silent, Defect, Regent, Necrobinder.

## Architecture

```
Game Process <-> sts2_bridge.py (local HTTP, random port) <-> Main Agent (curl + reasoning)
```

YOU are the player. Each game decision = one curl command -> read JSON -> reason -> next curl.

---

## Before Playing

1. **Build** (if not already): `~/.dotnet-arm64/dotnet build $STS2_CLI_DIR/src/Sts2Headless/Sts2Headless.csproj`
2. **Read learning files** (silently absorb, don't repeat):
   - `learning/general_en.md` (or `_cn.md` if user writes in Chinese)
   - `learning/<character>_en.md` (or `_cn.md`)
3. **Start bridge** (use a random port to avoid conflicts):
   ```bash
   STS2_PORT=$(python3 -c "import random; print(random.randint(19000,19999))")
   STS2_LOG="/tmp/sts2_game_${STS2_PORT}.jsonl"
   python3 sts2_bridge.py $STS2_PORT --compact --log $STS2_LOG &
   ```
   Wait 6 seconds for startup.

## Playing the Game

### Start run
```bash
curl -s localhost:$STS2_PORT -d '{"cmd":"start_run","character":"<CHARACTER>","seed":"'$(python3 -c "import uuid; print(uuid.uuid4().hex[:12])")'"}'
```

### Decision loop

Send ONE curl command per decision. Read JSON response. Reason briefly. Send next curl.

**BE CONCISE** -- AT MOST 1-2 lines per action:
```
F5 R1: HP 65/80, 3e. Nibbit 45hp(atk11). Inc=11. -> Bash(i1,t0)
```

### All commands

| Command | Args | Notes |
|---------|------|-------|
| `start_run` | `character`, `seed` | Characters: Ironclad, Silent, Defect, Regent, Necrobinder |
| `select_map_node` | `col`, `row` | Choose map node |
| `play_card` | `card_index`, `target_index`? | `target_index` required when `target_type == "AnyEnemy"` |
| `end_turn` | -- | End combat turn |
| `select_card_reward` | `card_index` | Pick card reward |
| `skip_card_reward` | -- | Skip card reward |
| `choose_option` | `option_index` | Choose event/rest option |
| `leave_room` | -- | Leave room (shop, event) |
| `select_cards` | `indices` (string) | e.g. `"0"` or `"0,1,2"` |
| `select_bundle` | `bundle_index` | Choose card pack |
| `use_potion` | `potion_index`, `target_index`? | Self-potions auto-target player |
| `buy_card` / `buy_relic` / `buy_potion` | index | Shop purchases |
| `remove_card` | -- | Remove card in shop |
| `get_map` | -- | Get full map (info only) |
| `proceed` | -- | Force advance / enter next act |
| `quit` | -- | End session |

### Decision types

| Decision | Action |
|----------|--------|
| `map_select` | **get_map first!** HP<40%->Rest. HP>65%->Elite OK. REST before boss. |
| `combat_play` | 0-cost first -> Powers -> Block(inc>15) -> Damage. ALL potions at boss/elite. |
| `card_reward` | Use learning file priorities. Skip if deck>15 and card is weak. |
| `rest_site` | HP<75%->HEAL. Before boss->ALWAYS HEAL. Else SMITH. |
| `event_choice` | Best non-locked option. Avoid HP loss at <50%. |
| `shop` | Remove Strikes/Curses. Buy high-priority cards. |
| `game_over` | Record result. Stop. |
| `error` | Try `proceed` -> `leave_room` -> `end_turn`. |

### Character-specific state fields

| Character | Extra fields in `combat_play` |
|-----------|------------------------------|
| Defect | `orbs` (array), `orb_slots` |
| Regent | `stars` (int), cards have `star_cost` |
| Necrobinder | `osty` {hp, max_hp, block, alive} |

### Error handling
- Status/Curse cards (Slimed, Burn, Wound, Infection): NEVER play these.
- On error response: try `proceed` -> `leave_room` -> `end_turn`.
- See `bug.md` for known simulator bugs.

---

## After Each Game

1. **Analyze**: If loss, identify what killed you and what decisions were wrong.
2. **Update learning files** (EN and CN separately, HARD LIMIT 100 LINES each)
3. **Report bugs** to `bug.md`

## Cleanup
```bash
lsof -ti:$STS2_PORT | xargs kill 2>/dev/null
```
