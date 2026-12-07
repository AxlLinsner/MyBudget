# MyBudget v4.12.82 — Mobile UI refinement

- Mobile-only styling overrides; desktop styling/layout intentionally unchanged.
- Compact two-column KPI cards and better card sizing/spacing.
- Transactions render as stacked mobile rows instead of a wide horizontal table.
- Bills page has a Calendar/List view switch; the list is grouped by date and includes event action links.
- Larger mobile chart touch area; chart tooltips can be tapped and selected.
- Top navigation menu clearly labeled and opens the mobile More panel.
- Modal forms use iOS-safe input font sizes and improved scrolling/sticky modal heading.
- No financial calculations, storage format, or financial data model changes intended.


## v4.12.83 Mobile chart interaction correction
- Added top-right multi-month selectors to Dashboard 12-Month Cash Position, Forecasts Income vs Outflow and Projected Savings, and Annual Dashboard Quarterly/Monthly Cash-Flow Comparison.
- Month selectors filter the chart data; Clear and All controls included.
- Added mobile horizontal overflow support for chart areas and vertical scrolling for Debt Accounts chart.
- Preserved desktop behavior and financial calculations.


## v4.12.84 Mobile regression fixes
- Month selector options remain fixed to all 12 months while chart data filters, allowing multiple selections without options disappearing.
- Month selector stays open after checkbox changes and is aligned to the card header's right edge.
- Fixed mobile More-menu outside-click handling when tapping the icon/text inside the button; enlarged touch targets.
- Restored visible weekday headers and tightened mobile calendar navigation layout.
- Enabled horizontal scrolling for Cash-flow Forecast, Annual Quarterly Cash Flow, and Monthly Annual Summary tables; corrected Debt Accounts chart vertical scroll.
- Improved mobile card/header wrapping and table scrolling. No financial calculations or data structures changed.


## v4.12.85 — Mobile presentation polish
- Mobile chart card headings and descriptions wrap without being hidden behind the month selector.
- Cash-flow forecast period selector is constrained and its description wraps.
- Debt accounts table has a dedicated horizontal scroll area on mobile.
- Chart detail tooltip selection now toggles off when tapping the same data point again.


## v4.12.86 — Touch & chart interaction refinement
- Mobile double-tap zoom suppressed via `touch-action: manipulation` (pinch zoom remains supported).
- Chart selection moved to pointer events to reduce touch/click event conflicts.
- Re-tapping the same chart selection dismisses it; chart tooltip includes a dedicated close button.
- Desktop styling and financial logic unchanged.


## v4.12.87 — Mobile finishing polish
- Reduced chart tooltip close control visual size so it obscures less of the figures while remaining tappable.
- Annual Dashboard Planned Bills and Actual Bills paid descriptions now wrap into readable lines on narrow screens.
- No financial logic, data structure, or desktop styling changes.


## v5.00 — Stable mobile release
- Consolidated the completed mobile UI refinements into a simplified release version label.
- Installed version, version.json, and service-worker cache are aligned at 5.00.
- Version label change only; app data and database schema are unchanged.


## v5.00 — Real-world maintenance patch (version remains 5.00)
- Annual Dashboard Actual Bills Paid groups bill records with matching names; expandable details show separate bill records and their recorded totals.
- Debt Payoff hides archived/paid-off debts and their payment history by default; one toggle reveals them without changing active totals or projections.
- Cash-flow forecast estimates future savings and investments from the previous three completed months; zero-contribution months are included and known future transfers take precedence.
- Paycheck Plan inactive schedules are hidden by default behind a visibility toggle.
- Paycheck schedules can be deleted after confirmation; actual linked Income transactions are preserved and unlinked.
- App version remains 5.00; service-worker cache key updated to ensure this maintenance build refreshes.


## v5.00 Maintenance Fix #6 — Inactive Bill Visibility
- Added a Show/Hide Inactive Bills control in Bills & Financial Calendar.
- Inactive schedules remain hidden by default and can be viewed, edited, reactivated, and inspected through historical occurrence/payment details.
- Reactivation confirmation is shown and future occurrences resume without changing existing historical payments.
- Inactive bills remain excluded from future obligations and retain historical payments.


## v5.00 Maintenance Fix #7
- Inactive bill history now shows only fully paid occurrences; unpaid, overdue, and partial occurrences are excluded from this history view only.
- Bills can be deleted from active or inactive lists with a required confirmation prompt.
- Deletion removes unpaid schedule occurrences and bill-related planning allocations; bill schedule records are retained as hidden history tombstones when needed so paid occurrences and linked actual transactions remain available to Annual Dashboard and transaction history.
- Paid and partial-paid occurrence records and actual transactions are preserved.
- Version remains 5.00; service-worker cache updated.


## Maintenance Fix #8 — Paycheck allocation usability (Version 5.00)
- Monthly Allocation now includes an Assign button.
- Allocation picker includes current-month and future paycheck occurrences (including current-month deposits whose scheduled date has already passed), while excluding past months, cancelled, and not-deposited occurrences.
- Envelope Assignments starts collapsed and can be expanded. Added filters by paycheck and allocation type. Existing Edit/Delete actions retained.
- Allocation remains planning-only and does not create transactions or perform transfers.


## v5.00 Maintenance Fix #9 — Responsive layout corrections
- Annual Dashboard Actual Bills Paid combined bill records now appear inside one collapsed dropdown on desktop and mobile; expanding it reveals the grouped bill records and totals.
- Mobile Category Budgets header now places edit/delete actions on a separate aligned row so category and active-since text are not obscured.
- Mobile Paycheck Plan Envelope Assignments header stacks its action buttons beneath the heading and prevents horizontal clipping.
- Mobile Dashboard 12-month cash-position detail popup has a vertically scrollable content area so all monthly figures can be read.
- Desktop layout remains unchanged for the three mobile-only corrections; no financial calculations or stored data structures changed.
- Application version remains 5.00.


### Paid Bill Summary label update
- Renamed the collapsible Actual Bills Paid dropdown from “View combined bill records” to “Paid Bill Summary” on desktop and mobile.
- Preserved the existing grouped totals and “bill records combined” explanatory wording.
- No aggregation or financial calculation changes.


## v5.00 Maintenance Fix #10 — Cash-position detail scrolling correction
- Corrected the Dashboard 12-month cash-position tooltip: its content is constrained to a compact maximum height and vertically scrollable on mobile.
- Kept the tooltip anchored within the chart area so the Available/Shortfall row remains reachable without scrolling the page or losing the selected month.
- Kept the close control accessible while scrolling.
- No chart calculations, financial data, desktop layouts, or stored data structures changed.
- Application version remains 5.00; service-worker cache key updated.
