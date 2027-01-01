
# Mohamed Nabel Abdeldayem

## Procurement & Operations Professional | Oil & Gas | Business Process Automation | Python & MIS

## About Me

Procurement and operations professional with over 14 years of combined experience across procurement, financial services, branch management, and business operations, including experience in the Oil & Gas industry.

I combine practical business experience with Python development to build solutions that simplify operational workflows, improve financial tracking, and support purchasing decisions.

My projects are personal initiatives inspired by real-world business challenges.

Portfolio website: [mohamed-nabel.pages.dev](https://mohamed-nabel.pages.dev/)

## Professional Expertise

- Procurement & Local Sourcing
- MRO Procurement
- Supplier Evaluation & Cost Analysis
- Supply Chain Operations
- Petty Cash & Financial Reconciliation
- Fleet & Maintenance Management
- Business Process Automation
- Branch & Operations Management

## Technical Skills

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PySide6](https://img.shields.io/badge/PySide6-41CD52?style=flat-square&logo=qt&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![OpenPyXL](https://img.shields.io/badge/OpenPyXL-217346?style=flat-square&logo=microsoftexcel&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Ruff](https://img.shields.io/badge/Ruff-D7FF64?style=flat-square&logo=ruff&logoColor=black)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

- Python Fundamentals & OOP
- Flask & SQLite
- PySide6 (Qt), CustomTkinter & Tkinter
- OpenPyXL & Excel Automation
- Testing with pytest & Code Quality with Ruff
- JSON Data Management
- Git & GitHub, including GitHub Actions workflows

## Featured Projects

### 01. Integrated Operations Workspace - Web Edition

An integrated procurement, finance, and fleet management system covering material requests, supplier quotations, approval workflows, purchasing, receiving, a petty cash fund, and operational reporting.

Version 4.0.0 rebuilt the workflow around seven roles, from the employee who asks for material to the CEO, and added quotations with price comparison, a spending limit, and expense reports. Version 4.1.0 opens it to visitors: pick a role and look around.

**Technologies:** Python, Flask, SQLite, HTML, CSS, JavaScript, OpenPyXL

**Current Version:** V4.1.1 - Public Demo, read-only on sample data (no password needed)

[Open Live Demo](https://mohamednabel91.pythonanywhere.com/?from=github) |
[View Project Showcase](https://github.com/mohamednabel91/operations-financial-erp-showcase)

---

### 02. Integrated Operations Workspace - Desktop Edition

A Python and SQLite desktop application for petty cash management, procurement expense tracking, invoice processing, fleet maintenance, financial reconciliation, and automated Excel reporting.

Version 4.1.1 moves the app to a new Qt interface with a compiled Windows build, and a free demo is available to download and try.

**Technologies:** Python, PySide6 (Qt 6), SQLite, OpenPyXL, Nuitka, Inno Setup

**Latest Release:** V4.1.1 - Qt Edition, free demo

[View Project Showcase](https://github.com/mohamednabel91/integrated-operations-workspace-desktop) |
[Download Demo](https://github.com/mohamednabel91/integrated-operations-workspace-desktop/releases/tag/v4.1.1)

---

### 03. QR Studio - Desktop QR Code Toolkit

An open-source Python desktop application for generating,
customizing, and scanning QR codes, with Excel batch
processing and command-line support.

**Key Features:**

- Multiple QR code types and custom branding
- PNG and SVG export
- QR code scanning from images
- Excel batch generation
- Command-line interface (CLI)
- Read-back check that decodes each QR code before export
- Style presets: save colors, resolution and logo, and reuse them with one click
- Offline processing
- Standalone Windows executable
- Automated testing and GitHub Actions CI

**Technologies:** Python, PySide6, OpenCV, OpenPyXL, PyInstaller

**Latest Release:** V1.2.1 - Style Presets and the new About logo

**License:** MIT

[View Repository](https://github.com/mohamednabel91/qr-studio) |
[Download Windows Release](https://github.com/mohamednabel91/qr-studio/releases/tag/v1.2.1)

---

### 04. Supplier Quote Comparison Tool

A Python procurement tool that compares supplier quotations by total landed cost and delivery lead time, ranks the suppliers, and shows the potential savings.

Version 1.8.0 added a desktop app that walks through quotes, conditions and results in three steps, version 1.9.0 added a PDF report ready to send for approval, and version 1.10.0 adds a commercial comparison matrix for payment terms, Incoterms and warranty. The terminal tool still works the same way.

**Key Features:**

- Desktop app with a three-step flow and Light and Dark themes
- Total landed cost per supplier (unit price × quantity + delivery)
- Quotes in any currency, compared in KWD
- Weighted scoring by request priority: Normal (70% price, 30% lead time), Urgent (40/60), or custom weights
- Eligibility filters: expired quotes and quotes over the maximum lead time are left out before ranking, with a report of who was excluded and why
- Supplier ranking, cheapest and fastest options, and savings vs. the highest quote
- Excel import: the tool creates a quote template, you fill it in, and it reads it back, with row-by-row validation
- Excel report export with live formulas
- Commercial comparison matrix: payment terms, delivery terms (Incoterms), warranty and notes for every offer, with its own Excel export
- PDF report: conditions, summary, ranking, excluded offers with their reasons, and exchange rates on one page, with Arabic supplier names supported
- Automated tests, with Ruff and pytest running on Windows and Ubuntu through GitHub Actions

**Technologies:** Python, PySide6 (Qt 6), OpenPyXL, fpdf2, pytest, Ruff, GitHub Actions, CLI

**Latest Release:** V1.10.1: Commercial Comparison Matrix, with sidebar and About fixes

[View Repository](https://github.com/mohamednabel91/supplier-quote-comparison) |
[Release Notes](https://github.com/mohamednabel91/supplier-quote-comparison/releases/tag/v1.10.1)

---

### 05. OpenPurchaseKit

Open-source tools for procurement teams that run on your own computer. The first one is an invoice checker: it reads a supplier invoice list in CSV or Excel and reports possible duplicates, the same reference with a different amount or currency, and references that differ only in case, spaces, dashes, slashes or dots. Every row in the report has a reason, so a person can review it and decide.

The project is open to contributors, and code from two of them is already merged.

**Technologies:** Python, OpenPyXL, pytest, Ruff, GitHub Actions, CLI

**Current Version:** V0.2.0, in development

**License:** MIT

[View Repository](https://github.com/mohamednabel91/openpurchasekit) |
[Contributing Guide](https://github.com/mohamednabel91/openpurchasekit/blob/main/CONTRIBUTING.md)

---

### 06. Password Studio

A free, open-source desktop password generator with a clean Qt interface. It makes random passwords or passphrases of 4 to 10 random words. Passwords are copied to the clipboard and cleared from it automatically, and the Recent list is kept in memory only.

**Technologies:** Python, PySide6 (Qt 6), Nuitka

**Latest Release:** V1.2.2: Passphrase Mode and a clearer About window, Windows download with SHA-256 checksums

**License:** MIT

[View Repository](https://github.com/mohamednabel91/password-studio) |
[Download Windows Release](https://github.com/mohamednabel91/password-studio/releases/tag/v1.2.2)

---

### 07. Flower Shop POS & CRM System

A desktop business application for a made-to-order flower shop: custom floral orders, customer history, one-click reorder, flexible discounts, PDF invoices, and daily and monthly Excel summaries, with a light and a dark theme.

The source code is private. The repository is a showcase with screenshots and demo data.

**Technologies:** Python, Desktop GUI, PDF & Excel Automation

**Current Version:** v3.1.0

[View Project Showcase](https://github.com/mohamednabel91/Flower-Shop-POS-CRM-System)

---

### 08. Python Learning & Business Automation Projects

A collection of practical Python projects and exercises focused on procurement, supply chain logic, modular programming, and business process automation.

Selected projects include:

- Two-Stage Vendor Evaluation
- Multi-SKU Inventory Management
- Procurement & Supply Chain Exercises

**Technologies:** Python, OOP, JSON

[Explore Repository](https://github.com/mohamednabel91/Python-Beginner-Projects)

Smaller terminal games and tools are collected in **Python Practice Lab**: Hangman, a secure Password Generator with unit tests, Rock-Paper-Scissors, and a To-Do List with JSON storage.

[Explore Practice Lab](https://github.com/mohamednabel91/python-practice-lab)

---

### 09. Dragon Battle

A side project away from procurement: a turn-based boss-fight game for the terminal. Pick one of three heroes, beat three bosses in a row, and choose an upgrade between stages. Bosses show their next move, so each turn is a choice between attacking, healing and defending.

**Technologies:** Python, pytest, Ruff, GitHub Actions

**Latest Release:** V1.0.1 - Play again after a win or a loss

**License:** MIT

[View Repository](https://github.com/mohamednabel91/dragon-battle) |
[Release Notes](https://github.com/mohamednabel91/dragon-battle/releases/tag/v1.0.1)

## Open Source Contributions

Seventeen pull requests merged: twelve into the Bite and Trawl developer-tools projects, four into [OfinTech Desk](https://github.com/OfinTech/ofinTech-Desk), an open-source workspace for finance and accounting teams, and one into [ecx](https://github.com/saksham10arora-dotcom/ecx).

The Bite and Trawl ones are mostly small GitHub Actions robots written in Python, each with an off switch and offline tests. Their repositories are currently unavailable on GitHub, so the merged code is kept in my fork: [mohamednabel91/bite](https://github.com/mohamednabel91/bite).

- Three-decimal currencies (OfinTech Desk, [#324](https://github.com/OfinTech/ofinTech-Desk/pull/324)): the financial statements, the budget, the ageing, the forecast and the assistant's answers now keep the third decimal of KWD, BHD, JOD and OMR.
- Windows tests in CI (OfinTech Desk, [#283](https://github.com/OfinTech/ofinTech-Desk/pull/283)): the engine's whole test suite now runs on Windows for every pull request. Running it there led to two fixes in the engine: messages of a conversation saved in the same clock tick keep their order, and read-only tools no longer open more database connections than they need.
- Engine tests on Windows (OfinTech Desk, [#281](https://github.com/OfinTech/ofinTech-Desk/pull/281)): fixed the 11 engine tests that failed on Windows.
- Arabic figures (OfinTech Desk, [#280](https://github.com/OfinTech/ofinTech-Desk/pull/280)): the check that compares an answer's figures with their source now reads Arabic and Persian digits, and thousand, million and billion written in Arabic.
- Unclosed files fix (ecx, [#211](https://github.com/saksham10arora-dotcom/ecx/pull/211)): the usage hook and the doctor script now close every file they open, with two tests that fail on the old code.
- Rival watch (bite): a weekly robot that checks the latest release of four mutation-testing tools (mutmut, Cosmic Ray, StrykerJS and PIT) and keeps the result on its own branch.
- Asset librarian (bite): keeps one list of every asset with its source and license, builds `CREDITS.md` from it, and fails a check when the list is stale or an asset is missing.
- Contributor scout (bite): a weekly robot that counts which languages the people around the three repos write in, so the starter shelf can offer matching tasks.
- Backup bundles (bite): bundles bite, trawl and past-forever every week and checks each bundle by restoring it.
- Restore drill (bite): every quarter, restores the newest bundles, runs `git fsck` and runs each repo's own tests. A follow-up runs those tests with the scratch virtualenv first on `PATH`.
- Dependency license check (bite): checks the license of every installed package against an allowed list, fails on a disallowed one, and writes a shields.io badge file.
- Tech-debt scout (bite): finds the longest function with `ast` and files an issue for it. A follow-up makes it skip functions whose issue was closed recently.
- Flaky-test hunter (trawl): runs the suite three times each night and files one starter issue per flaky test.
- `trawl run --trace` (trawl): shows the stack after every word.
- Machine Room fix: a run GitHub never gave a machine is no longer reported as a broken robot.

I also found and reported a Windows virtual-environment bug in Bite, which the maintainer fixed.

I'm now contributing to OfinTech Desk.

## Currently Learning

- Advanced Python Development
- Debugging & Test-Driven Development
- Database Design & SQL
- Software Architecture
- Business Application Development

## Professional Interests

Procurement Technology | Digital Transformation | ERP Systems | Business Process Automation

---

Building practical software solutions through business experience and continuous learning.
