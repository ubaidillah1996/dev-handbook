Authentication and authorization

Q1. Authentication vs authorization?
Answer: Authentication verifies who you are. Authorization decides what you can do.
Explanation: A logged-in user is authenticated, but still can't open someone else's file. Mixing these up is a common source of security bugs.

Q2. Why hash passwords instead of encrypting them?
Answer: Hashing is one-way, encryption is reversible.
Explanation: The server never needs the original password, only to check that a login attempt produces the same hash. If a database leaks, hashes can't simply be reversed, while encrypted data could be decrypted if the key leaks.

Q3. What is a salt, and what does it prevent?
Answer: A random per-password value mixed in before hashing.
Explanation: It makes identical passwords produce different hashes and blocks precomputed rainbow-table attacks. bcrypt and argon2 generate and store it automatically.

Q4. Why use bcrypt or argon2 and not SHA-256 for passwords?
Answer: They're deliberately slow and tunable.
Explanation: SHA-256 is designed to be fast, so attackers can test huge numbers of guesses per second. Slow hashes make each guess expensive.

Q5. Why return "invalid email or password" and not "email not found"?
Answer: To avoid revealing which emails have accounts.
Explanation: Specific messages let attackers enumerate valid accounts, then target them with password guessing.

Q6. Sessions vs JWT: main trade-off?
Answer: Sessions are easy to revoke but need a shared store. JWTs are easy to verify anywhere but hard to revoke.
Explanation: With sessions, deleting the row ends access immediately. A JWT stays valid until it expires unless you add extra machinery.

Q7. Why do server-side sessions suit the vault's "log out other sessions" feature?
Answer: Each session is a row you can list and delete.
Explanation: The feature simply queries the user's active sessions and removes the others. With JWTs you'd need a denylist or token versioning.

Q8. Where should sessions be stored in a 12-factor app?
Answer: In an external store (database or Redis), not process memory.
Explanation: This keeps processes stateless, so any instance can serve any request and the app scales horizontally (Factor 6).

Q9. What is IDOR, and how do you prevent it?
Answer: Accessing other users' resources by changing an ID. Prevent it with a server-side ownership or permission check on every request.
Explanation: Hiding IDs in the interface isn't security, because users can edit URLs. The check belongs in the service layer, and a missing check is the most common authorization bug.

Q10. What do HttpOnly and SameSite protect against?
Answer: HttpOnly limits cookie theft via XSS, SameSite reduces CSRF.
Explanation: HttpOnly stops JavaScript from reading the cookie. SameSite stops the browser from attaching it to most cross-site requests.

SQL

Q11. What are a primary key and a foreign key?
Answer: A primary key uniquely identifies a row. A foreign key references another table's primary key.
Explanation: They create relationships and let the database enforce integrity, for example preventing a file from pointing at a user who doesn't exist.

Q12. INNER JOIN vs LEFT JOIN?
Answer: INNER keeps only matches, LEFT keeps all left-table rows.
Explanation: To list all users including those with no files, you need LEFT JOIN. An INNER JOIN would drop users with zero files.

Q13. What is an index, and what's the trade-off?
Answer: A structure that makes lookups faster, at the cost of storage and slower writes.
Explanation: Without an index, the database scans every row. With one, it jumps to matches. Index columns you filter, join, or sort on often, such as owner_id.

Q14. What is a transaction?
Answer: A group of operations that all succeed or all roll back.
Explanation: It prevents half-finished updates, such as creating a share link but failing to record it. It's part of ACID.

Q15. How do parameterized queries prevent SQL injection?
Answer: They send data separately from the SQL text.
Explanation: The database never treats user input as part of the command, so input like ' OR 1=1 -- stays just text.

DSA

Q16. Why does Valid Parentheses use a stack?
Answer: The most recent opening bracket must be closed first.
Explanation: That is last-in, first-out. The stack's top always holds the bracket that has to close next.

Q17. How do two pointers make Valid Palindrome O(1) space?
Answer: Compare from both ends without creating a new string.
Explanation: Reversing the string would use O(n) extra space. Two indexes moving inward use just two variables.

Q18. Interview scenario: a user can download another user's file by changing the ID in the URL. What's wrong and what's the fix?
Answer: Missing authorization (IDOR). Add a server-side ownership check, and return 404 for unauthorized access.
Explanation: This ties together today's authorization and SQL notes: check owner_id in the service layer, and also scope the query by owner.