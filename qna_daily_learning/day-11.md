Recall Q&A
Why don't readers block writers in Postgres? MVCC: writers create new row versions, and readers keep seeing their snapshot.
Why is a long idle in transaction connection a problem? It holds locks and stops vacuum from cleaning old row versions.
What's the difference between READ COMMITTED and REPEATABLE READ? READ COMMITTED takes a snapshot per statement, REPEATABLE READ one per transaction. The latter can raise 40001, so you must retry.
What is a lost update, and three ways to prevent it? Two read-modify-write cycles overlap. Use an atomic UPDATE, FOR UPDATE, or a version check.
Why is check-then-insert unsafe? Two requests can both pass the check. Enforce uniqueness in the database and handle the conflict.
How do you avoid deadlocks? Lock rows in a consistent order, keep transactions short, and retry when one is aborted.
How do you calculate whether your pools fit max_connections? workers × (pool_size + max_overflow) plus a reserve must stay below the limit.
What does PgBouncer's transaction mode break? Anything depending on session state across transactions.
What is BOLA and how do you prevent it? Accessing another user's object by changing an id. Check ownership on every request, server-side.
What is mass assignment? Letting a client set fields it shouldn't by passing the whole body into a model. Pick allowed fields explicitly.
Name two ways an SSRF filter gets bypassed. DNS rebinding, and redirects to internal addresses.
Why hash session tokens in the database? A database leak then doesn't hand out working sessions.
What's the trade-off between a bearer token in localStorage and an HttpOnly cookie? The token can be stolen by XSS. The cookie avoids that but needs CSRF protection.
How does Kahn's algorithm detect a cycle? If fewer nodes are processed than exist, the remaining ones have incoming edges that never reach zero.
What two optimizations make Union-Find fast? Union by size and path compression.
Scenario: two admins approve the same verification attempt at the same moment and both emails send. What's missing? A conditional update (WHERE status = 'pending') and checking the number of rows changed, or a lock.