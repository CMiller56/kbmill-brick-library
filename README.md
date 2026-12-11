# KBMill public packages

Public collection of **portable packages** — open proof for **[KBMill](https://kbmill.com)**. The product door is kbmill.com. This repo is evidence you can open and re-run.

**Why these packages exist:** Different source shapes (technical PDF papers, multi-site wiki/HTML ops docs, large parameter references, protocol XML, GitBook-style hardware manuals) turned into honest, drop-in packages. Living **sample set**, not customer jobs and not a second brand.

Most RAG failures are not model failures. They are data-preparation failures — garbled extraction, broken structure, silent hollow pages, and unbounded dumps that force the model to guess.

These packages exist to demonstrate the opposite approach: bounded packages that list what was left out, so a model (especially a local or air-gapped one) receives clean semantic units, known limits, and explicit routing instead of garbage mixed with gold.

These are **not** heavily sanitized lab sets, and they are **not** raw unbounded dumps. They are **packages of real source material that list what was left out**: known junk is listed, not hidden, bounds are explicit, and the package is shaped so a model can work with what it will actually see **outside the lab**.

Each package is a finished, handoffable unit: rich Markdown + machine sidecars + embeddings + craft notes, ready for local use, air-gapped environments, or any tool that can read the package.

## If your local model is up and answers from your docs are still junk

The model is fine. The documents are not.

A **package** is a portable ZIP you keep. It lists what was left out. Structured stock, citations, and known junk are **left out of search** (listed, not hidden). Packages prepared again for this library include **`SECURITY_REPORT.md`** and **`craft_brief.md`**. The chat is not hosted here.

**KBMill:** **[https://kbmill.com](https://kbmill.com)** — prepare the documents you already have. The try on this site is free. Up to 15 files or 150 megabytes. One finished package per email. A refused or failed job does not use the try. A file sent here leaves the building. You keep the ZIP. Point your existing model at that package. On your computer, your assistant runs the mill. The programs are $2,500, once, and they stay on your computer.

**Teaching:** [kbmill.com/notes#questions](https://kbmill.com/notes#questions). Machine summary: [kbmill.com/llms.txt](https://kbmill.com/llms.txt).

This repo is the public proof. The product door is kbmill.com.

**Look, don’t trust me:** the [ArduPilot Plane retrieval demo](RETRIEVAL_DEMO_ArduPilot_Plane.md) (20 questions, citations). Same eval set: [CMiller/kbmill-brick-retrieval](https://huggingface.co/datasets/CMiller/kbmill-brick-retrieval).

## A hard scan, on screen

![Timeline on a hard radar scan — Skolnik, Introduction to Radar Systems](docs/desk-skolnik-no-chrome.png)

**Skolnik-class radar PDF, on the screen where a person looks** (~2.8k chunks): timeline, quality rings on hollow/garble clips, problem strip, and chunk inspector on real extract mess (dual-stream / debris still visible in places).  

I **dogfood commercial-class difficulty privately** for stress and screenshots. I **do not republish commercial textbooks** as downloadable packages. For a **rights-clear, measurable** demo you can re-run yourself, see **[Look, don’t trust me](#look-dont-trust-me)** below (ArduPilot Plane, 20 questions + citations).

## Look, don’t trust me

The highest-leverage way to judge this library is not the README — it is a **published retrieval demo**.

**Two re-runnable retrieval demos** (cosine top-3; not chat transcripts):

1. **[RETRIEVAL_DEMO_ArduPilot_Plane.md](RETRIEVAL_DEMO_ArduPilot_Plane.md)** — **20 questions** on `ArduPilot_Plane` (ops wiki facet). Machine twin: [`demos/ardupilot_plane_eval.json`](demos/ardupilot_plane_eval.json).
2. **[RETRIEVAL_DEMO_ArduPilot_Plane_Params.md](RETRIEVAL_DEMO_ArduPilot_Plane_Params.md)** — **15 questions** on `ArduPilot_Plane_Params` (dense param table facet). Machine twin: [`demos/ardupilot_plane_params_eval.json`](demos/ardupilot_plane_params_eval.json).
3. **[RETRIEVAL_DEMO_NASA_Skylab_History.md](RETRIEVAL_DEMO_NASA_Skylab_History.md)** — **15 questions** on NASA Skylab official history (paper-capture OCR after what the read left out). Machine twin: [`demos/nasa_skylab_history_eval.json`](demos/nasa_skylab_history_eval.json).

**Compose, don’t melt:** [COMPOSITION_ArduPilot_Plane.md](COMPOSITION_ArduPilot_Plane.md) — Plane (ops) + Params + MAVLink as separate LLM-native packages.

**Hugging Face dataset (BEIR-style):** **[CMiller/kbmill-brick-retrieval](https://huggingface.co/datasets/CMiller/kbmill-brick-retrieval)** — configs `ardupilot_plane` + `ardupilot_plane_params` + `nasa_skylab` (corpus / queries / qrels / published_hits). Local build: [`hf_datasets/vf-brick-retrieval/`](hf_datasets/vf-brick-retrieval/) · rebuild: `python3 scripts/build_hf_retrieval_dataset.py`.

Ten minutes of reading beats any claim that “packages retrieve well.” If a hit looks wrong, open an issue.


---

## Package contract

<p align="center">
  <img src="docs/saqsayhuaman.jpg" alt="Sacsayhuamán — fitted polygonal stone wall (Inca)" width="100%" />
</p>

**[BRICK_SPEC.md](BRICK_SPEC.md)** — public package contract (v1.0): required files, chunk fields, RAG eligibility (`muted` / `exclude_from_rag`), size bands, more than one package composition, and loader checklist.

Fitted stone units, not a poured slab — the same bet as these packages: bounded modules, the gaps listed, composed programs.

Load how-to: [HOW_TO_USE_WITH_YOUR_LLM.md](HOW_TO_USE_WITH_YOUR_LLM.md) · [GETTING_STARTED.md](GETTING_STARTED.md) · [PORTABILITY.md](PORTABILITY.md).

<sub>Photo: [Christophe Meneboeuf](https://www.xtof.photo) · [CC BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) · via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Sacsayhuaman_(pixinn.net).jpg) (trimmed web-small; credit: [docs/saqsayhuaman.CREDIT.md](docs/saqsayhuaman.CREDIT.md))</sub>

---

## What is a package?

A **package** is a portable ZIP that lists what was left out — a bounded, versionable unit of technical knowledge designed to stay honest and usable over time. Same definition as the teaching notes and the HF retrieval dataset card: structured stock plus known junk **left out of search** (listed, not hidden).

Typical contents (see [BRICK_SPEC.md](BRICK_SPEC.md)):
- Primary rich Markdown (human-readable source of truth)
- `kb.json` + `chunks.jsonl` + embeddings + provenance
- **`SECURITY_REPORT.md`** (on packages prepared again for this library)
- **`craft_brief.md`** (purpose, limits, answer policy)
- Quality / deficiency sidecars when present (problems stay visible instead of hidden)
- Handoff / original source companions where useful

**Tables:** PDF table recovery is preparation work, not an afterthought. Text-layer PDFs use Camelot/pdfplumber fusion; scan/image-only pages use OCR/Docling markdown where recoverable. Counts on cards use any-path recovery — a Camelot zero on a pure scan is not “no tables.” Commercial textbooks (e.g. Skolnik-class) may be dogfooded privately and are **not** republished here.

Packages are sized to stay human-scale. **Design guidance** is roughly **hundreds to low thousands of chunks** per package (not a hard minimum — the flagship Plane ops package is **335** chunks; the Plane params package is larger on purpose). Bigger topics are **composed** from multiple packages (ops vs params vs protocol), not one giant set of documents.

---

## What’s in this library

### Series: US Founding Documents (first linked set)

Public-domain primary texts as **linked packages** (not one melted dump). Open-set friendly: Constitution + Federalist + Anti-Federalist, etc. **Not legal advice.**

| Package | Description | Status |
|-------|-------------|--------|
| [Declaration_of_Independence](bricks/Declaration_of_Independence/) | Declaration of Independence (1776) | **v1 portable ZIP** |
| [US_Constitution](bricks/US_Constitution/) | Constitution (1787) + Amendments I–XXVII | **v1 portable ZIP** |
| [Articles_of_Confederation](bricks/Articles_of_Confederation/) | Articles of Confederation (predecessor frame) | **v1 portable ZIP** |
| [Federalist_Papers](bricks/Federalist_Papers/) | The Federalist Nos. 1–85 | **v1 portable ZIP** |
| [Anti_Federalist_Selections](bricks/Anti_Federalist_Selections/) | Curated Anti-Federalist essays (Brutus, Centinel, Cato, Federal Farmer, Agrippa) | **v1 portable ZIP** |

Series note: [docs/series/US_Founding_Documents.md](docs/series/US_Founding_Documents.md)

### Hard-documents historical (scan / OCR stress)

Not part of the founding set — separate proof that the programs that prepare the documents handles **hostile long scans** with what was left out.

| Package | Description | Status |
|-------|-------------|--------|
| [Galileo_Dialogo_Sistemi_Mondo](bricks/Galileo_Dialogo_Sistemi_Mondo/) | Italian **Dialogo** (Galileo) — 19th-c. reprint scan; OCR dogfood on a hard scan; **text-first** portable; PD primary | **v1 portable ZIP** |

### Other packages

| Package | Description | Status |
|-------|-------------|--------|
| [TM_11_666_Antennas_Radio_Propagation](bricks/TM_11_666_Antennas_Radio_Propagation/) | US Army **TM 11-666 Antennas and Radio Propagation (1953)** — historical RF/antennas; scan OCR + hard_pdf what the read left out | **v1 portable ZIP** |
| [NASA_41st_Aerospace_Mechanisms_Symposium](bricks/NASA_41st_Aerospace_Mechanisms_Symposium/) | **NASA 41st Aerospace Mechanisms Symposium** (CP-2012-217653) — multi-paper spacecraft mechanisms proceedings | **v1 portable ZIP** |
| [NASA_AMBR_Engine_Information_Summary](bricks/NASA_AMBR_Engine_Information_Summary/) | **NASA AMBR Engine** information summary (May 2009) — bipropellant thruster Isp/mission notes; USG | **v1 portable ZIP** |
| [NASA_Skylab_History_Living_Working_Space](bricks/NASA_Skylab_History_Living_Working_Space/) | **NASA Skylab History** (*Living and Working in Space*) — paper-capture OCR; post-promote soft-hyphen; **text-first portable** (image_policy=none) | **v1 portable ZIP** |
| [MCRP_3_01A_Rifle_Marksmanship](bricks/MCRP_3_01A_Rifle_Marksmanship/) | USMC **MCRP 3-01A Rifle Marksmanship (2001)** — individual rifle marksmanship; pre-digital TOC/hyphen craft | **v1 portable ZIP** |
| [Dr_Chase_Recipes_Information_Everybody](bricks/Dr_Chase_Recipes_Information_Everybody/) | **Dr. Chase's Recipes** (19th c., public domain) — household/medical-adjacent recipes; OCR + index/heading craft; **not medical advice** | **v1 portable ZIP** |
| [Electrical_News_1923](bricks/Electrical_News_1923/) | **The Electrical News (1923)** — trade periodical ~1096p; large package dogfood; **US public domain, not certain outside the US**; text-first portable | **v1 portable ZIP** |
| [ST_31_91B_SF_Medical](bricks/ST_31_91B_SF_Medical/) | US Army **ST 31-91B** Special Forces Medical Handbook (historical; not clinical advice) | **v1 portable ZIP** |
| [FM_3_90_Tactics](bricks/FM_3_90_Tactics/) | US Army **FM 3-90 Tactics (2001)** — offensive/defensive operations; large field manual | **v1 portable ZIP** |
| [FM_7_85_Ranger_Unit_Operations](bricks/FM_7_85_Ranger_Unit_Operations/) | US Army **FM 7-85 Ranger Unit Operations** — ranger unit org/employment; mid-size FM sibling to FM 3-90 + Ranger handbooks | **v1 portable ZIP** |
| [Advanced_Rockets](bricks/Advanced_Rockets/) | Advanced chemical rocket engines (Haidn / RTO-EN-AVT-150 educational notes) | **v1 portable ZIP** |
| [Ranger_Handbook_SH_21_76](bricks/Ranger_Handbook_SH_21_76/) | US Army Ranger Handbook **SH 21-76 (2000)** — historical student handbook; pair with TC 3-21.76 (2017) | **v1 portable ZIP** |
| [Ranger_Handbook_TC_3_21_76](bricks/Ranger_Handbook_TC_3_21_76/) | US Army Ranger Handbook **TC 3-21.76 (2017)** — modern TC edition; pair with SH 21-76 (2000) | **v1 portable ZIP** |
| [ArduPilot_Plane](bricks/ArduPilot_Plane/) | Plane operations / wiki-oriented facet | **v1 portable ZIP** |
| [ArduPilot_Plane_Params](bricks/ArduPilot_Plane_Params/) | Plane parameters reference facet | **v1 portable ZIP** |
| [ArduPilot_MAVLink](bricks/ArduPilot_MAVLink/) | MAVLink protocol facet | **v1 portable ZIP** |
| [ArduPilot_MissionPlanner](bricks/ArduPilot_MissionPlanner/) | Mission Planner GCS facet | **v1 portable ZIP** |
| [CubePilot_FC](bricks/CubePilot_FC/) | CubePilot / Cube hardware docs | **v1 portable ZIP** |
| [DroneCAN](bricks/DroneCAN/) | DroneCAN protocol | **v1 portable ZIP** |
| [UAVCAN_cvra](bricks/UAVCAN_cvra/) | UAVCAN / CVRA-oriented facet | **v1 portable ZIP** |

### Document samples milled 2026-12-08

Short cuts of three public files, so a reader can see what the current programs do with a scanned advisory circular, a tax-instruction PDF, and a multi-table SEC filing. Cards say what was left out and what the read did not line up. These are samples, not the flagship retrieval demos.

| Package | Description | Status |
|-------|-------------|--------|
| [FAA_AC_00_6A_Weather_Sample](bricks/FAA_AC_00_6A_Weather_Sample/) | FAA **AC 00-6A Aviation Weather** (1975), **pages 1–10 of 40** — cover, preface, and contents of a scan. US Government work. 10 of 25 passages left out of search | **sample ZIP** |
| [IRS_Form_8863_Instructions](bricks/IRS_Form_8863_Instructions/) | IRS **2025 Instructions for Form 8863** (education credits), 9 pages. US Government work. Nothing left out of search. The first passage clips the title | **sample ZIP** |
| [GME_10Q_20261031_Sample](bricks/GME_10Q_20261031_Sample/) | **GameStop Corp. Form 10-Q** for the period ended October 31, 2026. Company EDGAR filing, not a US government work. **Public gallery: no.** Statement tables are grids. The XBRL header is left out | **sample ZIP** |

### House text, 8 December 2026

The House FY2027 National Defense Authorization Act, as one card. The print says H.R. ll and the number is blank. Open `FOR_MODELS.md` first, then the one file that holds the page. These are the text files. There is no portable zip in this folder. It is not in `catalog.json`.

| Package | Description | Status |
|-------|-------------|--------|
| [NDAA_FY2027_House_20261208](bricks/NDAA_FY2027_House_20261208/) | House text of **8 December 2026**. Short title on page 1: Michael D. Rogers National Defense Authorization Act for Fiscal Year 2027. **4,110 pages**, eleven files, 4,970 passages. Nothing left out of the quote. The House line numbers and the printer lines stayed in the passage. US Government work. Not an official House product. Not enacted law. | **text files** |

The mill read this file once, on this computer, in 58 minutes on 11 December 2026. One run. After that read, the model opens the named passage. It does not search the whole file. The full clock is on `FOR_MODELS.md`.

Same card on the site: https://kbmill.com/bills/ndaa-fy2027-house/

### AI bills not on the 16 September 2026 shelf

Eight introduced prints, plus a map. Open [`bricks/ai-legislation/FOR_MODELS.md`](bricks/ai-legislation/FOR_MODELS.md) first, then the one card it names. Each quote starts at "Be it enacted." The GovInfo header before that line is named on the card. Text files only. No portable zip. Not in `catalog.json`. H.R. 10362 is dated 14 September 2026 and was not on that earlier shelf. S. 5889 is not in this folder.

The mill read these eight prints once, on this computer, in 47 seconds on 11 December 2026. 90 passages. One run, and not a page rate. After that read, the model opens the one card the map names. It does not search every bill.

Same map on the site: https://kbmill.com/bills/ai-legislation/

Each package folder has `*_portable.zip` + `LIBRARY_CARD.md` (purpose, rights, notes on what was left out, load tips). Machine index: [`catalog.json`](catalog.json). The House text above, and the AI-bill folders in this section, are the exception: text files, no zip.

**Not affiliated with or endorsed by** the US Army, DoD, ArduPilot, CubePilot, DroneCAN, or UAVCAN projects. Source documentation remains under **upstream licenses** — see each card. ArduPilot wiki-class material is typically **CC BY-SA**; derived packages should keep **attribution + ShareAlike** on that content. Cards state the package’s license position explicitly. These packs are derived retrieval packages for tinkerers and integrators.

This first wave uses only external / open technical sources. Nothing proprietary or unscreened is published here.

---


## Who this is for (positioning)

**Strongest fit:** air-gapped, restricted, or defense-adjacent integrators who need **local, attributed, offline** knowledge with **visible limits** — not another cloud scrape of the live wiki.

**Everyday online hobby use:** the live ArduPilot docs may still win for “latest only.” These packages win when you need a **frozen, portable, citable package** you can keep, audit, and run without phoning home.

## How to use a package

**→ Full path:** [GETTING_STARTED.md](GETTING_STARTED.md) (5–15 minutes)

1. Download the `*_portable.zip` (or clone this repo and use `bricks/<Name>/`)
2. Unzip so you have a folder with `kb.json`, `chunks.jsonl`, `embeddings.npy`
3. **Try it with your own LLM** — attach/paste the Markdown + craft brief (no install of the programs). Walkthrough: [HOW_TO_USE_WITH_YOUR_LLM.md](HOW_TO_USE_WITH_YOUR_LLM.md).  
4. Or load **without running the programs** — plain Markdown, `chunks.jsonl`, or embeddings cosine rank: [PORTABILITY.md](PORTABILITY.md).  
5. Read the **LIBRARY_CARD** (snapshot date, what was left out, license) before trusting hits.  
6. When ranking semantically, **skip** chunks with `exclude_from_rag` / `muted` (figure-shell debris).

### Optional — people running the programs

The usual path is [HOW_TO_USE_WITH_YOUR_LLM.md](HOW_TO_USE_WITH_YOUR_LLM.md) or [PORTABILITY.md](PORTABILITY.md). If you already run **KBMill the programs** locally and want its read-only MCP Connect against an unpacked library, see [GETTING_STARTED.md](GETTING_STARTED.md) §3d. There is **no** public `pip install` Connect package today — packages are plain files first.

---

## Feedback wanted

This library exists to get real-world feedback, not just stars.

I especially want to hear:
- Did the package load and retrieve cleanly in your setup?
- What felt missing, unclear, or over-engineered?
- Where did the extraction honesty (quality notes, figure-shell handling, dual-stream flags, etc.) help — or get in the way?
- Would you actually keep and maintain a package like this?

**One feedback channel for packages:** open an [Issue](../../issues) on **this** repo with the package name in the title — prefer the **Package feedback** issue template (query + expected vs got + loader). Product door: [kbmill.com](https://kbmill.com).

Honest criticism is more useful than polite praise.

---

## Design stance (short version)

- **Problems stay visible.** I do not silently invent fixes for content I did not create.
- **Extraction limits are expected.** Real PDFs, manuals, and decks have hollow pages, dual-stream debris, and figure shells. The package records them.
- **Local-first and air-gap capable.** The package should work without phoning home.
- **The package is files you open. It does not do the judgment for the people who already do that work.** That is the whole point of the workbench.

---

## Repo layout

```
kbmill-brick-library/   # (local clone folder may still be named vf-brick-library)
├── README.md                 ← you are here
├── GETTING_STARTED.md        ← drop-in path (start here)
├── HOW_TO_USE_WITH_YOUR_LLM.md ← chat path: attach Markdown to your model
├── PORTABILITY.md            ← load without running the programs
├── RETRIEVAL_DEMO_*.md       ← published Q&A evidence
├── catalog.json              ← machine-readable index
├── demos/                    ← eval JSON twins
├── bricks/
│   ├── <Name>/
│   │   ├── <Name>_portable.zip
│   │   └── LIBRARY_CARD.md
│   └── ...
└── .github/ISSUE_TEMPLATE/   ← package feedback form
```

---

## About KBMill

**[KBMill](https://kbmill.com)** prepares your documents so an assistant can answer from them, show the source, and say so when the answer is not in the documents. The try is free, one finished package per email, only if the package is ready. This repository is the public gallery of sample packages — proof, not a second product. Brand rule: [BRAND.md](BRAND.md).

The try on this site is free, one finished package per email, up to 15 files or 150 megabytes, only if the package is ready. A refused or failed job does not use the try. A file sent there leaves the building. The programs are $2,500, once, on the buyer's computer (Linux, Docker or Podman, one line to carroll@kbmill.com). Files stay on that computer. The chat is not hosted here.

**Who builds this:** one human operator — not a community of developers and not a company product team. Feedback is welcome.

**Credit where it is due:** KBMill would not exist without **Grok** (xAI) across successive versions of the model and tooling. Design, judgment, and the product are mine; a great deal of the build labor and iteration has been in collaboration with Grok.

**Public name:** **KBMill** / [kbmill.com](https://kbmill.com) only. Do not refer to this product by any other product name.

- KBMill: [kbmill.com](https://kbmill.com)
- Builder / GitHub: [CMiller56](https://github.com/CMiller56)
- Issues (packages): [kbmill-brick-library/issues](https://github.com/CMiller56/kbmill-brick-library/issues)
- Grok / xAI: [x.ai](https://x.ai)

---

*Built for operators who treat knowledge bases as living products rather than one-time uploads.*
