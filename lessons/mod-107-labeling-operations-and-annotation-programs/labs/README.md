# Labs for mod-107-labeling-operations-and-annotation-programs (Labeling Operations, Annotation Programs, and Preference Labeling)

These labs are guided practice sessions. Each is a small, self-contained hands-on exercise anchored to one chapter and *distinct* from the module's [exercises](../exercises). Pick the lab whose chapter you want to internalise before attempting the longer exercises.

| # | Title | Chapter | Duration |
|---|---|---|---|
| [01](lab-01-pick-the-right-agreement-coefficient.md) | Pick the Right Agreement Coefficient (Cohen / Fleiss / Krippendorff) | [04](../04-inter-annotator-agreement-kappa-and-krippendorff.md) | 60 min |
| [02](lab-02-read-the-lfanalysis-matrix.md) | Read the Snorkel `LFAnalysis` Matrix | [07](../07-weak-supervision-and-data-programming-snorkel.md) | 60 min |
| [03](lab-03-position-bias-audit-for-pairwise-preferences.md) | Position-Bias Audit for Pairwise Preference Labels | [08](../08-preference-labelling-for-rlhf-dpo-orpo.md) | 60 min |

The labs compose loosely with the exercises: Lab 01's `code/shape.py` and `code/bootstrap_ci.py` are drop-in starters for Exercise 03's `code/compute_iaa.py` and `code/bootstrap_ci.py`; Lab 02's `code/labelling_functions.py` and `code/apply_and_analyse.py` are drop-in starters for Exercise 05's `labelling_functions.py` and `apply_lfs.py`; Lab 03's `code/randomise.py` and `code/position_bias_audit.py` are drop-in starters for Exercise 06. Running the three back-to-back is a tour of the three most load-bearing engineering surfaces in the module — the coefficient-picking decision that gates a trustworthy IAA report, the `LFAnalysis` matrix that gates a trustworthy weak-supervision pipeline, and the position/length-bias audit that gates a trustworthy preference stream.
