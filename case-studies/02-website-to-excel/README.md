# Case study 2: product pages on a website become one clean Excel table

> **All data on this page is synthetic or comes from a public practice site** (an invented shop made for tests, and books.toscrape.com, a site built for scraping practice). No real client and no real third-party business site is shown.

## The problem
Someone copies product names, prices and dates from a website into a spreadsheet by hand, every week. It is slow, a price gets mistyped, and nobody notices when the site changes a format or adds a page.

## The input (messy on purpose)
A fictional "Demo Shop": 3 static pages, 31 items, built for this demo.
- Prices written three ways: `$853.90`, `USD 194.88`, `157.04`.
- Dates written three ways: `2026-03-22`, `October 23, 2026`, `8 Oct 2026`.
- Names in lower case, UPPER CASE, with stray spaces.
- Four deliberate problems: a price that reads "call us for price", an item with an empty name, a date that reads "soon", and a product listed twice (items 4, 8, 13 and 16).
- A `robots.txt` that asks robots to stay out of one section (an "internal price list" page). The script reads that file first and does not request the page.

![The shop page as a visitor sees it](images/before-shop-page.png)

## The result
One Excel file with a **Data** sheet, a **Rejected rows** sheet (what was set aside, the reason, and the raw values) and a **Run log** (pages visited, counts, what `robots.txt` said, the checks).

| Items | Count |
|---|---|
| Found on the 3 pages | 31 |
| Duplicate, set aside | 1 |
| Invalid price, set aside | 1 |
| Missing name, set aside | 1 |
| Invalid date, set aside | 1 |
| **Clean rows in the table** | **27** |

Nothing disappears silently: 31 = 27 + 4, and the script checks this itself. Prices are numbers, dates are real dates, names are tidied.

![Before and after](images/before-after-shop.png)
![The Data and Rejected rows sheets](images/after-demo-shop.png)

**A second proof, on a public practice site.** The same script ran on books.toscrape.com, a site made for scraping practice: 5 pages, 100 books, 100 clean, 0 rejected, about 9 seconds. It stopped at the page limit I had set (5 of the site's pages), by design.

![Run on the practice site](images/after-practice-site.png)

## How it works
1. You give me the page address and tell me which fields you need.
2. The script first reads the site's `robots.txt` and obeys it. It waits at least one second between requests and identifies itself openly as a bot, never as a browser.
3. It starts with a small sample (the first 20 items) so you can check the columns before a full run.
4. It cleans every value (prices, dates, spaces, case) and sets aside bad rows and duplicates with a reason.
5. It writes one formatted `.xlsx` and checks that items found = clean + rejected. You can re-run it whenever the page changes.

## What the client provides
The page address(es); the columns you want and one example row you expect; a written statement that you are allowed to collect and use this data (I also read the site's terms and `robots.txt` myself before I start, and I decline if they forbid it); and whether you have Python. If not, I can run the script myself and send you the file (a "managed run").

## Time to deliver
Quoted per job after I see the pages. For a basic job the planned range is 3 to 5 calendar days (proposed, not yet measured on a real client job).

## What is not covered
Pages that need JavaScript to show their data, pages behind a login, and sites with anti-bot protection: I decline these. Sites whose terms forbid collecting the data. Personal data about people. One site per setup. Following only "next page" links. Scheduled runs, hosting and sending the file by e-mail. If the site changes its layout later, that is a new job.

## Where the numbers come from
- The shop is a fictional site served from a local test server; the 27 + 4 result is a run in a test environment (sandbox) on those three pages. The `Source URL` column in that sample shows the address of the test server.
- The practice-site run (100 books) was made on the author's phone (Pydroid 3, Python 3.13.2). I checked the file afterwards: 100 different titles and links, prices 10.16 to 58.11, the first row matches the live page.
- 133 automatic checks passed on the phone (Python 3.13.2). They cover: robots.txt rules, the pause between requests, retries, the page limit, the cache, and the totals against known correct answers. A separate test in the sandbox broke the code in 18 deliberate ways (for example: ignore `robots.txt`, skip the pause); the checks caught all 18.
- One of those checks found a real problem on the phone: the robots parser built into Python 3.13.2 ignores `*` and `$` wildcards, so a page the site asked robots to avoid could have been requested. I wrote my own parser and re-ran the checks.
- **Not tested:** a live site with a real `robots.txt` (the practice site has none; this path is tested only on the local test server); all 50 pages of the practice site; sites with JavaScript; desktop Excel on Windows or Mac; any real client site. Time saved is not claimed.

## How the work is done
I run each project and decide what gets built. AI writes the code; I test every result myself against criteria we agree in writing.

## Files in this case study
`samples/shop-page1.html`, `samples/shop-page2.html`, `samples/shop-page3.html` (the three input pages; GitHub shows their source, download one to open it in a browser), `samples/demo-shop.xlsx` (the result) and `samples/books-practice-site.xlsx` (the practice-site run).

---
Contact: https://github.com/TecMecLab (project contact)
