# Playwright Framework Practice

A small Playwright practice project with browser tests and examples of working with the Playwright browser, context, and page APIs.

## Requirements

- Node.js (LTS recommended)
- npm

## Setup

Install the project dependencies and the Chromium browser:

```bash
npm ci
npx playwright install chromium
```

## Run the tests

Run the Playwright Test suite:

```bash
npx playwright test
```

The tests use the Chromium project configured in [`playwright.config.ts`](playwright.config.ts). They visit public websites, so an internet connection is required.

To open the latest HTML report after a run:

```bash
npx playwright show-report
```

## Examples

The `tests` directory contains:

- `01_exampls.spec.ts` and `example.spec.ts` — basic assertions against Playwright's documentation site.
- `04_tta_verify.spec.ts` — a navigation example for The Testing Academy.
- `02_multiple_context.ts` — an example creating separate browser contexts.
- `03_normal_pw.ts` — an example using the browser, context, and page APIs directly.

The Playwright Test runner discovers the `*.spec.ts` files by default. `playwright-report/` and `test-results/` are generated output and are excluded from Git.

## Continuous integration

The GitHub Actions workflow in `.github/workflows/playwright.yml` installs dependencies and browsers, runs the test suite on pushes and pull requests to `main` or `master`, and uploads the HTML report.
