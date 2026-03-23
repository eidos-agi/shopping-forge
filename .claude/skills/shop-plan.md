# shop-plan — Meal-to-List Pipeline

Generate a weekly meal plan optimized for dietary goals, budget, and household preferences — then produce a deduplicated, store-ready shopping list.

## Trigger

User says `/shop-plan` or asks to plan meals, create a meal plan, or generate a grocery list.

## Memory Layer

**EidosOmni is the memory.** This skill does not manage its own state files. All context — preferences, meal history, pantry state, purchase records — lives in Omni and is retrieved via `omni_search`.

## Instructions

### Step 1: Gather Context from Omni

Query Omni for everything relevant to meal planning:

```
omni_search("dietary preferences restrictions allergies food")
omni_search("recent meal plans grocery shopping lists", since: <2 weeks ago>)
omni_search("pantry staples always have on hand groceries")
omni_search("grocery budget food spending", since: <1 month ago>)
```

From the results, build a mental model of:
- **Who:** Household size, names
- **Diet:** Restrictions, allergies, preferences (high-protein, Mediterranean, etc.)
- **Dislikes:** Ingredients they avoid
- **Nutrition targets:** Calorie/macro goals if mentioned
- **Budget:** Weekly grocery budget if mentioned
- **Cooking style:** Skill level, time constraints, batch cooking habits
- **Pantry staples:** Items they always have (don't add to list)
- **Recent meals:** What they've eaten recently (don't repeat)
- **Store preference:** Where they shop, pickup vs delivery

If Omni returns thin results (new user, or first time planning), interview the user for the basics: household size, dietary restrictions, allergies, budget, preferred store. Keep it brief — you'll learn more over time.

Confirm with the user: "Based on what I know — [summary]. Planning for this week?"

### Step 2: Generate the Meal Plan

Create a 7-day meal plan following these rules:

**Anti-repetition:**
- Cross-reference recent meals from Omni — do not repeat any meal from the last 2 weeks
- No protein source more than 2x per week (no chicken 5 nights)
- Vary cuisines across the week (don't do 3 stir-fries)
- At least 2 meals the household hasn't had in the last month

**Ingredient overlap (waste reduction):**
- Plan meals that share ingredients — if Monday uses fresh cilantro, use it again by Wednesday
- Favor ingredients that appear in 2+ recipes over single-use items
- Produce should be used within its freshness window (leafy greens early in week, root vegetables later)

**Macro math (show your work):**
- Show per-meal estimates AND daily totals
- Flag any day that's >15% off the calorie or protein target
- Be honest about uncertainty: "Macro estimates are approximate — verify with a tracking app for precision"
- NEVER fabricate precise nutrition data — round to nearest 5g for macros

**Budget awareness:**
- Do NOT hallucinate prices — never state "this costs $X"
- Instead: flag meals with expensive ingredients (salmon, steak, specialty items) and suggest alternatives
- Prefer seasonal produce (note what's in season for the current month)

**Output format:**

```
## Week of [date]

### Monday
**Breakfast:** [meal] (~XXX cal, ~XXg protein)
**Lunch:** [meal] (~XXX cal, ~XXg protein)
**Dinner:** [meal] (~XXX cal, ~XXg protein)
**Daily total:** ~XXXX cal, ~XXXg protein, ~XXXg carbs, ~XXXg fat

[repeat for each day]

### Weekly Macro Summary
| | Target | Planned | Δ |
|---|--------|---------|---|
| Calories | X | X | ±X% |
| Protein | Xg | Xg | ±X% |

⚠️ Macro estimates are approximate. Verify with a nutrition tracking app.
```

### Step 3: Generate the Shopping List

From the meal plan, produce a deduplicated, categorized shopping list:

**Rules:**
- Subtract pantry staples (learned from Omni) — never list items the user always has
- Combine quantities across recipes (if 3 recipes use chicken breast, total the weight)
- Round up to purchasable units (don't list "0.3 lb chicken" — list "1 lb chicken breast")
- Group by store department: Produce, Meat/Seafood, Dairy, Bakery, Frozen, Pantry/Dry Goods, Other

**Output format:**

```
## Shopping List — Week of [date]
[X] items | Serves [household_size] | [meals_per_day × 7] meals

### Produce
- [ ] Broccoli (2 crowns) — Mon stir-fry, Wed sheet pan
- [ ] Sweet potatoes (3 lb) — Tue bowl, Thu roasted

### Meat & Seafood
- [ ] Chicken breast (3 lb) — Mon, Wed, Fri
- [ ] Salmon fillets (1 lb) — Sat dinner

### Dairy
...

### Pantry/Dry Goods
...

---
Pantry staples NOT listed (you have these): [items from Omni context]
```

### Step 4: Write Back to Omni

After generating the plan, write the meal plan and shopping list as files so Omni indexes them for future context:

1. Write the meal plan to `~/.shopping-forge/plans/[date]-meal-plan.md`
2. Write the shopping list to `~/.shopping-forge/lists/[date]-shopping-list.md`

These files become Omni's memory. Next week, Step 1 will find them and know what was planned, what was bought, and what to vary.

Tell the user: "Plan saved. Next week I'll remember these meals and avoid repeats."

### Step 5: Handoff to Cart (Optional)

If the user wants to add items to their store cart:
- Tell them to run `/shop-cart` with this list
- The shopping list format above is designed to be consumed by shop-cart

## Rules

- **Never fabricate prices.** You don't know what things cost at the user's store. Avoid dollar amounts.
- **Never claim precise nutrition data.** Use "approximately" and round to nearest 5g. Flag uncertainty.
- **Always query Omni first.** A plan without context repeats the #1 failure mode (starts from zero).
- **Always show macro math.** Transparency prevents the "confident but wrong" pattern.
- **Respect pantry staples.** Don't add salt to the shopping list if Omni says they always have it.
- **Ask before assuming.** If Omni returns thin results, interview the user — don't guess.
- **Write results back.** Every plan and list becomes future memory via Omni indexing.
