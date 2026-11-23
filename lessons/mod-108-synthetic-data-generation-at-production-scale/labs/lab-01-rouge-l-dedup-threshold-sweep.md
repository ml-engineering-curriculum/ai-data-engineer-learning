# Lab 01 — Sweep the Self-Instruct ROUGE-L Dedup Threshold

**Estimated duration:** 60 minutes
**Chapter dependency:** [Chapter 02 — Self-Instruct: seed pool to corpus](../02-self-instruct-seed-pool-to-corpus.md). §"The ROUGE-L dedup filter" and §"Pool-size scaling problem" are the operating surfaces.
**Relationship to the exercises:** [Exercise 01](../exercises/exercise-01-self-instruct-generation-with-diversity-filter.md) runs the full Self-Instruct loop against a live generator for 2,000–5,000 pairs with the full filter stack wired up. This lab is the *dedup-threshold sub-skill in isolation*: build a controlled candidate pool where the near-duplicate structure is known, sweep the ROUGE-L threshold over Chapter 02's four operating bands (below 0.5, 0.5–0.7, 0.7–0.85, above 0.85), and read the pool-size vs near-duplicate-retention curves against the chapter's `0.7` default. You stop before any generator is called — that is Exercise 01's scope.

## Objective

By the end of this lab you will have:

1. A `make_pool.py` that produces 300 instruction candidates with a *known* near-duplicate structure — 60 seeds, each seed spawning 4 paraphrased variants at target ROUGE-L bands of ~0.55, ~0.70, ~0.82, ~0.95 against the seed.
2. A `sweep.py` that runs the paper's sequential-admission filter at thresholds `τ ∈ {0.5, 0.6, 0.7, 0.8, 0.85, 0.95}` and records, per `τ`: pool size at completion, accept-rate per paraphrase band, mean pairwise ROUGE-L of the accepted pool.
3. A `prefilter_scaling.py` that adds the embedding-prefilter-top-50 mitigation from Chapter 02 §"Pool-size scaling problem", measures the wall-clock saving vs the exact `O(N)` scan on a 300-item pool, and reports the recall of the prefilter against the exact admission decision.
4. A `threshold_choice.md` that records your chosen `τ` for the pool, the four accept-rate numbers that justify it, and the Chapter 02 sentence it illustrates — specifically the "below 0.5 lets through many near-duplicates", "0.5–0.7 is where most teams operate", "0.7–0.85 is aggressive", "above 0.85 is effectively lexical-match only" band shape.

The point: Chapter 02's one-sentence operating guidance on ROUGE-L is the engineering core of the filter stack; the four bands set the pool's near-duplicate posture. This lab makes the four bands concrete on a pool whose Jaccard / ROUGE-L structure is controlled, so you can read the thresholds against the chapter's claim and justify the one you pick in the Exercise 01 manifest.

## Prerequisites

- Python 3.11+ with `rouge-score`, `sentence-transformers`, `numpy`, `pandas`, `pyarrow`, `matplotlib`. No GPU, no API key.
- Chapter 02 read. You can recite that ROUGE-L is longest-common-subsequence-based and generalises better than BLEU-N on short imperative sentences, and that the paper's default `τ = 0.7` drops any candidate whose ROUGE-L exceeds `τ` against *any* existing pool item.
- No external corpus required; this lab synthesises its own 300-item pool with target-ROUGE-L paraphrases via a deterministic word-substitution recipe.

## Step 1 — Scratch directory and dependencies

```bash
mkdir -p lab01-rouge-sweep/{code,data,results}
cd lab01-rouge-sweep

python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

pip install 'rouge-score>=0.1.2' 'sentence-transformers>=2.7' 'numpy>=1.26' 'pandas>=2.2' 'pyarrow>=16' 'matplotlib>=3.8'
pip freeze | grep -iE '^(rouge-score|sentence-transformers|numpy|pandas|pyarrow|matplotlib)=' > results/pip_versions.txt
```

**Checkpoint:** `results/pip_versions.txt` pins concrete versions for all six packages. The `sentence-transformers` first-use download of `all-MiniLM-L6-v2` happens on first run of Step 4 — allow 5–10 minutes.

## Step 2 — Build a candidate pool with a known near-duplicate structure

The lab needs 60 **seed instructions** and, per seed, four paraphrased variants targeted at four ROUGE-L bands. Chapter 02 says ROUGE-L is longest-common-subsequence; a controlled way to produce a target ROUGE-L is deterministic word-substitution with a known swap rate (fewer swaps → higher ROUGE-L; more swaps → lower ROUGE-L).

```python
# code/make_pool.py
import pandas as pd
from rouge_score import rouge_scorer

RNG_SEED = 2026

SEEDS = [
    "Summarise the following paragraph in one sentence.",
    "Translate the following English sentence into French.",
    "Write a Python function that returns the n-th Fibonacci number.",
    "Explain how a database index speeds up a SELECT query.",
    "Given the following list, return the items sorted in descending order.",
    "Classify the sentiment of the following review as positive or negative.",
    "Rewrite the following sentence in the passive voice.",
    "Compute the area of a rectangle given its length and width.",
    "Extract all email addresses from the following text.",
    "Convert the following JSON object into a YAML document.",
    "List the dependencies declared in the following requirements file.",
    "Describe the difference between a list and a tuple in Python.",
    "Write a SQL query that returns the top ten customers by total revenue.",
    "Generate a REST endpoint path that returns a user's billing history.",
    "Describe the behaviour of the modulo operator on negative integers.",
    "Produce a JSON schema for a shipping address with five required fields.",
    "Explain the difference between parallelism and concurrency.",
    "Compute the sum of all even numbers between one and one hundred.",
    "Compare the behaviour of INNER JOIN and LEFT JOIN in standard SQL.",
    "Write a regular expression that matches an ISO-8601 date.",
    "Explain what a container image is and how it differs from a running container.",
    "Describe the three phases of a two-phase commit protocol.",
    "Produce a glossary entry for the term 'eventual consistency'.",
    "Compute the Levenshtein distance between the strings 'kitten' and 'sitting'.",
    "Describe the differences between TCP and UDP transport.",
    "Write a function that returns the longest palindromic substring of its input.",
    "Explain the role of a load balancer in a three-tier web application.",
    "Describe the operation of a hash map lookup in average and worst case.",
    "Produce a markdown table listing the first ten prime numbers.",
    "Write a YAML manifest that declares a single container pod.",
    "Convert the following SQL query into an equivalent query using a subquery.",
    "Describe how a merge sort splits and recombines its input.",
    "Explain the purpose of the HTTP If-None-Match request header.",
    "Produce a short changelog entry for a bug fix in the login flow.",
    "Describe how garbage collection handles cyclic references.",
    "Write a bash command that finds all files larger than one megabyte.",
    "Explain the difference between symmetric and asymmetric encryption.",
    "Compute the intersection of two sorted integer arrays in linear time.",
    "Produce a step-by-step plan for recovering a corrupted git repository.",
    "Describe the three main phases of the HTTPS handshake.",
    "Write a function that flattens a nested list of integers one level deep.",
    "Explain what a reverse proxy is and give one deployment reason to use one.",
    "Produce a JSON response body for a successful user registration event.",
    "Describe the operation of a priority queue backed by a binary heap.",
    "Write a SQL statement that creates an index on the 'email' column.",
    "Explain the difference between a race condition and a deadlock.",
    "Describe the operation of the Kubernetes rolling-update strategy.",
    "Produce a Python decorator that caches a function's return value.",
    "Describe the three components of a public-key certificate.",
    "Write a function that returns the mode of a list of integers.",
    "Explain what back-pressure means in a streaming pipeline.",
    "Produce a short post-mortem template with four required sections.",
    "Describe how DNS resolution falls back from UDP to TCP for large responses.",
    "Write a regex that matches a hex colour code with three or six digits.",
    "Explain the difference between a semaphore and a mutex.",
    "Compute the total number of unique paths in an m-by-n grid without diagonals.",
    "Describe the operation of a Bloom filter and its false-positive behaviour.",
    "Write a Python function that detects whether a string is a valid URL.",
    "Explain the four levels of SQL transaction isolation defined by the standard.",
    "Produce a configuration snippet that enables TLS 1.3 only in an Nginx server block.",
]

# Deterministic word-swap table for paraphrasing. A paraphrase with `swap_rate=0.1`
# swaps roughly 10% of words in-order against the first matching entry below.
SYNONYMS = {
    "summarise": "condense", "summary": "digest", "paragraph": "passage",
    "following": "given", "sentence": "statement", "translate": "render",
    "english": "English", "french": "French", "python": "Python",
    "function": "routine", "return": "produce", "returns": "produces",
    "n-th": "k-th", "fibonacci": "Fibonacci", "number": "value",
    "explain": "describe", "describe": "explain", "database": "DB",
    "index": "index structure", "speeds": "accelerates", "up": "the",
    "select": "retrieval", "query": "lookup", "given": "with",
    "list": "sequence", "items": "elements", "sorted": "ordered",
    "descending": "decreasing", "order": "arrangement", "classify": "label",
    "sentiment": "polarity", "review": "comment", "positive": "favourable",
    "negative": "unfavourable", "rewrite": "re-express", "passive": "passive-voice",
    "voice": "form", "compute": "calculate", "area": "size",
    "rectangle": "quadrilateral", "length": "longer side", "width": "shorter side",
    "extract": "pull out", "email": "e-mail", "addresses": "handles",
    "text": "document", "convert": "transform", "json": "JSON",
    "object": "payload", "yaml": "YAML", "document": "manifest",
    "dependencies": "requirements", "declared": "listed", "requirements": "manifest",
    "file": "record", "difference": "distinction", "between": "among",
    "tuple": "fixed sequence", "sql": "SQL", "top": "leading",
    "ten": "10", "customers": "accounts", "total": "aggregate",
    "revenue": "sales", "generate": "produce", "rest": "REST",
    "endpoint": "route", "path": "URL", "user's": "account's",
    "billing": "invoice", "history": "log", "modulo": "remainder",
    "operator": "primitive", "on": "for", "integers": "integer values",
    "produce": "emit", "schema": "contract", "shipping": "delivery",
    "address": "destination", "five": "5", "required": "mandatory",
    "fields": "entries", "parallelism": "parallel execution", "concurrency": "concurrent execution",
    "sum": "total", "all": "each", "even": "even-valued",
    "numbers": "values", "one": "1", "hundred": "100",
    "compare": "contrast", "inner": "INNER", "join": "JOIN",
    "left": "LEFT", "standard": "ANSI", "write": "author",
    "regular": "regex", "expression": "pattern", "matches": "accepts",
    "iso-8601": "ISO-8601", "date": "timestamp", "container": "container unit",
    "image": "artifact", "running": "live", "three": "3",
    "phases": "steps", "two-phase": "2PC", "commit": "commit sequence",
    "protocol": "scheme", "glossary": "lookup", "entry": "record",
    "term": "phrase", "eventual": "eventual-only", "consistency": "coherence",
    "levenshtein": "Levenshtein", "distance": "edit distance", "strings": "literals",
    "tcp": "TCP", "udp": "UDP", "transport": "transport layer",
    "longest": "longest-length", "palindromic": "palindrome", "substring": "substring",
    "input": "argument", "role": "purpose", "load": "traffic",
    "balancer": "distributor", "three-tier": "3-tier", "web": "HTTP",
    "application": "service", "hash": "dict", "map": "lookup",
    "lookup": "query", "average": "amortised", "worst": "pathological",
    "case": "situation", "markdown": "MD", "table": "grid",
    "first": "earliest", "prime": "prime-valued", "manifest": "spec",
    "declares": "defines", "single": "lone", "pod": "workload",
    "equivalent": "equivalent form", "subquery": "nested query", "merge": "merging",
    "sort": "sorting", "splits": "divides", "recombines": "merges",
    "purpose": "role", "http": "HTTP", "if-none-match": "conditional request",
    "request": "incoming", "header": "field", "short": "brief",
    "changelog": "release note", "bug": "defect", "fix": "correction",
    "login": "sign-in", "flow": "sequence", "garbage": "memory",
    "collection": "reclamation", "handles": "deals with", "cyclic": "self-referential",
    "references": "pointers", "bash": "shell", "command": "pipeline",
    "finds": "locates", "files": "documents", "larger": "greater",
    "megabyte": "MB", "symmetric": "shared-key", "asymmetric": "public-key",
    "encryption": "ciphering", "intersection": "common elements", "sorted": "ordered",
    "arrays": "lists", "linear": "O(n)", "time": "complexity",
    "step-by-step": "step-wise", "plan": "procedure", "recovering": "restoring",
    "corrupted": "damaged", "git": "Git", "repository": "repo",
    "handshake": "negotiation", "flattens": "levels", "nested": "recursive",
    "deep": "level", "reverse": "reverse-direction", "proxy": "gateway",
    "deployment": "deployment-time", "reason": "justification", "response": "reply",
    "body": "content", "successful": "accepted", "registration": "signup",
    "event": "notification", "priority": "ordered", "queue": "buffer",
    "backed": "implemented", "by": "with", "binary": "binary-tree",
    "heap": "heap structure", "statement": "command", "creates": "declares",
    "column": "field", "race": "data race", "condition": "race scenario",
    "deadlock": "mutual-wait deadlock", "kubernetes": "K8s", "rolling-update": "rolling",
    "strategy": "policy", "decorator": "wrapper", "caches": "memoises",
    "value": "output", "public-key": "asymmetric-key", "certificate": "certificate chain",
    "mode": "most-frequent value", "back-pressure": "backpressure", "means": "represents",
    "streaming": "stream-processing", "pipeline": "data pipeline", "post-mortem": "retrospective",
    "template": "layout", "four": "4", "sections": "headings",
    "dns": "DNS", "resolution": "lookup", "falls": "transitions",
    "back": "fall-back", "large": "oversize", "responses": "replies",
    "regex": "pattern", "hex": "hexadecimal", "colour": "color",
    "code": "value", "digits": "characters", "semaphore": "counting semaphore",
    "mutex": "mutual-exclusion lock", "unique": "distinct", "paths": "routes",
    "m-by-n": "MxN", "grid": "lattice", "without": "excluding",
    "diagonals": "diagonal moves", "bloom": "Bloom", "filter": "test",
    "false-positive": "false positive", "behaviour": "characteristic", "detects": "determines",
    "string": "value", "valid": "well-formed", "url": "URL",
    "levels": "tiers", "transaction": "txn", "isolation": "isolation level",
    "defined": "specified", "configuration": "config", "snippet": "excerpt",
    "enables": "activates", "tls": "TLS", "only": "exclusively",
    "nginx": "Nginx", "server": "virtual", "block": "section",
}

SCORER = rouge_scorer.RougeScorer(["rougeL"], use_stemmer=False)

def paraphrase(text: str, swap_rate: float, salt: int) -> str:
    """Deterministic paraphrase: swap a fraction of words against the SYNONYMS
    table. `salt` picks which words are chosen so the four variants of a seed
    are distinct."""
    rng_state = (hash(text) ^ (salt * 0x9E3779B1)) & 0xFFFFFFFF
    out = []
    for i, token in enumerate(text.split()):
        rng_state = (rng_state * 1103515245 + 12345) & 0x7FFFFFFF
        want_swap = (rng_state / 0x7FFFFFFF) < swap_rate
        key = token.lower().strip(".,:;!?'\"")
        if want_swap and key in SYNONYMS:
            # Preserve trailing punctuation.
            tail = ""
            if token and token[-1] in ".,:;!?":
                tail = token[-1]
            out.append(SYNONYMS[key] + tail)
        else:
            out.append(token)
    return " ".join(out)

def target_bands() -> list[tuple[str, float]]:
    """Each paraphrase 'band' has a target swap rate that lands ROUGE-L roughly
    in the named operating window. The numbers are empirical for this synonym
    table and the seed set above."""
    return [
        ("~0.95 (near-exact)", 0.05),
        ("~0.82 (aggressive)", 0.20),
        ("~0.70 (paper default)", 0.40),
        ("~0.55 (loose)", 0.70),
    ]

def rouge_l(a: str, b: str) -> float:
    return SCORER.score(a, b)["rougeL"].fmeasure

def build_pool() -> pd.DataFrame:
    rows = []
    for seed_id, seed in enumerate(SEEDS):
        rows.append({
            "pool_item_id": f"s{seed_id:03d}",
            "seed_id": f"s{seed_id:03d}",
            "band_name": "seed",
            "target_swap_rate": 0.0,
            "text": seed,
            "rouge_l_vs_seed": 1.0,
        })
        for band_ix, (band_name, swap_rate) in enumerate(target_bands()):
            para = paraphrase(seed, swap_rate=swap_rate, salt=band_ix + 1)
            rows.append({
                "pool_item_id": f"s{seed_id:03d}-b{band_ix}",
                "seed_id": f"s{seed_id:03d}",
                "band_name": band_name,
                "target_swap_rate": swap_rate,
                "text": para,
                "rouge_l_vs_seed": rouge_l(seed, para),
            })
    return pd.DataFrame(rows)

if __name__ == "__main__":
    df = build_pool()
    df.to_parquet("data/pool.parquet", index=False)
    print(f"pool rows: {len(df)}  seeds: {df['seed_id'].nunique()}")
    print(df.groupby("band_name")["rouge_l_vs_seed"].describe()[["count", "mean", "min", "max"]])
```

Run it:

```bash
python code/make_pool.py | tee results/pool_build_stdout.txt
```

Expected output pattern (exact ROUGE-L band means depend on word-swap luck but the bucketing is stable):

```
pool rows: 300  seeds: 60
                       count  mean   min   max
band_name
seed                    60.0  1.00  1.00  1.00
~0.55 (loose)           60.0  0.55  0.40  0.72
~0.70 (paper default)   60.0  0.70  0.55  0.85
~0.82 (aggressive)      60.0  0.83  0.72  0.92
~0.95 (near-exact)      60.0  0.95  0.90  0.98
```

**Checkpoint:** `data/pool.parquet` has 300 rows (60 seeds + 4 × 60 paraphrases), `rouge_l_vs_seed` means across the four non-seed bands are near 0.55 / 0.70 / 0.82 / 0.95. If a band's mean is more than 0.05 off target, raise or lower the band's `swap_rate` in `target_bands()` and re-run — Chapter 02 §"The ROUGE-L dedup filter" names 0.5 / 0.7 / 0.85 as the operating-window edges, so the bands should straddle them.

## Step 3 — Sweep the admission threshold

Chapter 02's filter is sequential: admit the first seed; for each subsequent candidate, drop if its ROUGE-L against **any** admitted item exceeds `τ`. This is the exact-O(N) scan Chapter 02 §"Pool-size scaling problem" talks about. Implement it, then sweep `τ`.

```python
# code/sweep.py
import pandas as pd
from rouge_score import rouge_scorer

SCORER = rouge_scorer.RougeScorer(["rougeL"], use_stemmer=False)
THRESHOLDS = [0.5, 0.6, 0.7, 0.8, 0.85, 0.95]

def admit_sequential(texts: list[str], tau: float) -> list[bool]:
    admitted_texts: list[str] = []
    verdicts: list[bool] = []
    for t in texts:
        # Candidate drops if its ROUGE-L against ANY admitted item exceeds tau.
        drop = False
        for u in admitted_texts:
            if SCORER.score(u, t)["rougeL"].fmeasure > tau:
                drop = True
                break
        if drop:
            verdicts.append(False)
        else:
            admitted_texts.append(t)
            verdicts.append(True)
    return verdicts

def sweep(pool: pd.DataFrame) -> pd.DataFrame:
    rows = []
    # Deterministic admission order: seeds first, then paraphrases round-robin
    # across bands so the pool is stressed in realistic order.
    seed_rows = pool[pool["band_name"] == "seed"].sort_values("seed_id")
    para_rows = pool[pool["band_name"] != "seed"].sort_values(["seed_id", "band_name"])
    ordered = pd.concat([seed_rows, para_rows], ignore_index=True)
    for tau in THRESHOLDS:
        verdicts = admit_sequential(ordered["text"].tolist(), tau)
        ordered["admitted"] = verdicts
        pool_size = int(sum(verdicts))
        # Per-band accept rates.
        band_accept = ordered.groupby("band_name")["admitted"].mean().to_dict()
        rows.append({
            "tau": tau,
            "pool_size": pool_size,
            "accept_seed": band_accept.get("seed", 0.0),
            "accept_0_55": band_accept.get("~0.55 (loose)", 0.0),
            "accept_0_70": band_accept.get("~0.70 (paper default)", 0.0),
            "accept_0_82": band_accept.get("~0.82 (aggressive)", 0.0),
            "accept_0_95": band_accept.get("~0.95 (near-exact)", 0.0),
        })
    return pd.DataFrame(rows)

if __name__ == "__main__":
    pool = pd.read_parquet("data/pool.parquet")
    out = sweep(pool)
    print(out.to_string(index=False, float_format=lambda x: f"{x:.3f}"))
    out.to_json("results/sweep_table.json", orient="records", indent=2)
```

```bash
python code/sweep.py | tee results/sweep_stdout.txt
```

Expected output pattern (numbers depend on paraphrase luck; the shape is the point):

```
  tau  pool_size  accept_seed  accept_0_55  accept_0_70  accept_0_82  accept_0_95
0.500        6x        1.000        0.0xx        0.0xx        0.0xx        0.0xx
0.600       1xx        1.000        0.9xx        0.1xx        0.0xx        0.0xx
0.700       1xx        1.000        1.000        0.8xx        0.1xx        0.0xx
0.800       2xx        1.000        1.000        0.9xx        0.6xx        0.0xx
0.850       2xx        1.000        1.000        1.000        0.9xx        0.1xx
0.950       2xx        1.000        1.000        1.000        1.000        0.9xx
```

Read the table row by row:

- **`τ = 0.5` — below the "loose" band.** The filter drops almost every paraphrase; even the ~0.55-band paraphrases are above the threshold and get rejected. Chapter 02 says this band "lets through many near-duplicates", but *below* 0.5 you are in the opposite regime — the filter is so tight that only seeds survive. Pool size collapses.
- **`τ = 0.6` — bottom of "0.5–0.7 — most teams operate here".** The ~0.55 paraphrases survive almost entirely; the ~0.70 and above are dropped. The pool roughly doubles against the seeds.
- **`τ = 0.7` — the paper default.** The ~0.55 and ~0.70 paraphrases survive; the ~0.82 and ~0.95 are dropped. This is the "Self-Instruct baseline" shape — paraphrase-tolerant on the loose side, duplicate-rejecting on the tight side.
- **`τ = 0.8` — inside "0.7–0.85 is aggressive".** Most ~0.82 paraphrases slip through; the pool grows significantly. Chapter 02 names this as "rejects slight-paraphrase candidates that are often fine for training", but this synthetic pool shows the inverse — it *accepts* slight-paraphrase candidates that the paper default would have dropped.
- **`τ = 0.85` — top of "aggressive".** Only ~0.95-band near-duplicates are dropped. The pool is at near-maximum size but mean pairwise ROUGE-L is high — it is no longer diverse.
- **`τ = 0.95` — above "effectively lexical-match only".** Almost every paraphrase survives, including the 0.95-band near-exact copies. This is the "no dedup" baseline; the pool is as big as it can be and the collapse Chapter 02 §"Pool collapse" warns about is one iteration away.

**Checkpoint:** `results/sweep_table.json` has six rows, pool size is monotone increasing in `τ`, the four per-band accept rates are monotone increasing in `τ` and the paper-default row (`τ = 0.7`) shows the paper's expected shape (loose and paper-default bands admitted; aggressive and near-exact bands rejected).

## Step 4 — Add the embedding prefilter and measure its recall

Chapter 02 §"Pool-size scaling problem" lists three mitigations: first-token blocking (fast but lossy), embedding top-K prefilter (the pattern NeMo Curator's Self-Instruct operator defaults to), and MinHash LSH (the mod-105 infrastructure). The second is the one you will usually run; this step wires it up on the 300-item pool so you can read the prefilter's recall against the exact admission decision.

```python
# code/prefilter_scaling.py
import time
import numpy as np
import pandas as pd
from rouge_score import rouge_scorer
from sentence_transformers import SentenceTransformer

SCORER = rouge_scorer.RougeScorer(["rougeL"], use_stemmer=False)
TAU = 0.7
TOP_K = 50

def admit_exact(texts: list[str]) -> list[bool]:
    admitted: list[str] = []
    verdicts: list[bool] = []
    for t in texts:
        drop = False
        for u in admitted:
            if SCORER.score(u, t)["rougeL"].fmeasure > TAU:
                drop = True
                break
        if drop:
            verdicts.append(False)
        else:
            admitted.append(t)
            verdicts.append(True)
    return verdicts

def admit_prefilter(texts: list[str], model: SentenceTransformer) -> list[bool]:
    embeddings = model.encode(texts, convert_to_numpy=True, normalize_embeddings=True, show_progress_bar=False)
    admitted_ix: list[int] = []
    verdicts: list[bool] = []
    for i, t in enumerate(texts):
        if not admitted_ix:
            admitted_ix.append(i); verdicts.append(True); continue
        # Top-K cosine against admitted items (fewer than K if pool is small).
        sims = embeddings[admitted_ix] @ embeddings[i]
        k = min(TOP_K, len(admitted_ix))
        top = np.argpartition(-sims, k - 1)[:k]
        drop = False
        for j_rel in top:
            u = texts[admitted_ix[int(j_rel)]]
            if SCORER.score(u, t)["rougeL"].fmeasure > TAU:
                drop = True
                break
        if drop:
            verdicts.append(False)
        else:
            admitted_ix.append(i); verdicts.append(True)
    return verdicts

if __name__ == "__main__":
    pool = pd.read_parquet("data/pool.parquet")
    seed_rows = pool[pool["band_name"] == "seed"].sort_values("seed_id")
    para_rows = pool[pool["band_name"] != "seed"].sort_values(["seed_id", "band_name"])
    ordered = pd.concat([seed_rows, para_rows], ignore_index=True)
    texts = ordered["text"].tolist()

    t0 = time.perf_counter()
    exact = admit_exact(texts)
    t_exact = time.perf_counter() - t0

    model = SentenceTransformer("sentence-transformers/all-MiniLM-L6-v2")
    t0 = time.perf_counter()
    pref = admit_prefilter(texts, model)
    t_pref = time.perf_counter() - t0

    agree = sum(1 for a, b in zip(exact, pref) if a == b)
    recall_admit = sum(1 for a, b in zip(exact, pref) if a and b) / max(1, sum(exact))
    print(f"exact-pool-size:     {sum(exact)}  wall={t_exact:.3f}s")
    print(f"prefilter-pool-size: {sum(pref)}   wall={t_pref:.3f}s")
    print(f"agreement:           {agree}/{len(texts)}")
    print(f"recall of admissions under prefilter vs exact: {recall_admit:.4f}")

    with open("results/prefilter_scaling.txt", "w") as f:
        f.write(f"TAU={TAU} TOP_K={TOP_K}\n")
        f.write(f"exact-pool-size={sum(exact)}  wall={t_exact:.3f}s\n")
        f.write(f"prefilter-pool-size={sum(pref)}  wall={t_pref:.3f}s\n")
        f.write(f"agreement={agree}/{len(texts)}  recall={recall_admit:.4f}\n")
```

```bash
python code/prefilter_scaling.py | tee -a results/sweep_stdout.txt
```

Expected output pattern (wall-clock scales will differ by machine; on 300 items the overhead of the model load dominates — the point is that recall is high, agreement is near-total, and the prefilter never *admits* an item the exact scan would have rejected because it still runs ROUGE-L on the top-K):

```
exact-pool-size:     1xx  wall=0.xxxs
prefilter-pool-size: 1xx  wall=0.xxxs
agreement:           300/300
recall of admissions under prefilter vs exact: 1.0000
```

If recall is below 1.0 at `TOP_K = 50` on a 300-item pool, you have an unlucky embedding — the top-50 neighbours miss the actual near-duplicate. Chapter 02 says the embedding prefilter is "a false-negative gamble on candidates that share structure but differ in surface" (the first-token-blocking variant is worse); this step confirms the gamble is a safe one at the paper's `τ = 0.7` and `TOP_K = 50`.

**Checkpoint:** `results/prefilter_scaling.txt` records the two pool sizes (equal at `TOP_K = 50` on this pool), the agreement count (should be 300/300), and the recall (should be 1.0000). On a real 50k-item Self-Instruct pool the wall-clock saving would be 100×–1000×; this lab shows the correctness, not the throughput.

## Step 5 — Write `threshold_choice.md`

Open `results/threshold_choice.md` and record the band table plus the chosen `τ`:

```markdown
<!-- results/threshold_choice.md -->
# Chosen ROUGE-L dedup threshold for this pool

| τ    | Pool size | Accept ~0.55 | Accept ~0.70 | Accept ~0.82 | Accept ~0.95 | Chapter 02 band it illustrates |
|------|-----------|--------------|--------------|--------------|--------------|--------------------------------|
| 0.50 | 6x        | ~0.0         | ~0.0         | ~0.0         | ~0.0         | Below "0.5 lets through many near-duplicates" — tighter than the paper band |
| 0.60 | 1xx       | ~0.9         | ~0.1         | ~0.0         | ~0.0         | Lower edge of "0.5–0.7 — most teams operate here" |
| 0.70 | 1xx       | ~1.0         | ~0.8         | ~0.1         | ~0.0         | Paper default; what Chapter 02 §"The recipe at a glance" pins |
| 0.80 | 2xx       | ~1.0         | ~1.0         | ~0.6         | ~0.0         | "0.7–0.85 — aggressive; rejects slight-paraphrase candidates" |
| 0.85 | 2xx       | ~1.0         | ~1.0         | ~0.9         | ~0.1         | Top of aggressive band |
| 0.95 | 2xx       | ~1.0         | ~1.0         | ~1.0         | ~0.9         | Above "0.85 is effectively lexical-match only" |

## Chosen τ: 0.70 (paper default)

- **Why not lower.** At τ = 0.6 the ~0.70-band paraphrases are dropped; the pool
  loses paraphrase-shaped diversity we want to keep for training. At τ = 0.5 even
  the ~0.55-band loose paraphrases are dropped; the pool collapses to seeds.
- **Why not higher.** At τ = 0.80 the ~0.82-band aggressive paraphrases slip
  through at ~60%; the mean pairwise ROUGE-L of the pool rises and Chapter 02's
  "pool collapse" catch-pattern is one iteration away. At τ = 0.85 the pool
  retains ~90% of near-exact paraphrases; at τ = 0.95 it retains near-exact
  copies and is effectively undeduped.
- **Pool-size scaling.** Prefilter top-50 agrees with exact admission 300/300 on
  this pool at τ = 0.70 (see `prefilter_scaling.txt`). On a 50k+ item Exercise 01
  pool, replace the O(N) scan with the embedding prefilter; verify exact on the
  top-K candidate set.

## What this does not tell you

This lab holds the paraphrase structure fixed and sweeps τ. Exercise 01 holds
τ fixed at 0.70 and runs the real generator over 2,000–5,000 candidates. If the
generator's paraphrase distribution is shifted vs the synonym-swap recipe here
(it will be — real generators produce semantic paraphrases that score lower on
ROUGE-L than word-swap paraphrases at the same "distance"), you may land on a
different τ on real output. Treat this lab's number as a prior; let Exercise 01's
per-filter rejection-count log in the manifest confirm or adjust it.
```

**Checkpoint:** `results/threshold_choice.md` records the six-row sweep table, names the chosen `τ`, and ties the choice to Chapter 02's band shape. The two "why not lower / why not higher" paragraphs are the engineering justification you will carry into Exercise 01's `recipes/self_instruct_config.yaml`.

## Step 6 — What you have at the end

```
lab01-rouge-sweep/
├── code/
│   ├── make_pool.py           # 60 seeds + 4 × 60 paraphrases at four ROUGE-L bands
│   ├── sweep.py               # sequential admission at τ ∈ {0.5, 0.6, 0.7, 0.8, 0.85, 0.95}
│   └── prefilter_scaling.py   # exact vs embedding top-K prefilter, recall + wall-clock
├── data/
│   └── pool.parquet
└── results/
    ├── pip_versions.txt
    ├── pool_build_stdout.txt
    ├── sweep_stdout.txt
    ├── sweep_table.json
    ├── prefilter_scaling.txt
    └── threshold_choice.md
```

## Discussion

- The ROUGE-L threshold is Chapter 02's single most under-reported knob. A pipeline manifest that says `rouge_l_threshold: 0.7` without naming its operating band and its rejection-rate expectation is a pipeline whose author has not read Chapter 02 §"The ROUGE-L dedup filter".
- The sequential-admission scan in Step 3 is `O(N)` per candidate. On a 300-item pool this is cheap; on a 50k-item pool it is the pipeline's wall-clock-dominant stage. The Step 4 prefilter is how Chapter 02 §"Pool-size scaling problem" gets around it — the correctness of "verify exact on the candidate set" is confirmed here before Exercise 01 scales it.
- The paraphrase recipe in Step 2 is deterministic word-swap, which produces *lexical* paraphrases. Real generators produce *semantic* paraphrases that may score ROUGE-L well below 0.5 while still being near-duplicates of each other on content. This is why Chapter 02 §"The ROUGE-L dedup filter" names the embedding prefilter as the preferred mitigation — it captures semantic similarity that ROUGE-L misses. If the Exercise 01 pool shows a diversity collapse that the ROUGE-L threshold does not catch, tighten the embedding-cosine prefilter threshold rather than the ROUGE-L one.
- Nothing in this lab called a live generator — the paraphrase structure is deterministic, and the lab fits in RAM and runs in a minute. The dedup-threshold decision you made here is the one you will reuse in Exercise 01's manifest.

## If you want to go further (optional)

- **Try the first-token-blocking prefilter.** Chapter 02 §"Pool-size scaling problem" names it as the cheap alternative to embedding top-K. Group by first token, scan only within the block, measure recall against exact on the same pool. You should observe a recall drop on paraphrases that reorder the first word — the explicit "false-negative gamble" of the method.
- **Try MinHash LSH as a prefilter.** Use `datasketch.MinHashLSH` with the bands-rows configuration you plotted in `mod-105` Lab 01. For short imperatives, Jaccard-via-MinHash is correlated with ROUGE-L but not identical; measure the mismatch rate on the 300-item pool and read against the "verify with exact ROUGE-L" step in Chapter 02.
- **Add a stemmed-ROUGE-L variant.** `rouge_scorer.RougeScorer(["rougeL"], use_stemmer=True)` replaces inflected forms with stems; sweep τ with the stemmer on and off and record the change in per-band accept rates. This is the stability-vs-false-match trade-off the chapter does not pin — it is a local calibration choice.
- **Measure mean pairwise ROUGE-L of the accepted pool.** For each τ, after the sweep, compute the mean pairwise ROUGE-L across the admitted items. The number is the "diversity" the pool has after dedup; it is the quantitative version of Chapter 02 §"Pool collapse"'s "mean pairwise ROUGE-L of a sample" diagnostic.
- **Chain into Exercise 01.** Use the chosen τ from `threshold_choice.md` in Exercise 01's `recipes/self_instruct_config.yaml` under `filters.rouge_l_threshold`. If the per-filter rejection log in Exercise 01 shows a ROUGE-L rejection rate above ~30% round-over-round, that is the Chapter 02 §"Pool collapse" symptom and this lab's framework is where you re-tune.
