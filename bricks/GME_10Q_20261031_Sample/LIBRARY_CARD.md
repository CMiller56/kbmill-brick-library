# GameStop Corp. Form 10-Q, period ended October 31, 2026

**Package id (folder):** `GME_10Q_20261031_Sample`
**Chunks:** 103
**Left out of search / exclude_from_rag:** 0
**Package:** `GME_10Q_20261031_Sample_portable.zip` (480 KB)
**Search smoke:** PASS
**Public gallery:** **no**
**Family:** document_sample
**Rights class:** company SEC filing
**Snapshot:** 2026-12-08
**Job:** `mfg-52fc428dab`

## Purpose

A sample of one multi-table SEC filing: GameStop Corp.'s Form 10-Q for the quarterly period ended October 31, 2026, filed December 8, 2026. The source is the company's HTML submission on EDGAR. The feed stamp is `sample`.

This is the company's filing. It is not a work of the United States government, and it is not in the public gallery.

## What this run showed

- Remill 2026-12-08 after hunt H28. The HTML reader now stores the 36 statement tables as grids. All 103 passages stayed in search.
- Cash and cash equivalents is `$5,139.9 | $7,842.7 | $6,304.7` under October 31, 2026, November 1, 2025, and January 31, 2026.
- The receivables allowance stays in the row label (`$0.5`, `$0.9`, and `$4.2`). The balances are `55.7 | 54.5 | 45.0` in those date columns.
- The inline XBRL header is left out of the extract. No passage contains `us-gaap:` or `xbrli:`.
- The word `(unaudited)` is stuck on the front of the balance-sheet date line, so that header line has one more cell than the separator under it. The amount rows still have one cell per date.
- The package title came out as "Untitled Knowledge Base." Nothing was left out of search.

## Sources

- **Primary:** GameStop Corp., Form 10-Q, period ended October 31, 2026. CIK 0001326380. Accession 0001326380-26-000075.
- File as milled: `https://www.sec.gov/Archives/edgar/data/1326380/000132638026000075/gme-20261031.htm`

## License / rights

The text is GameStop Corp.'s public EDGAR submission. Filing on EDGAR makes the document public. It does not make the prose a US government work, and this package does not claim a copyright license from the company.

- Public gallery is off.
- The EDGAR HTML remains the system of record.
- Figures here are a reading of that HTML. Check the filing on sec.gov before relying on a number.

## How to use

1. Unzip `GME_10Q_20261031_Sample_portable.zip`.
2. Read a statement row as the label, then one amount under each date in the header.
3. On the balance sheet, ignore the stray `(unaudited)` at the start of the date line. The three amounts still follow the three dates.
4. The assistant is not bundled.

## Feedback

Open an issue on [kbmill-brick-library](https://github.com/CMiller56/kbmill-brick-library) with the package name and the question that failed.

Milled 2026-12-08. Stamp: sample. The plant receipt that still prints a $10 list price was left out of this public copy.
