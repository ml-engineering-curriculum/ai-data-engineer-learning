# Labs for mod-111-data-quality-monitoring-and-regression (Data Quality Monitoring and Regression Detection in Production)

These labs are guided practice sessions. Each is a small, self-contained hands-on exercise anchored to one chapter and *distinct* from the module's [exercises](../exercises). Pick the lab whose chapter you want to internalise before attempting the longer exercises.

| # | Title | Chapter | Duration |
|---|---|---|---|
| [01](lab-01-whylogs-profile-constraints-and-drift-score.md) | Author a whylogs Profile, Constraints, and a Reference-vs-Current Drift Score | [02](../02-whylogs-and-whylabs.md) | 60 min |
| [02](lab-02-watch-the-p-value-collapse-at-growing-n.md) | Watch the p-Value Collapse at Growing N (Pick the Effect-Size Statistic) | [05](../05-data-drift-measurement.md) | 60 min |
| [03](lab-03-author-one-regression-fixture-end-to-end.md) | Author One Regression Fixture End to End Against a Toy Pipeline Stage | [08](../08-regression-fixtures.md) | 60 min |

The labs compose loosely with the exercises: Lab 01's `whylogs`-only profile + constraints + drift-score loop is the sub-skill Exercise 02 pairs with Evidently in a side-by-side comparison on one dataset; Lab 02's p-value-collapse / bootstrap-CI discipline is the threshold-calibration sub-skill Exercise 02 then promotes into a full contract row with production-grade historical bands; Lab 03's one-fixture end-to-end is the authoring sub-skill Exercise 05 scales to a real pipeline stage and a corpus-scale minimisation pedigree. Running the three back-to-back is a tour of the module's three most load-bearing engineering surfaces — the `whylogs` monitoring loop (profile → constraints → drift), the Chapter 05 threshold discipline (effect size over p-value; bootstrap CI over point estimate), and the Chapter 08 regression-fixture contract (four required properties, each satisfied by a named artifact).
