# Elemental Damage & Defense — Gracia-Style Technical Reference

This document covers the **Gracia / Gracia Final** elemental attribute system (weapons, armor, skills, and formulas), how it contrasts with the **Interlude (`aCis`)** code currently in this repository, and the **explicit gaps** where external retail data or custom design decisions are required.

---

## 1. The Six Elements & Opposing Pairs

Attributes are organized into three mutually exclusive opposing pairs:

| Element | Opposing Element | `aCis` Skill ID |
| :--- | :--- | :---: |
| **Fire** | Water | `2` |
| **Water** | Fire | `3` |
| **Wind** | Earth | `1` |
| **Earth** | Wind | `4` |
| **Holy** (Divine) | Dark | `5` |
| **Dark** (Unholy) | Holy | `6` |

*(Note: `aCis` uses `1=Wind, 2=Fire, 3=Water, 4=Earth, 5=Holy, 6=Dark`, whereas some Gracia/H5 L2J forks number them `0..5` with Fire/Water first. Always normalize by element name in JSON/Dart.)*

---

## 2. Weapon & Armor Attribute Rules (Gracia Final+)

### Weapons
* **Slots:** A weapon can hold **1** attack attribute at a time.
* **Caps:**
  * **Attribute Stones:** `0` → `150`
  * **Attribute Crystals:** `150` → `300` (Gracia Final cap)

### Armor
* **Slots (Gracia Final+):** Each main armor piece (Helmet, Upper/Chest, Lower/Legs, Gloves, Boots; shields/cloaks/shirts excluded) can hold up to **3 different** attributes, provided no two opposing elements are on the same piece. *(In earlier Gracia Part 1/2, each piece held only 1 attribute.)*
* **Caps per piece:**
  * **Attribute Stones:** `0` → `60`
  * **Attribute Crystals:** `60` → `120`
* **Opposing-Element Rule:** Slotting an element stone/crystal into armor grants **resistance against its opposing element** (e.g., Water stones on armor increase **Fire resistance**).
* **Total Resistance:** The defender's resistance for a given element is the **sum** across all equipped armor pieces + passive/active buffs (e.g., *Resist Fire*, *Elemental Protection*, *Song of Elemental*) + innate monster passives.

---

## 3. Skill & Weapon Element Interaction

In Gracia-style combat, an attack's effective `(element, attackValue)` is determined as follows:

1. **Elemental Skill (`skill.element != none`):**
   * Uses the **skill's** element.
   * **Matching weapon element:** If the equipped weapon has the *same* element as the skill, `attackValue = weaponAttr + skill.elementPower + buffAttr`.
   * **Mismatched weapon element:** If the weapon has a *different* element (or none), the weapon's attribute is **ignored** (`attackValue = skill.elementPower + buffAttr`).
2. **Non-Elemental Skill (`skill.element == none`) & Auto-Attacks:**
   * Inherits the equipped weapon's attribute (`attackValue = weaponAttr + buffAttr`).
3. **Buff / Debuff / Monster Stats:**
   * Active buffs/passives (e.g., *Seed of Fire*, *Holy Weapon*, *Dance of Fire*) add to the corresponding element's attack or resistance pool.

---

## 4. Damage Multiplier Formulas

The core input is the attribute differential:
$$\text{diff} = \text{attackerAttr} - \text{defenderRes}$$

### Approach A: Proportional Ratio Formula (Common L2J / Private Server Implementation)
Many L2J-based servers use a direct ratio:
$$\text{Multiplier} = \frac{100 + \text{attackerAttr}}{100 + \text{defenderRes}}$$

* `150` attack vs. `0` res → `250 / 100 = 2.50x`
* `150` attack vs. `60` res → `250 / 160 = 1.5625x`
* `150` attack vs. `150` res → `250 / 250 = 1.00x` (neutralized)
* `300` attack vs. `120` res → `400 / 220 ≈ 1.82x`

### Approach B: Retail Gracia Final / High Five Capped Curve
Retail servers do **not** allow a `300 vs 0` attack to deal `4.0x` damage. Instead, they use a **stepped/non-linear curve** on `diff = attackerAttr - defenderRes` with hard caps:
* **Positive `diff`:** Scales up through thresholds and caps around **`1.20x`–`1.25x`** (High Five) or **`1.40x`–`1.70x`** (earlier Gracia patches) depending on chronicle sub-patch and PvP vs. PvE.
* **Negative `diff` (`defenderRes > attackerAttr`):** Reduces elemental bonus back toward `1.0x` (or slightly below `1.0x` in some builds for elemental skills).

*(For comparison, your current `aCis` Interlude codebase in `Formulas.java` uses neither of these—it uses `1 + ((atk/10 - res)/100)` for elemental magic skills and `sum(max(0, atk - atk * res/100))` flat damage for physical attacks.)*

---

## 5. Known Gaps & Decisions Needed for Implementation

> [!WARNING]
> The following items are **not** present in this repository (`aCis` Interlude) and vary across Gracia/High Five server packs, so you will need to choose or supply them when porting to Dart:

1. **Exact Retail Gracia Breakpoint Table:**
   * Public sources conflict between the simple `(100 + atk) / (100 + res)` ratio formula (which can produce extreme `2.5x–4.0x` spikes) and retail-like capped curves (which cap around `+20%` to `+70%` depending on Gracia Part 2 vs. Gracia Final vs. High Five). You should pick **one** curve explicitly (a capped piecewise/linear curve is generally much safer for game balance than `4.0x`).
2. **Missing `elementPower` in `aCis` Skill XMLs:**
   * `L2Skill.java` in this repo only has `element` (`-1`, `1..6`) and **no `elementPower` field**. All skills in `skills_json/` currently have `elementPower: 0`. If you want Gracia-style `skill.elementPower` (typically `20` on player elemental skills), you will need to populate it.
3. **Missing Weapon/Armor Attribute Metadata in `aCis` Item XMLs:**
   * Items in `aCis_datapack/data/xml/items/` have no attribute stone/crystal slots or caps. You will need to add `element` / `elementValue` (or `resistances`) to your Dart item models if you want equippable gear attributes.
4. **Elemental Debuff Interaction:**
   * In `aCis`, `calcSkillVulnerability()` applies `Math.sqrt(calcElemental(attacker, target, skill))` to elemental debuff land rates. In Gracia-style systems, elemental attribute usually scales **damage** only (not debuff land rate) unless you intentionally keep that `aCis` rule.
5. **Dagger `BLOW` Skills:**
   * In `aCis`, `calcBlowDamage` does **not** call `calcElemental` at all. Decide whether you want Gracia behavior (non-elemental `BLOW` skills inherit weapon attribute) or `aCis` behavior (blows ignore elements).
