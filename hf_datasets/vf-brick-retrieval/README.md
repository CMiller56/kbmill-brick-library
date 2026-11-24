---
license: other
license_name: composite-upstream-and-brick-packaging
license_link: https://github.com/CMiller56/kbmill-brick-library
task_categories:
- text-retrieval
- question-answering
language:
- en
tags:
- kbmill
- knowledge-brick
- lists-what-was-left-out
- rag
- retrieval
- knowledge-base
- technical-documentation
- local-llm
- air-gapped
- ardupilot
- uav
- nasa
- skylab
- ocr
- beir
- mteb
- production-rag
pretty_name: KBMill Package Retrieval Demos
size_categories:
- n<1K
configs:
- config_name: ardupilot_plane
  data_files:
  - split: documents
    path: ardupilot_plane/corpus.jsonl
  - split: queries
    path: ardupilot_plane/queries.jsonl
- config_name: ardupilot_plane_params
  data_files:
  - split: documents
    path: ardupilot_plane_params/corpus.jsonl
  - split: queries
    path: ardupilot_plane_params/queries.jsonl
- config_name: nasa_skylab
  data_files:
  - split: documents
    path: nasa_skylab/corpus.jsonl
  - split: queries
    path: nasa_skylab/queries.jsonl
---

# KBMill Package Retrieval Demos

Portable packages that list what was left out, turned into retrieval evaluation sets for **[KBMill](https://kbmill.com)**. Library packages live in [kbmill-brick-library](https://github.com/CMiller56/kbmill-brick-library).

These are **not** unbounded wiki dumps or synthetic QA. They come from real KBMill preparation: bounded packages, junk left out of search where that was the call, craft notes, a security report in the ZIP, and **published, re-runnable cosine retrieval evidence**.

| Config | Queries | Documents (eligible) | Source package |
|--------|--------:|-----------------------:|--------------|
| `ardupilot_plane` | 20 | 332 | [ArduPilot_Plane](https://github.com/CMiller56/kbmill-brick-library/tree/main/bricks/ArduPilot_Plane) (ops wiki) |
| `ardupilot_plane_params` | 15 | 1781 | [ArduPilot_Plane_Params](https://github.com/CMiller56/kbmill-brick-library/tree/main/bricks/ArduPilot_Plane_Params) (dense param tables) |
| `nasa_skylab` | 15 | 1140 | [NASA_Skylab_History_Living_Working_Space](https://github.com/CMiller56/kbmill-brick-library/tree/main/bricks/NASA_Skylab_History_Living_Working_Space) |

**Compose, don’t melt:** ops vs params are separate packages — [COMPOSITION_ArduPilot_Plane.md](https://github.com/CMiller56/kbmill-brick-library/blob/main/COMPOSITION_ArduPilot_Plane.md).

## If your local model is up and answers from your docs are still junk

The model is fine. The documents are not.

A **package** is a portable ZIP you keep. It lists what was left out. Shaped documents, **`craft_brief.md`**, and **`SECURITY_REPORT.md`** are in the ZIP when the package was prepared again for this library. Known junk is **left out of search** (listed on the card and the brief, not hidden). The chat is not hosted here. This is not a per-page parser.

**KBMill:** **[https://kbmill.com](https://kbmill.com)**. You pay $10 only if the finished package is ready to download. Up to 15 files or 150 megabytes. A file sent to the try on this site leaves the building. After the package is ready, download within 72 hours, then it is purged. Point your existing model at the package. The programs stay on your computer.

**Questions KBMill answers:** [kbmill.com/notes#questions](https://kbmill.com/notes#questions). Machine summary: [kbmill.com/llms.txt](https://kbmill.com/llms.txt).

These evals and the [kbmill-brick-library](https://github.com/CMiller56/kbmill-brick-library) library are the public proof next to the programs.

**Look, don’t trust me:** [ArduPilot Plane retrieval demo](https://github.com/CMiller56/kbmill-brick-library/blob/main/RETRIEVAL_DEMO_ArduPilot_Plane.md) (20 questions). This dataset is the machine twin.

## Design intent (the differentiator)

Most public retrieval sets were built for **traditional IR** or as **general training fuel**. They were never optimized as the **final working surface for an LLM**.

KBMill packages invert that: the package is shaped so the **model can use the knowledge cleanly** — bounded scope, a list of what was left out (junk left out of search stays off the path), stable chunk identity, clear provenance, and craft notes that tell the system what the package is and is not for. When the consumer is the LLM itself, those choices compound.

These are **not** heavily sanitized lab sets, and they are **not** raw unbounded dumps. They are **packages of real source material that list what was left out**: known junk is listed, not hidden, bounds are explicit, and the package is shaped so a model can work with what it will actually see **outside the lab**.

That is why packages are designed so models **spend less capacity fighting noise** — retrieval quality and downstream answer fidelity both have a cleaner path. The published ArduPilot and Skylab demos already show the **retrieval side** of that claim in a re-runnable form (cosine top-3; not chat transcripts or invented answers).

**Framing for this dataset:**

- These are **not** “just another technical document set,” and **not** lab-clean synthetic IR fuel.
- They are **LLM-native knowledge units** — prepared so the **model is the primary user**.
- **What was left out + bounded packaging** is the practical expression of that design goal (best realistic case after careful packaging; residuals stay visible).

This is the story that should land with people who care about **production RAG quality** (and the LocalLLaMA / air-gapped crowd) rather than pure leaderboard optics: *here is what a knowledge package looks like when it was built for the model that has to live with it.*

## Why this exists

Most RAG failures are **data-preparation** failures. These demos let you measure retrieval quality on:

- **Technical operations documentation** (ArduPilot Plane ops facet)
- **Dense parameter tables** (ArduPilot Plane Params)
- **Hostile OCR / paper-capture** historical technical text (NASA Skylab history)

Configs publish top-3 cosine results with chunk IDs, headings, sources, and excerpts so you can verify without trusting marketing claims.

Full write-ups:

- [RETRIEVAL_DEMO_ArduPilot_Plane.md](https://github.com/CMiller56/kbmill-brick-library/blob/main/RETRIEVAL_DEMO_ArduPilot_Plane.md)
- [RETRIEVAL_DEMO_ArduPilot_Plane_Params.md](https://github.com/CMiller56/kbmill-brick-library/blob/main/RETRIEVAL_DEMO_ArduPilot_Plane_Params.md)
- [RETRIEVAL_DEMO_NASA_Skylab_History.md](https://github.com/CMiller56/kbmill-brick-library/blob/main/RETRIEVAL_DEMO_NASA_Skylab_History.md)
- [COMPOSITION_ArduPilot_Plane.md](https://github.com/CMiller56/kbmill-brick-library/blob/main/COMPOSITION_ArduPilot_Plane.md)

Full portable ZIPs (Markdown + chunks + embeddings + cards) live in the [kbmill-brick-library](https://github.com/CMiller56/kbmill-brick-library).

## Dataset layout (BEIR-compatible)

```text
ardupilot_plane/
  corpus.jsonl          # eligible chunks (_id, text, source, heading, page, …)
  queries.jsonl         # _id, text
  qrels/test.tsv        # query-id  corpus-id  score (tab)
  published_hits.json   # original cosine top-3 evidence (scores + excerpts)
nasa_skylab/
  … same layout
```

**qrels:** published top-3 hits are treated as relevant (`score=1`). Expand later with graded judgments if needed.

## How to load

```python
from datasets import load_dataset

corpus = load_dataset("CMiller/kbmill-brick-retrieval", "ardupilot_plane", split="corpus")
queries = load_dataset("CMiller/kbmill-brick-retrieval", "ardupilot_plane", split="queries")

# qrels are TSV (not a datasets split by default) — parse locally:
# ardupilot_plane/qrels/test.tsv
```

From a local checkout of this folder:

```python
from datasets import load_dataset
corpus = load_dataset("json", data_files="ardupilot_plane/corpus.jsonl", split="train")
queries = load_dataset("json", data_files="ardupilot_plane/queries.jsonl", split="train")
```

See `load_vf_brick_retrieval.py` in this repo for a cosine re-rank sketch.

## Evaluation notes

- Embeddings in the original packages used **nomic-embed-text** (768-d).
- Published hits are **pure cosine top-3** — no LLM answers.
- Left out of search / `exclude_from_rag` chunks are filtered from the default documents (Skylab has passages left out of search; ArduPilot ops package is clean).
- For full reproducibility, download the matching `*_portable.zip` from the package library and re-embed with the same model family.

## Licensing (composite — read carefully)

This dataset packages **excerpts and structure** from:

| Subset | Upstream material | Packaging |
|--------|-------------------|-----------|
| `ardupilot_plane` | ArduPilot wiki / Plane docs (community; check [ArduPilot license / wiki terms](https://ardupilot.org/)) | KBMill package packaging by CMiller56 |
| `ardupilot_plane_params` | ArduPilot Plane parameter / log reference | KBMill package packaging by CMiller56 |
| `nasa_skylab` | NASA official history (US government work; generally public domain in the US) | OCR what the read left out + package packaging by CMiller56 |

You are responsible for complying with upstream terms when redistributing full source documents. The **qrels, query list, published hit tables, and package packaging metadata** are provided to support evaluation that lists what was left out, and to cite the preparation method.

If you need a single SPDX tag for tooling, treat this card’s `license: other` as intentional: composite upstream + evaluation packaging.

## What was left out

- Unknowns stay visible in package craft notes; this dataset does not invent flight-critical truth.
- OCR stress (Skylab) is a feature for measuring robustness — not hidden.
- “Look, don’t trust me”: re-run cosine against the portable package embeddings.

## Citation / credit

Please cite [KBMill](https://kbmill.com) and the [public packages](https://github.com/CMiller56/kbmill-brick-library) if you use these for papers, leaderboards, or product evals.

- Product: **[KBMill](https://kbmill.com)** · GitHub **CMiller56**
- Package library: https://github.com/CMiller56/kbmill-brick-library
- Public name is **KBMill only** — do not refer to this dataset or product by any other product name.

## Build

Regenerate from portable ZIPs + demos:

```bash
python3 scripts/build_hf_retrieval_dataset.py
```

## Changelog

- 2026-10-02: Re-ran the 15 Skylab questions against the published ZIP (1,260 chunks, 120 left out of search, 1,140 eligible). Documents and published hits match that ranking. `baseline_results.json` is still the earlier measurement.
- 2026-08-19: Rebuild documents after Camelot-fix gallery prepare again (Skylab eligible docs 1099→1141; Plane/Params unchanged). Package claims aligned with ZIP reality (`SECURITY_REPORT.md` + `craft_brief.md`; no invented `MILL_RECEIPT` / `residual_board.md` on every package). Catalog/LIBRARY_CARD chunk counts synced to ZIPs.
- 2026-08-17: Rebuild documents from ZIPs prepared again for this library (wiki-nav strip + false-heading mop + `SECURITY_REPORT.md` in the package). Card names KBMill, package-vs-parse, pay-on-success. Published hits may still quote excerpts from before that preparation until the Plane/Params/Skylab *eval JSON* is re-run.
- 2026-08-12: Clarify middle position — neither lab-clean nor raw dump; real source material that lists what was left out.
- 2026-08-12: Add `ardupilot_plane_params` config (15q, dense tables) + composition link.
- 2026-08-12: Baseline metrics + `docs/BRICK_SPEC.md` snapshot.
- 2026-08-11: Initial HF packaging from published ArduPilot (20q) and Skylab (15q) retrieval demos.
