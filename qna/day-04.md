Uploads and storage

Q1. Why use multipart/form-data and not base64 in JSON?
Answer: It's the standard way to send files, and it's more efficient.
Explanation: Base64 inflates the data by about a third and forces the whole file into memory in one piece. Multipart can be parsed as a stream.

Q2. Memory buffering vs streaming for uploads?
Answer: Buffering holds the whole file in RAM, streaming handles it in chunks.
Explanation: Several large concurrent uploads can exhaust memory when buffered. Streaming keeps memory use small and steady.

Q3. Why not trust the file extension or Content-Type header?
Answer: The client controls both, so they can be faked.
Explanation: Someone can rename a harmful file to .png. Check the magic bytes, use an allowlist, and set the stored Content-Type yourself.

Q4. What is path traversal and how do you prevent it?
Answer: Using ../ in a filename to escape the upload folder. Prevent it with random storage keys.
Explanation: If your code builds a path from the user's filename, they can write or read files elsewhere. A random UUID as the stored name removes that risk, and the original name lives only in the database.

Q5. What goes in the database and what goes in storage?
Answer: Metadata in the database, bytes in storage.
Explanation: The database is queryable and holds permissions (owner, shares). The storage just holds blobs under random keys. Authorization always goes through the database row.

Q6. Why is local disk a problem when scaling?
Answer: Files exist only on one instance.
Explanation: With two instances, a file uploaded to A isn't on B. It violates the stateless idea from 12-Factor, which is why object storage (S3) is treated as a backing service.

Q7. What is a pre-signed URL?
Answer: A temporary, signed link giving access to a private S3 object.
Explanation: The server authorizes the user, then generates a URL with a signature and an expiry. The client downloads directly from S3 while the bucket stays private.

Q8. Risks of pre-signed URLs, and how do you reduce them?
Answer: Anyone with the URL can use it until it expires. Use short expiry, don't log them, and use least-privilege IAM.
Explanation: The URL itself is the permission, so treat it like a temporary password.

Q9. Why use Content-Disposition and nosniff?
Answer: To force downloads and stop browsers from guessing types.
Explanation: An uploaded HTML or SVG file displayed inline could run scripts (stored XSS). These headers, plus a separate domain for user files, reduce that risk.

Q10. What happens if the file is saved but the database insert fails?
Answer: You get an orphan file. Delete it on failure and run periodic cleanup.
Explanation: Two systems (storage and database) can't be updated in one transaction, so you need compensating logic.

React

Q11. Props vs state?
Answer: Props are inputs from a parent, state is data a component owns.
Explanation: Props are read-only. State changes trigger a re-render.

Q12. Why not mutate state directly (files.push(x))?
Answer: React may not detect the change, so the UI won't update.
Explanation: React compares references. Creating a new array ([...files, x]) tells it something changed.

Q13. What does the dependency array in useEffect do?
Answer: It controls when the effect reruns.
Explanation: [] runs once after the first render. [id] reruns when id changes. Missing or wrong dependencies cause stale data or endless loops.

Q14. Why must fetch requests include credentials for cookie sessions, and what does the backend need?
Answer: credentials: "include", and CORS must allow the exact frontend origin with credentials.
Explanation: By default, browsers don't send cookies on cross-origin requests. A wildcard origin isn't allowed when credentials are used.

Q15. Is a protected route in React real security?
Answer: No, it's user experience only.
Explanation: Anyone can modify frontend code in their browser. The server must enforce authentication and authorization on every API call.

DSA

Q16. Why is binary search O(log n)?
Answer: It halves the search range every step.
Explanation: A million items need about 20 steps. It requires sorted data.

Q17. When do you use a sliding window?
Answer: For contiguous subarray or substring problems.
Explanation: Instead of recomputing each window, you update it incrementally by adding the new element and removing the old one, which gives O(n).

Q18. Interview scenario: a user uploads shell.php renamed to photo.jpg. Which defenses stop harm?
Answer: Magic-byte checking, a type allowlist, random storage names, no execution permission on the upload location, and forced-download headers.
Explanation: No single check is enough. Layered defenses mean one failure doesn't become a compromise.