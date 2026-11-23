# Labs for mod-108-synthetic-data-generation-at-production-scale (Synthetic Data Generation at Production Scale)

These labs are guided practice sessions. Each is a small, self-contained hands-on exercise anchored to one chapter and *distinct* from the module's [exercises](../exercises). Pick the lab whose chapter you want to internalise before attempting the longer exercises.

| # | Title | Chapter | Duration |
|---|---|---|---|
| [01](lab-01-rouge-l-dedup-threshold-sweep.md) | Sweep the Self-Instruct ROUGE-L Dedup Threshold | [02](../02-self-instruct-seed-pool-to-corpus.md) | 60 min |
| [02](lab-02-judge-position-bias-audit.md) | Audit a Pairwise Judge for Position Bias and Length Bias | [06](../06-preference-pair-synthesis-for-dpo-orpo-kto.md) | 60 min |
| [03](lab-03-curse-of-recursion-mini-ablation.md) | Curse-of-Recursion Mini-Ablation on a 1-D Gaussian | [07](../07-curse-of-recursion-and-model-collapse-defence.md) | 45 min |

The labs compose loosely with the exercises: Lab 01's chosen τ is the `filters.rouge_l_threshold` setting Exercise 01 expects in its `self_instruct_config.yaml`; Lab 02's `bias_report.md` is the judge-calibration shape Exercise 04 asks for before its DPO hand-off; Lab 03's three-diagnostic + two-kill-switch demo is the controlled baseline Exercise 05's text-scale ablation extends. Running the three back-to-back is a tour of the module's three most load-bearing engineering surfaces — the dedup threshold, the judge-bias audit, and the recursion-anchor defence.
