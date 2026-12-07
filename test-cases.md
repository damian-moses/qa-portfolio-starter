# Test Cases — Stepik

## TC-01: Search Courses by Keyword
- **Preconditions:** User is on `stepik.org` catalog or search page.
- **Steps:**
  1. Click the search input field.
  2. Enter `Python` (or `SQL`) and press `Enter` / click search.
- **Expected Result:** Search results list updates and displays courses matching the query without errors.

## TC-02: Search With Empty or Whitespace Query
- **Preconditions:** User is on `stepik.org` search/catalog view.
- **Steps:**
  1. Leave search input empty or enter spaces only (`   `).
  2. Trigger search (`Enter`).
- **Expected Result:** System handles empty/whitespace input gracefully (either stays on catalog/default list or displays a clear prompt/empty state) without `500` error or broken UI.

## TC-03: Open Course Details and Module List
- **Preconditions:** Search results or catalog list is visible.
- **Steps:**
  1. Click on a course card title.
  2. Scroll through overview and syllabus/modules.
- **Expected Result:** Course landing page opens with title, description, modules/lessons, and action CTA visible and aligned.

## TC-04: Step-to-Step Navigation Inside a Lesson
- **Preconditions:** User is inside an accessible course lesson with multiple steps.
- **Steps:**
  1. Review current step content.
  2. Click `Next` step button (or select the next step in the sidebar).
  3. Click `Previous` to return.
- **Expected Result:** Step content switches cleanly, URL/active step indicator updates, and previously viewed step state remains consistent.

## TC-05: Boundary / Long Input in Search or Comment/Note Field
- **Preconditions:** User is on a page with a text input field (search bar or comment/discussion box).
- **Steps:**
  1. Enter a very long string (e.g., 500+ characters) or special characters/emojis.
  2. Submit or blur the field.
- **Expected Result:** Input is either validated/trimmed cleanly or rejected with a clear message; UI does not overflow or freeze.
