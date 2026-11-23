# Quiz 01 — Synthetic Data Generation at Production Scale

**Module:** [mod-108 — Synthetic Data Generation at Production Scale](../README.md)
**Format:** 12 multiple-choice questions, one correct answer per question.
**Suggested time:** 25 minutes.
**Coverage:** Chapters 01–10.

These questions test whether you can *use* the module's operators — defend the pipeline as governed engineering (not prompt engineering), author the Self-Instruct / Evol-Instruct / UltraChat recipes with their filters, run a teacher-to-student distillation behind a licence ledger, synthesise preference pairs with the position-and-length-bias controls in place, bound the Curse-of-Recursion risk with the three defence levers, pick between NeMo Curator and Data-Juicer at production scale, author a DP tabular synthesis package, and enforce the mod-106 firewall on the generator's output — not whether you can recite chapter wording. Answer key with references is at the bottom.

---

## Q1. Why synthetic generation is governed engineering, not prompt engineering

A product manager proposes "just loop `gpt-5` on itself for a month and ship the output". Chapter 01 says there are four findings you must be able to cite, in a specific shape. Which option matches?

- **A.** It is an ISO/IEC 42001 compliance requirement; no empirical justification is needed.
- **B.** **Wang et al. 2022 (Self-Instruct)** — the ROUGE-L and heuristic **filters are load-bearing**, not polish; without them the pool collapses to the generator's biased centre. **Xu et al. 2023 (Evol-Instruct / WizardLM)** — depth-and-breadth **evolution plus an elimination filter** turns a flat pool into a difficulty-stratified one. **Shumailov et al. 2024 (Curse of Recursion, Nature 631)** — training recursively on generated data causes cumulative distribution collapse; more generation accelerates it. **Rafailov et al. 2023 (DPO)** — the **pair-synthesis** operation is where the preference signal is set and cannot be recovered at training time. Together these pin synthetic generation as a governed engineering operation under ISO/IEC 25012 accuracy, completeness, consistency, credibility, confidentiality, and traceability.
- **C.** The economic case is obvious — generator compute is a fraction of SFT compute, so no further defence is needed.
- **D.** Synthetic data is purely a cost-reduction lever; the four papers are historical and do not apply to modern models.

---

## Q2. What the Self-Instruct filter stack is actually doing

A new engineer is porting the Self-Instruct recipe to a modern hosted generator and proposes dropping the ROUGE-L dedup filter because "modern models don't produce exact duplicates". Chapter 02 pushes back. Which reply matches?

- **A.** Correct — modern generators produce unique candidates; ROUGE-L is obsolete polish from the GPT-3 era.
- **B.** Correct if we raise the temperature to 1.1 or higher; temperature alone can replace the filter.
- **C.** **Wrong — the filters are what makes the recipe work.** Chapter 02 pins the paper's choice at **ROUGE-L > 0.7 against any item in the growing pool** as a dedup drop, plus heuristic filters (length, keyword blacklist for `image` / `graph` / `plot` etc., refusal patterns, duplicate-of-seed). Without them the pool collapses to near-duplicates and surface patterns the generator is biased toward, regardless of generator generation. The filters are also the cost-dominant stage — the pool-size scaling problem is why Chapter 02 recommends an embedding or MinHash-LSH prefilter and verification with exact ROUGE-L on the candidate set. The 6:2 seed-to-generated sampling ratio is a separate diversity-vs-stability lever; a `0:8` ratio (self-only) is explicitly a "collapse recipe" and the Curse-of-Recursion vector in miniature.
- **D.** Wrong — replace ROUGE-L with exact match; it is faster and catches the same cases.

---

## Q3. Evol-Instruct's elimination filter is not optional

A team is running Evol-Instruct for four rounds. They implement the five In-Depth operators and the In-Breadth operator, but skip the Elimination Evolving filter to "keep every evolution the generator produces". Chapter 03 names the result. Which option matches?

- **A.** Fine — the operators are the load-bearing piece; filters are polish.
- **B.** Fine as long as the generator is strong enough; strong generators produce usable evolutions.
- **C.** **Broken in four specific ways.** Chapter 03 §"The Elimination Evolving filter" names the four failure modes the filter catches: evolved-instruction-nearly-identical-to-seed, generator-cannot-answer, information-poor response ("Sure, I can help with that."), and operator-prompt-leakage (the generator reproduces the rewrite prompt verbatim). The modern additions — judge-model elimination, round-level dedup, length-ratio sanity — are additive to the paper's four. Without the filter the pool accumulates a mass of pseudo-evolutions that *look* harder but carry no difficulty gradient to the response side ("depth illusion", Chapter 03 §"Where Evol-Instruct breaks"), and the operator-prompt text leaks into the corpus as training examples.
- **D.** Fine for breadth evolution but not for depth; only run the filter on depth-evolved items.

---

## Q4. UltraChat's asymmetric two-generator setup

A team asks why UltraChat casts the user and assistant roles to *different* generator configurations rather than running one model on both sides. Chapter 04 pins the reason. Which option matches?

- **A.** Because the paper requires two different model families on the two sides.
- **B.** Because a single-generator setup is a licence violation; two models in the loop keeps the output derivative of neither.
- **C.** **The asymmetry is a cost-and-role lever, not a requirement.** Chapter 04 §"UltraChat is multi-generator" notes that both roles can be — and often are — the same model, but production pipelines routinely route the **user role to a cheaper or smaller model at higher temperature (0.8–1.0)** where diversity is the priority, and the **assistant role to a stronger model at lower temperature (0.5–0.7)** where correctness is the priority. The student learns to converse with a user whose voice is set by the user-generator, so the asymmetry has a training-time implication and belongs in the manifest. The **topic tree** (Sector 1) is the backbone — a two-to-three-level taxonomy pinned by SHA, expanded into ~30 meta-topics per sub-topic, with per-sub-topic quotas enforced at expansion time to prevent tree drift to the top 20% of the tree.
- **D.** Because single-generator self-chat is the Baize recipe, which has been retracted.

---

## Q5. The teacher-licence ledger is a release gate — and the opinion is not yours

A distillation run is about to start against `anthropic:claude-3-5-sonnet-20241022`. The lead engineer asks whether they can just copy the Alpaca card's licence stance as a template and proceed. Chapter 05 pins the correct response. Which option matches?

- **A.** Yes — Alpaca's non-commercial research posture is a safe default for any teacher-student distillation.
- **B.** Yes — teacher terms are standardised across providers; one template fits.
- **C.** **No. Chapter 05 §"The licence propagation question" splits the work: you **author the ledger** — teacher identity, teacher-side licence text SHA, licence-terms URL fetched **live at generation time** with the fetched-at date, counsel questions (permission to train, permission to distribute, licence propagation), student identity, intended use, downstream-restriction decision — and **counsel renders the opinion**, filling in the sign-off block. The ledger is a **release gate**: a distillation run without a signed ledger does not enter student-model training. The known reference cases (Alpaca's non-commercial release in deference to OpenAI terms, the Vicuna / ShareGPT retraction after the fact, the OpenAI and Anthropic outputs clauses on their policy pages) are **facts, not advice** — you capture, counsel renders. Do not transcribe wording from memory; terms are revised on cadence and the SHA of the fetched page is the ledger entry.
- **D.** No — an internal engineer with legal training can render the opinion in-line when counsel is unavailable.

---

## Q6. Correctness-oriented filters for distillation, not diversity-oriented

A team ports the Self-Instruct heuristic-filter stack verbatim to a distillation run and is surprised the student picks up the teacher's arithmetic errors and "style-without-substance" chain-of-thought traces. Chapter 05 names the diagnosis. Which option matches?

- **A.** Expected — distillation always transfers the teacher's errors; there is no defence.
- **B.** The fix is to drop chain-of-thought entirely and train only on final answers.
- **C.** **The filter stack is wrong for the shape of the task.** Chapter 05 §"The distillation generation loop" is explicit that distillation uses a **problem pool** (not a seed pool), **chain-of-thought as the primary artifact**, and **correctness-oriented filters** rather than the diversity-oriented filters of Self-Instruct and Evol-Instruct. The correctness stack is: **self-consistency** (sample the teacher at `temperature > 0` several times, drop problems where answers disagree — Wang 2022's self-consistency applied as a filter), **verifier filter** for problems with a programmatic check (math grader, unit tests), **judge-model score** for problems without one, **refusal filter**, and length/format sanity. The three capability-ceiling-inheritance failure modes — style imitation without substance, error-pattern inheritance, truncated-distribution (safety) inheritance — are what this stack catches. A noisy filter trains the student to be confidently wrong in the teacher's voice.
- **D.** The fix is to raise the teacher's temperature; higher-temperature teachers produce correct chains.

---

## Q7. Judge position bias and length bias

A pairwise-judge pipeline for DPO reports that 78% of chosen responses occupy the "A" slot in the judge prompt and that chosen responses average 2.1× the length of rejected. `fine-tuning-engineer` asks whether to ship the pairs. Chapter 06 pins the response. Which option matches?

- **A.** Ship — DPO is robust to position and length artifacts; the loss averages them out.
- **B.** Ship if the judge is a GPT-4-class model; stronger judges do not exhibit these biases.
- **C.** **Do not ship. Chapter 06 §"Position-bias and length-bias controls" pins both as filter steps, not post-hoc caveats.** Position bias is controlled by **running the judge twice with positions swapped and keeping only pairs where both runs agree** — the swap halves the pair count and the retained pairs are higher-signal. Length bias at a ratio above ~1.5 is a yellow flag; above 2.0 is a red flag; the mitigation is **length-matched candidate generation** (same `max_tokens` across generators) or an explicit length-controlled judge prompt. Judge-vs-reference calibration on a human-labelled sample belongs in the hand-off; below ~70% judge-human agreement means the judge is not usable. Reward-hacking of the judge ("I'd be happy to help!" openings scoring high regardless of content) is a separate failure mode that rotates judges or blends in human-labelled gold anchors.
- **D.** Ship — chosen-length is itself the preference signal in DPO.

---

## Q8. Pair construction policy and difficulty buckets

An iterative-DPO run uses the **best-of-N vs worst-of-N** pair-construction policy for every round. By round 3 the policy's win-rate has stopped moving and the difficulty-bucket report shows 82% of pairs in the widest (`gap_0.8_to_1.0`) bucket. Chapter 06 names the diagnosis and the fix. Which option matches?

- **A.** The policy has saturated; stop training.
- **B.** The judge is miscalibrated; replace it.
- **C.** **This is the difficulty-bucket collapse failure mode.** Chapter 06 §"Pair construction" lays out the policies: **best-vs-worst** is a strong clear signal (loser so bad the gradient saturates — useful only for early training), **best-vs-median** is the harder signal that teaches fine-grained preference (preferred for later-stage DPO), **adjacent-rank** pairs are the hardest for the policy to learn (rank-k vs rank-(k+1) across all k), and **threshold-based** is for imbalanced scoring. §"Difficulty stratification" tracks the chosen-rejected score-gap in buckets; a collapsed distribution (one bucket at 80%+) is a monotone signal the trainer cannot stratify. The fix is to tighten the pair-construction policy (best-vs-worst → best-vs-median or adjacent-rank for later-stage DPO) and/or adjust candidate diversity upstream — more varied generators and temperatures to re-spread the score distribution. The bucket counts are a first-class hand-off artifact for `fine-tuning-engineer`'s curriculum.
- **D.** Switch the trainer to KTO; KTO tolerates monotone signals.

---

## Q9. The Curse-of-Recursion defence — three levers, in order

A team argues that strong quality filters alone keep collapse at bay, and that a hard iteration budget is unnecessary. Chapter 07 pins the response. Which option matches?

- **A.** Correct — Shumailov's result applies only to unfiltered recursive training; filters eliminate the risk.
- **B.** Correct if the generator is Case A-certified (mod-106 Chapter 05); a certified generator does not collapse.
- **C.** **Partial at best. Chapter 07 §"Why 'just filter' is not enough" is explicit that filters select for what the judge values — they do not add back mass the generator failed to emit. Tails are lost by *omission*, not by *inclusion of bad samples*, and no filter can create tail samples the generator never produced. The defence has three levers in order of importance: (1) **anchor to real data** — define the anchor ratio `α` as the fraction of training tokens drawn from real data, where "real" is pipeline-relative (a model's output does not count as real if the model shares ancestry with your pipeline); operate at `α ≥ 0.5` for bounded risk, `α < 0.2` is collapse-vulnerable, `α = 0` is Shumailov's setup. (2) **bound iteration count** — a hard budget `k` per pipeline; a low single-digit default with any excess needing a drift-metric release gate; the paper's publication does not pin a universal safe depth and "within a small number of rounds" is the operating assumption. (3) **round-over-round drift measurement** — tail-perplexity on a held-out real-data tail, KL divergence from gen-0, qualitative tail-category review — each with a pre-committed kill-switch threshold.
- **D.** Correct — anchor ratio and iteration budget are aliases of the same lever.

---

## Q10. When the operator libraries pay off — and the "do not hand-roll" rule

A team is scoping a 2×10^6-example pipeline composing Self-Instruct, Evol-Instruct, distillation, preference-pair synthesis, and the firewall. A senior engineer proposes hand-rolling the whole thing in Python with `asyncio` to "avoid the Dask / Ray overhead". Chapter 08 pins the response. Which option matches?

- **A.** Correct — hand-rolled Python is faster to iterate on at this scale.
- **B.** Correct if Python 3.13's free-threaded mode is used; GIL-free parallelism matches Dask / Ray.
- **C.** **Wrong. Chapter 08 states the hard rule explicitly: "do not hand-roll an operator library" at this scale.** The Self-Instruct ROUGE-L prefilter scaling problem, the Evol-Instruct lineage tracking, the DPO judge throughput and retry logic, and cross-stage dedup are already solved in both **NVIDIA NeMo Curator** (Dask + RAPIDS + NIM / vLLM; Apache 2.0; Nemotron-shaped and opinionated; strong NVIDIA-GPU story) and **Alibaba Data-Juicer** (Ray; Apache 2.0; more general-purpose with first-class dedup / PII / language filtering). Pick between them on compute backend (NVIDIA-GPU → NeMo Curator; CPU-dominant or Ray → Data-Juicer) and on what the rest of your pipeline uses — the choice is sticky. The libraries pay off when you have a composed pipeline, a target count above ~10^5, mixed local-and-API generators, or a reproducibility requirement. Compose the recipes as **stages** with one schema across stages, **dedup at every stage boundary**, and a **manifest at every stage boundary**. Pin the library version and the operator version; an upgrade is a pipeline-boundary event. They do *not* pay off for ad-hoc exploration (like Exercise 05's Curse-of-Recursion ablation) or for non-LLM tabular synthesis (Chapter 09).
- **D.** Correct — Dask and Ray are overkill below 10^9 examples.

---

## Q11. Privacy-preserving tabular synthesis — DP as the formal guarantee

A team is preparing to hand off a synthetic customer-transactions table to a partner bank. The generator is trained via `gretel-synthetics` DP-GAN at `(ε = 50, δ = 10^{-6})`, utility on marginals is excellent, and the lead proposes shipping. Chapter 09 names the pushback. Which option matches?

- **A.** Ship — `(ε = 50, δ = 10^{-6})` is the industry-standard default.
- **B.** Ship if membership-inference AUC on the generator is under 0.60.
- **C.** **Do not ship without counsel review. Chapter 09 §"Differential privacy in one paragraph" and §"Column-level leakage under weak DP" are explicit that small-single-digit `ε` is loosely "stronger", low-double-digit "moderate", and larger values **progressively less meaningful in a formal sense** — and that there is **no single regulator-acceptable threshold**. `ε = 50` with a rare-value categorical column is effectively trivial protection; a column with a rare category can leak directly. The utility-vs-privacy trade-off is non-linear and task-specific; **loosening `ε` is a risk-acceptance change, not a configuration change** — it routes back through counsel and the privacy reviewer, not through the engineer alone. The utility report must deliver **all four levels** (marginal, pairwise/low-order joint, TSTR downstream-model accuracy, empirical membership-inference and attribute-inference attacks); DP applies to the *training procedure* and propagates under post-processing; `δ ≤ 1/|T|` is standard so `δ` does not permit leaking an entire record with reasonable probability. You pick the tool (SDV, Gretel, MOSTLY AI), train the generator, measure utility, measure privacy, and author the ledger; you do **not** opine on whether DP-protected data is "anonymised" for a specific jurisdiction — that is counsel's call.
- **D.** Ship — the tool output is marketed as privacy-preserving, which is sufficient for the partner hand-off.

---

## Q12. The firewall on synthetic generation — Case A vs Case B and the internal-model default

A generation run uses an earlier internal student checkpoint (`internal:llama-base-7b-sft-run4`) as the generator for distillation. The firewall config is missing a `provenance` field; the pipeline defaults to `mode: spot_check` and the run completes. Chapter 10 pins the diagnosis and the fix. Which option matches?

- **A.** Fine — internal models are trusted by default; spot-check is the right mode.
- **B.** Fine if the model was trained on your own pretrain corpus; the pretrain firewall already covered it.
- **C.** **Broken. Chapter 10 §"The two-module contract" splits the firewall into two certifications: Case A (decontaminated by construction — the generator publisher has a decontamination log against your eval manifest; treat as strong prior, run spot-check on 1% or 10k rows, whichever larger) and Case B (untrusted — no published log, or stale certification, or the generator is one of your internal models; run the full mod-106 firewall with n-gram, exact-prompt, and LLM-substring detectors, corpus-wide on benchmark-style-prompted outputs, before the synthetic corpus enters any training surface). §"Internal-model generator without a certification" is explicit: **`provenance: internal` triggers Case B unless an explicit internal decontamination log is referenced** — the firewall-config validator codifies this, and an unspecified certification defaults to Case B, not Case A. Case A over-reliance (skipping the spot-check or allowing zero-sample Case A) is a release-gate miss; a breach in Case A escalates to the publisher. Surface-tag every synthetic row with `synthetic_source`, `generator_model_id`, and `benchmark_prompt_style_flag` — the mod-106 Chapter 08 aggregator is schema-strict and missing columns fail it. A generator upgrade is a pipeline-boundary event that invalidates prior certifications.
- **D.** Fine — the pretrain-side firewall already caught any benchmark leaks in the teacher.

---

## Answer key

**Q1 — B.** Chapter 01 §"The four claims you must be able to defend" pins exactly these four citations in this shape: Wang 2022 (filters are load-bearing, ROUGE-L > 0.7 dedup against the growing pool, 175 seed tasks), Xu 2023 (depth-and-breadth operators + elimination filter produce a difficulty-stratified pool), Shumailov 2024 (recursive training on generated data collapses the distribution through learned-approximation, functional-approximation, and statistical-sampling errors), Rafailov 2023 (DPO's pair-synthesis is the operation where the preference signal is made). §"The synthetic-generation framing in ISO terms" ties them to ISO/IEC 25012 *accuracy*, *completeness*, *consistency*, *credibility*, *confidentiality*, and *traceability*, plus ISO/IEC 5259-3's synthetic-data management scope. A substitutes compliance for engineering; C under-states the governance requirement; D denies the findings' current applicability.

**Q2 — C.** Chapter 02 §"The recipe at a glance" pins ROUGE-L > 0.7 against **any** existing pool item as a dedup drop, plus the heuristic filter list (length, keyword blacklist, refusal patterns, duplicate-of-seed). §"Where Self-Instruct breaks" names pool collapse as the failure mode when filters are weakened and the 0:8 self-only sampling ratio as "a collapse recipe" — the Curse-of-Recursion vector in miniature. §"Pool-size scaling problem" is the engineering follow-through on why ROUGE-L is the cost-dominant stage and why you prefilter with embeddings or MinHash LSH and verify exact ROUGE-L on the candidate set. A and B deny the finding; D replaces ROUGE-L with exact match, which Chapter 02 §"The ROUGE-L dedup filter" explicitly rejects for short imperative sentences.

**Q3 — C.** Chapter 03 §"The Elimination Evolving filter" names the four paper failure modes verbatim (nearly-identical-to-seed, cannot-answer, information-poor, operator-prompt-leak) and the modern additions (judge-model elimination, round-level dedup, length-ratio sanity). §"Where Evol-Instruct breaks" names the depth-illusion failure mode — evolved instructions that *look* harder but whose responses are indistinguishable from seed responses — and prescribes a response-side judge-model score as the fix. §"Operator-prompt leakage" is the specific failure where the generator reproduces the rewrite prompt verbatim. A, B, D all deny the filter's load-bearing role.

**Q4 — C.** Chapter 04 §"UltraChat is multi-generator" names the asymmetry as a cost-and-role lever: user-role generator cheaper / higher-temperature (0.8–1.0) for diversity, assistant-role generator stronger / lower-temperature (0.5–0.7) for correctness, with the student learning a conversation style set by the user-generator. §"Sector 1 — the topic tree" pins the tree as a two-to-three-level taxonomy hashed into the manifest, with ~30 meta-topics per sub-topic. §"Topic-tree drift" prescribes per-sub-topic quotas at expansion to prevent coverage drift to the top 20% of the tree. A and D invent constraints not in the chapter; B conflates roles with licence posture.

**Q5 — C.** Chapter 05 §"The licence propagation question" splits the work explicitly: you capture the facts in the ledger (teacher identity, licence-terms URL fetched **live** with the fetched-at date and SHA, licence-terms-version-if-stated, counsel questions in three families — permission to train, permission to distribute, licence propagation — student identity, intended use), and counsel renders the opinion in the sign-off block. §"Known reference cases (facts, not legal advice)" names Alpaca's non-commercial release, the Vicuna / ShareGPT retraction, and the OpenAI and Anthropic outputs clauses as **facts** the ledger should cite — not opinions to copy. The ledger is a **release gate**; a run without a signed ledger does not enter student training. A and B copy a stance that was case-specific; D steps outside the engineer's scope.

**Q6 — C.** Chapter 05 §"The distillation generation loop" names the three differences from Self-Instruct explicitly: a **problem pool**, **chain-of-thought as the primary artifact**, and **correctness-oriented filters** — self-consistency (Wang 2022's self-consistency, arXiv 2203.11171, applied as a filter), verifier filter for problems with a programmatic check, judge-model score otherwise, refusal filter, length/format sanity. §"The capability-ceiling inheritance problem" names the three failure modes — style imitation without substance, error-pattern inheritance, truncated-distribution inheritance — and assigns the filter stack the responsibility to catch them. §"Verifier gaming" is the specific failure where the final answer passes the verifier but the chain-of-thought is wrong; the fix is a judge-model score on the reasoning, not just the answer. A, B, D each abandon or invert part of the recipe.

**Q7 — C.** Chapter 06 §"Position-bias and length-bias controls" pins both as filter steps. Position swap → score each pair twice with positions swapped, keep only pairs where both runs agree, accept the halved pair count in exchange for higher-signal pairs. Length ratio above ~1.5 is a yellow flag; above 2.0 is red; mitigation is length-matched candidate generation (same `max_tokens` across generators) or length-controlled judge prompting; the bias is stubborn, so expect residual effect. §"Judge-vs-reference calibration" sets a ~70% human-agreement floor below which the judge is not usable. §"Reward hacking of the judge" is the separate stylistic-pattern failure mode caught by rotating judges and blending human-labelled gold anchors. A and D deny the biases; B invents a strength-exemption that is not in the chapter.

**Q8 — C.** Chapter 06 §"Pair construction" lays out the four policies (best-vs-worst, best-vs-median, adjacent-rank, threshold-based). §"Difficulty stratification" tracks the chosen-rejected score gap in buckets. §"Difficulty bucket collapse" names the failure mode when all pairs land in one or two buckets, and prescribes adjusting candidate diversity upstream (more varied generators / temperatures) plus tightening the pair-construction policy toward best-vs-median or adjacent-rank. §"The hand-off contract with `fine-tuning-engineer`" names the bucket counts as a first-class hand-off artifact for the training curriculum. A, B, D replace the correct diagnosis with a different failure mode or a format switch that does not address the saturated gradient.

**Q9 — C.** Chapter 07 §"Why 'just filter' is not enough" names the partial truth of the "filter defends against collapse" claim — filters select for what the judge values but do not create tail samples the generator never produced. §"The defence has three levers" names them in order of importance: anchor-to-real-data (anchor ratio `α`, pipeline-relative definition of "real"), bound-iteration-count (hard budget `k`), and round-over-round drift measurement (tail perplexity, KL from gen-0, qualitative tail review). §"The anchor ratio" names the operating bands (`α ≥ 0.5` bounded, `α < 0.2` collapse-vulnerable, `α = 0` is Shumailov's setup). §"Why 2–3 is the usual cap" is explicit that the paper and the replication literature do not pin a universal safe depth — "within a small number of rounds" is the operating assumption; pin the bound in the manifest and justify from your own drift data. A, B, D each erase one of the three levers.

**Q10 — C.** Chapter 08 states the hard rule at the top: do not hand-roll an operator library at this scale. §"The two libraries" names NVIDIA NeMo Curator (Dask + RAPIDS + NIM / vLLM; Apache 2.0) and Alibaba Data-Juicer (Ray; Apache 2.0). §"How to pick between the two" names the heuristic: NVIDIA-GPU cluster → NeMo Curator; CPU-dominant or Ray-native → Data-Juicer; otherwise pick whichever the rest of the pipeline is in. §"Composing the Chapters 02–06 recipes" names the three composition rules — one schema across stages, dedup at every stage boundary, manifest at every stage boundary. §"When the libraries pay off" names the thresholds (>10^5, composed pipeline, mixed generators, reproducibility). §"Operator-version silent drift" pins that library and operator versions are manifest entries and upgrades are pipeline-boundary events. A, B, D deny the engineering case for the libraries.

**Q11 — C.** Chapter 09 §"Differential privacy in one paragraph" is explicit that **there is no single regulator-acceptable threshold** for `ε` and that very high `ε` values are "progressively less meaningful in a formal sense". §"Column-level leakage under weak DP" names `ε = 50` at tight `δ` as effectively trivial protection, especially with a rare-value categorical column. §"The utility-vs-privacy curve" pins step (4) — loosening `ε` is a risk-acceptance change that routes back to counsel, not an engineering tweak. §"The utility report" names the four levels (marginal / pairwise / TSTR / membership-inference and attribute-inference audits). §"Scope, not legal opinion" explicitly places the "is this anonymised for a specific jurisdiction" question on counsel. §"Implicit non-DP baseline" is the separate warning that a "privacy-preserving" marketing label without an `(ε, δ)` composition analysis is not DP. A invents an industry-standard threshold; B conflates an empirical attack result with the formal guarantee; D treats marketing as sufficient evidence.

**Q12 — C.** Chapter 10 §"The two-module contract" lays out Case A (decontaminated by construction, spot-check on 1% minimum 10k rows) and Case B (untrusted, full firewall with n-gram + exact-prompt + LLM-substring detectors, corpus-wide on benchmark-style-prompted outputs). §"Internal-model generator without a certification" is explicit that `provenance: internal` triggers Case B unless an explicit internal decontamination log is referenced — the firewall-config validator codifies this, and an unspecified certification defaults to Case B, not Case A. §"Case-A over-reliance" names the related failure mode of skipping or zero-sampling the spot-check. §"Missing surface tags" pins `synthetic_source`, `generator_model_id`, and `benchmark_prompt_style_flag` as required parquet columns for the mod-106 Chapter 08 aggregator. §"Firewall drift across generator upgrades" pins generator upgrades as pipeline-boundary events that invalidate prior certifications. A and B rely on an unverified prior; D ignores that the pretrain-side firewall does not see synthetic output.
