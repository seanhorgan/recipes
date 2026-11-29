---
name: plan-week
description: Plan a week of family dinners in the Kleyman-Horgan recipes repo. Picks dinners that fit the family's diet and variety rules, writes the weekly plan file with a Sunday Prep checklist and a consolidated shopping list, and validates it. Use when asked to plan meals, dinners, or the menu for a week.
---

# Plan a week of dinners

You're planning weeknight dinners for a family of four (2 adults, 2 growing 11-year-olds). They shop on Instacart on
Sunday morning, prep on Sunday evening, and cook in 15–30 minutes each weeknight. The result is one markdown file,
`YYYY/Month/YYYY-MM-DD.md`, that the family's app and other agents read.

## 1. Confirm the request

Use these defaults unless the person said otherwise. Ask only about things that would change the plan.

| Question | Default |
|---|---|
| Which week? | The next Monday (the context below names it and its file path). |
| Which nights? | Monday–Friday. A night off is fine: "Friday: Pizza night". |
| Who cooks each night? | Leave it out if you weren't told. |
| Special requests? | None, e.g. "use up the salmon", "one new recipe", "kids want tacos". |

## 2. Get the context

Always read [`reference/planning.md`](../../reference/planning.md), which has the family's rules. Then get the recipe
list with last-cooked dates, using the first option that works for you:

1. **You can run commands (Node 22.18+):** `cd app && npm ci && npm run plan -- context`
2. **You can fetch web pages:** https://seanhorgan.github.io/recipes/agent-context.md. It's regenerated on every
   push to `main`; the "Generated" line gives its date.
3. **You can only read repo files:** read the header of each file in `recipes/`, and the last 4 plan files in the
   `YYYY/Month/` folders. A recipe's "last cooked" date is the latest plan that lists it. Recipes don't store it.

## 3. Choose the dinners

**Must:**
- Gluten-free: `gluten_free: yes`, or `swap` with the gluten-free swap applied.
- No red meat or pork, and no mushrooms (Will dislikes them).
- `weeknight_minutes` of 30 or less.
- Nothing cooked in the last 4 weeks (marked `⚠ recent` in the context).
- No key ingredient twice in the week, and no dish style (`tags`) twice (see "Meal Variety" in `planning.md`).
- No fish or shellfish on two nights in a row.
- No seafood, meat, or poultry from last week's plan (for example, shrimp two weeks running).

**Should:**
- A protein mix of about 2 fish/shellfish, 2 plant, and at most 1 poultry or egg. Poultry is fine occasionally;
  fish is preferred.
- Seafood early in the week (Monday–Wednesday), since the groceries arrive on Sunday.
- At least one favorite (★★★★ or more), and at most one or two recipes the family hasn't had before.
- A total Sunday prep (the sum of `prep_minutes`) of about 2 hours or less.
- Enough protein for the kids. If a dinner is light, add a note under that day, e.g. `Kid boost: side of edamame.`

**Review the picks before you propose them.** The family has caught these mistakes before, so check each one yourself:
- Read last week's plan, including its notes. A dinner that was skipped (say, the salmon on a night they ate out)
  is a good candidate to bring back, and last week's proteins are the ones to avoid.
- Read every dinner's full ingredient list. Two dinners on the same base, like red lentil soup and red lentil pasta,
  count as a repeat even when the checker doesn't flag them. Where a recipe offers a choice ("red lentil or chickpea
  pasta"), pick the option that avoids the overlap and say so in a note.
- Apply the family's cooking rules to each recipe as written: bake fish rather than pan-searing it (`planning.md`), and
  add a note under the day when a recipe's steps say otherwise.
- When the person asks for something specific (simpler dinners, less prep), favor the recipes that best fit it.
  Count prep shared between dinners only once, such as one batch of brown rice for two nights.

**The recipes that are left can't make a good week?** For example, when the favorites are all recent, or the rules
leave only one fish dinner. Don't settle for a weak plan. Suggest one or two new recipes that fit the rules (a dinner the
family is likely to enjoy, kept simple), say why, and add the ones they want with the
[add-recipe skill](../add-recipe/SKILL.md).

**A dish that isn't in the repo yet?** Add it first with the [add-recipe skill](../add-recipe/SKILL.md), then plan it.
Don't change existing recipes while planning unless you're asked to.

## 4. Write the plan

**If you can run commands:**
```sh
cd app
npm run plan -- new 2026-10-05 mon=lemon-dill-salmon-asparagus:Ali tue=red-lentil-coconut-dal "fri=Pizza night"
```
- Each `day=<slug>` uses the recipe's file name without `.md`; `:Name` sets the cook.
- The command writes the plan with its Sunday Prep checklist and shopping list, then prints a variety check and any
  problems.
- If there are variety warnings, swap dinners and run it again with `--force`.
- `new` rewrites the whole file, so notes you added under the days are lost. To change a dinner in a plan that already
  has notes, edit its heading and run `fill` instead.
- After editing a plan by hand, run `npm run plan -- fill 2026-10-05` to rebuild the two lists. Checked items stay checked.

**If you can only edit files:** copy [`reference/templates/plan.md`](../../reference/templates/plan.md) and follow
[`reference/schema.md`](../../reference/schema.md):
- Name the file for the week's Monday, in that Monday's month folder, e.g. `2026/October/2026-10-05.md`.
- One heading per night: `## Monday: [Recipe Title](../../recipes/<slug>.md)`, with `Cook: Name` under it if known.
- `## Sunday Prep`: each recipe's `## Sunday Prep` steps as `- [ ] <step> (<Recipe Title>)`, in dinner order.
  Steps that are the same apart from wording like a trailing "Refrigerate." (for example "Cook the brown rice") go on
  one line naming every recipe; the validator warns about duplicates. Add
  `- [ ] Make the <Sauce>: <its ingredient lines, separated by "; "> (for <Recipe>)` for each linked sauce.
- `## Shopping List`: follow [`reference/shopping.md`](../../reference/shopping.md). Include linked sauces' ingredients
  and merge duplicates, adding up the quantities. Group under `### Aisle` headings in the aisle order of
  [`reference/ingredients.md`](../../reference/ingredients.md), and use its "Buy as" text. End with a
  `### Pantry Staples` group listing the week's staples as checklist items (not bought; for checking at home).

## 5. Validate

- **If you can run commands:** `cd app && npm run validate` must report 0 errors.
- **Otherwise:** the "Validate recipes" GitHub Action runs on every push. Check its result, and fix anything it reports.

## 6. Commit and report back

- Commit with the message `Plan week of <Month D, YYYY>`. Commit to `main` unless you were asked to open a pull request.
- The app shows the plan about a minute later at `https://seanhorgan.github.io/recipes/#/plans/<YYYY-MM-DD>`.
- Reply with a short summary:
  - Each night's dinner, protein, and weeknight time.
  - The total Sunday prep time.
  - Any variety trade-offs you made.
  - Anything the family needs to decide.
  - The link to the plan.

## Don't
- Invent ratings, or write cook dates into recipes (the plans are the record).
- Remove or rewrite past weeks' plans.
- Put secrets or tokens in any file. The repo is public.
