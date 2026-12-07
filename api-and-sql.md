# Illustrative API & SQL Checks (Learning Platform Domain)

> Note: These examples illustrate how a QA engineer verifies backend responses and database state for an online course platform.

## API Checks
1. **Fetch course list / details (`GET`)**
   - Request: `GET /api/courses?search=python`
   - Expected: HTTP `200 OK`, JSON response contains matching course objects and pagination metadata.
2. **Invalid course ID (`GET`)**
   - Request: `GET /api/courses/999999999`
   - Expected: HTTP `404 Not Found` (or `400 Bad Request`) with a clean error payload, not `500 Internal Server Error`.
3. **Unauthorized progress update (`POST`)**
   - Request: `POST /api/attempts` without valid auth token
   - Expected: HTTP `401 Unauthorized` (or `403 Forbidden`), attempt is not recorded.

## SQL Data Verification Examples
```sql
-- 1. Check user enrollments and completion status
SELECT e.user_id, e.course_id, e.status, e.enrolled_at
FROM enrollments e
WHERE e.user_id = 12345
ORDER BY e.enrolled_at DESC;

-- 2. Verify no duplicate active enrollments for the same user and course
SELECT user_id, course_id, COUNT(*) AS active_count
FROM enrollments
WHERE status = 'active'
GROUP BY user_id, course_id
HAVING COUNT(*) > 1;

-- 3. Count completed steps per user in a specific course
SELECT p.user_id, COUNT(*) AS completed_steps
FROM step_progress p
JOIN steps s ON s.id = p.step_id
WHERE s.course_id = 678 AND p.is_passed = TRUE
GROUP BY p.user_id;
