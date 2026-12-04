<div align="center">
  <img src="https://ardabolukbasi.com/portfolio/crow-mark.webp" width="88" alt="Crow logo" />
  <h1>Crow</h1>
  <p>Broken-link auditing and visual evidence for content-heavy websites.</p>
</div>

## Evidence board

![Crow evidence board showing broken-link findings and screenshots](https://ardabolukbasi.com/portfolio/crow-board.webp)

Each card groups a broken target with its source pages, link text, and screenshot evidence. Reviewers can add notes and track fixes on the same board.

## How it works

1. **Start a scan.** Crawl internal links up to a set depth, import URLs from a sitemap or feed, or paste a URL list.
2. **Check links.** Crow confirms 404 and 410 results, records access restrictions such as 403 separately, and applies fixed or adaptive request limits.
3. **Review the evidence.** Open a card to see where the affected link appears, capture a new screenshot, or mark the finding as fixed.
4. **Share the results.** Export findings to Excel. Admin, operator, and viewer roles support team workflows, and the audit log records who changed what and when.

## Architecture

| Layer | Technology |
| --- | --- |
| API and background workers | Python, FastAPI, asyncio, aiohttp |
| Browser capture | Playwright, Chromium |
| Persistence and job queue | PostgreSQL, SQLAlchemy |
| Interface and Excel reporting | Vanilla JavaScript, openpyxl |

Developed by **Arda Bölükbaşı**. The application source is private.


## Demo video

Crow walkthrough · 1 min 20 sec



https://github.com/user-attachments/assets/92d9e83f-c9ad-4e69-bf5e-70c7f3b6fdb4

