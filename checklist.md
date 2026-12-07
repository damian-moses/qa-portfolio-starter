# Stepik Smoke & Functional Checklist

## 1. Search & Course Catalog
- [ ] Catalog / search page loads cleanly without broken layout or console errors
- [ ] Searching by keyword returns relevant courses
- [ ] Empty or gibberish search query shows a clear "no results" / empty state instead of crashing
- [ ] Filters (language, free/paid, rating/level) update results accurately

## 2. Course Page & Enrollment
- [ ] Course page displays title, syllabus/modules, description, and enroll/continue button
- [ ] Enrolling in a free course updates button state to "Continue" / opens course content
- [ ] Unauthenticated user clicking enroll/action is prompted to sign in or redirected cleanly

## 3. Lesson & Step Navigation
- [ ] Lesson loads step content without infinite spinner or missing media
- [ ] Navigating between steps (`Next` / `Previous` / module sidebar) preserves progress
- [ ] Submitting an answer or marking a step complete updates progress indicator
