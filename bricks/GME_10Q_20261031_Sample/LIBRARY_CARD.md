# GameStop Corp. Form 10-Q, period ended October 31, 2026

**Package id (folder):** `GME_10Q_20261031_Sample`
**Chunks:** 109
**Left out of search / exclude_from_rag:** 0
**Package:** `GME_10Q_20261031_Sample_portable.zip` (502 KB)
**Search smoke:** PASS
**Public gallery:** **no**
**Family:** document_sample
**Rights class:** company SEC filing
**Snapshot:** 2026-12-08
**Job:** `mfg-02fecf0da1`

## Purpose

A sample of one multi-table SEC filing: GameStop Corp.'s Form 10-Q for the quarterly period ended October 31, 2026, filed December 8, 2026. The source is the company's HTML submission on EDGAR. The feed stamp is `sample`.

This is the company's filing. It is not a work of the United States government, and it is not in the public gallery.

## What this run showed

- The HTML reader returned the words and the figures. All 109 passages stayed in search.
- The source file has 36 HTML tables. None of them is stored as a grid. A balance-sheet row is the label and then the amounts in date order. The three dates sit on one line above the rows: October 31, 2026, November 1, 2025, and January 31, 2026. Cash and cash equivalents is then `$ 5,139.9 $ 7,842.7 $ 6,304.7`.
- A row whose label already contains figures mixes those figures with the column amounts. Receivables are described as net of an allowance of $0.5, $0.9, and $4.2, and the balances 55.7, 54.5, and 45.0 follow in the same stream.
- One passage (`chunk-0001`) is the inline XBRL header: context names, units, and `us-gaap:` members. It is in search.
- The package title came out as "Untitled Knowledge Base." The plant recorded title shred and math-display shred. Nothing was left out of search.

No separate filing reader was added for this cut.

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
2. Treat `chunk-0001` as filing machinery, not as a financial statement.
3. Read a statement row as label, then amounts in the date order printed above that statement.
4. The assistant is not bundled.

## Feedback

Open an issue on [kbmill-brick-library](https://github.com/CMiller56/kbmill-brick-library) with the package name and the question that failed.

Milled 2026-12-08. Stamp: sample. The plant receipt that still prints a $10 list price was left out of this public copy.
