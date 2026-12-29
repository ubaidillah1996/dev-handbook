Frontend architecture

Q1. What does Vite do in development and in production?
Answer: A fast dev server with hot reload, and a bundler that outputs static files.
Explanation: Development serves your source directly for speed. Production builds optimized static files into dist/, which any static host can serve. That separation of build and run mirrors 12-Factor.

Q2. Why would a frontend on port 5173 fail to call your API on port 3000?
Answer: Different ports mean different origins, so CORS blocks it, and your backend has no CORS configuration.
Explanation: The browser enforces the same-origin policy. Postman worked earlier because it isn't a browser and ignores CORS.

Q3. Two ways to solve it, and which do you prefer for development?
Answer: The Vite proxy, or CORS with an exact origin and credentials.
Explanation: The proxy makes everything one origin, so there's no CORS or cookie complexity. CORS is needed if the frontend and API are deployed on separate origins.

Q4. Why doesn't Access-Control-Allow-Origin: * work with cookies?
Answer: Browsers refuse a wildcard when credentials are included.
Explanation: Cookies are sensitive, so the server must name the exact origin and set Access-Control-Allow-Credentials: true.

Q5. Same-origin vs same-site?
Answer: Origin includes the port, while a site doesn't.
Explanation: localhost:5173 and localhost:3000 are different origins but the same site, which is why SameSite=Lax cookies still work between them, while CORS still applies.

Q6. Why is an HttpOnly cookie safer than localStorage for a session?
Answer: JavaScript can't read it, so an XSS bug can't steal it.
Explanation: Anything in localStorage is readable by every script on the page. HttpOnly limits the damage of an XSS flaw, although XSS can still make requests as the user.

Q7. What does the VITE_ prefix mean, and what can you safely put in such variables?
Answer: It marks variables exposed to the browser. Only non-secret values.
Explanation: They're baked into the built JavaScript, so anyone can read them in DevTools. Secrets stay on the backend.

Q8. What is CSRF, and what reduces the risk?
Answer: A malicious site makes your browser send an authenticated request. SameSite cookies, CSRF tokens, and Origin checks reduce it.
Explanation: The cookie is attached automatically, so the server can't tell the request was triggered by another site unless the cookie's SameSite policy or an extra token tells it.

React

Q9. Why use one central API client?
Answer: Cookie settings, error parsing, and 401 handling live in one place.
Explanation: If every page calls fetch directly, one forgotten credentials: "include" becomes a bug, and fixes must be repeated everywhere.

Q10. How does the app stay logged in after a page refresh?
Answer: It calls GET /auth/me on load, and the browser sends the cookie.
Explanation: React state is lost on refresh, but the session cookie persists. The server is the source of truth about who is logged in.

Q11. Why track a loading state for auth?
Answer: To avoid showing the login page before the session check finishes.
Explanation: Without it, a logged-in user would briefly see a redirect to /login on every refresh.

Q12. Is a ProtectedRoute real security?
Answer: No, it's user experience only.
Explanation: Anyone can modify frontend code in their browser. The server must return 401 or 404 on every API call.

Q13. Why not set Content-Type manually for a FormData upload?
Answer: The browser must add it, including the multipart boundary.
Explanation: A hand-typed multipart/form-data header has no boundary, so the server can't parse the body. That's the same mistake that caused trouble in Thunder Client earlier.

Q14. Which four states should a list page handle?
Answer: Loading, error, empty, and success.
Explanation: Beginners usually build only success. Real users hit the others constantly, and new users always start with the empty state.

Q15. Why is dangerouslySetInnerHTML risky in your vault?
Answer: Filenames and other user content could contain scripts.
Explanation: React escapes text by default. That protection is skipped when you inject raw HTML, so any user-controlled string becomes an XSS risk.

DSA

Q16. DFS vs BFS: which data structure drives each?
Answer: DFS uses a stack (often the recursion call stack), and BFS uses a queue.
Explanation: A stack goes deep along one path before backing up. A queue processes nodes in the order they were discovered, which gives level-by-level order.

Q17. Why does level-order traversal record queue.length before the inner loop?
Answer: To know how many nodes belong to the current level.
Explanation: Children are added to the same queue while you process the level, so the length changes. Capturing it first separates one level from the next.

Q18. Interview scenario: your frontend login works in Postman but not in the browser, and the browser console shows a CORS error. What do you check?
Answer: Whether the API allows the frontend's exact origin with credentials, whether the frontend sends credentials: "include", or whether to use a dev proxy instead.
Explanation: This ties the day together: browsers enforce CORS, Postman doesn't, cookies need both sides configured, and the proxy avoids the whole problem in development.