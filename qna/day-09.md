Recall Q&A
What is cache-aside? Check the cache, on a miss read the database, store with a TTL, return.
What does a 304 mean? The cached copy is still valid. The server confirmed it using the ETag and sent no body.
What is a cache stampede and one fix? Many requests miss at once and hit the database. Use a rebuild lock, jittered TTLs, or serve stale while refreshing.
Why must cache keys include the user for personal data? Otherwise one user can receive another user's cached response.
Why is an in-process cache a problem with several instances? Each has its own copy, so answers differ and restarts empty it.
Why does your capstone's rate limiter fail with several workers? Each process counts separately. Use a shared atomic store.
Fixed window vs token bucket? Fixed windows allow a double burst at the boundary. A token bucket allows controlled bursts at a steady average rate.
What should a long-running endpoint return? 202 Accepted with a job id, and a status endpoint to poll.
Why must job handlers be idempotent? At-least-once delivery can run a job twice.
What does FOR UPDATE SKIP LOCKED do? It lets several workers take different rows from the same queue without blocking or duplicating.
Why backoff with jitter? Retries spread out, so a recovering service isn't hit by everyone at once.
What are the RED metrics? Rate, Errors, Duration.
What are the two properties DP needs? Overlapping subproblems and optimal substructure.
Scenario: after you add a cache, users sometimes see another user's data. What happened? The key didn't include the user, or the cache stored a response that depended on authentication.
Scenario: a worker crashes mid-job and the job runs again, creating duplicate emails. What's missing? Idempotency: an idempotency key or a "sent" status check before sending.