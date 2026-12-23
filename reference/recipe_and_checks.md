# Recipe and checks

## Before you shop

- Use a sink, a clean protected work area and a fridge at 4 °C (40 °F) or colder. Check the fridge with a thermometer. It must fit all packs, covered portions and twelve cups. Have covers for all four groups.
- Gather a 1 g scale, clean spoons, a bowl, a tray, labels, a timer and clear food-grade cups (100 to 150 mL). Use 12 reusable or 18 single-use cups. Do not use heat, a knife or an oven.
- Get an adult’s agreement where needed. Check allergies, food restrictions, safe cleaning you can use, kitchen time and supervision. Use the desk route if you cannot arrange these, fridge space or covers. Also use it if a pack ingredient or warning matters to someone’s allergy there.
- Use thick plain yoghurt made from pasteurised milk. Check that the label says it is ready to eat. Use ready-to-eat fruit spread and plain wheat biscuits. Check usable amounts, label life and transfer losses using `recipe_amounts.csv` and `../templates/shopping_check.csv`. A 907 g yoghurt tub gives just 7 g spare. Leave enough margin or use the desk route.
- Check the fridge before shopping. Pick up yoghurt last. Use an insulated bag or cooler with cold packs if available. Go straight home and refrigerate promptly. Log the time from store chiller to checked fridge as time out, unless you verified that the pack stayed within its limit. If you cannot arrange this, use the desk route.
- Book time for setup, trials, washing, drying and cleanup. There is no deadline. If time or food runs short, stop or switch to the desk route. Restart only with enough fresh, checked portions.

## Check packs, clean and sample

Keep every real pack and label until the project ends. Compare each pack date with today. In `../templates/ingredient_record.csv`, record:
- pack ID
- exact date wording and date
- storage before and after opening
- opening time
- ingredients and declared allergens
- “may contain” warnings
- unknowns

Use-by is about safety. Best-before is about quality. Follow the earliest use-by or open-life limit. Open life is how long food keeps after opening. Follow any stricter pack or local rule. Check how opened food was stored. A dry pack may give no open life. Record this if its directions and condition support same-day use.

If a needed fact or the storage history is unclear, hold the pack. This means keep it aside and do not use it. Use a verified unopened pack or take the desk route. If a pack has no warning for an allergen, it may still contain that allergen. If a product has changed, hold it until the lead checks it and its record. Example: declare mustard seed and record “may contain egg” as a warning.

Wash your hands with soap for at least 20 seconds before work and after each interruption. Clean surfaces and tools. Keep held packs away from open food. Do the same with any spoons that touched them.

Use a clean spoon to put 6 g yoghurt into the same type of clear cup. Return the pack to the fridge at once. At 30 seconds, check for a raised edge. Log the result and times. Then discard the sample.

## Keep a cold log throughout

Log fridge readings in `../templates/cold_log.csv` at these points:
- receipt
- staging
- each group’s assembly
- each group’s finish check (out and back)
- handover

Log every time food is out of checked cold storage. Include pack use, transit, samples and trials. Use separate rows for each lot, portion, check, trial or discard.

| Situation | Action |
|---|---|
| A portion is split | Carry earlier minutes forward. Cooling resets no time. |
| A group has several perishable ingredients | Use the highest cumulative time of any ingredient. Count any shared time once. |
| Fridge above 4 °C or reading unverified | Stop. Set affected packs and cups aside in verified cold storage if available. Count time from each portion's last verified storage. Resume only with a checked fridge and food with a verified, usable history. |
| Over the 30-minute practice maximum, with food still within safety limits | Hold, then retry with a fresh checked portion or use the desk route. |
| Time out reaches two hours, one hour above 32 °C (90 °F), or a stricter label limit | Stop using the food and discard it. Discard it too if its cold history or time out is unknown. |

Example: 12 minutes out and then 4 minutes out gives 16 minutes. Time in a checked fridge adds nothing. Never warm yoghurt on the counter to test it.

## Make and score a group

Label the cups. Set out clean tools and covers before you take out cold food. Keep supplies you are not using chilled. Cover and chill each group of three separately. If you work alone, finish one group’s timed check before you start another.

1. Crush biscuit in a clean bowl with the back of a spoon.
2. Put an empty cup on the scale and set it to zero. This is called taring.
3. Use clean tools to take one group's cold portions from their packs. Close these parent packs and return them at once. Include opened fruit spread if it requires chilling. Log parent pack and portion times.
4. Spoon in 45 g yoghurt. Use a clean spoon to lower 10 g fruit spread near the centre. Do not drag it through the yoghurt. Use another clean, dry spoon to centre 5 g crumbs. Keep the spoon away from the rim. Record the topping method.
5. Weigh the filling during assembly. Record a tared reading in `net_g` and leave `empty_g` and `full_g` blank. If you weigh the cup separately, subtract empty from full. The target is 60 g. The pass range is 57 to 63 g inclusive.
6. Cover and chill the group and log the return. Ten minutes later, check from the side and above. Mark the finish promptly, without reweighing. Log when the group comes out and returns.

| Finish check | Pass |
|---|---|
| Distinct layers | Separate lines and no large streak joining two layers. |
| Centred topping | Clear space all round the crumbs, which stay off the wall. |
| Clean rim | The top edge has no fruit, crumbs or yoghurt. |

Score the first six cups. Later, score final cups 01 to 06 in the same way.
- Weight: give one point for each cup in range.
- Each finish check: give zero points for 0 to 3 passes, one for 4 or 5, and two for 6.

The maximum is 12 points. Log weight misses separately.

## Part 3: compare methods in your kitchen

Keep the supplier incident in your notes only. Do not buy or use food for it. Do not act out contamination. Clean your real work area before testing.

Change one thing only. For each method, use 9 g yoghurt, 2 g spread and 1 g crumbs in the same type of clear cup. Keep the rim or walls, spoon, portions and timing the same. Check placement at 30 seconds. If it needs longer, use the same checked fridge and log the same wait for both tests. Full groups still get a 10-minute chill. Log the time out for each test and any earlier minutes. Record both results in `../templates/method_comparison.csv`. Discard the samples.

Weigh, observe and score the cups yourself. Write your reason before you ask an AI assistant for help with terms or notes. Do not use it to decide food safety or fill in results.

## Part 4: make and hand over twelve

Empty and wash reusable cups. Then sanitise them in one of these ways:
- Use a dishwasher sanitising cycle, only if it is rated for the cups.
- Use a food-contact sanitiser. Follow its label, including any rinse.

Air-dry the cups. Ordinary household disinfectant may be unsuitable. If you cannot reuse cups safely, use 18 new food-grade single-use cups across both trays, or use the desk route.

Number the cups 01 to 12 before you start. Follow the fixed recipe and group checks, with the finishing change you chose. Keep the ingredient and cold records separate from the finish scores.

Pass the tray only if all 12 cups meet the weight and all three finish checks. The cold and ingredient records must also be complete. Mark unclear pack history “unknown”. Hold food if safety or labels are in doubt. Cover it and chill it in a checked fridge while you record. Follow the discard rules above and log what you did. You do not need to taste anything. Do not serve guests. Do not call the cups allergen-free.

Mark each record "my kitchen" or "supplied case". Keep their numbers separate. The case labels tell you nothing about your real packs.

## Sources

- [Yoghurt and fruit parfait](https://extension.umaine.edu/food-health/2024/02/05/mainely-dish-yogurt-fruit-parfait/)
- [A second parfait recipe](https://extension.umd.edu/programs/family-consumer-sciences/snap-ed/eat-smart/recipes/my-choice-parfait)
- [Best before and use-by dates](https://www.gov.uk/understanding-food-labelling/best-before-and-use-by-dates)
- [Keeping chilled groceries cold](https://www.foodsafety.gov/blog/keep-food-cool-summer-avoid-foodborne-illness)
- [Cleaning food-contact surfaces](https://webarchive-beta.loc.gov/playback-services/general/20230827193110mp_/https%3A/www.fsis.usda.gov/food-safety/safe-food-handling-and-preparation/food-safety-basics/washing-food-does-it-promote-food)
- [Four steps to food safety](https://www.foodsafety.gov/keep-food-safe/4-steps-to-food-safety)
- [Fridge thermometers](https://www.fda.gov/food/buy-store-serve-safe-food/refrigerator-thermometers-cold-facts-about-food-safety)
- [Food allergies](https://www.fda.gov/food/nutrition-food-labeling-and-critical-foods/food-allergies)
- [Allergen guidance for food businesses](https://www.gov.uk/government/publications/allergen-guidance-for-food-businesses)
