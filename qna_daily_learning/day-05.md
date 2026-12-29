Authorization

Q1. Why scope the query by owner (findByIdAndOwner) instead of loading and comparing?
Answer: Because the database never returns someone else's row, even if a check is forgotten.
Explanation: An if can be forgotten or written wrongly during a refactor. Putting the owner in the query makes the safe behavior the default.

Q2. Where should the owner ID come from in a request?
Answer: From the authenticated session, never from the request body or URL.
Explanation: Anything the client sends can be edited. If the server accepted an ownerId from the client, a user could act as someone else.

Q3. What is mass assignment?
Answer: Passing the whole request body into a database write, letting the user set fields they shouldn't.
Explanation: A user could add "role": "admin" or "ownerId": ... to the JSON. The fix is to pick allowed fields explicitly and validate them.

Q4. 404 or 403 for another user's private file, and what is the trade-off?
Answer: 404, so you don't confirm the file exists. The cost is that debugging is slightly harder.
Explanation: Use 403 when the user already knows the resource exists and only lacks a permission, such as a viewer trying to delete.

Q5. Why paginate the list endpoint, and what are the two common ways?
Answer: To limit response size and query cost. Offset or cursor pagination.
Explanation: Offset is simple but slows down on large tables and can skip or repeat items when data changes. Cursor is faster and more stable but a bit harder to implement. Always cap the limit.

Q6. Which fields must a file response never include?
Answer: storageKey, and any internal or secret data.
Explanation: The key reveals how files are stored. Select an explicit list of safe fields rather than returning the whole database row.

Q7. Delete: row first or bytes first, and why?
Answer: Row first, then bytes.
Explanation: If byte deletion fails you get an unreachable orphan, which a cleanup job can remove. The reverse order leaves a visible record that points to nothing, which is a worse user experience.

Q8. Why must Content-Type on download come from your stored value?
Answer: User-supplied types can be faked or malicious.
Explanation: Together with nosniff and Content-Disposition: attachment, this stops browsers from running uploaded content as a page or script.

Share links

Q9. How should share-link tokens be generated?
Answer: With a cryptographically secure random generator, long enough that guessing is impossible.
Explanation: Math.random() and sequential or timestamp-based IDs are predictable. Use something like 32 random bytes, base64url encoded.

Q10. Why store a hash of the token and not the token?
Answer: So a database leak doesn't hand out working links.
Explanation: It's the same reasoning as sessions. A fast hash is fine here because the token is high-entropy, unlike a human-chosen password.

Q11. What do you check on each use of a share link?
Answer: The token hash exists, it hasn't expired, it hasn't been revoked, and any download limit isn't exceeded.
Explanation: Expiry and revocation are what make links "secure sharing." A link that never expires is just a permanent public URL.

Q12. Why add Referrer-Policy: no-referrer to a share-link page?
Answer: So the token in the URL isn't sent to other sites through the Referer header.
Explanation: If the page has outgoing links or loads external resources, browsers may include the current URL, secret token included, in requests to those sites.

Testing

Q13. Unit vs integration vs E2E tests?
Answer: Unit tests one piece, integration tests parts working together, E2E tests the whole app through a browser.
Explanation: The pyramid says to have many fast unit tests, fewer integration tests, and very few slow E2E tests.

Q14. What does Arrange, Act, Assert mean?
Answer: Set up, do the thing, check the result.
Explanation: It keeps each test focused and readable. A test that needs several Act steps is usually two tests.

Q15. Why test as two users for authorization?
Answer: One-user tests can't show that user B is blocked from user A's data.
Explanation: Most authorization bugs are invisible when you only test as the owner. request.agent(app) keeps each user's cookies separate.

Q16. Why is a passing test not always trustworthy?
Answer: It might not assert anything meaningful, or it may never have failed.
Explanation: Break the code on purpose and confirm the test fails. That's how you know it can catch the bug.

DSA

Q17. When is a linked list better than an array, and when is it worse?
Answer: Better for insert or delete at a known position or at the front. Worse for access by index.
Explanation: Arrays shift elements on insert but allow O(1) index access. Linked lists change pointers in O(1) but must walk the chain to reach position k.

Q18. How do fast and slow pointers detect a cycle?
Answer: The fast pointer eventually catches the slow one if there's a loop.
Explanation: Inside a loop the fast pointer gains one step per round, so the gap shrinks until they meet. With no loop, fast reaches null first.

Q19. Interview scenario: GET /files/42 returns another user's file when a logged-in user changes the number. What is the bug and the fix?
Answer: Missing ownership check (IDOR). Scope the query by owner and return 404 for files that aren't theirs.
Explanation: This is the single most common authorization bug. The test for it, user B requesting user A's file, belongs in your suite permanently.