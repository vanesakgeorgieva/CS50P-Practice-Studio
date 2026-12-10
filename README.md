# CS50P Practice Studio

An interactive, single-page web application for practicing **Harvard's CS50P (Introduction to Programming with Python)**—featuring a **procedural generator of 100% original tasks** across Weeks 0–8, progressive hints, and an embedded **in-browser Python 3.12 runtime** powered by Pyodide.

![Python 3.12](https://img.shields.io/badge/Python-3.12%20(Pyodide)-3776AB?logo=python&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-CDN-06B6D4?logo=tailwindcss&logoColor=white)
![Single File](https://img.shields.io/badge/Architecture-Single--File%20HTML-A51C30)
![CS50P](https://img.shields.io/badge/Curriculum-CS50P%20Weeks%200--8-A51C30)

---

## Why CS50P Practice Studio?

Once you finish a CS50P problem set, repeating the exact same prompts doesn't build new problem-solving reflexes. **CS50P Practice Studio** solves this by synthesizing **fresh, original CS50P-style coding challenges on demand**—complete with randomized rules, thresholds, datasets, virtual files, tailored hints, and automated `check50`-style verification—all running 100% client-side in your browser with zero backend required.

---

## Key Features

- **Procedural Original Task Generator (Weeks 0–8):** 27 distinct problem archetypes (3 per week) that generate endless parameterized variants—none copied from the official Harvard problem sets.
- **In-Browser Python 3.12 Runtime:** Powered by [Pyodide](https://pyodide.org/) WebAssembly so you can write, run, and test real Python code directly in the browser.
- **Automated `check50`-Style Test Harness:** Instant `:)` / `:(` feedback with expected-vs-actual diffs, including **mutation testing** for Week 5 Unit Tests and **in-memory virtual files** for Week 6 File I/O.
- **3-Tier Progressive Hints & Reference Solutions:** Reveal conceptual nudges, algorithmic strategies, and implementation blueprints one step at a time, plus an optional reference solution viewer.
- **Built-In Code Editor Ergonomics:** Synchronized line numbers, 4-space `Tab` indentation, smart auto-indent after `:`, `Ctrl+Enter` / `Cmd+Enter` to run, simulated `stdin`, and Dark/Light mode.
- **Local Progress Tracking:** Automatically tracks solved challenges per week and total solved count in `localStorage`.

---

## Curriculum Coverage (Weeks 0–8)

| Week | CS50P Topic | Procedural Task Archetypes |
| :--- | :--- | :--- |
| **Week 0** | Functions & Variables | String Normalization Sluggers, Arithmetic & Rounding Estimators (EV / Cloud / Print), Slicing & F-String Badge IDs |
| **Week 1** | Conditionals | Tiered Fee Calculators, Compound Boolean Ticket Triage, Chained Range Latency Graders |
| **Week 2** | Loops | Rotational Shift Ciphers, Stateful Arcade Stream Simulators, Hardware Serial Checksum Validators |
| **Week 3** | Exceptions | Delimited Tab Splitters (`ZeroDivisionError` / `ValueError`), Strict Config Parsers, Resilient Telemetry Batch Cleaners |
| **Week 4** | Libraries | `random` Voucher Generators, `statistics` Metric Summaries, `datetime` Business Deadline Schedulers |
| **Week 5** | Unit Tests | Mutation-Tested Suites for Password Policies, Checkout Discounts, and Keyword Redactors |
| **Week 6** | File I/O | Pre-Loaded Virtual Filesystem: `.log` Level Auditors, `csv.DictReader`/`DictWriter` Filters, `json` Expense Aggregators |
| **Week 7** | Regular Expressions | Strict `re.fullmatch` Validators (SemVer / Hex / Course Codes), `re.findall` Extractors (`@mentions` / Prices), `re.sub` Card Masking |
| **Week 8** | Object-Oriented Programming | Encapsulated Containers with `@property`, Operator Overloading (`__add__` / `__eq__`), Validated Setters & Methods |

You can also select **Random Mix (All Weeks)** to practice topics in an unpredictable order.

---

## Quick Start

Because the entire application lives in a single self-contained HTML file (`cs50p_practice.html`), there is no build step or package installation needed.

### Option 1: Open Locally
1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```
2. Open `cs50p_practice.html` in any modern web browser (Chrome, Firefox, Edge, or Safari), or serve it locally:
   ```bash
   python3 -m http.server 8000
   ```
   Then visit `http://localhost:8000/cs50p_practice.html`.

### Option 2: Deploy to GitHub Pages
1. Rename `cs50p_practice.html` to `index.html` (or link directly to `cs50p_practice.html`).
2. Go to **Settings → Pages** in your GitHub repository and deploy from the `main` branch.

> **Note:** An active internet connection is required on first load to fetch Tailwind CSS, Google Fonts, and the Pyodide WebAssembly Python runtime from their CDNs.

---

## Tech Stack

- **Frontend:** Vanilla HTML5, JavaScript (ES6+), [Tailwind CSS](https://tailwindcss.com/)
- **Python Runtime:** [Pyodide v0.26.1](https://pyodide.org/) (CPython 3.12 compiled to WebAssembly)
- **Typography:** Inter & JetBrains Mono (Google Fonts)

---

## Disclaimer

This project is an independent practice tool created for learners studying Python and Harvard's CS50P curriculum. All generated tasks are original and are **not** affiliated with, endorsed by, or copied from Harvard University or CS50.

---

## License

This project is open source and available under the [MIT License](LICENSE).
