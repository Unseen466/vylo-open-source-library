# Testing & Quality

## 1. Playwright

- **Repository:** https://github.com/microsoft/playwright
- **Description:** Browser automation and end-to-end testing framework. Drives Chromium, Firefox and WebKit through one API; also provides tooling for coding agents.
- **Useful areas:** Verify navigation, search, filters, product detail flows, forms, responsive behaviour, keyboard interaction and regression tests.
- **Technology:** JavaScript / TypeScript, Node.js; supports Playwright Test, CLI, MCP and browser automation.
- **Licence:** Apache-2.0.
- **VYLO use:** High-value testing tool once the prototype has stable interactions. Build tests around real user journeys and important failure states, not only screenshots.
- **Current prototype fit:** Can test the existing HTML site in a browser, but requires a Node-based test setup outside the deployed single HTML file.

## Suggested VYLO smoke-test journeys

- Open the homepage at mobile and desktop widths.
- Search for a product and clear the query.
- Apply and reset filters.
- Open a listing and inspect its gallery.
- Start a seller conversation.
- Validate required form fields and error messages.
- Check navigation, back behaviour and empty states.
- Confirm keyboard focus is visible and controls have accessible names.
- Check that reduced-motion preferences are respected.
- Confirm no horizontal overflow at narrow widths.

Never mark a test as passing unless it has actually been run against the current build.
