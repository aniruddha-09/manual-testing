# Test Plan — SauceDemo (Swag Labs)

**Author:** Aniruddha Yadav (QA fresher)
**Target application:** https://www.saucedemo.com — a public practice e-commerce site built for testing practice.
**Type of testing:** Manual testing only (no automation, no load testing).
**Status:** Executed — 10 December 2026. 34 of 34 cases run (30 Pass, 4 Fail, 0 Blocked). Summary in `reports/test-summary.md`.

---

## 1. Objective

Design and execute a structured set of manual test cases against the public SauceDemo
practice site to demonstrate core QA skills: test planning, test case design
(positive, negative, boundary, UI and exploratory), defect reporting, and result
summary reporting. The exercise focuses on correctness of the end-to-end shopping
flow (login → browse → cart → checkout) and on clear, honest documentation of
expected versus actual behaviour.

## 2. Scope (Modules in Scope)

| # | Module | What it covers |
|---|--------|----------------|
| 1 | Login | Valid/invalid credentials, empty fields, locked-out user, error wording, password masking, edge-case inputs |
| 2 | Inventory (product list) | Item count, product images, name/price consistency, add/remove from list, cart badge |
| 3 | Sorting | Name sort (A–Z, Z–A) and price sort (low→high, high→low) |
| 4 | Product details | Navigation to detail page, back button, add to cart from detail page |
| 5 | Cart | Multiple items, remove item, continue shopping, persistence after refresh |
| 6 | Checkout | Information form validation, order overview totals, cancel, finish, order confirmation |
| 7 | Menu / Logout | Logout, browser back button after logout, About link, Reset App State |
| 8 | Cross-user behaviour | Exploratory comparison of `problem_user` and `visual_user` against `standard_user` |
| 9 | Responsive / UI basics | One basic responsive layout and UI consistency spot check |

## 3. Out of Scope

- Automated tests (UI, API or otherwise) and load/stress/performance testing.
- Backend, database and server-side verification (SauceDemo is a front-end practice app).
- Payment processing, real orders, real accounts or any transaction beyond the demo flow.
- Accessibility audits, security penetration testing and SEO.
- Visual regression tooling, screenshots as pass/fail proof of undocumented behaviour.
- Any action that modifies the public site or its data outside normal demo usage.

## 4. Test Approach

All testing is **manual**, executed through the browser UI against
https://www.saucedemo.com.

- **Manual functional testing** — verify each happy-path flow works as described
  (login, browsing, sorting, cart, checkout, logout).
- **Negative testing** — invalid credentials, locked-out user, empty required
  fields, SQL-injection-style strings, special characters; confirm the app
  rejects them with clear errors and no state corruption.
- **Boundary and edge-case testing** — minimal/maximum inputs for required
  fields (single character, long strings), empty-vs-whitespace values, cart
  badge transitions (0 → 1 → 0), and totals at the exact calculation boundary.
- **UI/usability testing** — element visibility, label wording, error message
  wording, password masking, button state changes (Add to cart ↔ Remove),
  layout at a basic responsive breakpoint.
- **Exploratory testing** — time-boxed, charter-based sessions comparing the
  behaviour of `problem_user` and `visual_user` against `standard_user` on the
  same flows; observations are logged as exploratory test cases.
- **Cross-browser spot check** — the full set of 34 cases was executed in
  Google Chrome 157.0.8103.50. A smoke subset was repeated in Mozilla Firefox
  159.0: valid login, invalid password, locked-out user, add to cart, checkout
  through Finish, plus the `problem_user`, `visual_user`, `error_user`, and
  `performance_glitch_user` sessions. I did not see a failure in Firefox that
  was absent in Chrome. The smoke checkout totals matched Chrome (Item total
  $29.99, Tax $2.40, Total $32.39, then the thank-you page).

## 5. Test Environment

| Item | Value |
|------|-------|
| Application URL | https://www.saucedemo.com |
| Browser + version | Google Chrome 157.0.8103.50 (full run); Mozilla Firefox 159.0 (smoke and defect confirmation) |
| OS | Ubuntu 24.04.5 LTS (kernel 6.12.115+, x86_64) |
| Device | Desktop browser on an x86_64 machine |
| Screen resolution | 1366×768 for the functional cases; 375×812 and 1366×768 for TC-034 |
| Date tested | 10 December 2026 |
| Network | Public internet |

## 6. Test Data

All data is **public demo data published by SauceDemo** — no real personal data
is used.

| Account | Purpose |
|---------|---------|
| `standard_user` | Normal, active account for positive-path testing |
| `locked_out_user` | Account that must be rejected with a locked-out message |
| `problem_user` | Account with known UI/behaviour problems (exploratory comparison) |
| `performance_glitch_user` | Account with a slow login. Not one of the 34 cases. I timed it on 10 December 2026 and logged BUG-009 |
| `error_user` | Account that breaks add, remove, and Finish. Not one of the 34 cases. Exploratory session logged as BUG-006, BUG-007, and BUG-008 |
| `visual_user` | Account with known visual defects (exploratory comparison) |
| Shared password | The single shared password **as published on the SauceDemo login page** — all accounts above use it |

Additional test data (special characters, SQL-injection-style strings,
whitespace-padded values) is defined per test case in the `Test_Data` column of
[test-cases/test_cases.csv](../test-cases/test_cases.csv).

## 7. Entry / Exit Criteria

**Entry criteria**
- This test plan was reviewed by me before execution on 10 December 2026. There was no second reviewer.
- Test cases are written and reviewed; environment details above are filled in.
- https://www.saucedemo.com is reachable from the test machine.
- Public demo accounts and the published shared password are available.

**Exit criteria**
- 100% of planned test cases executed, or remaining cases explicitly marked
  Blocked/Not Run with a reason in Notes.
- All failed cases have a corresponding entry in `bug-reports/bugs.csv`
  (or an explanatory note).
- No open Critical/High defect left un-triaged without an agreed action.
- Test summary report generated (`reports/test-summary.md`) and reviewed.

## 8. Risks and Assumptions

**Risks**
- SauceDemo is a third-party public site: content, behaviour or availability may
  change without notice, invalidating earlier results.
- The site is shared by many testers worldwide; no sandbox or test isolation exists.
- `problem_user`, `visual_user` and `performance_glitch_user` intentionally misbehave;
  results from these accounts must not be reported as defects against `standard_user`.
- Browser/OS updates during the testing window may change observed behaviour.
- Evidence screenshots may contain only demo data; anything else must not be captured.

**Assumptions**
- Testing is manual only; no automated or load tests are written against the site.
- Only publicly available demo data is used; no real credentials or personal data.
- Expected results describe intended behaviour; Actual Result, Status, Evidence and
  Notes are filled only during real execution — never in advance.
- Environment placeholders marked `[TODO: ...]` are completed before execution.
  For the 10 December 2026 run, section 5 is filled in.

## 9. Deliverables

| Deliverable | Location |
|-------------|----------|
| Test plan (this document) | `docs/test-plan.md` |
| Severity & priority guide | `docs/severity-priority-guide.md` |
| Test cases (CSV) | `test-cases/test_cases.csv` |
| How to use the test-case sheet | `test-cases/README.md` |
| Bug report template | `bug-reports/TEMPLATE.md` |
| Bug log (CSV) | `bug-reports/bugs.csv` |
| Evidence screenshots | `evidence/` |
| Test summary report (generated) | `reports/test-summary.md` |
| Generator scripts (Python stdlib only) | `scripts/` |

## 10. Defect Management

**Defect lifecycle:** `New → Assigned → Fixed → Retest → Closed` (or
`Reopened` if the fix is incomplete; `Reopened` returns to `Assigned`).

1. **New** — tester logs the defect in `bug-reports/bugs.csv` with steps,
   expected vs actual, severity, priority and evidence.
2. **Assigned** — defect is triaged and assigned for fixing.
3. **Fixed** — developer marks it fixed.
4. **Retest** — tester re-executes the related test case.
5. **Closed** — verified fixed; **Reopened** — still reproducible.

**Severity vs Priority:** Severity describes the *technical impact* of the defect
(data loss, flow blocked, cosmetic); Priority describes the *scheduling urgency*
of the fix. They are independent — a cosmetic bug can be High priority if it
appears on the first screen every customer sees, and a severe bug can be Low
priority if few users ever hit it. Full definitions with examples:
[docs/severity-priority-guide.md](severity-priority-guide.md).

## 11. Test Case Format

Test cases live in `test-cases/test_cases.csv` with these columns:

| Column | Meaning |
|--------|---------|
| `TC_ID` | Unique ID, `TC-001` onwards |
| `Module` | Module under test (Login, Cart, Checkout, …) |
| `Scenario` | One-line description of what is tested |
| `Type` | Positive / Negative / Boundary / Edge Case / UI / Exploratory |
| `Preconditions` | State required before the test starts |
| `Steps` | Numbered actions separated by ` \| ` |
| `Test_Data` | Credentials/inputs used |
| `Expected_Result` | What the application should do (written before execution) |
| `Actual_Result` | **Left empty — filled only during execution** |
| `Status` | **Left empty — Pass / Fail / Blocked / Not Run after execution** |
| `Severity_If_Failed` | Severity to assign if this test fails |
| `Evidence` | **Left empty — evidence file name after execution (e.g. `evidence/TC-001.png`)** |
| `Notes` | **Left empty — observations, bug IDs, blockers** |

Rules:
- Expected results are written **before** testing; actual results, status,
  evidence and notes are filled **only** when the test is really executed.
- Multi-step procedures use ` | ` as the step separator inside one CSV cell.
- Evidence files follow `evidence/TC-001.png` for test cases and
  `evidence/BUG-001.png` for defects.

## 12. Requirements traceability

The requirements below are the behaviours this cycle set out to check, taken
from the scope in section 2. Each one maps to the test case that exercises it.
Status is the result from the 10 December 2026 execution.

| Requirement | Description | Test cases | Status |
|-------------|-------------|------------|--------|
| REQ-LOGIN-01 | A valid `standard_user` reaches the inventory page | TC-001 | Pass |
| REQ-LOGIN-02 | A wrong password is rejected with the mismatch message and no inventory access | TC-002 | Pass |
| REQ-LOGIN-03 | An empty username and an empty password each show their own required message | TC-003 | Pass |
| REQ-LOGIN-04 | `locked_out_user` is rejected with the locked-out message | TC-004 | Pass |
| REQ-LOGIN-05 | A SQL-injection-style string is rejected with the standard error and no stack trace | TC-005 | Pass |
| REQ-LOGIN-06 | Credentials are exact: leading space is not trimmed, and username and password are case-sensitive | TC-006 | Pass |
| REQ-LOGIN-07 | Error banners use the published wording, a red banner with an icon, and X dismisses them | TC-007 | Pass |
| REQ-LOGIN-08 | The password field masks typed characters | TC-008 | Pass |
| REQ-INV-01 | The inventory lists six products, each with an image, name, description, price, and Add to cart | TC-009 | Pass |
| REQ-INV-02 | All six product images load | TC-010 | Pass |
| REQ-INV-03 | Name, description, and price on the detail page match the list | TC-011 | Pass |
| REQ-INV-04 | Add and remove on the list update the button and the cart badge | TC-012 | Pass |
| REQ-SORT-01 | Name (A to Z) is ascending alphabetical order | TC-013 | Pass |
| REQ-SORT-02 | Name (Z to A) is the reverse of A to Z | TC-014 | Pass |
| REQ-SORT-03 | Price (low to high) is ascending; equal prices keep a stable order | TC-015 | Pass |
| REQ-SORT-04 | Price (high to low) is descending | TC-016 | Pass |
| REQ-PDP-01 | Opening a product from its name and using Back to products preserves the cart badge | TC-017 | Pass |
| REQ-PDP-02 | Add to cart on the detail page adds that product | TC-018 | Pass |
| REQ-CART-01 | Three different products update the badge 1, 2, 3 and appear once each in the cart | TC-019 | Pass |
| REQ-CART-02 | Removing one item leaves the others and drops the badge from 3 to 2 | TC-020 | Pass |
| REQ-CART-03 | Continue Shopping returns to the inventory and keeps the cart | TC-021 | Pass |
| REQ-CART-04 | A reload does not drop or duplicate cart lines | TC-022 | Pass |
| REQ-CO-01 | Valid checkout information opens an overview of the cart with totals and Cancel/Finish | TC-023 | Pass |
| REQ-CO-02 | An empty first name, last name, or postal code is rejected with the message for that field | TC-024 | Pass |
| REQ-CO-03 | Special characters in the name fields are accepted without a crash or script execution | TC-025 | Pass |
| REQ-CO-04 | Item total equals the sum of the item prices, and Total equals item total plus tax | TC-026 | Pass |
| REQ-CO-05 | Cancel on the overview returns to the cart with the items intact | TC-027 | Fail — BUG-011 |
| REQ-CO-06 | Finish shows the thank-you page and empties the cart, with no payment form | TC-028 | Pass |
| REQ-MENU-01 | Logout returns to the login page and hides the inventory | TC-029 | Pass |
| REQ-MENU-02 | After logout, Back and a direct inventory URL do not show the product list | TC-030 | Pass |
| REQ-MENU-03 | About opens Sauce Labs, and Reset App State restores the initial cart and buttons | TC-031 | Fail — BUG-010 (About did open https://saucelabs.com/) |
| REQ-XU-01 | `problem_user` matches `standard_user` on images, prices, and add-to-cart | TC-032 | Fail — BUG-001, BUG-002, BUG-003 |
| REQ-XU-02 | `visual_user` matches `standard_user` on layout, images, and content | TC-033 | Fail — BUG-004, BUG-005 |
| REQ-UI-01 | At about 375 px and about 1366 px, names, prices, and controls stay usable with no horizontal scroll on desktop | TC-034 | Pass |

`error_user` (BUG-006, BUG-007, BUG-008) and `performance_glitch_user` (BUG-009) are exploratory. They are not mapped to a planned requirement and they are not in the 34 cases. I logged them because those usernames are published on the login page and the sessions misbehaved.

## 13. Execution record

| Item | Result |
|------|--------|
| Date | 10 December 2026 |
| Cases executed | 34 / 34 |
| Pass / Fail / Blocked | 30 / 4 / 0 |
| Pass rate (executed only) | 88.2% |
| Defects logged | 11 (BUG-001 through BUG-011), all status New |
| Primary browser | Google Chrome 157.0.8103.50 |
| Second browser | Mozilla Firefox 159.0, smoke and defect confirmation |
| Evidence | `evidence/` |
| Bug reports | `bug-reports/bugs.csv`, with one Markdown file per bug generated by `scripts/generate_bug_reports.py` |
