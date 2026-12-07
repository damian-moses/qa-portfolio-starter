# Bug Reports — Stepik

## BUG-01: Search Results Counter or Layout Shifts on Narrow / Split Viewports
- **Severity:** Minor
- **Priority:** Low
- **Environment:** macOS, Chrome / Safari (split-screen / narrow browser window)
- **Preconditions:** User opens `stepik.org` catalog/search in a narrow or split browser window.
- **Steps to Reproduce:**
  1. Resize browser window to ~50% width on a laptop screen.
  2. Enter a search query and inspect course cards, badges, and filter controls.
- **Expected Result:** Cards, buttons, and labels wrap cleanly without overlapping text or horizontal page overflow.
- **Actual Result:** Some labels/badges clip, wrap awkwardly, or require horizontal scrolling inside the card/row.

## BUG-02: Back/Forward Browser Navigation After Filtering or Searching
- **Severity:** Medium
- **Priority:** Medium
- **Environment:** macOS, Chrome (latest)
- **Preconditions:** User performs a search or applies a filter on the catalog page.
- **Steps to Reproduce:**
  1. Search for a term or toggle a filter so the list updates.
  2. Click the browser `Back` button.
- **Expected Result:** Previous search/filter state and results match browser history predictably.
- **Actual Result:** Filter/query state or scroll position may not restore as expected on `Back` navigation.

## BUG-03: Unexpected Network Error / Slow Asset Load in DevTools
- **Severity:** Medium
- **Priority:** Low
- **Environment:** macOS, Chrome DevTools (`Network` & `Console` tabs)
- **Preconditions:** User opens a course or lesson page with DevTools open.
- **Steps to Reproduce:**
  1. Open DevTools (`Cmd + Option + I` / `Cmd + Shift + I`).
  2. Load a course/lesson page and filter `Network` by `Fetch/XHR` or `Failed`.
- **Expected Result:** Core page and lesson API calls return `200`/`304` without unhandled `4xx`/`5xx` responses breaking the UI.
- **Actual Result:** A secondary/non-blocking request fails or returns an unexpected status, which should be verified for impact on user flow.
