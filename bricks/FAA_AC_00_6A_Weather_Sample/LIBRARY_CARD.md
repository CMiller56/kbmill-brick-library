# FAA AC 00-6A Aviation Weather, pages 1–10

**Package id (folder):** `FAA_AC_00_6A_Weather_Sample`
**Chunks:** 25
**Left out of search / exclude_from_rag:** 10
**Package:** `FAA_AC_00_6A_Weather_Sample_portable.zip` (98 KB)
**Search smoke:** PASS
**Public gallery:** **yes** (US Government work)
**Family:** document_sample
**Snapshot:** 2026-12-08
**Job:** `mfg-9f027cd6d6`

## Purpose

A short sample of a scanned FAA advisory circular, milled to see what the current readers do with that kind of page. This is **pages 1–10 of a 40-page file** of AC 00-6A, *Aviation Weather* (revised 1975), chapters 1–3. Those ten pages are the cover, a short editorial note, the preface, and the contents. The weather chapters in the same file start later and are **not** in this package.

**Not** current aviation weather guidance. **Not** an official FAA product.

## What this run showed

- The file is a scan with a text layer on some pages and a full-page image on every page.
- Pages 2, 6, and 10 have no text layer. The scan reader returned no text there, so those pages stayed as figure shells.
- The contents lines with dot leaders were left out of search (9 `toc_leader_debris`, 1 `index_debris`). That cleanup already existed.
- Body text that was already in the file was kept, including the preface. The cover text that was already in the file is garbled (`For Pil sand Flight perations Personnel`).
- Many passages are headed **Figures**, because the full-page image sits on the same page as the words.
- The page images are not inside the zip. Figure lines point at image files that are not packed.

No separate reader was added for this file. The text layer was read. The open gaps are the three empty scan pages, the garbled cover line, and the Figures heading sitting on real text.

## Sources

- **Primary:** Federal Aviation Administration and National Weather Service, AC 00-6A, *Aviation Weather*, revised 1975.
- File used for this cut: the first 10 pages of the FAA chapters 1–3 PDF at `https://www.faa.gov/documentlibrary/media/advisory_circular/ac%2000-6a%20chap%201-3.pdf`.
- The full downloaded file is 40 pages. This package is the front of that file.

## License / rights

**US Government work.** Works of the US federal government are generally not subject to copyright in the United States (17 U.S.C. § 105). This package is a **derived retrieval package**. It is not an official FAA or National Weather Service product and it is not endorsed by either agency.

- Confirm local rules if redistributing outside the US.
- The FAA PDF remains the system of record.

## How to use

1. Unzip `FAA_AC_00_6A_Weather_Sample_portable.zip`.
2. Read `LIBRARY_CARD.md` and `excluded.jsonl` before trusting a hit. Ten of the 25 passages are left out of search.
3. Ask about the preface or the shape of the contents. Do not treat this package as the weather chapters.
4. The assistant is not bundled.

## Feedback

Open an issue on [kbmill-brick-library](https://github.com/CMiller56/kbmill-brick-library) with the package name and the question that failed.

Milled 2026-12-08. Stamp: us-government. The plant receipt that still prints a $10 list price was left out of this public copy.
