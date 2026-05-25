# DEPLOYMENT_LOG.md

> Fill in this document as you debug and fix the deployment. This is part of your submission.

---

## 1. What Failed?

The deployed LinkShelf application experienced three critical failures:

1. **Frontend API routing failure**: The frontend attempted to call `undefined/api/...` endpoints because `VITE_API_URL` was not set during the build phase. This resulted in network errors in the browser console showing failed requests to malformed URLs.

2. **Backend Prisma client crash**: The backend server would start successfully but crash on the first database query with the error: `PrismaClientInitializationError: Prisma Client has not been generated yet`. This occurred because `npx prisma generate` was missing from the build command.

3. **CORS policy rejection**: Browser console showed CORS errors during login attempts: `Access to XMLHttpRequest at 'https://linkshelf-api.onrender.com/api/auth/login' from origin 'https://linkshelf-frontend.onrender.com' has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource.` This happened because the backend used `origin: "*"` with `credentials: true`, which browsers strictly prohibit.

---

## 2. Root Cause Analysis

<!-- For EACH issue you found, explain: What was wrong? Why did it cause the failure? -->

| # | Issue Found | File(s) Affected | Why It Caused a Failure |
|---|---|---|---|
| 1 | Missing VITE_API_URL environment variable | render.yaml (frontend service) | Vite bakes environment variables into the bundle at build time. Without VITE_API_URL, the frontend's API base URL evaluated to `undefined`, causing all API calls to fail with malformed URLs like `undefined/api/...`. |
| 2 | Missing Prisma client generation | render.yaml (backend service) | Prisma requires `npx prisma generate` to compile the schema into a JavaScript client. Without this step, the server starts but crashes on the first database query with `PrismaClientInitializationError`. |
| 3 | Wildcard CORS origin with credentials | src/index.js | Browsers strictly prohibit using `origin: "*"` when `credentials: true` is set. The wildcard origin cannot be used with credentialed requests (cookies, auth headers), causing the browser to block all API calls from the frontend. |

---

## 3. Fixes Applied

### Fix 1 — CORS Configuration:

Changed `src/index.js` to use `process.env.CORS_ORIGIN` instead of the wildcard `"*"`. This allows the backend to explicitly permit only the deployed frontend URL while still supporting credentials.

```javascript
// Before:
origin: "*"

// After:
origin: process.env.CORS_ORIGIN
```

Added `CORS_ORIGIN` environment variable to the backend service in `render.yaml`:
```yaml
- key: CORS_ORIGIN
  value: https://linkshelf-frontend.onrender.com
```

### Fix 2 — Frontend Build Environment:

Added `VITE_API_URL` environment variable to the frontend service in `render.yaml`. This ensures Vite can bake the correct API URL into the bundle during the build phase.

```yaml
- key: VITE_API_URL
  value: https://linkshelf-api.onrender.com
```

### Fix 3 — Build Command:

Updated the backend `buildCommand` in `render.yaml` to include `npx prisma generate`. This ensures the Prisma JavaScript client is generated before the server starts.

```yaml
# Before:
buildCommand: npm install

# After:
buildCommand: npm install && npx prisma generate
```


---

## 4. Verification

After applying the fixes, the application should work correctly:

- **Preflight OPTIONS request**: Browser Network tab should show OPTIONS requests to the API returning 200 OK with proper CORS headers
- **API call succeeds**: Login and bookmark creation requests should succeed with 200/201 responses
- **Render deploy log**: Backend build logs should show successful `npx prisma generate` execution without errors

---

## 5. Key Takeaways

Frontend build tools like Vite bake environment variables into static bundles at build time, not runtime. CORS with credentials requires explicit origin configuration—wildcards are prohibited by browsers for security. Prisma requires explicit client generation during build to avoid runtime crashes.


