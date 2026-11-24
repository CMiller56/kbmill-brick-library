# FM 3-90 Tactics (2001)

**Package id (folder):** `FM_3_90_Tactics`  
**Chunks:** 1142  
**Left out of search / exclude_from_rag:** 186  
**Package:** `FM_3_90_Tactics_portable.zip` (8588 KB)  
**Search smoke:** PASS  
**Public gallery:** **yes** (US Government work)  
**Family:** doctrine  

## Purpose

US Army **Field Manual 3-90, Tactics** (2001) — offensive and defensive operations, tactical concepts, and related land-tactics doctrine packaged for retrieval that lists what was left out.

**Not** official Army redistribution or current operational authority. Pair with Ranger handbook packages for small-unit vs broader tactics surface.

## Related packages

- [`Ranger_Handbook_SH_21_76`](../Ranger_Handbook_SH_21_76/) — public Ranger handbook sibling
- [`Ranger_Handbook_TC_3_21_76`](../Ranger_Handbook_TC_3_21_76/) — public Ranger handbook sibling

## Audience

Students of land tactics, veterans refreshing doctrine vocabulary, integrators stress-testing **large** field-manual packages (figures, multi-section, passages left out of search), and air-gap / local-LLM users who need attributed offline text.

## Sources

- **Primary:** United States Army — *FM 3-90 Tactics* (2001).  
- File as ingested: `fm_3-90_tactics_2001.pdf` (~627 pages).  
- Internet Archive / public haul for factory dogfood and public package packaging.

## License / rights

**US Government work.** Works of the US federal government are generally not subject to copyright in the United States (17 U.S.C. § 105). This package is a **derived retrieval package** — **not** an official DoD/Army product and **not endorsed** by the US Army.

- Do not claim currency of doctrine; verify against official sources when it matters.  
- Confirm local rules if redistributing outside the US.  
- Original PDF remains system of record when you hold a copy.

## Known limits / what was left out

- Recut 2026-08-19: outline 31/51 (chunk_headings); tables=21 (camelot=7, md=14); SECURITY_REPORT.md in ZIP

- Recut 2026-08-17: outline 53/250 (chunk_headings); SECURITY_REPORT.md in ZIP

- Large FM: expect **many figure-shell / diagram** passages left out of search after figure magazine.  
- OCR promote is **quality-gated** (F1); plot/debris OCR not lifted as prose.  
- Built with **`figure-magazine --profile gov_fm`** (multi_section re-pass included).  
- Layout, tables, and illustrations may lose fidelity in plain text.  
- Soft ship gates (human Mark Ready) may remain; what was left out cleared when possible.  

## Feed

Lists beside this card, packed from the zip. Stamp: **us-government**.

- `kept.jsonl` — 956 chunks kept  
- `excluded.jsonl` — 186 refused, each with a reason  
- `COUNTS.md` — the same counts  

Refused: 174 figure shells, 11 plot debris, 1 garbled line. `SECURITY_REPORT.md` and `craft_brief.md` are inside the zip. The security file is the programs that prepare the documents's own scan.

## How to use

1. Unzip `FM_3_90_Tactics_portable.zip`. The kept and refused lists are the jsonl files in this folder.  
2. `load_kb("FM_3_90_Tactics")` in VF Runtime Connect / Engine.  
3. Prefer questions grounded in offensive/defensive tactics — cite chunks; verify what was left out.  
4. Chat LLM is **not** bundled.

## Feedback

Open an issue on [kbmill-brick-library](https://github.com/CMiller56/kbmill-brick-library) with package name + failing query.

Built: 2026-07-30 07:02:45 · 100-package B2 · figure-magazine profile=gov_fm · FM 3-90  
