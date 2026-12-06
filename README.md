# Playwright API Automation

JavaScript examples of REST request testing with Playwright, including listing, creating, and deleting users in a demo API.

## Quick start

Use Node.js 22 and npm. The configured target is ReqRes.

```sh
git clone https://github.com/Sureshprashanth/playwrightAPIAutomation.git
cd playwrightAPIAutomation
npm ci
npx playwright test --list
```

Run `npx playwright test` after checking the demo API’s access requirements and the request headers used by the specs. The suite contains write requests and is intended for a demo environment.

## Explore the code

- [API specs](tests) cover listing, creation, deletion, and authentication examples.
- [Request fixtures](requestBody), [response fixtures](resonseBody), and [test data](testData) hold sample payloads.
- [Runner configuration](playwright.config.js) sets the default endpoint and enables the list and Allure reporters. Fresh Allure results are written to `allure-results/`.
