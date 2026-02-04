# Project README

## Goal

This repository contains a static web project (HTML, CSS, and optional JavaScript) intended to be served as a simple front-end website. The primary goal is to provide accessible, linted, and easy-to-preview static pages that can be iterated on and deployed to any static hosting service.

## Preview / Local development

You can preview the site in one of several simple ways:

- Open the entry file directly:
  - Open `index.html` in your browser (double-click or use "Open File").
  - This works for basic static pages but some features (fetch, modules) may require a real HTTP server.

- Serve with Python (works without extra dependencies):
  - Python 3: `python -m http.server 8000`
  - Then open http://localhost:8000 in your browser.

- Serve with Node (if you have Node.js installed):
  - Using the `serve` package without installing globally: `npx serve .`
  - Or install `serve` globally: `npm i -g serve` then `serve .`

- Live reload / tooling:
  - If you prefer live-reloading, use tools like `live-server` or an editor extension that provides a dev server.

Choose the method that matches your environment.

## CI status

This repository does not include a CI workflow by default. To add continuous integration, consider:

- GitHub Actions: create `.github/workflows/ci.yml` and run linting and accessibility checks on pull requests.
- Example checks to include:
  - HTML/CSS/JS linting (HTMLHint, Stylelint, ESLint)
  - Automated accessibility audits (a11y-ci, axe-core, Lighthouse)

Resources:
- GitHub Actions docs: https://docs.github.com/actions
- Example a11y CI project: https://github.com/eburns/a11y-ci

## Linting and formatting

This project doesn't assume a particular toolchain. Recommended tools:

- HTMLHint — HTML linting: https://htmlhint.com/
- Stylelint — CSS/SCSS linting: https://stylelint.io/
- ESLint — JavaScript linting: https://eslint.org/
- Prettier — Code formatter: https://prettier.io/

You can run many of these via `npx` without installing globally, for example:

- `npx htmlhint "**/*.html"`
- `npx stylelint "**/*.css"`
- `npx eslint "**/*.js"`

Add configuration files (e.g. `.eslintrc.json`, `.stylelintrc`, `.htmlhintrc`) at the repo root to enforce project rules.

## Accessibility

Accessibility (a11y) is important. Manual and automated checks are recommended:

- Use Chrome DevTools Lighthouse (Audits) to run performance and accessibility reports.
- Use the axe DevTools browser extension for detailed accessibility testing: https://www.deque.com/axe/
- Follow the Web Content Accessibility Guidelines (WCAG): https://www.w3.org/WAI/standards-guidelines/wcag/

Automated tools are useful but do not replace manual testing with keyboard navigation, screen readers, and real users.

## Contributing

Contributions are welcome. Suggested guidelines:

1. Fork the repository and create a feature branch: `git checkout -b feat/my-change`
2. Make small, focused commits with clear messages.
3. Run linting and accessibility checks locally before submitting a pull request.
4. Open a pull request describing the change and include screenshots or steps to reproduce if applicable.

If you want to add CI, tests, or a code of conduct / contributing guide, please add:

- `.github/workflows/ci.yml` (CI configuration)
- `CONTRIBUTING.md` (contribution guidelines)
