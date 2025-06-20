# Foodables Crop System Guide

## Overview

The Foodables mod transforms agriculture with **5 unique crops** that integrate seamlessly into an expanded culinary system. Unlike vanilla farming, these crops feature right-click harvesting, diverse processing chains, and carefully balanced nutrition values that encourage sustainable farming and advanced cooking.

---

## Complete Crop Database

### 🥬 Lettuce
**Growth Time:** 8 stages (standard Minecraft crop timing)
**Nutrition:** 2 hunger, 0.6 saturation
**Primary Use:** BLT sandwiches, direct consumption

| Growth Stage | Visual Model | Harvest Method |
|--------------|-------------|----------------|
| Ages 0-1 | Stage 0 (sprouting) | Seeds only |
| Ages 2-3 | Stage 1 (small plant) | Seeds only |
| Ages 4-6 | Stage 2 (growing) | Seeds only |
| **Age 7** | **Stage 3 (mature)** | **Right-click harvest** |

**Processing Options:**
- Direct consumption (2 hunger, 0.6 saturation)
- BLT Sandwich ingredient (contributes to 10 hunger meal)

### 🍅 Tomato
**Growth Time:** 8 stages (standard Minecraft crop timing)
**Nutrition:** 2 hunger, 0.6 saturation
**Primary Use:** Juicing, sandwiches, direct consumption

**Processing Chain:**
```
Tomato → [Juicer + Glass Bottle] → Tomato Juice (3 hunger, 0.6 saturation)
Tomato → [BLT Recipe] → BLT Sandwich component
```

### 🧄 Garlic
**Growth Time:** 8 stages (standard Minecraft crop timing)
**Nutrition:** 2 hunger, 0.3 saturation
**Primary Use:** Aioli sauce production

**Advanced Processing:**
```
Garlic + Crusher + Ground Salt + Mayonnaise + Lemon Juice + Glass Bottle = Aioli
```

### 🧅 Brown Onion
**Growth Time:** 8 stages (standard Minecraft crop timing)
**Nutrition:** 2 hunger, 0.3 saturation
**Primary Use:** Cooking, frying, advanced food preparation

**Complex Processing Chain:**
```
Brown Onion → [Knife] → 2x Sliced Brown Onion
Sliced Brown Onion → [Smelting] → Cooked Onion (4 hunger, 0.5 saturation)
Cooked Onion → [Further Cooking] → Caramelized Onion
Sliced Brown Onion → [Battering + Frying] → Onion Rings
```

### 🔴 Red Onion
**Growth Time:** 8 stages (standard Minecraft crop timing)
**Nutrition:** 2 hunger, 0.6 saturation
**Primary Use:** Slicing, culinary preparation

**Processing Options:**
```
Red Onion → [Knife] → 2x Sliced Red Onion
```

---

## Seed Acquisition & Planting

### Obtaining Seeds
**Grass Breaking System:**
- **Drop Rate:** 1.5625% chance per grass block broken
- **Fortune Enhancement:** Higher-level Fortune increases seed yields
- **Available Seeds:** All 5 crop seeds drop from any grass block
- **Discovery-Based:** No natural crop generation - seeds must be found

### Planting Requirements
**Standard Farmland Setup:**
- Must be planted on tilled farmland
- Requires water source within 4 blocks
- Needs appropriate light levels (9+ for growth)
- Follows standard Minecraft crop mechanics

**Growth Mechanics:**
- **8 Growth Stages:** Ages 0-7 (like vanilla crops)
- **Random Tick Growth:** Uses Minecraft's standard growth timing
- **Bonemeal Compatible:** Accelerates growth like wheat
- **Block Properties:** No collision, transparent, breakable by hand

---

## Harvesting System

### Right-Click Harvesting Innovation
**Unique Feature:** Mature crops (age 7) can be harvested without destroying the plant

**Harvesting Process:**
1. **Mature Detection:** Crop reaches age 7 (fully grown)
2. **Right-Click Harvest:** Use empty hand to harvest
3. **Auto-Reset:** Plant automatically returns to age 0
4. **Yield Collection:** Receive crop item + seeds
5. **Continuous Farming:** Plant continues growing immediately

**Harvesting Yields:**
- **Crop Item:** 1x mature crop (lettuce, tomato, etc.)
- **Seed Yield:** 1-3 seeds (affected by Fortune enchantment)
- **Special Case:** Lettuce seeds have slightly reduced drop rate

### Traditional Breaking Method
**Immature Crops (Ages 0-6):**
- Breaking returns 1 seed only
- No crop item yield from immature plants
- Plant is destroyed completely

**Mature Crops (Age 7) - Alternative:**
- Breaking yields 1 crop item + 1-3 seeds
- Plant is destroyed (must replant)
- Fortune affects seed quantity

---

## Comprehensive Recipe Integration

### Core Food Processing Tools
**Required Equipment:**
- **Knife:** Slicing onions and other ingredients
- **Juicer:** Extracting juices from fruits and vegetables
- **Crusher:** Breaking down ingredients for sauces
- **Standard Cooking:** Smelting and crafting table recipes

### Advanced Recipe Examples

**BLT Sandwich (High-Nutrition Meal):**
```
Crafting Pattern:
   [Sliced Bread]
[Bacon][Lettuce][Tomato]
   [Sliced Bread]

Result: BLT Sandwich (10 hunger, 1.4 saturation)
```

**Tomato Juice Production:**
```
Tomato + Juicer + Glass Bottle → Tomato Juice
Nutrition: 3 hunger, 0.6 saturation
```

**Aioli Sauce (Complex Recipe):**
```
Shaped Recipe:
[Crusher][Ground Salt]
[Garlic][Mayonnaise][Lemon Juice]
      [Glass Bottle]

Result: Aioli (premium sauce ingredient)
```

**Onion Ring Preparation:**
```
Step 1: Brown Onion + Knife → 2x Sliced Brown Onion
Step 2: Sliced Brown Onion → Battered Onions (with flour/eggs)
Step 3: Battered Onions → Onion Rings (frying process)
```

---

## Nutrition & Food Chain Analysis

### Nutritional Comparison Table

| Crop Item | Raw Hunger | Raw Saturation | Processed Options | Processed Nutrition |
|-----------|------------|----------------|-------------------|-------------------|
| **Lettuce** | 2 | 0.6 | BLT Sandwich | 10 hunger, 1.4 sat |
| **Tomato** | 2 | 0.6 | Tomato Juice | 3 hunger, 0.6 sat |
| **Garlic** | 2 | 0.3 | Aioli Sauce | Premium ingredient |
| **Brown Onion** | 2 | 0.3 | Cooked Onion | 4 hunger, 0.5 sat |
| **Red Onion** | 2 | 0.6 | Sliced form | Cooking ingredient |

### Food Chain Efficiency
**Processing Benefits:**
- **Multiplication:** Onions yield 2x sliced products
- **Enhancement:** Cooking improves nutrition significantly
- **Combination:** Multiple crops create premium meals
- **Saturation Focus:** Processed foods offer better saturation ratios


---

## Troubleshooting & Common Issues

### Crop Growth Problems
**❌ Crops not growing**
- Verify farmland moisture (water within 4 blocks)
- Check light levels (minimum 9 for growth)
- Ensure random tick speed is normal (gamerule randomTickSpeed)
- Plant on properly tilled farmland only

**❌ Right-click harvesting not working**
- Crop must be fully mature (age 7)
- Use empty hand (no items)
- Ensure crop is a Foodables crop, not vanilla
- Check for mod conflicts affecting crop interaction

**❌ Low seed drop rates**
- Seeds only drop from grass blocks at 1.5625% rate
- Use Fortune enchanted tools for better yields
- Break large amounts of grass in different biomes
- Consider trading with other players in multiplayer

### Recipe Issues
**❌ Processing recipes not working**
- Verify required tools are crafted correctly
- Check recipe patterns in recipe book or JEI/REI
- Ensure all ingredients are Foodables items
- Some recipes require specific tool interactions