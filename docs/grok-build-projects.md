# Built with Grok Build

[Grok Build](https://grok.com) is xAI's cloud coding agent. Several tools that feed the SET desk — and one side project — were built or improved in Grok Build sessions. Most of that code lives in private repositories. This page describes the work; it links a repository only when that repository is public.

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

## นับจาน Midori (Katsu Midori plate counter) — private repo

A Grok Build web app for counting conveyor-sushi plates at Katsu Midori and tallying the bill. The user taps plate colors and patterns; the app computes the total, adds VAT, can split a bill, and keeps a meal history (on the device, or synced when signed in).

Stack: TypeScript, React, Vite, TanStack Router, and Tailwind CSS, with optional account sync. The project files include the Grok Build sandbox contract, so this was built as a Grok Build app. The repository is private. A public live URL was not verified at the time of writing.

## กาลทัศน์ (Kalathat)

A Thai-named project the owner asked to include. A source repository was not found under names such as kalathat, kaltat, or timeline in the GitHub account (public and private), or in the Cursor Origin namespace that was checked. No purpose, stack, or live URL can be described from those sources.
