# Monster Drops & Categories Reference

This document explains how monster drops and herbs work in the `aCis` (Lineage 2) source data and how they are structured in the `export_monsters/` JSON files.

---

## 1. JSON Structure Overview

Every exported monster (`normal/`, `raids/`, `bosses/`) contains a `drops` object:

```json
"drops": {
    "adena": {
        "itemId": 57,
        "min": 119,
        "max": 191,
        "chance": 0.7
    },
    "herbs": [
        {
            "category": 1,
            "items": [
                { "itemId": 8600, "min": 1, "max": 1, "chance": 0.02 },
                { "itemId": 8601, "min": 1, "max": 1, "chance": 0.008 },
                { "itemId": 8602, "min": 1, "max": 1, "chance": 0.0016 }
            ]
        }
    ],
    "groups": [
        {
            "category": 1,
            "items": [
                { "itemId": 15, "min": 1, "max": 1, "chance": 0.000106 }
            ]
        },
        {
            "category": 2,
            "items": [
                { "itemId": 1868, "min": 1, "max": 1, "chance": 0.095958 },
                { "itemId": 1873, "min": 1, "max": 1, "chance": 0.019192 }
            ]
        }
    ]
}
```

### Field Definitions
* **`itemId`:** Item template ID (e.g. `57` = Adena, `8600` = Herb of Life).
* **`min` / `max`:** Minimum and maximum quantity dropped when the item is selected.
* **`chance`:** Normalized probability (`0.0` to `1.0`), converted from the XML's `1,000,000` scale (`DropData.MAX_CHANCE = 1000000`). For example, `700000` in XML becomes `0.7` (70%), and `19192` becomes `0.019192` (1.9192%).

---

## 2. Drop Categories Explained

In `aCis_datapack/data/xml/npcs/*.xml` and `DropCategory.java`, `<category id="...">` falls into three functional types:

| XML Category ID | JSON Location | Behavior |
| :--- | :--- | :--- |
| **`-1`** | *(Excluded)* | **Spoil / Sweep:** Only obtainable via Dwarf *Spoil* + *Sweeper* skills. Excluded from this export. |
| **`0`** | `drops.adena` | **Adena:** Rolled independently on kill (`null` if the monster drops no Adena). |
| **`1+`** (`1..27`, `51..60`) | `drops.groups` | **Normal Drop Groups:** Each category rolls independently and drops **at most 1 item** from its `items` list per kill. |

### Typical Meaning of `groups` Categories
* **`category: 1`** — Typically **Equipment** (weapons, armor, jewelry).
* **`category: 2`** — Typically **Materials, Recipes, Spellbooks, Enchant Scrolls**.
* **`category: 3+` (`3..27`, `51..60`)** — Additional independent drop buckets, primarily on **Raid Bosses** and **Grand Bosses** so a single kill can roll multiple separate gear/scroll/book drops (one per category).

---

## 3. Herb Drops (`drops.herbs`)

Monsters with `<set name="dropHerbGroup" val="1"/>` (or `"2"` for Primeval Island) use `aCis_datapack/data/xml/herbs_droplist.xml`. Monsters with `dropHerbGroup="0"` have `"herbs": []`.

* **Multiple herbs per kill:** Because each herb `category` rolls independently, a single monster **can drop multiple herbs** (at most 1 per category—for example, an HP herb + an MP herb + a buff herb).
* **Category breakdown in `herbs_droplist.xml`:**
  * **Category `1` (HP Herbs):**
    * `8600` — Herb of Life (`0.02` / 2.0% in group 1; `0.04` in group 2)
    * `8601` — Greater Herb of Life (`0.008` / 0.8% in group 1; `0.016` in group 2)
    * `8602` — Superior Herb of Life (`0.0016` / 0.16% in group 1; `0.0012` in group 2)
  * **Category `2` (MP Herbs):**
    * `8603` — Herb of Mana (`0.02` in group 1; `0.03` in group 2)
    * `8604` — Greater Herb of Mana (`0.008` in group 1; `0.012` in group 2)
    * `8605` — Superior Herb of Mana (`0.0016` in group 1; `0.0024` in group 2)
  * **Category `3` (Special Herbs):**
    * `8612` — Herb of the Warrior (`0.0004`, group 1 only)
    * `8613` — Herb of the Mystic (`0.0004` in group 1; `0.0008` in group 2)
    * `8614` — Herb of Recovery (`0.0004` in group 1; `0.0008` in group 2)
  * **Categories `4–9` (Common Buff Herbs, `0.03` / 3.0% each):**
    * `8606` — Herb of Power (`cat 4`)
    * `8607` — Herb of Magic (`cat 5` in group 1; `cat 4` in group 2)
    * `8608` — Herb of Atk. Spd. (`cat 6`, group 1 only)
    * `8609` — Herb of Casting Spd. (`cat 7` in group 1; `cat 5` in group 2)
    * `8610` — Herb of Critical Attack (`cat 8`, group 1 only)
    * `8611` — Herb of Speed (`cat 9` in group 1; `cat 6` in group 2)

---

## 4. How Category Rolling Works (Two-Step Roll)

In `aCis` (`DropCategory` / `L2Attackable`), each category in `groups` and `herbs` is rolled in two steps:

1. **Category Chance Check:**
   Sum the `chance` values of all items in the category:
   $$\text{categoryChance} = \sum_{i \in \text{items}} i.\text{chance}$$
   Roll `r = Random.nextDouble()` in `[0.0, 1.0)`. If `r >= categoryChance`, **nothing drops** from this category.
2. **Weighted Item Selection:**
   If the category roll succeeds, pick **one** item from `items` weighted by its `chance` (e.g., walk through `items` accumulating `chance` until the cumulative sum exceeds a roll in `[0.0, categoryChance)`), then roll a random integer quantity in `[min, max]`.
3. **Adena (`drops.adena`):**
   If non-null, roll `Random.nextDouble() < adena.chance`; if it succeeds, drop a random quantity in `[adena.min, adena.max]`.
