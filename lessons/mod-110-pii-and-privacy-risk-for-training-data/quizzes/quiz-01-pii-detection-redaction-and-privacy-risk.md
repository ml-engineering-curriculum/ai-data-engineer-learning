# Quiz 01 — PII Detection, Redaction, and Privacy Risk for Training Data

**Module:** [mod-110 — PII Detection, Redaction, and Privacy Risk for Training Data](../README.md)
**Format:** 10 multiple-choice questions, one correct answer per question.
**Suggested time:** 25 minutes.
**Coverage:** Chapters 01–09.

These questions test whether you can *use* the module's operators — defend pipeline-side PII work against the three anchor citations, run Presidio with context-aware analysis instead of raw regex, pick a detection toolchain by where the corpus lives, calibrate thresholds for privacy (not for accuracy), pick the right redaction primitive per entity type, order the pipeline stages so dedup and scrub compound, hand off DP-SGD and attack-simulation to the correct peer role, package engineering evidence without crossing into legal opinion, and emit a privacy-risk report that counsel and the training team can actually consume — not whether you can recite chapter wording. Answer key with references is at the bottom.

---

## Q1. Why pipeline-side PII work is load-bearing

A programme lead challenges a week of pipeline work on PII scrubbing with "the model team can filter outputs; why is this on our critical path?". Chapter 01 anchors the defence on three peer-reviewed findings — in a specific shape. Which option matches?

- **A.** OWASP LLM Top 10 ML02 requires training-data sanitisation; no empirical justification is needed.
- **B.** **Carlini et al. 2020** demonstrates a black-box extraction attack on GPT-2 that recovers verbatim PII (names, emails, phone numbers) — training-data extraction is a measured phenomenon, not a theoretical worry. **Carlini et al. 2022** shows memorisation scales log-linearly with duplicate count, model parameter count, and prompt length — the pipeline controls the duplicate-count lever directly. **Kandpal et al. 2022** shows deduplication alone drops extraction-attack success rates by roughly an order of magnitude — pipeline-side controls are load-bearing on the privacy axis, not just the quality axis. Together the three pin PII scrubbing (this module) and dedup (`mod-105`) as *complementary* privacy controls that compound multiplicatively.
- **C.** GDPR Article 25 (data protection by design) is the only justification needed; empirical research is not relevant.
- **D.** DP-SGD at training time removes the need for pipeline-side scrubbing; the pipeline work is operational hygiene.

---

## Q2. Presidio context-aware analysis is not optional

A reviewer argues "just run the regex recognisers at `score_threshold=0.5` — context triggers are a nice-to-have". Chapter 02 pushes back explicitly. Which option matches?

- **A.** Correct — regex-only Presidio at a 0.5 threshold is the production recipe; the context enhancer is an optional refinement.
- **B.** Correct — raising the threshold to 0.7 is cheaper than configuring context triggers and has the same effect.
- **C.** Wrong — a pattern recogniser alone cannot distinguish a 9-digit SSN from a 9-digit invoice number. Presidio's `ContextAwareEnhancer` **boosts the score** when a trigger word (e.g. `"ssn"`, `"social security"`, `"ss#"`) appears in a configurable window around the match. **Pattern-only recognisers in production corrupt training data**: the pipeline-wide false-positive rate they produce, coupled to a destructive redaction operator from Chapter 05, destroys legitimate signal. Custom recognisers should ship with a versioned name, a conservative score, a context-trigger list, and boundary anchors (`\b…\b`) — that is the production shape of the recogniser contract, not a nice-to-have.
- **D.** Wrong — Presidio's NER engine already handles disambiguation for every entity type; context triggers only matter for `PERSON`.

---

## Q3. Picking a detection toolchain

Your corpus lives in Google Cloud Storage. The team already has a Presidio-on-CPU pipeline on a different cloud; the question is whether to port it or to use Google Cloud Sensitive Data Protection (DLP) in place. Chapter 03 gives the decision axes. Which reply matches?

- **A.** Always port Presidio — self-hosted is cheaper by definition; managed services are over-priced.
- **B.** Always use DLP — managed detectors are strictly more accurate than Presidio.
- **C.** Use scrubadub — it is the simplest option and will match DLP's recall.
- **D.** **Use DLP as the production detector when the corpus is already in GCP** — the inspection scanners run first-class against GCS / BigQuery / Datastore, the InfoType catalogue is wider than Presidio's defaults, and the de-identification and risk-analysis APIs live alongside. The honest costs: **data egress / residency** (a DPA and a regional configuration are required for regulated data), **per-call cost** at corpus scale (billed per inspected GB), **vendor coupling** (de-identification templates do not port to AWS or Azure), and a slower **custom-recogniser authoring loop** than Presidio's "edit a Python file, re-run". A common pragmatic pattern Chapter 03 names is to run Presidio as the production detector and DLP on a sampled subset as the **oracle** for the Chapter 04 eval set — avoiding full vendor coupling while still getting DLP's InfoType maintenance as ground-truth labels.

---

## Q4. Calibrating detector thresholds for privacy

A new engineer proposes tuning the Presidio `PERSON` recogniser threshold to maximise F1 on the eval set. Chapter 04 says that is the wrong objective function for a privacy control. Which option matches?

- **A.** Correct — maximum F1 is always the right objective; precision and recall are weighted equally for privacy.
- **B.** **Wrong — for a privacy control, recall is the dominant concern.** A missed PII span is a residual privacy risk (the span survives into training); an over-redacted non-PII span is a utility loss but not a privacy breach. The calibration policy is: **pick the lowest threshold at which precision stays above an acceptable floor** (e.g. ≥ 0.90), to maximise recall. The threshold table is **per-entity-type** (`PERSON` at `0.40`, `EMAIL_ADDRESS` at `0.60`, `US_SSN` at `0.30` because the context enhancer lifts true matches), committed to version control, and cited in the privacy-risk report. Chapter 04 also requires **per-source recall** (Wikipedia vs. forum text vs. news) — a detector with 95% recall on Wikipedia and 40% on forum text has 40%-recall where the risk concentrates, and the aggregate number lies.
- **C.** Wrong — precision is the dominant concern for privacy, because false positives destroy training utility.
- **D.** Correct — aggregate F1 across entity types is the single number counsel will ask for.

---

## Q5. Redaction primitives — the pretraining-corpus default

A partner team suggests format-preserving encryption (FPE) for every PII span, "so we can always decrypt later for debugging". Chapter 05 pins the trade-offs. Which reply matches?

- **A.** FPE is the right default for pretraining corpora — reversibility is always a feature.
- **B.** Hashing with HMAC-SHA256 is the right default — it is linkable without being reversible.
- **C.** Surrogate generation is the right default for every entity type — "Jane Doe" always becomes "Emma Johnson".
- **D.** **Masking is the default for pretraining-data pipelines** — a PII span is replaced with a constant placeholder (`<EMAIL>`, `<CARD>`, `<PERSON>`), there is no downstream need to recover the original, and the placeholder should be consistent across the corpus and ideally pre-declared in the tokenizer vocabulary so it is not shattered into subwords. **FPE is strictly wrong for text pretraining**: the FPE'd value is a high-entropy string that looks like the original type (the model learns nothing useful from it), and if the key is ever compromised the original PII is recoverable from the training data — a strict loss versus masking. **Hashing destroys natural-language grammar** (64-character hex strings) and is brute-forceable on small preimage spaces (phone numbers, SSNs). **Surrogate generation is right for high-signal entities like `PERSON`** (preserves grammar and name distribution, defeats verbatim extraction) when applied *consistently within a document*, but not for structured PII like cards or SSNs. ISO/IEC 20889 is the standards reference for the five-primitive vocabulary.

---

## Q6. When the right answer is to drop the document

Your detector finds 180 PII spans in a 900-token clinical incident report — the document is so dense with PII that applying mask / surrogate across every span leaves gibberish, and the surrounding context still identifies the subject. Chapter 05 and Chapter 06 give the pipeline-side answer. Which option matches?

- **A.** Redact every finding and release — the model will just learn `<PERSON>` tokens; no privacy cost.
- **B.** **Route the document to the quarantine bucket.** Some documents have a PII density above a policy threshold (e.g. finding count per 1,000 tokens > 10, or any HIPAA identifier when the corpus is not HIPAA-authorised, or an oracle-vs-production detector disagreement at high confidence). The quarantine stage sits **between PII scrub and dedup** in the pipeline. The quarantine store is tier-separated with its own access control, the quarantine manifest (doc_id, source, finding count, reason code) is a **required field** in the privacy-risk report (§7), and the release decision for any quarantined document belongs to counsel, not to the pipeline. The point: **redaction is not the only answer** — sometimes the right primitive is no primitive at all, because the document should not be in the corpus.
- **C.** Pass the document through unchanged — scrubbing it would reduce training utility.
- **D.** Hash every token and release — hashing is non-reversible, so it is safe.

---

## Q7. Where in the pipeline the detector runs

A pipeline designer draws the stages as `ingest → dedup → PII scrub → publish`. Chapter 06 fixes this ordering explicitly. Which option matches?

- **A.** The ordering is correct — dedup first is cheaper, and scrub-afterwards is equivalent.
- **B.** **The ordering is wrong — the canonical stage order is `ingest → normalise + language-id → PII scrub → quarantine gate → dedup → publish`.** Three constraints fix it: **scrub before dedup fingerprinting** (two documents that differ only by a PII span must fingerprint identically after scrub; dedup-then-scrub leaves the document duplicated once per PII value), **scrub before publish** (nothing leaves this stage with raw PII), and **scrub after language-id** (detector recall is language-dependent; language tags route to the right recogniser set). The privacy-risk report (§6) reports **both pre-dedup and post-dedup duplicate-count distributions** — the delta is the Kandpal 2022 gain quantified for your slice, and the numbers are consumed by SHA from the `mod-105` dedup report, not recomputed here.
- **C.** Dedup should run twice — once before scrub and once after — to double the privacy gain.
- **D.** Scrub should run at publish time only, on a streaming basis; batch pipelines are obsolete at corpus scale.

---

## Q8. The scope boundary with the two peer roles

An executive asks whether your team will "run DP-SGD on this corpus to satisfy the privacy threat model", and whether the same team will run extraction-attack simulations on the trained model. Chapter 07 is explicit about the division of labour. Which reply matches?

- **A.** Yes — DP-SGD and extraction-attack simulation are both pipeline concerns; one team owns everything.
- **B.** Yes to DP-SGD (we run the training loop); no to extraction-attack simulation (that belongs to red-team).
- **C.** No to both — these are GRC concerns that do not belong to engineering.
- **D.** **No to both — but each belongs to a specific peer, not nowhere.** DP-SGD (Abadi et al. 2016; Opacus / TensorFlow Privacy / JAX-privacy) is a **training-loop** mechanism that clips per-example gradients and injects calibrated noise; it modifies gradients, not data; the hyperparameters trade accuracy against (ε, δ)-DP budget. It belongs to **`fine-tuning-engineer` (peer, L30)**. Extraction-attack harnesses (Carlini-2020-style probes), canary insertion, output filters, and membership-inference evaluation are **post-training** evaluations against a trained model, and belong to **`ai-risk-engineer` (peer, L25)**. The two controls are **complementary, not duplicative** — a corpus with scrubbing-and-dedup *and* tight DP-SGD is strictly better than either alone, because scrubbing removes targets while DP-SGD bounds residual risk. Pipeline-side we hand over the scrubbed corpus, the privacy-risk report with the residual-PII table and memorisation-risk delta, the eval set (useful for seeding canaries at the detector's known blind spots), and the quarantine manifest.

---

## Q9. Lawful basis is counsel's call — but engineering owns the evidence

A product manager asks you to "confirm the corpus is GDPR-compliant" before the training release. Chapter 08 is strict about what you can and cannot say. Which reply matches?

- **A.** Reply "yes, it is GDPR-compliant" — you ran Presidio, so Article 6 is satisfied.
- **B.** Reply "no, GDPR forbids training on web-scraped data" — Article 6 has no basis that applies.
- **C.** Refuse to engage — regulatory questions are outside engineering scope entirely.
- **D.** **Reply that you do not form legal opinions, and hand over the engineering-evidence package counsel needs to form one.** The structured fields (§10 of the privacy-risk report): for **GDPR**, the proposed Art 6(1)(f) legitimate-interests basis with the data-minimisation evidence (scrub rates per entity type) and the safeguards shape (dedup, quarantine, DP-SGD handoff), the Art 9 special-category strategy (detector coverage for health / religion / political / biometric / genetic entities; quarantine as fallback), the Art 14 transparency method (public dataset card + DSR endpoint) and the Art 14(5)(b) "disproportionate effort" exception, the Art 17 erasure process, with **EDPB Opinion 28/2024** cited as the current authoritative read. For **CCPA/CPRA**, the PI/SPI category inventory, the sale-or-sharing analysis slot (counsel fills), GPC-handling evidence from the crawler (`mod-103`). For **HIPAA**, a Safe Harbor coverage table mapping each of the **18 identifiers** to a detector-recogniser (plus the "no actual knowledge" caveat) **or** an Expert Determination packet (k-anonymity / l-diversity / δ-presence output from DLP Risk Analysis APIs). The engineering fields are **machine-readable** (YAML); the legal analysis (LIA, DPIA, Expert Determination report) is a separate document referenced by SHA. Crossing the line and asserting "compliant" is practising law without a licence.

---

## Q10. The report is emitted, signed, and self-consistency-checked

A new engineer offers to hand-maintain `privacy_risk_report.yaml` after each slice build because "YAML is easy to edit and the pipeline output is messy", proposes to report an aggregate detection F1 across entity types (not per-entity, not per-source), and suggests computing residual PII only from the original detector's pre-redaction findings. Chapter 09 rejects all three moves. Which reply matches?

- **A.** All three moves are acceptable — the report is an informal summary for internal use.
- **B.** Hand-maintenance is fine; per-source disaggregation is optional; aggregate F1 is the single number counsel wants.
- **C.** **All three moves are wrong.** The report is **emitted by the pipeline**, not hand-authored: every number comes from a specific pipeline step's output; hand-authored summaries drift from reality within one re-run. **Per-entity-type and per-source disaggregation are mandatory** — aggregate metrics are usually misleading because the entity-type mix is not uniform and the recall varies sharply by source (Wikipedia-high, forum-low; the forum number is where risk concentrates). **Residual PII (§5) is measured by re-running the detector over the scrubbed slice** — the *self-consistency check*; a detector that cannot find its own leftovers has a recall problem, not just a redaction problem. The report is **Sigstore-signed** (`cosign sign-blob` with a referenced bundle), referenced by downstream consumers (dataset card, `mod-109` lineage, `fine-tuning-engineer`, `ai-risk-engineer`, counsel) by `report_id` *and* SHA, and **re-signed on every content change**. Silent edits are an integrity violation.
- **D.** All three moves are correct — the report is a template document that evolves with the slice.

---

## Answer key

**Q1 — B.** Chapter 01 §"The three claims you must be able to defend" pins exactly the three citations and the shape in which to cite them: Carlini et al. 2020 (black-box extraction attack on GPT-2; 604 confirmed memorised training examples out of 1,800 candidate generations, 33.5% aggregate TP rate; tens of "named individuals" and "contact information" strings recovered), Carlini et al. 2022 (log-linear scaling of memorisation in duplicate count, model size, prompt length), Kandpal et al. 2022 (extraction-attack success drops by roughly an order of magnitude after dedup, independently of PII-specific scrubbing). §"The pipeline's three jobs" and §"Scope boundary" tie them to pipeline-owned controls and to the hard scope boundary with DP-SGD (`fine-tuning-engineer`) and attack simulation (`ai-risk-engineer`). A, C, D each miss the three-citation framing or mis-assign the handoff.

**Q2 — C.** Chapter 02 §"Context-aware analysis — the feature that matters most" is explicit: "**Do not run pattern recognisers without context in production.** The pipeline-wide false-positive rate it produces is not merely annoying; it degrades downstream confidence and, if coupled to a destructive redaction operator (Chapter 05), corrupts training data." §"Writing a custom recogniser" names the four production disciplines (versioned name, conservative score, context triggers, boundary anchors `\b…\b`). A, B, D each deny the context-enhancer's role or substitute a mechanism that does not cover disambiguation.

**Q3 — D.** Chapter 03 §"Choosing — the decision table" assigns "Your corpus lives in GCS / BigQuery" to Google DLP as first choice and names the honest costs (data residency, per-call cost, custom-recogniser authoring loop, vendor coupling). §"Combining tools — the oracle pattern" names the Presidio-production + DLP-oracle pattern on a sampled subset as the pragmatic avoidance of full vendor coupling. A, B, C each pick one tool without the decision axes or reverse the recall / cost trade-off.

**Q4 — B.** Chapter 04 §"Threshold calibration" is explicit: "For a **privacy** control, **recall is the dominant concern**. … The policy will usually be: pick the lowest threshold at which precision stays acceptable (say ≥ 0.90), to maximise recall." §"The evaluation methodology" and §"Context dependence" require per-entity-type and per-source metrics; the "aggregate F1" anti-pattern is called out directly ("almost always misleading because the mix of entity types in your slice is not uniform"). A, C, D each pick the wrong objective or deny the disaggregation requirement.

**Q5 — D.** Chapter 05 §"The primitives" table and §"Masking — the default" pin masking as the pretraining-corpus default; §"Format-preserving encryption (FPE)" and §"Hashing" both explicitly list "pretraining data" under "When FPE/hashing is wrong" with the exact reasons (high-entropy strings carry no useful training signal; brute-forceable preimages on small spaces). §"Surrogate generation" is the right default for `PERSON` when consistent-within-document. §"The per-entity-type policy table" is the full default policy. ISO/IEC 20889 is named as the standards reference. A, B, C each pick a primitive that destroys training utility or the privacy property.

**Q6 — B.** Chapter 05 §"When the right answer is 'drop the document'" names the policy ("Any document with a PII density above a threshold (e.g., 5% of tokens or 10 findings per 1,000 tokens) is routed to a quarantine bucket"); Chapter 06 §"The quarantine bucket" wires the gate between scrub and dedup and specifies the three starting-point rules (density, any HIPAA identifier, oracle-production disagreement). Chapter 09 §7 makes the quarantine manifest a required field of the privacy-risk report. A, C, D each deny the quarantine option or propose a destructive primitive.

**Q7 — B.** Chapter 06 §"The pipeline stages, in canonical order" gives the diagram and the three ordering constraints verbatim ("Scrub before dedup fingerprinting. … Scrub before publish. … Scrub after language-id."). §"The Kandpal coordination: scrub what remains, measure what you had" is the pre-dedup / post-dedup reporting rule and the `dedup_report_sha` citation. A, C, D each invert the order or deny the pre/post requirement.

**Q8 — D.** Chapter 07 §"The handoff boundary — what we do not own" is explicit about both halves: DP-SGD (Abadi et al. 2016; Opacus / TF Privacy / JAX-privacy) belongs to `fine-tuning-engineer`; output filtering, canary insertion, and extraction-attack harnesses belong to `ai-risk-engineer`. The §"What we hand over" lists describe exactly the pipeline-side artifacts handed to each (scrubbed corpus, privacy-risk report, memorisation-risk delta, eval set, quarantine manifest, detection-policy manifest). The chapter also stresses that the controls are "complementary, not duplicative". A, B, C each mis-assign ownership.

**Q9 — D.** Chapter 08 §"Why this chapter exists — and what it is not" states the hard rule: "**It is not legal advice** … Counsel / DPO decides … You produce the engineering evidence they need to decide". §"GDPR" gives the full Article 6 / 9 / 14 / 17 / 25 / 35 vocabulary and names EDPB Opinion 28/2024 as the current authoritative read on AI-model training (plus draft Guidelines 02/2026 on Anonymisation); §"CCPA / CPRA" names PI / SPI, sale-or-sharing, GPC, Delete Act; §"HIPAA" names the two de-identification methods (Safe Harbor 18-identifiers list and Expert Determination with k-anonymity / l-diversity / δ-presence output from DLP Risk Analysis APIs). §"Routing — the common conversations" models the exact reply shape. §"The engineering-evidence package" is the eleven-section schema. A, B, C each cross the line into legal opinion or refuse the engineering evidence entirely.

**Q10 — C.** Chapter 09 §"Common mistakes" names all three moves directly: "Reporting aggregate detection metrics instead of per-entity-type", "Omitting per-source disaggregation", "Reporting residual PII only from the original detector's findings" (the re-run self-consistency check at §5 `measurement_method` is the number that matters). §"The signature step — Sigstore" prescribes `cosign sign-blob` with a referenced bundle; §"The lifecycle of the report" is explicit that "The report is re-signed when **any** of §1–§10 changes. … Silent edits of a signed document are an integrity violation." A, B, D each undercut automation, disaggregation, or signature integrity.
