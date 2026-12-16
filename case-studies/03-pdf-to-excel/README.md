# Case study 3: supplier PDFs in different layouts become one Excel table, with an accuracy report

> **All data on this page is synthetic** (invented companies, invented numbers, PDFs made by a script, with the correct answers known in advance). No real client or real document is shown.
> **Accuracy figures here come from rules tuned on synthetic files; they are not a promise for your files.**

## The problem
Supplier invoices and price lists arrive as PDFs, each supplier with its own layout. Someone retypes the lines into Excel. A smudged digit or a wrong decimal comma slips in, and nobody knows which numbers to trust.

## The input (messy on purpose)
16 PDF documents, all with a text layer (selectable text), in 5 layouts:
- US invoices (5): dates like `11/29/2024`, amounts like `$1,108.80`.
- EU invoices (4): dates like `22.10.2024`, amounts like `1.685,80`, currency written as text (EUR, CHF).
- Compact receipts (3): dates like `November 18, 2024`, currency only in the total line (GBP, USD).
- Price lists (3): no quantities, ISO dates or `1 Dec 2024`, `$` or `£` prices.
- One delivery note in a layout the setup does not know (it must be rejected, not guessed).

Also: descriptions that wrap onto a second line, and one invoice with 34 lines over 2 pages. **Five values are damaged on purpose:** a total printed as `$ ##,###.##`, an impossible date `31.02.2024`, a smudged document number `INV-10?7`, a smudged amount `3?.50` and a smudged price `£1?.40`.

![Three of the 16 PDFs](images/before-pdfs.png)

## The result
One Excel file with five sheets: **Data** (one row per line item, with the document fields repeated), **Documents** (one row per PDF: totals, how many lines were delivered, a confidence %, and a status `ok` / `review` / `rejected`), **Rejected rows** (everything that was not delivered, with the raw text and the reason), **Accuracy** and a **Run log**.

| PDFs | Count |
|---|---|
| In the folder | 16 |
| Rejected: unknown layout, with a reason | 1 |
| Read and marked `ok` | 10 |
| Read, marked `review` (a damaged value inside) | 5 |
| Line items delivered to `Data` | 112 |
| Line items not delivered, listed with a reason | 2 |
| Document fields left empty, listed with a reason (total, date, document number) | 3 |

A damaged value is **left empty and listed, never guessed**. When one line of a receipt is unreadable, the document is also flagged because the delivered lines add up to 433.50 while the printed total says 442.10.

![Before and after](images/before-after-pdf.png)
![The Documents and Rejected rows sheets](images/after-documents.png)

### How accurate was it on this demo set
Every extracted field was compared with the known correct value: **615 of 615 fields matched, 0 wrong values were passed as correct, all 5 damaged values were flagged, and the document of the unknown type was rejected.**

![The Accuracy sheet](images/after-accuracy.png)

**Rules tuned on synthetic files; not a promise for your files.** The same author wrote the rules and the test files, so 100% was expected. It shows that accuracy is measured and reported, not what your documents will score. On a real job I build the setup on your samples and measure accuracy on files I did not use to write the rules. My own gate before I quote: at least 95% of fields correct **and no wrong value passed as correct**, reported to you before you pay.

## How it works
1. You send sample PDFs of each layout (including the worst-looking one).
2. For each layout I write a short set of rules ("a profile"): where the date, number, lines and totals are, and in which number and date style.
3. The script reads the text of every PDF, picks the layout, cuts out the fields and lines, and cleans the values (dates, money, quantities, currency).
4. Anything it cannot read or does not recognise goes to **Rejected rows** with a reason; each document gets a confidence % and a status.
5. It writes one formatted `.xlsx` and, on a test set with known answers, checks itself and reports the accuracy. No data leaves the computer: there is no AI step and no internet access in this tool.

## What the client provides
3 to 5 sample PDFs per layout, including the worst one; the columns you want, with date, decimal and currency formats; an Excel you made by hand for some of the samples (or you check my sample output); a written statement that I may work with these documents; and whether you have Python (otherwise I can run it myself and send you the file: a "managed run"). Please check first that the text in the PDF can be selected with the mouse: that is what the tool needs.

## Time to deliver
Quoted per job after I see your samples; it depends mainly on the number of layouts. For a basic job the planned range is 3 to 5 calendar days (proposed, not yet measured on a real client job).

## What is not covered
Scanned or photographed documents and handwriting (no text to read; OCR is out of scope). A layout the setup does not know: it is rejected, and a new layout is a new job. Tables inside tables, rotated pages, pages with several columns. Password-protected PDFs. Very large batches (hundreds of PDFs) are untested. Filling in missing values: damaged fields stay empty. A known weak spot: if the **start** of a table row is smudged, its text can be glued to the previous row's description instead of being flagged; that is why the check on your own samples comes first.

## Where the numbers come from
- The 16 PDFs were made by a script, so the correct answer for every field is known. 615 of 615 and the other counts above come from the demo run in a test environment (sandbox: Python 3.13, `pypdf` 6.17.0).
- The automatic self-check (74 checks) passed on the author's phone (Pydroid 3) on 2026-12-15. Its first run on the phone, with an earlier version, failed 1 of 65 checks: a PDF made by another program was not read in the first reading mode. The fix (a new way of reading the text and a stricter automatic choice between ways) was confirmed by the next phone run.
- A test in the sandbox broke the rules on purpose in 6 ways (wrong date order, total taken from the wrong line, a format check removed, one layout deleted, a catch-all layout in front, wrong number style). The Accuracy sheet noticed all 6: five failed the 95% gate, and the sixth listed its mismatches. A seventh test altered one correct answer and the mismatch was listed.
- The whole demo (`make_sample_pdfs.py`, then `pdf_extractor.py`) was also run on the author's phone on 2026-12-16 and gave the same result: 16 documents, 1 rejected, 5 to review, 112 data rows, 6 rejected rows, 615 of 615 fields, 0 false accepts, gate met.
- **Not tested:** desktop Excel on Windows or Mac; real supplier PDFs; scans; Python 3.8; large batches. One invoice written by another PDF program in three different ways was read correctly in the sandbox; PDFs from other programs are unproven.

## How the work is done
I run each project and decide what gets built. AI writes the code; I test every result myself against criteria we agree in writing.

## Files in this case study
`samples/us_invoice.pdf`, `samples/eu_invoice.pdf`, `samples/damaged_receipt.pdf` (three of the 16 inputs) and `samples/pdf_extract_demo.xlsx` (the result of the whole demo set).

---
Contact: https://github.com/TecMecLab (project contact)

