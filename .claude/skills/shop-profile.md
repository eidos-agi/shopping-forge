# shop-profile — Shopping Memory System

Build and maintain a persistent shopper profile that remembers preferences, purchase history, pantry state, and household patterns. This is the memory layer that all other shopping skills read from.

## Trigger

User says `/shop-profile` or mentions their food preferences, dietary needs, what they bought, what they're out of, what they liked or didn't like.

**Also triggers implicitly** — any shopping conversation should check for and update the profile. This isn't just a setup step; it's a living document.

## The Profile File

Lives at `.shopping-forge/profile.yaml` in the project directory. Committed to git so it persists across sessions, machines, and agents.

## Instructions

### On First Use: Interview

If `.shopping-forge/profile.yaml` doesn't exist, ask these questions conversationally — not as a form:

1. "Who's eating? How many people, any kids?"
2. "Any dietary restrictions or allergies?"
3. "What do you like to eat? What cuisines, what proteins, what's comfort food for you?"
4. "What do you hate? What should I never suggest?"
5. "Any nutrition goals? Calories, protein, macros — or just eat well?"
6. "What's your weekly grocery budget, roughly?"
7. "Where do you shop? Kroger, HEB, Walmart, Instacart?"
8. "Pickup or delivery?"
9. "What's always in your kitchen? The staples you never need to buy."
10. "How much do you like to cook? Quick meals or projects?"

Generate the profile from the answers. Don't make the user fill out YAML.

### On Every Shopping Conversation: Update

**After generating a meal plan** (`/shop-plan`):
- Append meals to `history.recent_meals` (keep 4 weeks)
- Note any user feedback: "that chicken recipe was great" → add to `preferences.liked_recipes`
- Note rejections: "I didn't like the lentil soup" → add to `preferences.disliked_recipes`

**After building a cart** (`/shop-cart`):
- Log what was purchased to `history.purchases`
- Update `pantry.have` with items bought
- Track spending to `history.weekly_spend`

**During any conversation:**
- "I'm out of eggs" → remove from `pantry.have`, add to `pantry.need`
- "We loved that salmon recipe" → add to `preferences.liked_recipes`
- "Stop suggesting tofu" → add to `dietary.disliked_ingredients`
- "My partner is doing keto now" → update `dietary.preferences`
- "Budget is tighter this month, let's do $100" → update `budget.weekly_target`

### Profile Schema

```yaml
# .shopping-forge/profile.yaml
# This file is your shopping memory. It grows over time.

household:
  size: 2
  members:
    - name: Daniel
      notes: ""
    - name: Partner
      notes: ""

dietary:
  restrictions: []            # hard constraints: [gluten-free, dairy-free]
  preferences: [high-protein]  # soft preferences: [Mediterranean, low-carb]
  allergies: []                # safety-critical: [peanuts, shellfish]
  disliked_ingredients:        # never suggest these
    - cilantro
    - liver

nutrition:
  calories_per_day: 2200
  protein_target_g: 150
  carb_target_g: null
  fat_target_g: null
  show_macro_math: true

budget:
  weekly_target: 150
  priority: balanced           # budget-first | nutrition-first | balanced

cooking:
  skill_level: intermediate
  max_prep_minutes: 45
  batch_cook_day: Sunday
  meals_per_day: 3
  snacks: true

store:
  preferred: kroger
  zip_code: "76104"
  fulfillment: pickup
  location_id: null            # set by shop-cart after first use

pantry:
  staples:                     # always in kitchen, never add to list
    - salt
    - pepper
    - olive oil
    - garlic
    - onions
    - butter
    - eggs
    - rice
  have: []                     # currently in kitchen (updated conversationally)
  need: []                     # known to be out of (auto-added to next list)

preferences:
  liked_recipes: []            # recipes that were hits
  disliked_recipes: []         # recipes that missed
  favorite_meals: []           # "make this again" — prioritized in planning
  go_to_brands: []             # preferred brands: [{item: "yogurt", brand: "Fage"}]
  seasonal_favorites: {}       # {summer: [grilled chicken, watermelon], winter: [soup, chili]}

history:
  recent_meals: []             # last 4 weeks of meals (anti-repetition)
  purchases: []                # last 4 weeks: [{date, store, items, total}]
  weekly_spend: []             # [{week: "2026-W12", total: 142.50}]
```

### How Other Skills Use This

**shop-plan reads:**
- `dietary.*` — constraints for meal generation
- `nutrition.*` — macro targets
- `cooking.*` — prep time limits, skill level
- `pantry.staples` — subtract from shopping list
- `pantry.need` — auto-include in shopping list
- `pantry.have` — factor into "cook from what you have" plans
- `preferences.liked_recipes` — prioritize favorites
- `preferences.disliked_recipes` — never repeat
- `history.recent_meals` — anti-repetition (4-week window)

**shop-cart reads:**
- `store.*` — which MCP server, location, fulfillment mode
- `preferences.go_to_brands` — prefer specific brands in product search
- `pantry.need` — ensure these get added

**shop-store reads:**
- `store.*` — recommend integration based on preferred store

### Conversational Updates

The profile should feel like talking to someone who knows you, not filling out a database. Examples:

**User:** "We're doing Whole30 this month"
**Agent:** Updates `dietary.restrictions: [whole30]`, notes it's temporary. "Got it — Whole30 through [end of month]. I'll plan around that. Want me to clear it automatically after?"

**User:** "That was too much food last week"
**Agent:** "I'll reduce portions. Want me to drop to 1800 cal/day or just trim dinner sizes?" Updates after confirmation.

**User:** "We always buy Fage yogurt"
**Agent:** Adds `{item: yogurt, brand: Fage}` to `preferences.go_to_brands`. "Noted — I'll search for Fage specifically when yogurt's on the list."

**User:** "I bought stuff at Costco this weekend — chicken, rice, frozen veggies"
**Agent:** Adds to `pantry.have`. "Updated your pantry. I'll plan around the chicken and rice this week."

### The Pantry Problem

Research shows pantry tracking always degrades because maintaining a separate inventory is a chore. Our approach:

1. **Never ask for a full inventory.** Only track what the user mentions.
2. **Update as a side effect.** When they buy groceries, pantry updates. When they say "I'm out of X", it updates.
3. **Staples are permanent.** The staples list is things they always replenish — it never empties.
4. **Have/need are ephemeral.** They're hints, not a ledger. It's okay if they're incomplete.
5. **Decay gracefully.** If `pantry.have` hasn't been updated in 2+ weeks, treat it as stale and don't rely on it.

## Rules

- **Never create the profile silently.** Always interview the user first.
- **Never overwrite without confirming.** If a dietary restriction changes, confirm: "Removing gluten-free — is that right?"
- **Keep it human.** Update conversationally, not transactionally.
- **Git-friendly.** The YAML file is designed to be diffable and committable.
- **Privacy-conscious.** No health data beyond what's needed for meal planning. No PII beyond first names.
- **This file IS the memory.** If it's not in profile.yaml, the agent doesn't know it. No silent state.
