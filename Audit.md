# Codebase Audit

## Summary

- Total smells found: 15
- Critical: 4
- High: 6
- Medium: 5

## Issues

| File | Issue | Severity | Explanation |
|------|-------|----------|-------------|
| src/routes.js | MD5 password hashing | CRITICAL | MD5 is vulnerable to rainbow-table attacks and should be replaced with bcrypt. |
| src/routes.js | Direct use of req.body | CRITICAL | Allows mass assignment and NoSQL injection. |
| src/routes.js | Hardcoded JWT secret | CRITICAL | Production secrets must never have insecure defaults. |
| src/routes.js | Password comparison with MD5 | CRITICAL | Password verification must use bcrypt.compare(). |
| src/routes.js | Authentication duplicated | HIGH | Auth logic should be extracted into middleware. |
| src/routes.js | N+1 queries | HIGH | Queries inside loops cause unnecessary database calls. |
| src/routes.js | Missing validation | HIGH | Incoming request bodies are never validated. |
| src/routes.js | HTTP 200 for errors | HIGH | Proper HTTP status codes should be returned. |
| src/routes.js | Monolithic routes file | HIGH | Violates separation of concerns and maintainability. |
| src/app.js | No centralized error handler | HIGH | Error handling is duplicated throughout the application. |
| src/routes.js | Promise chains | MEDIUM | async/await improves readability and maintenance. |
| src/routes.js | Uses var | MEDIUM | Prefer const/let for block scoping. |
| src/routes.js | Unused imports | MEDIUM | Remove unused dependencies. |
| src/app.js | Deprecated mongoose options | MEDIUM | These options are obsolete in modern Mongoose versions. |
| src/app.js | No 404 middleware | MEDIUM | Unknown routes should return a proper 404 response. |