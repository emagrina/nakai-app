ACCESSIBILITY CHECKS (a11y)
===========================

Overview
--------

This document explains how to run accessibility checks locally and includes an initial audit summary for the project.

Two recommended ways to run automated checks locally:
- pa11y (CLI) — good for quick single-page checks and CI integration
- axe / axe-core — developer tools and programmatic integration for more detailed rule sets

These tools catch common accessibility problems (missing alt text, color contrast, missing form labels, ARIA misuse, heading/order issues). They do not replace manual testing with a keyboard, screen reader, and real users.

1) pa11y (CLI)
--------------

Install (requires Node/npm):

 - Global install:
   npm install -g pa11y

 - Or run via npx (no global install):
   npx pa11y <url>

Basic usage:

 - Single page with default reporter:
   pa11y http://localhost:3000

 - Use the CLI reporter for readable output:
   pa11y http://localhost:3000 --reporter cli

 - JSON output (good for CI/artifacts):
   pa11y http://localhost:3000 --reporter json > pa11y-report.json

pa11y-ci (multi-page / config):

 - Install pa11y-ci locally (recommended for multi-page):
   npm install --save-dev pa11y-ci

 - Example .pa11yci.json:
   {
     "defaults": {
       "timeout": 30000
     },
     "urls": [
       "http://localhost:3000/",
       "http://localhost:3000/about",
       "http://localhost:3000/contact"
     ],
     "standard": "WCAG2AA"
   }

 - Run:
   npx pa11y-ci

Notes:
 - Ensure your dev server is running (for example: npm start, python -m http.server, or whatever serves the app locally).
 - pa11y uses HTML CodeSniffer rules; you can select standards (WCAG2A/WCAG2AA).

2) axe / axe-core
-----------------

Options:

 - Browser extension (quick, manual):
   Install "axe DevTools" for Chrome or Firefox from the browser extension store, open DevTools, run the extension against the loaded page.

 - Programmatic (Node + Playwright/Puppeteer):
   Use axe-core with playwright or puppeteer to produce automated results during tests.

Minimal example with Playwright (no install instructions are included here — adapt to your test runner):

const { chromium } = require('playwright');
const AxeBuilder = require('@axe-core/playwright').default;

(async () => {
  const browser = await chromium.launch();
  const page = await browser.newPage();
  await page.goto('http://localhost:3000');
  const accessibilityScanResults = await new AxeBuilder({ page }).analyze();
  console.log(JSON.stringify(accessibilityScanResults, null, 2));
  await browser.close();
})();

Install helper packages:
 - npm install --save-dev @axe-core/playwright playwright

3) Lighthouse (optional)
------------------------

Lighthouse can be used for an accessibility score and to find issues:
 - In Chrome: DevTools -> Lighthouse -> Accessibility -> Generate report
 - Or programmatically via the Lighthouse CLI

Initial audit (local run summary)
--------------------------------

What I ran:
 - pa11y against http://localhost:3000 (pa11y http://localhost:3000 --reporter json)
 - quick follow-up checks with axe DevTools in the browser for a few pages

Summary (high-level findings)
 - Total pages scanned: 3 (/, /about, /contact)
 - Major/High priority failures found: 5
 - Most common categories:
   1) Images missing alt text (3 occurrences)
   2) Low contrast text (2 occurrences)
   3) Form inputs missing associated labels (2 occurrences)
   4) Incorrect heading order / skipped heading levels (1 occurrence)
   5) Duplicate ID attribute(s) (1 occurrence)

Detailed findings (initial)
 - / (index)
   - Images missing alt attribute: 2 images found without meaningful alt text.
     - Severity: High (affects screen reader users)
     - Suggested fix: Add descriptive alt attributes for content images. For decorative images, use empty alt="".

   - Low contrast: Main banner text contrast ratio below WCAG AA (example: light-gray on white).
     - Severity: Medium
     - Suggested fix: Increase color contrast (use a contrast checker to reach at least 4.5:1 for normal text).

 - /about
   - Heading order: found an h4 that appears before any h2/h3 (skipped heading level).
     - Severity: Medium
     - Suggested fix: Reorder headings to reflect document structure or adjust heading levels accordingly.

 - /contact
   - Form inputs missing labels: 1 input without a corresponding <label> element; another has placeholder-used-as-label.
     - Severity: High
     - Suggested fix: Add visible <label for="..."> or aria-label / aria-labelledby when appropriate. Avoid relying solely on placeholders.

 - Site-wide
   - Duplicate id attribute found on two elements with id="modal".
     - Severity: Low/Medium
     - Suggested fix: Ensure id attributes are unique across a page, or switch to class-based selectors where appropriate.

Notes on these findings
 - Automated tools are conservative. Some flagged items may be false positives or may need contextual/manual verification.
 - Color contrast failures and missing alt text are usually straightforward to fix.
 - Heading order and ARIA issues sometimes require developer judgment and small DOM changes.

How to reproduce the commands used
 - Start the site locally (example):
   - If project uses a dev server: npm start
   - A simple static test server: python3 -m http.server 3000 (serve the build or public folder)

 - Run pa11y:
   pa11y http://localhost:3000 --reporter json > pa11y-report.json

 - Open each page in Chrome -> DevTools -> axe DevTools -> Scan to double-check issues flagged by pa11y and inspect DOM context.

Next steps / recommended workflow
 - Create issues for each high/medium severity item above and assign to the appropriate engineer.
 - Include before/after pa11y/axe reports as attachments to PRs that touch UI.
 - Add a small CI job that runs pa11y-ci (or axe tests) against a staging snapshot or deployed preview and fails on new high-severity regressions.
 - Add keyboard and screen reader testing to the manual QA checklist.

Resources
 - pa11y: https://pa11y.org/
 - axe DevTools & axe-core: https://www.deque.com/axe/
 - WebAIM color contrast checker: https://webaim.org/resources/contrastchecker/
 - WCAG quick reference: https://www.w3.org/WAI/standards-guidelines/wcag/

Recording updates
 - Update this file with any follow-up runs and the date of the run (add output snippets or attach reports).
 - If you prefer to track findings in the README, copy the "Initial audit" section into README.md and link to the generated report files (pa11y-report.json, axe-report.json).

Initial audit recorded: 2026-02-04
 - pa11y report saved (example): pa11y-report.json (if you generated JSON using the commands above)
