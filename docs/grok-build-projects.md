# Built with Grok Build

[Grok Build](https://grok.com) is xAI's cloud coding agent. Several tools that feed the SET desk — and two side apps — were built or improved in Grok Build sessions. Most of that code lives in private repositories. This page describes the work; it links a repository only when that repository is public.

## Filing intake and conversion

The desk turns company filings into text the bots can read. Two private Python systems work as a pair.

### FolioForge (Filing OS) — private repo

A local filing-operations app. It downloads 56-1 / One Report documents, MD&A, financial statements (including Word and Excel packs), and SET Opportunity Day analyst presentations from official SEC and SET sources into a local inbox, then checks whether due periods are complete. A companion local console reviews what arrived and hands files to the converter.

Stack: Python, a local web dashboard, and retrieval libraries including settfex, requests, Beautiful Soup, and pypdf.

A Grok Build session titled "Set up folioforge environment" set up this environment and its hand-off to the converter.

### PDF pipeline (PDF_Pipeline_Web) — private repo

A standalone local web app that converts Thai-language PDFs, and related Office documents, into Markdown, HTML, and JSON. This is the converter the desk uses on company filings.

Text-layer extraction is preferred when a page is clean. Scanned or garbled Thai pages go through OCR. Engines in use include pdf-inspector, pdfplumber, Typhoon OCR, and Tesseract as a fallback. Long 56-1 / One Report files are processed page by page, with a page cache so a run can resume. An analyst mode can also emit a tighter signal file and an extract file for financial-model work, without re-running OCR.

Stack: Python 3.11+, FastAPI and uvicorn, plus the libraries above. The dashboard is a local web UI; there is also a command-line entry point.

Grok Build sessions titled "สร้างตัวแปลง PDF" (Build a PDF converter) and "Pdf pipeline system" map to this work.

### Follow-up sessions on the same pipeline

These sessions produced pull requests on the private converter repository, so the pull requests are not linked here.

- **Cheap CI** (session title "ปัญหา github"). The pull request would cancel overlapping CI runs on the same branch so frequent commits do not burn extra minutes. It was closed without being merged. The default branch today already runs a lightweight Ubuntu workflow (syntax and unit tests, not the heavy OCR stack) and cancels overlapping pull-request runs.
- **Unified filename standard.** A draft pull request proposed a single filename contract across FolioForge downloads and the converter (ticker, document type, period, fiscal year, language). It was closed while still a draft, and the standalone standardizer from that branch is not on the default branch.
- **Fix Load** (session title "แก้ให้ Load"). This sits in the same filing-intake area as FolioForge's download-and-completeness loop. A distinct pull request or repository under that title was not found.

## Other desk sessions

- **สร้าง Curator** (Build Curator). Listed as a Grok Build project. No repository, module, or document under that name was found in the GitHub account or on Cursor Origin.
- **Investment research data storage.** Listed as a Grok Build project. No repository with that exact name was found, and nearby research-storage work was not verified as the product of that session.
- **Github ส่วนตัว สาธารณะ / Repo ทั้งหมด.** Housekeeping sessions to review which repositories should be private or public. No dedicated code repository was found.

## กาลทัศน์ (Kalathat, "a view of time") — private prototype

A history research app built in Grok Build mode. For any historical event it produces a Thai-language "archive sheet" covering four dimensions — economy, society, politics, and technology — plus an overview, a timeline, and sources.

Work started on Thai history (Sukhothai, Ayutthaya, Rama V, and 1932) and then widened to world history (the Roman Empire, the French Revolution, the Industrial Revolution, the Mali Empire, the Silk Road, and the Meiji era).

The app has a featured library and can research a new topic on demand with a Grok model, showing a progress bar. Results are cached locally in the browser (localStorage) so a topic can be reopened instantly. A read-aloud mode offers voice choice, speed control, and sentence highlighting. An archive sheet can be exported to Markdown for Obsidian, saved through a location picker or the iPad share sheet, or sent to Google Drive. The layout is built for phones and iPad.

Tech: an SSR React app with file-based routing on a Node server. After timeouts on a longer-running model, the app was switched to a faster Grok model. There is no authentication or database yet. Status: private prototype. No public link.

## Midori Tally (นับจาน Midori) — private, unpublished

A Grok Build React app in the style of a POS dish counter for conveyor-belt sushi, built for Katsu Midori. It has twelve plate colors priced from 40 to 180 THB. The user taps plates to tally a bill, with undo, clear, settings, and a view-bill screen. The bill can be split, and a 10% service charge can be applied. A Menu POS mode supports menus from other chains.

The project files also include VAT in the tally, a meal-history view, TypeScript, Vite, TanStack Router, and Tailwind CSS. They include the Grok Build sandbox contract, so this was built as a Grok Build app. Status: private and unpublished. No public link.
