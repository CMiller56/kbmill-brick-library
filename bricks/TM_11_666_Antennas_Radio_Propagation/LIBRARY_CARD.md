# TM 11-666 Antennas and Radio Propagation (1953)

**Package id (folder):** `TM_11_666_Antennas_Radio_Propagation`  
**Chunks:** 530  
**Left out of search / exclude_from_rag:** 47  
**Package:** `TM_11_666_Antennas_Radio_Propagation_portable.zip` (47673 KB)  
**Search smoke:** PASS  
**Public gallery:** **yes** (US Government work)  
**Family:** electronics_rf  

## Purpose

US Army **Technical Manual 11-666, Antennas and Radio Propagation** (February 1953) — historical RF / antennas / propagation reference packaged for retrieval that lists what was left out.

**Not** current engineering authority. **Not** official Army redistribution. Lighter **scan-era** technical-manual path (image-only PDF pages; OCR / Docling recover tables as markdown where they can; no commercial textbook redistribution).

## Related packages

- [`Advanced_Rockets`](../Advanced_Rockets/) — aerospace technical paper density sibling
- [`NASA_41st_Aerospace_Mechanisms_Symposium`](../NASA_41st_Aerospace_Mechanisms_Symposium/) — denser technical PDF / table-rich sibling on the public library
- [`Ranger_Handbook_TC_3_21_76`](../Ranger_Handbook_TC_3_21_76/) — text-layer field-manual tables (Camelot path) for contrast with this scan path

## Audience

Students of historical RF and antennas, veterans refreshing propagation vocabulary, integrators testing **scan OCR + hard_pdf magazine** on a mid-size USG manual (~231 pages), air-gap / local-LLM users who need attributed offline text.

## Sources

- **Primary:** United States Army — *TM 11-666 Antennas and Radio Propagation* (February 1953).  
- File as ingested: `TM11-666.pdf` (~231 pages; scan-era image PDF, NJ7P / Adobe conversion metadata).  
- Internet Archive / public haul for factory dogfood and public package packaging.

## License / rights

**US Government work.** Works of the US federal government are generally not subject to copyright in the United States (17 U.S.C. § 105). This package is a **derived retrieval package** — **not** an official DoD/Army product and **not endorsed** by the US Army.

- Do not claim currency of RF/antenna practice; verify against modern standards when it matters.  
- Confirm local rules if redistributing outside the US.  
- Original PDF remains system of record when you hold a copy.

## Known limits / what was left out

- Recut 2026-08-19: outline 130/144 (chunk_headings); tables=46 (camelot=0, md=46); SECURITY_REPORT.md in ZIP  
- **Counts (canonical, match ZIP/`catalog.json`):** **530** chunks. **47** left out of search / `exclude_from_rag`. **483** active.  
- **Provenance confidence High** = source/rights attribution — **not** “OCR is clean.”  
- **Scan OCR primary** — image-only pages (no text layer for Camelot). Tables recovered via OCR/Docling as GFM markdown where possible (`tables_markdown=46`); we do **not** invent a clean engineering grid the extract cannot support. Untrusted residue stays listed, not hidden.  
- Built with **`figure-magazine --profile hard_pdf`**. Equations/diagrams lose fidelity in plain text / OCR. Soft ship gates may remain.  
- In-ZIP honesty artifacts: `SECURITY_REPORT.md`, `craft_brief.md` (gallery prepare again). What was left out language on Notes/HF means left out of search junk listed — not a separate `residual_board.md` file on every package.

## How to use

1. Unzip `TM_11_666_Antennas_Radio_Propagation_portable.zip` (or load per `HANDOFF_README.md`).  
2. `load_kb("TM_11_666_Antennas_Radio_Propagation")` in VF Runtime Connect / Engine.  
3. Prefer questions grounded in antennas / propagation vocabulary — cite chunks; verify what was left out.  
4. Chat LLM is **not** bundled.

## Feedback

Open an issue on [kbmill-brick-library](https://github.com/CMiller56/kbmill-brick-library) with package name + failing query.

Built: 2026-07-30 19:28:28 · 100-package B2 · figure-magazine profile=hard_pdf · TM 11-666  
