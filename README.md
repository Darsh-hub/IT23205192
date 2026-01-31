# ITPM — Playwright Test Suite

This repository contains Playwright end-to-end tests for the Tamil transliteration web app used in the examples.

## Contents
- Tests: [tests/example.spec.ts](tests/example.spec.ts)
- Playwright HTML report: [playwright-report/index.html](playwright-report/index.html)
- Test results folder: `test-results/`

## Prerequisites
- Node.js (16+ recommended)
- npm

## Install
1. Install dependencies:

```bash
npm install
```

*(The project uses `@playwright/test` as a dev dependency.)*

## Run tests
- Run the full test suite:

```bash
npx playwright test
```

- Run a single spec file:

```bash
npx playwright test tests/example.spec.ts
```

- Run tests headed (open browser windows):

```bash
npx playwright test --headed
```

Optional: add an npm script to `package.json` for convenience:

```json
{
  "scripts": {
    "test": "npx playwright test"
  }
}
```

## View reports
- After a test run, open the HTML report at: [playwright-report/index.html](playwright-report/index.html)
- Or use Playwright's report viewer:

```bash
npx playwright show-report
```

## Notes
- Tests currently target `https://tamil.changathi.com/` and use a single spec file at [tests/example.spec.ts](tests/example.spec.ts).
- If you want me to add a `test` script to `package.json` or expand the README with contribution notes, let me know.
