Answer each question first, out loud or on paper.

12-Factor

Q1. What does port binding mean?
Answer: The app is self-contained and listens on a port itself.
Explanation: It doesn't rely on an external web server being injected. That lets you run several instances on different ports and put a load balancer in front. In containers, the port inside is mapped to one outside.

Q2. Horizontal vs vertical scaling?
Answer: Horizontal adds more instances. Vertical makes one server bigger.
Explanation: Vertical needs downtime and has a hardware ceiling. Horizontal has no ceiling and avoids downtime, but it requires stateless processes.

Q3. Why does horizontal scaling require stateless processes?
Answer: Any instance must be able to handle any request.
Explanation: If sessions or counters live in one instance's memory, the other instances don't know about them. External state in Redis or a database fixes that.

Q4. What is graceful shutdown, and what are SIGTERM and SIGKILL?
Answer: SIGTERM asks the app to stop. SIGKILL forces it immediately.
Explanation: On SIGTERM, a graceful app stops taking new requests, finishes current ones, and closes connections. If it ignores SIGTERM, Docker sends SIGKILL after a grace period, which can cut users off mid-request and risk bad data.

Q5. What is dev/prod parity, and what are the three gaps?
Answer: Keep environments as similar as possible. Time, people, and tools gaps.
Explanation: Differences between environments cause bugs that only appear in production. The classic example is SQLite in development and PostgreSQL in production.

Q6. Why not write logs to a file inside the container?
Answer: The container can be killed and the file lost.
Explanation: Log to stdout in JSON, and let the platform ship the logs elsewhere. This also keeps the app independent from any one logging tool.

Q7. What counts as an admin process, and how should you run it?
Answer: One-off tasks like migrations or data fixes, run as a separate process in the same environment.
Explanation: That keeps the app code clean, and makes the task repeatable and tested against production-like conditions.

Q8. Interview scenario: during a deployment, users get errors for a few seconds. Which factor would you check?
Answer: Disposability (graceful shutdown), possibly also build/release/run for zero-downtime releases.
Explanation: If old instances are killed instantly while handling requests, those requests fail. Handling SIGTERM and draining connections fixes it.

HTTP and REST

Q9. 401 vs 403?
Answer: 401 means not authenticated. 403 means authenticated but not allowed.
Explanation: 401 says "I don't know who you are." 403 says "I know who you are, and you can't do this."

Q10. What does idempotent mean, and which methods are idempotent?
Answer: Repeating the request gives the same result. GET, PUT, and DELETE are idempotent, POST usually isn't.
Explanation: This matters for retries. If a payment request times out and the client retries a non-idempotent POST, the customer could be charged twice, which is why idempotency keys exist.

Q11. Why does HTTP need cookies or tokens for login?
Answer: HTTP is stateless.
Explanation: The server treats each request as independent. A session cookie carries an ID so the server can look up who you are.

Q12. What do HttpOnly, Secure, and SameSite do?
Answer: HttpOnly hides the cookie from JavaScript, Secure sends it over HTTPS only, SameSite limits cross-site sending.
Explanation: Together they reduce the risk of cookie theft (XSS) and cross-site request forgery.

Q13. What is CORS and who enforces it?
Answer: A browser rule that blocks cross-origin reads unless the server allows them. The browser enforces it.
Explanation: This is why an API call works in Postman but fails in the browser until the API sends the right CORS headers. A preflight OPTIONS request checks permission first for non-simple requests.

Q14. Why return 404 for another user's private file instead of 403?
Answer: So you don't reveal that the file exists.
Explanation: A 403 confirms the file is real. For sensitive resources, 404 leaks less information.

DSA

Q15. Why is Two Sum with a hash map O(n) and not O(n²)?
Answer: One pass, with O(1) lookups.
Explanation: The brute-force version checks every pair, so work grows with n squared. The map lets you ask "have I seen the complement?" in constant time, so you loop once.

Q16. What is the trade-off of using a hash map?
Answer: Faster time, more memory.
Explanation: You trade O(n) extra space for speed. Mention it whenever you give a hash-map solution, because interviewers expect to hear it.