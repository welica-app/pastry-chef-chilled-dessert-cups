# Start here: the desk case

Work from the cook's records, which are fictional. Write in a notes app or on paper. Copy the headings from the CSV tables named in each step. If you started in the kitchen and then switched to this case, keep your own results separate. When you compare trays, use a supplied first-tray score with the supplied final tray.

In every part, say where your evidence comes from. Call the labels "fictional case labels". Call the first tray "the supplied record". Call the final tray "the recorded cook's tray". Copy weights, times and readings exactly. If a fact is missing, write "not recorded". For real food, use the real pack labels.

Use the scoring rules and the cold rules in `../reference/recipe_and_checks.md`. The later ZIP files contain new evidence. Save the decision named below for each ZIP file before you open it.

## Part 1: check packs and sample

Read `../reference/fictional_case_labels.csv` and `00_pack_and_sample_log.md`. Record all three pack checks in `../templates/ingredient_record.csv`. Also record:

- any hold
- the starting fridge reading
- the result of the timed yoghurt sample
- the disposal of the yoghurt sample.

## Part 2: score the first tray

Read `01_first_tray.csv` and `01_first_tray_log.md`. For each cup, subtract the empty weight from the full weight. Score all six cups in `../templates/scorecard.csv` and `../templates/score_totals.csv`. In `../templates/cold_log.csv`, record each group's fridge reading. Also record its out time, return time and 10-minute check time. Save the first score and the method. Then pick the first finish fault. If all finish checks passed, pick one check to stress-test, which means to test it harder. Keep weight misses separate from finish faults.

## Part 3: handle the incident and review tests

1. After saving your first score, open `../OPEN_AFTER_FIRST_SCORE.zip`. Compare `supplier_label.md` and `bench_log.md` with `../reference/fictional_case_labels.csv`. Separate ingredients from warnings and trace possible contact.
2. Save your hold decision and a question for the lead in `../templates/incident.csv`. Only then open `OPEN_AFTER_INITIAL_HOLD.zip` inside the first ZIP.
3. Read `lead_reply.md`. Record your action and update the fictional allergen record. Then read `02_method_tests.csv` in the same ZIP. Check that only the method changes between the trials. Compare both methods in `../templates/method_comparison.csv`. Save your choice and the repeat check before you open the final ZIP.

## Part 4: score the recorded final tray

Save your choice, then open `OPEN_AFTER_METHOD_CHOICE.zip`. Use `final_tray.csv` and `final_tray_log.md` to score all twelve cups. Compare the first six cups in both trays. Repeat the same finish check. Keep the method you chose separate from the method recorded for the cook. The results are fixed. When you explain them, say they came from what the cook did, not from your choice.

In `../templates/handover.csv`, record the batch ID, fridge readings, times and ingredient status. Hold the batch if a pack's history is unknown. Also hold it if you have any doubt about safety or labels. Keep the ingredient and cold evidence separate from the scores. Record what happened to the cups. Then give the practice decision. If you worked only from the records, use `cv_lines.md` for your CV. If you switched routes, use the CV guidance in the app.
