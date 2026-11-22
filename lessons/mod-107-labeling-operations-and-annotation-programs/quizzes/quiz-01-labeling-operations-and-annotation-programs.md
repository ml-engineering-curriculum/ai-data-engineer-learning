# Quiz 01 — Labeling Operations, Annotation Programs, and Preference Labeling

**Module:** [mod-107 — Labeling Operations, Annotation Programs, and Preference Labeling](../README.md)
**Format:** 12 multiple-choice questions, one correct answer per question.
**Suggested time:** 25 minutes.
**Coverage:** Chapters 01–09.

These questions test whether you can *use* the module's operators — defend the labeling program as an engineering discipline (not procurement), pick the right tool for the modality, write a versioned guidelines contract and an edge-case-weighted calibration set, pick the right IAA coefficient from the task structure, write a vendor RFP + SLA with teeth, run an active-learning loop without the three Settles failure modes, judge when weak supervision is a force multiplier vs a hidden-quality loss, run a preference-labeling program with cohort-drift controls, and hand off the gold-eval SOP to `model-evaluation-engineer` — not whether you can recite chapter wording. Answer key with references is at the bottom.

---

## Q1. Why a labeling program is an engineering discipline, not procurement

A product manager proposes "just ship it to Scale and get labels back". Chapter 01 says there are *three* findings you must be able to cite, in a specific shape. Which option matches?

- **A.** It is a compliance requirement under ISO/IEC 42001 Annex A.7; no empirical justification is needed.
- **B.** **Snow, O'Connor, Jurafsky, Ng 2008** (*Cheap and Fast — But is it Good?*, EMNLP 2008) — crowdworker labels approach expert quality **only after aggregation and qualification** are engineered; hand-rolled MTurk pipelines routinely produce below-usable labels on nuanced tasks. **Ratner, De Sa, Wu, Selsam, Ré 2016** (*Data Programming*, NeurIPS 2016) — labels are a **modeled process**, not raw truth; noisy labeling signals can be combined into a trainable supervision signal if the agreement structure is modeled. **Ouyang et al. 2022** (InstructGPT, NeurIPS 2022) — the preference-labeling program is a **model-training input**, not a product survey; reward-model miscalibration from the labeling program is **not fixable by scaling the RL stage**. Together these pin the labeling program as a governed engineering operation.
- **C.** Scale AI's SOC 2 Type II attestation is sufficient evidence; the three findings are historical only.
- **D.** The MTurk pipeline Snow 2008 studied is obsolete; modern vendors do not require aggregation.

---

## Q2. Picking the labeling tool from modality

Your team is about to label 20k (prompt, response_a, response_b) triples for an RLHF reward-model training run with an eight-axis Likert rubric. The output must land in Hugging Face `datasets` format for `fine-tuning-engineer`'s DPO pipeline. Chapter 02 pins the default. Which option matches?

- **A.** **Prodigy** — the rapid-fire UI is the right choice for every text labeling task.
- **B.** **Doccano** — it is MIT-licensed and self-hosts for free; consensus can be worked around with the SDK.
- **C.** **Argilla** — preference pairs + Likert rubric is text-first with multi-question records, `rg.TaskDistribution(min_submitted=3)` is first-class, and `rg.Dataset.to_hub()` roundtrips to HF `datasets` in one line. Chapter 02 §"Tool-to-modality mapping" names Argilla as the default for preference-pair for RLHF/DPO and for Likert / rubric scoring. If the same task had image bounding boxes on the (prompt, response) context instead, the verdict would flip to Label Studio.
- **D.** **Label Studio** — its XML covers more modalities, so it is the right default for every task that involves text.

---

## Q3. The labeling-guidelines document is the contract — and it is versioned like code

An adjudication week surfaces a new edge-case decision: previously, annotators were told to pick `feedback` for a "neutral statement with no clear sentiment", but the program owner decides it should be `other` going forward. Chapter 03 pins the versioning response. Which option matches?

- **A.** Patch-bump the guidelines version. The clarification is a wording change; no re-labeling is required.
- **B.** **Minor-version bump** — this is an **edge-case decision reversal**, not a wording clarification: the resolution rule changed, so prior labels taken under the old resolution are no longer canonical. Mark affected labels as **"needs re-label"** and flag them in the output. Only a taxonomy change (adding / removing / merging labels) is a major-version bump. Every annotation in the output carries the `guideline_version` it was made under, so downstream consumers can filter. Without that lineage, the preference-pair hand-off to `fine-tuning-engineer` is already broken.
- **C.** No version change — adjudication outcomes are recorded in a separate log; the guidelines document is immutable after launch.
- **D.** Major-version bump and re-label the entire slice. Every guideline change requires a full re-run to keep the dataset coherent.

---

## Q4. The calibration set — why the composition matters

A new engineer builds a 100-item calibration set by sampling items uniformly at random from the slice and gold-labelling them. Chapter 03 pushes back on this composition. Which reply matches?

- **A.** Correct — uniform random is the only unbiased way to build a calibration set.
- **B.** **Wrong — the calibration set must be deliberately weighted toward edge cases.** Chapter 03 §"The calibration set" names roughly **40% easy / canonical examples per class, 40% edge cases from the guidelines catalogue, 20% items that were themselves contested and had to be adjudicated by the program owner**. A uniform-random set over-represents the easy centre and under-represents the ambiguity surface that annotator qualification and drift detection actually need to probe. Gold labels are produced by the program owner plus a subject-matter expert, not by annotators, and the set is **not shared with annotators ahead of time** — items must be indistinguishable from production items in the stream, or vendors who memorise them will produce inflated IAA numbers.
- **C.** Wrong — the set should be 100% edge cases; canonical examples add no signal.
- **D.** Wrong — calibration sets should be regenerated per cohort so each new annotator sees fresh items.

---

## Q5. Picking the IAA coefficient from the task structure

You are reporting IAA on a 1,500-item preference-labeling slice: a vendor pool of ~24 annotators, every item labeled by 3 annotators (but not the *same* 3 annotators across items — the pool floats), with a Likert rubric (ordinal 1–5) alongside the pairwise label, and roughly 2% of rubric responses missing because annotators skipped an axis. Chapter 04 pins the right primary coefficient. Which option matches?

- **A.** Cohen's kappa, computed pairwise over every annotator pair and averaged.
- **B.** Fleiss' kappa — three annotators per item is exactly its setting.
- **C.** **Krippendorff's alpha.** The task has **variable annotator identity across items** (not the same two annotators Cohen requires; not even the same three annotators Fleiss requires implicitly after you look at who-labeled-what), **ordinal measurement for the Likert rubric** (Fleiss is nominal-only; Cohen on ordinal data understates agreement), and **missing values** from skipped axes (neither Fleiss nor Cohen handle). Krippendorff's alpha handles all three in one coefficient, with `level_of_measurement="ordinal"` for the Likert axes and `"nominal"` for the pairwise label. Report both plus a bootstrap 95% CI and a per-class / per-annotator breakdown.
- **D.** Raw percentage agreement — it is simpler and does not require a Python library.

---

## Q6. The prevalence paradox — why a single κ hides the problem

A binary toxicity-labeling task shows **99% raw agreement** between two annotators and **κ = 0.4**. A reviewer asks whether the κ means the annotators are disagreeing badly. Chapter 04 pins the right interpretation. Which option matches?

- **A.** Yes — κ < 0.5 means the annotators are below "moderate" on the Landis-Koch scale; investigate and re-train.
- **B.** No — κ is a buggy statistic on binary tasks; report raw percentage agreement instead.
- **C.** **The pattern is the classic prevalence paradox** (Feinstein & Cicchetti 1990). On an imbalanced task where ~2% of items are toxic, the chance-agreement baseline is dominated by the "not toxic" majority and lands near 99%, so the chance-corrected `(P_obs − P_chance) / (1 − P_chance)` is small even though annotators are agreeing almost everywhere. **Report κ and the per-class F1 or confusion matrix together** — a single κ number without the per-class breakdown is a sign that the statistic is being reported, not understood. Chapter 04 is also explicit that the **Landis-Koch qualitative scale is not an operational target**; pick the threshold task-conditioned and pre-measure.
- **D.** Neither — κ is uninformative; switch to accuracy.

---

## Q7. The vendor SLA with teeth

A vendor RFP response proposes an SLA that reads "Vendor commits to maintain high-quality labelling at industry standard". Chapter 05 is explicit about what is missing. Which reply matches?

- **A.** It is acceptable — SLAs are intentionally soft so the relationship stays collaborative.
- **B.** **It is not an SLA, it is marketing.** Chapter 05 §"The quality SLA — writing it with teeth" says each SLA dimension must bind: a named **metric** (e.g. Krippendorff's α against the gold calibration set), a **hard target** (≥ 0.60 on a rolling 1,000-item window), a **measurement procedure** (who, when, from what items), and a **miss consequence** escalating from written notice to **service credit** to the **right to terminate without penalty + full refund of the last batch** on repeated misses. Service credits must be material (single-digit-percent credits are not consequences); the right to terminate on repeated misses is the one clause that most reliably drives vendor behaviour. The **arbiter is named in the contract before any dispute arises** — choosing the arbiter in the middle of a dispute is itself a dispute.
- **C.** It is acceptable if the vendor is SOC 2 Type II attested; attestations substitute for SLAs.
- **D.** It should be replaced with a single clause giving you the right to audit the vendor's pool at any time; that single clause is enough.

---

## Q8. Workforce welfare is operational, not aspirational

Your RFP is for a 10k-item multilingual **safety-category** labeling program across five languages and includes CSAM-adjacent classes. Chapter 05 pins the minimum operational clauses the welfare section must contain. Which option matches?

- **A.** A general "ethical sourcing" statement in the preamble is sufficient; welfare clauses belong in the MSA, not the labeling RFP.
- **B.** **Content-exposure disclosure** (annotators are told what categories of content they will see **before** being assigned), **hourly caps** (explicit maximum per-day / per-week exposure to harmful content categories), **on-call welfare support** (access to a mental-health professional during and after the program), **right of refusal** (annotators can decline specific content categories without penalty), and a **vendor attestation** that these policies are implemented. All five are written into the RFP and the contract. For programs that do not touch harmful content, these are still worth asking for — cheap in the baseline case, expensive to retrofit when you need them. The Perrigo 2023 *Time* reporting on OpenAI's Sama-labeled safety data is the operational reason the obligation is non-optional.
- **C.** The welfare section can be skipped if annotators are described as "contractors" rather than "employees" in the vendor's MSA.
- **D.** Welfare is `ai-risk-engineer`'s file; the labeling-ops role has no responsibility here.

---

## Q9. When active learning hurts

A new engineer runs pool-based entropy sampling from the very first label and watches the holdout accuracy curve lag the random baseline for the first 1,000 labels. They propose dropping active learning as "the Settles paper was wrong for our data". Chapter 06 names the diagnosis and the fix. Which reply matches?

- **A.** Drop AL — the Settles 2009 survey only applies to classical ML; deep models invalidate it.
- **B.** Switch to query-by-committee — any uncertainty signal from a single model is unreliable for AL.
- **C.** **The symptom is the Settles 2009 cold-start regime: with `|L| < ~50–200` examples the model is too noisy to produce useful uncertainty estimates, so AL-selected items are no better (and are sometimes worse) than random.** Chapter 06 §"When active learning hurts" names three regimes where naive AL loses to random: **cold start**, **class imbalance** (uncertainty-only queries concentrate on the majority-class boundary and starve minority classes), and **distribution shift** (AL-selected items are not IID with deployment). The three operational safeguards: **seed `L` with 100–500 random items before the first AL round**, monitor per-class counts across rounds and switch to a diversity-aware strategy (BatchBALD, Core-Set) if a class is under-represented, and keep an **IID held-out evaluation set** regardless of how `L` was constructed.
- **D.** Drop AL — random sampling is always competitive at scale.

---

## Q10. Weak supervision: force multiplier or hidden-quality loss?

A team authored 18 Snorkel labeling functions by hand, trained the label model, trained a discriminative classifier on soft labels, and reports that the weakly-supervised classifier's test accuracy is **0.74** versus the gold-only baseline's **0.76** (both bootstrapped, CIs overlap). The lead proposes shipping weak supervision anyway because "it is cheaper and the deltas are small". Chapter 07 pins the decision gate. Which option matches?

- **A.** Ship it — any cost reduction at matched-or-near-matched accuracy is a win.
- **B.** Author more LFs and re-train — more LFs always improve the label model.
- **C.** **Do not ship. Chapter 07's explicit decision gate is "train a small supervised baseline on gold-only `L_gold` and compare its test accuracy to the weakly-supervised model's test accuracy on the same test set — if the weakly-supervised model does not meaningfully beat the gold-only baseline, the weak supervision is not pulling its weight".** More labels, not more LFs, is the answer when the discriminative model does not beat the baseline. The failure is almost always one of: **strongly correlated LFs** the label model treats as independent evidence (use `LFAnalysis.lf_dependencies()` and Snorkel's extended generative model), **a class with no cheap heuristic** (systematically under-represented), or **distribution-shifted gold**. The honest `do-not-amplify` decision is a valid completion and is more valuable than a hidden-noisy 500k-row training set.
- **D.** Ship it — soft labels always generalise better than hard labels.

---

## Q11. Cohort drift and the preference-pair hand-off

Four months into a preference-labeling program, the cross-cohort Krippendorff's alpha on a fixed calibration set drops from α ≈ 0.70 to α ≈ 0.55 between the Q3 and Q4 cohorts (the vendor rotated contractors; the guidelines document also bumped from v1.3 to v1.4). `fine-tuning-engineer` asks whether to continue consuming the Q4 pairs for the DPO training run. Chapter 08 pins the response. Which option matches?

- **A.** Continue — DPO is robust to cohort drift; the loss function averages it out.
- **B.** Continue — only exclude pairs on a strict unanimous-disagreement filter.
- **C.** **Pause the hand-off and recalibrate.** Chapter 08 §"Cohort drift — the operational problem" names the threshold: when cross-cohort agreement drops materially (e.g. α delta ≥ 0.10) **pause the hand-off**. Shipping drift-affected pairs produces a reward model that "unlearns stable preferences in favour of recent-cohort preferences" (Casper et al. 2023 open problems in RLHF). Every pair in the hand-off carries a **cohort_id** so `fine-tuning-engineer` can detect drift at training time, and the SOP's "Known limits" section discloses what biases the data is known to contain. The InstructGPT paper's observation that labeler-population composition is part of the model definition (Ouyang 2022) is why this is operational, not aesthetic.
- **D.** Switch to LLM-as-judge for Q4 to eliminate human cohort drift; replace human labels with judge labels for training.

---

## Q12. The gold-eval hand-off with `model-evaluation-engineer`

A new engineer proposes that `model-evaluation-engineer` (peer, L30) owns the gold-eval-set labeling SOP end-to-end — annotator qualification, guidelines, consensus rule, IAA target, and the judge-vs-human calibration study. Chapter 09 pins the ownership split. Which reply matches?

- **A.** Correct — benchmark design includes labeling methodology; `model-evaluation-engineer` owns the whole stack.
- **B.** Wrong — labeling is procurement and should be delegated to a vendor PM; neither role owns it.
- **C.** **The ownership split in Chapter 09 §"The eight shared decisions and who owns each" is: you (AI Data Engineer) own the labeling-operations side of every decision — annotator qualification, guidelines + rubric for the gold set, consensus and adjudication rule, labeling SOP — with `model-evaluation-engineer` co-signing; `model-evaluation-engineer` owns task-space coverage, item-pool sampling, the IAA target and threshold, the statistical stopping rule, and the judge-vs-human calibration decision, with you co-signing on the ones that touch labeling methodology.** The **two shared artifacts** with joint signatures are the **gold eval-set labeling SOP** and the **gold eval-set IAA report**. The **judge-vs-human calibration study** (grounded in Zheng et al. 2023 *Judging LLM-as-a-Judge*) is joint: you produce the human gold labels under the SOP, `model-evaluation-engineer` runs the judge comparison.
- **D.** Correct — labeling ops only covers training data; evaluation labeling is out of scope.

---

## Answer key

**Q1 — B.** Chapter 01 §"The three claims you must be able to defend" pins exactly these three citations in this shape: Snow 2008 (aggregation and qualification are the levers; raw one-worker-per-item below-usable on nuanced tasks), Ratner 2016 (labels are a modeled process, not raw truth), Ouyang 2022 (preference program is a training input; reward-model miscalibration not fixable in RL). §"The labeling-ops framing in ISO terms" ties them to ISO/IEC 25012 *accuracy*, *consistency*, *credibility*, *completeness*, *traceability* and to the ISO/IEC 5259-3 annotation-program management scope. A invents a compliance-only justification; C mis-reads SOC 2 as sufficient evidence; D denies the finding's current applicability.

**Q2 — C.** Chapter 02 §"Tool-to-modality mapping" names Argilla as the default for both preference-pair for RLHF/DPO and Likert/rubric scoring, and §"A concrete tool-selection worked example" walks through this exact scenario and ends on `Argilla, self-hosted, SSO via your IdP, output roundtripped to HF datasets`. A ignores the modality fit; B mis-reads Doccano's consensus-as-workflow as first-class; D inverts Chapter 02's three principles (Argilla for HF-datasets-output tasks; Label Studio for non-text / mixed-modality; Prodigy for < 5s per-item decisions).

**Q3 — B.** Chapter 03 §"Version the guidelines like code" names exactly these three cases: minor clarification → patch bump, no re-label; **edge-case decision reversal → minor bump, mark affected labels as "needs re-label" and flag in the output**; taxonomy change → major bump, re-label the full affected slice. §"The labeling-guidelines document" names this as a lineage decision — a `mod-109` event — and warns that a pipeline that cannot answer "which guideline version produced this label" has already broken the preference-pair hand-off to `fine-tuning-engineer`. A under-states the change; C denies versioning; D over-states it.

**Q4 — B.** Chapter 03 §"The calibration set" states the composition verbatim: `40% easy / canonical examples per class, 40% edge cases from the guidelines catalogue, 20% items where the gold label was itself contested and had to be adjudicated by the program owner`. §"The calibration set — three uses in the vendor context" (Chapter 05) is explicit that the set is **not** shared with annotators ahead of time — vendors who allow memorisation produce inflated IAA numbers and real-world quality failure. Chapter 03 also names the gold-labeler role (program owner + subject-matter expert, not annotators). A inverts the composition rule; C and D invent alternatives not in the chapter.

**Q5 — C.** Chapter 04 §"Pick-the-coefficient decision tree" is explicit: **variable number of annotators per item, missing data common → Krippendorff's alpha (always)**. The task here has variable annotator identity, ordinal Likert axes, and missing values — three Krippendorff-alpha indicators simultaneously. §"Krippendorff's alpha — the general case" shows the `level_of_measurement="nominal"` vs `"ordinal"` switch for a mixed task. Report Krippendorff as the primary statistic, Fleiss as a secondary, bootstrap a 95% CI with 1,000 resamples, and always emit a per-class / per-annotator breakdown — §"Per-class breakdown — always report it". A mis-uses Cohen beyond its "two fixed annotators" setting; B mis-uses Fleiss on missing data and ordinal values; D is Chapter 04's opening rejection ("raw percentage agreement is useless").

**Q6 — C.** Chapter 04 §"When Cohen's kappa misleads — the prevalence paradox" names the symptom verbatim (raw agreement 99%, κ ≈ 0.4 on a 2%-positive toxicity task) and the cause (chance-agreement baseline is dominated by the majority class, so `(P_obs − P_chance) / (1 − P_chance)` is small). The remedy is to **report κ and the per-class F1 / confusion matrix together**; the Feinstein & Cicchetti 1990 reference is the classical write-up. §"Thresholds — what counts as 'good enough' agreement" is explicit that the Landis-Koch qualitative scale is **not** an operational target; A pulls the wrong lever by treating it as one. B invents a bug; D abandons chance-correction.

**Q7 — B.** Chapter 05 §"The quality SLA — writing it with teeth" is the whole answer: metric + target + measurement + miss-consequence per dimension, service credits that are material, right to terminate on repeated misses, and §"Escalation and arbitration — the named path" names the four-level escalation (L0 → L3) with the arbiter named in the contract before any dispute arises. A denies that SLAs are enforceable; C confuses attestation with performance; D under-specifies the response.

**Q8 — B.** Chapter 05 §"Workforce welfare — operational, not aspirational" names the five clauses verbatim (content-exposure disclosure, hourly caps, on-call welfare support, right of refusal, vendor attestation), with the Perrigo 2023 *Time* reporting on OpenAI's Sama-labeled safety data as the operational reason the obligation is not optional. The chapter is explicit that even for programs that do not touch harmful content, "these are still worth asking for — cheap in the baseline case and absent / expensive to retrofit when you need them". A treats welfare as aspirational; C mis-reads legal classification as substitutive; D mis-assigns the owner (Chapter 05 is in the AI-Data-Engineer scope; `ai-risk-engineer` co-owns the risk sign-off in Chapter 01 §"What the labeling program is **not**").

**Q9 — C.** Chapter 06 §"When active learning hurts" names the three regimes verbatim: cold start (`|L| < 50–200`), class imbalance (uncertainty on the boundary starves minority classes), distribution shift (AL-selected items not IID with deployment). The three safeguards are stated as "seed `L` with 100–500 random items", "monitor class-balance in `L` as a function of round", "keep a holdout evaluation set that is sampled IID from the deployment distribution". A denies Settles 2009's applicability; B over-fits the solution to a different failure mode; D abandons AL without checking the seed step.

**Q10 — C.** Chapter 07 §"Where weak supervision wins — and where it loses" names the decision gate verbatim: "train a small supervised baseline on gold-only `L_gold` and compare … if the weakly-supervised model does not meaningfully beat the gold-only baseline, the weak supervision is not pulling its weight — more labels, not more LFs, is the answer". §"Diagnostics every weak-supervision program should emit" lists per-LF coverage, per-LF accuracy on gold, overlap/conflict matrices, label-model-vs-majority-vote baseline, and discriminative-vs-gold-only as mandatory. The failure modes named — correlated LFs, no-cheap-heuristic class, distribution-shifted gold — are each diagnosable from the LFAnalysis summary. A ships hidden noise; B over-uses LFs; D states an untrue property of soft labels.

**Q11 — C.** Chapter 08 §"Cohort drift — the operational problem" states the threshold ("when cross-cohort agreement drops materially — e.g. α delta ≥ 0.10 — pause the hand-off and recalibrate"), the risk (Casper et al. 2023 — reward model unlearns stable preferences in favour of recent-cohort preferences), and the mitigation (**cohort_id on every pair**; cross-cohort calibration cadence; pool-stability metrics). §"The hand-off format to `fine-tuning-engineer`" shows the metadata block including `cohort_id` for exactly this reason. A ignores the drift; B is a too-weak filter; D confuses cohort drift with a labeler-type swap — Chapter 08 §"Preference labeling and judge-vs-human calibration" is explicit that LLM-as-judge is a Chapter-07-sense labeling *function*, not a ground-truth source, until judge-vs-human calibration is measured.

**Q12 — C.** Chapter 09 §"The eight shared decisions and who owns each" lays out the table explicitly: you own annotator qualification, guidelines + rubric, consensus/adjudication, labeling SOP (each co-signed by `model-evaluation-engineer`); `model-evaluation-engineer` owns task-space, item pool, IAA target/threshold, statistical stopping rule, judge-vs-human calibration decision (relevant ones co-signed by you). §"The two shared artifacts" names them — the gold eval-set labeling SOP and the gold eval-set IAA report — with joint signatures. §"The judge-vs-human calibration study" cites Zheng et al. 2023 and the joint study shape. A concedes ownership of the labeling SOP; B abandons both roles; D mis-scopes to training-only.
