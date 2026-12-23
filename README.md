# Expense Tracker

A browser-based personal finance dashboard built with HTML, CSS and vanilla JavaScript. It records income and expense transactions, calculates totals and balance, categorizes entries, and stores transaction history in the browser.

**Project type:** Frontend web application  
**Domain:** Personal finance / expense tracking  
**Repository:** [AliShah1029384756/expense-tracker](https://github.com/AliShah1029384756/expense-tracker)  
**Live preview:** [Open Expense Tracker](https://htmlpreview.github.io/?https://github.com/AliShah1029384756/expense-tracker/blob/main/index.html)

---

## 1. Overview

Expense Tracker is a small client-side finance application intended to practice transaction modeling, numeric calculations, dynamic DOM rendering and browser storage. The dashboard presents income, expenses and the calculated balance, followed by a transaction-entry form and transaction history.

It is a local browser tool, not a connected banking or accounting service.

## 2. Implemented Features

Verified in the inspected HTML and JavaScript:

- Add an income or expense transaction.
- Enter a description with a maximum length of 60 characters.
- Enter a positive numeric amount.
- Choose a transaction type: income or expense.
- Assign one of the built-in categories: General, Food, Transport, Shopping, Bills, Health, Salary or Other.
- Calculate and display total income, total expenses and net balance.
- Display a positive or negative sign for the balance and change its color based on whether it is non-negative.
- Render transaction history with description, category, date and signed amount.
- Sort history newest-first by transaction creation timestamp.
- Delete an individual transaction.
- Clear all transactions after browser confirmation.
- Show an empty-state message when there are no transactions.
- Submit the form using Enter while focused in the description or amount input.
- Persist transactions in browser localStorage.

## 3. Technology and Tools

| Area | Technology | Evidence / role |
|---|---|---|
| Structure | HTML5 | `index.html` defines dashboard, summary, form and history. |
| Styling | CSS3 | `style.css` and embedded styles in `index.html`. |
| Application logic | Vanilla JavaScript | `app.js` manages transactions, calculations and rendering. |
| Persistence | Browser localStorage API | JSON transaction array stored under `expense_tracker`. |
| Browser integration | DOM APIs and event listeners | Dynamic list, form events, delegated delete handling and confirmation. |
| Typography | Google Fonts (Syne, Inter) | Linked in `index.html`. |
| Preview | HTML Preview URL | Supplied in README; dedicated production hosting is not established by this link. |

**Not present in the inspected repository:** a frontend framework, backend, remote database, banking integration, authentication, package manifest, build tool, automated test suite or CI/CD configuration. No specific IDE/editor is identified.

## 4. Data Model and Calculations

Each transaction is stored as an object with:

- `id`: timestamp-based identifier.
- `desc`: transaction description.
- `amount`: parsed numeric amount.
- `type`: `income` or `expense`.
- `category`: selected category label.
- `createdAt`: timestamp used for display and sorting.

The summary is recalculated from the in-memory transaction array:

- Total income = sum of amounts where type is `income`.
- Total expenses = sum of amounts where type is `expense`.
- Balance = total income minus total expenses.

Currency display is hard-coded with a dollar sign and two decimal places. There is no currency selector or exchange-rate conversion.

## 5. Application Flow

1. Read the saved transaction array from localStorage.
2. Render transaction history and calculate summary totals.
3. Validate the description and amount when a user adds a transaction.
4. Add a transaction object to the array.
5. Serialize and save the array to localStorage.
6. Re-render history and summary.
7. For an individual deletion, use event delegation on the transaction list, remove the matching ID, save and render again.
8. For clearing all data, ask for confirmation before emptying the array.

## 6. Repository Structure

```text
expense-tracker/
├── index.html   # Dashboard structure and embedded page-level styles
├── style.css    # Dashboard, form and transaction-history styling
├── app.js       # Transaction state, validation, calculations and persistence
└── README.md    # Project documentation
```

## 7. Run Locally

No package installation or build step is required.

1. Clone or download the repository.
2. Open `index.html` in a modern browser.
3. Add an income or expense using the form.
4. Review the updated summary and history.
5. Reload the page to check browser-local persistence.

JavaScript and localStorage must be enabled. Data belongs to the current browser profile and origin.

## 8. Limitations and Risks

The following are source-inspection findings. They have not been reproduced through runtime testing:

- **Unsafe HTML rendering:** transaction descriptions and category values are interpolated into `innerHTML`. User-provided descriptions should be inserted using safe text APIs or escaped before rendering.
- **No edit feature:** an existing transaction can be deleted, but not edited.
- **No filtering or analytics:** there is no date range, category filter, monthly report, chart or export function in the current code.
- **No financial integrations:** the app does not connect to bank accounts, payment services or external financial data.
- **Fixed currency display:** all amounts use a dollar sign, regardless of the user's actual currency.
- **Limited validation feedback:** invalid description or amount only returns focus to the relevant input; there is no clear inline error message. The amount check does not explicitly reject all non-finite values.
- **Floating-point arithmetic:** monetary values are summed using JavaScript floating-point numbers; precision-safe integer minor units or a decimal strategy would be preferable for financial calculations.
- **Timestamp identifiers:** IDs use `Date.now()`; two entries created within the same millisecond could theoretically collide.
- **localStorage dependency:** clearing browser data can erase transaction history. There is no account, sync, backup, import/export or recovery.
- **Mobile layout unverified:** the form row uses three columns and the app frame has no dedicated narrow-screen rules. Test on real mobile widths before claiming responsive readiness.
- **No automated tests:** calculations, validation, persistence and deletion have not been covered by a test suite.

This is a learning/demo project. It should not be used as a sole source of truth for financial, tax, accounting or banking decisions.

## 9. Quality and Verification Status

**Review performed:** Static inspection of `index.html`, `style.css` and `app.js`.

No browser-based functional, accessibility, security or cross-device test run is claimed.

Recommended checks:

- Add income and expenses and verify summary calculations.
- Check balance when expenses exceed income.
- Test blank descriptions, zero, negative, very large and decimal amounts.
- Test deletion of one transaction and cancel/confirm for clearing all.
- Reload and verify persistence.
- Test descriptions containing HTML-like text and special characters.
- Test repeated rapid transaction creation.
- Test narrow mobile screens and keyboard interaction.

## 10. Learning Outcomes

This project demonstrates practice with:

- Modeling transaction records as JavaScript objects.
- Filtering and reducing arrays to calculate financial totals.
- Numeric parsing and basic input validation.
- Dynamic DOM rendering and event delegation.
- Browser localStorage and JSON serialization.
- Date formatting and sorting.
- Building a dashboard with summary cards, forms and history.

## 11. Potential Improvements

These are recommendations, not current features:

1. Render user-entered content safely.
2. Use integer minor currency units or a decimal arithmetic strategy.
3. Add transaction editing and stronger validation with accessible error messages.
4. Add currency selection and locale-aware formatting.
5. Add category/date filters and monthly summaries.
6. Add CSV export and a backup/import workflow.
7. Improve responsive layout and accessibility.
8. Add automated tests for calculation, validation, persistence and deletion.

## 12. Ownership and Credits

The repository is maintained under the GitHub account `AliShah1029384756`. The inspected repository does not identify third-party code credits or include a license file. Do not assume unrestricted reuse permissions without a confirmed license.

---

*This documentation reflects the source files inspected at the time of update. Re-check claims when the implementation changes.*
