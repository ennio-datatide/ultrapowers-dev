---
name: e2e-testing
description: Use when writing end-to-end UI tests, setting up Playwright or Cypress, or debugging flaky tests — covers test structure, selectors, waiting strategies, and CI integration
---

# E2E Testing

## Overview

End-to-end tests verify that your application works from the user's perspective. They're slower than unit tests but catch integration issues nothing else can.

## Tool Selection

| Tool | Best for | Browsers |
|------|----------|----------|
| **Playwright** | Modern default, fast, reliable | Chromium, Firefox, WebKit |
| **Cypress** | Component testing, time-travel debug | Chromium, Firefox, Edge |

**Default recommendation: Playwright.** Better parallelism, multi-browser support, and API testing built in.

## Test Structure

```
tests/
  e2e/
    auth.spec.ts          # Login, signup, logout flows
    dashboard.spec.ts     # Main app functionality
    checkout.spec.ts      # Critical business path
  fixtures/
    test-user.ts          # Shared test data
  support/
    helpers.ts            # Reusable actions (login, seed data)
```

## Core Patterns

### Page Object Model (optional but recommended for large suites)

```typescript
class LoginPage {
  constructor(private page: Page) {}
  async login(email: string, password: string) {
    await this.page.getByLabel('Email').fill(email);
    await this.page.getByLabel('Password').fill(password);
    await this.page.getByRole('button', { name: 'Sign in' }).click();
  }
}
```

### Selector Priority

| Priority | Selector | Example |
|----------|----------|---------|
| 1 | Role | `getByRole('button', { name: 'Submit' })` |
| 2 | Label | `getByLabel('Email')` |
| 3 | Text | `getByText('Welcome')` |
| 4 | Test ID | `getByTestId('checkout-btn')` |
| 5 | CSS (last resort) | `locator('.btn-primary')` |

Prefer accessible selectors — they test what users see and survive refactors.

### Waiting Strategy

```typescript
// GOOD: wait for specific condition
await expect(page.getByText('Order confirmed')).toBeVisible();

// BAD: arbitrary timeout
await page.waitForTimeout(3000);
```

Never use fixed timeouts. Wait for:
- Elements to appear/disappear
- Network requests to complete
- URL to change
- Specific text content

## What to E2E Test

- **Critical user journeys** — signup, login, checkout, core workflow
- **Integration points** — payment processing, third-party auth, email
- **Cross-browser rendering** — layout and functionality across browsers

## What NOT to E2E Test

- Individual component behavior (use unit/component tests)
- API response formats (use API tests)
- Every edge case (too slow, too flaky)

## Fixing Flaky Tests

| Cause | Fix |
|-------|-----|
| Timing issues | Use auto-waiting, never `sleep` |
| Test data pollution | Isolate with fresh data per test |
| Animation interference | Disable CSS animations in test mode |
| Network variability | Mock external APIs, keep DB local |
| Parallel test conflicts | Unique users/data per worker |
| The page changes with the date | Fix the date. Playwright's `page.clock` only changes the browser's clock; the server needs its own setting |

## CI Integration

- Test the production build, not the development server: they can behave differently
- On small CI machines use one worker (`workers: process.env.CI ? 1 : undefined`, as Playwright advises) and split the suite between machines: `--shard=1/3`, `2/3` and `3/3`. Each runs only its part, so all must pass
- Limit each test (30s) and the whole run (`globalTimeout`)
- `retries: 1` at most, with `failOnFlakyTests: true`, so a test that only passes the second time still fails the run. The retry is there to record what happened: find out why
- Keep screenshots and traces of failures
- On the live site, only look. Tests that sign up, buy or send run against a copy with test keys, or it really charges and sends

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Testing everything E2E | Only critical paths — unit test the rest |
| Brittle CSS selectors | Use roles, labels, test IDs |
| Only the page's normal state is tested | Also open it closed, sold out, empty, and on a small phone |

## Attribution

**Original** — Datatide, MIT licensed. See also [currents-dev/playwright-best-practices-skill](https://github.com/currents-dev/playwright-best-practices-skill) for Playwright-specific patterns.
