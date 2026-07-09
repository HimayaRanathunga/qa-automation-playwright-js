# QA Automation Suite - Playwright + JavaScript + CI/CD

Cross-browser automated test suite for web application login functionality, built with Playwright and JavaScript. Integrated with GitHub Actions for continuous integration, running tests automatically across Chromium, Firefox, and WebKit on every push.

## Overview

This project demonstrates modern test automation practices including:
- Cross-browser testing (Chromium, Firefox, WebKit) in a single run
- Auto-waiting mechanisms (no manual sleep/wait logic needed)
- Positive and negative test scenario coverage
- Automated CI/CD pipeline triggered on every code push

## Tech Stack

- **Language:** JavaScript
- **Automation Framework:** Playwright
- **CI/CD:** GitHub Actions
- **Target Application:** [SauceDemo](https://www.saucedemo.com) (e-commerce demo site)

## Test Cases

| Test | Description | Expected Result |
|------|-------------|------------------|
| `valid login redirects to inventory page` | Logs in with valid credentials | User redirected to inventory page |
| `invalid login shows error message` | Logs in with invalid credentials | Error message displayed |

## Project Structure
playwright-automation-project/
├── .github/workflows/
│   └── playwright.yml       # CI/CD pipeline configuration
├── tests/
│   └── login.spec.js        # Login test cases
├── playwright.config.js     # Playwright configuration
└── README.md

## Running Locally

1. Clone the repository:
git clone https://github.com/HimayaRanathunga/qa-automation-playwright-js.git
cd qa-automation-playwright-js

2. Install dependencies:
npm install
npx playwright install

3. Run the tests:
npx playwright test login.spec.js

4. View the HTML report:
npx playwright show-report

## CI/CD Pipeline

Tests run automatically on every push to `main` via GitHub Actions. The pipeline:
1. Checks out the code
2. Sets up Node.js
3. Installs dependencies and Playwright browsers
4. Runs the full test suite across all three browser engines

## Related Project

See also: [Selenium + PyTest QA Automation](https://github.com/HimayaRanathunga/qa-automation-selenium-pytest) - same test scenarios implemented in Python.

## Author

Himaya Ranathunga