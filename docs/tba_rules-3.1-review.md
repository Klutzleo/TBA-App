# TBA Rules v3.1 (DRAFT): Review Notes

Review of [tba_rules-3.1.md](tba_rules-3.1.md), 2026-10-09.

Scope: the document on its own. It has **not** been compared to what the app does today. That pass comes later.

Overall: tighter than 3.0. The Ascension section is the strongest part. The voice is consistent, and the healing, tie and area-of-effect rules are much clearer. The items below are what I'd fix or decide, most important first.

## 1. Likely mistakes (fix before publishing)

1. **Summons contradict themselves.** [Line 192](tba_rules-3.1.md#L192) says a summon that heals rolls the spell die only. [Line 193](tba_rules-3.1.md#L193) says it attacks or heals with spell die + Intellect + Edge. One of them looks like a leftover.
2. **Tier 5 potion is 14, but 2d6 maxes at 12.** [Line 307](tba_rules-3.1.md#L307) says potions heal "as if you rolled the max die." Either Tier 5 is 12, or the sentence should say "a fixed amount."
3. **Tethers.** [Line 362](tba_rules-3.1.md#L362) says "A character can have 1-3 story Tethers," but [line 361](tba_rules-3.1.md#L361) says they are not chosen at creation and emerge through play. A new character has zero. "Up to 3" fits.
4. **Vehicles.**
   - [Line 463](tba_rules-3.1.md#L463) says vehicle Edge goes "up to +10 instead of +5," but characters now reach +7 through Ascension.
   - [Line 511](tba_rules-3.1.md#L511) says "Physical Edge." Edge is not per stat.
5. **Which ability gets the secondary effect?**
   - The text says the player picks one of the five ([line 111](tba_rules-3.1.md#L111)).
   - The table fixes the order: Ability 1 at level 11 through Ability 5 at level 15 ([lines 79-108](tba_rules-3.1.md#L79)).
   - Many characters will have an Ally or a Summon in slot 1 ([line 174](tba_rules-3.1.md#L174), [line 190](tba_rules-3.1.md#L190)). Those cannot take a secondary effect that must be "attack, heal, buff, or debuff."
6. **Ally Combo evolution.** This is the one you asked me to check. [Line 117](tba_rules-3.1.md#L117) says a Combo evolves when both partners have reached Ascension, but Allies stop at level 10 ([line 183](tba_rules-3.1.md#L183)), so an Ally can never qualify. It needs a sentence saying the evolution comes from the player's side only and the Ally adds nothing new.
7. **Healing wording.** "Your body can't receive any more healing" ([line 143](tba_rules-3.1.md#L143)) reads as no healing of any kind, which contradicts the next line about potions and rest. Add "from spells and techniques." That sentence could also stand in for your placeholder "fast fixes don't stack" line.
8. **Combo cancellation.** In a two-person Combo only the proposer dropping to 0 cancels it ([line 245](tba_rules-3.1.md#L245)). For a Triple Combo, "any of the three" does ([line 284](tba_rules-3.1.md#L284)). What happens in a two-person Combo if the acceptor drops to 0 before it fires?
9. **Paste leftovers.** About 30 blank rows near [line 660](tba_rules-3.1.md#L660), the review-notes block at the bottom, and the title appearing twice (line 2/3 and line 517).

## 2. Rules that are unclear (decide)

- **Defense against spells.** Attacks name Physical on both sides ([line 212](tba_rules-3.1.md#L212)). A spell attack uses IP or SP. Which stat does the defender add?
- **Secondary-effect debuffs** (like the Fear example on [line 115](tba_rules-3.1.md#L115)):
  - Automatic, or contested like a normal debuff?
  - What if the target already has a buff or debuff, since only one is allowed ([line 152](tba_rules-3.1.md#L152))? Overwrite, or blocked?
  - On an area ability, does it apply to every target?
  - "Cannot deal damage that, by itself, could trigger The Calling" ([line 114](tba_rules-3.1.md#L114)) is vague, because any damage can at low HP. Maybe secondary effects deal no damage at all.
- **Healing someone already at -10 or worse.** Does a heal stop The Calling, or does it only help after the roll? ([line 145](tba_rules-3.1.md#L145) vs [line 391](tba_rules-3.1.md#L391))
- **Environmental resistance** ([line 357](tba_rules-3.1.md#L357)). Even a huge success still takes half, and a tie gets half instead of going to the defender. It also ignores the "the difference is the damage" model used everywhere else. Intended?
- **Emptiness weight.** "SW sets the weight" ([line 187](tba_rules-3.1.md#L187)) vs Grief at -1 to -3 ([line 386](tba_rules-3.1.md#L386)). Say the same range for both.
- **"Two buffs" Combo** ([line 239](tba_rules-3.1.md#L239)) vs one buff or debuff per character ([line 152](tba_rules-3.1.md#L152)). Only works if they land on different targets. Say so.

## 3. Balance questions

I can't playtest, so these are numbers to look at, not verdicts.

- **DP shrank, but the fixed numbers did not.** From full health, the damage needed to reach The Calling is DP + 10:

  | Level | Max DP | Damage to reach The Calling | As a share of max DP |
  |---|---|---|---|
  | 1 | 8 | 18 | 225% |
  | 10 | 26 | 36 | 138% |
  | 15 | 36 | 46 | 128% |

  Low levels get a huge cushion and high levels a small one. Other fixed numbers that did not shrink with DP:
  - Tier 5 hazards max out at 16 (2d8), which can never kill a healthy level 10 (26 DP), yet they are "world-ending."
  - A Tier 6 potion heals 16, which is 62% of a level 10's max DP.
- **The Calling gets safer as you level.** Quick math for a character rolling with a stat of 3, with no BAP:

  | Level | Clean return (win by 4+) | Death |
  |---|---|---|
  | 1 | about 42% | about 8% |
  | 10 | about 62% | about 8% |
  | 15 | about 79% | about 1% |

  The SW die stops at 1d12 from level 10 while the player's Edge keeps growing. "Play it that way" ([line 413](tba_rules-3.1.md#L413)) is flavor, not a mechanic. If the stakes should stay real in Ascension, the SW roll needs to scale.
- **Vehicle DP** is "same as the PC row" ([line 660](tba_rules-3.1.md#L660)), so a level 1 battleship has 8 DP. Probably wants its own row.
- **The DP label** "8 + 2/level" reads like 10 at level 1. The table is 8 at level 1, then +2 each level.

## 4. What reads well (keep)

- Ascension: the "end of their origin, start of the legend" framing, secondary effects defined by player and SW together, and the table-event Combo evolution.
- Healing is now clear: die only, once per encounter per person, wakes you, and free after the encounter.
- The tie rule, the area-of-effect rule and the Risk vs Reward rewrite are all clearer.
- Edge and BAP now match between the prose, the Ascension table and the numbers table.
- Allies as secondary characters (level cap 10, about half DP) is a clean, consistent decision.

## 5. Next steps

1. Decide the items in section 2.
2. Fix the items in section 1.
3. Compare the final document against the app and list every disagreement.
4. Then plan the DP migration, the single source of truth for the DP table, the Triple Combo fix and Ascension for PCs and NPCs.
