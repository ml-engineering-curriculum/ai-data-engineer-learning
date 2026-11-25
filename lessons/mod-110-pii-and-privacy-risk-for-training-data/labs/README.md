# Labs for mod-110-pii-and-privacy-risk-for-training-data (PII Detection, Redaction, and Privacy Risk for Training Data)

These labs are guided practice sessions. Each is a small, self-contained hands-on exercise anchored to one chapter and *distinct* from the module's [exercises](../exercises). Pick the lab whose chapter you want to internalise before attempting the longer exercises.

| # | Title | Chapter | Duration |
|---|---|---|---|
| [01](lab-01-context-aware-recogniser-ab.md) | Context-Aware Recogniser A/B on a Labelled Fixture | [02](../02-detection-with-microsoft-presidio.md) | 60 min |
| [02](lab-02-five-redaction-primitives-side-by-side.md) | Five Redaction Primitives Side by Side on One Document | [05](../05-redaction-primitives-and-training-utility.md) | 60 min |
| [03](lab-03-obfuscation-recall-and-a-deobfuscation-preprocessor.md) | Obfuscation Recall and a De-Obfuscation Preprocessor | [04](../04-combining-recogniser-families-and-evaluation.md) | 60 min |

The labs compose loosely with the exercises: Lab 01's with-vs-without-context delta is the sub-skill Exercise 01 pairs with a 200-document stratified eval set and §1–§3 of the privacy-risk report; Lab 02's primitive-property matrix is the per-entity-type policy table Exercise 02 applies corpus-wide (and probes for utility delta on a 125M-parameter LM); Lab 03's de-obfuscation preprocessor is the per-source-recall mechanism Exercise 01 needs when the corpus has user-generated content. Running the three back-to-back is a tour of the module's three most load-bearing engineering surfaces — the context-aware recogniser contract, the redaction-primitive choice, and the obfuscation failure mode that aggregate recall metrics hide.
